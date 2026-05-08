# Lab 28 — BFD: Sub-Second Failure Detection

## Why this lab matters

Standard routing protocols detect a dead neighbor by missing keepalive packets — OSPF takes 40 seconds by default, BGP takes 180 seconds. That's an eternity for modern networks where failover should happen in **under a second**.

**BFD (Bidirectional Forwarding Detection, RFC 5880)** is a tiny, protocol-agnostic Hello mechanism. Two routers send each other small UDP packets every 50–300 ms; if a few in a row are missed, BFD declares the path down and **immediately notifies every upstream protocol** (OSPF, BGP, IS-IS, static routes). Convergence drops from seconds to milliseconds.

By the end of this lab, you will:
- Configure BFD between two FRR routers
- Wire BFD into OSPF and BGP for fast failover
- Use BFD to monitor a static-route next-hop
- Persist all configuration

---

## Architecture

We extend the OSPF lab from [Lab 09](../09-ospf-frr/README.md) by adding BFD between two routers. You can also do this on a BGP-only topology like [Lab 11](../11-bgp-frr/README.md).

### Topology

```
           ┌────────┐                       ┌────────┐
           │   r1   │ ◄────── BFD ────────► │   r2   │
           │        │   (UDP/3784)           │        │
           │ 10.0.12│                        │.0/30   │
           │  .1    │                        │ .2     │
           └────┬───┘                        └────┬───┘
                │                                 │
                │            and                  │
                │                                 │
                │ ◄────── OSPF / BGP ─────────►  │
                │      (notified by BFD)          │
```

### IP plan

| Element | IP |
|---------|-----|
| r1.eth1 | 10.0.12.1/30 |
| r2.eth1 | 10.0.12.2/30 |
| r1 loopback | 1.1.1.1/32 |
| r2 loopback | 2.2.2.2/32 |

---

## Step 1 — Install FRR and enable bfdd

```bash
sudo apt update
sudo apt install -y frr frr-pythontools

# Enable the BFD daemon (and ospfd, bgpd if you'll integrate them)
sudo sed -i 's/^bfdd=no/bfdd=yes/' /etc/frr/daemons
sudo sed -i 's/^ospfd=no/ospfd=yes/' /etc/frr/daemons
sudo sed -i 's/^bgpd=no/bgpd=yes/' /etc/frr/daemons

sudo systemctl restart frr
sudo systemctl enable frr

# Confirm bfdd is running
sudo vtysh -c "show daemons" | grep bfdd
```

---

## Step 2 — Configure BFD on r1

Open vtysh on **r1**:

```
sudo vtysh
configure terminal

bfd
 ! Define the BFD peer
 peer 10.0.12.2
  ! Aggressive timers — adjust to your environment
  detect-multiplier 3              ! declare down after 3 missed packets
  receive-interval 100              ! min interval at which we accept BFD packets (ms)
  transmit-interval 100             ! how often we send BFD packets (ms)
  no shutdown                       ! activate this peer
 exit
exit

write memory
```

> **Note:** `100 ms x 3 = 300 ms` failure detection. You can go down to ~50 ms if your kernel and NICs handle the packet rate (typical for modern Linux on bare metal).

---

## Step 3 — Configure BFD on r2

Mirror the config:

```
sudo vtysh
configure terminal

bfd
 peer 10.0.12.1
  detect-multiplier 3
  receive-interval 100
  transmit-interval 100
  no shutdown
 exit
exit

write memory
```

---

## Step 4 — Verify the BFD session

```bash
# Show all BFD peers
sudo vtysh -c "show bfd peers"
```

Expected output:
```
BFD Peers:
  peer 10.0.12.2 vrf default interface eth1
        ID: 12345678
        Remote ID: 87654321
        Active mode
        Status: up
        Uptime: 0:00:30
        Diagnostics: ok
        Local timers:
                Detect-multiplier: 3
                Receive interval: 100ms
                Transmission interval: 100ms
                Echo transmission interval: disabled
        Remote timers:
                Detect-multiplier: 3
                Receive interval: 100ms
                Transmission interval: 100ms
                Echo transmission interval: disabled
```

`Status: up` is what you want. If it stays at `down`, see Troubleshooting.

---

## Step 5 — Tie BFD into OSPF

Now make OSPF use BFD for sub-second neighbor-down detection:

```
configure terminal
interface eth1
 ip ospf bfd                              ! enable OSPF<->BFD integration on this interface
exit

! Or globally:
router ospf
 bfd                                       ! enable for all OSPF interfaces
exit

write memory
```

Repeat on **r2**.

Verify:

```bash
sudo vtysh -c "show ip ospf interface eth1" | grep -i bfd
sudo vtysh -c "show ip ospf neighbor"
```

You should see `BFD: Enabled` in the interface output.

---

## Step 6 — Tie BFD into BGP

```
configure terminal
router bgp 65001
 ! Apply BFD to a specific neighbor
 neighbor 10.0.12.2 bfd
exit

write memory
```

If `bfdd` is running, FRR automatically creates a BFD session for that BGP peer. Verify:

```bash
sudo vtysh -c "show bgp neighbor 10.0.12.2" | grep -i bfd
```

---

## Step 7 — Test failover

Run a continuous ping that goes via OSPF:

```bash
# On r1
ping 2.2.2.2                              # remote loopback, learned via OSPF
```

Then induce a failure on r2:

```bash
# On r2 — simulate sudden link death
sudo ip link set eth1 down
```

Without BFD, OSPF would notice in ~40 seconds. **With BFD configured at 100 ms × 3, the OSPF neighbor goes down in ~300 ms** and the route is removed essentially instantly.

```bash
sudo vtysh -c "show ip ospf neighbor"     # neighbor gone
sudo vtysh -c "show bfd peers"            # status: down
```

---

## Step 8 — BFD for static routes (poor man's HA)

Static routes have no inherent next-hop liveness check. BFD can fix that:

```
configure terminal

! Define a tracked BFD peer
bfd
 peer 10.0.12.2
  no shutdown
exit

! Add a static route that's only valid while the BFD peer is up
ip route 192.168.99.0/24 10.0.12.2 bfd        ! "bfd" keyword ties route to BFD peer

write memory
```

If the BFD session goes down, FRR yanks the static route within 300 ms. This is how you implement floating-static failover that converges fast.

---

## Step 9 — Multi-hop BFD (across multiple routers)

For iBGP peers that are several hops apart (peering on loopbacks via an IGP), use **multi-hop BFD**:

```
bfd
 peer 2.2.2.2 multihop local-address 1.1.1.1
  detect-multiplier 4
  receive-interval 250
  transmit-interval 250
  no shutdown
 exit
exit
```

Then attach to the iBGP neighbor:

```
router bgp 65000
 neighbor 2.2.2.2 bfd
```

---

## Step 10 — Echo mode (saves CPU on one side)

In **asynchronous echo mode**, one side reflects packets back. Useful when one side is slower:

```
bfd
 peer 10.0.12.2
  echo-mode
  echo-interval 50                          ! send echo packets every 50ms
  no shutdown
 exit
exit
```

The CPU cost of generating timers shifts to the side that runs echo.

---

## Step 11 — Monitoring and metrics

```bash
# Detailed peer info (statistics, failure counts)
sudo vtysh -c "show bfd peers counters"

# Per-peer state changes
sudo journalctl -u frr -f | grep -i bfd
```

For Prometheus monitoring, `frr_exporter` exposes BFD metrics:
- `frr_bfd_peer_state{peer="10.0.12.2"}` — 0/1 up/down
- `frr_bfd_peer_uptime_seconds`
- `frr_bfd_peer_session_failures_total`

---

## Step 12 — Persistence

Everything BFD-related is stored in `/etc/frr/frr.conf`. The `vtysh` `write memory` command saves it. After reboot:

```bash
# Verify FRR auto-starts and bfdd is in the daemon list
systemctl status frr
sudo vtysh -c "show daemons"

# Verify BFD sessions come back up
sudo vtysh -c "show bfd peers"
```

---

## Verification checklist

- [ ] `vtysh -c "show daemons"` shows `bfdd: running`
- [ ] `show bfd peers` reports `Status: up` for each peer
- [ ] OSPF interface shows BFD enabled (`show ip ospf interface`)
- [ ] BGP neighbor shows BFD active (`show bgp neighbor X bfd`)
- [ ] Killing a peer interface drops the OSPF/BGP session in **<1 second**
- [ ] Continuous ping over an HA path survives a failure with minimal packet loss
- [ ] After reboot, BFD sessions reconverge automatically

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| BFD session stuck `down` | Underlying ICMP/connectivity broken | `ping` peer first; BFD requires basic IP reachability |
| BFD up but OSPF not using it | `ip ospf bfd` not configured under interface | Add it under each OSPF-enabled interface |
| BFD packets blocked | Firewall dropping UDP/3784 | Allow UDP/3784 (single-hop) and UDP/4784 (multi-hop) |
| Session flaps under load | Timers too aggressive | Increase to `transmit-interval 250` / `detect-multiplier 4` |
| Multi-hop session stays down | `local-address` mismatch / IGP not converged | Make sure `1.1.1.1 ↔ 2.2.2.2` is reachable both ways |
| `Diagnostics: control detection time expired` | Peer not responding in time | Check the peer has BFD configured and the keys/timers match |

---

## Recommended timer presets

| Environment | Tx interval | Detect multiplier | Total detection |
|-------------|-------------|-------------------|-----------------|
| Server-to-server, modern HW | 50 ms | 3 | 150 ms |
| Datacenter spine-leaf | 100 ms | 3 | 300 ms |
| WAN with jitter | 250 ms | 4 | 1 second |
| Legacy / virtualized links | 500 ms | 3 | 1.5 seconds |
| Multi-hop iBGP | 250–500 ms | 4 | 1–2 seconds |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| `bfdd` enabled | `/etc/frr/daemons` (`bfdd=yes`) |
| BFD peer config | `/etc/frr/frr.conf` (via `vtysh write memory`) |
| OSPF/BGP integration | Same file; via `ip ospf bfd` / `neighbor X bfd` |

---

## Next steps

- [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md) — IGP that benefits most from BFD
- [Lab 11 — BGP (FRR)](../11-bgp-frr/README.md) — sub-second BGP convergence
- [Lab 26 — VRRP](../26-vrrp-keepalived/README.md) — pair BFD with VRRP for HA
- [Lab 04 — Static Routing](../04-static-routing/README.md) — BFD-tracked static routes
