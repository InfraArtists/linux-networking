# Lab 08 — RIPv2 with FRRouting (FRR)

## Why this lab matters

**RIPv2 (RFC 2453)** is the simplest dynamic routing protocol you can run. It's almost extinct in production — OSPF, IS-IS, and BGP have replaced it everywhere — but learning RIP teaches you **distance-vector** mechanics: hop count, periodic updates, split horizon, route poisoning. Once you understand why RIP has to do these things, the elegance of link-state protocols (OSPF, IS-IS) clicks into place.

Treat this as a **30-minute learning detour** before [Lab 09 OSPF](../09-ospf-frr/README.md), not as something you'll deploy.

By the end of this lab, you will:
- Run RIPv2 on three FRR routers
- Watch periodic updates on the wire
- See split-horizon and route-poisoning in action
- Understand why RIP is limited to 15 hops

---

## Architecture

We reuse the OSPF triangle from [Lab 09](../09-ospf-frr/README.md) — three Linux routers connected r1↔r2, r1↔r3, r2↔r3.

### Topology

```
              ┌──────┐
              │  r1  │── eth1 ── 10.0.12.0/30 ── eth1 ──┐
              │ 1.1.1.1 /32                              │
              └──┬───┘                                   ▼
                 │                                  ┌──────┐
                 │ eth2 (10.0.13.0/30)              │  r2  │
                 │                                  │ 2.2.2.2 /32
                 ▼                                  └──┬───┘
              ┌──────┐ ◄── eth2 ── 10.0.23.0/30 ──── eth2 ──┘
              │  r3  │
              │ 3.3.3.3 /32
              └──────┘
```

---

## Step 1 — Install FRR and enable ripd

```bash
sudo apt update
sudo apt install -y frr frr-pythontools

# Enable RIP daemon
sudo sed -i 's/^ripd=no/ripd=yes/' /etc/frr/daemons

sudo systemctl restart frr
sudo systemctl enable frr

sudo vtysh -c "show daemons" | grep ripd
```

---

## Step 2 — Configure interfaces

Use any persistent method (Netplan / systemd-networkd / `ip` for testing). Quick `ip` form for **r1**:

```bash
sudo ip addr add 1.1.1.1/32 dev lo
sudo ip link set eth1 up && sudo ip addr add 10.0.12.1/30 dev eth1
sudo ip link set eth2 up && sudo ip addr add 10.0.13.1/30 dev eth2
```

Equivalent on r2 and r3.

---

## Step 3 — Configure RIPv2 on every router

### On r1:

```
sudo vtysh
configure terminal
hostname r1

! Define the RIP process
router rip
 version 2                                      ! RFC 2453 RIPv2 (always use v2; v1 is classful)
 no ipv4-reachability                            ! turn off auto-summary

 ! Network statements: include any subnets RIP should run on AND advertise
 network 10.0.12.0/30
 network 10.0.13.0/30
 network 1.1.1.1/32

 ! Don't send Hellos out the loopback (no neighbors there)
 passive-interface lo

 ! Optional: redistribute connected interfaces (advertise all our local subnets)
 redistribute connected
exit

write memory
```

### On r2 and r3:

Same idea with each router's networks:

**r2:**
```
router rip
 version 2
 no ipv4-reachability
 network 10.0.12.0/30
 network 10.0.23.0/30
 network 2.2.2.2/32
 passive-interface lo
exit
write memory
```

**r3:**
```
router rip
 version 2
 no ipv4-reachability
 network 10.0.13.0/30
 network 10.0.23.0/30
 network 3.3.3.3/32
 passive-interface lo
exit
write memory
```

---

## Step 4 — Verify

```bash
# RIP database (what we know about)
sudo vtysh -c "show ip rip"

# RIP-installed routes in the kernel
sudo vtysh -c "show ip route rip"
ip route                                          # see them in the kernel FIB

# Per-interface state
sudo vtysh -c "show ip rip status"
```

Expected `show ip rip` snippet on r1 (after ~30 seconds):

```
   Network        Next Hop      Metric  From         Tag  Time
R   2.2.2.2/32    10.0.12.2     2       10.0.12.2    0    00:00:25
R   3.3.3.3/32    10.0.13.3     2       10.0.13.3    0    00:00:25
R   10.0.23.0/30  10.0.12.2     2       10.0.12.2    0    00:00:25
                  10.0.13.3     2       10.0.13.3    0    00:00:25
```

Note the **metric** is hop count (2 = one router + one link).

---

## Step 5 — Watch periodic updates on the wire

RIPv2 multicasts updates to **224.0.0.9** (UDP/520) every **30 seconds**:

```bash
sudo tcpdump -i eth1 -nn -v 'udp port 520'
```

Every 30s you'll see Response messages from the neighbor, listing all routes with their metrics. This is the noisy, stateful nature of distance-vector — even when nothing changed, RIP keeps repeating the table.

---

## Step 6 — Test convergence (and see why RIP is slow)

Run a continuous ping from r1 to r3's loopback, then break the direct link:

```bash
# On r1
ping 3.3.3.3                                      # via direct r1↔r3 link

# In another terminal on r1
sudo ip link set eth2 down
```

Observe: pings stop for **up to 180 seconds** (3 lost periodic updates × 60s holddown). This is **RIP's killer flaw** — convergence is glacial. OSPF/IS-IS recover in seconds; with BFD, milliseconds.

Restore:
```bash
sudo ip link set eth2 up
```

---

## Step 7 — Authentication

RIPv2 supports MD5 authentication on the wire:

```
configure terminal
key chain RIP-KEY
 key 1
  key-string SuperSecret
exit
exit

interface eth1
 ip rip authentication mode md5
 ip rip authentication key-chain RIP-KEY
exit

write memory
```

Apply identical keys on the neighbor — mismatched keys = silent dropping.

---

## Step 8 — RIPng (RIP for IPv6)

For IPv6, FRR provides `ripngd`:

```bash
sudo sed -i 's/^ripngd=no/ripngd=yes/' /etc/frr/daemons
sudo systemctl restart frr
```

Configure:
```
router ripng
 network eth1
 network eth2
 redistribute connected
exit
```

---

## Verification checklist

- [ ] `vtysh -c "show daemons"` shows `ripd: running`
- [ ] `show ip rip` lists remote networks within ~60 seconds
- [ ] `tcpdump` shows multicast updates to 224.0.0.9 every 30s
- [ ] Convergence is **slow** (this is expected — RIP property)
- [ ] After reboot, RIP routes return automatically (`/etc/frr/frr.conf`)

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Routes never appear | Mismatched RIP version (v1 vs v2) | Force `version 2` on both sides |
| Routes flap | Auto-summary mixing classful and classless networks | `no ipv4-reachability` (auto-summary off) |
| Updates blocked | Firewall blocking UDP/520 / multicast 224.0.0.9 | Allow UDP/520 |
| 16-hop unreachable | RIP infinity is 16; topology too large | Use OSPF/IS-IS instead |

---

## Why you'll learn OSPF next

| Property | RIPv2 | OSPF |
|----------|-------|------|
| Algorithm | Bellman-Ford (distance-vector) | Dijkstra (link-state) |
| Convergence | 30–180 s | 1–10 s (sub-second with BFD) |
| Max diameter | 15 hops | unlimited |
| Bandwidth-aware | No (hop count) | Yes (cost = ref-bw / link-bw) |
| Hierarchy | None | Areas |
| Production use | Almost none in 2026 | Universal in enterprise |

→ [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md)

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| `ripd` enabled | `/etc/frr/daemons` (`ripd=yes`) |
| RIP config | `/etc/frr/frr.conf` (via `vtysh write memory`) |
| FRR auto-start | `systemctl enable frr` |

---

## Next steps

- [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md) — modern enterprise IGP
- [Lab 10 — IS-IS (FRR)](../10-isis-frr/README.md) — modern SP IGP
- [Lab 11 — BGP (FRR)](../11-bgp-frr/README.md) — inter-domain routing
