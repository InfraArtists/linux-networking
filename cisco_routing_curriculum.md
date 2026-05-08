# Cisco Routing Curriculum: CCNA to CCIE Enterprise Infrastructure
## A Comprehensive Breakdown from Fundamentals to Expert-Level Architecture

> **Legend for Linux feasibility (Debian/Ubuntu):**
> - ✅ = Fully achievable on Linux (FRRouting, BIRD, iproute2, tc, nftables, StrongSwan, keepalived, hostapd, Open vSwitch, etc.)
> - ⚠️ = Partially achievable / requires workarounds or extra daemons
> - ❌ = Cisco-proprietary or hardware-specific; not natively reproducible on Linux

---

## Table of Contents
1. [Overview of the Cisco Certification Path](#overview)
2. [CCNA – Cisco Certified Network Associate](#ccna)
3. [CCNP Enterprise – Advanced Routing & Switching](#ccnp)
4. [CCIE Enterprise Infrastructure – Expert Level](#ccie)
5. [Topic Deep-Dives Across Levels](#deep-dives)
6. [Study Roadmap & Progression Guide](#roadmap)

---

## 1. Overview of the Cisco Certification Path {#overview}

The Cisco routing curriculum is structured into three progressive tiers, each building upon the previous:

| Level | Certification | Exam(s) | Focus |
|-------|--------------|---------|-------|
| Associate | CCNA | 200-301 | Networking fundamentals, IP routing basics |
| Professional | CCNP Enterprise | 350-401 ENCOR + one concentration | Advanced routing, automation, SD-WAN |
| Expert | CCIE Enterprise Infrastructure | Qualifying + Lab Exam | Design, complex troubleshooting, mastery |

Each tier introduces new protocols, deeper configuration complexity, and greater emphasis on design, optimization, and troubleshooting at scale.

---

## 2. CCNA – Cisco Certified Network Associate (Exam: 200-301) {#ccna}

### 2.1 Network Fundamentals

The CCNA begins with the essential building blocks of all networking:

- ✅ **OSI and TCP/IP Models** – Understanding all 7 OSI layers and the 4-layer TCP/IP model; mapping protocols to layers (e.g., IP at Layer 3, TCP/UDP at Layer 4)
- ✅ **Network Topologies** – Star, mesh, hub-and-spoke, point-to-point, and their use cases
- ✅ **Physical Media** – Copper (UTP Cat5e/Cat6), fiber (single-mode vs. multimode), and wireless transmission fundamentals
- ✅ **Switching Concepts** – MAC address tables, frame forwarding, flooding, aging *(Linux bridge / Open vSwitch)*
- ✅ **Collision vs. Broadcast Domains** – How switches and routers segment networks

### 2.2 IP Addressing and Subnetting

One of the most critical foundational skills:

- ✅ **IPv4 Addressing** – Classful addressing (Class A/B/C), private vs. public ranges (RFC 1918)
- ✅ **CIDR and Subnetting** – Variable Length Subnet Masking (VLSM), calculating network/host/broadcast addresses, summarization
- ✅ **IPv6 Fundamentals** – 128-bit addresses, address types (unicast, multicast, anycast, link-local, global unicast), EUI-64, dual-stack, and tunneling
- ✅ **NAT/PAT** – Static NAT, dynamic NAT, Port Address Translation (overload) *(nftables/iptables MASQUERADE/DNAT/SNAT)*

### 2.3 Routing Concepts

- ✅ **Router Architecture** – How routers build and use routing tables *(Linux FIB + multiple routing tables)*
- ✅ **Administrative Distance (AD)** – Trust ranking of routing sources *(FRR exposes AD per protocol)*
- ✅ **Longest Prefix Match** – How the router selects the most specific route
- ✅ **Static Routing** – Fully specified, recursive, default routes *(`ip route add ...`)*
- ✅ **Default Routes** – The gateway of last resort and when to use it

### 2.4 Dynamic Routing Protocols at CCNA Level

#### RIPv2 (Routing Information Protocol)
- ✅ Distance-vector protocol, hop count metric (max 15 hops) *(FRR `ripd`, BIRD)*
- ✅ Bellman-Ford algorithm, periodic updates every 30 seconds
- ✅ Split horizon, route poisoning, holddown timers
- ✅ Classless support with VLSM and manual summarization

#### OSPF (Single-Area – Area 0)
- ✅ Link-state protocol, Dijkstra's SPF algorithm *(FRR `ospfd`, BIRD)*
- ✅ Router ID selection, Hello/Dead intervals
- ✅ Neighbor adjacency formation and states (Down → Init → 2-Way → ExStart → Exchange → Loading → Full)
- ✅ LSA flooding and LSDB synchronization
- ✅ DR/BDR election on multi-access networks
- ✅ Cost metric based on interface bandwidth

### 2.5 Switching and VLANs

- ✅ **VLANs** – Creating, assigning, and verifying VLANs *(8021q kernel module, `ip link add link eth0 name eth0.10 type vlan id 10`)*
- ✅ **Trunking** – IEEE 802.1Q encapsulation, native VLAN, allowed VLANs *(Linux bridge VLAN filtering / OVS)*
- ✅ **STP (Spanning Tree Protocol)** – 802.1D *(Linux bridge STP)*; ⚠️ Rapid PVST+ is Cisco per-VLAN STP – Linux bridge supports plain STP/RSTP, not PVST+
- ✅ **Inter-VLAN Routing** – Router-on-a-Stick (subinterfaces), Layer 3 switching with SVIs
- ✅ **EtherChannel** – PAgP ❌ (Cisco-proprietary) / LACP ✅ *(Linux bonding mode 4 or `team` driver)*

### 2.6 IP Services

- ✅ **DHCP** – DHCP server *(`isc-dhcp-server`, Kea)*, DHCP relay *(dhcrelay)*, DHCP snooping ⚠️ *(via ebtables/nftables on bridge)*
- ✅ **DNS** – Name resolution concepts *(BIND, Unbound, dnsmasq)*
- ✅ **NTP** – Stratum hierarchy, configuring NTP clients and servers *(chrony, ntpsec)*
- ✅ **SNMP** – Versions (v1, v2c, v3), OIDs, MIBs, traps vs. polling *(net-snmp)*
- ✅ **Syslog** – Severity levels (0–7), logging to local buffer and external server *(rsyslog, syslog-ng)*
- **FHRP** – HSRP ❌ (Cisco-proprietary); ✅ VRRP equivalent via `keepalived` – active/standby, virtual IP/MAC, preemption

### 2.7 Security Fundamentals

- ✅ **ACLs** – Standard vs. Extended, named vs. numbered, placement *(nftables/iptables)*
- ⚠️ **Port Security** – MAC address limiting, violation modes *(possible via ebtables/nftables bridge hook + scripting; no built-in equivalent)*
- ✅ **SSH vs. Telnet** – Secure remote access *(OpenSSH)*
- ✅ **AAA Concepts** – Authentication, Authorization, Accounting *(FreeRADIUS, TACACS+ via tac_plus)*
- ✅ **Wireless Security** – WPA2/WPA3, 802.1X, PSK vs. Enterprise modes *(hostapd + FreeRADIUS)*

### 2.8 Wireless Networking

- ✅ 802.11 standards (a/b/g/n/ac/ax), frequency bands (2.4 GHz vs. 5 GHz vs. 6 GHz) *(hostapd / mac80211)*
- ✅ SSID, BSS, ESS concepts
- ⚠️ Autonomous APs vs. Lightweight APs (CAPWAP with WLC) *(OpenCAPWAP exists but limited; mainly Cisco WLC)*
- ❌ Cisco DNA Center and SD-Access introduction *(Cisco-proprietary platform)*

### 2.9 Network Automation Basics

- ✅ **Programmability Concepts** – Controller-based vs. traditional networking
- ✅ **REST APIs** – HTTP verbs (GET, POST, PUT, DELETE), JSON/XML data formats
- ✅ **YANG, NETCONF, RESTCONF** – Model-driven programmability *(sysrepo, netopeer2, ConfD-Basic)*
- ❌ **Cisco DNA Center APIs** – Cisco-proprietary platform
- ✅ **Python Scripting** – Basic automation concepts

---

## 3. CCNP Enterprise – Professional Level {#ccnp}

The CCNP Enterprise requires passing the **ENCOR (350-401)** core exam plus **one concentration exam**. It vastly expands routing depth, introduces SD-WAN, and emphasizes automation.

### 3.1 ENCOR Core Exam (350-401)

#### 3.1.1 Advanced OSPF (Multi-Area)

- ✅ **LSA Types** – Type 1 (Router), Type 2 (Network), Type 3 (Summary), Type 4 (ASBR Summary), Type 5 (External), Type 7 (NSSA External) *(FRR full support)*
- ✅ **Area Types** – Backbone (Area 0), Standard, Stub, Totally Stubby, NSSA, Totally NSSA
- ✅ **ABRs and ASBRs** – Inter-area and external route injection
- ✅ **Route Summarization** – Inter-area summarization at ABRs (`area X range`), external summarization at ASBRs
- ✅ **Virtual Links** – Connecting discontiguous Area 0
- ✅ **OSPF Authentication** – MD5 and SHA (OSPFv3) per interface/area
- ✅ **Tuning** – SPF throttling, LSA throttling, incremental SPF
- ✅ **OSPFv3** – IPv6-native OSPF, address-family support for both IPv4 and IPv6

#### 3.1.2 EIGRP (Enhanced Interior Gateway Routing Protocol)

- ✅ **DUAL Algorithm** – Diffusing Update Algorithm, Successor and Feasible Successor *(FRR `eigrpd` – RFC 7868 implementation)*
- ✅ **Feasibility Condition** – Reported Distance < Feasible Distance of current Successor
- ✅ **Metric Calculation** – Composite metric: Bandwidth, Delay, Reliability, Load, MTU (K-values)
- ⚠️ **EIGRP Named Mode** – Cisco-specific configuration hierarchy *(FRR has its own syntax that achieves similar results)*
- ✅ **Unequal-Cost Load Balancing** – Variance command, traffic sharing
- ✅ **Summarization** – Manual summarization, auto-summarization
- ✅ **Stub Routing** – Controlling route propagation in spoke sites
- ✅ **Authentication** – MD5 (FRR); SHA-256 ⚠️ *(named-mode-only feature in Cisco)*
- ✅ **EIGRPv6** – IPv6 support *(FRR)*

#### 3.1.3 BGP (Border Gateway Protocol) – CCNP Foundation

- ✅ **eBGP vs. iBGP** *(FRR `bgpd`, BIRD)*
- ✅ **BGP Session States** – Idle → Connect → Active → OpenSent → OpenConfirm → Established
- ✅ **BGP Table** – RIB-In, Local RIB, RIB-Out
- ✅ **Path Selection** – Full best-path algorithm *(FRR/BIRD implement standards-based selection; weight is Cisco-specific but FRR adds it too)*
- ✅ **BGP Attributes** – Well-known mandatory, discretionary, optional transitive/non-transitive
- ✅ **Route Reflectors** – Solving iBGP full-mesh scalability
- ✅ **BGP Confederations** – Sub-AS architecture for large iBGP networks
- ✅ **Communities** – Standard, extended, large; well-known communities
- ✅ **Filtering** – Prefix lists, AS-path ACLs, route maps, distribute lists
- ✅ **BGP Policy** – Influencing inbound (AS-Path prepending, MED) and outbound (Local Preference) traffic

#### 3.1.4 Route Redistribution

- ✅ **Mutual Redistribution** *(FRR supports redistribution between all daemons)*
- ✅ **Metric Translation** – Seed metrics for redistributed routes
- ✅ **Routing Loops** – Problems and solutions (tagging, filtering, AD manipulation)
- ✅ **Filtering Redistributed Routes** – Route maps, prefix lists, distribute lists
- ✅ **Conditional Redistribution** – Using route maps with `match` and `set` clauses
- ✅ **One-Way vs. Two-Way Redistribution**

#### 3.1.5 Path Control and Policy-Based Routing

- ✅ **Policy-Based Routing (PBR)** – Overriding the routing table based on ACL matches *(`ip rule` + multiple routing tables, or FRR PBR)*
- ⚠️ **IP SLA** – Cisco-specific synthetic probes *(approximate via `smokeping`, custom scripts, or `bfdd`)*
- ⚠️ **Object Tracking** – Cisco-specific *(approximate via keepalived track_script, scripts)*
- ✅ **Offset Lists** – Modifying distance-vector metrics *(FRR)*
- ✅ **Route Tagging** – Marking routes for later filtering in redistribution

#### 3.1.6 Advanced FHRP and Gateway Redundancy

- ❌ **HSRP v1 vs. v2** – Cisco-proprietary
- ✅ **VRRP** – Open standard *(keepalived, FRR vrrpd)*
- ❌ **GLBP** – Cisco-proprietary
- ✅ **FHRP Optimization** – Tracking interface states, adjusting priority dynamically *(keepalived track_interface, track_script)*

#### 3.1.7 Layer 2 Technologies (Advanced)

- ✅ **RSTP (802.1w)** *(Linux bridge `stp_state` with `mstpd` userspace daemon for full RSTP)*
- ⚠️ **MST (802.1s)** *(`mstpd` provides MSTP support)*
- ⚠️ **STP Optimization** – PortFast, BPDU Guard, BPDU Filter, Root Guard, Loop Guard *(Linux bridge has BPDU guard and root block; not full Cisco feature parity)*
- ✅ **Advanced EtherChannel** – LACP active/passive *(bonding/team)*; PAgP ❌; load-balancing algorithms ✅ *(xmit_hash_policy)*

#### 3.1.8 Wireless Architecture (Advanced)

- ⚠️ **Roaming** – L2/L3 roaming, fast BSS transition (802.11r) *(hostapd supports 802.11r/k/v)*, OKC ✅
- ❌ **RRM** – Cisco-specific Radio Resource Management
- ✅ **QoS for Wireless** – WMM, DSCP marking *(hostapd WMM + tc)*
- ❌ **FlexConnect** – Cisco-proprietary
- ❌ **High Availability** – SSO for WLC, AP failover, N+1 redundancy *(Cisco WLC features)*
- ❌ **Cisco DNA Center** – Cisco-proprietary

#### 3.1.9 Network Assurance

- ✅ **NetFlow / IPFIX** *(softflowd, pmacct, nfdump, fprobe, nfacctd)*
- ⚠️ **Embedded Event Manager (EEM)** – Cisco-specific *(approximate via systemd, monit, custom scripts)*
- ⚠️ **SPAN, RSPAN, ERSPAN** – Port mirroring *(`tc mirred` redirect/mirror, OVS port mirroring; ERSPAN supported via Linux ERSPAN tunnel)*
- ⚠️ **IP SLA Advanced** – Cisco-specific *(approximate via smokeping, custom probes)*
- ❌ **Cisco DNA Assurance** – Cisco-proprietary

#### 3.1.10 Virtualization and Overlay

- ✅ **VRF (Virtual Routing and Forwarding)** *(Linux native VRF: `ip link add vrf-blue type vrf table 10`)*
- ✅ **GRE Tunnels** *(`ip tunnel add ... mode gre`)*
- ✅ **IPsec VPN** – IKEv1/IKEv2, transform sets, tunnel vs. transport mode *(StrongSwan, Libreswan)*
- ⚠️ **DMVPN (Dynamic Multipoint VPN)** *(possible via `opennhrp` + mGRE + StrongSwan; complex to set up)*
- ⚠️ **LISP** – Locator/ID Separation Protocol *(`lispers.net` open-source implementation; OpenLISP)*
- ✅ **VXLAN** *(Linux native: `ip link add type vxlan ...`; FRR EVPN-VXLAN; Open vSwitch)*

### 3.2 ENARSI Concentration Exam (300-410)

The most routing-focused CCNP concentration:

#### Advanced OSPF Troubleshooting
- ✅ Neighbor adjacency failures: MTU mismatch, area type mismatch, authentication failure, hello/dead timer mismatch, network type mismatch *(FRR)*
- ✅ LSA database inconsistencies, stuck routes, SPF calculation issues
- ✅ OSPF over NBMA networks (point-to-multipoint, broadcast mode)

#### Advanced EIGRP Troubleshooting
- ✅ DUAL SIA (Stuck-In-Active) condition – causes and resolution
- ✅ Neighbor flapping – hello timer issues, authentication failures
- ✅ Suboptimal routing due to K-value mismatches
- ✅ Redistribution feedback loops

#### Advanced BGP
- ✅ Soft reconfiguration, route refresh capability *(FRR/BIRD)*
- ⚠️ Outbound Route Filtering (ORF) *(limited support in FRR)*
- ✅ BGP Dampening – suppressing flapping prefixes
- ✅ Multiprotocol BGP (MP-BGP) – carrying IPv6, VPNv4, VPNv6
- ✅ BGP Add-Paths – advertising multiple paths to the same prefix
- ⚠️ BGP PIC (Prefix Independent Convergence) – fast failover *(partial via FRR with BFD)*

#### MPLS (Multiprotocol Label Switching)
- ✅ **Label operations** – Push, Pop, Swap *(Linux kernel MPLS dataplane)*
- ✅ **LDP (Label Distribution Protocol)** *(FRR `ldpd`)*
- ✅ **MPLS forwarding** – FIB, LFIB, label stack
- ✅ **MPLS VPN (L3VPN)** – PE/P/CE roles, VRF, RD, RT, MP-BGP VPNv4 *(FRR)*
- ⚠️ **Traffic Engineering concepts** – RSVP-TE, MPLS-TE *(limited; FRR has SR-TE; RSVP-TE not fully supported)*
- ✅ **MPLS QoS** – Pipe, Short Pipe, Uniform mode; EXP/TC bits *(tc + Linux MPLS)*

#### VPN Technologies
- ❌ **FlexVPN** – Cisco IKEv2-based framework *(IKEv2 itself is supported via StrongSwan)*
- ❌ **GET VPN** – Cisco-proprietary GDOI *(approximate via WireGuard mesh)*
- ⚠️ **DMVPN with IPsec** *(opennhrp + StrongSwan)*
- ✅ **SSL VPN / AnyConnect** – Clientless and client-based remote access *(OpenVPN, OpenConnect server `ocserv`)*

#### Infrastructure Security
- ✅ **uRPF (Unicast Reverse Path Forwarding)** – Strict vs. loose mode *(`net.ipv4.conf.*.rp_filter`)*
- ⚠️ **CoPP (Control Plane Policing)** *(approximate via nftables + tc on `lo`/input hooks)*
- ✅ **BGP Security** – RPKI, BGP route origin validation, max-prefix limits *(FRR with `rtrlib` for RPKI)*
- ✅ **Routing Protocol Authentication** – OSPF SHA, EIGRP SHA-256/MD5, BGP MD5/TCP-AO

---

## 4. CCIE Enterprise Infrastructure – Expert Level {#ccie}

The CCIE is a two-part exam: a **Qualifying Exam (350-401 ENCOR)** and an **8-hour Lab Exam**. It tests mastery across design, deployment, optimization, and troubleshooting.

### 4.1 BGP at CCIE Depth

#### Advanced BGP Architecture
- ✅ **Full-mesh iBGP vs. Route Reflectors vs. Confederations**
- ⚠️ **BGP Optimal Route Reflection (BGP ORR)** *(limited / not full implementation)*
- ✅ **BGP Flowspec** *(FRR and BIRD support RFC 5575)*
- ✅ **BGP Link-State (BGP-LS)** *(FRR)*
- ✅ **Segment Routing with BGP** – SR-MPLS and SRv6 path advertisement *(FRR)*

#### Advanced Traffic Engineering with BGP
- ✅ **Selective Route Download** – Controlling what enters the RIB
- ⚠️ **BGP PIC Core and Edge** *(partial)*
- ✅ **BGP Next-Hop Tracking**
- ✅ **BGP Graceful Restart (GR)** *(FRR)*
- ⚠️ **BGP NSR (Non-Stop Routing)** *(requires HA-aware control plane; not fully equivalent)*

#### Complex BGP Policy
- ✅ **Multi-homing designs** – Dual-homed, dual-multihomed, partial transit
- ✅ **Traffic engineering inbound** – AS-path prepending, selective advertisement, MED manipulation
- ✅ **Traffic engineering outbound** – Local preference per-community, weight manipulation
- ✅ **Hierarchical route policies** – Nested route maps, policy inheritance

### 4.2 OSPF at CCIE Depth

- ✅ **OSPF Database Exchange Optimization** – Incremental SPF, partial SPF
- ✅ **OSPF Fast Convergence** – SPF/LSA throttling, BFD integration *(FRR + bfdd)*
- ✅ **OSPF Prefix Suppression**
- ✅ **OSPF TTL Security** – GTSM
- ✅ **OSPF over Unnumbered Interfaces**
- ⚠️ **Demand Circuits** – RFC 1793 *(limited support)*
- ⚠️ **Sham Links** – L3VPN-specific *(supported in FRR for MPLS L3VPN scenarios)*

### 4.3 EIGRP at CCIE Depth

- ❌ **EIGRP OTP (Over The Top)** – Cisco-specific (uses LISP)
- ❌ **EIGRP Wide Metrics** – Cisco named-mode-only feature
- ✅ **EIGRP SIA Mitigation** – SIA-Query/SIA-Reply, stub routing design
- ⚠️ **EIGRP Add-Path** *(limited)*
- ❌ **EIGRP Multi-AF Named Mode** – Cisco-specific syntax

### 4.4 Segment Routing

One of the most important modern routing technologies at the CCIE level:

#### SR-MPLS (Segment Routing with MPLS Dataplane)
- ✅ **SID Types** – Node SID, Adjacency SID, Prefix SID, BGP Prefix SID *(FRR + Linux kernel MPLS)*
- ✅ **SR Global Block (SRGB)** – Label range allocation
- ✅ **IS-IS and OSPF SR Extensions** – Advertising SIDs via IGP *(FRR `isisd`/`ospfd`)*
- ✅ **Explicit Paths** – Source routing by specifying a label stack
- ✅ **Traffic Engineering with SR-TE** – On-demand Next Hop (ODN), Automated Steering (AS) *(FRR PathD)*
- ⚠️ **TI-LFA (Topology-Independent Loop-Free Alternates)** *(partial support in FRR)*

#### SRv6 (Segment Routing over IPv6)
- ✅ **SRv6 SIDs** *(Linux native SRv6: `ip -6 route add ... encap seg6`)*
- ✅ **SRH (Segment Routing Header)** *(Linux kernel native)*
- ✅ **Endpoint behaviors** – End, End.X, End.DX4, End.DT4, End.DT46 *(Linux kernel)*
- ✅ **SRv6 VPN** *(FRR + Linux SRv6)*
- ✅ **SRv6 TE**

### 4.5 MPLS at CCIE Depth

#### Advanced MPLS L3VPN
- ✅ **RT Import/Export policies** – Hub-and-spoke VPN, extranet, shared services *(FRR)*
- ✅ **Inter-AS MPLS VPN** – Options A, B, and C *(FRR)*
- ⚠️ **CSC (Carrier Supporting Carrier)** *(possible but complex)*
- ✅ **Seamless MPLS** – BGP labeled unicast *(FRR)*

#### MPLS L2VPN
- ⚠️ **VPWS (Virtual Private Wire Service)** *(limited; requires LDP pseudowire support – partial in FRR)*
- ⚠️ **VPLS** *(limited)*
- ✅ **EVPN (Ethernet VPN)** – BGP-based control plane for L2/L3 VPN, IRB, multi-homing with ESI *(FRR EVPN-VXLAN; EVPN-MPLS partial)*

#### MPLS Traffic Engineering (MPLS-TE)
- ❌ **RSVP-TE** *(not natively supported in FRR; was in legacy Quagga; SR-TE is the modern alternative)*
- ❌ **Constraint-Based Routing** – CSPF *(no native Linux implementation)*
- ❌ **TE Tunnel Attributes**
- ❌ **MPLS-TE Fast Reroute (FRR)** *(use SR TI-LFA instead)*
- ❌ **AutoTunnel Primary and Backup**
- ❌ **DS-TE**

### 4.6 QoS (Quality of Service)

#### Classification and Marking
- ✅ **DSCP** *(tc-based marking, nftables `dscp set`)*
- ✅ **CoS (802.1p)** *(`vconfig set_egress_map`, tc, ip link)*
- ✅ **MPLS EXP (TC bits)** *(Linux MPLS supports TC bits)*
- ⚠️ **NBAR** – Cisco-specific *(approximate via nDPI, l7-filter)*
- ⚠️ **MQC (Modular QoS CLI)** – Cisco syntax ❌; equivalent functionality ✅ *(tc + qdisc/class hierarchy)*

#### Queuing and Congestion Management
- ✅ **CBWFQ (Class-Based Weighted Fair Queuing)** *(tc HTB + WFQ/SFQ)*
- ✅ **LLQ (Low Latency Queuing)** *(tc PRIO + HTB)*
- ✅ **WRED (Weighted Random Early Detection)** *(tc RED/GRED qdisc)*
- ✅ **Tail Drop vs. WRED**
- ✅ **Hierarchical QoS (H-QoS)** *(nested tc class hierarchies)*

#### Traffic Shaping and Policing
- ✅ **Traffic Policing** – Hard rate limiting with token bucket *(tc police)*
- ✅ **Traffic Shaping** *(tc TBF, HTB)*
- ⚠️ **CAC (Call Admission Control)** – RSVP *(limited; possible via rsvpd, rare)*

### 4.7 Network Design Principles at CCIE Level

#### High Availability Design
- ✅ **NSF/GR (Non-Stop Forwarding / Graceful Restart)** *(FRR supports GR for OSPF/BGP/LDP)*
- ⚠️ **NSR (Non-Stop Routing)** *(requires control plane HA – limited)*
- ✅ **BFD (Bidirectional Forwarding Detection)** *(FRR `bfdd`)*
- ❌ **SSO (Stateful Switchover)** – Cisco hardware feature (dual RPs)
- ❌ **RPR (Route Processor Redundancy)** – Cisco hardware

#### Campus Network Design
- ✅ **Three-tier hierarchy** – Core, Distribution, Access (design concept)
- ✅ **Two-tier collapsed core** (design concept)
- ❌ **VSS / StackWise Virtual** – Cisco hardware feature
- ⚠️ **SD-Access fabric design** – Underlay ✅; LISP control plane ⚠️; VXLAN data plane ✅; full Cisco SD-Access ❌
- ⚠️ **Macro/Micro-segmentation** – SGT/SGACL ❌ (Cisco TrustSec); VRF + nftables can approximate

#### WAN Design
- ⚠️ **DMVPN Phase 1/2/3** *(opennhrp + mGRE + StrongSwan)*
- ❌ **SD-WAN (Viptela/Cisco)** – Cisco-proprietary stack *(open alternatives: OpenWRT mwan3, flexiWAN)*
- ✅ **MPLS vs. Internet vs. SD-WAN** – Hybrid WAN design decisions
- ❌ **PfR/IWAN** – Cisco legacy

### 4.8 Multicast Routing

#### PIM (Protocol Independent Multicast)
- ⚠️ **PIM Dense Mode (PIM-DM)** *(limited; pimd, mrouted)*
- ✅ **PIM Sparse Mode (PIM-SM)** *(FRR `pimd`)*
- ✅ **PIM SSM (Source-Specific Multicast)** *(FRR)*
- ⚠️ **PIM Bidirectional** *(limited support in FRR)*
- ❌ **Auto-RP** – Cisco-proprietary
- ✅ **BSR (Bootstrap Router)** *(FRR)*
- ✅ **Anycast RP** *(FRR + MSDP)*
- ✅ **MSDP (Multicast Source Discovery Protocol)** *(FRR)*

#### IGMP
- ✅ **IGMPv1/v2/v3** *(Linux kernel + FRR)*
- ✅ **IGMP Snooping** *(Linux bridge `multicast_snooping`)*
- ⚠️ **IGMP Proxy** *(`igmpproxy` userspace daemon)*

### 4.9 IPv6 Advanced Routing

- ✅ **OSPFv3** *(FRR `ospf6d`)*
- ✅ **EIGRPv6 / EIGRP named mode** *(FRR EIGRP for IPv6)*
- ✅ **BGP for IPv6** – MP-BGP with IPv6 address family
- ✅ **IPv6 Transition** – 6to4, ISATAP, Teredo *(miredo)*, 6PE, 6VPE *(FRR)*
- ✅ **IPv6 Security** – RA Guard, DHCPv6 Guard, ND Inspection *(nftables, ndppd)*; SEND ⚠️ *(experimental)*
- ✅ **IPv6 Addressing Design** – Hierarchical allocation, PA vs. PI, ULA

### 4.10 Automation and Programmability at CCIE Level

- ✅ **YANG Models** – OpenConfig, native models *(pyang, sysrepo)*
- ✅ **NETCONF** *(netopeer2, ncclient)*
- ✅ **RESTCONF** *(sysrepo + netopeer2 RESTCONF)*
- ✅ **gRPC / gNMI / gNOI** *(gnmic, pygnmi)*
- ✅ **Model-Driven Telemetry** *(gnmic, telegraf)*
- ✅ **Ansible for Network Automation** *(community.network, frr collections)*
- ✅ **Python with Netmiko/NAPALM/pyATS** *(pyATS supports Linux/FRR)*
- ❌ **Cisco IOS-XE on-box Python** – Cisco-specific
- ⚠️ **NSO (Network Services Orchestrator)** – Cisco product (free non-commercial NSO available)
- ❌ **Cisco DNA Center APIs** – Cisco-proprietary

---

## 5. Topic Deep-Dives Across Levels {#deep-dives}

### 5.1 OSPF Progression: CCNA → CCNP → CCIE

| Feature | CCNA | CCNP | CCIE | Linux |
|---------|------|------|------|-------|
| Area Types | Area 0 only | All area types | All + Virtual Links + Sham Links | ✅ |
| LSA Types | Types 1-2 | Types 1-7 | All + LSA flooding control | ✅ |
| Authentication | None | MD5/SHA | SHA + keychain rotation | ✅ |
| Convergence | Basic SPF | SPF throttling | BFD + NSF/GR + NSR | ⚠️ (NSR partial) |
| TE | None | None | OSPF-TE extensions for MPLS-TE | ⚠️ (SR-TE ✅, RSVP-TE ❌) |

### 5.2 BGP Progression: CCNA → CCNP → CCIE

| Feature | CCNA | CCNP | CCIE | Linux |
|---------|------|------|------|-------|
| Coverage | Not covered | eBGP/iBGP basics | Full depth including SR, flowspec | ✅ |
| Path Selection | Mentioned | All 13 steps | Manipulation + OTC + ORR | ⚠️ (ORR partial) |
| Scalability | N/A | RR and Confederations | BGP-LS, ORR, Add-Paths | ✅ |
| VPN | N/A | MP-BGP introduction | Full L3VPN, EVPN, Inter-AS | ✅ |
| Security | N/A | Max-prefix, MD5 | RPKI, TCP-AO, BGPSEC | ✅ (BGPSEC partial) |

### 5.3 The Routing Table Decision Process (Universal Concept)

✅ Fully reproducible on Linux. At every level, the fundamental routing decision process remains:

```
1. Is the destination directly connected? → Forward directly
2. Does a more specific prefix exist in the RIB? → Use longest match
3. Multiple routes to same prefix? → Compare Administrative Distance
4. Same AD? → Compare metric (protocol-specific)
5. Equal metric? → ECMP (Equal Cost Multi-Path) load balancing
6. No match? → Use default route (0.0.0.0/0) if present
7. No default route? → Drop packet, send ICMP Unreachable
```

---

## 6. Study Roadmap & Progression Guide {#roadmap}

### Phase 1: CCNA Foundation (3–6 months)
- Master subnetting until it's effortless (target: solve any subnet problem in under 30 seconds)
- Build a home lab: GNS3, EVE-NG, or Cisco CML (formerly VIRL) — or a Linux-based lab using **Containerlab + FRR**, **netlab**, or **Vagrant + FRR**
- Focus areas: IPv4/IPv6, OSPF single-area, static routing, VLANs, STP, basic ACLs
- Recommended practice: Configure a 3-router OSPF topology daily until intuitive
- Key resources: Cisco NetAcad, OCG (Official Cert Guide), Packet Tracer labs

### Phase 2: CCNP ENCOR (6–9 months)
- Deepen BGP understanding – this is the most important investment for long-term career value
- Learn redistribution thoroughly – it appears in almost every real-world and exam scenario
- Practice DMVPN phases 1/2/3 in a lab until automatic
- Understand QoS conceptually before configuring; MQC is consistent across all Cisco platforms
- Key resources: Cisco Press ENCOR OCG, INE/CBT Nuggets video courses, CCIE-level labs (start early)

### Phase 3: CCNP Concentration / Pre-CCIE (6–12 months)
- Study ENARSI for routing depth or SD-WAN concentration for modern WAN skills
- Begin MPLS study: LDP, L3VPN, and TE are CCIE staples
- Start reading RFC documents for deeper BGP, OSPF, and MPLS understanding
- Build multi-site topologies in EVE-NG: MPLS core + BGP + OSPF/EIGRP redistribution
- Key resources: MPLS Fundamentals (Luc De Ghein), Routing TCP/IP Vol 1 & 2 (Jeff Doyle)

### Phase 4: CCIE Lab Preparation (12–24 months)
- Purchase rack time from INE, IPExpert, or Cisco's own practice labs
- Focus on: speed, accuracy, troubleshooting methodology, and reading show commands instantly
- Practice troubleshooting – the CCIE lab heavily weights diagnosing broken configurations
- Study Segment Routing deeply – it is increasingly prominent in recent lab versions
- Develop a personal troubleshooting methodology for each protocol
- Key resources: Cisco CCIE Enterprise Infrastructure Study Guide, INE CCIE workbooks, Cisco Live sessions

### Estimated Timeline Summary

| Stage | Duration | Key Milestone |
|-------|----------|---------------|
| CCNA 200-301 | 3–6 months | Pass 200-301 |
| CCNP ENCOR 350-401 | 6–9 months | Pass 350-401 |
| CCNP Concentration | 3–6 months | Pass concentration exam |
| CCIE Qualifying (same as ENCOR) | Already done | Written exam cleared |
| CCIE Lab Prep | 12–24 months | Pass 8-hour lab exam |
| **Total (aggressive)** | **~2.5–3 years** | **CCIE certified** |
| **Total (part-time)** | **~4–6 years** | **CCIE certified** |

---

## Key Technologies Reference by Certification Level

| Technology | CCNA | CCNP | CCIE | Linux Feasibility |
|------------|------|------|------|-------------------|
| Static Routing | ✅ Deep | ✅ Advanced | ✅ Expert | ✅ (iproute2) |
| RIPv2 | ✅ Basic | ❌ Legacy | ❌ Legacy | ✅ (FRR/BIRD) |
| OSPF | ✅ Single-area | ✅ Multi-area | ✅ Full depth + TE | ✅ (FRR; SR-TE ✅, RSVP-TE ❌) |
| EIGRP | ❌ | ✅ Full | ✅ Expert + OTP | ⚠️ (FRR core ✅; OTP/Wide-metrics ❌) |
| BGP | ❌ | ✅ Foundation | ✅ Full depth | ✅ (FRR/BIRD) |
| MPLS | ❌ | ✅ Intro | ✅ Expert | ✅ (kernel + FRR; RSVP-TE ❌) |
| DMVPN | ❌ | ✅ Full | ✅ + IPsec | ⚠️ (opennhrp + StrongSwan) |
| SD-WAN | ✅ Intro | ✅ Full (concentration) | ✅ Design | ❌ (Cisco vManage) / ⚠️ open alts |
| Segment Routing | ❌ | ❌ | ✅ SR-MPLS + SRv6 | ✅ (Linux SRv6 native; FRR SR-MPLS) |
| EVPN/VXLAN | ❌ | ✅ Intro | ✅ Full | ✅ (FRR EVPN + Linux VXLAN) |
| Multicast | ❌ | ✅ PIM-SM | ✅ All PIM modes | ✅ (FRR pimd; PIM-DM/Bidir ⚠️) |
| QoS | ✅ Concepts | ✅ MQC | ✅ H-QoS + TE | ✅ (tc – different syntax) |
| Automation | ✅ Intro | ✅ Intermediate | ✅ Full stack | ✅ (Ansible, Python, NETCONF, gNMI) |
| BFD | ❌ | ✅ Concepts | ✅ Full integration | ✅ (FRR bfdd) |
| HSRP/GLBP | ✅ HSRP | ✅ All | ✅ All | ❌ Cisco-proprietary (use VRRP via keepalived) |
| VRRP | – | ✅ | ✅ | ✅ (keepalived, FRR vrrpd) |
| VRF | – | ✅ | ✅ | ✅ (Linux native VRF) |
| IPsec VPN | – | ✅ | ✅ | ✅ (StrongSwan, Libreswan) |
| RPKI | – | ⚠️ | ✅ | ✅ (FRR + rtrlib) |
| NetFlow/IPFIX | – | ✅ | ✅ | ✅ (softflowd, pmacct) |
| NETCONF/YANG | ✅ Intro | ✅ | ✅ | ✅ (netopeer2, sysrepo) |

---

*This curriculum represents the Cisco routing learning path as of 2025–2026. Exam blueprints are subject to change; always verify current objectives at [cisco.com/go/certifications](https://www.cisco.com/go/certifications).*

*Linux feasibility annotations reflect open-source tooling available on Debian/Ubuntu as of 2026: FRRouting, BIRD, iproute2, tc, nftables, StrongSwan, keepalived, hostapd, Open vSwitch, opennhrp, sysrepo/netopeer2, and the Linux kernel's native MPLS/SRv6/VXLAN/VRF dataplanes.*
