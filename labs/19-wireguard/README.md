# Lab 19 — WireGuard VPN (Site-to-Site and Road Warrior)

## Why this lab matters

**WireGuard** is a modern VPN protocol built into the Linux kernel since 5.6 (2020). Compared to IPsec and OpenVPN, it is dramatically simpler (~4,000 lines of code vs. tens of thousands), faster, more secure by default (modern crypto only — no algorithm negotiation), and easier to configure. There is no Cisco IOS support — this is a Linux-native, modern alternative to traditional IPsec VPNs.

By the end of this lab, you will:
- Build a **site-to-site** VPN tunnel between two Linux gateways
- Add a **road warrior** (laptop) configuration
- Understand WireGuard's key model and routing
- Run WireGuard as a **persistent systemd service** that survives reboots

---

## Architecture

We need **2 Linux servers** to act as the two sites' gateways. Optionally a third device (a laptop) for the road-warrior part.

### Topology

```
                       WireGuard tunnel
                    10.99.99.0/30 (UDP/51820)

   ┌──────────────────┐   ────────────────  ┌──────────────────┐
   │   gw-A           │                     │   gw-B           │
   │ public: 1.2.3.4  │ wg0: 10.99.99.1     │ public: 5.6.7.8  │
   │ LAN: 10.10.0.0/24│        │            │ LAN: 10.20.0.0/24│
   │                  │        │            │                  │
   │  ┌───┐           │   wg0: 10.99.99.2   │           ┌───┐  │
   │  │PC1│-----------│                     │-----------│PC2│  │
   │  └───┘           │                     │           └───┘  │
   └──────────────────┘                     └──────────────────┘
   site A LAN                                   site B LAN

   Goal: PC1 (10.10.0.50) can reach PC2 (10.20.0.50) over the encrypted tunnel.
```

### IP plan

| Element | IP | Purpose |
|---------|-----|---------|
| gw-A WAN | 1.2.3.4 (public) | Internet-facing |
| gw-A LAN | 10.10.0.1/24 | Site A LAN gateway |
| gw-A wg0 | 10.99.99.1/30 | Tunnel endpoint |
| gw-B WAN | 5.6.7.8 (public) | Internet-facing |
| gw-B LAN | 10.20.0.1/24 | Site B LAN gateway |
| gw-B wg0 | 10.99.99.2/30 | Tunnel endpoint |
| PC1 | 10.10.0.50 | Test host site A |
| PC2 | 10.20.0.50 | Test host site B |

(In a lab, "public IPs" can be any reachable addresses between the two gateways.)

---

## Step 1 — Install WireGuard (on both gateways)

```bash
# Modern Ubuntu/Debian: WireGuard is in the default repos
sudo apt update
sudo apt install -y wireguard wireguard-tools

# Verify the kernel module is available
sudo modprobe wireguard
lsmod | grep wireguard

# Check the userspace tools
wg --version
```

> **Persistence note:** Once you create a config file at `/etc/wireguard/wg0.conf` and `enable` the systemd unit, WireGuard auto-starts on every boot. There is no separate "daemon" — it's a kernel feature managed via `systemctl`.

---

## Step 2 — Generate keypairs

WireGuard uses **public-key cryptography**. Each peer has a private key (kept secret) and a public key (shared with the other side).

**On gw-A:**

```bash
# Create the key directory with strict permissions
sudo mkdir -p /etc/wireguard
sudo chmod 700 /etc/wireguard

# Generate private key, derive public key
cd /etc/wireguard
sudo sh -c 'wg genkey | tee privatekey | wg pubkey > publickey'
sudo chmod 600 privatekey                                # private key MUST be 0600

# Show the keys (you'll need both later)
sudo cat /etc/wireguard/privatekey
sudo cat /etc/wireguard/publickey
```

**On gw-B:** repeat the same commands.

You now have:
- gw-A: `A_PRIV` (kept on gw-A) and `A_PUB` (will be put in gw-B's config)
- gw-B: `B_PRIV` (kept on gw-B) and `B_PUB` (will be put in gw-A's config)

---

## Step 3 — Create the WireGuard config on gw-A

Edit `/etc/wireguard/wg0.conf`:

```ini
# /etc/wireguard/wg0.conf  on  gw-A

[Interface]
# Address of THIS side of the tunnel (the wg0 interface IP)
Address    = 10.99.99.1/30

# Listen port for incoming WireGuard packets (UDP)
ListenPort = 51820

# THIS gateway's PRIVATE key (paste from /etc/wireguard/privatekey)
PrivateKey = <PASTE A_PRIV HERE>

# Save dynamic peers (e.g. road warriors) automatically when changed
SaveConfig = false

# When the tunnel comes UP, do these (PostUp). Reverse on PostDown.
# We need IP forwarding and source NAT so site-A LAN traffic reaches site-B
PostUp   = sysctl -w net.ipv4.ip_forward=1
PostUp   = nft add table inet wgnat
PostUp   = nft add chain inet wgnat postrouting { type nat hook postrouting priority srcnat\; }
PostUp   = nft add rule  inet wgnat postrouting oifname "wg0" masquerade
PostDown = nft delete table inet wgnat 2>/dev/null

[Peer]
# gw-B's PUBLIC key (paste from gw-B's /etc/wireguard/publickey)
PublicKey  = <PASTE B_PUB HERE>

# Networks the peer is allowed to send AND that we route via the tunnel.
# This is the most important field — it doubles as routing table.
AllowedIPs = 10.99.99.2/32, 10.20.0.0/24

# Public IP:port to send packets to (for the initiator side)
Endpoint   = 5.6.7.8:51820

# Send a tiny keepalive every 25s — needed if a NAT box sits between peers
PersistentKeepalive = 25
```

Set strict permissions:

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
```

---

## Step 4 — Create the matching config on gw-B

`/etc/wireguard/wg0.conf` on **gw-B**:

```ini
[Interface]
Address    = 10.99.99.2/30
ListenPort = 51820
PrivateKey = <PASTE B_PRIV HERE>

PostUp   = sysctl -w net.ipv4.ip_forward=1
PostUp   = nft add table inet wgnat
PostUp   = nft add chain inet wgnat postrouting { type nat hook postrouting priority srcnat\; }
PostUp   = nft add rule  inet wgnat postrouting oifname "wg0" masquerade
PostDown = nft delete table inet wgnat 2>/dev/null

[Peer]
PublicKey  = <PASTE A_PUB HERE>
AllowedIPs = 10.99.99.1/32, 10.10.0.0/24
Endpoint   = 1.2.3.4:51820
PersistentKeepalive = 25
```

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
```

---

## Step 5 — Bring up the tunnel (manually first)

```bash
# Start wg0 from the config file
sudo wg-quick up wg0
#   wg-quick:
#   1. creates the wg0 interface
#   2. sets the keys & peer info from the config
#   3. assigns the IP
#   4. installs routes for AllowedIPs
#   5. runs PostUp commands

# Tear down with:
# sudo wg-quick down wg0
```

Verify:

```bash
# Show tunnel status (handshake, traffic counters)
sudo wg show

# Should show "latest handshake: X seconds ago" and traffic counters
```

Test connectivity over the tunnel:

```bash
# From gw-A
ping -c 3 10.99.99.2                                     # peer wg0
ping -c 3 10.20.0.1                                      # gw-B's LAN IP
```

---

## Step 6 — Persistence with systemd

`wireguard-tools` ships a systemd template unit `wg-quick@.service`. Enable it for `wg0`:

```bash
# Stop manual instance first
sudo wg-quick down wg0

# Enable for automatic start on every boot
sudo systemctl enable --now wg-quick@wg0
sudo systemctl status wg-quick@wg0 --no-pager
```

> **Persistence note:** `wg-quick@wg0.service` runs `wg-quick up wg0` on boot and `wg-quick down wg0` on shutdown. The interface, IPs, routes, and PostUp rules are all reapplied automatically.

---

## Step 7 — End-to-end LAN-to-LAN test

From PC1 (10.10.0.50) → PC2 (10.20.0.50):

```bash
# On PC1
ping -c 3 10.20.0.50

# On PC2 (verifying source IP)
sudo tcpdump -i any -n icmp                              # should see PC1 -> PC2 over wg0
```

---

## Step 8 — Add a road warrior (laptop)

A laptop joining from a coffee shop is conceptually identical to a site, but its public IP is unpredictable. Configure it as another `[Peer]` on gw-A.

**On the laptop (rw1):**

```bash
# Generate keys
mkdir -p ~/wg-rw
cd ~/wg-rw
wg genkey | tee privatekey | wg pubkey > publickey
chmod 600 privatekey
```

Create `/etc/wireguard/wg0.conf` on the laptop:

```ini
[Interface]
Address    = 10.99.99.10/24                              # different subnet for road warriors
PrivateKey = <PASTE RW1_PRIV HERE>
DNS        = 10.10.0.1                                   # use site-A internal DNS (optional)

[Peer]
PublicKey  = <PASTE A_PUB HERE>                          # gw-A is the hub
Endpoint   = 1.2.3.4:51820
AllowedIPs = 10.10.0.0/24, 10.99.99.0/24                 # what the laptop should send through tunnel
PersistentKeepalive = 25
```

**On gw-A**, add a new `[Peer]` block to `/etc/wireguard/wg0.conf`:

```ini
[Peer]
# Road warrior 1: laptop
PublicKey  = <PASTE RW1_PUB HERE>
AllowedIPs = 10.99.99.10/32                              # exactly one IP for this peer
```

Reload the config:

```bash
# On gw-A: gracefully reload without dropping the site-to-site tunnel
sudo wg syncconf wg0 <(wg-quick strip wg0)
```

On the laptop:

```bash
sudo wg-quick up wg0
sudo wg show                                             # check handshake
ping 10.10.0.50                                          # reach a site-A host
```

---

## Step 9 — Useful diagnostic commands

```bash
# Live status: handshakes, peer IPs, traffic
sudo wg show

# Compact: just see who's connected
sudo wg show wg0 dump

# Watch traffic on the tunnel
sudo tcpdump -i wg0 -n

# Watch UDP/51820 to see encrypted packets
sudo tcpdump -i eth0 -n udp port 51820

# Confirm a route uses the tunnel
ip route get 10.20.0.50
```

---

## Step 10 — Open the firewall (if needed)

If `nftables` blocks UDP/51820, add a rule:

```nft
# Add to your /etc/nftables.conf input chain:
udp dport 51820 accept                                   # incoming WireGuard
```

Reload: `sudo systemctl reload nftables`.

---

## Verification checklist

- [ ] `wg show` shows a recent handshake on both sides (within 2 minutes)
- [ ] `ping <peer wg0 IP>` succeeds from each gateway
- [ ] LAN-to-LAN ping (PC1 → PC2) succeeds
- [ ] After `sudo reboot`, `systemctl status wg-quick@wg0` shows `active`
- [ ] `tcpdump` on physical interface shows encrypted UDP/51820 traffic
- [ ] Adding/removing a road-warrior peer with `wg syncconf` doesn't disrupt the site tunnel

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| No handshake | Wrong public key on a peer | Re-paste pubkeys carefully |
| No handshake (firewall) | UDP/51820 blocked | Open in `nftables` and any cloud SG |
| Handshake works but ping fails | `AllowedIPs` doesn't include destination | Add the LAN subnet to `AllowedIPs` |
| Ping works but reply doesn't | Missing return route on the destination | Ensure remote LAN has a route via its gateway |
| Traffic works but stops after idle | NAT box dropped state | `PersistentKeepalive = 25` |
| Two laptops, both at 10.99.99.10 | Address collision | Each peer needs a unique IP in the wg subnet |
| `wg-quick: command not found` | `wireguard-tools` not installed | `sudo apt install wireguard-tools` |

---

## Security checklist

- [ ] Private keys are mode `600` and owned by root
- [ ] Each peer has a unique keypair (do **not** share)
- [ ] Public IP/port restricted by firewall to known sources where practical
- [ ] Use strong `[Interface] PrivateKey` only — never reuse keys across deployments
- [ ] Consider preshared keys (`PresharedKey =`) on `[Peer]` for quantum-resistant defense in depth

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| WireGuard kernel module | Auto-loaded on demand (Linux 5.6+) |
| Tunnel config | `/etc/wireguard/wg0.conf` |
| Auto-start on boot | `systemctl enable wg-quick@wg0` |
| IP forwarding | `PostUp` (or persistent `/etc/sysctl.d/`) |
| NAT rules | `PostUp` adds, `PostDown` removes |

---

## Next steps

- [Lab 18 — IPsec with StrongSwan](../18-ipsec-strongswan/README.md) — the traditional alternative
- [Lab 11 — BGP (FRR)](../11-bgp-frr/README.md) — run BGP over WireGuard for dynamic-routing site-to-site
- [Lab 26 — VRRP](../26-vrrp-keepalived/README.md) — HA pair of WireGuard concentrators
- [Lab 05 — nftables Firewall](../05-nftables-firewall/README.md) — restrict access to the WireGuard endpoint
