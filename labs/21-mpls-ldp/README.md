# Lab 21 — MPLS + LDP on Linux with FRR

## Why this lab matters

**MPLS (Multiprotocol Label Switching)** is the workhorse of every Tier-1 ISP, every large enterprise WAN, and most carrier networks. Instead of forwarding by destination IP at every hop, an MPLS network attaches a short **label** at the edge and switches by label thereafter. This unlocks:
- **Fast forwarding** (label lookup is a single hash)
- **L3VPN** (carrying many customers' VRFs over one core — see [Lab 22](../22-mpls-l3vpn/README.md))
- **Traffic engineering** (explicit paths via SR-TE — see [Lab 23](../23-srv6/README.md))
- **Pseudowires** for L2VPN

The Linux kernel has had a **native MPLS data plane** since 4.1 (2015). With FRR's `ldpd` providing the LDP (Label Distribution Protocol) control plane, you can run a real MPLS core entirely on Linux.

By the end of this lab, you will:
- Enable the kernel MPLS dataplane
- Run LDP between three FRR routers
- Watch labels distributed and a label-switched path (LSP) form
- Trace a packet hop-by-hop to confirm label switching

---

## Architecture

We need **3 Linux routers** running OSPF (or any IGP) and LDP. We'll reuse the OSPF triangle from [Lab 09](../09-ospf-frr/README.md).

### Topology

```
                              Loopbacks
                              r1: 1.1.1.1/32
                              r2: 2.2.2.2/32
                              r3: 3.3.3.3/32

              ┌──────┐
              │  r1  │── eth1 ── 10.0.12.0/30 ── eth1 ──┐
              │      │                                  │
              └──┬───┘                                  ▼
                 │                                ┌──────┐
                 │ eth2                           │  r2  │
                 │                                │      │
                 ▼ 10.0.13.0/30                  └──┬───┘
              ┌──────┐ ◄─── 10.0.23.0/30 ── eth2 ──┘
              │  r3  │
              │      │
              └──────┘

   IGP: OSPF in Area 0 (provides loopback reachability)
   Control plane: LDP (label distribution)
   Data plane: kernel MPLS
```

---

## Step 1 — Enable kernel MPLS

The MPLS dataplane is implemented as kernel modules; you have to load them and enable per-interface MPLS forwarding.

```bash
# Load MPLS modules
sudo modprobe mpls_router                              # core MPLS forwarding
sudo modprobe mpls_iptunnel                            # MPLS-encap support for routes

# Persist on boot
sudo tee /etc/modules-load.d/mpls.conf > /dev/null <<EOF
mpls_router
mpls_iptunnel
EOF

# Enable MPLS on every interface that should switch labels
sudo tee /etc/sysctl.d/99-mpls.conf > /dev/null <<EOF
# Increase the supported label range (default is just up to 255)
net.mpls.platform_labels = 1048575

# Enable MPLS reception per interface (set this on each MPLS-facing iface)
net.mpls.conf.eth1.input = 1
net.mpls.conf.eth2.input = 1
net.mpls.conf.lo.input = 1
EOF

sudo sysctl --system

# Verify
sysctl net.mpls.platform_labels
sysctl net.mpls.conf.eth1.input
```

Repeat on every router, adjusting the interface names.

---

## Step 2 — Install FRR and enable both ospfd and ldpd

```bash
sudo apt update
sudo apt install -y frr frr-pythontools

# Enable OSPF (the IGP) and LDP
sudo sed -i 's/^ospfd=no/ospfd=yes/' /etc/frr/daemons
sudo sed -i 's/^ldpd=no/ldpd=yes/'   /etc/frr/daemons

sudo systemctl restart frr
sudo systemctl enable frr

sudo vtysh -c "show daemons"                            # both should be running
```

---

## Step 3 — Configure OSPF (IGP underlay)

Refer to [Lab 09](../09-ospf-frr/README.md) for the full walk-through. Quick version on **r1**:

```
sudo vtysh
configure terminal
hostname r1
interface lo
 ip address 1.1.1.1/32
exit
router ospf
 ospf router-id 1.1.1.1
 network 10.0.12.0/30 area 0
 network 10.0.13.0/30 area 0
 network 1.1.1.1/32 area 0
 passive-interface lo
exit
write memory
```

Repeat on r2 and r3 with their addresses.

Verify all loopbacks are reachable:

```bash
sudo vtysh -c "show ip route ospf"
ping -c 2 2.2.2.2
ping -c 2 3.3.3.3
```

---

## Step 4 — Configure LDP on r1

```
sudo vtysh
configure terminal

! Define the MPLS LDP process
mpls ldp
 ! Router-ID for LDP — should match the loopback IP for clarity
 router-id 1.1.1.1

 ! Address-family for IPv4 LDP
 address-family ipv4
  ! Discovery: enable on every interface where LDP should run
  interface eth1
  interface eth2

  ! Use the loopback as the source for our LDP messages (resilient peering)
  discovery transport-address 1.1.1.1
 exit-address-family

exit

write memory
```

---

## Step 5 — Configure LDP on r2 and r3

Identical pattern, with each router's own router-id and transport-address:

**r2:**
```
mpls ldp
 router-id 2.2.2.2
 address-family ipv4
  interface eth1
  interface eth2
  discovery transport-address 2.2.2.2
 exit-address-family
exit
write memory
```

**r3:**
```
mpls ldp
 router-id 3.3.3.3
 address-family ipv4
  interface eth1
  interface eth2
  discovery transport-address 3.3.3.3
 exit-address-family
exit
write memory
```

---

## Step 6 — Verify LDP neighbors and label bindings

```bash
# LDP discovery (UDP/646 hellos)
sudo vtysh -c "show mpls ldp discovery"

# LDP sessions (TCP/646)
sudo vtysh -c "show mpls ldp neighbor"
```

Expected:
```
AF   ID            State       Uptime  ...
ipv4 2.2.2.2       OPERATIONAL 00:01:23
ipv4 3.3.3.3       OPERATIONAL 00:01:21
```

`OPERATIONAL` means a TCP session is established and labels are being exchanged.

```bash
# Label bindings: which labels we've allocated locally and learned from peers
sudo vtysh -c "show mpls ldp binding"
```

You should see entries like:
```
AF   Destination    Nexthop     Local Label  Remote Label In Use
ipv4 1.1.1.1/32     -           imp-null     -            no
ipv4 2.2.2.2/32     2.2.2.2     16           imp-null     yes      <-- pop+forward to r2
ipv4 3.3.3.3/32     3.3.3.3     17           imp-null     yes
```

`imp-null` is the implicit null label (PHP — penultimate hop pop).

---

## Step 7 — Verify the MPLS LFIB (kernel)

```bash
# Show the kernel MPLS forwarding table
ip -M route show

# Example:
#   16  via 10.0.12.2 dev eth1 proto ldp
#   17  via 10.0.13.3 dev eth2 proto ldp

# Show MPLS-encapsulated IP routes
ip route show
# Look for routes like:
#   2.2.2.2 encap mpls 16 via 10.0.12.2 dev eth1
```

---

## Step 8 — Watch labels on the wire

```bash
# tcpdump understands MPLS — show label stack on every frame
sudo tcpdump -i eth1 -nn -e mpls
```

Generate traffic from r1 to r3:

```bash
ping -c 5 3.3.3.3
```

You should see:
```
12:00:00.000000 02:00:00:00:00:01 > 02:00:00:00:00:02, MPLS (label 17, ...), 1.1.1.1 > 3.3.3.3: ICMP echo request
```

The label `17` is what r1 pushed; r2 will swap it (or pop with PHP).

---

## Step 9 — Trace label-switched path

`traceroute` with MPLS support shows the labels:

```bash
traceroute -n 3.3.3.3
```

Modern traceroute (Linux) decodes MPLS labels printed on each hop:
```
1  10.0.12.2  0.5 ms  MPLS Label 17 ... TTL=1
2  10.0.23.3  1.0 ms
```

---

## Step 10 — LDP authentication (production)

```
mpls ldp
 neighbor 2.2.2.2 password SuperSecret123       ! TCP MD5 with this LDP peer
exit
```

Match the password on r2. Mismatch → no session.

---

## Step 11 — IGP-LDP synchronization

In production, LDP and the IGP need to converge together. **LDP-IGP sync** holds the IGP metric high until LDP is up:

```
mpls ldp
 address-family ipv4
  interface eth1
   igp-sync
  interface eth2
   igp-sync
 exit-address-family
exit
```

This prevents brief blackholes during link-up events.

---

## Step 12 — Persistence

All MPLS/LDP configuration lives in `/etc/frr/frr.conf` plus `/etc/sysctl.d/99-mpls.conf` and `/etc/modules-load.d/mpls.conf`. Reboot — everything reconverges automatically.

---

## Verification checklist

- [ ] `lsmod | grep mpls` shows `mpls_router` and `mpls_iptunnel`
- [ ] `sysctl net.mpls.platform_labels` is 1048575
- [ ] `vtysh -c "show daemons"` shows `ldpd: running`
- [ ] `show mpls ldp neighbor` shows all peers `OPERATIONAL`
- [ ] `ip -M route show` shows kernel label entries
- [ ] `tcpdump -e mpls` shows labels on traffic between routers
- [ ] After reboot, MPLS forwarding works without manual intervention

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| LDP neighbor stuck in discovery | UDP/646 hellos not getting through | Check firewall and that interfaces are listed under `address-family ipv4` |
| `OPERATIONAL` but no labels exchanged | IGP doesn't have host routes for loopbacks | Verify `show ip route ospf` shows `1.1.1.1`, `2.2.2.2`, `3.3.3.3` |
| Labels learned but no MPLS forwarding | Kernel MPLS not enabled on iface | `sysctl net.mpls.conf.eth1.input` should be `1` |
| Pings work but no labels in tcpdump | Per-platform label limit too low | Increase `net.mpls.platform_labels` (1048575 max) |
| `Cannot allocate memory` for labels | Kernel module not loaded | `modprobe mpls_router` |
| MTU issues / fragmentation | MPLS adds 4 bytes per label | Set MTU 1504+ on MPLS interfaces |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| MPLS kernel modules | `/etc/modules-load.d/mpls.conf` |
| Per-interface MPLS input | `/etc/sysctl.d/99-mpls.conf` |
| Platform label space | Same sysctl file |
| LDP / IGP config | `/etc/frr/frr.conf` |
| FRR daemons | `/etc/frr/daemons` |

---

## Next steps

- [Lab 22 — MPLS L3VPN](../22-mpls-l3vpn/README.md) — multi-tenant routing on top of this MPLS core
- [Lab 23 — Segment Routing](../23-srv6/README.md) — replace LDP with SR labels
- [Lab 10 — IS-IS](../10-isis-frr/README.md) — alternative IGP underlay (more SP-flavored)
- [Lab 28 — BFD](../28-bfd/README.md) — sub-second LDP-IGP convergence
