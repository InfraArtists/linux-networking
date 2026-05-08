# Lab 31 — 802.1X Port-Based Authentication with hostapd + FreeRADIUS

## Why this lab matters

**802.1X** is the standard for **Network Access Control (NAC)** — when a client plugs into a wired switch port or associates with a Wi-Fi SSID, the switch/AP refuses to forward any traffic until the client authenticates against a backend server (usually RADIUS). This is how enterprise networks ensure only authorized devices and users get on the network.

Linux can play **all three roles**:
- **Authenticator** (the gatekeeper) — `hostapd` for Wi-Fi, kernel + `hostapd_cli` for wired
- **Authentication Server** — `FreeRADIUS`
- **Supplicant** (the client) — `wpa_supplicant`

By the end of this lab, you will:
- Stand up a FreeRADIUS server with EAP-PEAP/MSCHAPv2 (username/password) and EAP-TLS (client certificates)
- Configure `hostapd` as a Wi-Fi authenticator
- Configure `wpa_supplicant` as a client
- Persist everything

---

## Architecture

```
                        ┌────────────────────┐
                        │  RADIUS server     │
                        │  FreeRADIUS        │
                        │  192.168.50.20     │
                        └──────────┬─────────┘
                                   │
                          UDP/1812 (Auth)
                          UDP/1813 (Acct)
                                   │
                        ┌──────────┴─────────┐
                        │  Authenticator     │
                        │  hostapd (Wi-Fi)   │
                        │  192.168.50.10     │
                        └──────────┬─────────┘
                                   │
                          802.1X EAPOL
                                   │
                        ┌──────────┴─────────┐
                        │  Supplicant        │
                        │  laptop / phone    │
                        │  wpa_supplicant    │
                        └────────────────────┘
```

---

## Step 1 — Install FreeRADIUS

```bash
sudo apt update
sudo apt install -y freeradius freeradius-utils

# Default config is in /etc/freeradius/3.0/
ls /etc/freeradius/3.0/

sudo systemctl enable freeradius
```

> **Persistence note:** `freeradius.service` reads `/etc/freeradius/3.0/radiusd.conf`, which `$INCLUDE`s `clients.conf`, `mods-enabled/eap`, `users` (or modern `authorize` policy), and more.

---

## Step 2 — Configure FreeRADIUS clients (the NAS / authenticators)

`/etc/freeradius/3.0/clients.conf` — add the hostapd authenticator:

```
client hostapd-AP1 {
    ipaddr      = 192.168.50.10
    secret      = ChangeMeRadiusSecret             # shared secret between RADIUS and authenticator
    nas_type    = other
    require_message_authenticator = yes            # mitigation for BlastRADIUS (CVE-2024-3596)
}

client lan-switch-1 {
    ipaddr      = 192.168.50.0/24                  # accept any switch on this subnet
    secret      = AnotherSecret
    require_message_authenticator = yes
}
```

---

## Step 3 — Configure user accounts (PEAP / MSCHAPv2)

For username/password auth, the simplest store is the `users` file:

`/etc/freeradius/3.0/mods-config/files/authorize`:

```
# Username  Cleartext-Password := "password"
alice  Cleartext-Password := "AlicePass1234"
bob    Cleartext-Password := "BobPass1234"
```

Two important caveats:
1. PEAP-MSCHAPv2 needs the password in **cleartext** in the RADIUS DB — that's a protocol limitation.
2. For production use **EAP-TLS** (Step 6) — no passwords involved.

---

## Step 4 — Enable EAP methods

`/etc/freeradius/3.0/mods-enabled/eap` is the master EAP config. Defaults are reasonable; the key options:

```
eap {
    default_eap_type = peap                        # default for clients that don't specify

    peap {
        default_eap_type = mschapv2
        copy_request_to_tunnel = yes
        use_tunneled_reply = yes
    }

    tls-config tls-common {
        private_key_file = /etc/freeradius/3.0/certs/server.key
        certificate_file = /etc/freeradius/3.0/certs/server.pem
        ca_file          = /etc/freeradius/3.0/certs/ca.pem
        # ... other defaults are fine
    }

    mschapv2 {
        # defaults OK
    }
}
```

Generate certs (FreeRADIUS ships a script):

```bash
cd /etc/freeradius/3.0/certs
sudo make
```

This creates `ca.pem`, `server.pem`, and `server.key`. Use these in `tls-config`.

---

## Step 5 — Test FreeRADIUS

```bash
# Stop the systemd service so we can run in debug mode
sudo systemctl stop freeradius

# Run in foreground with verbose logging
sudo freeradius -X
# (lots of output — wait for "Ready to process requests")

# In ANOTHER terminal, simulate an Access-Request
echo "User-Name=alice, User-Password=AlicePass1234" | \
    radclient -x localhost auth ChangeMeRadiusSecret
```

Expected: `Received Access-Accept`. If you see `Access-Reject`, the verbose output of `-X` will explain why.

When happy:
```bash
# Stop debug, restart as service
sudo systemctl start freeradius
```

---

## Step 6 — EAP-TLS (certificate-based, the production way)

For real NAC — every client gets an X.509 certificate, no passwords. The CA you generated in Step 4 will sign client certs:

```bash
cd /etc/freeradius/3.0/certs

# Edit client.cnf (set CN = the username, e.g., "alice")
sudo nano client.cnf
sudo make client.pem

# Outputs alice's:
#   client.key  (private key)
#   client.pem  (signed cert)
#   client.p12  (PKCS#12 bundle for Windows/macOS clients)
```

Distribute `ca.pem` (server's CA) and `client.p12` to the client's wallet/keystore.

The supplicant config below covers both PEAP and EAP-TLS variants.

---

## Step 7 — Set up hostapd as a Wi-Fi authenticator

```bash
sudo apt install -y hostapd
```

`/etc/hostapd/hostapd.conf` — minimal Wi-Fi + 802.1X:

```ini
# /etc/hostapd/hostapd.conf
interface=wlan0                                # your AP's wireless NIC
driver=nl80211
ssid=LabCorp                                   # network name
hw_mode=g                                       # 2.4 GHz; 'a' for 5 GHz
channel=6
country_code=US

# WPA2-Enterprise (802.1X)
auth_algs=1
wpa=2                                          # WPA2 only
wpa_key_mgmt=WPA-EAP                           # 802.1X (NOT WPA-PSK)
wpa_pairwise=CCMP
rsn_pairwise=CCMP
ieee8021x=1

# Talk to FreeRADIUS
nas_identifier=hostapd-AP1
auth_server_addr=192.168.50.20
auth_server_port=1812
auth_server_shared_secret=ChangeMeRadiusSecret
acct_server_addr=192.168.50.20
acct_server_port=1813
acct_server_shared_secret=ChangeMeRadiusSecret
```

Enable systemd unit:

```bash
# /etc/default/hostapd — point to the config
sudo sed -i 's|^#DAEMON_CONF=.*|DAEMON_CONF="/etc/hostapd/hostapd.conf"|' /etc/default/hostapd

sudo systemctl unmask hostapd
sudo systemctl enable --now hostapd
sudo systemctl status hostapd --no-pager
```

Now any client connecting to "LabCorp" will be challenged via 802.1X.

---

## Step 8 — Wired 802.1X with hostapd

For wired ports, use `hostapd` in **wired mode**. Create `/etc/hostapd/hostapd-wired.conf`:

```ini
interface=eth1                                 # the wired port being authenticated
driver=wired
logger_stdout=-1
logger_stdout_level=2

ieee8021x=1
eapol_version=2
nas_identifier=hostapd-WIRED
own_ip_addr=192.168.50.10

# RADIUS
auth_server_addr=192.168.50.20
auth_server_port=1812
auth_server_shared_secret=ChangeMeRadiusSecret
```

Add a second systemd unit `/etc/systemd/system/hostapd-wired.service`:

```ini
[Unit]
Description=hostapd (wired 802.1X)
After=network.target

[Service]
ExecStart=/usr/sbin/hostapd /etc/hostapd/hostapd-wired.conf
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now hostapd-wired
```

---

## Step 9 — Configure the supplicant (client)

### PEAP/MSCHAPv2 (username/password)

`/etc/wpa_supplicant/wpa_supplicant.conf` on the client:

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="LabCorp"
    key_mgmt=WPA-EAP
    eap=PEAP
    identity="alice"
    password="AlicePass1234"
    phase2="auth=MSCHAPV2"
    ca_cert="/etc/wpa_supplicant/ca.pem"        # the FreeRADIUS CA cert
}
```

### EAP-TLS (client certificate)

```
network={
    ssid="LabCorp"
    key_mgmt=WPA-EAP
    eap=TLS
    identity="alice"
    ca_cert="/etc/wpa_supplicant/ca.pem"
    client_cert="/etc/wpa_supplicant/alice.pem"
    private_key="/etc/wpa_supplicant/alice.key"
    private_key_passwd="<key passphrase>"
}
```

Start it:

```bash
sudo wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
sudo dhclient wlan0
```

For persistence, integrate with NetworkManager or systemd-networkd's `wpa_supplicant@wlan0.service`.

---

## Step 10 — Watch authentication happen

**On FreeRADIUS:**

```bash
sudo journalctl -u freeradius -f
```

A successful PEAP exchange:
```
(0) Received Access-Request Id 23 ...
(0)   User-Name = "alice"
...
(0)   eap: Identity Found ...
(0)   peap: Authenticated as "alice"
(0) Sent Access-Accept Id 23 to 192.168.50.10:1812
```

**On hostapd:**

```bash
sudo journalctl -u hostapd -f
```

You'll see EAPOL frames, RADIUS round-trip, and finally:
```
wlan0: AP-STA-CONNECTED aa:bb:cc:dd:ee:ff
```

**On the client:**

```bash
sudo wpa_cli -i wlan0 status
# Should show wpa_state=COMPLETED
```

---

## Step 11 — Dynamic VLAN assignment (advanced)

Have RADIUS dynamically place authenticated users into the right VLAN. Add to the user record:

```
alice  Cleartext-Password := "AlicePass1234"
       Tunnel-Type = VLAN,
       Tunnel-Medium-Type = IEEE-802,
       Tunnel-Private-Group-Id = "10"
```

The authenticator (Cisco switch / hostapd VLAN mode) reads `Tunnel-Private-Group-Id` and sticks the port into VLAN 10. Pair with [Lab 01 — VLANs](../01-vlans-8021q/README.md).

---

## Verification checklist

- [ ] `systemctl is-enabled freeradius hostapd` returns `enabled` for both
- [ ] `radclient` test from Step 5 returns Access-Accept
- [ ] hostapd logs show EAPOL exchanges
- [ ] FreeRADIUS logs show Access-Accept for valid users, Reject for invalid
- [ ] A real client (laptop/phone) successfully connects to the SSID
- [ ] After reboot, all services come back automatically
- [ ] (TLS) Revoking a client cert (CRL update) blocks that client

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Access-Reject every time | Wrong password OR wrong shared secret | Check `users` file AND `clients.conf` |
| `Reply-Message = "EAP message not present in request"` | Authenticator not configured for EAP | Set `wpa_key_mgmt=WPA-EAP` in hostapd |
| TLS handshake fails | Client doesn't trust the FreeRADIUS CA | Push `ca.pem` to client; correct path in supplicant config |
| `radclient` works, real client doesn't | EAP type mismatch | Check `default_eap_type` in `mods-enabled/eap` |
| "Maximum number of retransmissions reached" | UDP/1812 blocked between hostapd ↔ FreeRADIUS | Open the firewall |
| Auth succeeds but no IP | DHCP not running / VLAN tagging wrong | Check [Lab 12](../12-dhcp-kea/README.md) |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| FreeRADIUS | `systemctl enable freeradius` + `/etc/freeradius/3.0/` |
| hostapd (Wi-Fi) | `systemctl enable hostapd` + `/etc/hostapd/hostapd.conf` |
| hostapd (wired) | Custom systemd unit + `/etc/hostapd/hostapd-wired.conf` |
| Client supplicant | `wpa_supplicant@wlan0.service` (or NetworkManager) |
| Certs (TLS) | `/etc/freeradius/3.0/certs/` — auto-rotated via PKI policy |

---

## Security checklist

- [ ] All RADIUS shared secrets are random (≥20 chars)
- [ ] `require_message_authenticator = yes` on every client (BlastRADIUS mitigation)
- [ ] CRL distribution working for cert revocation
- [ ] PEAP outer identity set to `anonymous` on supplicants (privacy)
- [ ] FreeRADIUS exposed only to trusted authenticator IPs (firewall)
- [ ] Failed auth attempts rate-limited and logged
- [ ] (Wi-Fi) `wpa=2` minimum; consider WPA3-Enterprise where supported

---

## Next steps

- [Lab 30 — MACsec](../30-macsec/README.md) — combine 802.1X auth with MACsec encryption
- [Lab 12 — DHCP (Kea)](../12-dhcp-kea/README.md) — give post-auth clients IPs
- [Lab 01 — VLANs](../01-vlans-8021q/README.md) — combine with dynamic VLAN assignment
