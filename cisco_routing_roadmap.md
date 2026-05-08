# Cisco Routing & Networking — Step-by-Step Roadmap
## From Foundations to Expert: Protocol-by-Protocol Mastery Path

> **How to use this roadmap:**
> - **Part A** is the linear learning sequence: do these stages in order.
> - **Part B** is the protocol/topic deep-dive reference: each protocol is broken into 4 mastery tiers — **L1 Fundamentals → L2 Intermediate → L3 Advanced → L4 Expert**. Don't skip tiers; each builds on the last.
> - **Linux feasibility tags** indicate whether a feature is reproducible on Debian/Ubuntu using FRR, BIRD, iproute2, tc, nftables, StrongSwan, keepalived, hostapd, Open vSwitch, etc.
> - **🛠 Hands-on labs:** Many topics now link to step-by-step implementation guides in the [labs/](labs/README.md) directory.
> - **Companion document:** [cisco_routing_curriculum.md](cisco_routing_curriculum.md) covers the same material organized by Cisco certification level (CCNA/CCNP/CCIE).

> **Linux feasibility legend:**
> - ✅ **Run & deploy on Linux** — production-ready open-source implementation exists
> - ⚠️ **Partial on Linux** — possible but limited, requires workarounds, or only some sub-features supported
> - ❌ **Not on Linux** — Cisco-proprietary or hardware-specific; no native equivalent
> - 🐧 **Linux-native / Linux-first** — feature is more mature on Linux than on Cisco IOS

---

# Part A — Linear Learning Sequence

## Stage 0 — Prerequisites (1–2 weeks)
Before touching any router, you must be fluent in:
- ✅ Binary, hex, and decimal conversion
- ✅ 🐧 Basic Linux CLI (`ip`, `ss`, `tcpdump`, `ping`, `traceroute`)
- ✅ A text editor and Git
- ✅ One scripting language (Python recommended)

**Lab setup options:**
- ✅ 🐧 **Containerlab** + FRR images — runs entirely on a Linux box, lightest option · 🛠 **[Lab 00 — Containerlab Setup](labs/00-lab-setup-containerlab/README.md)**
- ✅ **GNS3** or **EVE-NG** — runs on Linux/Windows, mixes Cisco IOS images + Linux containers
- ⚠️ **Cisco CML** — Cisco-only, paid, runs as a VM on Linux/Windows
- ✅ 🐧 **Vagrant + libvirt** with FRR/BIRD VMs — pure-Linux home lab
- ✅ 🐧 **netlab** (by Ivan Pepelnjak) — declarative multi-vendor topology builder over Containerlab/Vagrant

---

## Stage 1 — Networking Fundamentals (2–4 weeks)

**Goals:** Understand how packets move end-to-end. *(All theory — applies equally to Cisco and Linux.)* ✅

1. ✅ **Models** — OSI 7 layers, TCP/IP 4 layers, encapsulation/decapsulation
2. ✅ **Addressing** — MAC vs. IP; ARP; broadcast/multicast/unicast
3. ✅ **Physical media** — copper categories, fiber types, transceivers, autonegotiation
4. ✅ **Topologies** — star, mesh, hub-and-spoke, full-mesh, partial-mesh
5. ✅ **Collision and broadcast domains** — what segments them
6. ✅ **Forwarding** — switching (L2 MAC table) vs. routing (L3 FIB)

**Hands-on (Linux):** ✅
```bash
ip link show; ip addr show; ip route show; arp -n
tcpdump -i eth0 -n arp
```

---

## Stage 2 — IP Addressing & Subnetting (1–2 weeks)

**Goals:** Subnet any network in your head in <30 seconds. *(Pure math — runs anywhere.)* ✅

1. ✅ **IPv4 classes & RFC 1918** private space
2. ✅ **CIDR & VLSM** — masks, network/host/broadcast math
3. ✅ **Summarization** — supernetting, aggregation
4. ✅ 🐧 **IPv6** — 128-bit notation, address types (link-local, ULA, GUA), EUI-64, SLAAC, dual-stack *(Linux IPv6 stack is native and complete)*
5. ✅ **NAT** — static, dynamic, PAT (overload), hairpin NAT *(nftables/iptables `MASQUERADE`/`DNAT`/`SNAT`)*

**Drill until automatic.** Subnetting is the single most important foundational skill.

---

## Stage 3 — Layer 2 Switching (3–4 weeks)

🛠 Hands-on labs: **[VLANs (802.1Q)](labs/01-vlans-8021q/README.md)** · **[Linux Bridge & STP](labs/02-linux-bridge-stp/README.md)** · **[Bonding / LACP](labs/03-bonding-lacp/README.md)**

1. ✅ **MAC learning & forwarding** — flooding, aging *(Linux bridge / Open vSwitch)*
2. ✅ **VLANs** — access, trunk, native VLAN, allowed list *(8021q kernel module, `bridge vlan`)*
3. ✅ **802.1Q tagging** — frame format; ⚠️ double tagging (QinQ) *(supported via `ip link add type vlan ... type 802.1ad`)*
4. **STP family:**
   - ✅ 802.1D *(Linux bridge built-in STP)*
   - ✅ RSTP (802.1w) *(via `mstpd` userspace daemon)*
   - ⚠️ MST (802.1s) *(`mstpd`, partial parity)*
   - ❌ PVST+ *(Cisco-proprietary per-VLAN STP)*
5. **STP optimizations:**
   - ⚠️ PortFast *(approximate via `bridge link set ... fastleave on`)*
   - ⚠️ BPDU Guard, Root Guard, Loop Guard *(partial via Linux bridge `bpdu_guard` flag, `mstpd`)*
6. ✅ **EtherChannel / Link Aggregation** — LACP (802.3ad) *(`bonding` mode 4, `team` driver)*; ❌ PAgP (Cisco)
7. ✅ **Inter-VLAN routing** — Router-on-a-Stick, SVIs, L3 switch *(VLAN sub-interfaces; bridge + VRF)*

**Linux tools:** `bridge`, 8021q, `bonding`/`team`, `mstpd`, Open vSwitch.

---

## Stage 4 — Static Routing & Routing Table Mechanics (1–2 weeks)

🛠 Hands-on lab: **[Static Routing on Linux](labs/04-static-routing/README.md)**

1. ✅ **How a router decides** — longest prefix match, AD tiebreak, metric tiebreak, ECMP *(Linux FIB + multipath)*
2. ✅ **Static routes** — directly attached, recursive, fully specified *(`ip route add ...`)*
3. ✅ **Default routes** (`0.0.0.0/0`)
4. ✅ **Floating static routes** — backup paths via higher AD/metric *(FRR `distance` command, or kernel route metric)*
5. ✅ **Administrative Distance** *(FRR exposes per-protocol AD; configurable)*
6. ✅ **RIB vs. FIB** — control plane vs. dataplane separation *(FRR Zebra is the RIB; kernel is the FIB)*

---

## Stage 5 — First Dynamic Protocol: RIPv2 (3–5 days)

✅ Use RIP only as a teaching tool — it's legacy in production. *(FRR `ripd`, BIRD)*
- See **Part B → RIPv2** for the full L1→L4 breakdown.
- 🛠 Hands-on lab: **[RIPv2 with FRR](labs/08-rip-frr/README.md)**

---

## Stage 6 — OSPF Single-Area (3–4 weeks)

✅ The first "real" protocol. Master single-area before touching multi-area. *(FRR `ospfd`/`ospf6d`, BIRD)*
- See **Part B → OSPF** for L1→L4 breakdown.
- 🛠 Hands-on lab: **[OSPF with FRR](labs/09-ospf-frr/README.md)**

---

## Stage 7 — IP Services & Edge Functions (2–3 weeks)

🛠 Hands-on labs: **[DHCP (Kea)](labs/12-dhcp-kea/README.md)** · **[DNS (Unbound)](labs/13-dns-unbound/README.md)** · **[NTP (chrony)](labs/14-ntp-chrony/README.md)** · **[Syslog (rsyslog)](labs/15-syslog-rsyslog/README.md)** · **[SNMP](labs/16-snmp/README.md)**

1. ✅ **DHCP** — server, relay, options *(`isc-dhcp-server`, Kea, `dhcrelay`)*; ⚠️ snooping *(via ebtables/nftables on bridge)*
2. ✅ 🐧 **DNS** — recursive vs. authoritative, A/AAAA/CNAME/PTR/SRV/MX *(BIND, Unbound, dnsmasq, PowerDNS)*
3. ✅ **NTP** — stratum, authentication *(chrony, ntpsec)*
4. ✅ **SNMP v1/v2c/v3** — OIDs, MIBs, traps, walks *(net-snmp)*
5. ✅ 🐧 **Syslog** — facilities, severity 0–7, remote logging *(rsyslog, syslog-ng, journald)*
6. **FHRP:**
   - ❌ HSRP *(Cisco-proprietary)*
   - ✅ VRRP *(`keepalived`, FRR `vrrpd`)*
   - ❌ GLBP *(Cisco-proprietary)*

---

## Stage 8 — Security Fundamentals (2–3 weeks)

🛠 Hands-on labs: **[nftables Firewall (ACLs)](labs/05-nftables-firewall/README.md)** · **[802.1X with hostapd + FreeRADIUS](labs/31-8021x-radius/README.md)** · **[MACsec](labs/30-macsec/README.md)** · **[RPKI](labs/29-rpki/README.md)**

1. ✅ 🐧 **ACLs** — standard, extended, named, time-based *(nftables, iptables; far more flexible than Cisco ACLs)*; ⚠️ reflexive *(via `conntrack`)*
2. ⚠️ **Port security** — sticky MAC, violation modes *(approximate via ebtables/nftables bridge hook + scripting)*
3. ✅ **AAA** — RADIUS *(FreeRADIUS)*, TACACS+ *(`tac_plus`)*, 802.1X *(hostapd + FreeRADIUS supplicant: `wpa_supplicant`)*
4. ✅ **Management plane** — SSH *(OpenSSH)*, AAA login, role-based access *(PAM, sudo, RBAC)*
5. ✅ **Routing protocol authentication** — MD5/SHA per protocol *(FRR per-protocol auth)*

---

## Stage 9 — Multi-Area OSPF & Route Manipulation (2–3 weeks)

- ✅ OSPF L2 from Part B *(FRR full multi-area support)*
- ✅ **Route redistribution** — between protocols, with route maps *(FRR `redistribute`)*
- ✅ **Route filtering** — prefix lists, distribute lists, route maps *(FRR)*
- ✅ **Route tagging** — preventing redistribution loops *(FRR route-map `set tag`)*

---

## Stage 10 — EIGRP (2–3 weeks)
- ⚠️ Core EIGRP RFC 7868 supported in FRR `eigrpd`
- ❌ Cisco-only features (OTP, Wide Metrics, Multi-AF Named Mode)
- See **Part B → EIGRP**.

---

## Stage 11 — BGP Foundation (4–6 weeks)

✅ The most career-defining protocol. Take your time here. *(FRR `bgpd`, BIRD — both are production-grade in ISPs and CDNs.)*
- See **Part B → BGP** L1 and L2.
- 🛠 Hands-on lab: **[BGP with FRR](labs/11-bgp-frr/README.md)**

---

## Stage 12 — Advanced FHRP, Layer 2 Optimization, Wireless (2–3 weeks)

🛠 Hands-on lab: **[VRRP with keepalived](labs/26-vrrp-keepalived/README.md)**

1. ✅ VRRP v3 *(keepalived, FRR vrrpd)*; ❌ HSRP v2 / GLBP *(Cisco)*
2. ⚠️ RSTP/MST tuning, BPDU filter/guard *(`mstpd` partial)*; ❌ UDLD *(Cisco-proprietary; LLDP-MED is the open analogue)*
3. ✅ Wireless: 802.11 a/b/g/n/ac/ax, WPA2/3, 802.1X, fast roaming (802.11r/k/v) *(hostapd)*
4. ⚠️ Autonomous vs. lightweight APs (CAPWAP, WLC) *(OpenCAPWAP exists but limited; ✅ hostapd does autonomous AP brilliantly)*

---

## Stage 13 — Tunneling & Overlays (3–4 weeks)

🛠 Hands-on labs: **[GRE](labs/17-gre-tunnel/README.md)** · **[IPsec/StrongSwan](labs/18-ipsec-strongswan/README.md)** · **[WireGuard VPN](labs/19-wireguard/README.md)** · **[VXLAN](labs/20-vxlan/README.md)** · **[VRF](labs/07-vrf/README.md)**

1. ✅ **GRE** — encapsulation, recursive routing problem, tunnel keepalives *(`ip tunnel add ... mode gre`)*
2. ✅ **IPsec** — IKEv1 vs. IKEv2, transform sets, transport vs. tunnel mode *(StrongSwan, Libreswan)*
3. ✅ **GRE over IPsec** *(StrongSwan + GRE tunnel)*
4. ⚠️ **DMVPN** — Phase 1, 2, 3; mGRE; NHRP *(possible via `opennhrp` + mGRE + StrongSwan; complex setup)*
5. ✅ 🐧 **VXLAN** — VTEP, VNI, BUM handling *(Linux native: `ip link add type vxlan`; FRR EVPN)*
6. ✅ 🐧 **VRF & VRF-Lite** — namespace-style segmentation *(Linux native VRF: `ip link add vrf-X type vrf table N`)*

**Bonus:** ✅ 🐧 **WireGuard** — modern kernel-native VPN; not in Cisco IOS but production-standard on Linux

---

## Stage 14 — MPLS (4–6 weeks)
- ✅ Linux kernel has native MPLS dataplane (since 4.x)
- ✅ FRR `ldpd` for LDP; FRR `bgpd` for L3VPN
- ❌ RSVP-TE / classical MPLS-TE not supported on Linux (use SR-TE instead)
- See **Part B → MPLS**.
- 🛠 Hands-on labs: **[MPLS + LDP](labs/21-mpls-ldp/README.md)** · **[MPLS L3VPN](labs/22-mpls-l3vpn/README.md)**

---

## Stage 15 — BGP Advanced (3–4 weeks)
✅ FRR/BIRD support: route reflectors, confederations, MP-BGP, communities, RPKI, BGP-LS, Flowspec, EVPN, Add-Paths, GR.
- See **Part B → BGP** L3 and L4.

---

## Stage 16 — Multicast Routing (3–4 weeks)
- ✅ FRR `pimd` (PIM-SM, SSM, BSR, MSDP, anycast RP)
- ⚠️ PIM-DM (legacy `pimd`/`mrouted`) and PIM Bidir (limited)
- ❌ Auto-RP (Cisco-proprietary)
- See **Part B → Multicast (PIM/IGMP)**.
- 🛠 Hands-on lab: **[Multicast (PIM-SM) with FRR](labs/25-multicast-pim/README.md)**

---

## Stage 17 — QoS (2–3 weeks)
- ✅ 🐧 All QoS concepts reproducible via Linux `tc` (HTB, PRIO, RED, GRED, SFQ, FQ_CoDel) and nftables — different syntax from MQC, identical semantics
- ⚠️ NBAR-equivalent via nDPI / l7-filter
- See **Part B → QoS**.
- 🛠 Hands-on lab: **[QoS with `tc`](labs/27-qos-tc/README.md)**

---

## Stage 18 — Segment Routing (3–4 weeks)

✅ 🐧 The future of WAN/data-center routing. **Linux is a leader here.**
- ✅ 🐧 SRv6 — Linux kernel native, often ahead of vendors
- ✅ SR-MPLS — FRR + Linux MPLS dataplane
- See **Part B → Segment Routing**.
- 🛠 Hands-on lab: **[SRv6 (Linux native)](labs/23-srv6/README.md)**

---

## Stage 19 — High Availability & Fast Convergence (2 weeks)

🛠 Hands-on labs: **[BFD](labs/28-bfd/README.md)** · **[VRRP](labs/26-vrrp-keepalived/README.md)**

1. ✅ **BFD** — single-hop, multi-hop, echo mode *(FRR `bfdd`)*
2. ✅ **NSF/GR** — graceful restart per protocol *(FRR supports for OSPF/BGP/LDP)*
3. ⚠️ **NSR** — non-stop routing *(requires control-plane HA architecture; partial)*
4. ⚠️ **TI-LFA** — fast reroute via segment routing *(FRR support growing)*
5. ⚠️ **BGP PIC** — prefix-independent convergence *(partial via FRR + BFD)*
6. ❌ **SSO/RPR** — Cisco hardware features (dual route processors)

---

## Stage 20 — Network Automation (4–6 weeks, ongoing)

🛠 Hands-on lab: **[Network Automation (Ansible + FRR + CI/CD)](labs/32-network-automation/README.md)**

1. ✅ 🐧 **REST APIs**, JSON, HTTP verbs *(curl, requests, FastAPI)*
2. ✅ **YANG models** — OpenConfig, vendor-native *(pyang, yanglint)*
3. ✅ **NETCONF / RESTCONF** — XML/JSON over SSH/HTTPS *(netopeer2, sysrepo, ncclient)*
4. ✅ **gNMI / gNOI / gRPC** — streaming telemetry, modern operations *(gnmic, pygnmi)*
5. ✅ 🐧 **Ansible** for network — idempotent playbooks *(community.network, frr collections)*
6. ✅ 🐧 **Python ecosystem** — Netmiko, NAPALM, pyATS, Genie
7. ✅ 🐧 **CI/CD for networks** — Git, GitLab/GitHub Actions, Containerlab in CI
8. ❌ Cisco DNA Center / NSO (commercial Cisco platforms)

---

## Stage 21 — Network Design & Capstone (2–4 weeks)

1. ✅ **Three-tier campus** vs. **two-tier collapsed core** vs. **spine-leaf** *(design concepts; implementable on Linux)*
2. **WAN architectures:**
   - ✅ MPLS *(FRR + kernel MPLS)*
   - ⚠️ Hybrid WAN *(combine Linux MPLS + WireGuard/IPsec)*
   - ❌ Cisco SD-WAN *(Viptela proprietary)*; ⚠️ open alternatives *(flexiWAN, OpenWRT mwan3)*
3. **Fabric designs:**
   - ✅ EVPN-VXLAN fabric *(FRR + Cumulus/SONiC reference designs)*
   - ❌ Cisco SD-Access *(proprietary)*
4. ✅ **Multi-site DC interconnect** (DCI) *(EVPN-VXLAN over WireGuard or IPsec)*
5. ✅ **End-to-end design exercise**: build a multi-site enterprise from scratch using **Containerlab + FRR**

---

# Part B — Protocol Deep Dives (L1 → L4)

Each protocol is broken into four mastery tiers. Start at L1 and don't move forward until you can configure, verify, and troubleshoot every item at the current tier.

> **Tier definitions:**
> - **L1 — Fundamentals:** what it is, why it exists, basic theory and packets on the wire.
> - **L2 — Intermediate:** real-world basic config, common features, troubleshooting common issues.
> - **L3 — Advanced:** scaling, optimization, security, multi-protocol integration.
> - **L4 — Expert:** design at scale, niche features, modern extensions, cross-protocol architecture.
>
> Each tier carries an inline **Linux feasibility tag** so you know up-front what is reproducible on Debian/Ubuntu.

---

## B.1 RIPv2 (Routing Information Protocol v2) — Legacy, Educational

> 🛠 **Hands-on guide:** [Lab 08 — RIPv2 with FRR](labs/08-rip-frr/README.md) — quick learning detour before OSPF.

### L1 — Fundamentals — ✅ Linux: full *(FRR `ripd`)*
- Distance-vector routing, Bellman-Ford algorithm
- Hop count metric (max 15; 16 = unreachable)
- Periodic updates every 30 seconds via UDP/520
- Multicast updates to 224.0.0.9 (RIPv2)
- Classless support (sends mask in updates) — vs. classful RIPv1

### L2 — Intermediate — ✅ Linux: full
- Split horizon, route poisoning, poison reverse
- Triggered updates, holddown timers, flush timers
- VLSM and manual summarization
- Passive interfaces
- Authentication (plaintext or MD5)

### L3 — Advanced — ✅ Linux: full
- Default route injection (`default-information originate`)
- Offset lists for metric manipulation
- Distribute lists / prefix lists for filtering
- RIPng for IPv6 *(FRR `ripngd`)*

### L4 — Expert — N/A
- Honestly: don't go expert in RIP. Production has moved on.
- The only reason RIP appears at L4 is in textbook redistribution scenarios.

**Cisco config (L2):**
```
router rip
 version 2
 no auto-summary
 network 10.0.0.0
 passive-interface default
 no passive-interface GigabitEthernet0/0
```

**Linux equivalent (FRR `ripd`):** ✅
```
router rip
 version 2
 no ipv4-reachability
 network 10.0.0.0/8
 redistribute connected
```

---

## B.2 OSPF (Open Shortest Path First)

> 🛠 **Hands-on guide:** [Lab 09 — OSPF with FRR](labs/09-ospf-frr/README.md) — full step-by-step deployment on Debian/Ubuntu with persistent FRR config.

### L1 — Fundamentals — ✅ Linux: full *(FRR `ospfd`)*
- Link-state protocol, Dijkstra SPF algorithm
- Areas — backbone (Area 0) is mandatory in multi-area
- Hello/Dead intervals (10/40 broadcast, 30/120 NBMA)
- Neighbor states: Down → Init → 2-Way → ExStart → Exchange → Loading → Full
- LSDB synchronization between neighbors
- Cost = reference-bandwidth / interface-bandwidth
- Router ID selection rules
- Single-area configuration

### L2 — Intermediate — ✅ Linux: full
- Multi-area design — ABR, internal router
- LSA Types 1 (Router), 2 (Network), 3 (Summary), 4 (ASBR Summary), 5 (External)
- Network types: broadcast, point-to-point, NBMA, point-to-multipoint
- DR/BDR election, priority manipulation
- Authentication (plain, MD5, SHA per area or interface)
- Passive interfaces
- ✅ OSPFv3 for IPv6 (separate database) *(FRR `ospf6d`)*

### L3 — Advanced — ✅ Linux: full
- Stub area types: Stub, Totally Stubby, NSSA, Totally NSSA
- LSA Type 7 (NSSA External) and the Type 7 → Type 5 conversion at the ABR
- Inter-area summarization (`area X range`) and external summarization (`summary-address`)
- Route filtering between areas
- Virtual links — connecting discontiguous Area 0
- SPF/LSA throttling, exponential backoff
- BFD integration for sub-second failover
- TTL Security (GTSM)
- Prefix suppression — hiding transit /32s from the LSDB

### L4 — Expert — ⚠️ Linux: mostly supported
- ✅ OSPF over NBMA: broadcast vs. point-to-multipoint vs. nonbroadcast modes
- ⚠️ Sham links for L3VPN *(supported in newer FRR)*
- ⚠️ Demand circuits (RFC 1793) — limited
- ✅ OSPF on unnumbered interfaces (RFC 5837 ext)
- ✅ OSPF-TE extensions for MPLS Traffic Engineering (Opaque LSAs Type 10) *(FRR)*
- ✅ Segment Routing extensions (SR-OSPF) *(FRR)*
- ✅ Address-family OSPFv3 — running IPv4 and IPv6 in a single OSPFv3 process
- ✅ Incremental SPF, partial SPF
- ✅ NSF / Graceful Restart (RFC 3623); ⚠️ NSR partial
- ⚠️ Multi-instance OSPF (RFC 6549)

**Verification commands you must know cold:**
```
show ip ospf neighbor
show ip ospf interface [brief]
show ip ospf database [router|network|summary|external|nssa-external]
show ip ospf border-routers
debug ip ospf adj
debug ip ospf events
```
*(All commands work identically in FRR `vtysh`.)*

**Common adjacency failures (memorize):**
1. MTU mismatch (stuck in ExStart/Exchange)
2. Subnet mask / network type mismatch
3. Hello/Dead timer mismatch
4. Area ID mismatch
5. Authentication mismatch
6. Stub flag mismatch
7. ACL blocking 224.0.0.5 / 224.0.0.6

---

## B.3 EIGRP (Enhanced Interior Gateway Routing Protocol)

### L1 — Fundamentals — ✅ Linux: full *(FRR `eigrpd`, RFC 7868)*
- Cisco-developed, now standardized (RFC 7868)
- Advanced distance-vector ("hybrid")
- DUAL (Diffusing Update Algorithm) — loop-free path computation
- Composite metric: bandwidth, delay, reliability, load, MTU (K-values; default K1=K3=1)
- Hellos every 5s on LAN, 60s on slow WAN
- Neighbor table, topology table, routing table
- Successor (best path) and Feasible Successor (loop-free backup)
- **Feasibility Condition:** RD < FD

### L2 — Intermediate — ✅ Linux: most features
- ✅ Auto-summary and manual summarization
- ✅ Variance — unequal-cost load balancing
- ✅ Authentication — MD5 *(FRR)*; ⚠️ SHA-256 (named-mode-only)
- ✅ Passive interfaces
- ⚠️ Stub routing — basic stub yes, all sub-options partial
- ✅ EIGRPv6 *(FRR)*

### L3 — Advanced — ⚠️ Linux: partial
- ❌ **Named mode** — Cisco-specific syntax (FRR has its own config style)
- ❌ Wide metrics (64-bit) — Cisco named-mode-only
- ⚠️ Add-path support — limited
- ⚠️ Per-interface authentication keychains
- ✅ BFD integration

### L4 — Expert — ❌ Linux: not feasible
- ❌ **EIGRP OTP (Over The Top)** — Cisco-specific (uses LISP)
- ⚠️ **SIA mitigation** — design patterns work, exact Cisco mechanisms differ
- ❌ Multi-AF named mode — Cisco-specific
- ✅ Redistribution scenarios with route tagging
- ❌ Site-of-Origin (SoO) extended community for EIGRP

**Verification commands:**
```
show ip eigrp neighbors
show ip eigrp topology [all-links]
show ip eigrp interfaces detail
show ip eigrp events
debug eigrp packets [terse]
```

**Top troubleshooting patterns:**
1. K-value mismatch → no neighbor
2. AS mismatch → no neighbor
3. Authentication mismatch → no neighbor
4. Mismatched primary/secondary subnet → no neighbor
5. Feasibility condition not met → no FS, slower convergence
6. SIA conditions → bad design, no stubs, distant queries

---

## B.4 IS-IS (Intermediate System to Intermediate System)

> 🛠 **Hands-on guide:** [Lab 10 — IS-IS with FRR](labs/10-isis-frr/README.md) — service-provider IGP fundamentals on Debian/Ubuntu.

> Not heavily covered in CCNA/CCNP but **dominant in service provider cores**. Worth learning at L2+ if you'll touch SP networks.

### L1 — Fundamentals — ✅ Linux: full *(FRR `isisd`)*
- Link-state, like OSPF, but uses CLNS (not IP) for control plane
- Two levels: L1 (intra-area) and L2 (inter-area)
- NET (Network Entity Title) addressing — 49.0001.aaaa.bbbb.cccc.00
- Hellos: IIH packets; LSPs (Link State PDUs) for topology
- Single-area or multi-area design

### L2 — Intermediate — ✅ Linux: full
- L1, L2, and L1/L2 routers
- Wide metrics (vs. legacy narrow 6-bit)
- Authentication (HMAC-MD5, HMAC-SHA)
- Mesh groups for full-mesh flooding optimization
- Multi-topology IS-IS (separate IPv4/IPv6 topologies)

### L3 — Advanced — ✅ Linux: full
- Route leaking (L2 → L1)
- BFD integration
- LDP-IGP synchronization
- Fast convergence — incremental SPF, LFA
- Microloop avoidance

### L4 — Expert — ✅ Linux: most features
- ✅ IS-IS Segment Routing extensions (SR-ISIS) *(FRR)*
- ✅ 🐧 IS-IS for SRv6 *(FRR + Linux SRv6 kernel)*
- ⚠️ IS-IS Flex-Algo (RFC 9350) — emerging in FRR
- ✅ IS-IS multi-instance

---

## B.5 BGP (Border Gateway Protocol)

The single most important protocol in modern internetworking. Master this.

> 🛠 **Hands-on guide:** [Lab 11 — BGP with FRR](labs/11-bgp-frr/README.md) — eBGP + iBGP, route maps, prefix lists, persistent config.

### L1 — Fundamentals — ✅ Linux: full *(FRR `bgpd`, BIRD — both production-grade)*
- Path-vector protocol, runs over TCP/179
- Inter-AS routing — the protocol of the internet
- eBGP vs. iBGP differences:
  - eBGP: AD 20, TTL 1 by default, next-hop changed
  - iBGP: AD 200, TTL 255, next-hop preserved, requires full-mesh or RR
- Session states: Idle → Connect → Active → OpenSent → OpenConfirm → Established
- Message types: OPEN, UPDATE, KEEPALIVE, NOTIFICATION, ROUTE-REFRESH
- Tables: Adj-RIB-In → Local RIB → Adj-RIB-Out
- Mandatory attributes: Origin, AS-Path, Next-Hop

### L2 — Intermediate — ✅ Linux: full
- **Full Path Selection algorithm** (memorize the order!):
  1. Highest **Weight** (Cisco-specific concept; ✅ also implemented in FRR)
  2. Highest **Local Preference** (iBGP-scoped)
  3. **Locally originated** (network/aggregate/redistribute)
  4. Shortest **AS-Path**
  5. Lowest **Origin** code (IGP < EGP < Incomplete)
  6. Lowest **MED** (compared between same neighbor AS by default)
  7. **eBGP > iBGP**
  8. Lowest **IGP metric to next-hop**
  9. Oldest **eBGP route** (stability)
  10. Lowest **Router ID**
  11. Shortest cluster list
  12. Lowest **neighbor IP**
- Attributes deep dive: Local Preference, MED, Communities (standard, extended, large)
- Well-known communities: NO_EXPORT, NO_ADVERTISE, LOCAL_AS, NO_PEER
- Filtering: prefix-lists, AS-path access-lists, route-maps, distribute-lists
- AS-path prepending for inbound TE
- Default routes via BGP, conditional advertisement
- Soft reconfiguration vs. route refresh capability

### L3 — Advanced — ✅ Linux: full
- ✅ **Route Reflectors (RR)** — solving iBGP full-mesh O(n²) problem
- ✅ **Confederations** — sub-AS architecture for large carriers
- ✅ **MP-BGP** (Multiprotocol BGP) — IPv6, VPNv4, VPNv6, EVPN, L2VPN, MVPN, Flowspec
- ✅ **MPLS L3VPN with BGP** — RD, RT, VPNv4 prefixes *(FRR)*
- ⚠️ **Outbound Route Filtering (ORF)** — limited support
- ✅ **BGP Dampening** *(FRR)*
- ✅ **Maximum-prefix limits**
- ✅ Authentication: MD5; ⚠️ TCP-AO (TCP Authentication Option) emerging
- ✅ **BGP Add-Paths**
- ✅ **TTL Security (GTSM)** for eBGP

### L4 — Expert — ✅ Linux: most features
- ✅ **Route Reflector design at scale**
- ⚠️ **BGP Optimal Route Reflection (BGP-ORR)** — partial in FRR
- ⚠️ **BGP PIC** — partial via FRR + BFD
- ✅ **BGP-LS (Link-State)** *(FRR)*
- ✅ **BGP Flowspec (RFC 5575)** *(FRR, BIRD)*
- ✅ **BGP Segment Routing** — SR Policy NLRI *(FRR)*
- ✅ **BGP EVPN** *(FRR full support)*
- ✅ **Inter-AS L3VPN** Options A, B, C
- ⚠️ **Carrier Supporting Carrier (CSC)** — possible, complex
- ✅ **Seamless MPLS** *(FRR with BGP labeled unicast)*
- ✅ **Graceful Restart**; ⚠️ NSR
- ✅ **RPKI / ROA validation** *(FRR + `rtrlib`/`stayrtr`)*
- ⚠️ **TCP-AO** — emerging Linux kernel support

**Verification toolkit:**
```
show ip bgp summary
show bgp ipv4 unicast
show ip bgp neighbors X.X.X.X advertised-routes | received-routes
show ip bgp regexp _AS_
show ip route bgp
debug bgp updates
```
*(All work in FRR `vtysh`.)*

**Common BGP problems:**
1. Neighbor stuck in Active → TCP/179 blocked, wrong remote-as, wrong source IP
2. Routes received but not in RIB → next-hop unreachable (need `next-hop-self` or IGP route)
3. Routes in RIB but not advertised → check route-maps, missing IGP route
4. Suboptimal path → review path selection step-by-step

---

## B.6 Multicast (PIM, IGMP, MSDP)

> 🛠 **Hands-on guide:** [Lab 25 — Multicast (PIM-SM) with FRR](labs/25-multicast-pim/README.md) — RP, IGMP joins, end-to-end forwarding.

### L1 — Fundamentals — ✅ Linux: full
- Multicast address ranges: 224.0.0.0/4 (224.0.0.0–239.255.255.255)
  - 224.0.0.0/24 link-local
  - 232.0.0.0/8 SSM
  - 239.0.0.0/8 admin-scoped
- Multicast MAC mapping (01:00:5E + 23 bits of group)
- IGMP (host ↔ router) vs. PIM (router ↔ router)
- (S,G) and (\*,G) state
- RPF check (Reverse Path Forwarding) — fundamental to loop prevention
- Distribution trees: shared (RPT) vs. shortest-path (SPT)

### L2 — Intermediate — ✅ Linux: most features
- ✅ **IGMP versions:** v1, v2, v3 *(Linux kernel + FRR)*
- ✅ **IGMP Snooping** at L2 *(Linux bridge `multicast_snooping`)*
- ✅ **PIM-SM (Sparse Mode)** *(FRR `pimd`)*
- **RP discovery:**
  - ✅ Static RP
  - ❌ Auto-RP (Cisco-proprietary)
  - ✅ BSR
- ⚠️ **PIM-DM (Dense Mode)** *(legacy `pimd`/`mrouted`)*
- ✅ DR (Designated Router) election
- ✅ First-hop router (FHR) registration to RP

### L3 — Advanced — ✅ Linux: most features
- ✅ **PIM SSM (Source-Specific Multicast)** *(FRR)*
- ✅ **Anycast RP** *(FRR + MSDP)*
- ✅ **MSDP** *(FRR)*
- ⚠️ **PIM Bidirectional** — limited support
- ✅ Multicast scoping (TTL, admin-scoped)
- ✅ Multicast Boundaries
- ⚠️ Multicast over GRE/IPsec/DMVPN

### L4 — Expert — ⚠️ Linux: partial
- ⚠️ **mLDP / MVPN** — limited
- ❌ **NG-MVPN** (BGP-based) — not in FRR yet
- ❌ Default MDT and Data MDT
- ❌ Multicast TE
- ✅ IPv6 multicast (PIM6, MLD/MLDv2)
- ⚠️ ASM-to-SSM mapping
- ❌ Multicast Service Reflection (Cisco-specific)

---

## B.7 MPLS (Multiprotocol Label Switching)

> 🛠 **Hands-on guides:** [Lab 21 — MPLS + LDP](labs/21-mpls-ldp/README.md) · [Lab 22 — MPLS L3VPN](labs/22-mpls-l3vpn/README.md)

### L1 — Fundamentals — ✅ Linux: full *(kernel-native MPLS dataplane)*
- Why MPLS exists: separating control plane (IP) from data plane (labels)
- Label structure (32-bit shim header): Label (20) + TC (3) + S (1) + TTL (8)
- Label operations: PUSH, POP, SWAP
- LSR (Label Switch Router) and LER (Label Edge Router) roles
- LSP (Label Switched Path)
- FIB → LFIB
- PHP (Penultimate Hop Popping)

### L2 — Intermediate — ✅ Linux: full *(FRR `ldpd`)*
- **LDP (Label Distribution Protocol)** — UDP/646 discovery, TCP/646 sessions
- LDP message types: Hello, Init, Address, Label-Mapping, Label-Withdraw
- Label allocation and distribution
- LDP synchronization with IGP
- Targeted LDP sessions
- MPLS basic forwarding verification

### L3 — Advanced — ✅ Linux: full
- ✅ **MPLS L3VPN** architecture — PE, P, CE roles, VRF, RD, RT, MP-BGP VPNv4 *(FRR)*
- **MPLS L2VPN basics:**
  - ⚠️ **VPWS (AToM)** — limited LDP pseudowire support
  - ⚠️ **VPLS** — limited
- ✅ MPLS QoS modes: Pipe, Short Pipe, Uniform
- ⚠️ LDP authentication (MD5)

### L4 — Expert — ❌/⚠️ Linux: limited (use SR-TE instead)
- ❌ **MPLS-TE with RSVP-TE** — not natively supported on Linux
- ❌ **CSPF** for TE — no native implementation
- ❌ **MPLS-TE Fast Reroute** — use TI-LFA (Segment Routing) instead
- ❌ **DS-TE**
- ⚠️ **EVPN over MPLS** — partial
- ✅ **Inter-AS MPLS VPN** Options A, B, C
- ⚠️ **CSC (Carrier Supporting Carrier)** — possible, complex
- ✅ **Seamless MPLS** *(FRR)*
- ✅ **6PE / 6VPE** *(FRR)*
- ✅ **Unified MPLS** *(FRR)*

---

## B.8 Segment Routing (SR-MPLS and SRv6)

> 🛠 **Hands-on guide:** [Lab 23 — SRv6](labs/23-srv6/README.md) — Linux is the reference platform for SRv6, with End/End.X/End.DT4 endpoint behaviors and IS-IS-SR.

### L1 — Fundamentals — ✅ Linux: full
- The motivation: stateless source routing replaces RSVP-TE complexity
- Two flavors: **SR-MPLS** (uses MPLS label stack) and **SRv6** 🐧 (uses IPv6 + SRH — Linux kernel native, often ahead of vendors)
- Source routing principle — ingress encodes the path as a list of segments
- Two segment types:
  - **Node SID** (Prefix SID) — "go to this node"
  - **Adjacency SID** — "use this specific link"

### L2 — Intermediate — ✅ Linux: full
- **SRGB (Segment Routing Global Block)**
- IGP advertisement: IS-IS or OSPF SR extensions *(FRR `isisd`/`ospfd`)*
- Prefix SID assignment, conflict detection
- Adjacency SID auto-allocation
- ✅ Verifying SR programming on Linux: `ip -M route show`, FRR `show mpls table`

### L3 — Advanced — ✅ Linux: most features
- ✅ **SR-TE** — explicit paths via segment list *(FRR PathD)*
- ✅ **SR Policy** — color + endpoint → candidate paths
- ✅ **On-Demand Next Hop (ODN)** *(FRR)*
- ✅ **Automated Steering (AS)**
- ⚠️ **TI-LFA** — partial in FRR; growing
- ⚠️ **Flex-Algo** — emerging in FRR
- ✅ **BGP-SR** *(FRR)*
- ⚠️ **PCE / PCEP** integration *(FRR PathD)*

### L4 — Expert — ✅ 🐧 Linux: leader (often ahead of vendors)
- ✅ 🐧 **SRv6** — Linux kernel native: `ip -6 route add ... encap seg6 mode encap segs ::1,::2,::3`
- ✅ 🐧 SRv6 endpoint behaviors:
  - **End** *(`seg6local action End`)*
  - **End.X** *(`seg6local action End.X`)*
  - **End.DT4 / End.DT6 / End.DT46** — VPN decap *(`seg6local action End.DT4 vrftable N`)*
  - **End.DX2 / End.DX4 / End.DX6**
  - **End.B6**
  - **End.AS / End.AM** — proxies
- ✅ 🐧 SRv6 micro-segments (uSID / G-SID)
- ✅ 🐧 SRv6 VPN replacing MPLS L3VPN
- ✅ BGP-LS-SR *(FRR)*
- ⚠️ Network Slicing with Flex-Algo — emerging

> 🐧 **Linux is the reference implementation for SRv6.** Many vendor SRv6 features were prototyped on Linux first.

---

## B.9 First-Hop Redundancy (HSRP, VRRP, GLBP)

> 🛠 **Hands-on guide:** [Lab 26 — VRRP with keepalived](labs/26-vrrp-keepalived/README.md) — sub-second VRRPv3 failover with health-checks.

### L1 — Fundamentals — ✅ (concept)
- Why FHRP exists: hosts have one default gateway IP; need redundancy without changing host config
- Virtual IP (VIP) and Virtual MAC concept
- Active/standby model (HSRP, VRRP) vs. load-balancing (GLBP)
- Hello/Hold timers, preemption

### L2 — Intermediate
- ❌ **HSRP** v1/v2 — Cisco-proprietary
- ✅ **VRRP** v2/v3 *(`keepalived`, FRR `vrrpd`)*
- ❌ **GLBP** — Cisco-proprietary
- ✅ Authentication on VRRP (plaintext, simple)

### L3 — Advanced — ✅ Linux: VRRP equivalents
- ✅ **Interface tracking** *(keepalived `track_interface`)*
- ✅ **Object tracking** *(keepalived `track_script`)*
- ✅ **Multiple groups** for load-sharing
- ✅ Sub-second timers *(keepalived `advert_int 0.1` etc.)*
- ✅ VRRPv3 for IPv6 *(keepalived)*
- ✅ ICMP Redirect interactions

### L4 — Expert — ✅
- ✅ VRRP scaling on access layer
- ✅ 🐧 Anycast gateway via EVPN-VXLAN *(FRR — modern preferred design over FHRP)*
- ✅ Asymmetric routing pitfalls (design knowledge)
- ✅ VRRP with BFD *(FRR vrrpd + bfdd)*

---

## B.10 QoS (Quality of Service)

> 🛠 **Hands-on guide:** [Lab 27 — QoS with `tc`](labs/27-qos-tc/README.md) — HTB hierarchy, DSCP filters, fq_codel/CAKE.

### L1 — Fundamentals — ✅ Linux: full *(via `tc`)*
- Markings: IP Precedence, DSCP (modern 6-bit), CoS/802.1p, MPLS EXP
- DSCP standard PHBs:
  - **EF (46)** — Expedited Forwarding (voice)
  - **AF classes** — AF1x … AF4x
  - **CSx** — Class Selector
  - **DF (0)** — default
- Trust boundaries

### L2 — Intermediate — ✅ Linux: full (different syntax)
- ❌ **MQC syntax** is Cisco-specific
- ✅ Equivalent on Linux: **`tc qdisc/class/filter`** + nftables `meta priority`
- ✅ Classification: ACL match, DSCP, CoS *(tc filter, nftables)*
- ⚠️ NBAR-style L7 classification *(nDPI, l7-filter)*
- ✅ Marking — set DSCP/CoS *(tc action skbedit, nftables `meta priority set`)*
- ✅ Policing (token bucket) *(tc police)* vs. Shaping *(tc tbf, htb)*
- ✅ Conform/exceed/violate actions *(tc police)*

### L3 — Advanced — ✅ Linux: full
- ✅ **CBWFQ-equivalent** *(tc HTB classes)*
- ✅ **LLQ-equivalent** *(tc PRIO + HTB)*
- ✅ **WRED** *(tc RED, GRED qdiscs)*
- ✅ **Hierarchical QoS** *(nested tc class hierarchies)*
- ⚠️ **NBAR2** for application recognition *(nDPI is the Linux equivalent)*
- ✅ QoS in MPLS networks: Pipe, Short Pipe, Uniform mode
- ✅ Wireless QoS — WMM *(hostapd WMM + tc)*

### L4 — Expert — ⚠️ Linux: partial
- ✅ End-to-end QoS design across campus + WAN + DC
- ❌ DiffServ-aware MPLS-TE (DS-TE) — needs RSVP-TE
- ⚠️ CAC (Call Admission Control) with RSVP — limited
- ❌ AutoQoS templates (Cisco)
- ⚠️ QoS for SD-WAN forwarding
- ✅ Modeling and capacity planning

---

## B.11 IPsec, GRE, DMVPN

> 🛠 **Hands-on guides:** [Lab 17 — GRE Tunnel](labs/17-gre-tunnel/README.md) · [Lab 18 — IPsec with StrongSwan](labs/18-ipsec-strongswan/README.md) · [Lab 19 — WireGuard VPN](labs/19-wireguard/README.md)

### L1 — Fundamentals (GRE) — ✅ Linux: full
- Generic encapsulation, RFC 2784/2890
- GRE header (4 or 8 bytes), protocol type
- Tunnel source / destination, recursive routing problem
- Tunnel keepalives *(`ip tunnel ... keepalive ...`)*

### L1 — Fundamentals (IPsec) — ✅ Linux: full *(StrongSwan, Libreswan)*
- Two modes: transport vs. tunnel
- Two protocols: AH and ESP
- Security Association (SA), SPI
- Phase 1 (IKE) and Phase 2 (IPsec)
- IKEv2 with child SAs

### L2 — Intermediate — ✅ Linux: full
- ✅ IKEv1 (Main vs. Aggressive); ✅ IKEv2 (preferred)
- ✅ PSK vs. RSA / certificates
- ✅ Crypto profiles (StrongSwan `swanctl.conf`)
- ✅ Static site-to-site VPN
- ✅ GRE over IPsec
- ✅ Dead Peer Detection (DPD)

### L3 — Advanced
- ⚠️ **DMVPN** — possible via `opennhrp` + StrongSwan + mGRE; complex setup
  - ⚠️ Phase 1 (hub-spoke)
  - ⚠️ Phase 2 (spoke-spoke direct)
  - ⚠️ Phase 3 (NHRP shortcuts)
- ⚠️ NHRP via `opennhrp`
- ✅ Dual-hub designs (with care)
- ⚠️ Per-tunnel QoS — manual setup

### L4 — Expert
- ❌ **FlexVPN** — Cisco IKEv2 framework
- ❌ **GET VPN** — Cisco GDOI
- ✅ **SSL VPN / AnyConnect** — *(✅ alternatives: OpenVPN, OpenConnect server `ocserv`)*
- ✅ 🐧 **WireGuard** — modern kernel-native VPN, simpler/faster than IPsec
- ✅ **MACsec** *(`ip macsec ...`)*
- ✅ **IPsec VTI** *(StrongSwan + `ip xfrm interface`)*

---

## B.12 EVPN-VXLAN

> 🛠 **Hands-on guides:** [Lab 20 — VXLAN](labs/20-vxlan/README.md) · [Lab 24 — EVPN-VXLAN](labs/24-evpn-vxlan/README.md) — full spine-leaf fabric with FRR.

### L1 — Fundamentals — ✅ 🐧 Linux: full and mature
- VXLAN: VTEP, VNI (24-bit, 16M segments), UDP/4789 *(Linux native)*
- BUM handling: head-end replication or multicast-based
- EVPN: BGP-based control plane *(FRR `bgpd` with `address-family l2vpn evpn`)*

### L2 — Intermediate — ✅ Linux: full
- ✅ EVPN route types 1–8 *(FRR)*
- ✅ IRB (Integrated Routing and Bridging) — anycast gateway
- ✅ Symmetric vs. Asymmetric IRB models
- ✅ VRF integration *(Linux native VRF)*

### L3 — Advanced — ✅ Linux: most features
- ✅ Multi-homing with ESI
- ✅ DF (Designated Forwarder) election
- ✅ Aliasing and split-horizon
- ✅ Multi-tenant designs
- ✅ EVPN over VXLAN *(production-ready in FRR)*; ⚠️ EVPN over MPLS (partial)
- ✅ Centralized vs. distributed gateways

### L4 — Expert — ✅ Linux: most features
- ✅ DCI using EVPN
- ✅ Optimized inter-subnet forwarding
- ✅ ARP/ND suppression *(FRR)*
- ⚠️ EVPN with PBB
- ⚠️ EVPN-VPWS, EVPN E-Tree
- ✅ Integration with SDN/automation pipelines

> 🐧 **EVPN-VXLAN on Linux** powers Cumulus Linux, NVIDIA Spectrum SONiC, and many cloud DC fabrics. Production-grade and battle-tested.

---

## B.13 SD-WAN

### L1 — Fundamentals — ❌ Cisco / ⚠️ open alternatives
- The problem with traditional MPLS-only WAN
- Three planes: orchestration, management, control, data
- ❌ Cisco SD-WAN (Viptela): vBond, vManage, vSmart, vEdge/cEdge — proprietary
- ⚠️ Open alternatives: **flexiWAN**, OpenWRT **mwan3**, custom **WireGuard + BGP** overlays

### L2 — Intermediate — ❌ / ⚠️
- ❌ OMP (Cisco-proprietary BGP-like protocol)
- ❌ TLOC concept (Viptela-specific)
- ⚠️ App-aware routing (SLA-based steering) — possible with custom Linux scripts + BFD + IP SLA equivalents
- ⚠️ Centralized policies — flexiWAN provides this

### L3 — Advanced — ⚠️
- ✅ DIA (Direct Internet Access) — concept-level
- ⚠️ Cloud onramp — DIY with cloud provider VPN gateways
- ⚠️ Service insertion
- ✅ Segmentation via Linux VRF
- ✅ Hybrid MPLS + Internet active/active *(FRR + BGP + multipath)*

### L4 — Expert — ⚠️
- ✅ SD-WAN ↔ MPLS ↔ Cloud interconnection (concept level reproducible on Linux)
- ⚠️ Migrating brownfield enterprise WAN
- ⚠️ SASE integration
- ⚠️ ZTP (Zero-Touch Provisioning) *(possible via cloud-init, Ansible)*

> If you're building open SD-WAN, look at **flexiWAN** (open-source SD-WAN platform) or DIY with **WireGuard + FRR + BGP + tc**.

---

## B.14 Network Automation Stack

> 🛠 **Hands-on guide:** [Lab 32 — Network Automation (Ansible + FRR + CI/CD)](labs/32-network-automation/README.md) — production-style automation pipeline.

### L1 — Fundamentals — ✅ 🐧 Linux: native
- Why automate: consistency, scale, drift, audit
- REST APIs, JSON, HTTP verbs *(curl, jq, requests)*
- ✅ 🐧 Source-of-truth concept (Git-based)
- ✅ 🐧 SSH/CLI scripting basics

### L2 — Intermediate — ✅ 🐧 Linux: native
- ✅ 🐧 **Ansible** — connection plugins (network_cli, netconf, httpapi)
- ✅ 🐧 **Netmiko / NAPALM** — Python SSH abstraction
- ✅ **YANG models** — OpenConfig, native vendor models *(pyang)*
- ✅ **NETCONF** *(netopeer2, sysrepo, ncclient)*
- ✅ **RESTCONF** *(sysrepo)*

### L3 — Advanced — ✅ Linux: full
- ✅ **gNMI** *(gnmic, pygnmi)*
- ✅ **gNOI** operational ops
- ✅ **Streaming telemetry** — dial-in / dial-out
- ✅ **pyATS / Genie** — testing framework
- ❌ Cisco DNA Center API (Cisco-proprietary platform)
- ⚠️ NSO (Cisco product, free for non-commercial use)
- ✅ **Terraform** for network resources

### L4 — Expert — ✅ 🐧 Linux: native
- ✅ 🐧 CI/CD pipelines — Jenkins, GitLab, GitHub Actions
- ✅ 🐧 Pre-merge validation: **Batfish**, **Containerlab + tests**, **Suzieq**
- ✅ Intent-based networking — declarative tools
- ✅ Closed-loop automation — Prometheus + alerting + Ansible runners
- ❌ Building NEDs for NSO (Cisco-specific)
- ✅ Designing service-model APIs

---

## B.15 High Availability & Fast Convergence

> 🛠 **Hands-on guides:** [Lab 28 — BFD](labs/28-bfd/README.md) · [Lab 26 — VRRP](labs/26-vrrp-keepalived/README.md)

### L1 — Fundamentals — ✅
- MTBF, MTTR, "five nines" math
- Layers of redundancy: link, device, control-plane, site
- RPO/RTO concepts

### L2 — Intermediate
- ✅ **BFD** *(FRR `bfdd`)* — async, echo, single-hop, multi-hop
- ✅ **NSF/GR (Graceful Restart)** *(FRR for OSPF/BGP/LDP)*
- ⚠️ **NSR** — partial; requires control plane HA architecture

### L3 — Advanced
- ✅ **OSPF/IS-IS LFA** *(FRR)*
- ⚠️ **Remote LFA** — partial in FRR
- ⚠️ **TI-LFA** *(emerging in FRR)*
- ⚠️ **BGP PIC Edge / Core** — partial via FRR + BFD
- ❌ **Chassis-level HA** — SSO / RPR (Cisco hardware features)

### L4 — Expert
- ✅ End-to-end convergence budget design
- ✅ Microloop avoidance *(SR + TI-LFA)*
- ⚠️ ISSU (graceful daemon restart in FRR; not equivalent to chassis ISSU)
- ❌ Multi-chassis link aggregation (vPC, MC-LAG, VSS, StackWise) — Cisco/Arista hardware
  - ⚠️ Linux MC-LAG analogue: **bonding active-backup with two upstream switches**, or **EVPN multi-homing with ESI**
- ✅ Active/active site designs

---

## B.16 Security & Hardening

> 🛠 **Hands-on guide:** [Lab 05 — nftables Firewall (ACLs)](labs/05-nftables-firewall/README.md) — modern stateful firewall with persistence.

### L1 — Fundamentals — ✅ 🐧 Linux: native
- ✅ Plane separation: management, control, data
- ✅ ACLs *(nftables, iptables)*
- ✅ AAA *(FreeRADIUS, tac_plus)*
- ✅ Secure management *(OpenSSH + PAM)*

### L2 — Intermediate
- ✅ Routing protocol authentication *(FRR per-protocol)*
- ⚠️ Port security on access ports *(via ebtables/nftables bridge hook)*
- ⚠️ DHCP snooping, Dynamic ARP Inspection, IP Source Guard *(via nftables/ebtables — not turn-key)*
- ✅ 802.1X *(hostapd, wpa_supplicant)*
- ✅ Wireless: WPA2/3, 802.1X EAP-TLS *(hostapd + FreeRADIUS)*

### L3 — Advanced
- ✅ **uRPF** — strict and loose *(`net.ipv4.conf.*.rp_filter`)*
- ⚠️ **CoPP** — approximate via nftables + tc on `lo`/input hooks
- ⚠️ **MPP** — approximate via firewall + management VRF
- ✅ **BGP security** — max-prefix, GTSM, MD5/TCP-AO, prefix filtering, ✅ RPKI-ROA *(FRR + rtrlib/stayrtr)*
- ✅ **First-hop security IPv6** — RA Guard, DHCPv6 Guard, ND Inspection *(nftables, `ndppd`)*
- ✅ **MACsec** *(`ip macsec`)*

### L4 — Expert
- ❌ TrustSec / SGT / SGACL (Cisco)
- ✅ Zero-trust segmentation — concept-level, implementable with VRF + nftables + identity-aware proxies
- ⚠️ BGPsec / RPKI for AS-path validation
- ✅ DDoS mitigation with **BGP Flowspec** *(FRR)*, **RTBH** *(FRR)*
- ❌ SD-Access policy enforcement
- ✅ DPI / NGFW integration *(Suricata, Snort, OPNsense, pfSense)*

---

## B.17 IPv6 Deep Dive

> 🐧 **Linux IPv6 stack is one of the most complete and mature implementations.** SRv6 in particular started in Linux.

### L1 — Fundamentals — ✅ 🐧 Linux: native
- 128-bit addressing, hex notation, compression rules
- Address types: GUA, ULA `fc00::/7`, link-local `fe80::/10`, multicast `ff00::/8`, anycast
- Header — fixed 40 bytes, no router fragmentation, extension headers
- ICMPv6 — neighbor discovery, RA, RS, NS, NA replaces ARP

### L2 — Intermediate — ✅ Linux: native
- ✅ SLAAC vs. DHCPv6 *(`radvd`/`isc-dhcp-server`/Kea)*
- ✅ EUI-64
- ✅ RA / RS messages, M and O flags
- ✅ DAD
- ✅ Static and default routing
- ✅ IPv6 ACLs *(nftables `ip6 ...`)*

### L3 — Advanced — ✅ Linux: full
- ✅ OSPFv3, EIGRPv6, IS-IS for IPv6, MP-BGP IPv6 unicast *(FRR)*
- ✅ IPv6 transition: dual-stack, 6to4, 6rd *(`ip -6 tunnel`)*, 6PE, 6VPE *(FRR)*, NAT64/DNS64 *(Jool, Tayga)*, 464XLAT
- ✅ IPv6 first-hop security
- ✅ ULA design and addressing plans

### L4 — Expert — ✅ 🐧 Linux: leader
- ✅ 🐧 SRv6 (covered in B.8)
- ✅ IPv6 multicast *(FRR PIM6, MLDv2)*
- ✅ Large enterprise / SP IPv6 deployment models
- ✅ IPv6-only data centers, prefix delegation hierarchies

---

# Part C — Recommended Order of Protocol Mastery

Don't try to learn everything at once. Follow this progression:

| # | Protocol/Topic | Reason | Linux Deployable? |
|---|----------------|--------|-------------------|
| 1 | **IP fundamentals + subnetting** | Foundation of all routing | ✅ |
| 2 | **Static routing + AD** | Understand routing tables before dynamic protocols | ✅ |
| 3 | **Layer 2 (VLAN, STP, EtherChannel)** | Most networks are L2 + L3 hybrids | ✅ (PVST+ ❌; LACP ✅; PAgP ❌) |
| 4 | **OSPF** | Quintessential link-state, seen everywhere | ✅ FRR `ospfd` |
| 5 | **EIGRP** | Hybrid distance-vector concepts | ⚠️ FRR `eigrpd` (core only) |
| 6 | **IP services (DHCP/DNS/NTP/SNMP/Syslog)** | Operational reality | ✅ |
| 7 | **FHRP** | Edge redundancy | ❌ HSRP/GLBP; ✅ VRRP via keepalived |
| 8 | **ACLs + routing protocol auth** | Security baseline | ✅ |
| 9 | **Route redistribution + filtering** | Multi-protocol environments | ✅ FRR |
| 10 | **BGP fundamentals** | The internet runs on this | ✅ FRR `bgpd` / BIRD |
| 11 | **GRE + IPsec + DMVPN** | Site-to-site VPN building blocks | ✅ GRE/IPsec; ⚠️ DMVPN |
| 12 | **VRF + MPLS L3VPN** | SP / enterprise MPLS | ✅ Linux MPLS + FRR |
| 13 | **BGP advanced (RR, MP-BGP, communities)** | Real BGP at scale | ✅ FRR |
| 14 | **EVPN-VXLAN** | Modern data-center fabric | ✅ 🐧 FRR + Linux VXLAN |
| 15 | **Multicast (PIM-SM/SSM, IGMP)** | Niche but essential when needed | ✅ FRR `pimd` |
| 16 | **QoS** | End-to-end across campus/WAN | ✅ via `tc` (different syntax, same semantics) |
| 17 | **IS-IS** | If targeting service-provider | ✅ FRR `isisd` |
| 18 | **Segment Routing (SR-MPLS, SRv6)** | The future; controller-driven networking | ✅ 🐧 SRv6 native; SR-MPLS via FRR |
| 19 | **HA: BFD, GR/NSR, TI-LFA, BGP PIC** | Production readiness | ✅ BFD/GR; ⚠️ TI-LFA/PIC |
| 20 | **Network automation (Ansible/NETCONF/gNMI)** | Career multiplier | ✅ 🐧 |
| 21 | **Design at scale** | Tying everything together | ✅ |

---

# Part D — Practical Lab Progression

A concrete suggestion for what to build, in order, in your lab:

| # | Lab | Linux Tooling | Feasibility |
|---|-----|----------------|-------------|
| 1 | **2-router lab** with single OSPF area | Containerlab + FRR | ✅ |
| 2 | **3-router lab** — multi-area OSPF (areas 0, 1, 2), verify LSA types | Containerlab + FRR | ✅ |
| 3 | **Add EIGRP** in another part of the topology, do mutual redistribution | Containerlab + FRR | ✅ (core EIGRP) |
| 4 | **Add a stub area / NSSA** — observe LSA filtering | FRR `ospfd` | ✅ |
| 5 | **Two-AS BGP** — eBGP, AS-path prepending | FRR `bgpd` | ✅ |
| 6 | **iBGP full-mesh in one AS**, then convert to **route reflector** | FRR | ✅ |
| 7 | **MPLS LDP across the IGP** — verify LFIB | FRR `ldpd` + Linux MPLS | ✅ |
| 8 | **MPLS L3VPN** — two PE routers, two VRFs, full PE-CE eBGP | FRR + Linux VRF | ✅ |
| 9 | **DMVPN Phase 3** — one hub, two spokes | StrongSwan + opennhrp + GRE | ⚠️ (complex) |
| 10 | **VXLAN with FRR EVPN** — three leaves, one spine, MAC mobility | FRR EVPN + Linux VXLAN | ✅ 🐧 |
| 11 | **Segment Routing with IS-IS** — replace LDP with SR | FRR `isisd` + Linux MPLS | ✅ |
| 12 | **TI-LFA** — induce a link failure, observe sub-50ms convergence | FRR + BFD | ⚠️ (TI-LFA partial) |
| 13 | **SRv6** — pure IPv6 SR end-to-end | Linux kernel SRv6 + FRR | ✅ 🐧 (Linux is the leader here) |
| 14 | **Automate any of the above** with Ansible / Python / Containerlab + tests | Ansible, pyATS, Suzieq, Batfish | ✅ 🐧 |

> **Recommended Linux lab platform:** **Containerlab** (containerlab.dev) — declarative, fast, runs FRR/SONiC/BIRD/Cisco containers side-by-side, perfect for everything in this roadmap except specifically Cisco-proprietary features. See [Lab 00](labs/00-lab-setup-containerlab/README.md) for installation.

> 🛠 **Step-by-step implementation guides** for each Linux-deployable topic live in **[`labs/`](labs/README.md)** — **33 complete guides** covering every topic in this roadmap. Each is beginner-friendly, persistent (config survives reboots), and includes verification + troubleshooting.

---

# Part E — Linux-First Quick Reference

Topics where **Linux is the better learning environment** (mature, ahead of vendors, or sole open implementation):

| Topic | Why Linux is the place to learn |
|-------|--------------------------------|
| 🐧 **SRv6** | Linux kernel was the first production implementation; many endpoint behaviors landed in Linux before Cisco/Juniper |
| 🐧 **EVPN-VXLAN** | Cumulus Linux / SONiC / FRR are reference implementations; large cloud DCs run Linux EVPN |
| 🐧 **WireGuard** | Kernel-native, no Cisco IOS support — modern VPN standard |
| 🐧 **VRF** | Linux native VRF is simpler and more performant than vendor implementations |
| 🐧 **IPv6 stack** | Most complete and standards-compliant |
| 🐧 **eBPF / XDP** | Sub-microsecond packet processing not possible on traditional gear |
| 🐧 **Network automation** | Entire toolchain (Ansible, Netmiko, NAPALM, gnmic, sysrepo) is Linux-first |
| 🐧 **CI/CD for networks** | Containerlab, Batfish, Suzieq — all Linux-native |
| 🐧 **Telemetry stack** | Prometheus, Grafana, Telegraf, gnmic — Linux ecosystem |

Topics where **you must use Cisco gear** (no Linux equivalent):

| Topic | Why |
|-------|-----|
| ❌ HSRP, GLBP, PAgP, EIGRP OTP, EIGRP Wide Metrics | Cisco-proprietary protocols |
| ❌ PVST+ | Cisco per-VLAN STP variant |
| ❌ Cisco SD-WAN (Viptela) | Proprietary platform |
| ❌ Cisco DNA Center / SD-Access / TrustSec / SGT | Proprietary platform |
| ❌ MPLS-TE with RSVP-TE | No Linux implementation (use SR-TE instead) |
| ❌ AutoQoS, NBAR2, Cisco IP SLA | Cisco-specific (open analogues exist but differ) |
| ❌ FlexVPN, GET VPN | Cisco-specific frameworks |
| ❌ EEM, IOS-XE Guest Shell, on-box Python | Cisco-specific |
| ❌ SSO / RPR / VSS / StackWise Virtual | Cisco hardware dual-RP / multi-chassis features |

---

*This roadmap pairs with [cisco_routing_curriculum.md](cisco_routing_curriculum.md) (cert-level view). Use both: the curriculum to understand what each Cisco exam tests, this roadmap to actually learn the material in a sensible order, and the Linux feasibility tags to know what you can deploy on your own infrastructure.*
