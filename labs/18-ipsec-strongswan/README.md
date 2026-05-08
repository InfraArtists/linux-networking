# Lab 18 — Site-to-Site IPsec VPN with StrongSwan

## Why this lab matters

**IPsec** is the standards-based, vendor-interoperable VPN protocol family used by every enterprise and almost every cloud provider for site-to-site VPNs. It provides authentication, integrity, and encryption at the IP layer. While [WireGuard](../19-wireguard/README.md) is simpler and faster, IPsec remains the universal lingua franca: if you need to connect a Linux site to AWS, Azure, GCP, a Cisco router, or a Fortinet firewall, you'll use IPsec.

**StrongSwan** is the most widely deployed open-source IPsec implementation on Linux. It's the userspace control plane (IKEv1/IKEv2 negotiation), while the actual encryption happens in the kernel via the **XFRM** subsystem.

By the end of this lab, you will:
- Build an **IKEv2 site-to-site** VPN between two Linux gateways
- Use **PSK** (pre-shared key) authentication
- Configure StrongSwan via the modern **swanctl** interface
- Make the tunnel **persistent and auto-reconnecting**

---

## Architecture

Two Linux gateways, each with a public IP and a LAN. We tunnel traffic between the two LANs.

### Topology

```
                 IKEv2 + ESP tunnel
                 over UDP/500 + UDP/4500 (NAT-T)

   ┌────────────────┐                            ┌────────────────┐
   │     gw-A       │  WAN  203.0.113.1 ─────── 203.0.113.2  WAN  │     gw-B       │
   │                │                            │                │
   │  LAN-A         │                            │       LAN-B    │
   │  10.10.0.0/24  │                            │ 10.20.0.0/24   │
   │  10.10.0.1     │                            │ 10.20.0.1      │
   └────────────────┘                            └────────────────┘
        │                                                  │
     host-A                                             host-B
   10.10.0.50                                         10.20.0.50
```

### IP plan

| Element | IP |
|---------|-----|
| gw-A WAN (eth0) | 203.0.113.1/24 |
| gw-A LAN (eth1) | 10.10.0.1/24 |
| gw-B WAN (eth0) | 203.0.113.2/24 |
| gw-B LAN (eth1) | 10.20.0.1/24 |
| Encrypted prefix (left) | 10.10.0.0/24 |
| Encrypted prefix (right) | 10.20.0.0/24 |

---

## Step 1 — Install StrongSwan

```bash
# StrongSwan + the modern swanctl/vici interface + cipher backends
sudo apt update
sudo apt install -y strongswan strongswan-swanctl libcharon-extra-plugins libstrongswan-extra-plugins

# Verify
ipsec --version                                          # legacy CLI (still useful)
sudo swanctl --version                                   # modern CLI
```

> **Persistence note:** The `strongswan` package installs `strongswan.service` (legacy stroke) AND `strongswan-starter.service`. On Debian 12 / Ubuntu 22.04, **you should use `strongswan.service` with the modern swanctl backend** (we'll wire it up in Step 4).

---

## Step 2 — Enable IP forwarding (if not already)

```bash
sudo tee /etc/sysctl.d/99-ipsec.conf > /dev/null <<EOF
net.ipv4.ip_forward = 1
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
EOF
sudo sysctl --system
```

---

## Step 3 — Create the swanctl configuration on gw-A

`/etc/swanctl/conf.d/` is the recommended location for individual connection files. Create `/etc/swanctl/conf.d/site-to-b.conf` on **gw-A**:

```
# /etc/swanctl/conf.d/site-to-b.conf
# IKEv2 site-to-site VPN gw-A <-> gw-B

connections {

    site-to-b {
        version = 2                              # IKEv2 (use IKEv1 only for legacy interop)

        # ─── Local (gw-A) ───
        local_addrs  = 203.0.113.1               # our public IP
        local {
            auth = psk                           # pre-shared key
            id   = gw-a                          # the IKE identity (anything; both sides agree)
        }

        # ─── Remote (gw-B) ───
        remote_addrs = 203.0.113.2
        remote {
            auth = psk
            id   = gw-b
        }

        # ─── Phase 1 (IKE_SA) proposals ───
        proposals = aes256gcm16-prfsha384-ecp384,aes256-sha384-modp2048

        # ─── Children (Phase 2 / IPsec SAs) ───
        children {
            site-to-b-tunnel {
                local_ts  = 10.10.0.0/24         # our LAN (Traffic Selector)
                remote_ts = 10.20.0.0/24         # peer's LAN
                start_action = trap              # set up on first matching packet
                                                  # (alternatives: 'start' = bring up immediately,
                                                  #                'none'  = wait for traffic)
                close_action = trap              # restart on tunnel down
                esp_proposals = aes256gcm16-ecp384,aes256-sha384-modp2048
                mode = tunnel                    # tunnel (default for site-to-site)
                rekey_time = 1h                  # rekey ESP every hour
            }
        }

        # ─── Sane defaults ───
        rekey_time = 8h                          # rekey IKE_SA every 8 hours
        dpd_delay  = 30                          # send Dead Peer Detection every 30s
    }
}

secrets {
    ike-gw-b {
        id-1 = gw-a                              # match local id from above
        id-2 = gw-b                              # match remote id
        secret = "ChangeMeToA32+CharRandomString!"   # the PSK — long and random
    }
}
```

> **Production tip:** Replace the PSK with a long random string: `openssl rand -base64 32`. Even better — switch from PSK to **certificate-based** auth in production.

---

## Step 4 — Mirror config on gw-B

`/etc/swanctl/conf.d/site-to-a.conf` on **gw-B**:

```
connections {
    site-to-a {
        version = 2
        local_addrs  = 203.0.113.2
        local {
            auth = psk
            id   = gw-b
        }
        remote_addrs = 203.0.113.1
        remote {
            auth = psk
            id   = gw-a
        }
        proposals = aes256gcm16-prfsha384-ecp384,aes256-sha384-modp2048

        children {
            site-to-a-tunnel {
                local_ts  = 10.20.0.0/24         # our LAN now
                remote_ts = 10.10.0.0/24
                start_action = trap
                close_action = trap
                esp_proposals = aes256gcm16-ecp384,aes256-sha384-modp2048
                mode = tunnel
                rekey_time = 1h
            }
        }
        rekey_time = 8h
        dpd_delay  = 30
    }
}

secrets {
    ike-gw-a {
        id-1 = gw-b
        id-2 = gw-a
        secret = "ChangeMeToA32+CharRandomString!"   # MUST match gw-A's PSK
    }
}
```

---

## Step 5 — Enable and load the configuration

```bash
# Make the StrongSwan systemd service start on boot (PERSISTENCE)
sudo systemctl enable --now strongswan

# Load all swanctl configs (re-run this every time you change a .conf file)
sudo swanctl --load-all

# Verify the connections and secrets are loaded
sudo swanctl --list-conns
sudo swanctl --list-secrets
```

---

## Step 6 — Bring up the tunnel

```bash
# On gw-A, manually initiate (or just send traffic to trigger the trap)
sudo swanctl --initiate --child site-to-b-tunnel

# Watch live status
sudo swanctl --list-sas
```

Expected output snippet (when up):
```
site-to-b: #1, ESTABLISHED, IKEv2, ...
  local  'gw-a' @ 203.0.113.1
  remote 'gw-b' @ 203.0.113.2
  ...
  site-to-b-tunnel: #2, reqid 1, INSTALLED, TUNNEL, ESP:AES_GCM_16-256
    installed 12s, rekeying in ...
    in   ...
    out  ...
    local  10.10.0.0/24
    remote 10.20.0.0/24
```

If you see `INSTALLED, TUNNEL`, you're good.

---

## Step 7 — Verify end-to-end

From **host-A** (10.10.0.50) to **host-B** (10.20.0.50):

```bash
# host-A: default GW = 10.10.0.1, host-B: default GW = 10.20.0.1
ping -c 5 10.20.0.50
```

Confirm the packets are encrypted on the wire — on **gw-A**:

```bash
# You should see ESP frames (proto 50), NOT plain ICMP
sudo tcpdump -i eth0 -n esp or udp port 4500
```

Look for `ESP(spi=0x..., seq=0x...)` packets between the two public IPs.

---

## Step 8 — Inspect XFRM (the kernel state)

The actual encryption is done by the kernel `xfrm` subsystem. StrongSwan installs **states** (SA keys) and **policies** (which traffic to encrypt).

```bash
# Show the IPsec policies
sudo ip xfrm policy

# Show the SAs (with current keys, replay counters, byte counts)
sudo ip xfrm state
```

`xfrm state` is the "what traffic carries which key" table. `xfrm policy` is the "which traffic should I match" table.

---

## Step 9 — Open the firewall

If `nftables` is in the way:

```nft
# In your filter input chain:
udp dport 500   accept                                   # IKE
udp dport 4500  accept                                   # IKE NAT-T
ip protocol esp accept                                   # ESP itself

# In the forward chain (LAN <-> remote LAN):
ip saddr 10.10.0.0/24 ip daddr 10.20.0.0/24 accept
ip saddr 10.20.0.0/24 ip daddr 10.10.0.0/24 accept
```

Reload nftables.

> **Important:** Do **not** SNAT/masquerade traffic that's destined for the remote tunnel network — IPsec needs to see the original source IPs to match the policy. Add an exemption:
>
> ```nft
> oifname "eth0" ip daddr 10.20.0.0/24 return    # skip masquerade for tunneled traffic
> oifname "eth0" masquerade
> ```

---

## Step 10 — Logging and debugging

```bash
# Live charon (IKE daemon) logs via journald
sudo journalctl -u strongswan -f

# More verbose: edit /etc/strongswan.d/charon-logging.conf and bump 'default' from 1 to 2
```

Useful debug snippets in `/etc/strongswan.d/charon-logging.conf`:

```
charon {
    filelog {
        /var/log/charon.log {
            time_format = %b %e %T
            ike_name = yes
            default = 1
            cfg = 2
            net = 2
            knl = 2
        }
    }
}
```

---

## Step 11 — Switching from PSK to certificates (production)

PSK is fine for two endpoints you control. For multi-site or vendor interop, use **X.509 certificates**.

Quick local CA with StrongSwan's pki tool:

```bash
# CA
sudo pki --gen --type rsa --size 4096 --outform pem > caKey.pem
sudo pki --self --in caKey.pem --type rsa --dn "CN=lab-ca" --ca --outform pem > caCert.pem

# gw-A cert
pki --gen --type rsa --size 2048 --outform pem > gw-a-key.pem
pki --pub --in gw-a-key.pem --type rsa | \
    pki --issue --cacert caCert.pem --cakey caKey.pem \
        --dn "CN=gw-a" --san gw-a --outform pem > gw-a-cert.pem
```

Then in the connection config replace `auth = psk` with `auth = pubkey` and reference the cert:

```
local {
    auth = pubkey
    certs = gw-a-cert.pem
    id = "CN=gw-a"
}
```

Drop certs into `/etc/swanctl/x509/` and CA certs into `/etc/swanctl/x509ca/`, then `swanctl --load-all`.

---

## Verification checklist

- [ ] `systemctl is-enabled strongswan` returns `enabled`
- [ ] `swanctl --list-conns` shows your connection
- [ ] `swanctl --list-sas` shows `ESTABLISHED` and `INSTALLED, TUNNEL`
- [ ] `tcpdump` shows ESP traffic during a ping
- [ ] Cross-LAN ping (host-A → host-B) succeeds
- [ ] After reboot, `systemctl status strongswan` is active and the tunnel re-establishes
- [ ] DPD: kill the peer, watch the local side detect peer-dead within ~30s

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `INSTALLING` then "no proposal chosen" | Mismatched proposals (algos) | Make `proposals` and `esp_proposals` match on both sides |
| `INVALID_ID_INFORMATION` | `id` mismatch between `local`/`remote` and `secrets` | Match exactly on both sides |
| ESP allowed but no traffic flows | Asymmetric routing / SNAT applied to tunneled traffic | Add SNAT exemption (Step 9) |
| Tunnel up, ping fails | Forwarding disabled, or no LAN route | Check `sysctl net.ipv4.ip_forward` and routes |
| Random reconnects every minute | Aggressive DPD | `dpd_delay = 30` is fine; lower only if needed |
| MTU/fragmentation issues | ESP overhead reduces MTU | Set MSS clamp: `nft add rule ... tcp flags syn tcp option maxseg size set 1360` |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| StrongSwan service | `systemctl enable strongswan` |
| Connection config | `/etc/swanctl/conf.d/*.conf` (auto-loaded on `swanctl --load-all`) |
| Auto-load on boot | `strongswan.service` runs `swanctl --load-all` automatically |
| IP forwarding | `/etc/sysctl.d/99-ipsec.conf` |
| Firewall | `/etc/nftables.conf` |

---

## When to use IPsec vs. WireGuard

| Choose IPsec when... | Choose WireGuard when... |
|----------------------|--------------------------|
| Connecting to non-Linux gear (Cisco, AWS, Azure VPN gateway) | Linux-to-Linux only |
| You need cert-based auth at scale (PKI integration) | A pre-shared keypair is fine |
| Compliance demands FIPS-140 algorithms | You want simplicity and modern crypto |
| You need full IKEv2 features (EAP, MOBIKE) | You want sub-millisecond setup |

---

## Next steps

- [Lab 17 — GRE Tunnel](../17-gre-tunnel/README.md) — combine GRE + IPsec for multicast support
- [Lab 19 — WireGuard](../19-wireguard/README.md) — the modern alternative
- [Lab 26 — VRRP](../26-vrrp-keepalived/README.md) — HA pair of IPsec gateways
