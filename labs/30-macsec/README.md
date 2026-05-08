# Lab 30 — MACsec (IEEE 802.1AE) Layer-2 Encryption

## Why this lab matters

VPNs encrypt traffic **across** untrusted networks (internet). But what about traffic **inside** your DC, between two switches in different rooms, or between a server and the top-of-rack switch? Anyone with physical access to a fiber jumper can tap it. **MACsec (IEEE 802.1AE)** encrypts every Ethernet frame at layer 2, on a per-link basis, in hardware where possible. It's mandated by many compliance frameworks (PCI, HIPAA, government) for sensitive data centers.

Linux supports MACsec **natively in the kernel** — no userspace daemon required for static keys. For automatic key management you add **MKA (MACsec Key Agreement)** via the `wpa_supplicant` userspace daemon.

By the end of this lab, you will:
- Configure static-key MACsec between two Linux hosts
- Configure MKA-managed MACsec for production-style automatic rekeying
- Persist everything

---

## Architecture

Two Linux hosts directly connected (or through a switch that doesn't break L2). MACsec encrypts every frame on the link.

```
   ┌──────────────┐                                ┌──────────────┐
   │   host-A     │                                │   host-B     │
   │              │                                │              │
   │ eth0  (real) │ ◄══════ MACsec encrypted ════► │ eth0 (real)  │
   │              │      every frame on the wire   │              │
   │ macsec0      │                                │ macsec0      │
   │ 10.99.99.1   │ ◄──── plain L3 traffic ─────► │ 10.99.99.2   │
   └──────────────┘                                └──────────────┘
```

**Key insight:** MACsec creates a virtual interface (`macsec0`) on top of the real one (`eth0`). Anything sent on `macsec0` is encrypted before going out `eth0`.

---

## Step 1 — Verify kernel support

```bash
# MACsec should be a built-in kernel module
sudo modprobe macsec
lsmod | grep macsec

# Persist
echo "macsec" | sudo tee /etc/modules-load.d/macsec.conf
```

The `iproute2` userspace tools must be recent (Ubuntu 22.04+ ships fine).

---

## Step 2 — Static-key MACsec (the simplest model)

Static keys are fine for lab and small/static deployments — you set the same key on both sides and never rotate. Production should use MKA (Step 3).

### Generate a key

```bash
# 16-byte (128-bit) key, hex-encoded — must be IDENTICAL on both ends
openssl rand -hex 16

# Example output: 54a9d18e2b3c4d5f6a7b8c9d0e1f2a3b
```

Use the same value on both hosts; the rest of these commands assume key = `54a9d18e2b3c4d5f6a7b8c9d0e1f2a3b`.

### On host-A

```bash
# 1. Make sure the underlying NIC is up
sudo ip link set eth0 up

# 2. Create the MACsec virtual device on top of eth0
sudo ip link add link eth0 macsec0 type macsec encrypt on
#   encrypt on -> ensure all frames are confidential AND authenticated
#                 (without 'encrypt on' you'd only get integrity, not encryption)

# 3. Bring it up
sudo ip link set macsec0 up

# 4. Configure the OUTGOING (transmit) Secure Association
#    'sa 0' = key index 0; you can pre-load multiple SAs for rekey
sudo ip macsec add macsec0 tx sa 0 \
    pn 1 on \
    key 00 54a9d18e2b3c4d5f6a7b8c9d0e1f2a3b
#   pn 1     -> packet number starts at 1 (must be unique per key)
#   on       -> active/in-use
#   key 00   -> key identifier (KI), 8-byte hex; first byte chosen by us
#   <128-bit hex> -> the actual key material

# 5. Configure the INCOMING peer's transmit-key (so we can decrypt their frames)
#    Get host-B's MAC: ip -br link show eth0
sudo ip macsec add macsec0 rx port 1 address aa:bb:cc:dd:ee:bb
#   port 1                            -> peer's "Secure Channel" port number
#   address <peer-MAC>                -> peer's source MAC

sudo ip macsec add macsec0 rx port 1 address aa:bb:cc:dd:ee:bb sa 0 \
    pn 1 on \
    key 00 54a9d18e2b3c4d5f6a7b8c9d0e1f2a3b

# 6. Assign an IP for L3 connectivity testing
sudo ip addr add 10.99.99.1/30 dev macsec0
```

### On host-B (mirror)

Replace MACs and IPs:

```bash
sudo ip link set eth0 up
sudo ip link add link eth0 macsec0 type macsec encrypt on
sudo ip link set macsec0 up

# OUR transmit (B's MAC visible from A's perspective)
sudo ip macsec add macsec0 tx sa 0 pn 1 on key 00 54a9d18e2b3c4d5f6a7b8c9d0e1f2a3b

# Receiving from host-A: substitute A's MAC
sudo ip macsec add macsec0 rx port 1 address aa:bb:cc:dd:ee:aa
sudo ip macsec add macsec0 rx port 1 address aa:bb:cc:dd:ee:aa sa 0 pn 1 on \
    key 00 54a9d18e2b3c4d5f6a7b8c9d0e1f2a3b

sudo ip addr add 10.99.99.2/30 dev macsec0
```

---

## Step 3 — Test

```bash
# From host-A
ping -c 5 10.99.99.2                                     # plain L3 over macsec0
```

Verify the frames are encrypted on the wire:

```bash
# On host-A, capture on the REAL interface
sudo tcpdump -i eth0 -nn -e -X
```

You should see Ethertype `0x88e5` (MACsec) with the payload garbled — no readable IP/ICMP. Now do the same capture on `macsec0`:

```bash
sudo tcpdump -i macsec0 -nn icmp
```

Here the traffic is decrypted and plain.

---

## Step 4 — MKA (production setup)

For real deployments, manually setting and rotating keys is error-prone. **MKA** (MACsec Key Agreement, IEEE 802.1X-2010) automatically rotates keys every few minutes. We use **`wpa_supplicant`** in MKA mode.

### Install

```bash
sudo apt install -y wpasupplicant
```

### Generate a Connectivity Association Key (CAK)

```bash
# CAK = pre-shared 32-hex-char (128-bit) symmetric key, plus a CKN (key name)
CAK=$(openssl rand -hex 16)
CKN=$(openssl rand -hex 16)
echo "CAK=$CAK"
echo "CKN=$CKN"
```

The same CAK and CKN must be on both hosts.

### Config file

`/etc/wpa_supplicant/wpa_supplicant-eth0.conf` on **both hosts** (substitute your CAK/CKN):

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
eapol_version=3
ap_scan=0
fast_reauth=1

network={
    key_mgmt=NONE
    eapol_flags=0
    macsec_policy=1                                     # require MACsec
    macsec_integ_only=0                                  # 0 = encrypt+integrity; 1 = integrity only
    mka_cak=<paste CAK>
    mka_ckn=<paste CKN>
    mka_priority=128                                    # MKA election (lower = higher prio)
}
```

### systemd unit

```ini
# /etc/systemd/system/wpa_supplicant-macsec@.service
[Unit]
Description=WPA supplicant (MKA) on %I
After=network.target

[Service]
Type=simple
ExecStart=/usr/sbin/wpa_supplicant -i %I -D macsec_linux \
    -c /etc/wpa_supplicant/wpa_supplicant-%I.conf
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wpa_supplicant-macsec@eth0
```

After a few seconds, MKA negotiates a **SAK (Secure Association Key)** between the two hosts — derived from the CAK — and starts encrypting. From there, keys rotate automatically every ~10 minutes.

Verify:

```bash
# wpa_cli is the runtime control tool
sudo wpa_cli -i eth0 status
```

You should see MKA "MN/MI" exchanges and a stable session.

---

## Step 5 — Persistence (static-key version)

Static commands don't survive a reboot. Wrap them in a systemd unit `/etc/systemd/system/macsec.service`:

```ini
[Unit]
Description=Static-key MACsec on eth0
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/sbin/modprobe macsec
ExecStart=/sbin/ip link add link eth0 macsec0 type macsec encrypt on
ExecStart=/sbin/ip link set macsec0 up
ExecStart=/sbin/ip macsec add macsec0 tx sa 0 pn 1 on key 00 54a9d18e2b3c4d5f6a7b8c9d0e1f2a3b
ExecStart=/sbin/ip macsec add macsec0 rx port 1 address aa:bb:cc:dd:ee:bb
ExecStart=/sbin/ip macsec add macsec0 rx port 1 address aa:bb:cc:dd:ee:bb sa 0 pn 1 on key 00 54a9d18e2b3c4d5f6a7b8c9d0e1f2a3b
ExecStart=/sbin/ip addr add 10.99.99.1/30 dev macsec0
ExecStop=/sbin/ip link del macsec0

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable macsec
```

For MKA, just enable the wpa_supplicant unit (Step 4).

---

## Step 6 — Inspect MACsec state

```bash
# Show MACsec config and stats
sudo ip -s macsec show

# Sample output:
# 53: macsec0: protect on validate strict sci aabbccddeeaa0001
#   TXSC: aabbccddeeaa0001 on SA 0
#       0: PN 12345, state on, key 00...
#       stats: ...
#   RXSC: aabbccddeeebb0001, state on
#       0: PN 12340, state on, key 00...
```

Counters worth watching:
- `OutPktsEncrypted` / `InPktsOK` — the green path
- `InPktsBadTag`, `InPktsLate`, `InPktsInvalid` — anomalies (key mismatch, replay)

---

## Step 7 — Hardware offload (advanced)

If the NIC supports MACsec offload (Intel E810, NVIDIA ConnectX-7, …), the kernel transparently uses it. Verify:

```bash
sudo ethtool -k eth0 | grep -i macsec
# macsec-hw-offload: on/off [fixed]
```

Hardware offload doesn't change config — it's just faster (no per-packet CPU encryption).

---

## Verification checklist

- [ ] `lsmod | grep macsec` shows the module loaded
- [ ] `ip link show macsec0` shows the device UP
- [ ] `tcpdump -i eth0` shows ethertype `0x88e5` and unreadable payload
- [ ] `tcpdump -i macsec0` shows plain IP traffic
- [ ] Pings between the macsec0 IPs succeed
- [ ] After reboot, MACsec re-establishes automatically
- [ ] (MKA) `wpa_cli status` shows an active session
- [ ] (MKA) Keys rotate (`ip -s macsec show` PN counter steadily increases)

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `RTNETLINK answers: Operation not supported` | Kernel module missing | `modprobe macsec` (kernel 4.6+) |
| Frames go out, no ping reply | MAC of peer wrong in `rx address` | `ip -br link show eth0` on the other side; copy the MAC |
| `InPktsBadTag` increments | Key mismatch | Recheck `key 00 <hex>` on both ends — must be IDENTICAL |
| `InPktsLate` increments | PN replay window violated | Reset PN: `ip macsec set macsec0 tx sa 0 pn 1 on key 00 ...` |
| `wpa_supplicant` won't start MKA | `macsec_linux` driver not selected | Use `-D macsec_linux` flag |
| Throughput crashes | CPU-only encryption on a fast link | Check NIC offload with `ethtool -k`; upgrade NIC if needed |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| `macsec` kernel module | `/etc/modules-load.d/macsec.conf` |
| Static-key setup | `/etc/systemd/system/macsec.service` |
| MKA daemon | `wpa_supplicant-macsec@eth0.service` |
| MKA config | `/etc/wpa_supplicant/wpa_supplicant-eth0.conf` |

---

## Security checklist

- [ ] CAK is generated from `openssl rand -hex 16`, never hand-typed
- [ ] CAK is mode `600` and only root readable
- [ ] CAK is **rotated** when an admin leaves the team
- [ ] `macsec_integ_only=0` (full encryption, not integrity-only)
- [ ] PN reset procedure documented for incident response

---

## Next steps

- [Lab 31 — 802.1X / hostapd + RADIUS](../31-8021x-radius/README.md) — port-based auth pairs naturally with MACsec
- [Lab 18 — IPsec](../18-ipsec-strongswan/README.md) — IPsec is for L3, MACsec is for L2: many networks use both
- [Lab 02 — Linux Bridge & STP](../02-linux-bridge-stp/README.md) — MACsec also works between switches
