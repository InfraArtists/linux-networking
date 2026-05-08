# Lab 01 — VLANs (802.1Q) on Linux

## Why this lab matters

A **VLAN (Virtual LAN)** lets you carve a single physical Ethernet network into multiple isolated broadcast domains. Without VLANs, every device on a switch shares the same broadcast space; with VLANs, you can put accounting on VLAN 10, engineering on VLAN 20, and they cannot see each other's traffic — even though both connect to the same switch.

VLANs are the foundation of **enterprise switching**, and Linux supports them natively via the **8021q kernel module**.

By the end of this lab, you will:
- Create VLAN sub-interfaces on Linux
- Build a "trunk" port that carries multiple VLANs
- Test isolation: hosts in VLAN 10 cannot reach hosts in VLAN 20
- Make all configuration **survive a reboot** using Netplan

---

## Architecture

We need **2 Linux servers** connected by an Ethernet link (or via a virtual bridge in Containerlab/VirtualBox). Each server will host two "logical hosts" — one in VLAN 10 and one in VLAN 20.

### Topology

```
                         802.1Q Trunk
   ┌───────────────┐  (VLAN 10 + 20)  ┌───────────────┐
   │   server-A    │ eth1 ─── eth1   │   server-B    │
   │               │═════════════════│               │
   │  vlan10:      │                  │  vlan10:      │
   │   192.168.10.1│                  │   192.168.10.2│
   │  vlan20:      │                  │  vlan20:      │
   │   192.168.20.1│                  │   192.168.20.2│
   └───────────────┘                  └───────────────┘
```

The physical link `eth1 ↔ eth1` is a **trunk**: it carries tagged frames for both VLAN 10 and VLAN 20.

### IP plan

| Device | Interface | VLAN | IP |
|--------|-----------|------|-----|
| server-A | eth1.10 | 10 | 192.168.10.1/24 |
| server-A | eth1.20 | 20 | 192.168.20.1/24 |
| server-B | eth1.10 | 10 | 192.168.10.2/24 |
| server-B | eth1.20 | 20 | 192.168.20.2/24 |

---

## Step 1 — Verify the 8021q kernel module is loaded

```bash
# Check if 8021q is loaded
lsmod | grep 8021q

# If not loaded, load it now
sudo modprobe 8021q                                      # load the kernel module

# Make sure it loads on every boot (PERSISTENCE)
echo "8021q" | sudo tee -a /etc/modules-load.d/8021q.conf
```

> **Persistence note:** Files in `/etc/modules-load.d/` are read by `systemd-modules-load.service` on boot. Any module name listed there is loaded automatically.

---

## Step 2 — Create VLAN interfaces (temporary, for testing)

On **server-A**:

```bash
# Bring the physical interface up first
sudo ip link set eth1 up                                 # raise the trunk

# Create a VLAN 10 sub-interface on top of eth1
sudo ip link add link eth1 name eth1.10 type vlan id 10
#   link eth1            -> parent (physical) interface
#   name eth1.10         -> name of the new sub-interface
#   type vlan id 10      -> 802.1Q tag value to push/pop

# Create a VLAN 20 sub-interface
sudo ip link add link eth1 name eth1.20 type vlan id 20

# Bring the VLAN sub-interfaces up
sudo ip link set eth1.10 up
sudo ip link set eth1.20 up

# Assign IP addresses
sudo ip addr add 192.168.10.1/24 dev eth1.10
sudo ip addr add 192.168.20.1/24 dev eth1.20
```

On **server-B**, repeat with `192.168.10.2/24` and `192.168.20.2/24`.

---

## Step 3 — Quick test (before persistence)

From server-A:

```bash
ping -c 3 192.168.10.2                                   # should succeed (both in VLAN 10)
ping -c 3 192.168.20.2                                   # should succeed (both in VLAN 20)
```

From server-A, try crossing VLANs **without a router**:

```bash
# Try to reach 192.168.20.2 from VLAN 10 by forcing source
ping -I eth1.10 -c 3 192.168.20.2                        # should FAIL — different broadcast domains
```

This proves VLANs isolate traffic.

---

## Step 4 — Make it persistent with Netplan (Ubuntu 22.04+)

Ubuntu uses **Netplan** as the default network configuration tool. Netplan writes simple YAML files that get rendered into systemd-networkd or NetworkManager config.

Edit `/etc/netplan/01-vlans.yaml` on **server-A**:

```yaml
# /etc/netplan/01-vlans.yaml
network:
  version: 2
  renderer: networkd            # use systemd-networkd as the backend

  ethernets:
    eth1:                       # the physical/trunk interface
      dhcp4: false
      dhcp6: false
      optional: true            # don't block boot if eth1 is down

  vlans:
    eth1.10:                    # VLAN 10 sub-interface
      id: 10
      link: eth1
      addresses:
        - 192.168.10.1/24

    eth1.20:                    # VLAN 20 sub-interface
      id: 20
      link: eth1
      addresses:
        - 192.168.20.1/24
```

On **server-B**, use the same file but with `.2` IPs.

Apply the config:

```bash
# Set tight permissions (Netplan requires this on newer Ubuntu)
sudo chmod 600 /etc/netplan/01-vlans.yaml

# Validate the YAML syntax
sudo netplan generate

# Apply the configuration
sudo netplan apply
```

Verify the VLAN interfaces survived:

```bash
ip -d link show eth1.10                                  # -d shows VLAN-specific details
ip addr show eth1.10
```

You should see the VLAN ID and protocol `802.1Q`.

---

## Step 4b — Alternative: persistent config with Debian's `/etc/network/interfaces`

If you're on Debian or older Ubuntu using ifupdown:

```bash
sudo apt install -y vlan                                 # install vlan helper package
```

Edit `/etc/network/interfaces`:

```
# /etc/network/interfaces — Debian VLAN style

auto eth1
iface eth1 inet manual                                   # bring eth1 up but don't assign IP

auto eth1.10
iface eth1.10 inet static
    address 192.168.10.1
    netmask 255.255.255.0
    vlan-raw-device eth1

auto eth1.20
iface eth1.20 inet static
    address 192.168.20.1
    netmask 255.255.255.0
    vlan-raw-device eth1
```

Then:

```bash
sudo systemctl restart networking
```

---

## Step 5 — Inspect the trunk traffic

To see VLAN tags on the wire, run `tcpdump` on the parent interface:

```bash
# Capture frames on the physical interface and decode VLAN tags
sudo tcpdump -i eth1 -n -e vlan
#   -i eth1   -> capture on the trunk
#   -n        -> don't resolve names
#   -e        -> include link-layer headers (so we see VLAN tags)
#   vlan      -> filter to only show 802.1Q frames
```

Generate traffic from another terminal:

```bash
ping -c 3 192.168.10.2
```

In tcpdump you'll see frames marked `vlan 10`.

---

## Step 6 — Inter-VLAN routing (optional bonus)

To allow VLAN 10 to reach VLAN 20, enable IP forwarding and add static routes (or run a routing daemon).

```bash
# Enable IPv4 forwarding TEMPORARILY
sudo sysctl -w net.ipv4.ip_forward=1

# Make it PERSISTENT
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forwarding.conf
sudo sysctl --system                                     # reload all sysctl files
```

> **Persistence note:** Files in `/etc/sysctl.d/*.conf` are read by `systemd-sysctl.service` on every boot.

---

## Verification checklist

- [ ] `lsmod | grep 8021q` shows the module loaded
- [ ] `ip -d link show eth1.10` shows `vlan protocol 802.1Q id 10`
- [ ] Ping inside the same VLAN works (server-A → server-B on VLAN 10)
- [ ] Ping across VLANs fails without a router
- [ ] After `sudo reboot`, all VLAN interfaces come back automatically
- [ ] `tcpdump -e vlan` shows tagged frames on the trunk

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Cannot find device "eth1.10"` after reboot | 8021q module not loaded | Verify `/etc/modules-load.d/8021q.conf` exists |
| Pings inside VLAN fail | Switch / virtual bridge stripping tags | Confirm trunk port allows VLANs 10 & 20 |
| Netplan apply hangs | YAML indentation error | `sudo netplan generate` will print the line |
| Frames have no VLAN tag in tcpdump | NIC offload stripping tags | Disable: `sudo ethtool -K eth1 rxvlan off txvlan off` |

---

## Next steps

- [Lab 02 — Linux Bridge & STP](../02-linux-bridge-stp/README.md) — build a software switch
- [Lab 04 — Static Routing](../04-static-routing/README.md) — route between VLANs
- [Lab 07 — VRFs](../07-vrf/README.md) — multi-tenant routing tables
