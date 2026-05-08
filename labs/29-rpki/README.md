# Lab 29 — RPKI Route Origin Validation with FRR

## Why this lab matters

A misconfigured (or malicious) BGP announcement can hijack large swaths of the internet — Pakistan accidentally took YouTube offline globally in 2008, Rostelecom hijacked traffic for major banks in 2017. **RPKI (Resource Public Key Infrastructure, RFC 6480)** is the industry's answer: each Internet Number Resource holder publishes signed **Route Origin Authorizations (ROAs)** that say *"this AS is authorized to originate this prefix."* Routers then validate received BGP routes against the ROA cache.

In 2024, more than 50% of internet routes are RPKI-signed. Any production BGP deployment in 2026 should be doing **Route Origin Validation (ROV)**.

By the end of this lab, you will:
- Run a local **RPKI validator** (`stayrtr`) that fetches signed ROAs
- Configure FRR to consult the validator over **RTR (RPKI to Router protocol)**
- Watch BGP routes get marked Valid / Invalid / NotFound
- Drop or de-prefer Invalid routes

---

## RPKI roles in 60 seconds

| Component | What it does |
|-----------|--------------|
| **TAL** (Trust Anchor Locator) | Tiny file pointing at a regional registry (RIPE, ARIN, APNIC, LACNIC, AFRINIC) |
| **Repository** | Holds signed ROAs and certificates published by every prefix holder |
| **Validator** | Fetches the repository, validates signatures, produces a flat list of `(prefix, asn, max_length)` |
| **RTR** | Lightweight TCP/8282 protocol from validator → router |
| **Router** | Looks up each BGP UPDATE: Valid / Invalid / NotFound; applies policy |

### ROV outcomes

| State | Meaning | Typical policy |
|-------|---------|----------------|
| **Valid** | Origin AS matches a ROA, prefix length ≤ maxLength | Accept (boost local-pref) |
| **Invalid** | Origin AS doesn't match any ROA covering this prefix | **Drop** |
| **NotFound** | No ROA covers this prefix at all | Accept (still most of the internet) |

---

## Architecture

```
   ┌─────────────┐    HTTPS     ┌────────────────┐
   │  RIPE/ARIN  │ ◄────────── │   stayrtr      │
   │ trust-anchor│   sync       │   validator    │
   └─────────────┘   (~1 hour)  │  192.168.1.10 │
                                 └────────┬───────┘
                                          │ RTR / TCP 8282
                                          │
                                 ┌────────┴───────┐
                                 │  FRR router    │
                                 │  bgpd          │
                                 │  validates     │
                                 │  every BGP     │
                                 │  prefix        │
                                 └────────────────┘
```

---

## Step 1 — Install `stayrtr` (the validator)

`stayrtr` is the modern open-source RPKI-RTR server (successor to `gortr`). It can either fetch a JSON dump from a public validator (lightest) or do its own validation (heavier).

**Easiest path: pull pre-validated JSON from Cloudflare's public validator.**

```bash
# Install
sudo apt update
sudo apt install -y stayrtr || sudo apt install -y golang-github-bgp-stayrtr

# If not packaged, download from GitHub:
#   wget https://github.com/bgp/stayrtr/releases/latest/download/stayrtr_linux_amd64
#   sudo install -m 755 stayrtr_linux_amd64 /usr/local/bin/stayrtr
```

Create a systemd unit `/etc/systemd/system/stayrtr.service`:

```ini
[Unit]
Description=RPKI-to-Router (RTR) server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/stayrtr \
    -bind 0.0.0.0:8282 \
    -cache https://console.rpki-client.org/vrps.json \
    -refresh 600 \
    -metrics.addr 0.0.0.0:8080
Restart=on-failure
User=nobody
Group=nogroup
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

What the flags mean:
- `-bind 0.0.0.0:8282` — listen for routers on RTR
- `-cache <URL>` — fetch a JSON list of validated ROAs (alternatives: `https://rpki.cloudflare.com/rpki.json`, `https://hosted-rpki.rpki.net/api/export.json`)
- `-refresh 600` — re-fetch every 10 minutes
- `-metrics.addr` — Prometheus metrics on :8080

Enable:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now stayrtr
sudo journalctl -u stayrtr -f
```

You should see `stayrtr` log "Loaded N ROAs" within a minute.

---

## Step 2 — Verify the validator is serving

```bash
# rtr-tools is a small client to test the RTR session
sudo apt install -y rtr-tools

rtrclient -connect 127.0.0.1:8282 -interval 30
# Should print "Cache update: serial=X, vrp_count=N"
```

Or just check the metrics:

```bash
curl -s http://127.0.0.1:8080/metrics | grep stayrtr_vrps_count
# stayrtr_vrps_count{addr_family="ipv4",state="active"} 350000
```

---

## Step 3 — Configure FRR to use RPKI

Make sure FRR is built with RPKI support (the package `frr` on Ubuntu 22.04+ includes it). Verify:

```bash
sudo vtysh -c "show running-config" | grep rpki                   # may be empty (we'll add it)
strings $(which bgpd) | grep -i rpki                              # should mention librtr
```

If your FRR build lacks RPKI, install `librtr` and rebuild — but the Ubuntu/Debian packages already include it.

### Add the RPKI config

```
sudo vtysh
configure terminal

! Define the RPKI cache (the validator)
rpki
 rpki polling_period 60
 rpki retry_interval 30
 rpki expire_interval 7200

 rpki cache 192.168.1.10 8282 preference 1
 ! preference: lower number = higher priority among multiple caches
exit

write memory
```

Verify FRR connected to the cache:

```bash
sudo vtysh -c "show rpki cache-server"
sudo vtysh -c "show rpki cache-connection"
```

Expected:
```
RPKI/RTR cache servers:
  cache 192.168.1.10:8282 ... connected since ... 350000 prefixes
```

---

## Step 4 — Build a route map that uses RPKI state

A route-map predicate `match rpki <state>` lets you act on validation results:

```
configure terminal

! ─── Route map for INBOUND eBGP ───
route-map RPKI-IN deny 10
 match rpki invalid                                     ! dump every Invalid route on the floor
exit

route-map RPKI-IN permit 20
 match rpki valid
 set local-preference 200                                ! prefer Valid over NotFound
exit

route-map RPKI-IN permit 30
 match rpki notfound
 set local-preference 100                                ! default
exit

route-map RPKI-IN permit 100
exit

! ─── Apply the route map to every eBGP peer ───
router bgp 65000
 address-family ipv4 unicast
  neighbor 10.0.13.3 route-map RPKI-IN in
 exit-address-family
exit

write memory
```

> **Note:** Some operators are aggressive (`deny invalid` immediately). Others apply a **lower local-pref** instead while they audit. Either is valid; "drop invalid" is the modern best practice.

---

## Step 5 — Test the validation results

```bash
# Show all received prefixes with their RPKI state
sudo vtysh -c "show bgp ipv4 unicast rpki valid"
sudo vtysh -c "show bgp ipv4 unicast rpki invalid"
sudo vtysh -c "show bgp ipv4 unicast rpki notfound"

# Look at one specific prefix
sudo vtysh -c "show bgp ipv4 unicast 1.1.1.1/24"
# Expect a line like:
#   RPKI validation status: valid
```

For a real-world example:

```bash
# Cloudflare publishes a known-Valid route (1.1.1.0/24, AS 13335 with maxlen 24)
# A known-Invalid example: AS 64496 originating 1.1.1.0/24

sudo vtysh -c "show bgp ipv4 unicast 1.1.1.0/24"
```

---

## Step 6 — Mind the gaps: ROAs and AS-Path

RPKI validates **only the ORIGIN AS** (the rightmost AS in the AS-Path). It does **not** validate the rest of the path. For path validation, you need **BGPsec** (RFC 8205, much less deployed) or **ASPA** (still draft).

For most networks in 2026:
- ✅ ROV (origin validation, this lab) — reduces 90% of accidental hijacks
- ⚠️ ASPA — emerging
- ❌ BGPsec — practically nobody runs it

---

## Step 7 — Publish your own ROAs (the other side)

If you operate a public AS:
1. Log in to your **RIR portal** (RIPE/ARIN/APNIC/etc.)
2. Find the "RPKI" or "Resource Certificate" section
3. Create a ROA: `prefix → origin AS → maxLength`

Once published, validators worldwide will pick up your ROA within ~1 hour.

Verify your ROAs from the command line:

```bash
# Use a public looking-glass / API
curl -s https://rpki-validator.ripe.net/api/v1/validity/AS<your-as>/<your-prefix>
```

---

## Step 8 — Multiple validators (HA)

Single validator = single point of failure. Run **two**:

```
rpki
 rpki cache 192.168.1.10 8282 preference 1
 rpki cache 192.168.1.11 8282 preference 2
exit
```

FRR uses preference 1 when reachable; falls over to preference 2 automatically.

For the validators themselves, use different upstream JSON sources:

```bash
# Validator 1: Cloudflare
-cache https://rpki.cloudflare.com/rpki.json

# Validator 2: NTT
-cache https://rpki.ipv4.network/v1/console/cdn/_metadata/peering.json
```

---

## Step 9 — Monitor RPKI hygiene

```bash
# Live stats
sudo vtysh -c "show rpki prefix-table"          # full ROA table seen by FRR
sudo vtysh -c "show rpki cache-connection"      # session state

# Prometheus metrics (from stayrtr)
curl -s http://127.0.0.1:8080/metrics | grep stayrtr
```

Alert on:
- `stayrtr_vrps_count` dropping to 0 (validator broken)
- FRR's RPKI cache connection going down
- Sudden spike in `Invalid` prefixes (potential hijack)

---

## Verification checklist

- [ ] `stayrtr` is running and `vrps_count > 100000` for IPv4
- [ ] `show rpki cache-server` shows your cache `connected`
- [ ] `show bgp ipv4 unicast rpki valid` lists thousands of prefixes
- [ ] An intentionally Invalid test prefix (e.g., a beacon you arrange) is rejected
- [ ] Route-map filter is applied to all eBGP peers
- [ ] After reboot of router or validator, sessions reconverge automatically

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `show rpki cache-server` shows "not yet connected" | TCP/8282 blocked | Open between router and validator |
| FRR doesn't recognize `rpki` keyword | RPKI not compiled in | Use Ubuntu 22.04+ default packages |
| `vrps_count = 0` | JSON URL bad / DNS broken | `curl <URL>` from validator host |
| All prefixes Valid (suspicious) | Wrong cache (fake JSON) | Use a known-good source like rpki-client.org |
| Some routes oscillate Valid ↔ NotFound | Cache out of sync between two validators | Use the same upstream JSON, or a single validator |
| Drop policy too aggressive — peer complaining about missing routes | Their ROAs are wrong (their problem) | Coordinate with peer; whitelist their AS temporarily if business-critical |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| stayrtr daemon | `/etc/systemd/system/stayrtr.service` + `systemctl enable stayrtr` |
| FRR RPKI config | `/etc/frr/frr.conf` (via `vtysh write memory`) |
| Route maps | Same file |
| Auto-refresh of ROAs | `-refresh 600` flag |

---

## Next steps

- [Lab 11 — BGP (FRR)](../11-bgp-frr/README.md) — the protocol RPKI protects
- [Lab 32 — Network Automation](../32-network-automation/README.md) — push RPKI policies to many routers
- [Lab 16 — SNMP](../16-snmp/README.md) — alert on RPKI session loss
