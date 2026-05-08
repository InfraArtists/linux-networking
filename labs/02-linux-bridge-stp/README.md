# Lab 02 — Linux Bridge with Spanning Tree Protocol (STP)

## Why this lab matters

A **Linux bridge** is a software Ethernet switch that lives in the kernel. It learns MAC addresses, floods unknown unicast and broadcast frames, and forwards based on its MAC table — exactly like a hardware switch. Because Linux bridges can be connected to each other through multiple paths, you can accidentally create **switching loops** that flood the network.

**Spanning Tree Protocol (STP, IEEE 802.1D)** detects redundant paths and blocks all but one, eliminating loops while keeping the redundancy available for failover.

By the end of this lab, you will:
- Create a Linux bridge and add interfaces to it
- Build a 3-bridge topology with intentional redundancy
- Enable STP and watch it block one path
- Make everything **survive a reboot** with systemd-networkd

---

## Architecture

We'll build a **3-bridge triangular topology** to demonstrate loop prevention. You can do this with **3 Linux servers** or with **a single Containerlab host** simulating all three.

### Topology

```
                ┌─────────────┐
                │  bridge-A   │
                │ (priority 0)│   ← will become the root bridge
                └──┬───────┬──┘
              link1│       │link2
                   │       │
        ┌──────────┴──┐   ┌┴────────────┐
        │  bridge-B   │───│  bridge-C   │
        │             │ link3           │
        └──────┬──────┘   └──────┬──────┘
               │                 │
            host-B           host-C
       (192.168.1.20)      (192.168.1.30)

   Without STP, frames would loop: A→B→C→A→B→C→...
   With STP, one of the three links (link1, link2, link3) is BLOCKED.
```

### IP plan

| Device | Interface | IP | Purpose |
|--------|-----------|-----|---------|
| host-A | bridge-A SVI | 192.168.1.10/24 | Test host |
| host-B | bridge-B SVI | 192.168.1.20/24 | Test host |
| host-C | bridge-C SVI | 192.168.1.30/24 | Test host |

Each "bridge" is a Linux bridge interface with a few `veth` interfaces attached for the inter-bridge links.

---

## Step 1 — Create a Linux bridge (basic)

```bash
# Create a bridge named br0
sudo ip link add name br0 type bridge

# Bring it up
sudo ip link set br0 up

# Attach two physical interfaces to the bridge
sudo ip link set eth1 master br0                         # eth1 becomes a bridge port
sudo ip link set eth2 master br0                         # eth2 becomes a bridge port

# Bring the ports up (they must be up to forward)
sudo ip link set eth1 up
sudo ip link set eth2 up

# Optionally give the bridge an IP (acts like a switch SVI)
sudo ip addr add 192.168.1.10/24 dev br0
```

Verify:

```bash
# Show bridge ports and forwarding state
bridge link show

# Show MAC address table (initially empty)
bridge fdb show br br0
```

---

## Step 2 — Enable STP on the bridge

By default, the Linux bridge driver does **not** run STP — frames will loop if you have redundant paths.

```bash
# Enable STP on br0
sudo ip link set br0 type bridge stp_state 1
#   stp_state 1 -> enable; 0 -> disable

# Optionally set the bridge priority (lower = more likely to be root)
sudo ip link set br0 type bridge priority 4096
#   priority is in increments of 4096; default = 32768
```

Show STP state:

```bash
# Show full bridge attributes including STP
ip -d link show br0 | grep -E "stp|root"

# More readable view (requires `bridge-utils` package, optional)
sudo apt install -y bridge-utils
brctl showstp br0                                        # shows root, costs, port states
```

**STP port states you will see:**
| State | Meaning |
|-------|---------|
| `disabled` | Port admin-down |
| `blocking` | Port is up, receives BPDUs, does not forward data |
| `listening` | Transitioning, no forwarding yet |
| `learning` | Learning MACs, not yet forwarding |
| `forwarding` | Normal operation |

---

## Step 3 — Build the 3-bridge loop topology with network namespaces

We'll simulate three switches on a single host using **Linux network namespaces** + **veth pairs**.

```bash
# Create three namespaces — each acts as a separate "switch"
sudo ip netns add sw-a
sudo ip netns add sw-b
sudo ip netns add sw-c

# Create a bridge inside each namespace
for ns in sw-a sw-b sw-c; do
  sudo ip netns exec $ns ip link add name br0 type bridge
  sudo ip netns exec $ns ip link set br0 up
done

# Create veth pairs between switches
#   sw-a ↔ sw-b  (link1)
sudo ip link add vab-a type veth peer name vab-b
sudo ip link set vab-a netns sw-a
sudo ip link set vab-b netns sw-b

#   sw-a ↔ sw-c  (link2)
sudo ip link add vac-a type veth peer name vac-c
sudo ip link set vac-a netns sw-a
sudo ip link set vac-c netns sw-c

#   sw-b ↔ sw-c  (link3 — creates the loop)
sudo ip link add vbc-b type veth peer name vbc-c
sudo ip link set vbc-b netns sw-b
sudo ip link set vbc-c netns sw-c

# Attach each veth end to its bridge and bring everything up
sudo ip netns exec sw-a sh -c 'ip link set vab-a master br0; ip link set vab-a up'
sudo ip netns exec sw-a sh -c 'ip link set vac-a master br0; ip link set vac-a up'

sudo ip netns exec sw-b sh -c 'ip link set vab-b master br0; ip link set vab-b up'
sudo ip netns exec sw-b sh -c 'ip link set vbc-b master br0; ip link set vbc-b up'

sudo ip netns exec sw-c sh -c 'ip link set vac-c master br0; ip link set vac-c up'
sudo ip netns exec sw-c sh -c 'ip link set vbc-c master br0; ip link set vbc-c up'

# Enable STP on all three bridges
for ns in sw-a sw-b sw-c; do
  sudo ip netns exec $ns ip link set br0 type bridge stp_state 1
done

# Make sw-a the ROOT BRIDGE by setting the lowest priority
sudo ip netns exec sw-a ip link set br0 type bridge priority 0
```

---

## Step 4 — Watch STP converge

```bash
# Wait ~30 seconds for STP to converge, then inspect
sleep 30

# Check root bridge each switch sees (should all agree on sw-a)
for ns in sw-a sw-b sw-c; do
  echo "=== $ns ==="
  sudo ip netns exec $ns bridge -d link show
done
```

You should see **one of the three links in `blocking`** state (likely `vbc-*`, the link between sw-b and sw-c, since both have a direct path to the root sw-a). The other two links will be `forwarding`.

---

## Step 5 — Verify loop prevention

```bash
# Add a test host to each switch
sudo ip netns add host-b
sudo ip netns add host-c

# Connect host-b to sw-b
sudo ip link add vhb-h type veth peer name vhb-s
sudo ip link set vhb-h netns host-b
sudo ip link set vhb-s netns sw-b
sudo ip netns exec sw-b sh -c 'ip link set vhb-s master br0; ip link set vhb-s up'
sudo ip netns exec host-b sh -c 'ip link set vhb-h up; ip addr add 192.168.1.20/24 dev vhb-h'

# Connect host-c to sw-c
sudo ip link add vhc-h type veth peer name vhc-s
sudo ip link set vhc-h netns host-c
sudo ip link set vhc-s netns sw-c
sudo ip netns exec sw-c sh -c 'ip link set vhc-s master br0; ip link set vhc-s up'
sudo ip netns exec host-c sh -c 'ip link set vhc-h up; ip addr add 192.168.1.30/24 dev vhc-h'

# Wait for STP to forward
sleep 20

# Ping from host-b to host-c — works via sw-a (the root)
sudo ip netns exec host-b ping -c 5 192.168.1.30
```

If STP were disabled, this same setup would melt your CPU with a broadcast storm. With STP, traffic flows cleanly along the spanning tree.

---

## Step 6 — Make the bridge persistent with systemd-networkd

For a **production server** with a permanent bridge, use systemd-networkd files.

Create `/etc/systemd/network/10-br0.netdev`:

```ini
# /etc/systemd/network/10-br0.netdev — defines the bridge device
[NetDev]
Name=br0
Kind=bridge

[Bridge]
STP=true                          # turn on Spanning Tree
Priority=4096                     # bridge priority
ForwardDelaySec=4                 # transition delay between port states
HelloTimeSec=2                    # BPDU send interval
```

Create `/etc/systemd/network/20-br0-network.network`:

```ini
# /etc/systemd/network/20-br0-network.network — assigns IPs to the bridge
[Match]
Name=br0

[Network]
Address=192.168.1.10/24
Gateway=192.168.1.1
```

Create `/etc/systemd/network/30-eth1-bridge.network` (and similarly for eth2):

```ini
# /etc/systemd/network/30-eth1-bridge.network — enslave eth1 to br0
[Match]
Name=eth1

[Network]
Bridge=br0
```

Enable and apply:

```bash
sudo systemctl enable --now systemd-networkd             # ensure it starts on boot
sudo networkctl reload                                   # pick up new files
sudo networkctl status br0                               # verify
```

> **Persistence note:** systemd-networkd reads `/etc/systemd/network/*.netdev` and `*.network` files on every boot. The `enable` step ensures `systemd-networkd.service` itself starts.

---

## Step 7 — Persistence with Netplan (alternative)

If you prefer Netplan, write `/etc/netplan/02-bridge.yaml`:

```yaml
network:
  version: 2
  renderer: networkd

  ethernets:
    eth1: { dhcp4: false }
    eth2: { dhcp4: false }

  bridges:
    br0:
      interfaces: [eth1, eth2]
      addresses: [192.168.1.10/24]
      parameters:
        stp: true                    # enable Spanning Tree
        priority: 4096               # lower = more likely root
        forward-delay: 4
        hello-time: 2
        max-age: 20
```

Apply:

```bash
sudo chmod 600 /etc/netplan/02-bridge.yaml
sudo netplan apply
```

---

## Step 8 — Modern STP: use mstpd for RSTP/MSTP

The kernel bridge driver only implements legacy 802.1D STP. For **RSTP (faster convergence)** or **MSTP (multiple spanning trees)**, install `mstpd`:

```bash
sudo apt install -y mstpd

# Enable mstpd as a daemon (PERSISTENCE)
sudo systemctl enable --now mstpd

# Enable user-space STP on the bridge
sudo ip link set br0 type bridge stp_state 1
sudo mstpctl setforcevers br0 rstp                       # use RSTP instead of STP

# Verify
mstpctl showbridge br0
mstpctl showport br0
```

---

## Verification checklist

- [ ] `bridge link show` shows all ports in `forwarding` or `blocking`
- [ ] `brctl showstp br0` shows a single root bridge ID
- [ ] In a redundant topology, exactly one redundant link is `blocking`
- [ ] Pings between hosts on different bridges succeed
- [ ] After reboot, the bridge and STP are reconfigured automatically
- [ ] `tcpdump -i br0 ether proto 0x4242` shows BPDU frames every 2s

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Broadcast storm / CPU at 100% | STP disabled on a redundant topology | `ip link set br0 type bridge stp_state 1` on every bridge |
| Wrong root bridge elected | Default priority everywhere; lowest MAC wins | Set `priority 0` on the desired root |
| Port stuck in `learning` | Forward-delay timer | Wait 30s, or reduce `forward-delay 4` |
| Bridge gone after reboot | Created with `ip link add`, no persistence | Use systemd-networkd or Netplan |

---

## Next steps

- [Lab 03 — Bonding & LACP](../03-bonding-lacp/README.md) — link aggregation
- [Lab 01 — VLANs (802.1Q)](../01-vlans-8021q/README.md) — VLAN-aware bridges
- [Lab 24 — EVPN-VXLAN](../24-evpn-vxlan/README.md) — modern data-center switching without STP
