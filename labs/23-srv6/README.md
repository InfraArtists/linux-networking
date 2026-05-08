# Lab 23 — SRv6 (Segment Routing over IPv6) on Linux

## Why this lab matters

**Segment Routing** is the modern replacement for MPLS-TE/RSVP-TE: instead of stateful per-flow tunnels, the **ingress encodes the path** as a list of segments inside the packet. Two flavors:
- **SR-MPLS** — uses MPLS labels as segments (compatible with existing MPLS dataplane)
- **SRv6** — uses **IPv6 addresses** as segments, with no MPLS at all

**SRv6 is the place where Linux genuinely leads the industry.** The Linux kernel has had native, first-class SRv6 support since 4.10 (2017), and many SRv6 features (uSID, the End/End.X/End.DT4 endpoint behaviors, even Network Programming) shipped on Linux before they were available on most vendor platforms. If you're learning Segment Routing seriously, Linux is the place to do it.

By the end of this lab, you will:
- Enable SRv6 in the kernel
- Build a 3-router SRv6 network with explicit source-routed paths
- Configure SRv6 endpoint behaviors (`End`, `End.X`)
- Implement an SRv6 L3VPN replacing MPLS

---

## Prerequisites

- IPv6 fluency ([Lab 17](../17-gre-tunnel/README.md) covers basics)
- IGP on Linux ([Lab 09](../09-ospf-frr/README.md) or [Lab 10](../10-isis-frr/README.md))
- Linux kernel **5.10+** (recommend 6.x for full feature set)

---

## SRv6 concepts in 90 seconds

| Term | Meaning |
|------|---------|
| **Segment / SID** | A 128-bit IPv6 address that encodes "what to do next" |
| **SRH** (Segment Routing Header) | IPv6 extension header type 4 carrying the segment list |
| **Locator** | The "network prefix" portion of a SID — routable via the IGP |
| **Function** | The "what to do" portion (End, End.X, End.DT4, etc.) |
| **End** | Basic SR endpoint behavior: decrement SL, look up next SID |
| **End.X** | Endpoint with cross-connect to a specific outgoing interface |
| **End.DT4 / End.DT6** | Decap and lookup in an IPv4/IPv6 VRF (used for L3VPN) |
| **End.DX2 / End.DX4 / End.DX6** | Cross-connect for L2VPN / L3VPN-CE |
| **uSID / G-SID** | Compressed micro-segments: many SIDs in one IPv6 address |

The packet format (simplified):
```
Outer IPv6 header (DA = current SID)
└── Segment Routing Header (SRH)
     ├── Segment List: [SID-3, SID-2, SID-1]
     ├── Segments Left (decremented at each segment)
     └── original payload (IPv4, IPv6, Ethernet, ...)
```

---

## Architecture

Three Linux routers, each with a unique SRv6 **Locator**. We'll source-route a packet from r1 → r3 explicitly via r2.

### Topology

```
                          IS-IS (or OSPF) underlay
                                     │
      ┌──────────┐       ┌──────────┐       ┌──────────┐
      │   r1     │ eth1  │   r2     │ eth2  │   r3     │
      │          │───────│          │───────│          │
      │ locator: │       │ locator: │       │ locator: │
      │ fc00:1:: │       │ fc00:2:: │       │ fc00:3:: │
      │ /48      │       │ /48      │       │ /48      │
      └──────────┘       └──────────┘       └──────────┘

   Each router is allocated a /48 locator that carries all of its SIDs.
   Functions are encoded in lower bits, e.g.:
     - r1's End SID:   fc00:1::1
     - r2's End SID:   fc00:2::1
     - r3's End SID:   fc00:3::1
     - r3's End.DT4:   fc00:3::d4   (decap into IPv4 VRF)
```

---

## Step 1 — Kernel SRv6 prerequisites

```bash
# Verify kernel SRv6 support
sudo sysctl net.ipv6.conf.all.seg6_enabled

# Enable SRv6 globally and per interface
sudo tee /etc/sysctl.d/99-srv6.conf > /dev/null <<EOF
# Enable SRv6 acceptance and processing
net.ipv6.conf.all.seg6_enabled = 1
net.ipv6.conf.default.seg6_enabled = 1
net.ipv6.conf.all.seg6_require_hmac = 0       # 0 = HMAC optional; 1 = required (better)
net.ipv6.conf.eth1.seg6_enabled = 1
net.ipv6.conf.eth2.seg6_enabled = 1
net.ipv6.conf.lo.seg6_enabled = 1

# Enable IPv6 forwarding (these are routers)
net.ipv6.conf.all.forwarding = 1
EOF
sudo sysctl --system
```

---

## Step 2 — Configure IPv6 addressing

**On r1:**
```bash
sudo ip -6 addr add fc00:1::1/128 dev lo                # locator/loopback
sudo ip link set eth1 up
sudo ip -6 addr add 2001:db8:12::1/64 dev eth1          # r1↔r2 link
```

**On r2:**
```bash
sudo ip -6 addr add fc00:2::1/128 dev lo
sudo ip link set eth1 up
sudo ip -6 addr add 2001:db8:12::2/64 dev eth1
sudo ip link set eth2 up
sudo ip -6 addr add 2001:db8:23::2/64 dev eth2
```

**On r3:**
```bash
sudo ip -6 addr add fc00:3::1/128 dev lo
sudo ip link set eth2 up
sudo ip -6 addr add 2001:db8:23::3/64 dev eth2
```

---

## Step 3 — Run an IGP for locator reachability

You need every router to be able to reach every other router's locator. Easiest: OSPFv3 or IS-IS.

Quick OSPFv3 on **r1** (FRR):

```
sudo vtysh
configure terminal
hostname r1
router ospf6
 ospf6 router-id 1.1.1.1
 interface eth1 area 0
 interface lo area 0
exit
write memory
```

Same on r2/r3 with their router-IDs and interfaces. Verify each box can ping every locator:
```bash
ping6 fc00:3::1
```

---

## Step 4 — Manually program an SRv6 source route

Without any control plane, you can install an SR policy directly with `ip`. From **r1**, encapsulate any packet to fc00:3::1 inside an SRv6 outer header that lists `[fc00:2::1, fc00:3::1]`:

```bash
# Push an SRH with two segments onto traffic toward fc00:3::1
sudo ip -6 route add fc00:3::1/128 \
    encap seg6 mode encap segs fc00:2::1,fc00:3::1 \
    dev eth1
#   encap seg6     -> we're encapsulating IPv6 with an SRH
#   mode encap     -> add a NEW outer IPv6 header (vs. 'inline' which inserts SRH only)
#   segs A,B,C     -> ordered list (DA traverses last to first when SL counts down)
#   dev eth1       -> outgoing interface
```

Now ping fc00:3::1 — and observe on the wire:

```bash
ping6 -c 3 fc00:3::1
```

Capture on r2's eth2 (egress toward r3):

```bash
sudo tcpdump -i eth2 -nn -e ip6 and proto 43
```

You'll see an IPv6 packet with **next-header 43** (SRH) — the segment routing happened in the kernel.

---

## Step 5 — Define an SRv6 endpoint behavior on r2 (`End`)

For r2 to *act as* a transit segment endpoint (decrement SL, advance to next SID), program a **local SID** with the `End` behavior:

```bash
# r2: install End behavior at fc00:2::1
sudo ip -6 route add fc00:2::1 encap seg6local action End dev lo
#   encap seg6local action End  -> kernel processes incoming SRv6 packets
#                                  whose DA matches this SID by:
#                                  1. decrement Segments Left
#                                  2. update DA to next SID
#                                  3. forward
```

Verify the SID is installed:
```bash
ip -6 route show table all | grep -i seg6local
```

---

## Step 6 — Configure `End.X` (cross-connect) on r2

`End.X` is `End` plus "send out a specific interface to a specific neighbor" — used in fast-reroute and explicit TE.

```bash
# r2: cross-connect to r3 via eth2
sudo ip -6 route add fc00:2::a01 encap seg6local action End.X nh6 2001:db8:23::3 dev lo
#   nh6 <addr>  -> the IPv6 next-hop to forward to
```

Now an SRv6 packet with `fc00:2::a01` in its segment list will be forced out via the r3 link, no IGP lookup needed.

---

## Step 7 — Configure `End.DT4` for SRv6 L3VPN

This is the **SRv6 replacement for MPLS L3VPN**. The egress PE binds an SRv6 SID to a customer VRF, decaps incoming SRv6 packets, and looks up the inner IPv4 in that VRF.

**On r3 (egress PE):**

```bash
# 1. Create a customer VRF (see Lab 07)
sudo ip link add cust-a type vrf table 100
sudo ip link set cust-a up

# 2. Add the customer-facing interface to the VRF
sudo ip link set eth0 master cust-a               # eth0 = customer-facing on r3
sudo ip addr add 10.10.20.1/24 dev eth0

# 3. Bind an SRv6 SID to this VRF for End.DT4 behavior
sudo ip -6 route add fc00:3::d4 \
    encap seg6local action End.DT4 vrftable 100 dev lo
#   action End.DT4 vrftable 100
#       -> kernel decapsulates the IPv6+SRH wrapper and does an IPv4 lookup
#          in routing table 100 (i.e., VRF cust-a)
```

**On r1 (ingress PE):**

```bash
# 1. Same VRF on this side
sudo ip link add cust-a type vrf table 100
sudo ip link set cust-a up
sudo ip link set eth0 master cust-a
sudo ip addr add 10.10.10.1/24 dev eth0

# 2. Static route inside cust-a: send the remote customer subnet via SRv6
sudo ip route add 10.10.20.0/24 vrf cust-a \
    encap seg6 mode encap segs fc00:3::d4 dev eth1
#   The "next stop" SID is fc00:3::d4 — r3 will see that, run End.DT4,
#   strip the SRv6 wrapper, and route in cust-a's table.
```

Test from a customer host on r1's side (10.10.10.10) to r3's side (10.10.20.10):
```bash
ping -c 3 10.10.20.10
```

You've just done multi-tenant routing **without MPLS** — pure IPv6 SRv6.

---

## Step 8 — Run FRR with IS-IS Segment Routing extensions

For real deployments, the SIDs and locators are advertised by the IGP (IS-IS or OSPF). FRR supports IS-IS-SR.

```
sudo vtysh
configure terminal

router isis CORE
 net 49.0001.0010.0100.1001.00
 is-type level-2-only
 metric-style wide

 ! ──── SRv6 advertisement ────
 segment-routing srv6
  locator main
   prefix fc00:1::/48
   block-len 32
   node-len 16
   func-bits 16
  exit
 exit
exit

interface eth1
 ip router isis CORE
 ipv6 router isis CORE
exit

write memory
```

Configure equivalents on r2 and r3 with their own locators. Verify SR programming:

```bash
sudo vtysh -c "show segment-routing srv6 locator"
sudo vtysh -c "show isis database detail"            # look for SR sub-TLVs
```

---

## Step 9 — TI-LFA fast reroute (preview)

With SR-IS-IS, FRR can compute Topology-Independent Loop-Free Alternates — sub-50 ms reroute around any link failure, no RSVP-TE required.

```
router isis CORE
 fast-reroute ti-lfa
exit
```

When a link fails, the kernel installs a backup path encoded as an additional segment list pre-computed by FRR.

---

## Step 10 — Inspect everything

```bash
# Local SIDs (the things WE process)
ip -6 route show table all | grep seg6local

# Outbound encap routes (the things WE push SRH on)
ip -6 route show | grep "encap seg6"
ip route show vrf cust-a | grep "encap seg6"

# Capture SRv6 packets
sudo tcpdump -i eth1 -nn 'ip6 and ip6[6] = 43'      # next-header 43 = SRH

# Live session statistics
ip -s -6 route show
```

---

## Verification checklist

- [ ] `sysctl net.ipv6.conf.all.seg6_enabled` is 1
- [ ] Locators reachable via IGP between all routers
- [ ] `ip -6 route show | grep seg6` shows your encap policies
- [ ] Pinging the destination via an SRv6-encap'd route succeeds
- [ ] `tcpdump` shows next-header 43 (SRH) on the wire
- [ ] Local `End` SIDs decrement SL correctly (capture two hops)
- [ ] End.DT4 decap delivers traffic to the right VRF
- [ ] After reboot, all SRv6 routes and SIDs are reinstalled

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `RTNETLINK answers: Operation not supported` on `encap seg6` | Kernel too old or `ipv6` module not loaded | Need 4.10+; verify `modprobe ipv6` |
| Packets sent but no replies | `seg6_enabled` not set on receive interface | `sysctl net.ipv6.conf.<iface>.seg6_enabled=1` |
| `tcpdump` shows IPv6 packets but no SRH | Used `mode inline` instead of `encap` | `mode encap` adds an outer IPv6+SRH; `inline` only inserts SRH |
| End.DT4 not decapsulating | Wrong `vrftable` number | Match the routing table number used by the VRF |
| HMAC failures | `seg6_require_hmac=1` but no HMAC keys | Set the sysctl to 0 for testing, then add keys with `ip seg6 hmac` |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| Kernel sysctls | `/etc/sysctl.d/99-srv6.conf` |
| Static SRv6 routes | systemd-networkd `[Route]` blocks (kernel 5.10+) or a one-shot systemd `ExecStart` script |
| FRR SR-IS-IS / SR-OSPF | `/etc/frr/frr.conf` |
| VRFs | systemd-networkd `.netdev` (Kind=vrf) |

For static SRv6 routes via systemd-networkd, here's the syntax (in `.network` file):

```ini
[Route]
Destination=10.10.20.0/24
SRType=encap
SRSegments=fc00:3::d4
Table=100
```

---

## When SRv6 vs. MPLS?

| Choose SRv6 when... | Choose MPLS when... |
|---------------------|---------------------|
| You're greenfield IPv6 / dual-stack | You have a large existing MPLS deployment |
| You want pure IPv6 control plane | You need vendor interop with older gear |
| You want kernel-native (Linux/SONiC) | You're on legacy ASICs without SRv6 support |
| You need built-in IPv6 ECMP, anycast, multicast | You need the absolute lowest header overhead |

---

## Next steps

- [Lab 22 — MPLS L3VPN](../22-mpls-l3vpn/README.md) — same problem, MPLS solution
- [Lab 10 — IS-IS](../10-isis-frr/README.md) — typical SRv6 IGP
- [Lab 28 — BFD](../28-bfd/README.md) — sub-second SR convergence
- [Lab 24 — EVPN-VXLAN](../24-evpn-vxlan/README.md) — alternative DC overlay
