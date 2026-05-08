# Lab 25 — Multicast Routing (PIM-SM) with FRR

## Why this lab matters

**Multicast** delivers a single packet to many receivers without the source needing to know who they are or sending duplicate copies — used heavily for IPTV, financial market data feeds, video conferencing, IGMP-aware streaming, NTP/PTP, and storage replication. Routing multicast across networks requires **PIM (Protocol Independent Multicast)** between routers and **IGMP** between hosts and their first-hop router.

Linux supports both ends: **`pimd`** in FRR for PIM-SM/SSM/BSR/MSDP, and the kernel's native IGMP/MLD for the host side.

By the end of this lab, you will:
- Build a 3-router PIM-SM domain
- Configure a Rendezvous Point (RP)
- Watch (\*,G) and (S,G) state form as a host joins a group
- Send actual multicast traffic and verify forwarding

---

## Multicast concepts in 60 seconds

| Term | Meaning |
|------|---------|
| **Group address** | An IP in `224.0.0.0/4` (e.g., `239.1.1.1`) that represents a "channel" |
| **IGMP** | How hosts tell their local router "I want this group" (v1/v2/v3) |
| **PIM** | How routers between sender and receivers build the distribution tree |
| **PIM-SM** | Sparse Mode: receivers explicitly join; uses an RP for rendezvous |
| **PIM-SSM** | Source-Specific Multicast: no RP needed; sender pre-known |
| **RP (Rendezvous Point)** | Router that knows about active sources (sparse-mode only) |
| **(\*,G)** | "Any source, group G" — initial join state via the RP |
| **(S,G)** | "Source S sending to group G" — the optimal shortest-path tree |
| **RPF (Reverse Path Forwarding)** | Anti-loop: only accept multicast on the interface the unicast route to the source uses |

---

## Architecture

Three Linux routers in a triangle (same as [Lab 09 OSPF](../09-ospf-frr/README.md)). r2 will be the RP. A sender hangs off r1; a receiver hangs off r3.

### Topology

```
                              source                receiver
                                │                       │
                              eth0                    eth0
                            ┌───┴────┐             ┌───┴────┐
                            │  r1    │ ─ OSPF ─    │  r3    │
                            │        │             │        │
                            └───┬────┘             └───┬────┘
                              eth1                   eth2
                                │                     │
                                │   ┌──────┐         │
                                └───│  r2  │─────────┘
                                    │ (RP) │
                                    └──────┘

   Multicast group: 239.1.1.1
   RP: 2.2.2.2 (r2's loopback)
```

### IP plan

| Router | Loopback | Roles |
|--------|----------|-------|
| r1 | 1.1.1.1/32 | First-hop router (DR) for the source |
| r2 | 2.2.2.2/32 | RP for 239.0.0.0/8 |
| r3 | 3.3.3.3/32 | Last-hop router (DR) for the receiver |

(Reuse the addresses from Lab 09: `10.0.12.0/30`, `10.0.13.0/30`, `10.0.23.0/30`.)

---

## Step 1 — Install FRR and enable required daemons

```bash
sudo apt update
sudo apt install -y frr frr-pythontools

# We need OSPF (or any IGP — for unicast reachability/RPF) AND PIM
sudo sed -i 's/^ospfd=no/ospfd=yes/' /etc/frr/daemons
sudo sed -i 's/^pimd=no/pimd=yes/'   /etc/frr/daemons

sudo systemctl restart frr
sudo systemctl enable frr
sudo vtysh -c "show daemons"
```

---

## Step 2 — Enable multicast forwarding in the kernel

```bash
sudo tee /etc/sysctl.d/99-multicast.conf > /dev/null <<EOF
# Enable multicast forwarding
net.ipv4.conf.all.mc_forwarding = 1
net.ipv4.conf.default.mc_forwarding = 1
EOF
sudo sysctl --system
```

---

## Step 3 — Configure OSPF (unicast underlay)

We need unicast routing for **RPF checks** and to reach the RP. Quick OSPF config (full walk-through in [Lab 09](../09-ospf-frr/README.md)):

On every router (adjust IDs):
```
sudo vtysh
configure terminal
router ospf
 ospf router-id <X.X.X.X>
 network 10.0.0.0/8 area 0
 network 1.1.1.1/32 area 0
 passive-interface lo
exit
write memory
```

Verify cross-router loopback reachability:
```bash
ping 2.2.2.2 ; ping 3.3.3.3
```

---

## Step 4 — Enable PIM-SM globally

On all three routers:

```
configure terminal

! Define the RP for 239.0.0.0/8 — r2's loopback
ip pim rp 2.2.2.2 239.0.0.0/8

! Enable PIM-SM on every interface that may carry multicast
interface eth1
 ip pim                                    ! enable PIM
 ip igmp                                   ! accept IGMP from hosts (only needed on host-facing ifaces)
 ip pim hello 1 3                          ! optional: aggressive Hellos for fast convergence
exit

interface eth2
 ip pim
exit

interface lo
 ip pim
 ip pim use-source 1.1.1.1                 ! 2.2.2.2 on r2, 3.3.3.3 on r3
exit

write memory
```

> **Why `ip igmp` on the host-facing interfaces?** PIM is router-to-router; IGMP is host-to-router. Enable IGMP only where hosts will join groups.

---

## Step 5 — Verify PIM neighbors

```bash
sudo vtysh -c "show ip pim neighbor"
```

Expected:
```
Interface  Neighbor       Uptime    Holdtime  DR Pri
eth1       10.0.12.2      00:01:00  105       1
eth2       10.0.13.3      00:01:00  105       1
```

---

## Step 6 — Verify the RP and BSR (if running)

```bash
sudo vtysh -c "show ip pim rp-info"
```

Should show:
```
RP            Group      Source     Group-Type  iif  ...
2.2.2.2       239.0.0.0/8  Static    ASM         eth1
```

`Source: Static` because we configured the RP statically. For dynamic discovery, use BSR:

```
ip pim bsr-candidate eth1                    ! candidate BSR
ip pim rp-candidate eth1 group-list 239.0.0.0/8
```

---

## Step 7 — Generate multicast traffic and join

We'll use `iperf` (or `socat`) for the source and `smcroute`/`iperf` for the receiver.

**Install:**
```bash
# On all hosts
sudo apt install -y iperf socat
```

**Receiver (host attached to r3):**

```bash
# Join group 239.1.1.1 and listen
iperf -s -u -B 239.1.1.1 -i 1
#   -s            -> server (receiver) mode
#   -u            -> UDP
#   -B 239.1.1.1  -> bind to multicast group (joins it via IGMP)
#   -i 1          -> report every 1 second
```

When iperf binds to the group, the kernel sends an **IGMPv3 membership report** out the receiver's NIC. r3 sees it and creates `(*, 239.1.1.1)` state.

**Source (host attached to r1):**

```bash
iperf -c 239.1.1.1 -u -T 32 -t 30 -b 1M
#   -c GROUP    -> client (sender) mode
#   -T 32       -> TTL = 32 (multicast often defaults to 1; raise it)
#   -t 30       -> send for 30 seconds
#   -b 1M       -> 1 Mbps
```

---

## Step 8 — Inspect mroute state

**On r1 (FHR):**
```bash
sudo vtysh -c "show ip mroute"
```

Expected (after traffic flows):
```
Source       Group        Proto  Input  Output     TTL  Uptime
10.10.10.10  239.1.1.1    PIM    eth0   eth1       1    00:00:30
```

**On r2 (RP):**
```bash
sudo vtysh -c "show ip mroute"
```

You'll see the (\*, G) entry while the receiver is joining via shared tree, then it switches to (S, G) once the SPT threshold is crossed.

**On r3 (LHR):**
```bash
sudo vtysh -c "show ip igmp groups"
sudo vtysh -c "show ip mroute"
```

Verify with `tcpdump`:
```bash
sudo tcpdump -i any -n host 239.1.1.1
```

---

## Step 9 — Switch to PIM-SSM (no RP needed)

For modern deployments, **SSM** is preferred — receivers specify the source explicitly, eliminating the RP.

```
configure terminal
ip pim ssm prefix-list MY-SSM-PREFIX-LIST

ip prefix-list MY-SSM-PREFIX-LIST seq 10 permit 232.0.0.0/8

write memory
```

Receivers must use IGMPv3 with source-specific joins (most modern OSes do this when an app uses `IP_ADD_SOURCE_MEMBERSHIP`).

---

## Step 10 — Anycast RP + MSDP (resilience)

To remove the RP single-point-of-failure, deploy **anycast RP**: two routers with the **same loopback IP** (the RP IP), syncing source state via **MSDP**.

On both RP candidates:
```
ip pim rp 2.2.2.2 239.0.0.0/8
ip pim use-source 2.2.2.2

ip msdp peer <other-rp-loopback> source 2.2.2.2
```

Pings from receivers go to whichever RP is closest by IGP. MSDP exchanges (S,G) state between them so both know all active sources.

---

## Step 11 — IGMP snooping at L2

If your hosts share an L2 segment via a Linux bridge, enable IGMP snooping so the bridge only forwards multicast out ports that joined:

```bash
# Enable on existing bridge
sudo ip link set br0 type bridge mcast_snooping 1
sudo ip link set br0 type bridge mcast_querier 1
```

For persistence (systemd-networkd):
```ini
[Bridge]
MulticastSnooping=yes
MulticastQuerier=yes
```

---

## Step 12 — Persistence

All of the FRR PIM/IGMP config saves to `/etc/frr/frr.conf` via `vtysh write memory`. Kernel multicast forwarding is persisted via `/etc/sysctl.d/99-multicast.conf`. After reboot:

```bash
sudo vtysh -c "show ip pim neighbor"           # neighbors back up
sudo vtysh -c "show ip pim rp-info"            # RP info still there
```

---

## Verification checklist

- [ ] `vtysh -c "show daemons"` shows `pimd: running`
- [ ] `show ip pim neighbor` shows all expected adjacencies
- [ ] `show ip pim rp-info` shows the RP
- [ ] Receiver join produces an `(*, 239.1.1.1)` mroute on r3
- [ ] Active flow produces `(S, G)` entries on r1 and r2/r3
- [ ] Receiver actually sees iperf data (not 0 Mbps)
- [ ] `tcpdump` shows multicast traffic on the egress interfaces
- [ ] After reboot, joins/sources reconverge

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| No PIM neighbors | `ip pim` missing on the interface | Add it; PIM is per-interface, not global |
| Traffic on FHR but doesn't reach RP | OSPF (RPF) not converged | `show ip route 1.1.1.1` (the source IP) on r2 |
| Traffic to receiver is 0 Mbps | iperf default TTL=1 | `-T 32` on the sender |
| Group joined but no traffic | RP not configured on receiver router | Every router needs `ip pim rp ...` for the same group |
| `(*,G)` exists, no `(S,G)` | SPT threshold not crossed yet | Default is "switch immediately"; see `ip pim spt-threshold` |
| IGMP joins not seen on bridge | IGMP snooping disabled with no querier | `mcast_querier 1` on the bridge or use a real router |

---

## Useful commands

```bash
# All PIM/IGMP/mroute state
sudo vtysh -c "show ip pim interface"
sudo vtysh -c "show ip pim state"
sudo vtysh -c "show ip pim secondary"        # asserts/elections
sudo vtysh -c "show ip mroute count"          # packet counts per (S,G)

# Kernel-level
ip mroute show
ip maddr show
sudo cat /proc/net/ip_mr_cache               # raw multicast forwarding cache
```

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| `pimd` enabled | `/etc/frr/daemons` |
| Multicast forwarding | `/etc/sysctl.d/99-multicast.conf` |
| PIM/IGMP config | `/etc/frr/frr.conf` |
| Bridge IGMP snooping | systemd-networkd `[Bridge] MulticastSnooping=yes` |

---

## Next steps

- [Lab 24 — EVPN-VXLAN](../24-evpn-vxlan/README.md) — multicast over an EVPN fabric
- [Lab 17 — GRE](../17-gre-tunnel/README.md) — multicast over GRE for inter-site delivery
- [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md) — required for PIM RPF
