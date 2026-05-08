# Lab 06 — NAT and PAT with nftables

## Why this lab matters

**NAT (Network Address Translation)** rewrites IP addresses as packets cross a router. The two most common uses:
- **Source NAT (SNAT) / Masquerading** — many private hosts share one public IP to reach the internet. This is what your home router does.
- **Destination NAT (DNAT) / Port Forwarding** — incoming traffic to a public IP/port is redirected to a private host (e.g., expose a webserver behind a NAT gateway).

**PAT (Port Address Translation)**, sometimes called **NAPT**, is just SNAT that also rewrites source ports — Linux's `masquerade` does this automatically.

By the end of this lab, you will:
- Build a Linux router that performs SNAT/masquerade for a private LAN
- Configure DNAT (port forwarding) for a service behind the NAT
- Persist NAT rules across reboots
- Inspect connection-tracking state

---

## Architecture

We need **3 Linux nodes**: a router with two interfaces (one "WAN", one "LAN"), one client behind the LAN, and one server on the WAN side that the client will reach.

### Topology

```
                  WAN (203.0.113.0/24)             LAN (192.168.50.0/24)
   ┌──────────┐                  ┌────────────────┐                  ┌──────────┐
   │  server  │ eth0       eth0  │   nat-gw       │ eth1       eth0  │  client  │
   │          │──────────────────│                │──────────────────│          │
   │ .50/24   │   "Internet"     │ .1/24    .1/24 │   "office LAN"   │ .10/24   │
   └──────────┘                  └────────────────┘                  └──────────┘
                                  (Linux router doing
                                   NAT44 + port forward)
```

### IP plan

| Device | Interface | IP | Purpose |
|--------|-----------|-----|---------|
| nat-gw | eth0 (WAN) | 203.0.113.1/24 | "Public" side |
| nat-gw | eth1 (LAN) | 192.168.50.1/24 | LAN gateway |
| client | eth0 | 192.168.50.10/24 | Behind NAT (default GW: 192.168.50.1) |
| server | eth0 | 203.0.113.50/24 | "Internet" host |

---

## Step 1 — Enable IP forwarding on the gateway

```bash
# Persistent IPv4 forwarding
sudo tee /etc/sysctl.d/99-nat.conf > /dev/null <<EOF
net.ipv4.ip_forward = 1
net.ipv4.conf.all.forwarding = 1
EOF
sudo sysctl --system                                     # apply now and on every boot
```

> **Persistence note:** `/etc/sysctl.d/*.conf` is read by `systemd-sysctl.service` at boot.

---

## Step 2 — Install nftables (if not already)

```bash
sudo apt update
sudo apt install -y nftables
sudo systemctl enable --now nftables
```

(Already done if you completed [Lab 05](../05-nftables-firewall/README.md).)

---

## Step 3 — Configure source NAT (masquerade)

Append to `/etc/nftables.conf` on **nat-gw**:

```nft
# /etc/nftables.conf — append this NAT block

table ip nat {
    # ─── PREROUTING: change DESTINATION before routing decision ───
    chain prerouting {
        type nat hook prerouting priority dstnat;
        # (we'll add DNAT rules later)
    }

    # ─── POSTROUTING: change SOURCE before sending out ───
    chain postrouting {
        type nat hook postrouting priority srcnat;

        # Anything LEAVING the WAN interface gets its source IP rewritten
        # to whatever IP eth0 currently has (masquerade = dynamic SNAT)
        oifname "eth0" masquerade
    }
}
```

Apply:

```bash
sudo nft -c -f /etc/nftables.conf                        # syntax check
sudo systemctl reload nftables                           # apply

# Verify the NAT table is loaded
sudo nft list table ip nat
```

Test from **client**:

```bash
# Should reach the "internet" server with source IP rewritten to 203.0.113.1
ping -c 3 203.0.113.50
```

On **server**, observe the source IP:

```bash
sudo tcpdump -i eth0 -n icmp
# You'll see  IP 203.0.113.1 > 203.0.113.50: ICMP echo request
# (NOT 192.168.50.10 — masquerade rewrote it)
```

---

## Step 4 — Inspect the conntrack table

The Linux **connection tracker** is what makes NAT bidirectional — it remembers each translation and reverses replies automatically.

```bash
# Install conntrack-tools (optional but very useful)
sudo apt install -y conntrack

# Live view of NAT mappings
sudo conntrack -L | grep -i nat

# Watch new translations appear
sudo conntrack -E -e NEW
```

A typical entry:
```
icmp  1 30 src=192.168.50.10 dst=203.0.113.50 type=8 code=0 id=12345
                              src=203.0.113.50 dst=203.0.113.1 type=0 code=0 id=12345
```

The first line is the original direction; the second is the reverse-translated reply.

---

## Step 5 — Static SNAT (when you have a fixed public IP)

If your WAN IP never changes, **static SNAT** is slightly more efficient than masquerade because it doesn't have to look up the interface IP per packet.

Replace the masquerade rule with:

```nft
chain postrouting {
    type nat hook postrouting priority srcnat;
    oifname "eth0" snat to 203.0.113.1
}
```

Use `masquerade` when the WAN IP is dynamic (DHCP), `snat to ...` when it's static.

---

## Step 6 — Configure DNAT (port forwarding)

Goal: expose an SSH server running on **client** (192.168.50.10:22) at **nat-gw**'s public IP on port 2222.

Update `/etc/nftables.conf`:

```nft
table ip nat {
    chain prerouting {
        type nat hook prerouting priority dstnat;

        # Incoming on WAN to port 2222 -> redirect to client:22
        iifname "eth0" tcp dport 2222 dnat to 192.168.50.10:22
    }

    chain postrouting {
        type nat hook postrouting priority srcnat;

        # Necessary so the client's reply goes back through nat-gw
        # (otherwise client replies directly to source, breaking the flow)
        ip saddr 192.168.50.0/24 oifname "eth1" snat to 192.168.50.1

        oifname "eth0" masquerade
    }
}
```

> **Why the second SNAT rule?** When traffic arrives from the WAN, it gets DNATed to 192.168.50.10. The client's reply will go to the original public IP — but if there's another route, asymmetry breaks the conntrack. SNATting the **source** to the gateway IP forces the reply to come back through the gateway.

Apply:

```bash
sudo systemctl reload nftables
```

Test from the **server** (acting as a public client):

```bash
ssh -p 2222 user@203.0.113.1                             # actually lands on client:22
```

---

## Step 7 — Helpful firewall integration

A NAT box without a firewall is dangerous — combine NAT with the filter table from [Lab 05](../05-nftables-firewall/README.md):

```nft
table inet filter {
    chain forward {
        type filter hook forward priority filter; policy drop;

        ct state established,related accept              # let return traffic flow

        # Allow LAN → Internet
        iifname "eth1" oifname "eth0" accept

        # Allow WAN → LAN ONLY for the SSH port-forward
        iifname "eth0" oifname "eth1" tcp dport 22 ip daddr 192.168.50.10 accept
    }
}
```

Reload:

```bash
sudo systemctl reload nftables
```

---

## Step 8 — IPv6 NAT (NPTv6) — usually NOT what you want

In IPv6, NAT is generally an **anti-pattern** because every host gets a globally routable address. If you must (e.g., to renumber without breaking sessions), use NPTv6 (RFC 6296):

```nft
table ip6 nat {
    chain postrouting {
        type nat hook postrouting priority srcnat;
        oifname "eth0" snat to 2001:db8:cafe::1
    }
}
```

For most sites: skip NAT for IPv6, route real /64s.

---

## Step 9 — Common patterns reference

```nft
# 1-to-1 NAT (each LAN IP gets a dedicated public IP)
oifname "eth0" ip saddr 192.168.50.10 snat to 203.0.113.10
oifname "eth0" ip saddr 192.168.50.11 snat to 203.0.113.11

# Hairpin NAT (LAN clients reach the public IP of their own gateway)
iifname "eth1" ip daddr 203.0.113.1 tcp dport 2222 dnat to 192.168.50.10:22

# Round-robin DNAT (load balancing)
iifname "eth0" tcp dport 80 dnat to numgen inc mod 2 map { \
    0 : 192.168.50.10, \
    1 : 192.168.50.11 \
}

# Source-based routing/SNAT (different exits per source LAN)
oifname "eth0" ip saddr 192.168.10.0/24 snat to 203.0.113.10
oifname "eth0" ip saddr 192.168.20.0/24 snat to 203.0.113.20
```

---

## Verification checklist

- [ ] `sysctl net.ipv4.ip_forward` returns `1`
- [ ] `nft list table ip nat` shows your rules
- [ ] Client can ping the WAN-side server
- [ ] `tcpdump` on WAN shows the source IP as the gateway, not the client
- [ ] DNAT (`ssh -p 2222`) reaches the LAN host
- [ ] `conntrack -L` shows NAT entries
- [ ] After reboot, NAT still works

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Client can't reach the internet | Forwarding off, or no SNAT rule | `sysctl net.ipv4.ip_forward`, then check nft NAT |
| Reply packets dropped | Forward chain default-deny without conntrack rule | Add `ct state established,related accept` to forward chain |
| DNAT works one way only (no reply) | LAN host has a different default GW | Either use hairpin SNAT (Step 6), or fix the host's default route |
| `Can't reach destination` on second attempt | Stale conntrack entry | `sudo conntrack -F` (flushes — disrupts active flows) |
| `nft: Could not process rule: Invalid argument` | Wrong family (`inet` vs `ip`) | NAT chains must be in `ip` or `ip6` tables, NOT `inet` (kernel limitation) |

---

## Persistence summary

| Component | File / mechanism |
|-----------|------------------|
| IP forwarding | `/etc/sysctl.d/99-nat.conf` |
| NAT rules | `/etc/nftables.conf` |
| Auto-start | `systemctl enable nftables` |
| Conntrack | Always on; tunable via `/etc/sysctl.d/*` (e.g., table size) |

---

## Next steps

- [Lab 05 — nftables Firewall](../05-nftables-firewall/README.md) — combine NAT with stateful filtering
- [Lab 19 — WireGuard VPN](../19-wireguard/README.md) — NAT traversal for site-to-site VPNs
- [Lab 26 — VRRP](../26-vrrp-keepalived/README.md) — HA NAT gateways
