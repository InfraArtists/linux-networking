# Lab 14 — NTP with chrony

## Why this lab matters

Almost every modern protocol — TLS certificates, Kerberos auth, log correlation, distributed databases — assumes that hosts agree on the time. Even a few seconds of clock skew can break authentication, corrupt logs, or fail Raft/Paxos consensus. **NTP (Network Time Protocol)** keeps everyone synchronized to within milliseconds of UTC.

**chrony** is the modern NTP implementation that ships with Ubuntu/Debian. It outperforms the legacy `ntpd` for systems with intermittent connectivity (laptops, VMs, containers) and is the default on most distros.

By the end of this lab, you will:
- Run a chrony server that disciplines its clock from upstream NTP pools
- Serve time to LAN clients
- Configure a stratum-2 fan-out for a small office
- Use **NTS (Network Time Security)** — modern authenticated time
- Persist everything

---

## Architecture

A single chrony server gets its time from public stratum-1/2 servers, then serves the LAN.

```
   ┌─────────────────┐    public NTP pool        ┌─────────────────┐
   │  ntp-server     │ ◄─── stratum 1/2 ──────  │  pool.ntp.org   │
   │  192.168.50.10  │                            └─────────────────┘
   │  (stratum 2)    │
   └────────┬────────┘
            │
       ┌────┴───────┐
       │ LAN        │
       │ 192.168.50 │
       │ .0/24      │
       └────┬───────┘
            │
   ┌────────┴────────┐  ┌─────────────────┐  ┌─────────────────┐
   │  client-1       │  │  client-2       │  │  client-3       │
   │ (stratum 3)     │  │                 │  │                 │
   └─────────────────┘  └─────────────────┘  └─────────────────┘
```

---

## Step 1 — Install chrony

```bash
sudo apt update
sudo apt install -y chrony

# It installs `chronyd` and enables `chrony.service` automatically
sudo systemctl status chrony --no-pager
```

> **Persistence note:** `chrony.service` reads `/etc/chrony/chrony.conf` at start. The drift compensation is saved to `/var/lib/chrony/chrony.drift` so the kernel clock is correct from the first second after boot.

---

## Step 2 — Server config (also acts as a client to the pool)

Edit `/etc/chrony/chrony.conf`:

```
# /etc/chrony/chrony.conf

# ─── UPSTREAM TIME SOURCES ───
# Use the public pool. 'iburst' speeds up initial sync.
pool 2.pool.ntp.org iburst

# Or use the GPS-disciplined Cloudflare/Google servers
# server time.cloudflare.com iburst nts
# server time.google.com     iburst

# ─── DRIFT FILE ───
# Saves the long-term frequency offset so we don't relearn after reboot
driftfile /var/lib/chrony/chrony.drift

# ─── LOG FILES ───
logdir /var/log/chrony

# ─── ALLOW LOCAL CLIENTS ───
# Refuse everyone by default; whitelist only our LAN
allow 192.168.50.0/24
allow 192.168.10.0/24
# Add 'cmdallow' if you want clients to query stats too:
# cmdallow 192.168.50.0/24

# ─── ACT AS A SERVER WITH A FALLBACK STRATUM ───
# If we can't reach upstream NTP, still serve clients with a degraded stratum
local stratum 10

# ─── SECURITY ───
# Don't expose the OS version
# Drop privileges to the 'chrony' user (default)

# ─── STEP IF >1 SECOND OFF AT STARTUP ───
# After 3 measurements, step the clock; otherwise just slew it (smooth)
makestep 1.0 3

# ─── HARDWARE TIMESTAMPING (if NIC supports it) ───
# hwtimestamp eth0

# ─── KERNEL SYNC ───
# Tells the kernel that the clock is being disciplined (good for VMs)
rtcsync
```

Apply:

```bash
sudo systemctl restart chrony
sudo systemctl enable chrony
```

---

## Step 3 — Verify the server is synchronized

```bash
# Show sources, their stratum, and offsets
chronyc sources -v
```

Sample output (after ~30s):
```
MS Name/IP address       Stratum Poll  Reach LastRx Last sample
=====================================================================
^* time.cloudflare.com   1       6     377   23     +0.018ms[+0.020ms] +/- 0.4ms
^- ntp.example.org       2       6     377   45     +1.234ms[+1.234ms] +/- 8ms
```

The `^*` = currently selected source. `Stratum 1` = directly attached to a reference clock (usually GPS/atomic).

```bash
# Tracking statistics (how good is our clock?)
chronyc tracking
```

Look for:
- **Reference ID** — your active source
- **Stratum** — should be 2 if syncing from a stratum-1 source
- **System time** — your offset from "true" UTC (should be < 10 ms after sync)
- **Last offset** — most recent measurement

---

## Step 4 — Configure a client

On any LAN host, install chrony and use a tiny config:

```
# /etc/chrony/chrony.conf  on the client

server 192.168.50.10 iburst              # only our local server
driftfile /var/lib/chrony/chrony.drift
makestep 1.0 3
rtcsync
```

Apply:
```bash
sudo systemctl restart chrony
chronyc sources                          # verify it's locked onto your server
```

For automatic configuration, hand out the server via DHCP option 42 (see [Lab 12](../12-dhcp-kea/README.md)):

```json
"option-data": [
  { "name": "ntp-servers", "data": "192.168.50.10" }
]
```

---

## Step 5 — NTS (Network Time Security)

NTS adds **authentication** and **integrity** to NTP, similar to what TLS does for HTTP. Use it for any source you fetch from the public internet.

```
# Replace 'pool 2.pool.ntp.org' with NTS-enabled servers
server time.cloudflare.com iburst nts
server nts.netnod.se iburst nts
```

NTS uses **TCP/4460** for the key exchange and **UDP/123** for time queries.

Verify NTS:

```bash
chronyc -N authdata
```

Look for the `KeyType=NTS` and a positive `KE` (Key Exchange) count.

---

## Step 6 — Hardware timestamping (advanced)

If your NIC supports PHY-level timestamping (Intel i350, Mellanox CX5+, etc.), chrony can sync at sub-microsecond precision:

```bash
# Check NIC capabilities
sudo ethtool -T eth0
# Look for "PHC Index" and timestamping types (TX/RX hardware)
```

Enable in chrony.conf:

```
hwtimestamp eth0
```

Most modern data centers use this for **PTP-quality time** (compatibility with PTP boundary clocks).

---

## Step 7 — Diagnostic toolkit

```bash
chronyc sources -v                # readable source table
chronyc tracking                  # current sync state
chronyc activity                  # online/offline source counts
chronyc clients                   # who's querying us (server view)
chronyc serverstats               # per-server metrics (queries, drops)

# Step the clock immediately (if you must)
sudo chronyc -a makestep

# Force a re-burst against the configured sources
sudo chronyc -a burst 2/4
```

---

## Step 8 — Firewall

If `nftables` blocks UDP/123:

```nft
udp dport 123 accept                          # NTP
tcp dport 4460 accept                         # NTS-KE (only if you use NTS)
```

---

## Step 9 — Monitoring with Prometheus

Install `chrony-exporter`:

```bash
# From the chrony-exporter project
wget https://github.com/SuperQ/chrony_exporter/releases/...   # use latest
```

It scrapes `chronyc tracking` / `sources` and exposes Prometheus metrics like `chrony_tracking_last_offset_seconds`. Alert on offset > 0.5 s.

---

## Verification checklist

- [ ] `systemctl is-enabled chrony` returns `enabled`
- [ ] `chronyc sources -v` shows at least one `^*` source
- [ ] `chronyc tracking` shows offset < 10 ms (after a minute)
- [ ] `chronyc clients` (on the server) shows your LAN clients
- [ ] After reboot, time is correct within seconds (drift file working)
- [ ] If you used NTS, `chronyc authdata` shows authenticated sources

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| All sources show `?` (unknown) | UDP/123 blocked outbound | Open firewall |
| Offsets in seconds, not ms | Wrong timezone or kernel time bad | Check `timedatectl`; ensure `rtcsync` is set |
| `Cannot find any source` | Pool DNS not resolving | Use IP literals; check [Lab 13](../13-dns-unbound/README.md) |
| Clients can't sync from server | Missing `allow` directive | Add `allow <subnet>` |
| Offset jumps suddenly | Hardware oscillator unstable / VM with paused state | `makestep` will catch it; consider a more stable host |
| `Negative DNS lookup` | systemd-resolved not running | Restart `systemd-resolved` or set static DNS |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| chronyd daemon | `systemctl enable chrony` |
| Config | `/etc/chrony/chrony.conf` |
| Drift file | `/var/lib/chrony/chrony.drift` |
| Logs | `/var/log/chrony/` |
| Hardware timestamp | requires NIC + driver support |

---

## When to choose what

| Need | Use |
|------|-----|
| Standard NTP on Linux | **chrony** (this lab) |
| Sub-microsecond data-center sync | **chrony** with hardware timestamping, or **PTP** (`linuxptp`) |
| Hardened, authenticated time over the internet | **NTS** with chrony |
| Legacy environments | `ntpd` (still works, but chrony is better) |

---

## Next steps

- [Lab 12 — DHCP (Kea)](../12-dhcp-kea/README.md) — hand out the NTP server via option 42
- [Lab 15 — Syslog](../15-syslog-rsyslog/README.md) — centralized logging needs synced clocks!
- [Lab 13 — DNS (Unbound)](../13-dns-unbound/README.md) — DNS, NTP, DHCP from one server
