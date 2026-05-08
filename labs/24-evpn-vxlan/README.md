# Lab 24 — EVPN-VXLAN with FRR (Modern Data-Center Fabric)

## Why this lab matters

[VXLAN by itself](../20-vxlan/README.md) gives you the data plane for stretched L2 — but you have to maintain MAC tables and flood lists by hand or with multicast. **EVPN (Ethernet VPN, RFC 7432)** is a **BGP-based control plane** that distributes MAC and IP bindings between VTEPs automatically. Combined with VXLAN's data plane, EVPN-VXLAN is the modern standard for:
- Spine-leaf data-center fabrics
- Multi-tenant cloud overlays
- DCI (Data-Center Interconnect)
- Replacing legacy STP-based L2 networks

EVPN on Linux is **production-ready** and powers Cumulus Linux, NVIDIA SONiC, and many cloud DC fabrics. FRR is the reference open-source implementation.

By the end of this lab, you will:
- Build a small spine-leaf fabric with BGP underlay
- Add EVPN as the overlay control plane
- Stretch a VLAN across two leaves with MAC mobility
- Persist everything

---

## Architecture

We need **3 routers**: 1 spine and 2 leaves. Each leaf has a "host" hanging off it. Both hosts will be in the same overlay VLAN.

### Topology

```
                          ┌────────────┐
                          │   spine1   │
                          │ 10.0.0.1   │
                          │ AS 65000   │
                          └─┬────────┬─┘
                            │        │
                       eth1 │        │ eth2
                            │        │
                            ▼        ▼
                       ┌────────┐  ┌────────┐
                       │ leaf1  │  │ leaf2  │
                       │ 10.0.0.2│  │ 10.0.0.3│
                       │ AS 65001│  │ AS 65002│
                       └────┬───┘  └───┬────┘
                            │           │
                          eth2         eth2
                            │           │
                       ┌────┴───┐  ┌────┴───┐
                       │ host1  │  │ host2  │
                       │10.99.99│  │10.99.99│
                       │  .10/24│  │  .20/24│
                       └────────┘  └────────┘

   Underlay: BGP unnumbered between spine and leaves
   Overlay:  VXLAN VNI 100 = VLAN 100
   Goal:     host1 and host2 ping each other as if on the same switch
```

### IP plan

| Element | IP / Value |
|---------|------------|
| spine1 loopback | 10.0.0.1/32, AS 65000 |
| leaf1 loopback | 10.0.0.2/32, AS 65001 |
| leaf2 loopback | 10.0.0.3/32, AS 65002 |
| spine↔leaf1 | unnumbered (IPv6 LLA only — modern style) |
| spine↔leaf2 | unnumbered |
| Overlay VNI | 100 |
| Overlay subnet | 10.99.99.0/24 |
| host1 | 10.99.99.10/24 |
| host2 | 10.99.99.20/24 |

---

## Step 1 — Install FRR on all three routers

```bash
sudo apt update
sudo apt install -y frr frr-pythontools

# Enable bgpd
sudo sed -i 's/^bgpd=no/bgpd=yes/' /etc/frr/daemons

sudo systemctl restart frr
sudo systemctl enable frr
```

---

## Step 2 — Underlay: configure interfaces and loopbacks

We use **BGP unnumbered** (RFC 5549) — peers exchange IPv4 prefixes over IPv6 link-local addresses. This eliminates the need to assign IPs to point-to-point links.

**On spine1:**

```bash
sudo ip addr add 10.0.0.1/32 dev lo
sudo ip link set eth1 up                                 # toward leaf1
sudo ip link set eth2 up                                 # toward leaf2
```

**On leaf1:**

```bash
sudo ip addr add 10.0.0.2/32 dev lo
sudo ip link set eth1 up                                 # toward spine1
sudo ip link set eth2 up                                 # toward host1
```

**On leaf2:**

```bash
sudo ip addr add 10.0.0.3/32 dev lo
sudo ip link set eth1 up
sudo ip link set eth2 up
```

---

## Step 3 — Configure BGP underlay on spine1

```
sudo vtysh

configure terminal
hostname spine1

router bgp 65000
 bgp router-id 10.0.0.1
 bgp bestpath as-path multipath-relax              ! ECMP across different ASes (CLOS fabric)
 no bgp default ipv4-unicast                       ! activate per AF explicitly

 ! Use unnumbered peers — just point at the interface
 neighbor eth1 interface remote-as external
 neighbor eth1 description "leaf1"
 neighbor eth2 interface remote-as external
 neighbor eth2 description "leaf2"

 ! IPv4 underlay address family
 address-family ipv4 unicast
  network 10.0.0.1/32
  neighbor eth1 activate
  neighbor eth2 activate
 exit-address-family

 ! EVPN overlay address family — required on the spine even though it has no MACs
 address-family l2vpn evpn
  neighbor eth1 activate
  neighbor eth2 activate
  advertise-all-vni                                 ! optional on spine; harmless if no VNIs locally
 exit-address-family
exit

write memory
```

---

## Step 4 — Configure BGP underlay on leaf1

```
sudo vtysh

configure terminal
hostname leaf1

router bgp 65001
 bgp router-id 10.0.0.2
 bgp bestpath as-path multipath-relax
 no bgp default ipv4-unicast

 neighbor eth1 interface remote-as external          ! eth1 -> spine1
 neighbor eth1 description "spine1"

 address-family ipv4 unicast
  network 10.0.0.2/32                                ! advertise our loopback
  neighbor eth1 activate
 exit-address-family

 address-family l2vpn evpn
  neighbor eth1 activate
  advertise-all-vni                                  ! announce locally configured VNIs
 exit-address-family
exit

write memory
```

---

## Step 5 — Configure BGP underlay on leaf2 (same idea)

```
configure terminal
hostname leaf2

router bgp 65002
 bgp router-id 10.0.0.3
 bgp bestpath as-path multipath-relax
 no bgp default ipv4-unicast

 neighbor eth1 interface remote-as external
 neighbor eth1 description "spine1"

 address-family ipv4 unicast
  network 10.0.0.3/32
  neighbor eth1 activate
 exit-address-family

 address-family l2vpn evpn
  neighbor eth1 activate
  advertise-all-vni
 exit-address-family
exit

write memory
```

Verify underlay:

```bash
sudo vtysh -c "show bgp summary"
sudo vtysh -c "show ip route bgp"                        # should see remote loopbacks
```

---

## Step 6 — Build the VXLAN/bridge plumbing on each leaf

This is the **data plane**. On **leaf1**:

```bash
# 1. A bridge for VLAN 100
sudo ip link add br100 type bridge vlan_filtering 0
sudo ip link set br100 up

# 2. The VXLAN device tied to VNI 100
sudo ip link add vxlan100 type vxlan \
    id 100 \
    dstport 4789 \
    local 10.0.0.2 \
    nolearning                                          # EVPN handles MAC learning

sudo ip link set vxlan100 up

# 3. Attach the VXLAN to the bridge
sudo ip link set vxlan100 master br100

# 4. Attach the customer-facing interface (eth2) to the bridge
sudo ip link set eth2 master br100
sudo ip link set eth2 up
```

Repeat on **leaf2** with `local 10.0.0.3`.

> **Persistence note:** Use systemd-networkd `.netdev`/`.network` (see [Lab 20](../20-vxlan/README.md) for the full file set).

---

## Step 7 — Connect the hosts

**On host1:**

```bash
sudo ip addr add 10.99.99.10/24 dev eth0
sudo ip link set eth0 up
```

**On host2:**

```bash
sudo ip addr add 10.99.99.20/24 dev eth0
sudo ip link set eth0 up
```

---

## Step 8 — Verify EVPN is doing its job

After ~10 seconds:

```bash
# On leaf1
sudo vtysh -c "show bgp l2vpn evpn summary"              # session up?
sudo vtysh -c "show bgp l2vpn evpn"                      # see Type-2 (MAC) and Type-3 (IMET) routes
sudo vtysh -c "show evpn vni"                            # local VNI status
sudo vtysh -c "show evpn mac vni 100"                    # MACs learned per VNI
```

Try the cross-leaf ping:

```bash
# On host1
ping -c 5 10.99.99.20
```

Watch EVPN signal MACs:

```bash
sudo vtysh -c "show evpn mac vni 100"
# You'll see host2's MAC learned on leaf1 with NextHop = 10.0.0.3 (leaf2's loopback)
```

What just happened:
1. host1's first ARP request was flooded as a **Type-3 IMET** (Inclusive Multicast) replication.
2. host2 replied with its MAC.
3. leaf2 advertised host2's MAC as a **Type-2 BGP-EVPN** route.
4. leaf1 installed it in `vxlan100`'s FDB pointing to leaf2's loopback (`10.0.0.3`).
5. Subsequent traffic is unicast over VXLAN — no flooding.

---

## Step 9 — Add IRB (anycast gateway) for L3

So far the overlay is pure L2. To route between two overlay subnets, give each leaf a **shared anycast gateway IP** in the overlay.

Add an SVI (bridge VLAN interface) on every leaf:

```bash
# On leaf1 AND leaf2 (same MAC and IP — that's the point of anycast)
sudo ip link add link br100 name br100.100 type vlan id 100
# OR just use the bridge directly with one IP

sudo ip addr add 10.99.99.1/24 dev br100
sudo ip link set br100 address aa:bb:cc:dd:ee:01        # shared anycast MAC

# In FRR, advertise the gateway IP into EVPN
configure terminal
router bgp <ASN>
 address-family l2vpn evpn
  advertise ipv4 unicast                                  ! advertise IRB IPs
exit-address-family
write memory
```

Now every host can use `10.99.99.1` as its default gateway, and ARP for it succeeds at *every* leaf.

---

## Step 10 — Inspect EVPN BGP routes

```bash
# Type-2 = MAC/IP advertisement
sudo vtysh -c "show bgp l2vpn evpn route type macip"

# Type-3 = Inclusive Multicast (BUM replication endpoint advertisement)
sudo vtysh -c "show bgp l2vpn evpn route type multicast"

# Type-5 = IP Prefix (for routed overlays)
sudo vtysh -c "show bgp l2vpn evpn route type prefix"
```

A typical Type-2 entry:
```
*> [2]:[0]:[0]:[48]:[02:00:00:11:22:33]:[32]:[10.99.99.20]
   10.0.0.3 (via VXLAN VNI 100)  weight 0  Path: 65002
```

---

## Step 11 — MAC mobility (the killer feature)

Move host2 from leaf2 to leaf1 (e.g., a VM live-migrates). EVPN handles it:

1. host2 sends a frame on leaf1.
2. leaf1 advertises a new Type-2 route for host2's MAC with **higher mobility sequence**.
3. leaf2 withdraws its old route.
4. Within sub-second, all leaves now point to leaf1 for that MAC.

```bash
# On the new leaf:
sudo vtysh -c "show evpn mac vni 100 mac <MAC>"
# Look for "Sticky: 0  Mobility seq: <higher number>"
```

---

## Step 12 — Persistence

Use systemd-networkd configs from [Lab 20](../20-vxlan/README.md) for the bridge/VXLAN, and FRR `write memory` for BGP/EVPN. A typical leaf config tree:

```
/etc/frr/daemons                           # bgpd=yes
/etc/frr/frr.conf                          # written by 'write memory'
/etc/systemd/network/10-br100.netdev       # bridge
/etc/systemd/network/10-vxlan100.netdev    # VXLAN
/etc/systemd/network/20-vxlan100.network   # bridge enslavement
/etc/systemd/network/20-eth2.network       # host port
```

Reboot, then verify:

```bash
sudo vtysh -c "show bgp l2vpn evpn summary"
sudo vtysh -c "show evpn vni"
ping 10.99.99.20      # cross-leaf still works
```

---

## Verification checklist

- [ ] BGP underlay sessions are `Established`
- [ ] `show bgp l2vpn evpn summary` shows EVPN AF up between leaves
- [ ] `show evpn vni` lists VNI 100 with the right local IP
- [ ] `show evpn mac vni 100` learns remote MACs
- [ ] host1 can ping host2 through the overlay
- [ ] After reboot, everything reconverges automatically
- [ ] MAC mobility works when a host moves leaves

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| EVPN AF not negotiated | One side missing `address-family l2vpn evpn` | Add it on every BGP peer |
| Local VNI not advertised | `advertise-all-vni` missing | Add under `address-family l2vpn evpn` |
| MACs learned but ping fails | Underlay reachability between loopbacks broken | Check `show ip route 10.0.0.X` on each leaf |
| MTU/fragmentation issues | Underlay MTU too small | Set MTU 1550 on underlay links |
| Type-3 routes missing | VXLAN device not in bridge or `nolearning` not set | Verify `bridge link show` |

---

## Persistence summary

| What | How |
|------|-----|
| FRR daemons | `/etc/frr/daemons` (`bgpd=yes`) |
| BGP / EVPN config | `/etc/frr/frr.conf` (`vtysh: write memory`) |
| Bridge + VXLAN | systemd-networkd `.netdev`/`.network` |
| Loopback IPs | systemd-networkd / Netplan |

---

## Architecture variants

| Variant | Use case |
|---------|----------|
| **eBGP underlay (this lab)** | Each leaf in its own AS — simple, scales to thousands of leaves |
| **iBGP + IGP underlay** | Single-AS, run OSPF between spines/leaves, iBGP for EVPN |
| **EVPN-MPLS** | Service-provider style, replaces VPLS |
| **Symmetric IRB** | Routing inside the fabric in transit VNI; preferred over asymmetric |
| **Multi-pod / superspine** | For tens of thousands of nodes |

---

## Next steps

- [Lab 20 — VXLAN](../20-vxlan/README.md) — VXLAN data plane fundamentals
- [Lab 11 — BGP (FRR)](../11-bgp-frr/README.md) — BGP fundamentals
- [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md) — alternative underlay
