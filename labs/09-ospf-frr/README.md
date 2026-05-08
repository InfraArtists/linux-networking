# Lab 09 — OSPF with FRRouting (FRR)

## Why this lab matters

**OSPF (Open Shortest Path First)** is the most widely deployed link-state routing protocol inside enterprise networks. Every router builds a complete map of the network (the **Link State Database / LSDB**), runs Dijkstra's SPF algorithm, and computes the shortest path to every destination. Unlike static routes, OSPF reacts automatically when a link fails — it converges in seconds without human intervention.

**FRRouting (FRR)** is the open-source routing suite that brings OSPF (and BGP, IS-IS, RIP, EIGRP, PIM, LDP, and more) to Linux. FRR runs as a set of systemd-managed daemons and uses a Cisco-like CLI called **`vtysh`**, which makes it familiar if you've used IOS.

By the end of this lab, you will:
- Install FRR and enable the OSPF daemon (`ospfd`)
- Build a 3-router OSPF topology in a single area
- Watch neighbors form and routes propagate
- Use loopbacks as router IDs (the right way)
- Configure **persistent** FRR config that survives a reboot

---

## Architecture

We need **3 Linux nodes** acting as routers, connected in a triangle. Each node runs FRR. We'll use the **Containerlab + FRR** approach from [Lab 00](../00-lab-setup-containerlab/README.md), but the same `frr.conf` works on any Debian/Ubuntu host.

### Topology

```
              Area 0 (Backbone)
                                              Loopbacks (used as Router IDs)
                                              r1: 1.1.1.1/32
                                              r2: 2.2.2.2/32
                                              r3: 3.3.3.3/32

              ┌──────┐
              │  r1  │── eth1 ─────────── eth1 ──┐
              │      │                            │
              └──┬───┘                            ▼
                 │                          ┌──────┐
                 │ eth2                     │  r2  │
                 │                          │      │
                 ▼                          └──┬───┘
              ┌──────┐ ◄──── eth2 ────────────┘
              │  r3  │
              │      │
              └──────┘
```

### IP plan

| Link | Subnet | r1 IP | r2 IP | r3 IP |
|------|--------|-------|-------|-------|
| r1-r2 (eth1↔eth1) | 10.0.12.0/30 | 10.0.12.1 | 10.0.12.2 | — |
| r1-r3 (eth2↔eth1) | 10.0.13.0/30 | 10.0.13.1 | — | 10.0.13.3 |
| r2-r3 (eth2↔eth2) | 10.0.23.0/30 | — | 10.0.23.2 | 10.0.23.3 |
| Loopback | /32 | 1.1.1.1 | 2.2.2.2 | 3.3.3.3 |

---

## Step 1 — Install FRR (on every router)

```bash
# Install FRR package and Python integration
sudo apt update
sudo apt install -y frr frr-pythontools

# Verify version (FRR 8.x or newer recommended)
sudo /usr/lib/frr/frrinit.sh status                      # check daemon state
vtysh -V                                                 # CLI version
```

> **Persistence note:** The `frr` package installs a systemd unit `frr.service` that's enabled by default and reads `/etc/frr/daemons` and `/etc/frr/frr.conf` on every boot.

---

## Step 2 — Enable the OSPF daemon

FRR starts only `zebra` (the route manager) by default; you must explicitly enable each routing daemon you want.

```bash
# Edit the daemons list
sudo sed -i 's/^ospfd=no/ospfd=yes/' /etc/frr/daemons
#    /etc/frr/daemons is a key=value file:
#       zebra=yes      <- always on; manages kernel routing table
#       ospfd=yes      <- we just enabled this
#       bgpd=no        <- leave off until you need it

# Restart FRR to start ospfd
sudo systemctl restart frr
sudo systemctl status frr --no-pager
```

Verify ospfd is running:

```bash
ps aux | grep ospfd                                      # process should exist
sudo vtysh -c "show daemons"                             # vtysh confirms loaded daemons
```

---

## Step 3 — Configure interfaces (do this on every router)

Use whichever method you prefer (Netplan, systemd-networkd, or `ip` for testing). For brevity, here's the temporary `ip` form on **r1**:

```bash
# Loopback (the future OSPF router ID)
sudo ip addr add 1.1.1.1/32 dev lo

# Link to r2
sudo ip link set eth1 up
sudo ip addr add 10.0.12.1/30 dev eth1

# Link to r3
sudo ip link set eth2 up
sudo ip addr add 10.0.13.1/30 dev eth2
```

Repeat with the appropriate IPs on r2 and r3.

For persistence, use Netplan / systemd-networkd as in [Lab 04](../04-static-routing/README.md).

---

## Step 4 — Configure OSPF on r1 via vtysh

`vtysh` is FRR's unified CLI. It looks and feels like Cisco IOS.

```bash
# Open the FRR CLI
sudo vtysh
```

Inside vtysh:

```
r1# configure terminal

! Set a hostname so prompts are clear
r1(config)# hostname r1

! Define the OSPF process (single-area, so only "area 0")
r1(config)# router ospf
r1(config-router)# ospf router-id 1.1.1.1
!   router-id should be unique per router; loopback IPs are conventional

! Network statements: enable OSPF on interfaces matching these subnets
r1(config-router)# network 10.0.12.0/30 area 0
r1(config-router)# network 10.0.13.0/30 area 0
r1(config-router)# network 1.1.1.1/32 area 0
!   "area 0" = backbone

! Make the loopback a passive interface (don't send Hellos out it)
r1(config-router)# passive-interface lo

r1(config-router)# exit
r1(config)# exit
r1# write memory                                          ! save config to /etc/frr/frr.conf
r1# exit
```

> **Persistence note:** `write memory` (or `write file`) atomically writes the running config to `/etc/frr/frr.conf`. On reboot, FRR reads that file. **Do not use `ip` commands for permanent config — always use `vtysh` + `write memory`** so FRR knows about the state.

---

## Step 5 — Configure r2 and r3

**On r2:**

```
configure terminal
hostname r2
router ospf
 ospf router-id 2.2.2.2
 network 10.0.12.0/30 area 0
 network 10.0.23.0/30 area 0
 network 2.2.2.2/32 area 0
 passive-interface lo
exit
write memory
```

**On r3:**

```
configure terminal
hostname r3
router ospf
 ospf router-id 3.3.3.3
 network 10.0.13.0/30 area 0
 network 10.0.23.0/30 area 0
 network 3.3.3.3/32 area 0
 passive-interface lo
exit
write memory
```

---

## Step 6 — Verify neighbor adjacencies

After ~30 seconds, OSPF neighbors should reach the `Full` state.

On **r1**:

```bash
sudo vtysh -c "show ip ospf neighbor"
```

Expected output:

```
Neighbor ID     Pri State           Up Time  Dead Time Address    Interface
2.2.2.2           1 Full/Backup     00:00:30 00:00:35  10.0.12.2  eth1:10.0.12.1
3.3.3.3           1 Full/DR         00:00:25 00:00:38  10.0.13.3  eth2:10.0.13.1
```

What to look for:
- **State = `Full`** means the LSDBs are fully synced (good)
- States stuck at `Init` / `2-Way` / `ExStart` / `Exchange` indicate problems (see Troubleshooting)

---

## Step 7 — Verify routes

```bash
# OSPF-learned routes
sudo vtysh -c "show ip route ospf"

# All routes in the kernel
ip route
```

You should see remote loopbacks installed:

```
O   2.2.2.2/32 [110/20] via 10.0.12.2, eth1, weight 1, 00:00:30
O   3.3.3.3/32 [110/20] via 10.0.13.3, eth2, weight 1, 00:00:30
O   10.0.23.0/30 [110/20] via 10.0.12.2, eth1, weight 1, 00:00:30
                          via 10.0.13.3, eth2, weight 1, 00:00:30
```

The double `via` for `10.0.23.0/30` is **ECMP (Equal Cost Multi-Path)** — both r2 and r3 are equally good next-hops.

---

## Step 8 — Inspect the LSDB

```bash
sudo vtysh -c "show ip ospf database"
```

You'll see Type 1 (Router) and Type 2 (Network) LSAs from each router. Every router has the same LSDB after sync — that's the point of a link-state protocol.

```bash
# Look at one specific LSA
sudo vtysh -c "show ip ospf database router 1.1.1.1"
```

---

## Step 9 — Test convergence

From r1, ping r3's loopback through r2:

```bash
sudo vtysh -c "show ip route 3.3.3.3"
ping -c 5 3.3.3.3
```

Now break the direct r1-r3 link:

```bash
sudo ip link set eth2 down                               # simulate cable pull on r1
```

Watch the route get re-computed (after ~5–40 seconds depending on timers):

```bash
sudo vtysh -c "show ip ospf neighbor"                    # r3 neighbor should be gone
sudo vtysh -c "show ip route 3.3.3.3"                    # now via r2 (10.0.12.2)
ping -c 3 3.3.3.3                                        # still works, via r2
```

Restore the link:

```bash
sudo ip link set eth2 up
```

---

## Step 10 — Tune OSPF (optional but useful)

Aggressive timers and BFD make convergence sub-second instead of multi-second.

```
configure terminal
interface eth1
 ip ospf hello-interval 2                                 ! Hellos every 2s (default 10s)
 ip ospf dead-interval 8                                  ! Down after 8s of no Hellos
 ip ospf network point-to-point                           ! skip DR/BDR election on /30 links
exit

! Even better: BFD for sub-second detection (see Lab 28)
interface eth1
 ip ospf bfd

write memory
```

Verify:

```bash
sudo vtysh -c "show ip ospf interface eth1"              # should show new timers
```

---

## Step 11 — Authenticate OSPF Hellos (production-grade)

```
configure terminal
interface eth1
 ip ospf authentication message-digest                    ! enable MD5 auth on this interface
 ip ospf message-digest-key 1 md5 MySharedSecret123       ! key id 1, password
exit

router ospf
 area 0 authentication message-digest                     ! force auth in area 0

write memory
```

Apply the same key on the neighboring router. Mismatched keys → adjacency stuck at `Init`.

---

## Step 12 — Where the persistent config lives

```bash
# The single file FRR loads on boot
sudo cat /etc/frr/frr.conf

# It looks like this (after Steps 4–5):
#   frr version 8.x
#   frr defaults traditional
#   hostname r1
#   !
#   interface lo
#    ip address 1.1.1.1/32
#   !
#   router ospf
#    ospf router-id 1.1.1.1
#    network 10.0.12.0/30 area 0
#    network 10.0.13.0/30 area 0
#    network 1.1.1.1/32 area 0
#    passive-interface lo
#   !
```

You can also edit this file directly and `systemctl reload frr`. But `vtysh` + `write memory` is safer because it validates syntax.

```bash
# Reload after manual edit
sudo systemctl reload frr
```

---

## Verification checklist

- [ ] `systemctl is-enabled frr` returns `enabled`
- [ ] `vtysh -c "show daemons"` shows `ospfd: running`
- [ ] All OSPF neighbors are in `Full` state
- [ ] `show ip route ospf` shows remote loopbacks via the right next-hops
- [ ] After breaking a link, traffic reroutes within ~10 seconds (or sub-second with BFD)
- [ ] After `sudo reboot`, OSPF comes back automatically and adjacencies re-form

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Neighbor stuck in `Init` | One side sees Hellos, the other doesn't | Check both directions; firewall blocking 224.0.0.5? |
| Neighbor stuck in `ExStart` / `Exchange` | **MTU mismatch** (most common) | Make MTU match on both ends, or `ip ospf mtu-ignore` |
| Wrong DR elected | Default priority everywhere | Use `ip ospf network point-to-point` on /30 links |
| `network` statement isn't activating an interface | Subnet doesn't match | Use exact subnet, or use `ip ospf 1 area 0` directly under interface |
| `ospfd not running` | `/etc/frr/daemons` not edited | `sed -i 's/^ospfd=no/ospfd=yes/' /etc/frr/daemons` and `systemctl restart frr` |
| `Permission denied` opening `vtysh` | User not in `frrvty` group | `sudo usermod -aG frrvty,frr $USER` and re-login |

---

## Useful diagnostic commands

```bash
sudo vtysh -c "show ip ospf"                             # process summary
sudo vtysh -c "show ip ospf interface"                   # per-interface state
sudo vtysh -c "show ip ospf neighbor"                    # adjacencies
sudo vtysh -c "show ip ospf database"                    # LSDB
sudo vtysh -c "show ip route ospf"                       # OSPF routes only
sudo vtysh -c "show running-config"                      # current FRR config
sudo journalctl -u frr -f                                # live FRR logs
```

---

## Multi-area OSPF (preview)

Once single-area is solid, split your network:

```
router ospf
 ospf router-id 1.1.1.1
 network 10.0.12.0/30 area 0          ! backbone
 network 10.10.0.0/16 area 1          ! branch area
 area 1 stub                           ! make area 1 a stub
```

See the [protocol deep-dive in the roadmap](../../cisco_routing_roadmap.md#b2-ospf-open-shortest-path-first) for area types, LSA types 3-7, virtual links, etc.

---

## Persistence summary

| What | How it persists |
|------|-----------------|
| FRR daemons (zebra, ospfd) | `/etc/frr/daemons` + `frr.service` |
| OSPF config | `/etc/frr/frr.conf` (written by `write memory`) |
| Interface IPs | Netplan / systemd-networkd |
| Service auto-start | `systemctl enable frr` (default) |

---

## Next steps

- [Lab 11 — BGP with FRR](../11-bgp-frr/README.md) — the protocol of the internet
- [Lab 10 — IS-IS with FRR](../10-isis-frr/README.md) — link-state, ISP-style
- [Lab 28 — BFD](../28-bfd/README.md) — sub-second OSPF convergence
- [Lab 32 — Network Automation](../32-network-automation/README.md) — Ansible playbooks for FRR
