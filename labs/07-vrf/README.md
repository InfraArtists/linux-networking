# Lab 07 — VRF (Virtual Routing and Forwarding) on Linux

## Why this lab matters

A **VRF** is an independent routing table — and along with it, an isolated forwarding instance — running inside the same kernel. Think of it as "a router-within-a-router." VRFs are the cornerstone of:
- **Multi-tenant networks** (each customer gets its own routing domain)
- **Management vs. data plane separation** (out-of-band management VRF)
- **Overlapping IP space** (two customers can both use `10.0.0.0/8` without conflict)
- **MPLS L3VPN** (every customer is a VRF on the PE router)

Linux has had **native, kernel-based VRFs since 4.3** — they are simpler and more performant than network-namespace tricks for routing isolation. This is one area where Linux is genuinely cleaner than vendor gear.

By the end of this lab, you will:
- Create kernel VRFs and bind interfaces to them
- Run separate routing tables per VRF
- Use FRR with multiple VRFs (per-VRF OSPF/BGP)
- Persist VRFs and routes across reboots

---

## Architecture

We'll build a single Linux router with **two customers** (VRF-RED and VRF-BLUE) on a single device, each with two LANs and overlapping IP space.

### Topology

```
                   ┌─────────────────────────────┐
                   │        nat-router           │
                   │                             │
   eth1 (RED-LAN1) │ ┌────────┐    ┌────────┐    │ eth3 (BLUE-LAN1)
   10.0.10.0/24 ───┤ │vrf-red │    │vrf-blue│    ├──── 10.0.10.0/24
                   │ │RT 100  │    │RT 200  │    │     (same subnet!)
   eth2 (RED-LAN2) │ └────────┘    └────────┘    │ eth4 (BLUE-LAN2)
   10.0.20.0/24 ───┤                              ├──── 10.0.20.0/24
                   │                              │
                   └─────────────────────────────┘

   Each VRF sees its own routes and its own copy of 10.0.10.0/24.
   They cannot reach each other unless explicitly leaked.
```

### IP plan

| VRF | Interface | IP | Routing table # |
|-----|-----------|-----|-----------------|
| vrf-red | eth1 | 10.0.10.1/24 | 100 |
| vrf-red | eth2 | 10.0.20.1/24 | 100 |
| vrf-blue | eth3 | 10.0.10.1/24 | 200 |
| vrf-blue | eth4 | 10.0.20.1/24 | 200 |
| default | lo | 127.0.0.1/8 | 254 (main) |

---

## Step 1 — Verify the kernel supports VRF

```bash
# VRF support is a kernel module, often pre-built
lsmod | grep vrf

# If not loaded, load it
sudo modprobe vrf

# Persist the module
echo "vrf" | sudo tee /etc/modules-load.d/vrf.conf

# Sanity check: show available link types
ip link help vrf 2>&1 | head
```

---

## Step 2 — Create VRFs

```bash
# Create vrf-red bound to kernel routing table 100
sudo ip link add vrf-red type vrf table 100
sudo ip link set vrf-red up

# Create vrf-blue bound to routing table 200
sudo ip link add vrf-blue type vrf table 200
sudo ip link set vrf-blue up

# Show all VRFs
ip -d link show type vrf
```

Each VRF appears as a "master" interface that owns its slaves.

---

## Step 3 — Enslave interfaces to a VRF

```bash
# Move eth1 and eth2 into vrf-red
sudo ip link set eth1 master vrf-red
sudo ip link set eth2 master vrf-red

# Move eth3 and eth4 into vrf-blue
sudo ip link set eth3 master vrf-blue
sudo ip link set eth4 master vrf-blue

# Bring all interfaces up
for i in eth1 eth2 eth3 eth4; do sudo ip link set $i up; done

# Now assign IPs (same subnets in each VRF — totally legal!)
sudo ip addr add 10.0.10.1/24 dev eth1                   # vrf-red
sudo ip addr add 10.0.20.1/24 dev eth2                   # vrf-red
sudo ip addr add 10.0.10.1/24 dev eth3                   # vrf-blue (overlap is fine)
sudo ip addr add 10.0.20.1/24 dev eth4                   # vrf-blue
```

---

## Step 4 — Inspect per-VRF routing tables

```bash
# Routes in vrf-red (table 100)
ip route show vrf vrf-red

# Routes in vrf-blue (table 200)
ip route show vrf vrf-blue

# Routes in the default (main) table — should be your normal Linux routes
ip route show
```

Note: connected routes for `eth1`/`eth2` are now in table 100, not main.

---

## Step 5 — Use VRFs from the CLI

The `ip vrf exec` command runs a command "inside" a VRF (bound to its routing table):

```bash
# Run ping from within vrf-red
sudo ip vrf exec vrf-red ping -c 2 10.0.10.50

# Show ARP table in vrf-red
sudo ip vrf exec vrf-red ip neigh

# Open a shell whose default routing table is vrf-red's
sudo ip vrf exec vrf-red bash
ip route                                                 # shows table 100 only
exit
```

---

## Step 6 — Static routes per VRF

```bash
# Add a static route inside vrf-red only
sudo ip route add 192.168.99.0/24 via 10.0.10.254 vrf vrf-red

# Confirm it's NOT in vrf-blue
ip route show vrf vrf-blue                               # absent

# Add a different next-hop for the SAME prefix in vrf-blue (overlap!)
sudo ip route add 192.168.99.0/24 via 10.0.10.99 vrf vrf-blue
```

This is the key VRF property: each VRF's table is fully independent.

---

## Step 7 — Persistence with systemd-networkd

Systemd-networkd has first-class VRF support. Create one `.netdev` per VRF and one `.network` per slave interface.

`/etc/systemd/network/10-vrf-red.netdev`:

```ini
[NetDev]
Name=vrf-red
Kind=vrf

[VRF]
Table=100
```

`/etc/systemd/network/10-vrf-blue.netdev`:

```ini
[NetDev]
Name=vrf-blue
Kind=vrf

[VRF]
Table=200
```

`/etc/systemd/network/20-eth1.network` (RED LAN1):

```ini
[Match]
Name=eth1

[Network]
VRF=vrf-red                                              # enslave to VRF
Address=10.0.10.1/24
```

`/etc/systemd/network/20-eth3.network` (BLUE LAN1):

```ini
[Match]
Name=eth3

[Network]
VRF=vrf-blue
Address=10.0.10.1/24                                     # same subnet — different VRF
```

Apply:

```bash
sudo systemctl enable --now systemd-networkd
sudo networkctl reload
sudo networkctl status vrf-red
```

---

## Step 8 — Persistence with Netplan

```yaml
# /etc/netplan/07-vrfs.yaml
network:
  version: 2
  renderer: networkd

  ethernets:
    eth1: { dhcp4: false }
    eth2: { dhcp4: false }
    eth3: { dhcp4: false }
    eth4: { dhcp4: false }

  vrfs:
    vrf-red:
      table: 100
      interfaces: [eth1, eth2]
      routes:
        - to: 192.168.99.0/24
          via: 10.0.10.254
          table: 100

    vrf-blue:
      table: 200
      interfaces: [eth3, eth4]
```

Apply:

```bash
sudo chmod 600 /etc/netplan/07-vrfs.yaml
sudo netplan apply
```

---

## Step 9 — FRR per-VRF routing

FRR runs **one daemon process** that handles many VRFs. Enable VRF-aware mode:

```bash
# Edit /etc/frr/daemons — append this if not present
sudo tee -a /etc/frr/daemons > /dev/null <<EOF
# VRF support is built-in for ospfd, bgpd, isisd, etc.
zebra_options="  -A 127.0.0.1 -s 90000000 --vrfwnl"
EOF

sudo systemctl restart frr
```

Configure OSPF inside vrf-red (in `vtysh`):

```
configure terminal

! Define OSPF instance in vrf-red
router ospf vrf vrf-red
 ospf router-id 10.0.10.1
 network 10.0.10.0/24 area 0
 network 10.0.20.0/24 area 0
exit

! Same for vrf-blue (totally independent OSPF process)
router ospf vrf vrf-blue
 ospf router-id 10.0.10.1
 network 10.0.10.0/24 area 0
exit

write memory
```

Verify:

```bash
sudo vtysh -c "show ip ospf vrf vrf-red neighbor"
sudo vtysh -c "show ip ospf vrf vrf-blue neighbor"
sudo vtysh -c "show ip route vrf vrf-red"
```

---

## Step 10 — Route leaking between VRFs (advanced)

Sometimes you need a "shared services" model: VPN clients in vrf-red need to reach a printer in vrf-shared.

The simplest method on Linux is to **manually copy routes** with FRR import:

```
configure terminal

! In vrf-red, import routes from vrf-shared
router bgp 65001 vrf vrf-red
 address-family ipv4 unicast
  import vrf vrf-shared
 exit-address-family

write memory
```

Or use **route-target** import/export (true MPLS L3VPN style — see [Lab 22](../22-mpls-l3vpn/README.md)).

For a kernel-only quick-and-dirty leak:

```bash
# Create a static route in vrf-red that points into vrf-blue
sudo ip route add 10.99.0.0/24 dev vrf-blue vrf vrf-red
```

---

## Step 11 — Common pitfalls

### `ping` from default namespace doesn't reach VRF interfaces
The kernel routes by table; the **main** table doesn't know about VRF subnets.
**Fix:** Always use `ip vrf exec <vrf> ...` or bind your service to a VRF.

### Sockets and VRFs
For a daemon to listen *inside* a VRF, it needs to either:
- Use `SO_BINDTODEVICE` socket option (some daemons support `--bind-to-device`)
- Run with `ip vrf exec <vrf> <daemon>`
- For sshd, set `BindToDevice` in the unit file (or use `IPv4Only` + `BindToDevice` in `/etc/ssh/sshd_config.d/`)

### `sysctl` per VRF
TCP/IP stack settings are per-namespace, **not** per-VRF. If you need separate TCP knobs per tenant, use **network namespaces**, not VRFs.

---

## Verification checklist

- [ ] `ip -d link show type vrf` shows your VRFs
- [ ] `ip route show vrf vrf-red` shows only red routes
- [ ] `ip route show vrf vrf-blue` shows only blue routes
- [ ] Same subnet (`10.0.10.0/24`) in both VRFs without conflict
- [ ] `ip vrf exec vrf-red ping <local-host>` works
- [ ] After reboot, all VRFs and routes are recreated automatically
- [ ] FRR per-VRF routing protocols form neighbors

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Cannot find device "vrf-red"` after reboot | VRF module not loaded | `/etc/modules-load.d/vrf.conf` |
| `Network is unreachable` from main namespace | No leak route into VRF | Use `ip vrf exec` or namespace-bound services |
| Same subnet in two VRFs causes weird ARP behavior | Both interfaces in main bridge | Don't put them in a shared bridge — keep them slave-only to VRFs |
| FRR doesn't see VRF | `--vrfwnl` flag missing | Edit `/etc/frr/daemons` and restart FRR |
| sshd not reachable inside VRF | sshd listens on default ns only | `BindToDevice=vrf-red` in a sshd dropin |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| `vrf` kernel module | `/etc/modules-load.d/vrf.conf` |
| VRF devices | systemd-networkd `.netdev` files / Netplan `vrfs:` |
| Interface enslavement | `.network` files / Netplan |
| Per-VRF static routes | systemd-networkd `[Route] Table=N` / Netplan `routes:` |
| FRR per-VRF routing | `/etc/frr/frr.conf` (`router ospf vrf X`) |

---

## Next steps

- [Lab 22 — MPLS L3VPN](../22-mpls-l3vpn/README.md) — VRFs as customer instances on a PE
- [Lab 24 — EVPN-VXLAN](../24-evpn-vxlan/README.md) — modern multi-tenant overlays using VRFs
- [Lab 11 — BGP (FRR)](../11-bgp-frr/README.md) — per-VRF BGP for L3VPN signaling
