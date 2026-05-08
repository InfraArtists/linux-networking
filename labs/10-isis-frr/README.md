# Lab 10 — IS-IS with FRRouting (FRR)

## Why this lab matters

**IS-IS (Intermediate System to Intermediate System, ISO 10589)** is a link-state routing protocol — like OSPF — but it's the routing protocol of choice in **service-provider cores**. Every Tier-1 ISP, most cloud-provider WAN backbones, and most large MPLS networks run IS-IS rather than OSPF. The reasons: it's simpler to scale to thousands of routers, more extensible (the foundation for **Segment Routing**), and protocol-version-agnostic (IPv4 + IPv6 from a single instance).

If your career path heads toward service-provider, large WAN, or MPLS work — learn IS-IS. FRR has a mature `isisd` daemon.

By the end of this lab, you will:
- Build a 3-router IS-IS topology
- Understand NET addresses and the L1/L2 hierarchy
- Enable wide metrics + multi-topology IPv4/IPv6
- Add IS-IS Segment Routing extensions (preview for [Lab 23](../23-srv6/README.md))

---

## Architecture

Three Linux routers in a triangle, all in the same IS-IS area, all running as Level-2 routers (the most common SP core configuration).

### Topology

```
                  Area 49.0001
              (single-area, Level-2)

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
```

### IS-IS NET (Network Entity Title) addresses

NETs are like router IDs — unique per router. Format:
```
49.<area>.<system-id>.00
```

| Router | NET | Loopback |
|--------|-----|----------|
| r1 | `49.0001.0010.0100.1001.00` | 1.1.1.1/32 |
| r2 | `49.0001.0010.0100.1002.00` | 2.2.2.2/32 |
| r3 | `49.0001.0010.0100.1003.00` | 3.3.3.3/32 |

The NSAP-style address looks intimidating but the parts are simple:
- `49.0001` — the area identifier (`49` = AFI for "private" addressing)
- `0010.0100.1001` — system ID (six bytes; convention: derived from loopback IP, e.g., `1.1.1.1` → `0010.0100.1001`)
- `00` — the NSEL (always `00` for routers)

---

## Step 1 — Install FRR and enable isisd

```bash
sudo apt update
sudo apt install -y frr frr-pythontools

# Enable IS-IS
sudo sed -i 's/^isisd=no/isisd=yes/' /etc/frr/daemons

sudo systemctl restart frr
sudo systemctl enable frr

sudo vtysh -c "show daemons" | grep isisd
```

---

## Step 2 — Configure interfaces and loopbacks

Set up addressing on every router. On r1:

```bash
sudo ip addr add 1.1.1.1/32 dev lo
sudo ip link set eth1 up && sudo ip addr add 10.0.12.1/30 dev eth1
sudo ip link set eth2 up && sudo ip addr add 10.0.13.1/30 dev eth2
```

Equivalent on r2 and r3 with their addresses.

For persistence: see [Lab 04](../04-static-routing/README.md) for Netplan / systemd-networkd patterns.

---

## Step 3 — Configure IS-IS on r1

```
sudo vtysh
configure terminal
hostname r1

! Define the IS-IS instance — name it 'CORE' (any name works)
router isis CORE
 ! NET (Network Entity Title) — unique per router
 net 49.0001.0010.0100.1001.00

 ! Make this router Level-2 only (vs. default Level-1-2)
 is-type level-2-only

 ! Use the modern wide metric (24-bit) instead of the legacy narrow 6-bit
 metric-style wide

 ! Multi-topology mode: keep IPv4 and IPv6 in separate topologies
 ! (only enable if you'll use IPv6 too — otherwise omit)
 topology ipv6-unicast

exit

! Enable IS-IS on each interface — must be done per-interface, not per-network
interface eth1
 ip router isis CORE
 ipv6 router isis CORE
 isis circuit-type level-2-only          ! only L2 hello on this link
 isis network point-to-point             ! skip DIS election on /30 link
exit

interface eth2
 ip router isis CORE
 ipv6 router isis CORE
 isis circuit-type level-2-only
 isis network point-to-point
exit

! Enable IS-IS on the loopback (passive — don't send hellos) so it gets advertised
interface lo
 ip router isis CORE
 ipv6 router isis CORE
 isis passive
exit

write memory
exit
```

---

## Step 4 — Configure IS-IS on r2 and r3

The pattern is identical, only the NET and interface IPs differ.

**r2:**
```
configure terminal
hostname r2
router isis CORE
 net 49.0001.0010.0100.1002.00
 is-type level-2-only
 metric-style wide
exit
interface eth1
 ip router isis CORE
 isis circuit-type level-2-only
 isis network point-to-point
exit
interface eth2
 ip router isis CORE
 isis circuit-type level-2-only
 isis network point-to-point
exit
interface lo
 ip router isis CORE
 isis passive
exit
write memory
```

**r3:**
```
configure terminal
hostname r3
router isis CORE
 net 49.0001.0010.0100.1003.00
 is-type level-2-only
 metric-style wide
exit
interface eth1
 ip router isis CORE
 isis circuit-type level-2-only
 isis network point-to-point
exit
interface eth2
 ip router isis CORE
 isis circuit-type level-2-only
 isis network point-to-point
exit
interface lo
 ip router isis CORE
 isis passive
exit
write memory
```

---

## Step 5 — Verify adjacencies

```bash
# Wait ~30 seconds, then:
sudo vtysh -c "show isis neighbor"
```

Expected:
```
Area CORE:
 System Id           Interface   L  State        Holdtime SNPA
 r2                  eth1        2  Up           28       2020.0000.0001
 r3                  eth2        2  Up           28       2020.0000.0001
```

`State: Up` and `L: 2` are what you want.

---

## Step 6 — Verify the LSDB and routes

```bash
# Link State Database — every router should have the same view
sudo vtysh -c "show isis database"

# IS-IS-learned routes
sudo vtysh -c "show isis route"
sudo vtysh -c "show ip route isis"
```

Example output:
```
IS-IS L2 IPv4 routing table:
 Prefix          Metric  Interface  Nexthop     Label(s)
 1.1.1.1/32      0       -          -           -
 2.2.2.2/32      10      eth1       10.0.12.2   -
 3.3.3.3/32      10      eth2       10.0.13.3   -
 10.0.23.0/30    20      eth1       10.0.12.2   -
                          eth2       10.0.13.3   -      <-- ECMP
```

---

## Step 7 — Test convergence

```bash
# From r1
ping 3.3.3.3                              # via direct r1↔r3 link
```

Break the direct link from r1's side:

```bash
sudo ip link set eth2 down
sudo vtysh -c "show isis neighbor"        # r3 adjacency gone
sudo vtysh -c "show ip route 3.3.3.3"     # now via r2 (10.0.12.2)
```

Restore:
```bash
sudo ip link set eth2 up
```

---

## Step 8 — Authentication

Production IS-IS networks should authenticate. FRR supports HMAC-MD5 and HMAC-SHA family.

```
configure terminal
key chain ISIS-KEY
 key 1
  key-string SuperSecretKey123
  cryptographic-algorithm hmac-sha-256
exit
exit

router isis CORE
 ! Authenticate Hellos and LSPs at L2
 area-password clear MyAreaPassword       ! optional; legacy
 domain-password clear MyDomainPassword   ! optional; legacy

! Modern way: per-interface keychain
interface eth1
 isis password hmac-sha-256 SuperSecretKey123 level-2

write memory
```

Apply identical keys on every neighbor.

---

## Step 9 — Tune timers (optional)

Defaults are conservative (Hello every 10s, hold 30s). For data-center cores you'll want sub-second:

```
interface eth1
 isis hello-interval 1                     ! Hellos every 1s
 isis hello-multiplier 3                   ! dead = 3s
 isis bfd                                   ! pair with BFD for sub-second (Lab 28)

router isis CORE
 spf-interval 1                             ! min seconds between SPF runs
 lsp-gen-interval 1                         ! throttle LSP regeneration
```

---

## Step 10 — IS-IS Segment Routing extensions (preview)

This is what makes IS-IS the SP protocol of choice in 2025+:

```
router isis CORE
 segment-routing on
 segment-routing global-block 16000 23999     ! SRGB label range
 segment-routing prefix 1.1.1.1/32 index 1     ! Node SID for r1 = label 16001

! On r2:  segment-routing prefix 2.2.2.2/32 index 2
! On r3:  segment-routing prefix 3.3.3.3/32 index 3
```

Verify SR labels installed:

```bash
sudo vtysh -c "show mpls table"
ip -M route show
```

For full SR-MPLS or SRv6 deployment, see [Lab 23](../23-srv6/README.md).

---

## Step 11 — Where the persistent config lives

```bash
sudo cat /etc/frr/frr.conf
```

The full IS-IS config sits inside `/etc/frr/frr.conf`. `vtysh write memory` writes to it; `systemctl reload frr` re-reads.

---

## Verification checklist

- [ ] `vtysh -c "show daemons"` shows `isisd: running`
- [ ] All adjacencies are `Up` at Level-2
- [ ] `show isis database` is identical on every router
- [ ] Loopbacks of remote routers appear via the right next-hops
- [ ] ECMP paths show two `Nexthop` lines for the cross-link prefix
- [ ] After reboot, IS-IS reconverges automatically

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Adjacency stuck `Init` | Mismatched circuit-type (L1 vs L2) | Make both sides same `is-type` and `circuit-type` |
| Adjacency stuck on broadcast media | DIS election fighting | Use `isis network point-to-point` on /30 links |
| `Authentication failure` in logs | Mismatched keychain | Match algorithm + key string on both sides |
| Routes installed in IS-IS table but not kernel | `metric-style wide` mismatch | Both ends must use wide |
| MTU mismatch errors | Too-large LSPs being dropped | Ensure MTU matches on both ends; lower LSP MTU `lsp-mtu` |
| IPv6 not learned | Multi-topology not enabled / mismatched | Both ends need `topology ipv6-unicast` (or both don't) |

---

## IS-IS vs. OSPF cheatsheet

| Aspect | OSPF | IS-IS |
|--------|------|-------|
| Transport | IP (proto 89) | Direct on data link (no IP) |
| Hierarchy | Areas (Area 0 backbone) | L1 (intra-area) / L2 (inter-area) |
| Address family | Per-instance (OSPFv2 = v4, OSPFv3 = v6) | Single instance can carry v4 + v6 |
| TLV extensibility | Limited | Trivially extensible (Segment Routing built atop) |
| Typical deployment | Enterprise | Service provider |
| Scalability | Hundreds of routers | Thousands of routers |
| Default metric | Bandwidth-derived | Static `10` per link |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| `isisd` enabled | `/etc/frr/daemons` (`isisd=yes`) |
| IS-IS config | `/etc/frr/frr.conf` (via `vtysh write memory`) |
| FRR auto-start | `systemctl enable frr` |

---

## Next steps

- [Lab 23 — SRv6](../23-srv6/README.md) — IS-IS as the IGP for Segment Routing
- [Lab 21 — MPLS + LDP](../21-mpls-ldp/README.md) — IS-IS as the IGP under MPLS
- [Lab 28 — BFD](../28-bfd/README.md) — sub-second IS-IS convergence
- [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md) — compare to the enterprise IGP
