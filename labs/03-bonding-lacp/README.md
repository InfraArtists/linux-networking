# Lab 03 — Bonding (Link Aggregation / LACP) on Linux

## Why this lab matters

When you have two physical links between two devices, you can either let one sit idle as a backup or **combine them into one logical link** for both bandwidth (sum of throughput) and redundancy (if one cable dies, the other carries on). On Cisco this is **EtherChannel**; the open standard is **LACP (Link Aggregation Control Protocol, IEEE 802.3ad)**.

Linux supports link aggregation through the **bonding driver** (and the newer `team` driver). The bonding driver supports several modes; `mode=4` (802.3ad) is **LACP** and is what you should use against a real switch.

By the end of this lab, you will:
- Understand the most common bonding modes
- Build an LACP bond between two interfaces
- Test failover by pulling a "cable"
- Make the bond **persistent across reboots** with Netplan and systemd-networkd

---

## Architecture

You need **2 nodes connected by 2 parallel links**. In a real lab this means two NICs from server-A going to two NICs on server-B (or a switch).

### Topology

```
   ┌───────────────┐                    ┌───────────────┐
   │   server-A    │  ┌── eth1 ──┐      │   server-B    │
   │               │  │          │      │               │
   │   bond0 ──────┤  │          │  ────┤── bond0       │
   │  192.168.1.1  │  └── eth2 ──┘      │  192.168.1.2  │
   │               │                    │               │
   └───────────────┘                    └───────────────┘
            │                                    │
            └──── bond0 = LACP(eth1, eth2) ──────┘
```

If either eth1 or eth2 fails, traffic continues on the surviving link.

### IP plan

| Device | Bond | IP |
|--------|------|-----|
| server-A | bond0 | 192.168.1.1/24 |
| server-B | bond0 | 192.168.1.2/24 |

---

## Bonding modes — pick the right one

| Mode | Name | When to use |
|------|------|-------------|
| 0 | balance-rr | Round-robin packet distribution; needs port-channel on switch |
| 1 | active-backup | One NIC active, others standby; works with ANY switch (no config required) |
| 2 | balance-xor | Load balance by hash; needs static port-channel on switch |
| 3 | broadcast | Send everything on every link (rare — for special HA setups) |
| **4** | **802.3ad (LACP)** | **Standard link aggregation — needs LACP on the switch side** |
| 5 | balance-tlb | Adaptive transmit load balancing; no switch support needed |
| 6 | balance-alb | Adaptive load balancing TX+RX; no switch support needed |

**The two you'll use 95% of the time:**
- **`active-backup`** — when the other side isn't a managed switch (e.g., simple uplink to two SOHO routers)
- **`802.3ad` (LACP)** — when both sides support LACP (any enterprise switch, Linux-to-Linux)

---

## Step 1 — Load the bonding kernel module

```bash
# Check if bonding is loaded
lsmod | grep bonding

# Load it now
sudo modprobe bonding

# Make it load on boot (PERSISTENCE)
echo "bonding" | sudo tee /etc/modules-load.d/bonding.conf
```

> **Persistence note:** Files in `/etc/modules-load.d/` are read by `systemd-modules-load.service` at boot.

---

## Step 2 — Create the bond temporarily (for understanding)

This is the manual way; we'll switch to persistent config in Step 3.

```bash
# Create bond0 with LACP (mode=4 = 802.3ad)
sudo ip link add bond0 type bond mode 802.3ad miimon 100 lacp_rate fast
#   mode 802.3ad   -> LACP
#   miimon 100     -> check link state every 100ms
#   lacp_rate fast -> exchange LACPDUs every 1s instead of 30s (quicker failover)

# Bring slave interfaces DOWN (required before adding to bond)
sudo ip link set eth1 down
sudo ip link set eth2 down

# Add slaves to the bond
sudo ip link set eth1 master bond0
sudo ip link set eth2 master bond0

# Bring everything back up
sudo ip link set eth1 up
sudo ip link set eth2 up
sudo ip link set bond0 up

# Assign the IP to the BOND, not the slaves
sudo ip addr add 192.168.1.1/24 dev bond0
```

Inspect the bond:

```bash
# Detailed kernel view
cat /proc/net/bonding/bond0
#   Look for "Aggregator status" -> "OK" if LACP is up
#   "Slave Interface: eth1 -> Link Failure Count: 0"

# Show with ip
ip -d link show bond0
```

---

## Step 3 — Persistent LACP bond with Netplan

Create `/etc/netplan/03-bond.yaml` on **server-A**:

```yaml
# /etc/netplan/03-bond.yaml
network:
  version: 2
  renderer: networkd

  ethernets:
    eth1: { dhcp4: false }
    eth2: { dhcp4: false }

  bonds:
    bond0:
      interfaces: [eth1, eth2]
      addresses: [192.168.1.1/24]
      parameters:
        mode: 802.3ad                # LACP
        lacp-rate: fast              # 1s LACPDU instead of 30s
        mii-monitor-interval: 100    # link check every 100 ms
        transmit-hash-policy: layer3+4   # hash on src/dst IP+port for spread
```

For server-B, just change the address to `192.168.1.2/24`.

Apply:

```bash
sudo chmod 600 /etc/netplan/03-bond.yaml
sudo netplan generate                                    # validate YAML
sudo netplan apply                                       # apply now and persist
```

Verify:

```bash
ip -d link show bond0                                    # should show "bond mode 802.3ad"
cat /proc/net/bonding/bond0                              # detailed LACP state
```

---

## Step 4 — Persistent LACP bond with systemd-networkd

If you don't use Netplan, write three files.

`/etc/systemd/network/10-bond0.netdev`:

```ini
[NetDev]
Name=bond0
Kind=bond

[Bond]
Mode=802.3ad
LACPTransmitRate=fast
MIIMonitorSec=0.1s
TransmitHashPolicy=layer3+4
```

`/etc/systemd/network/20-bond0.network`:

```ini
[Match]
Name=bond0

[Network]
Address=192.168.1.1/24
Gateway=192.168.1.254
```

`/etc/systemd/network/30-eth1.network` (and similar for eth2):

```ini
[Match]
Name=eth1

[Network]
Bond=bond0
```

Apply:

```bash
sudo systemctl enable --now systemd-networkd
sudo networkctl reload
sudo networkctl status bond0
```

---

## Step 5 — Test failover

Set up a continuous ping from server-A:

```bash
ping 192.168.1.2                                         # leave running
```

In another terminal, simulate a failure:

```bash
# "Pull the cable" on eth1
sudo ip link set eth1 down

# Watch the ping — at most 1-2 packets should drop, then continue
# Reverse:
sudo ip link set eth1 up
```

Check the bond state during the test:

```bash
watch -n 1 'cat /proc/net/bonding/bond0 | grep -E "Slave Interface|MII Status|Speed"'
```

You should see one slave change from `MII Status: up` to `down` and back.

---

## Step 6 — Verify against a switch (real-world)

If you connect bond0 to an enterprise switch, configure the switch side as LACP. Example Cisco IOS:

```
Switch(config)# interface range Gi1/0/1-2
Switch(config-if-range)# channel-group 1 mode active
Switch(config-if-range)# channel-protocol lacp
Switch(config-if-range)# exit
Switch(config)# interface Port-channel1
Switch(config-if)# switchport mode trunk
```

`mode active` is what tells the switch to **initiate** LACP. The Linux side uses `lacp_rate fast` to negotiate quickly.

---

## Step 7 — Bonding modes you might also want

### active-backup (no switch config required)

Use when the upstream isn't LACP-capable (two ISPs, two unmanaged switches, etc.):

```yaml
# Netplan snippet
parameters:
  mode: active-backup
  primary: eth1                    # prefer eth1 when both are up
  mii-monitor-interval: 100
```

### balance-tlb (transmit load balance, no switch help)

Use for outbound load-spreading without negotiation:

```yaml
parameters:
  mode: balance-tlb
  mii-monitor-interval: 100
```

---

## Verification checklist

- [ ] `cat /proc/net/bonding/bond0` shows `Bonding Mode: IEEE 802.3ad`
- [ ] `Aggregator status` is `OK` (LACP negotiated)
- [ ] Both slaves show `MII Status: up`
- [ ] After `ip link set eth1 down`, traffic still flows via eth2
- [ ] After reboot, `bond0` exists and has the same IP
- [ ] On the switch side, `show etherchannel summary` (Cisco) shows the port-channel as `(P)` (bundled)

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Aggregator status: OFF` | Switch not configured for LACP | Configure `channel-group N mode active` on the switch |
| Only one slave forwarding traffic | `mode=active-backup` (intentional) | Use `802.3ad` if you wanted aggregation |
| Bond gone after reboot | Created with `ip link add`, no persistence | Use Netplan or systemd-networkd |
| `bonding: Error: bond is up - can't enslave eth1` | Tried to enslave a UP interface | Set the interface DOWN first, then enslave, then UP |
| Throughput is exactly 1 link's worth | Hash collision: same flow always picks same link | Use `layer3+4` hash policy and many flows |

---

## Persistence summary

| Component | File | Survives reboot |
|-----------|------|-----------------|
| Bonding kernel module | `/etc/modules-load.d/bonding.conf` | ✅ |
| Bond definition | `/etc/netplan/*.yaml` or `/etc/systemd/network/*.netdev` | ✅ |
| IP address on bond | Same files as above | ✅ |

---

## Next steps

- [Lab 02 — Linux Bridge & STP](../02-linux-bridge-stp/README.md) — combine bonding with bridges (very common)
- [Lab 26 — VRRP with keepalived](../26-vrrp-keepalived/README.md) — gateway redundancy on top of bonded uplinks
- [Lab 24 — EVPN-VXLAN](../24-evpn-vxlan/README.md) — modern multi-homing without bonding
