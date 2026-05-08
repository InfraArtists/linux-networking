# Lab 16 — SNMP with net-snmp

## Why this lab matters

**SNMP (Simple Network Management Protocol)** is the workhorse of network monitoring. Every router, switch, UPS, printer, and load balancer speaks SNMP. Even though modern protocols like **gNMI** are the future, SNMP will be everywhere for the next decade — your Linux routers must be able to **expose SNMP** (so a NMS like Zabbix/LibreNMS/Observium can monitor them) and **send traps** (for event-driven alerts).

The Linux implementation is **net-snmp**, with daemons `snmpd` (agent) and `snmptrapd` (trap receiver), plus a complete client toolkit (`snmpget`, `snmpwalk`, …).

By the end of this lab, you will:
- Run `snmpd` as an SNMP **agent** on a Linux router
- Configure SNMPv3 with auth + priv (the only safe version)
- Send custom **traps** from the router on link events
- Run a `snmptrapd` listener that catches traps
- Persist everything

---

## Architecture

```
   ┌───────────────┐                    ┌────────────────┐
   │   monitor     │                    │   linux-router │
   │ (Zabbix etc.) │ ── SNMP get ──────►│   snmpd        │
   │ 192.168.50.30 │                    │   192.168.50.10│
   │               │ ◄─── Trap ─────────│                │
   │               │                    └────────────────┘
   │  snmptrapd    │
   └───────────────┘
```

---

## SNMP versions in 30 seconds

| Version | Auth/Crypto | Use it? |
|---------|-------------|---------|
| **v1** | Plaintext community string | Never |
| **v2c** | Plaintext community string | Only on a totally isolated mgmt LAN |
| **v3** | User-based, HMAC + AES | **YES — always v3 in production** |

---

## Step 1 — Install net-snmp on the router

```bash
sudo apt update
sudo apt install -y snmpd snmp snmp-mibs-downloader

# Download standard MIBs (so OID names resolve)
sudo download-mibs                                    # one-time

# Allow MIB resolution for snmp tools
sudo sed -i 's/^mibs :/# mibs :/' /etc/snmp/snmp.conf
```

> **Persistence note:** `snmpd.service` reads `/etc/snmp/snmpd.conf` at boot.

---

## Step 2 — Configure snmpd with SNMPv3

Replace `/etc/snmp/snmpd.conf` with:

```conf
# /etc/snmp/snmpd.conf — net-snmp agent

# ─── Listening ───
agentaddress udp:161,udp6:[::]:161

# ─── System info (visible in walks) ───
sysName          linux-router-01
sysLocation      "Lab Rack A1"
sysContact       "ops@example.com"
sysObjectID      .1.3.6.1.4.1.8072.3.2.10               # net-snmp generic Linux

# ─── SNMPv3 USERS ───
# createUser <name> <authProto> <authPass> <privProto> <privPass>
# Done OFFLINE; must be added with snmpd stopped:
#    sudo systemctl stop snmpd
#    sudo net-snmp-create-v3-user -ro -A AuthPass1234 -X PrivPass1234 \
#        -a SHA-256 -x AES roUser
#    sudo net-snmp-create-v3-user -rw -A AuthPass1234 -X PrivPass1234 \
#        -a SHA-256 -x AES rwUser

# Once users are created, the agent ACL is read here:
rouser  roUser   priv                                    # read-only, with priv (auth+encrypt)
rwuser  rwUser   priv                                    # read-write (USE SPARINGLY)

# ─── Reject SNMPv1/v2c entirely ───
# (no rocommunity / rwcommunity lines = v1/v2c disabled)

# ─── EXTEND: expose your own metrics via shell scripts ───
# Useful for things SNMP doesn't natively know (custom app stats)
extend hostname /bin/hostname
extend uptime /usr/bin/uptime

# ─── DISK / FS monitoring ───
includeAllDisks 10%                                      # warn at 10% free
disk /
disk /var

# ─── PROCESS monitoring (alert if down) ───
proc sshd
proc cron

# ─── TRAP DESTINATIONS (where to SEND traps) ───
trap2sink 192.168.50.30:162 SNMPv3-COMM
informsink 192.168.50.30:162 SNMPv3-COMM

# Modern syntax (preferred):
trapsess -v 3 -e 0x80004fb805 -u trapUser -a SHA -A TrapPass1234 \
         -x AES -X TrapPriv1234 -l authPriv  192.168.50.30:162
```

### Add the SNMPv3 users

```bash
sudo systemctl stop snmpd

# Read-only user
sudo net-snmp-create-v3-user -ro -A 'AuthPass1234' -X 'PrivPass1234' \
    -a SHA-256 -x AES roUser

# Read-write user (caution!)
sudo net-snmp-create-v3-user -rw -A 'AuthPass1234' -X 'PrivPass1234' \
    -a SHA-256 -x AES rwUser

# Trap user
sudo net-snmp-create-v3-user -ro -A 'TrapPass1234' -X 'TrapPriv1234' \
    -a SHA -x AES trapUser

sudo systemctl start snmpd
sudo systemctl enable snmpd
```

> The `net-snmp-create-v3-user` script appends to `/var/lib/snmp/snmpd.conf` (NOT `/etc/snmp/snmpd.conf`). The agent reads both. **Never copy these credentials between hosts** — generate fresh on each.

---

## Step 3 — Verify

From any client (or the router itself):

```bash
# Walk the system tree
snmpwalk -v3 -u roUser -l authPriv \
    -a SHA-256 -A AuthPass1234 \
    -x AES -X PrivPass1234 \
    192.168.50.10 system

# Get one specific OID (sysUpTime)
snmpget -v3 -u roUser -l authPriv \
    -a SHA-256 -A AuthPass1234 \
    -x AES -X PrivPass1234 \
    192.168.50.10 SNMPv2-MIB::sysUpTime.0
```

Expected output:
```
SNMPv2-MIB::sysName.0 = STRING: linux-router-01
SNMPv2-MIB::sysLocation.0 = STRING: Lab Rack A1
SNMPv2-MIB::sysContact.0 = STRING: ops@example.com
...
```

Common useful walks:

```bash
# All interfaces with status
snmpwalk -v3 -u roUser -l authPriv -a SHA-256 -A AuthPass1234 -x AES -X PrivPass1234 \
    192.168.50.10 IF-MIB::ifTable

# CPU load / memory
snmpwalk ... 192.168.50.10 UCD-SNMP-MIB::laTable
snmpwalk ... 192.168.50.10 UCD-SNMP-MIB::memTotalReal
```

---

## Step 4 — Open the firewall

```nft
# In the input chain — allow SNMP from the management LAN
udp dport 161 ip saddr 192.168.50.0/24 accept
udp dport 162 accept                                  # for incoming traps if YOU receive
```

```bash
sudo systemctl reload nftables
```

---

## Step 5 — Run a trap receiver (for testing)

On the **monitoring host** (192.168.50.30):

```bash
sudo apt install -y snmptrapd
```

`/etc/snmp/snmptrapd.conf`:

```conf
# Trust traps signed with the trapUser credentials
createUser -e 0x80004fb805 trapUser SHA TrapPass1234 AES TrapPriv1234

# What to do with received traps: log to file
authuser log,execute trapUser

# Log destination
outputOption -e
```

Append to `/etc/default/snmptrapd`:

```bash
SNMPDOPTS='-Lf /var/log/snmptrapd.log'
```

Enable + start:

```bash
sudo systemctl enable --now snmptrapd
sudo tail -f /var/log/snmptrapd.log
```

---

## Step 6 — Send a test trap from the router

```bash
# Send a test SNMPv3 trap from the router host
snmptrap -v3 -u trapUser -l authPriv \
    -a SHA -A TrapPass1234 -x AES -X TrapPriv1234 \
    192.168.50.30 '' .1.3.6.1.4.1.8072.2.3.0.1 \
    .1.3.6.1.4.1.8072.2.3.2.1 i 12345
```

Watch `/var/log/snmptrapd.log` on the receiver — the trap should appear within a second.

---

## Step 7 — Common interface counters worth monitoring

| OID | Name | Meaning |
|-----|------|---------|
| `1.3.6.1.2.1.2.2.1.10` | `ifInOctets` | Bytes received (32-bit; use `ifHC*` for 64-bit) |
| `1.3.6.1.2.1.2.2.1.16` | `ifOutOctets` | Bytes sent |
| `1.3.6.1.2.1.2.2.1.14` | `ifInErrors` | Receive errors |
| `1.3.6.1.2.1.2.2.1.20` | `ifOutErrors` | Transmit errors |
| `1.3.6.1.2.1.2.2.1.7` | `ifAdminStatus` | up(1)/down(2) |
| `1.3.6.1.2.1.2.2.1.8` | `ifOperStatus` | actual link up(1)/down(2) |
| `1.3.6.1.2.1.31.1.1.1.6` | `ifHCInOctets` | 64-bit byte counter (modern) |
| `1.3.6.1.2.1.31.1.1.1.10` | `ifHCOutOctets` | 64-bit |

Most NMS tools auto-discover interfaces and graph these counters.

---

## Step 8 — Modern alternative: gNMI streaming telemetry

SNMP **polling** at 5-minute intervals can't compete with **streaming telemetry** (push every second over gRPC/gNMI). FRR exposes gNMI via the `frr-gnmi` package. See [Lab 32](../32-network-automation/README.md) for the gnmic client.

For now, run SNMP **and** gNMI side-by-side: SNMP for compatibility with legacy NMS, gNMI for new dashboards.

---

## Verification checklist

- [ ] `systemctl is-enabled snmpd` returns `enabled`
- [ ] `snmpwalk -v3 ...` returns sysName, sysLocation, etc.
- [ ] No `rocommunity`/`rwcommunity` lines in `snmpd.conf` (v1/v2c disabled)
- [ ] A test trap appears on the receiver
- [ ] After reboot, snmpd re-binds to UDP/161 automatically
- [ ] `snmpd` is **not** exposed to the internet (verify with `ss -ulnp`)

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Timeout: No Response from <host>` | Firewall / wrong port | `nft list ruleset \| grep 161`; `ss -ulnp \| grep 161` |
| `Authorization failure` | Wrong v3 user/pass | Re-create with `net-snmp-create-v3-user` |
| Walk returns OIDs as numbers, not names | MIBs not installed | `sudo download-mibs` and remove the `mibs :` comment |
| Counter wraps every few minutes | Using 32-bit `ifInOctets` on a >100Mbps link | Use 64-bit `ifHCInOctets` |
| Traps not received | Receiver firewall blocks UDP/162 | Open it; check `snmptrapd.log` for auth errors |
| `snmptrap` exits 0 but nothing arrives | Engine ID mismatch | Specify `-e 0x...` in BOTH sender and receiver `createUser` |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| `snmpd` daemon | `systemctl enable snmpd` |
| Static config | `/etc/snmp/snmpd.conf` |
| User credentials | `/var/lib/snmp/snmpd.conf` (auto-managed) |
| Trap config | `/etc/snmp/snmptrapd.conf` |
| Trap log | `/var/log/snmptrapd.log` (with logrotate) |

---

## Security checklist

- [ ] **No SNMPv1 / SNMPv2c** in production (`rocommunity` lines deleted)
- [ ] SNMPv3 mode is `authPriv` (auth + encrypt), not `authNoPriv` or `noAuthNoPriv`
- [ ] Hashing is **SHA-256** (not MD5/SHA-1)
- [ ] Encryption is **AES** (not DES)
- [ ] Read-write users are kept to a minimum and use long passphrases
- [ ] SNMP port is firewalled to the management network only

---

## Next steps

- [Lab 15 — Syslog](../15-syslog-rsyslog/README.md) — pair metrics with logs
- [Lab 32 — Network Automation](../32-network-automation/README.md) — replace SNMP polls with gNMI streaming
- [Lab 14 — NTP (chrony)](../14-ntp-chrony/README.md) — accurate timestamps for SNMP traps and logs
