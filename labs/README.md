# Linux Networking Labs

**33 hands-on, persistent, beginner-friendly implementation guides** for every Linux-deployable topic in the [Cisco Routing Roadmap](../cisco_routing_roadmap.md).

Every lab includes:
- **Why this matters** — the conceptual hook
- **Architecture** — minimum nodes, topology diagram, IP plan
- **Step-by-step config** — copy-pasteable commands with comments
- **Persistence** — systemd, `/etc/`, Netplan, and firewall config that survives a reboot
- **Verification** — tests and diagnostic commands
- **Troubleshooting** — common gotchas and how to fix them

## Suggested learning order

| # | Lab | Status |
|---|-----|--------|
| 00 | [Containerlab Lab Setup](00-lab-setup-containerlab/README.md) | ✅ Available |
| 01 | [VLANs (802.1Q)](01-vlans-8021q/README.md) | ✅ Available |
| 02 | [Linux Bridge & STP](02-linux-bridge-stp/README.md) | ✅ Available |
| 03 | [Bonding / LACP](03-bonding-lacp/README.md) | ✅ Available |
| 04 | [Static Routing](04-static-routing/README.md) | ✅ Available |
| 05 | [nftables Firewall (ACLs)](05-nftables-firewall/README.md) | ✅ Available |
| 06 | [NAT / PAT with nftables](06-nat-pat/README.md) | ✅ Available |
| 07 | [VRF (Virtual Routing & Forwarding)](07-vrf/README.md) | ✅ Available |
| 08 | [RIPv2 with FRR](08-rip-frr/README.md) | ✅ Available |
| 09 | [OSPF with FRR](09-ospf-frr/README.md) | ✅ Available |
| 10 | [IS-IS with FRR](10-isis-frr/README.md) | ✅ Available |
| 11 | [BGP with FRR](11-bgp-frr/README.md) | ✅ Available |
| 12 | [DHCP server (Kea)](12-dhcp-kea/README.md) | ✅ Available |
| 13 | [DNS server (Unbound / BIND)](13-dns-unbound/README.md) | ✅ Available |
| 14 | [NTP (chrony)](14-ntp-chrony/README.md) | ✅ Available |
| 15 | [Syslog (rsyslog)](15-syslog-rsyslog/README.md) | ✅ Available |
| 16 | [SNMP (net-snmp)](16-snmp/README.md) | ✅ Available |
| 17 | [GRE Tunnel](17-gre-tunnel/README.md) | ✅ Available |
| 18 | [IPsec with StrongSwan](18-ipsec-strongswan/README.md) | ✅ Available |
| 19 | [WireGuard VPN](19-wireguard/README.md) | ✅ Available |
| 20 | [VXLAN](20-vxlan/README.md) | ✅ Available |
| 21 | [MPLS + LDP with FRR](21-mpls-ldp/README.md) | ✅ Available |
| 22 | [MPLS L3VPN](22-mpls-l3vpn/README.md) | ✅ Available |
| 23 | [SRv6 (Linux native)](23-srv6/README.md) | ✅ Available |
| 24 | [EVPN-VXLAN](24-evpn-vxlan/README.md) | ✅ Available |
| 25 | [Multicast (PIM) with FRR](25-multicast-pim/README.md) | ✅ Available |
| 26 | [VRRP with keepalived](26-vrrp-keepalived/README.md) | ✅ Available |
| 27 | [QoS with `tc`](27-qos-tc/README.md) | ✅ Available |
| 28 | [BFD](28-bfd/README.md) | ✅ Available |
| 29 | [RPKI route validation](29-rpki/README.md) | ✅ Available |
| 30 | [MACsec](30-macsec/README.md) | ✅ Available |
| 31 | [802.1X with hostapd + FreeRADIUS](31-8021x-radius/README.md) | ✅ Available |
| 32 | [Network Automation (Ansible + FRR)](32-network-automation/README.md) | ✅ Available |

## Lab platform

All labs assume **Debian 12 / Ubuntu 22.04+** with a recent kernel. The recommended way to run multi-node labs is [Containerlab](https://containerlab.dev) — see [Lab 00](00-lab-setup-containerlab/README.md).

## Companion documents

- [cisco_routing_roadmap.md](../cisco_routing_roadmap.md) — protocol-by-protocol learning path with Linux feasibility tags
- [cisco_routing_curriculum.md](../cisco_routing_curriculum.md) — same material indexed by Cisco certification level (CCNA/CCNP/CCIE)

## Conventions

- Code blocks marked with `# ` comments explain every flag
- IP plans live in markdown tables
- Persistence is **mandatory** — every lab makes config survive a reboot
- All commands assume `sudo` privileges (or equivalent)
