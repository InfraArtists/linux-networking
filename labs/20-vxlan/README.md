# Lab 20 — VXLAN: Layer-2 Overlays on Linux

## Why this lab matters

**VXLAN (Virtual eXtensible LAN, RFC 7348)** is the dominant **L2 overlay** technology in modern data centers. It encapsulates Ethernet frames inside UDP packets so a Layer-2 segment can be stretched across a routed (Layer-3) network. Once the underlay is plain IP, you can build any topology — multi-rack, multi-site, multi-cloud — and still give two VMs the illusion that they're on the same VLAN.

VXLAN replaces the limits of 4096 VLANs with **16 million VNIs** (Virtual Network Identifiers). It's the data plane underneath **EVPN** ([Lab 24](../24-evpn-vxlan/README.md)), under Kubernetes Calico/Cilium overlays, and inside SD-WAN.

Linux has had **kernel-native VXLAN since 3.7** — you don't need any special agent.

By the end of this lab, you will:
- Build a 2-host multicast-based VXLAN
- Build a 3-host head-end-replication (HER, unicast) VXLAN — the production model
- Tie VXLAN to a bridge so VMs/containers can use it
- Persist everything across reboots

---

## VXLAN concepts (the only model you need)

| Term | Meaning |
|------|---------|
| **VTEP** (VXLAN Tunnel Endpoint) | A device that encapsulates/decapsulates VXLAN — usually a host or ToR switch |
| **VNI** (VXLAN Network Identifier) | 24-bit ID identifying a single overlay segment (analogous to a VLAN ID) |
| **Underlay** | The plain IP/Ethernet network that carries the encapsulated UDP packets |
| **Overlay** | The "stretched L2" network the workloads see |
| **BUM** (Broadcast/Unknown unicast/Multicast) | Traffic that needs flooding; handled by multicast or HER |
| **HER** (Head-End Replication) | Each VTEP sends a unicast copy of BUM to every other VTEP |

**Underlay encapsulation:** `Ethernet → IP → UDP/4789 → VXLAN(8 bytes, VNI) → original Ethernet frame`.

---

## Architecture (HER variant — recommended)

We need **3 Linux nodes** acting as VTEPs. Each VTEP has a "loopback" or any reachable IP for the underlay; the VXLAN traffic is unicast UDP between those IPs.

### Topology

```
                  Routed underlay (anything that carries IP)
                        ┌─────────────────────────────┐
   VTEP-1               │  VTEP-2               VTEP-3│
   loopback 192.0.2.1   │  loopback 192.0.2.2          loopback 192.0.2.3
        │               │       │                        │
        ▼               │       ▼                        ▼
   ┌────┴────────────┐  │  ┌────┴───────────┐    ┌──────┴────────┐
   │  vxlan100       │  │  │  vxlan100      │    │  vxlan100     │
   │  VNI 100        │◄─┼──┤  VNI 100       │ ◄──┤  VNI 100      │
   │  bridged with   │  │  │  bridged with  │    │  bridged with │
   │  vm1 / cont1    │  │  │  vm2 / cont2   │    │  vm3 / cont3  │
   └─────────────────┘  │  └────────────────┘    └───────────────┘

   The three "VMs" think they're on the same Layer-2 segment 10.99.99.0/24
```

### IP plan

| Element | IP |
|---------|-----|
| VTEP-1 underlay (lo or eth0) | 192.0.2.1/32 |
| VTEP-2 underlay | 192.0.2.2/32 |
| VTEP-3 underlay | 192.0.2.3/32 |
| Overlay VNI 100 | 10.99.99.0/24 |
| vm-1 (in overlay) | 10.99.99.1/24 |
| vm-2 | 10.99.99.2/24 |
| vm-3 | 10.99.99.3/24 |

The underlay must route between 192.0.2.1, .2, .3 — use [Lab 04](../04-static-routing/README.md) or [Lab 09](../09-ospf-frr/README.md).

---

## Step 1 — Verify VXLAN kernel support

```bash
# VXLAN module
sudo modprobe vxlan
lsmod | grep vxlan

# Persist on boot
echo "vxlan" | sudo tee /etc/modules-load.d/vxlan.conf
```

---

## Step 2 — Variant A: Multicast VXLAN (simpler in lab, needs multicast underlay)

This is the simplest setup but requires the underlay to forward multicast group `239.1.1.100`. Useful in a single broadcast domain or with PIM in the underlay.

**On VTEP-1:**

```bash
# Create vxlan100 with VNI 100
sudo ip link add vxlan100 type vxlan \
    id 100 \
    group 239.1.1.100 \
    dev eth0 \
    dstport 4789
#   id        -> the 24-bit VNI
#   group     -> multicast group used for BUM (must be reachable on the underlay)
#   dev       -> physical interface used for the underlay
#   dstport   -> standard VXLAN UDP port (4789)

sudo ip link set vxlan100 up

# Optional: assign an IP if THIS node is also a host on the overlay
sudo ip addr add 10.99.99.1/24 dev vxlan100
```

Repeat the same steps on VTEP-2 and VTEP-3 (with `.2` and `.3` for the overlay IP).

Test:

```bash
ping -c 3 10.99.99.2                                     # crosses the overlay
sudo tcpdump -i eth0 -n udp port 4789                    # see encapsulated frames
```

---

## Step 3 — Variant B: Unicast / Head-End Replication (production model)

This avoids needing multicast in the underlay. We tell each VTEP exactly which other VTEPs exist, and BUM is replicated as unicast copies.

**On VTEP-1:**

```bash
# Create vxlan100 in unicast mode (no group, no remote yet)
sudo ip link add vxlan100 type vxlan id 100 dstport 4789 local 192.0.2.1 nolearning
#   local      -> our underlay source IP (the 'inner src' for outgoing VXLAN)
#   nolearning -> disable kernel MAC learning over the tunnel (EVPN signals MACs instead)
#                  Use 'learning' instead if you don't run EVPN.

sudo ip link set vxlan100 up

# Add the OTHER VTEPs as flood destinations (HER list)
sudo bridge fdb append 00:00:00:00:00:00 dev vxlan100 dst 192.0.2.2
sudo bridge fdb append 00:00:00:00:00:00 dev vxlan100 dst 192.0.2.3
#   The all-zero MAC entry tells the bridge: "for unknown unicast / broadcast / multicast,
#   replicate this frame to each of these underlay IPs"
```

Repeat on VTEP-2 and VTEP-3, listing the other two VTEPs.

---

## Step 4 — Bridge VXLAN with local workloads

In a real deployment, you bridge the VXLAN device with whatever local workloads need access (VMs, containers, physical NICs). For this lab we'll bridge it with a simple `veth` to simulate a local "VM."

**On VTEP-1:**

```bash
# Create a bridge that combines VXLAN + local VM(s)
sudo ip link add br-vni100 type bridge
sudo ip link set br-vni100 up

# Plug the VXLAN device into the bridge
sudo ip link set vxlan100 master br-vni100

# Create a "VM" (a network namespace + veth)
sudo ip netns add vm1
sudo ip link add veth-vm1 type veth peer name br-vm1
sudo ip link set veth-vm1 netns vm1
sudo ip link set br-vm1 master br-vni100
sudo ip link set br-vm1 up

# Inside the VM namespace, assign overlay IP
sudo ip netns exec vm1 sh -c '
  ip link set lo up
  ip link set veth-vm1 up
  ip addr add 10.99.99.1/24 dev veth-vm1
'
```

Repeat on VTEP-2 (with `10.99.99.2`) and VTEP-3 (with `10.99.99.3`).

Test from vm1 → vm2:

```bash
sudo ip netns exec vm1 ping -c 3 10.99.99.2
```

This is plain Ethernet/IP at the VM level — but on the wire between VTEPs, it's encapsulated in UDP/4789.

---

## Step 5 — Inspect the bridge FDB and tunnel state

```bash
# All MAC entries in the bridge
bridge fdb show br br-vni100

# VXLAN-specific entries (MAC <-> remote VTEP IP)
bridge fdb show dev vxlan100

# Tunnel device details
ip -d link show vxlan100

# Underlay traffic
sudo tcpdump -i eth0 -n udp port 4789
```

---

## Step 6 — Persistence with systemd-networkd

Create one `.netdev` per device.

`/etc/systemd/network/10-br-vni100.netdev`:

```ini
[NetDev]
Name=br-vni100
Kind=bridge
```

`/etc/systemd/network/10-vxlan100.netdev`:

```ini
[NetDev]
Name=vxlan100
Kind=vxlan

[VXLAN]
VNI=100
DestinationPort=4789
Local=192.0.2.1
MacLearning=false                         # NoLearning = true (EVPN-style)
Independent=yes
ReduceARPProxy=false
```

`/etc/systemd/network/20-vxlan100.network`:

```ini
[Match]
Name=vxlan100

[Network]
Bridge=br-vni100                          # enslave to bridge
```

`/etc/systemd/network/20-br-vni100.network`:

```ini
[Match]
Name=br-vni100

[Network]
Address=10.99.99.1/24                     # only if this VTEP is also a host
```

**HER list** — systemd-networkd 248+ supports `[BridgeFDB]` blocks. Add to the bridge `.network` file:

```ini
[BridgeFDB]
MACAddress=00:00:00:00:00:00
Destination=192.0.2.2
VNI=100

[BridgeFDB]
MACAddress=00:00:00:00:00:00
Destination=192.0.2.3
VNI=100
```

Apply:

```bash
sudo systemctl enable --now systemd-networkd
sudo networkctl reload
sudo networkctl status vxlan100
```

---

## Step 7 — Persistence with Netplan

```yaml
# /etc/netplan/20-vxlan.yaml
network:
  version: 2
  renderer: networkd

  bridges:
    br-vni100:
      addresses: [10.99.99.1/24]
      parameters:
        stp: false                        # don't run STP across the overlay
        forward-delay: 0

  tunnels:
    vxlan100:
      mode: vxlan
      id: 100
      port: 4789
      local: 192.0.2.1
      mac-learning: false
      # netplan currently doesn't expose HER FDB entries — add them via a
      # post-hook script (e.g. systemd unit running 'bridge fdb append ...')
```

For the HER entries, drop a systemd unit at `/etc/systemd/system/vxlan-fdb.service`:

```ini
[Unit]
Description=Add HER entries to vxlan100
After=systemd-networkd.service network-online.target
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/sbin/bridge fdb append 00:00:00:00:00:00 dev vxlan100 dst 192.0.2.2
ExecStart=/usr/sbin/bridge fdb append 00:00:00:00:00:00 dev vxlan100 dst 192.0.2.3

[Install]
WantedBy=multi-user.target
```

Enable:

```bash
sudo systemctl enable --now vxlan-fdb
```

---

## Step 8 — MTU considerations

VXLAN adds **50 bytes** of overhead (14 outer Ethernet + 20 outer IP + 8 UDP + 8 VXLAN). Raise the **underlay MTU** to 1550, or set the **overlay MTU** to 1450:

```bash
# Option A (preferred): underlay MTU = 1550
sudo ip link set eth0 mtu 1550

# Option B: overlay MTU = 1450
sudo ip link set vxlan100 mtu 1450
```

Persist with `MTUBytes=1550` in the appropriate `.netdev` / `.network` file.

---

## Step 9 — Move from manual HER to EVPN

Manually maintaining FDB lists across hundreds of VTEPs is impossible. **EVPN** signals MAC/IP bindings via BGP, eliminating the need for FDB lists or multicast groups. Once your VXLAN setup works, follow [Lab 24 — EVPN-VXLAN](../24-evpn-vxlan/README.md) to add a control plane.

---

## Verification checklist

- [ ] `ip -d link show vxlan100` shows `vxlan id 100 ... dstport 4789`
- [ ] `bridge fdb show dev vxlan100` shows your remote VTEPs
- [ ] Underlay reachability: ping from one underlay IP to another
- [ ] Overlay reachability: ping between vms in different VTEPs
- [ ] `tcpdump -i eth0 udp port 4789` shows VXLAN frames during overlay traffic
- [ ] After reboot, all devices and FDB entries are recreated

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Ping over VXLAN fails | Underlay IPs not routable | Confirm `ping 192.0.2.X` works first |
| Frames go out, no replies | One VTEP missing from HER list | Re-check `bridge fdb show dev vxlan100` |
| Fragmentation / large pings fail | MTU not adjusted | Underlay MTU 1550 or overlay MTU 1450 |
| `bridge fdb append` `Invalid argument` | Wrong dev or VNI | Use `dev vxlan100`, omit VNI for single-VNI tunnels |
| Loops with multiple bridges | Bridge has more than one path | Use HER + `nolearning`; never plug two VXLAN devices to the same bridge |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| `vxlan` module | `/etc/modules-load.d/vxlan.conf` |
| Bridge + VXLAN devices | systemd-networkd `.netdev` / Netplan |
| HER entries | `[BridgeFDB]` (networkd 248+) or systemd ExecStart unit |
| MTU | `MTUBytes=` in netdev file |

---

## Next steps

- [Lab 24 — EVPN-VXLAN](../24-evpn-vxlan/README.md) — replace static HER with BGP-EVPN
- [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md) — typical underlay routing
- [Lab 11 — BGP (FRR)](../11-bgp-frr/README.md) — alternative underlay (or EVPN control plane)
