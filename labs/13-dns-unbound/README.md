# Lab 13 — DNS Resolver with Unbound (and a peek at BIND)

## Why this lab matters

**DNS** is the phonebook of the internet. Every connection to a web service, every email, every API call begins with a DNS lookup. Running your own DNS resolver inside your network gives you:
- **Performance** — local cache, no round-trip to ISP
- **Privacy** — your queries don't go to the ISP's resolver
- **Control** — block ads, malware, telemetry domains
- **Internal names** — resolve `printer1.lab.local` without going outside

**Unbound** is a fast, modern, validating, recursive resolver from NLnet Labs. It's lightweight, secure-by-default, and ideal for a small office or homelab. **BIND** is the heavyweight standard that also does authoritative serving (zone hosting). We'll focus on Unbound and finish with a brief BIND authoritative example.

By the end of this lab, you will:
- Run Unbound as a recursive DNS resolver
- Add **DNSSEC validation** (default in Unbound)
- Serve a **local zone** (`lab.local`)
- Block ads/malware via blocklists
- Persist everything

---

## Architecture

A single Linux server provides DNS to clients on the LAN.

```
   ┌───────────┐      ┌────────────────┐      ┌───────────────────┐
   │ clients   │──────│  unbound-srv   │──────│   internet root   │
   │ on LAN    │ DNS  │  resolver      │ DNS  │   nameservers     │
   │           │ /53  │  192.168.50.10 │ /53  │   (a.root-servers │
   └───────────┘      └────────────────┘      │    .net, etc.)    │
                          │                    └───────────────────┘
                          │
                       cache + DNSSEC validation +
                       local zone "lab.local"
```

---

## Step 1 — Install Unbound

```bash
sudo apt update
sudo apt install -y unbound

# Bootstrap the DNSSEC root anchor (RFC 5011)
sudo unbound-anchor -a /var/lib/unbound/root.key -v
# This downloads the IANA root trust anchor used to validate DNS responses.

# Enable on boot
sudo systemctl enable unbound
```

> **Persistence note:** `unbound.service` reads `/etc/unbound/unbound.conf` at start. Drop-in files in `/etc/unbound/unbound.conf.d/*.conf` are also auto-included.

---

## Step 2 — Configure Unbound as a recursive resolver

Create `/etc/unbound/unbound.conf.d/99-lab.conf`:

```yaml
# /etc/unbound/unbound.conf.d/99-lab.conf
# Unbound recursive resolver for lab use

server:
    # ─── Listen on the LAN interface ───
    interface: 0.0.0.0                    # listen on all IPv4
    interface: ::0                        # and all IPv6
    port: 53

    # ─── Allow only the LAN to query ───
    access-control: 127.0.0.0/8 allow
    access-control: ::1/128 allow
    access-control: 192.168.50.0/24 allow # adjust to your LAN
    access-control: 0.0.0.0/0 refuse      # everyone else gets REFUSED

    # ─── Performance ───
    num-threads: 2                        # match physical cores
    cache-min-ttl: 60                     # don't accept TTLs < 60s
    cache-max-ttl: 86400                  # cap cache at 1 day
    msg-cache-size: 32m                   # bigger cache for busy resolvers
    rrset-cache-size: 64m

    # ─── Privacy / hardening ───
    qname-minimisation: yes               # only send what's needed
    harden-glue: yes
    harden-dnssec-stripped: yes
    harden-below-nxdomain: yes
    harden-referral-path: yes
    use-caps-for-id: yes                  # 0x20 randomization
    hide-identity: yes
    hide-version: yes

    # ─── DNSSEC ───
    auto-trust-anchor-file: "/var/lib/unbound/root.key"
    val-clean-additional: yes

    # ─── Logging (set to INFO in production; DEBUG for testing) ───
    verbosity: 1
    log-queries: no
    log-replies: no

    # ─── Local zone for lab.local ───
    private-domain: "lab.local"
    private-address: 192.168.50.0/24

    local-zone: "lab.local." static
    local-data: "lab.local. IN SOA ns.lab.local. admin.lab.local. 2026010101 3600 600 86400 600"
    local-data: "ns.lab.local. IN A 192.168.50.10"
    local-data: "printer1.lab.local. IN A 192.168.50.50"
    local-data: "ap1.lab.local. IN A 192.168.50.51"
    local-data-ptr: "192.168.50.50 printer1.lab.local."
    local-data-ptr: "192.168.50.51 ap1.lab.local."

# ─── Forward zones (optional) ───
# Forward EVERY internet query to a known upstream (e.g. for DoT).
# Comment out to use ROOT recursion (default, more private).
# forward-zone:
#     name: "."
#     forward-tls-upstream: yes
#     forward-addr: 1.1.1.1@853#cloudflare-dns.com
#     forward-addr: 9.9.9.9@853#dns.quad9.net
```

Test syntax:

```bash
sudo unbound-checkconf
# Expect: "unbound-checkconf: no errors in /etc/unbound/unbound.conf"
```

Restart and verify:

```bash
sudo systemctl restart unbound
sudo systemctl status unbound --no-pager
```

---

## Step 3 — Test from the same host

```bash
# Public name (recursive lookup)
dig @127.0.0.1 example.com

# Local name (from your local-data)
dig @127.0.0.1 printer1.lab.local

# Reverse lookup (PTR)
dig @127.0.0.1 -x 192.168.50.50

# DNSSEC-validated response — look for "ad" flag in the answer
dig @127.0.0.1 +dnssec dnssec-tools.org
```

The **`ad`** flag in the dig output means **Authenticated Data** — Unbound validated the chain.

---

## Step 4 — Test from another LAN host

On a client (192.168.50.x):

```bash
# Manually query
dig @192.168.50.10 example.com

# OR temporarily set the resolver
sudo sh -c 'echo "nameserver 192.168.50.10" > /etc/resolv.conf'
ping example.com
```

For permanent client config, hand out the resolver via DHCP (see [Lab 12](../12-dhcp-kea/README.md) — `domain-name-servers` option):

```json
"option-data": [
  { "name": "domain-name-servers", "data": "192.168.50.10" }
]
```

---

## Step 5 — Block ads and malware

Pi-hole-style blocking via Unbound — convert any blocklist to Unbound `local-zone` directives.

```bash
sudo mkdir -p /etc/unbound/blocklists

# Download a popular blocklist
sudo wget -O /tmp/blocklist.txt https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts

# Convert to Unbound format
awk '/^0\.0\.0\.0/ {print "local-zone: \""$2"\" always_nxdomain"}' /tmp/blocklist.txt | \
    sudo tee /etc/unbound/unbound.conf.d/blocklist.conf > /dev/null

sudo unbound-checkconf
sudo systemctl reload unbound

# Test
dig @127.0.0.1 doubleclick.net                 # should return NXDOMAIN
```

Automate updates via a systemd timer (advanced — out of scope here).

---

## Step 6 — Add a stub configuration to use Unbound by default

Make the **Unbound host itself** use Unbound for its own lookups.

Edit `/etc/systemd/resolved.conf` (if using systemd-resolved) — or simply:

```bash
# Disable systemd-resolved's stub on port 53 (it conflicts with Unbound)
sudo systemctl disable --now systemd-resolved

# Manually point /etc/resolv.conf at Unbound
sudo rm -f /etc/resolv.conf
echo "nameserver 127.0.0.1" | sudo tee /etc/resolv.conf
echo "search lab.local" | sudo tee -a /etc/resolv.conf
```

If you prefer to keep systemd-resolved, set its config to forward to Unbound on a non-53 port instead.

---

## Step 7 — Statistics and monitoring

```bash
# Live counters (queries, hits, latency)
sudo unbound-control stats_noreset
```

Sample output:
```
total.num.queries=1234
total.num.cachehits=987
total.num.cachemiss=247
num.query.tcp=12
num.query.tls=0
unwanted.queries=0
```

For Prometheus, install `unbound_exporter` and scrape over port 9167.

---

## Step 8 — Briefly: BIND for authoritative serving

If you want to host an **authoritative zone** (your own custom domain on the public internet, or a private LAN domain), use BIND:

```bash
sudo apt install -y bind9 bind9utils
```

`/etc/bind/named.conf.local`:

```
zone "lab.local" {
    type master;
    file "/etc/bind/zones/db.lab.local";
};

zone "50.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.50";
};
```

`/etc/bind/zones/db.lab.local`:

```
$TTL    3600
@   IN  SOA ns.lab.local. admin.lab.local. (
            2026010101  ; serial (YYYYMMDDnn)
            3600        ; refresh
            600         ; retry
            86400       ; expire
            600 )       ; minimum TTL
;
@           IN  NS  ns.lab.local.
ns          IN  A   192.168.50.10
printer1    IN  A   192.168.50.50
ap1         IN  A   192.168.50.51
```

```bash
sudo named-checkconf                              # syntax
sudo named-checkzone lab.local /etc/bind/zones/db.lab.local
sudo systemctl restart bind9
```

For most users, **Unbound's `local-data:` directives are simpler** than running BIND alongside it — only switch to BIND when you have many zones or need slave/master replication.

---

## Verification checklist

- [ ] `systemctl is-enabled unbound` returns `enabled`
- [ ] `unbound-checkconf` returns no errors
- [ ] `dig @127.0.0.1 example.com` returns a public IP
- [ ] `dig @127.0.0.1 printer1.lab.local` returns 192.168.50.50
- [ ] `dig +dnssec dnssec-tools.org` returns `ad` flag
- [ ] Reverse lookup (`dig -x`) works for local IPs
- [ ] After reboot, Unbound auto-starts and serves clients

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Clients can't query | `access-control` doesn't include their subnet | Add `access-control: <subnet> allow` |
| `dig @127.0.0.1` shows REFUSED | systemd-resolved still listening on 53 | Disable systemd-resolved or change Unbound port |
| `ad` flag missing | DNSSEC chain broken or root.key stale | `unbound-anchor -a /var/lib/unbound/root.key` |
| All queries slow | Cache misses; first-time queries are slow | Wait — second queries hit cache and are <1ms |
| Local zone returns NXDOMAIN | Missing `local-zone: "..." static` declaration | Confirm the zone is declared static, then `local-data` |
| `Address already in use` | Another DNS daemon running | `sudo ss -ulnp \| grep :53` and stop the conflict |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| Unbound daemon | `systemctl enable unbound` |
| Config | `/etc/unbound/unbound.conf` + `/etc/unbound/unbound.conf.d/*.conf` |
| DNSSEC root anchor | `/var/lib/unbound/root.key` (auto-updated via RFC 5011) |
| Blocklists | `/etc/unbound/unbound.conf.d/blocklist.conf` |

---

## Next steps

- [Lab 12 — DHCP (Kea)](../12-dhcp-kea/README.md) — hand out 192.168.50.10 as DNS via DHCP option 6
- [Lab 14 — NTP (chrony)](../14-ntp-chrony/README.md) — combine the same server with NTP
- [Lab 15 — Syslog](../15-syslog-rsyslog/README.md) — centralize Unbound's logs
