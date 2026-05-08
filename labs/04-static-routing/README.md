# Lab 04 — Static Routing on Linux

## Why this lab matters

Before you ever touch a routing protocol, you need to understand **how a router decides where to send a packet**. Static routes are entries you create by hand: "to reach 10.0.0.0/24, send the packet to 192.168.1.1." They are the foundation of all IP routing — every dynamic protocol ultimately installs static-style routes into the kernel's FIB.

By the end of this lab, you will:
- Turn an ordinary Linux server into a router by enabling IP forwarding
- Create static routes by hand
- Understand longest-prefix match and default routes
- Use **floating static routes** for backup paths
- Make all of it **survive a reboot**

---

## Architecture

We need **3 Linux servers**: a router in the middle, with two LANs on either side. Each "LAN" can be a single host.

### Topology

```
                    LAN1                        LAN2
                  (192.168.10.0/24)         (192.168.20.0/24)

   ┌──────────┐                  ┌──────────────┐                  ┌──────────┐
   │  host-A  │ eth0      eth1   │              │  eth2     eth0   │  host-B  │
   │          │──────────────────│   router-R   │──────────────────│          │
   │.10/24    │  192.168.10.0/24 │              │  192.168.20.0/24 │ .10/24   │
   └──────────┘                  └──────────────┘                  └──────────┘
                                  .1/24       .1/24
```

### IP plan

| Device | Interface | IP | Default GW |
|--------|-----------|-----|------------|
| host-A | eth0 | 192.168.10.10/24 | 192.168.10.1 |
| router-R | eth1 (LAN1) | 192.168.10.1/24 | — |
| router-R | eth2 (LAN2) | 192.168.20.1/24 | — |
| host-B | eth0 | 192.168.20.10/24 | 192.168.20.1 |

---

## Step 1 — Configure interfaces (on all three nodes)

You can use any persistent method (Netplan, systemd-networkd, `/etc/network/interfaces`). Below are quick `ip` commands; persistent versions follow in Step 4.

**On router-R:**

```bash
# Bring interfaces up and assign IPs
sudo ip link set eth1 up
sudo ip addr add 192.168.10.1/24 dev eth1

sudo ip link set eth2 up
sudo ip addr add 192.168.20.1/24 dev eth2
```

**On host-A:**

```bash
sudo ip link set eth0 up
sudo ip addr add 192.168.10.10/24 dev eth0
```

**On host-B:**

```bash
sudo ip link set eth0 up
sudo ip addr add 192.168.20.10/24 dev eth0
```

---

## Step 2 — Enable IP forwarding on the router

A Linux box does not forward packets by default — it acts like a host. Turn the box into a router with one sysctl:

```bash
# Enable IPv4 forwarding NOW (until reboot)
sudo sysctl -w net.ipv4.ip_forward=1

# Enable IPv6 forwarding too
sudo sysctl -w net.ipv6.conf.all.forwarding=1

# Verify
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
```

### Persistence

```bash
# Create a sysctl drop-in file (read on every boot)
sudo tee /etc/sysctl.d/99-router.conf > /dev/null <<EOF
# Make this host act as an IPv4/IPv6 router
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF

# Reload sysctl from all files
sudo sysctl --system
```

> **Persistence note:** `systemd-sysctl.service` reads `/etc/sysctl.conf` and `/etc/sysctl.d/*.conf` at every boot.

---

## Step 3 — Add static routes on the hosts

Without routes, host-A doesn't know how to reach LAN2. We tell it: "send anything you can't reach directly to router-R."

**On host-A:**

```bash
# Set router-R as the default gateway
sudo ip route add default via 192.168.10.1
#   default        -> the route 0.0.0.0/0 (matches every IP)
#   via 192.168.10.1 -> next-hop is router-R's LAN1 interface
```

**On host-B:**

```bash
sudo ip route add default via 192.168.20.1
```

---

## Step 4 — Verify and understand the routing table

```bash
# Show the kernel routing table
ip route show

# Example output on host-A:
#   default via 192.168.10.1 dev eth0
#   192.168.10.0/24 dev eth0 proto kernel scope link src 192.168.10.10
```

What this means:
- The first entry is your **default route** (used when nothing more specific matches).
- The second entry is a **directly connected route** (no `via`, just `dev`).
- "Longest prefix match" means more specific routes win: a `/24` beats `/0`.

---

## Step 5 — Test connectivity

```bash
# From host-A
ping -c 3 192.168.10.1                                   # router LAN1 (should work — directly connected)
ping -c 3 192.168.20.1                                   # router LAN2 (should work — via default route)
ping -c 3 192.168.20.10                                  # host-B (should work — through the router)

# Useful diagnostic: show the path
traceroute 192.168.20.10
#   First hop: 192.168.10.1 (router-R)
#   Second hop: 192.168.20.10 (host-B)
```

---

## Step 6 — Persistent static routes with Netplan

On host-A, edit `/etc/netplan/04-routes.yaml`:

```yaml
network:
  version: 2
  renderer: networkd

  ethernets:
    eth0:
      addresses: [192.168.10.10/24]
      routes:
        - to: default                # the catch-all 0.0.0.0/0
          via: 192.168.10.1          # next-hop
        - to: 10.99.0.0/16           # another example: a more specific static route
          via: 192.168.10.5
          metric: 100                # lower metric is preferred
      nameservers:
        addresses: [1.1.1.1, 9.9.9.9]
```

Apply:

```bash
sudo chmod 600 /etc/netplan/04-routes.yaml
sudo netplan apply
```

---

## Step 7 — Persistent routes with systemd-networkd

Create `/etc/systemd/network/10-eth0.network`:

```ini
[Match]
Name=eth0

[Network]
Address=192.168.10.10/24
Gateway=192.168.10.1
DNS=1.1.1.1

# Additional static routes
[Route]
Destination=10.99.0.0/16
Gateway=192.168.10.5
Metric=100
```

Apply:

```bash
sudo systemctl enable --now systemd-networkd
sudo networkctl reload
ip route show                                            # confirm the routes are there
```

---

## Step 8 — Floating static route (backup path)

A "floating static" is a route with a higher metric. The kernel installs it but only uses it when a lower-metric route disappears (e.g., because its next-hop interface went down).

```bash
# Primary route via 192.168.10.1, metric 0 (lowest = preferred)
sudo ip route add 10.99.0.0/16 via 192.168.10.1 metric 0

# Backup route via 192.168.10.2, metric 100 (used only if primary fails)
sudo ip route add 10.99.0.0/16 via 192.168.10.2 metric 100

# Verify both are installed
ip route show 10.99.0.0/16
```

When you put `192.168.10.1` down, the kernel reroutes through `192.168.10.2` automatically. (For *fast* failover triggered by upstream failure rather than a local link drop, pair this with [BFD — Lab 28](../28-bfd/README.md).)

---

## Step 9 — Special route types

| Type | Example command | Use |
|------|-----------------|-----|
| **Connected** | (auto when you add an IP) | The subnet of an interface |
| **Specific host** | `ip route add 8.8.8.8/32 via 10.0.0.1` | Single-IP override |
| **Default** | `ip route add default via 10.0.0.1` | Catch-all |
| **Blackhole** | `ip route add blackhole 10.0.99.0/24` | Silently drop traffic |
| **Unreachable** | `ip route add unreachable 10.0.99.0/24` | Drop and send ICMP unreachable |
| **Prohibit** | `ip route add prohibit 10.0.99.0/24` | Drop and send ICMP "admin prohibit" |

---

## Step 10 — Multipath / ECMP (load-balance over two next-hops)

```bash
# One destination, two equal-cost next-hops
sudo ip route add 10.99.0.0/16 \
    nexthop via 192.168.10.1 weight 1 \
    nexthop via 192.168.10.2 weight 1

# The kernel hashes by 5-tuple (src/dst IP, proto, src/dst port) and picks one
ip route show 10.99.0.0/16
```

Persist this in Netplan with `multipath:`:

```yaml
routes:
  - to: 10.99.0.0/16
    via: 192.168.10.1
    metric: 100
  - to: 10.99.0.0/16
    via: 192.168.10.2
    metric: 100
```

(Same metric = ECMP eligible.)

---

## Verification checklist

- [ ] `sysctl net.ipv4.ip_forward` returns `1` on the router
- [ ] `ip route` on host-A shows a `default via` line
- [ ] `ping host-B` from host-A succeeds
- [ ] `traceroute host-B` shows router-R as the first hop
- [ ] After reboot, all routes return automatically
- [ ] Floating-static failover works when primary interface goes down

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Ping to remote LAN fails, no error | Forwarding off on router | `sysctl net.ipv4.ip_forward=1` |
| `Network is unreachable` | No route to destination | Check `ip route get <ip>` |
| Pings reach destination but no reply | Reply has no return route | Add a default route on the destination |
| `RTNETLINK answers: Network is unreachable` | Tried to add route via a gateway not in any connected subnet | Add the connected route first |
| Routes vanish after reboot | Used `ip route add` only (not persistent) | Move to Netplan or systemd-networkd |

---

## Useful diagnostic commands

```bash
ip route                            # show all routes (main table)
ip route show table all             # show every routing table including local
ip route get 8.8.8.8                # show which route would be used for an IP
ip -s link show eth0                # show interface stats (errors, drops)
mtr 192.168.20.10                   # interactive traceroute + ping
ss -tunlp                           # listening sockets (when debugging services)
```

---

## Next steps

- [Lab 06 — NAT/PAT with nftables](../06-nat-pat/README.md) — translate IPs at the gateway
- [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md) — replace static routes with dynamic ones
- [Lab 28 — BFD](../28-bfd/README.md) — sub-second failure detection for floating statics
