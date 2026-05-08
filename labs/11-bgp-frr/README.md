# Lab 11 — BGP with FRRouting (FRR)

## Why this lab matters

**BGP (Border Gateway Protocol)** is the protocol that holds the internet together. Every ISP, every cloud provider, every CDN, every multi-homed enterprise speaks BGP. Unlike OSPF (which routes inside a single network), BGP routes **between** networks — between **Autonomous Systems (AS)** — and is the only protocol designed to carry the full ~1 million internet routes.

BGP is also extremely common inside large data centers, where leaf-and-spine fabrics use BGP as the underlay routing protocol (often with all-eBGP designs).

By the end of this lab, you will:
- Understand the difference between **eBGP** (between ASes) and **iBGP** (inside one AS)
- Build a 3-router BGP lab: two ASes + an iBGP peer
- See how BGP advertises routes and what attributes shape decisions
- Use **route maps** to filter and manipulate routes
- Make all configuration **persistent**

---

## Architecture

We'll build the classic "two ISPs, one internal router" mini-internet:

- **AS 65001** has two routers: `r1` and `r2`. They speak iBGP between each other.
- **AS 65002** has one router: `r3`. It peers eBGP with `r1`.

This is enough to show every fundamental BGP concept.

### Topology

```
        AS 65001                               AS 65002
   ┌────────────────────┐                ┌────────────────────┐
   │                    │                │                    │
   │    ┌──────┐        │                │       ┌──────┐     │
   │    │  r1  │── eth2 ├────────────────┤ eth1 │  r3  │     │
   │    │      │        │   eBGP         │       │      │     │
   │    └──┬───┘        │                │       └──────┘     │
   │       │ eth1       │                │   Loopback 3.3.3.3 │
   │       │            │                └────────────────────┘
   │       │ iBGP       │
   │       │            │
   │    ┌──┴───┐        │
   │    │  r2  │        │
   │    │      │        │
   │    └──────┘        │
   │  Loopback 2.2.2.2  │
   │                    │
   │ Loopback 1.1.1.1   │
   └────────────────────┘
```

### IP plan

| Link | Subnet | Side A | Side B |
|------|--------|--------|--------|
| r1 ↔ r2 (iBGP) | 10.0.12.0/30 | r1 eth1: 10.0.12.1 | r2 eth1: 10.0.12.2 |
| r1 ↔ r3 (eBGP) | 10.0.13.0/30 | r1 eth2: 10.0.13.1 | r3 eth1: 10.0.13.3 |
| Loopbacks | /32 each | r1: 1.1.1.1, r2: 2.2.2.2 | r3: 3.3.3.3 |

| Router | AS | Role |
|--------|----|----|
| r1 | 65001 | eBGP peer with r3, iBGP peer with r2 |
| r2 | 65001 | iBGP peer with r1 (no external link) |
| r3 | 65002 | eBGP peer with r1 |

---

## Step 1 — Install FRR and enable BGP

On every router:

```bash
# Install FRR
sudo apt update
sudo apt install -y frr frr-pythontools

# Enable bgpd in /etc/frr/daemons
sudo sed -i 's/^bgpd=no/bgpd=yes/' /etc/frr/daemons
#   bgpd=yes -> the BGP daemon will start with FRR

# Restart FRR to pick up the change
sudo systemctl restart frr
sudo systemctl enable frr                                # auto-start on boot

# Verify bgpd is running
sudo vtysh -c "show daemons" | grep bgpd
```

---

## Step 2 — Configure interfaces and loopbacks

Use Netplan / systemd-networkd for persistence (see [Lab 04](../04-static-routing/README.md)). Quick `ip` form below:

**On r1:**

```bash
sudo ip addr add 1.1.1.1/32 dev lo
sudo ip link set eth1 up && sudo ip addr add 10.0.12.1/30 dev eth1
sudo ip link set eth2 up && sudo ip addr add 10.0.13.1/30 dev eth2
```

**On r2:**

```bash
sudo ip addr add 2.2.2.2/32 dev lo
sudo ip link set eth1 up && sudo ip addr add 10.0.12.2/30 dev eth1
```

**On r3:**

```bash
sudo ip addr add 3.3.3.3/32 dev lo
sudo ip link set eth1 up && sudo ip addr add 10.0.13.3/30 dev eth1
```

Verify:

```bash
ping -c 2 10.0.12.2                                      # r1 → r2
ping -c 2 10.0.13.3                                      # r1 → r3
```

---

## Step 3 — Configure BGP on r1 (the central router)

```bash
sudo vtysh
```

Inside vtysh:

```
r1# configure terminal
r1(config)# hostname r1

! Define our AS
r1(config)# router bgp 65001

!  Use the loopback as the BGP router-id (best practice)
r1(config-router)# bgp router-id 1.1.1.1

!  Don't auto-summarize (modern BGP behavior)
r1(config-router)# no bgp default ipv4-unicast

! ─────────────────────────────────────────
! eBGP peer: r3 in AS 65002
! ─────────────────────────────────────────
r1(config-router)# neighbor 10.0.13.3 remote-as 65002
r1(config-router)# neighbor 10.0.13.3 description "eBGP to r3 in AS65002"
r1(config-router)# neighbor 10.0.13.3 timers 10 30        ! keepalive 10s, hold 30s

! ─────────────────────────────────────────
! iBGP peer: r2 (same AS — note remote-as MATCHES)
! ─────────────────────────────────────────
r1(config-router)# neighbor 10.0.12.2 remote-as 65001
r1(config-router)# neighbor 10.0.12.2 description "iBGP to r2"
r1(config-router)# neighbor 10.0.12.2 update-source lo    ! peer using loopbacks (resilient)
                                                          ! NOTE: requires loopback reachability
                                                          ! (we'll fix this below)

! ─────────────────────────────────────────
! Activate the IPv4 unicast address-family per neighbor
! ─────────────────────────────────────────
r1(config-router)# address-family ipv4 unicast
r1(config-router-af)#  neighbor 10.0.13.3 activate
r1(config-router-af)#  neighbor 10.0.12.2 activate

!  Tell iBGP peer to use US as next-hop for routes from r3
r1(config-router-af)#  neighbor 10.0.12.2 next-hop-self

!  Advertise our loopback into BGP
r1(config-router-af)#  network 1.1.1.1/32

r1(config-router-af)# exit
r1(config-router)# exit
r1(config)# exit
r1# write memory
```

> Why `update-source lo`? Loopback interfaces don't go down when one physical link fails. Peering with the loopback means the BGP session survives any single link outage as long as IGP (or static) reachability between the loopbacks exists.

---

## Step 4 — Reachability for iBGP loopbacks

iBGP peering on loopbacks needs a route between `1.1.1.1/32` and `2.2.2.2/32`. Add static routes (in production this is what OSPF/IS-IS does for you):

**On r1:**
```bash
sudo ip route add 2.2.2.2/32 via 10.0.12.2
```

**On r2:**
```bash
sudo ip route add 1.1.1.1/32 via 10.0.12.1
```

(For persistent/dynamic alternatives, run [OSPF — Lab 09](../09-ospf-frr/README.md) on the iBGP underlay.)

---

## Step 5 — Configure BGP on r2

```
configure terminal
hostname r2

router bgp 65001
 bgp router-id 2.2.2.2
 no bgp default ipv4-unicast

 neighbor 1.1.1.1 remote-as 65001            ! iBGP peer, same AS
 neighbor 1.1.1.1 update-source lo
 neighbor 1.1.1.1 description "iBGP to r1"

 address-family ipv4 unicast
  neighbor 1.1.1.1 activate
  network 2.2.2.2/32                         ! advertise our loopback
 exit-address-family
exit

write memory
```

---

## Step 6 — Configure BGP on r3 (in AS 65002)

```
configure terminal
hostname r3

router bgp 65002
 bgp router-id 3.3.3.3
 no bgp default ipv4-unicast

 neighbor 10.0.13.1 remote-as 65001          ! eBGP peer = different AS
 neighbor 10.0.13.1 description "eBGP to r1 in AS65001"

 address-family ipv4 unicast
  neighbor 10.0.13.1 activate
  network 3.3.3.3/32                         ! advertise our loopback
 exit-address-family
exit

write memory
```

---

## Step 7 — Verify BGP peerings

After ~10 seconds, sessions should reach the `Established` state.

**On r1:**

```bash
sudo vtysh -c "show ip bgp summary"
```

Expected:

```
Neighbor        V         AS       MsgRcvd   MsgSent   ...   Up/Down  State/PfxRcd
10.0.12.2       4      65001         5          5            00:00:25         1
10.0.13.3       4      65002         5          5            00:00:30         1
```

What to look for:
- **State**: must be `Established` (or numeric `PfxRcd`). If you see `Active` or `Idle`, the session isn't up.
- **PfxRcd** > 0 means we received at least one prefix.

---

## Step 8 — Verify routes received and installed

```bash
# All BGP routes in the BGP table (Adj-RIB-In + Local RIB)
sudo vtysh -c "show ip bgp"

# Routes installed in the kernel from BGP
sudo vtysh -c "show ip route bgp"
ip route                                                 # kernel view
```

Example output of `show ip bgp` on r1:

```
   Network         Next Hop         Metric LocPrf Weight Path
*> 1.1.1.1/32      0.0.0.0               0          32768 i
*> 2.2.2.2/32      10.0.12.2             0    100      0 i
*> 3.3.3.3/32      10.0.13.3             0             0 65002 i
```

The asterisk `*` means valid; `>` means best path. The `Path` column is the AS_PATH attribute — empty for our own networks, `65002` for routes from r3.

End-to-end ping from r2 to r3 (a host in another AS!):

```bash
# From r2
ping -c 3 3.3.3.3                                        # routes via r1, then r3
```

---

## Step 9 — Influence path selection with attributes

### Local Preference (iBGP-scoped, higher wins)

Suppose you want r2 to *prefer* a specific exit. Set Local-Pref higher.

On r1, when sending routes to r2, mark them with high LocalPref:

```
configure terminal
ip prefix-list FROM-AS65002 seq 10 permit 3.3.3.3/32

route-map TO-R2-IBGP permit 10
 match ip address prefix-list FROM-AS65002
 set local-preference 200                                 ! higher than default 100

router bgp 65001
 address-family ipv4 unicast
  neighbor 10.0.12.2 route-map TO-R2-IBGP out

write memory
```

Verify on r2:

```bash
sudo vtysh -c "show ip bgp 3.3.3.3/32"                   # LocalPref now 200
```

### AS-path prepending (eBGP, longer = less preferred)

Make a route look "longer" so neighbors avoid us:

```
route-map TO-R3-OUT permit 10
 set as-path prepend 65001 65001 65001                    ! advertise our AS 3 extra times

router bgp 65001
 address-family ipv4 unicast
  neighbor 10.0.13.3 route-map TO-R3-OUT out
```

### Filtering with prefix-lists

Refuse routes you don't want:

```
ip prefix-list NO-RFC1918 seq 10 deny 10.0.0.0/8 le 32
ip prefix-list NO-RFC1918 seq 20 deny 172.16.0.0/12 le 32
ip prefix-list NO-RFC1918 seq 30 deny 192.168.0.0/16 le 32
ip prefix-list NO-RFC1918 seq 100 permit 0.0.0.0/0 le 32  ! permit everything else

router bgp 65001
 address-family ipv4 unicast
  neighbor 10.0.13.3 prefix-list NO-RFC1918 in            ! filter inbound from r3
```

---

## Step 10 — BGP best-path explained on a route

```bash
sudo vtysh -c "show ip bgp 3.3.3.3/32"
```

Read the path-selection bullet list at the bottom — FRR explains why each path was chosen or rejected. This is a critical operational tool.

---

## Step 11 — Authenticate BGP sessions (production hardening)

```
router bgp 65001
 neighbor 10.0.13.3 password VeryStrongSecret123          ! TCP MD5 with peer
```

Apply the **same password** on r3. With MD5 enabled, the kernel marks all BGP TCP segments. A wrong/missing password breaks the session.

For modern deployments, **TCP-AO** (Authentication Option, RFC 5925) is preferred over MD5; FRR supports it on recent versions.

---

## Step 12 — Convergence test

Cut the eBGP link from r1's side:

```bash
# On r1
sudo ip link set eth2 down
sudo vtysh -c "show ip bgp summary"                      # 10.0.13.3 disappears
sudo vtysh -c "show ip route 3.3.3.3"                    # route gone

# Restore
sudo ip link set eth2 up
```

For sub-second detection, attach **BFD**:

```
neighbor 10.0.13.3 bfd
```

(See [Lab 28](../28-bfd/README.md) for the full BFD story.)

---

## Step 13 — Where the persistent config lives

```bash
sudo cat /etc/frr/frr.conf
```

A typical r1 config after these steps:

```
frr version 8.x
hostname r1
!
interface lo
 ip address 1.1.1.1/32
!
router bgp 65001
 bgp router-id 1.1.1.1
 no bgp default ipv4-unicast
 neighbor 10.0.13.3 remote-as 65002
 neighbor 10.0.12.2 remote-as 65001
 neighbor 10.0.12.2 update-source lo
 !
 address-family ipv4 unicast
  network 1.1.1.1/32
  neighbor 10.0.13.3 activate
  neighbor 10.0.12.2 activate
  neighbor 10.0.12.2 next-hop-self
 exit-address-family
!
```

Edit + reload:

```bash
sudo systemctl reload frr
```

Or always do `vtysh -> write memory`.

---

## Verification checklist

- [ ] `vtysh -c "show daemons"` shows `bgpd: running`
- [ ] All BGP sessions are `Established`
- [ ] `show ip bgp` shows expected prefixes (your own + remote)
- [ ] `show ip route bgp` installs them in the kernel
- [ ] End-to-end ping across ASes succeeds (e.g., r2 → 3.3.3.3)
- [ ] Route-map / prefix-list filters take effect (verify with `show ip bgp <prefix>`)
- [ ] After reboot, BGP comes back automatically
- [ ] `show ip bgp <prefix>` lists the best-path reasoning

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Session stuck in `Idle` | TCP/179 not reachable; ACL/firewall in the way | `sudo ss -tnlp \| grep 179`; nftables rule? |
| Session stuck in `Active` | Tried to connect, got refused | Check both sides have correct IPs; remote-as match |
| `Established` but no prefixes received | `network` statement missing or route not in RIB | `show ip bgp neighbors X advertised-routes` on the other side |
| iBGP route received but not installed in kernel | Next-hop unreachable | Need `next-hop-self` from the eBGP peer, OR run an IGP |
| BGP MD5 mismatch | Different passwords | Match exactly on both sides |
| Long convergence | No BFD, default timers | Enable BFD or tune `timers 3 9` |

---

## Useful diagnostic commands

```bash
sudo vtysh -c "show ip bgp summary"                      # session table
sudo vtysh -c "show ip bgp neighbors X.X.X.X"            # detailed peer state
sudo vtysh -c "show ip bgp neighbors X advertised-routes"# what we send
sudo vtysh -c "show ip bgp neighbors X received-routes"  # what we received (raw)
sudo vtysh -c "show ip bgp"                              # entire BGP table
sudo vtysh -c "show ip bgp regexp _65002_"               # filter by AS-path regex
sudo vtysh -c "show ip route bgp"                        # only BGP routes installed
sudo journalctl -u frr -f                                # live log
```

---

## Common production patterns

1. **Multi-homed enterprise:** advertise PA prefix to two ISPs; influence inbound with AS-prepending and outbound with LocalPref.
2. **Route reflectors (RR):** scale iBGP without full mesh — see [Lab 11+ extension when you build it].
3. **RPKI:** validate route origins to prevent hijacks — see [Lab 29 — RPKI](../29-rpki/README.md).
4. **EVPN:** BGP carrying L2/L3 VPN info for data-center fabrics — see [Lab 24](../24-evpn-vxlan/README.md).

---

## Persistence summary

| What | How |
|------|-----|
| `bgpd` enabled | `/etc/frr/daemons` → `bgpd=yes` |
| BGP config | `/etc/frr/frr.conf` (via `vtysh write memory`) |
| FRR auto-start | `systemctl enable frr` |
| Loopback IPs | Netplan / systemd-networkd |

---

## Next steps

- [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md) — IGP underlay for iBGP
- [Lab 24 — EVPN-VXLAN](../24-evpn-vxlan/README.md) — BGP for DC fabrics
- [Lab 28 — BFD](../28-bfd/README.md) — sub-second peer failure detection
- [Lab 29 — RPKI](../29-rpki/README.md) — route-origin validation
- [Lab 32 — Network Automation](../32-network-automation/README.md) — managing BGP at scale with Ansible
