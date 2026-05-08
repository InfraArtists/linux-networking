# Lab 05 — nftables Firewall (the modern Linux ACL)

## Why this lab matters

Every router and server needs a **packet filter** — what Cisco calls an **ACL (Access Control List)**. On Linux, the modern, native, kernel-supported tool is **`nftables`** (replacement for the older `iptables`). nftables is faster, more expressive, and uses a single unified syntax for IPv4, IPv6, ARP, and bridging.

By the end of this lab, you will:
- Understand nftables tables, chains, rules, and hooks
- Build a stateful firewall protecting a server
- Filter forwarded traffic on a Linux router
- Use **named sets** for clean, maintainable rules
- Make all rules **survive a reboot** via systemd

---

## Architecture

You only need **1 Linux server** to follow this lab — we'll secure it. A second host is helpful for testing connections from outside.

### Topology

```
                    ┌─────────────────────────────┐
                    │         server-A            │
                    │     192.168.1.10/24         │
                    │                             │
   client ─────────►│  nftables stateful firewall │
                    │  - drop everything by default
                    │  - allow established
                    │  - allow ICMP, SSH, HTTP    │
                    │                             │
                    └─────────────────────────────┘
```

---

## nftables core concepts (the only model you need)

| Concept | What it is |
|---------|-----------|
| **Family** | Protocol scope: `ip` (v4), `ip6` (v6), `inet` (both v4+v6), `arp`, `bridge`, `netdev` |
| **Table** | Container for chains and sets, e.g. `inet filter` |
| **Chain** | Ordered list of rules attached to a hook (input, output, forward, prerouting, postrouting) |
| **Rule** | One match + one action, e.g. `tcp dport 22 accept` |
| **Set** | Named collection of values for clean lookups, e.g. set of trusted IPs |
| **Map** | Like a set but maps key → value (used for NAT, mark, etc.) |
| **Verdict** | `accept`, `drop`, `reject`, `jump`, `goto`, `return`, `continue` |

The key difference from iptables: in nftables, **everything is one ruleset** managed by a single command (`nft`).

---

## Step 1 — Install nftables

```bash
# Install nftables
sudo apt update
sudo apt install -y nftables                             # main package

# Enable the systemd service so rules from /etc/nftables.conf load on boot
sudo systemctl enable --now nftables
sudo systemctl status nftables --no-pager
```

> **Persistence note:** `nftables.service` runs `nft -f /etc/nftables.conf` at boot. Anything you write to `/etc/nftables.conf` is automatically loaded.

---

## Step 2 — Inspect the current ruleset

```bash
# Show everything currently in the kernel
sudo nft list ruleset

# Show specific tables
sudo nft list tables
sudo nft list table inet filter
```

Ubuntu 22.04+ ships with a basic ruleset; we'll replace it with our own.

---

## Step 3 — Build a host firewall ruleset

This protects a single server (e.g., `server-A`). Save the file directly as `/etc/nftables.conf` — that's where the systemd unit reads from.

Edit `/etc/nftables.conf`:

```nft
#!/usr/sbin/nft -f
# /etc/nftables.conf — host firewall for server-A

# Wipe any existing ruleset so this file is fully declarative
flush ruleset

# A single table that handles both v4 and v6
table inet filter {

    # Named sets — easier to maintain than inline lists
    set trusted_ipv4 {
        type ipv4_addr
        flags interval                   # allow CIDR ranges in the set
        elements = {
            192.168.1.0/24,              # local LAN
            10.0.0.0/8                    # office VPN range
        }
    }

    set tcp_accepted {
        type inet_service                # type = TCP/UDP port
        elements = {
            22,                           # SSH
            80,                           # HTTP
            443                           # HTTPS
        }
    }

    # ─────────────────────────────────────────
    # INPUT — packets destined to this host
    # ─────────────────────────────────────────
    chain input {
        type filter hook input priority filter; policy drop;
        # 'policy drop' = if no rule matches, the packet is dropped (default-deny)

        # Always allow loopback traffic
        iif "lo" accept

        # Conntrack: allow already-established and related connections
        ct state established,related accept
        ct state invalid drop                  # malformed/orphan packets

        # ICMP / ICMPv6 — needed for ping, MTU discovery
        ip protocol icmp icmp type {
            echo-request, destination-unreachable, time-exceeded, parameter-problem
        } accept
        ip6 nexthdr icmpv6 icmpv6 type {
            destination-unreachable, packet-too-big, time-exceeded, parameter-problem,
            echo-request, nd-router-advert, nd-neighbor-solicit, nd-neighbor-advert
        } accept

        # SSH/HTTP/HTTPS from anywhere
        tcp dport @tcp_accepted accept

        # Trusted-network shortcut: allow ANYTHING from internal IPs
        ip saddr @trusted_ipv4 accept

        # Final implicit drop — log it so you can debug
        log prefix "[nft DROP IN] " level info limit rate 5/second
        counter
    }

    # ─────────────────────────────────────────
    # OUTPUT — packets we generate
    # ─────────────────────────────────────────
    chain output {
        type filter hook output priority filter; policy accept;
        # We trust ourselves; default-accept is fine for a host firewall
    }

    # ─────────────────────────────────────────
    # FORWARD — packets routed THROUGH this host
    # ─────────────────────────────────────────
    chain forward {
        type filter hook forward priority filter; policy drop;
        # If this host is also a router, edit this chain.
        # If not, drop everything that tries to use it as a transit node.
    }
}
```

Apply the file (and validate syntax):

```bash
# Test the file without applying (lints syntax)
sudo nft -c -f /etc/nftables.conf
#   -c -> check only

# Apply for real
sudo systemctl reload nftables                           # picks up /etc/nftables.conf

# Confirm the rules are loaded
sudo nft list ruleset
```

---

## Step 4 — Test the firewall

From another host (or from the server itself):

```bash
# Should succeed (SSH on TCP/22 is allowed)
ssh user@192.168.1.10

# Should succeed (ping is allowed)
ping -c 3 192.168.1.10

# Should be REJECTED/DROPPED (port 23 not in the accepted set)
nc -vz 192.168.1.10 23
```

Watch the dropped-packet log in real time:

```bash
sudo journalctl -fk | grep "nft DROP IN"
```

---

## Step 5 — Router/forwarding rules (optional)

If `server-A` is also routing between LANs (see [Lab 04 — Static Routing](../04-static-routing/README.md)), replace the `forward` chain:

```nft
chain forward {
    type filter hook forward priority filter; policy drop;

    # Allow established connections in either direction
    ct state established,related accept
    ct state invalid drop

    # LAN1 (192.168.10.0/24) -> Internet (eth0 / WAN side)
    ip saddr 192.168.10.0/24 oif "eth0" accept

    # Allow internal LAN1 <-> LAN2
    ip saddr 192.168.10.0/24 ip daddr 192.168.20.0/24 accept
    ip saddr 192.168.20.0/24 ip daddr 192.168.10.0/24 accept

    # Block management network from being routed externally
    ip saddr 10.10.0.0/16 oif "eth0" drop

    # Default-deny everything else (already from the policy)
    log prefix "[nft DROP FWD] " level info limit rate 5/second
}
```

---

## Step 6 — Common rule patterns (reference)

```nft
# Match by interface
iif "eth0" tcp dport 22 accept                     # incoming on eth0
oif "eth1" accept                                  # outgoing on eth1

# Match a single IP
ip saddr 1.2.3.4 drop                              # block one source

# Match a CIDR
ip daddr 10.0.0.0/8 accept                         # destination in 10/8

# Match multiple ports
tcp dport { 80, 443, 8080-8090 } accept

# Rate limit (poor man's DDoS protection)
tcp dport 22 ct state new limit rate 5/minute accept
tcp dport 22 ct state new drop                     # exceed → drop

# Connection counting
tcp dport 22 ct count over 10 drop                 # max 10 concurrent SSH

# NAT (in a separate table)
table ip nat {
    chain postrouting {
        type nat hook postrouting priority srcnat;
        oif "eth0" masquerade
    }

    chain prerouting {
        type nat hook prerouting priority dstnat;
        iif "eth0" tcp dport 8080 dnat to 192.168.10.50:80   # port forward
    }
}
```

---

## Step 7 — Live updates (without reloading the whole file)

```bash
# Add a single rule on the fly
sudo nft add rule inet filter input ip saddr 1.1.1.1 accept

# Delete a rule by handle
sudo nft -a list ruleset                                 # -a shows handles
sudo nft delete rule inet filter input handle 7

# Add an element to an existing set
sudo nft add element inet filter trusted_ipv4 { 172.16.0.0/12 }
```

To make a runtime change permanent, also write it into `/etc/nftables.conf`.

---

## Step 8 — Logging dropped packets (without flooding logs)

The `log` statement has a built-in rate limiter:

```nft
log prefix "[nft DROP] " level info limit rate 10/second burst 20 packets
```

View the logs:

```bash
# Real-time
sudo journalctl -fk | grep nft

# Count drops in the last hour
sudo journalctl --since "1 hour ago" -k | grep "nft DROP" | wc -l
```

---

## Verification checklist

- [ ] `systemctl is-enabled nftables` returns `enabled`
- [ ] `nft list ruleset` shows your rules
- [ ] Allowed services (SSH, HTTP) are reachable
- [ ] Disallowed services are blocked (verified with `nc -vz`)
- [ ] After reboot, `nft list ruleset` still shows the same rules
- [ ] Drops appear in `journalctl -k`

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Error: Could not process rule: No such file or directory` | Syntax error or missing module | `nft -c -f /etc/nftables.conf` to find the line |
| Locked out of SSH after `flush ruleset` | Default-deny applied before allow rule for SSH | **Always test new rules from a console** or use `at` to flush after 5 min |
| Rules gone after reboot | Used runtime `nft add rule` only | Save to `/etc/nftables.conf` |
| iptables-style commands stop working | iptables uses the legacy backend | Either uninstall iptables OR use `iptables-nft` (it translates to nftables) |

---

## Compatibility note: iptables → nftables

If you have legacy iptables rules:

```bash
# Translate existing iptables rules to nftables format
sudo iptables-save > /tmp/old.rules
sudo iptables-restore-translate -f /tmp/old.rules > /tmp/new-nft.rules
cat /tmp/new-nft.rules                                   # review and merge into /etc/nftables.conf
```

---

## Persistence summary

| What | How |
|------|-----|
| Rules at boot | `nftables.service` reads `/etc/nftables.conf` |
| Service auto-start | `systemctl enable nftables` |
| Modules | Auto-loaded by nftables when needed |

---

## Next steps

- [Lab 06 — NAT/PAT with nftables](../06-nat-pat/README.md) — masquerading and port forwarding
- [Lab 16 — Syslog](../15-syslog-rsyslog/README.md) — ship firewall drops to a central log server
- [Lab 19 — WireGuard VPN](../19-wireguard/README.md) — combine with nftables for a hardened VPN gateway
