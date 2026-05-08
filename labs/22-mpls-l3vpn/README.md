# Lab 22 — MPLS L3VPN with FRR

## Why this lab matters

**MPLS L3VPN (RFC 4364)** is the most widely deployed multi-tenant routing technology on the planet. Every Tier-1 ISP uses it to carry thousands of customer VRFs over a shared MPLS backbone. Each customer's routes stay completely isolated; they can use overlapping IP space; and the only configuration change when adding a new customer is on the **PE (Provider Edge)** router — the **P (Provider)** core routers know nothing about customer prefixes.

This is the canonical use case where MPLS labels truly shine: an outer "transport" label gets you to the right PE; an inner "VPN" label tells that PE which VRF the packet belongs to.

By the end of this lab, you will:
- Build a 3-router L3VPN: 2 PEs + 1 P (or skip the P with a 2-router minimal version)
- Configure VRFs and Route Distinguishers / Route Targets
- Run MP-BGP VPNv4 between PEs to exchange customer routes
- Verify end-to-end customer connectivity

---

## Prerequisites

- [Lab 07 — VRF](../07-vrf/README.md) — you must understand Linux VRFs first
- [Lab 21 — MPLS + LDP](../21-mpls-ldp/README.md) — the underlying MPLS core
- [Lab 11 — BGP](../11-bgp-frr/README.md) — MP-BGP is the L3VPN signaling protocol

---

## Architecture

We'll use a minimal **PE1 ↔ P ↔ PE2** topology. Each PE has one customer (let's call them Customer-A and Customer-B), in their own VRFs.

### Topology

```
              ┌──────┐ MPLS    ┌──────┐  MPLS    ┌──────┐
              │  PE1 │────────│   P   │─────────│  PE2 │
              │      │ eth1   │      │ eth2     │      │
              └──┬───┘        └──────┘          └──┬───┘
                 │ eth2                            │ eth2
                 │                                  │
              ┌──┴───┐                          ┌──┴───┐
              │CE1-A │ (Customer A)             │CE2-A │ (Customer A)
              │10.10 │                          │10.10 │
              │.10.0 │ ──── VRF "cust-a" ──────│.20.0 │
              │ /24  │                          │ /24  │
              └──────┘                          └──────┘

   Customer A: 10.10.10.0/24 (PE1 side) <-> 10.10.20.0/24 (PE2 side)
   The P router sees no customer routes — only LDP labels and BGP next-hops.

   IP plan:
   PE1 lo: 1.1.1.1     P lo: 4.4.4.4     PE2 lo: 2.2.2.2
   PE1<->P: 10.0.14.0/30          P<->PE2: 10.0.42.0/30
   CE1-A: 10.10.10.10/24          CE2-A: 10.10.20.10/24
```

---

## Step 1 — Set up the MPLS core (PE1, P, PE2)

Follow [Lab 21](../21-mpls-ldp/README.md) on all three core routers — OSPF + LDP between them, MPLS kernel enabled.

Quick verification before continuing:

```bash
# On PE1 — should reach PE2's loopback through MPLS
sudo vtysh -c "show ip route 2.2.2.2"        # via P, with encap mpls
ping -c 2 2.2.2.2
sudo vtysh -c "show mpls ldp neighbor"        # OPERATIONAL on both directions
```

---

## Step 2 — Enable BGP on the PEs

```bash
sudo sed -i 's/^bgpd=no/bgpd=yes/' /etc/frr/daemons
sudo systemctl restart frr
```

---

## Step 3 — Create the customer VRF on PE1

```
sudo vtysh
configure terminal
hostname PE1

! Define the VRF in the kernel + FRR
vrf cust-a
 vni 0                                         ! 0 = VRF without VXLAN
exit

! Bind the customer-facing interface to the VRF
interface eth2
 ip address 10.10.10.1/24
 ! Move into VRF using zebra:
 ip vrf forwarding cust-a
exit

! BGP for the VRF
router bgp 65000 vrf cust-a
 ! ─────────── L3VPN attributes ───────────
 rd vpn export 65000:1                          ! Route Distinguisher (makes prefix unique in MP-BGP)
 rt vpn both 65000:1                            ! Route Target (controls import/export)
 import vpn                                     ! pull VPNv4 routes with matching RT
 export vpn                                     ! push our VRF routes as VPNv4

 address-family ipv4 unicast
  redistribute connected                        ! advertise the customer subnet into BGP
 exit-address-family

 ! ─────────── PE-CE BGP would go here if used; we use static for simplicity ───────────
exit

write memory
```

Also configure the kernel VRF (in case it doesn't already exist):

```bash
# In another shell on PE1
sudo ip link add cust-a type vrf table 100
sudo ip link set cust-a up
sudo ip link set eth2 master cust-a
sudo ip link set eth2 up
sudo ip addr add 10.10.10.1/24 dev eth2
```

---

## Step 4 — Same on PE2 (for the other customer site)

```
sudo vtysh
configure terminal
hostname PE2

vrf cust-a
 vni 0
exit

interface eth2
 ip address 10.10.20.1/24
 ip vrf forwarding cust-a
exit

router bgp 65000 vrf cust-a
 rd vpn export 65000:1
 rt vpn both 65000:1                            ! same RT as PE1 → routes match
 import vpn
 export vpn
 address-family ipv4 unicast
  redistribute connected
 exit-address-family
exit

write memory
```

Kernel side on PE2:
```bash
sudo ip link add cust-a type vrf table 100
sudo ip link set cust-a up
sudo ip link set eth2 master cust-a
sudo ip addr add 10.10.20.1/24 dev eth2
sudo ip link set eth2 up
```

---

## Step 5 — Configure MP-BGP between PE1 and PE2

iBGP between the PEs (within AS 65000), exchanging VPNv4 prefixes:

**On PE1:**

```
configure terminal

router bgp 65000
 bgp router-id 1.1.1.1
 no bgp default ipv4-unicast

 neighbor 2.2.2.2 remote-as 65000
 neighbor 2.2.2.2 update-source lo
 neighbor 2.2.2.2 description "iBGP MP-BGP to PE2"

 ! ──── VPNv4 address family carries L3VPN routes ────
 address-family ipv4 vpn
  neighbor 2.2.2.2 activate
 exit-address-family

 ! Loopback reachability via OSPF (already from Lab 21)
exit

write memory
```

**On PE2:** mirror image with `neighbor 1.1.1.1`.

---

## Step 6 — Static-route customer subnets into the VRF (or run PE-CE BGP)

For simplicity we'll redistribute the connected interface, which gives us 10.10.10.0/24 from PE1 and 10.10.20.0/24 from PE2 in the cust-a VRF.

If you want the realistic eBGP-PE-CE setup, on PE1:

```
router bgp 65000 vrf cust-a
 neighbor 10.10.10.10 remote-as 65010            ! eBGP with the customer's CE
 address-family ipv4 unicast
  neighbor 10.10.10.10 activate
 exit-address-family
```

And on the CE side (any routing daemon).

---

## Step 7 — Verify VPNv4 exchange

```bash
# On PE1
sudo vtysh -c "show bgp ipv4 vpn"
```

Expected:
```
BGP table version is X
Network                 Next Hop      Metric  LocPrf  Weight  Path
Route Distinguisher: 65000:1
*>  10.10.10.0/24       0.0.0.0       0       100     32768   ?           <- our local
*>i 10.10.20.0/24       2.2.2.2       0       100     0       ?           <- from PE2
```

Note the `i` (iBGP-learned) and the RT-matched prefix.

VRF-level routes:

```bash
sudo vtysh -c "show ip route vrf cust-a"
```

You should see:
```
B>* 10.10.20.0/24 [200/0] via 2.2.2.2 (recursive), label 16
```

The `label 16` is the **VPN label** the egress PE allocated. The kernel will also push the **transport label** from LDP to reach 2.2.2.2.

---

## Step 8 — End-to-end customer test

Set up a simple "CE":

```bash
# On CE1-A (a host attached to PE1's eth2 LAN)
sudo ip addr add 10.10.10.10/24 dev eth0
sudo ip route add default via 10.10.10.1
```

```bash
# On CE2-A
sudo ip addr add 10.10.20.10/24 dev eth0
sudo ip route add default via 10.10.20.1
```

Then from CE1-A:

```bash
ping -c 5 10.10.20.10                           # cross-site through L3VPN
```

It should succeed. On the wire (PE1→P link), capture the labeled traffic:

```bash
sudo tcpdump -i eth1 -nn -e mpls
# You'll see TWO labels: outer (LDP transport) + inner (VPN label)
```

---

## Step 9 — Hub-and-spoke VPN (advanced)

Want a single "hub" customer site that everyone communicates through (typical extranet)? Use **asymmetric RTs**:

```
! Hub PE
router bgp 65000 vrf cust-hub
 rd vpn export 65000:99
 rt vpn import 65000:1                           ! imports from spokes
 rt vpn export 65000:99                          ! exports as 99
exit

! Spoke PE
router bgp 65000 vrf cust-spoke
 rd vpn export 65000:1
 rt vpn import 65000:99                          ! only imports from hub
 rt vpn export 65000:1                           ! exports its own RT
exit
```

Spoke ↔ spoke is impossible because their RTs don't match each other — only the hub.

---

## Step 10 — Adding another customer (Customer B)

Add VRF `cust-b` on both PEs with **different** RD/RT:

```
vrf cust-b
exit

router bgp 65000 vrf cust-b
 rd vpn export 65000:2
 rt vpn both 65000:2                              ! totally separate from cust-a
 import vpn
 export vpn
 address-family ipv4 unicast
  redistribute connected
 exit-address-family
exit
```

Now `cust-a` and `cust-b` cannot see each other — exactly the multi-tenant isolation guarantee of L3VPN.

---

## Step 11 — Inter-AS L3VPN (Option A/B/C)

For multiple service providers, three RFC-defined options:

| Option | Description | Use case |
|--------|-------------|----------|
| **A** — back-to-back VRF | Each ASBR runs a VRF and eBGP within it | Simplest, no MPLS between ASes |
| **B** — eBGP VPNv4 ASBRs | ASBRs swap labels, forward VPNv4 directly | Most common in carrier interconnect |
| **C** — multi-hop eBGP labeled unicast | Loopback reachability across both ASes | Large carrier mesh |

FRR supports all three; production deployment is beyond this lab.

---

## Verification checklist

- [ ] MPLS core (Lab 21) is `OPERATIONAL` first
- [ ] `vtysh -c "show bgp ipv4 vpn summary"` shows session `Established`
- [ ] `show bgp ipv4 vpn` lists prefixes from both PEs with the right RD
- [ ] `show ip route vrf cust-a` shows remote subnets with `label X`
- [ ] CE-to-CE ping across the MPLS core works
- [ ] `tcpdump -e mpls` shows two-label stack (transport + VPN)
- [ ] After reboot, customer connectivity restores automatically

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| VPNv4 session doesn't come up | `address-family ipv4 vpn` not activated | `neighbor X activate` under VPN AF |
| Routes received but not in VRF | RT mismatch | `rt vpn both` must match between PEs |
| VRF route present but ping fails | Kernel VRF not actually created | `ip link show type vrf`; add VRF + enslave interface |
| MPLS forwarding broken | Kernel MPLS not enabled on transit ifaces | `sysctl net.mpls.conf.<iface>.input=1` |
| Two labels expected, only one seen | LDP not up between PE↔P | Recheck Lab 21 prerequisites |
| Customer A can see Customer B routes | Same RT used for both! | Use distinct RTs per customer |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| Kernel VRF | systemd-networkd `.netdev` (Kind=vrf) — see Lab 07 |
| Kernel MPLS | `/etc/sysctl.d/99-mpls.conf` + `/etc/modules-load.d/mpls.conf` |
| OSPF + LDP + BGP config | `/etc/frr/frr.conf` |
| FRR daemons | `/etc/frr/daemons` (zebra, ospfd, ldpd, bgpd = yes) |

---

## Next steps

- [Lab 23 — SRv6 / Segment Routing](../23-srv6/README.md) — modern alternative using IPv6 instead of MPLS
- [Lab 24 — EVPN-VXLAN](../24-evpn-vxlan/README.md) — modern L2/L3 multi-tenant overlay
- [Lab 28 — BFD](../28-bfd/README.md) — sub-second VPN convergence
- [Lab 29 — RPKI](../29-rpki/README.md) — security for inter-domain routing
