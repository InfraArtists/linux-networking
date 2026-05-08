# Lab 17 — GRE Tunnels on Linux

## Why this lab matters

**GRE (Generic Routing Encapsulation, RFC 2784)** is a simple tunneling protocol: it wraps any Layer 3 protocol (IPv4, IPv6, multicast, MPLS, even non-IP) inside an IP header so it can travel across networks that wouldn't otherwise carry it. GRE is widely used as the transport under **DMVPN**, for **multicast over IPsec**, for stitching together routing domains, or simply to give two sites a shared private subnet.

GRE on its own provides **zero security** — packets are in the clear. Combine GRE with IPsec ([Lab 18](../18-ipsec-strongswan/README.md)) for confidentiality.

By the end of this lab, you will:
- Build a basic GRE tunnel between two Linux gateways
- Run a routing protocol (or static routes) over the tunnel
- Add IPv6-over-IPv4 (`gretap` and `ip6gre`) variants
- Make the tunnel **persistent** with systemd-networkd

---

## Architecture

We need **2 Linux gateways**, each with a public-side interface and a LAN-side interface.

### Topology

```
                   Internet (203.0.113.0/24)
       ┌─────────┐                         ┌─────────┐
       │  gw-A   │ eth0 ─────────── eth0   │  gw-B   │
       │         │                         │         │
       │ 203.0   │                         │ 203.0   │
       │ .113.1  │                         │ .113.2  │
       │         │                         │         │
       │ gre0:   │ ◄──── GRE tunnel ────► │ gre0:   │
       │ 10.99   │  (tunnel src/dst =      │ 10.99   │
       │ .99.1/30│   the eth0 IPs above)   │ .99.2/30│
       │         │                         │         │
       │ eth1    │                         │ eth1    │
       │ LAN-A   │                         │ LAN-B   │
       │ 10.10.0 │                         │ 10.20.0 │
       │ .1/24   │                         │ .1/24   │
       └─────────┘                         └─────────┘
            │                                   │
         host-A                              host-B
       10.10.0.50                          10.20.0.50
```

### IP plan

| Element | IP |
|---------|-----|
| gw-A WAN (eth0) | 203.0.113.1/24 |
| gw-A LAN (eth1) | 10.10.0.1/24 |
| gw-A tunnel (gre0) | 10.99.99.1/30 |
| gw-B WAN (eth0) | 203.0.113.2/24 |
| gw-B LAN (eth1) | 10.20.0.1/24 |
| gw-B tunnel (gre0) | 10.99.99.2/30 |

---

## Step 1 — Verify the GRE kernel module

```bash
# IPv4 GRE
sudo modprobe ip_gre
lsmod | grep ip_gre

# Persist on boot
echo "ip_gre" | sudo tee /etc/modules-load.d/gre.conf
```

---

## Step 2 — Create the GRE tunnel manually (for understanding)

**On gw-A:**

```bash
# Create the tunnel device
sudo ip tunnel add gre0 mode gre \
    local 203.0.113.1 \
    remote 203.0.113.2 \
    ttl 64
#   mode gre   -> GRE encapsulation (other modes: gretap, ipip, sit, ip6gre)
#   local      -> our public IP (the outer header source)
#   remote     -> peer's public IP (the outer header destination)
#   ttl        -> outer-header TTL (64 is a sane default; "inherit" copies inner TTL)

# Bring it up
sudo ip link set gre0 up

# Assign a tunnel-internal IP
sudo ip addr add 10.99.99.1/30 dev gre0

# Tell the kernel that LAN-B reaches via the tunnel
sudo ip route add 10.20.0.0/24 via 10.99.99.2
```

**On gw-B:** mirror image:

```bash
sudo ip tunnel add gre0 mode gre local 203.0.113.2 remote 203.0.113.1 ttl 64
sudo ip link set gre0 up
sudo ip addr add 10.99.99.2/30 dev gre0
sudo ip route add 10.10.0.0/24 via 10.99.99.1
```

---

## Step 3 — Enable IP forwarding on both gateways

```bash
sudo tee /etc/sysctl.d/99-router.conf > /dev/null <<EOF
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF
sudo sysctl --system
```

---

## Step 4 — Test connectivity

```bash
# From gw-A
ping -c 3 10.99.99.2                                     # tunnel endpoint
ping -c 3 10.20.0.1                                      # LAN-B gateway IP

# Watch encapsulated traffic on the WAN interface
sudo tcpdump -i eth0 -n proto gre

# You'll see frames like:
#   IP 203.0.113.1 > 203.0.113.2: GREv0, length 88: IP 10.99.99.1 > 10.99.99.2: ...
```

End-to-end test from `host-A` to `host-B`:

```bash
# host-A's default GW must be 10.10.0.1; host-B's must be 10.20.0.1
ping -c 3 10.20.0.50                                     # crosses the tunnel
```

---

## Step 5 — Persistence with systemd-networkd

`/etc/systemd/network/10-gre0.netdev` on **gw-A**:

```ini
[NetDev]
Name=gre0
Kind=gre
MTUBytes=1476                      # 1500 - 24 (IP+GRE outer headers)

[Tunnel]
Local=203.0.113.1
Remote=203.0.113.2
TTL=64                              # outer TTL
Independent=yes                     # don't disappear if WAN interface flaps briefly
```

`/etc/systemd/network/10-gre0.network`:

```ini
[Match]
Name=gre0

[Network]
Address=10.99.99.1/30

[Route]
Destination=10.20.0.0/24
Gateway=10.99.99.2
```

Reload and verify:

```bash
sudo systemctl enable --now systemd-networkd
sudo networkctl reload
sudo networkctl status gre0
```

> **Persistence note:** systemd-networkd recreates the GRE tunnel on every boot from the `.netdev` file.

---

## Step 6 — Persistence with Netplan (alternative)

```yaml
# /etc/netplan/17-gre.yaml on gw-A
network:
  version: 2
  renderer: networkd
  tunnels:
    gre0:
      mode: gre
      local: 203.0.113.1
      remote: 203.0.113.2
      addresses: [10.99.99.1/30]
      mtu: 1476
      routes:
        - to: 10.20.0.0/24
          via: 10.99.99.2
```

Apply:

```bash
sudo chmod 600 /etc/netplan/17-gre.yaml
sudo netplan apply
```

---

## Step 7 — Run a routing protocol over the tunnel

Static routes don't scale. Instead, run OSPF on the tunnel for dynamic learning:

```
! In FRR vtysh on both sides
configure terminal
router ospf
 ospf router-id 10.99.99.1                              ! .2 on gw-B
 network 10.99.99.0/30 area 0
 network 10.10.0.0/24 area 0                            ! advertise local LAN
 passive-interface eth1                                 ! don't send Hellos out the LAN
exit
write memory
```

After ~30s, both sides learn each other's LAN automatically.

---

## Step 8 — Multicast over GRE (the "hidden superpower")

GRE carries multicast natively (IPsec by itself doesn't, which is why DMVPN uses GRE-over-IPsec).

```bash
# On both gw-A and gw-B, add multicast route into the tunnel
sudo ip mroute add 224.0.0.0/4 via 10.99.99.2 dev gre0

# Or run PIM in FRR (see Lab 25) — it uses the GRE interface as a normal router link
```

---

## Step 9 — IPv6 variants

### IPv6 over IPv4 (6in4 tunnel — `sit`)

```bash
sudo ip tunnel add tun6 mode sit local 203.0.113.1 remote 203.0.113.2
sudo ip addr add 2001:db8::1/64 dev tun6
sudo ip link set tun6 up
```

### IPv4-and-IPv6 over IPv4 (modern: `gre` carries both)

The `gre` device above already carries IPv6 if you assign IPv6 addresses to it — no second tunnel needed.

### IPv6 over IPv6 (`ip6gre`)

```bash
sudo modprobe ip6_gre
sudo ip -6 tunnel add mode ip6gre local 2001:db8::1 remote 2001:db8::2
```

---

## Step 10 — `gretap` — Layer 2 over GRE

`gre` carries IP packets. `gretap` carries entire **Ethernet frames**, useful for stretching a VLAN across sites:

```bash
sudo ip link add gretap0 type gretap local 203.0.113.1 remote 203.0.113.2
sudo ip link set gretap0 master br0                      # add to a bridge
sudo ip link set gretap0 up
```

Now a Layer-2 frame entering `br0` on gw-A pops out of `br0` on gw-B as if both sites were on the same switch.

---

## Step 11 — Encrypt GRE with IPsec (production setup)

GRE alone is unencrypted. A common combo is **GRE-over-IPsec**:
1. Build the GRE tunnel (this lab)
2. Build an IPsec transport-mode policy that protects all traffic between the two public IPs ([Lab 18](../18-ipsec-strongswan/README.md))

The kernel transparently encrypts the GRE-encapsulated packets before they hit the wire.

---

## Verification checklist

- [ ] `ip tunnel show` lists `gre0` with the right local/remote
- [ ] `ip addr show gre0` shows the tunnel IP
- [ ] Pinging the remote tunnel IP succeeds
- [ ] `tcpdump -i eth0 proto gre` shows encapsulated frames during a ping
- [ ] LAN-to-LAN ping works
- [ ] After reboot, the tunnel is automatically recreated

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Cannot allocate memory` on `ip tunnel add` | `ip_gre` module missing | `modprobe ip_gre` |
| Tunnel comes up but ping fails | LAN routes missing or default GW wrong on hosts | Check `ip route`, `traceroute` |
| Packets fragmented / pings >1500 fail | MTU too high | Set MTU to 1476 on `gre0`, lower if combined with IPsec |
| `tcpdump` shows GRE going out but no replies | Stateful firewall on a transit device | Whitelist IP protocol 47 |
| Tunnel works one direction only | Asymmetric public IP / NAT | Use `ipip` or wrap in IPsec / WireGuard |

---

## MTU cheat sheet

| Stack | Overhead | Inner-IP MTU |
|-------|----------|--------------|
| Plain GRE | 24 bytes | 1476 |
| GRE + IPsec ESP | ~56–88 bytes | 1412–1444 (start at 1400 to be safe) |
| GRE + IPsec NAT-T | ~64–96 bytes | 1400 |

Set `MTUBytes=` in the `.netdev` file or `mtu: ` in Netplan.

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| `ip_gre` module | `/etc/modules-load.d/gre.conf` |
| Tunnel device | `.netdev` (systemd-networkd) or Netplan `tunnels:` |
| Tunnel IP | `.network` (systemd-networkd) or Netplan |
| LAN-to-LAN routes | `[Route]` block or routing protocol |
| IP forwarding | `/etc/sysctl.d/99-router.conf` |

---

## Next steps

- [Lab 18 — IPsec with StrongSwan](../18-ipsec-strongswan/README.md) — encrypt the GRE tunnel
- [Lab 19 — WireGuard VPN](../19-wireguard/README.md) — modern alternative
- [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md) — run a dynamic protocol over the tunnel
- [Lab 25 — Multicast (PIM)](../25-multicast-pim/README.md) — multicast over GRE
