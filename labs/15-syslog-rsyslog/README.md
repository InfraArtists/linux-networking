# Lab 15 — Centralized Syslog with rsyslog

## Why this lab matters

Logs are how you debug incidents, prove compliance, and find security events. Logs spread across 50 servers are useless — you need them **shipped to a central server**, indexed, and searchable. **Syslog** (RFC 5424) is the universal standard for log transport, and **rsyslog** is the workhorse implementation that ships on every Debian/Ubuntu system. It can both **send** and **receive** logs over UDP, TCP, or **TLS**.

By the end of this lab, you will:
- Configure a rsyslog **server** that receives logs from network devices and Linux clients
- Configure a rsyslog **client** that ships its logs to the server
- Sort logs into per-host, per-app files
- Enable **TLS** for encrypted transport
- Persist everything

---

## Architecture

A central log server collects from many sources.

```
              ┌──────────────────────────┐
              │  log-server              │
              │  192.168.50.20           │
              │  rsyslogd (listening)    │
              │                          │
              │  /var/log/remote/        │
              │    ├── r1/             │
              │    │    └── messages.log │
              │    ├── kea/             │
              │    │    └── kea.log     │
              │    └── ...               │
              └──────────┬───────────────┘
                         │
        UDP/514, TCP/514, or TLS/6514
                         │
   ┌─────────────────────┼─────────────────────────┐
   │                     │                         │
┌──┴───────┐    ┌────────┴───────┐    ┌────────────┴──────┐
│ Cisco r1 │    │ Linux server-A │    │ FRR router (FRR)  │
│ (network │    │  rsyslog client│    │  rsyslog client   │
│  device) │    │                │    │                   │
└──────────┘    └────────────────┘    └───────────────────┘
```

### Severity levels (memorize)

| Level | Name | Typical use |
|-------|------|-------------|
| 0 | emerg | System unusable |
| 1 | alert | Action required immediately |
| 2 | crit | Critical conditions |
| 3 | err | Error conditions |
| 4 | warning | Warning |
| 5 | notice | Normal but significant |
| 6 | info | Informational |
| 7 | debug | Debug-level |

---

## Step 1 — On the log server: install and configure rsyslog

`rsyslog` is installed by default on Debian/Ubuntu. Verify:

```bash
sudo apt install -y rsyslog
sudo systemctl status rsyslog --no-pager
```

> **Persistence note:** `rsyslog.service` reads `/etc/rsyslog.conf` and any drop-ins in `/etc/rsyslog.d/*.conf`.

---

## Step 2 — Enable network reception (server)

Create `/etc/rsyslog.d/01-listener.conf`:

```rsyslog
# /etc/rsyslog.d/01-listener.conf — rsyslog SERVER

# ─── Load reception modules ───
module(load="imudp")                               # listen for UDP syslog
input(type="imudp" port="514")

module(load="imtcp")                               # listen for TCP syslog (more reliable)
input(type="imtcp" port="514")

# ─── Per-host file template ───
# Variables:
#   %HOSTNAME%   - the source host
#   %PROGRAMNAME% - the originating service / daemon
#   %$YEAR% etc. - date parts
template(name="PerHostFile" type="string"
         string="/var/log/remote/%HOSTNAME%/%$YEAR%-%$MONTH%-%$DAY%.log")

template(name="PerHostFormat" type="string"
         string="%TIMESTAMP:::date-rfc3339% %HOSTNAME% %syslogseverity-text%/%syslogfacility-text% %programname%[%procid%]: %msg%\n")

# ─── Match anything received from the network ───
# (tested via the source-IP not being localhost)
if ($fromhost-ip != "127.0.0.1") then {
    action(type="omfile"
           dynaFile="PerHostFile"
           template="PerHostFormat"
           fileCreateMode="0640"
           dirCreateMode="0755"
           fileOwner="syslog"
           fileGroup="adm")
    stop                                            # don't ALSO write to local logs
}
```

Apply:

```bash
# Create the destination dir so SELinux/AppArmor don't complain
sudo mkdir -p /var/log/remote

# Validate config
sudo rsyslogd -N1
# "rsyslogd: End of config validation. No errors detected." = good

# Restart the daemon
sudo systemctl restart rsyslog
sudo systemctl enable rsyslog

# Check it's listening
sudo ss -tulnp | grep -E ':514\b'
# Expected: udp UNCONN ... :514 ; tcp LISTEN ... :514
```

---

## Step 3 — Open the firewall

```nft
# In your /etc/nftables.conf input chain, allow from your trusted networks
udp dport 514 ip saddr 192.168.50.0/24 accept
tcp dport 514 ip saddr 192.168.50.0/24 accept
```

```bash
sudo systemctl reload nftables
```

---

## Step 4 — On a Linux client: ship logs to the server

Create `/etc/rsyslog.d/01-forward.conf`:

```rsyslog
# /etc/rsyslog.d/01-forward.conf — rsyslog CLIENT

# Forward EVERYTHING (severity *.* = all facilities, all severities) to the server
# Format:  *.*  @target           = UDP
#          *.*  @@target          = TCP
#          *.*  @@(o)target;tmpl  = TCP with custom template

*.* @@192.168.50.20:514
#   '@@' = TCP (preferred for reliability)
#   single '@'  = UDP (lighter weight but lossy)

# Optional: keep a local copy too (default rules in /etc/rsyslog.conf already do this)
```

Apply:

```bash
sudo systemctl restart rsyslog

# Generate a test message
logger -t lab "hello from $(hostname)"

# Check on the server
ls -la /var/log/remote/
sudo tail -n 5 /var/log/remote/<client-hostname>/$(date +%Y-%m-%d).log
```

You should see the test message recorded on the server.

---

## Step 5 — TLS-encrypted forwarding (production)

Logs may contain credentials, hostnames, internal IPs — encrypt the transport.

### On the server

```bash
sudo apt install -y rsyslog-gnutls

# Generate a self-signed certificate (or use your PKI)
sudo mkdir -p /etc/rsyslog.d/certs
cd /etc/rsyslog.d/certs

sudo certtool --generate-privkey --outfile ca-key.pem --bits 2048
sudo certtool --generate-self-signed --load-privkey ca-key.pem \
    --template <(echo -e "cn = Lab CA\nca\ncert_signing_key\n") \
    --outfile ca-cert.pem

sudo certtool --generate-privkey --outfile server-key.pem --bits 2048
sudo certtool --generate-certificate --load-privkey server-key.pem \
    --load-ca-certificate ca-cert.pem --load-ca-privkey ca-key.pem \
    --template <(echo -e "cn = log-server.lab.local\nencryption_key\nsigning_key\ntls_www_server\nip_address = 192.168.50.20\n") \
    --outfile server-cert.pem
```

Add to `/etc/rsyslog.d/01-listener.conf`:

```rsyslog
global(
    DefaultNetstreamDriver="gtls"
    DefaultNetstreamDriverCAFile="/etc/rsyslog.d/certs/ca-cert.pem"
    DefaultNetstreamDriverCertFile="/etc/rsyslog.d/certs/server-cert.pem"
    DefaultNetstreamDriverKeyFile="/etc/rsyslog.d/certs/server-key.pem"
)

module(load="imtcp" StreamDriver.Mode="1" StreamDriver.AuthMode="anon")
input(type="imtcp" port="6514")                    # TLS port
```

### On the client

Copy the **CA cert** to the client (`scp /etc/rsyslog.d/certs/ca-cert.pem client:/etc/rsyslog.d/certs/`).

Update the client's forward config:

```rsyslog
global(
    DefaultNetstreamDriver="gtls"
    DefaultNetstreamDriverCAFile="/etc/rsyslog.d/certs/ca-cert.pem"
)

action(type="omfwd"
       target="192.168.50.20" port="6514" protocol="tcp"
       streamdriver="gtls" streamdrivermode="1" streamdriverauthmode="x509/name"
       streamdriverpermittedpeers="log-server.lab.local")
```

Restart both — logs are now encrypted in transit.

---

## Step 6 — Forward from network devices (Cisco / FRR)

### Cisco IOS

```
configure terminal
service timestamps log datetime msec
logging buffered 16384 informational
logging trap informational
logging facility local6
logging host 192.168.50.20 transport udp port 514
end
write memory
```

### FRR

FRR uses syslog through the OS's syslog daemon. Set FRR's log target in `/etc/frr/frr.conf`:

```
log syslog informational
log facility local6
```

Then on the FRR host, the rsyslog client config (Step 4) ships those messages to the central server.

---

## Step 7 — Log rotation (don't fill the disk!)

Create `/etc/logrotate.d/remote-syslog`:

```
/var/log/remote/*/*.log {
    daily
    rotate 30                                       # keep 30 days
    compress
    delaycompress
    missingok
    notifempty
    sharedscripts
    postrotate
        /usr/bin/systemctl reload rsyslog > /dev/null 2>&1 || true
    endscript
}
```

`logrotate` runs daily via `/etc/cron.daily/logrotate`.

---

## Step 8 — Forward to Loki / Elasticsearch (optional)

`rsyslog` has output modules for popular log stores:

| Module | Sends to |
|--------|----------|
| `omloki` | Grafana Loki |
| `omelasticsearch` | Elasticsearch / OpenSearch |
| `omkafka` | Kafka |
| `omhttp` | Generic HTTP/JSON endpoint |

Quick example sending to Loki:

```rsyslog
module(load="omloki")
template(name="LokiFormat" type="string" string="...")
action(type="omloki" server="loki.lab.local:3100"
       template="LokiFormat" labels=["host", "severity"])
```

This turns rsyslog into a feeder for any modern log pipeline.

---

## Verification checklist

- [ ] Server: `ss -tulnp | grep :514` shows rsyslog listening
- [ ] Client: `logger -t test "ping"` appears on the server within 1s
- [ ] `/var/log/remote/<host>/` contains daily-rotated log files
- [ ] `rsyslogd -N1` reports no config errors
- [ ] If using TLS, `tcpdump -i any -nn port 6514` shows encrypted traffic only
- [ ] After server reboot, listening on port 514/6514 resumes automatically
- [ ] Cisco/FRR routers' messages appear in the central log

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Client logs not arriving | Firewall blocks UDP/TCP 514 | Allow on both sides + check route |
| Server logs everything to `/var/log/syslog` instead of `/var/log/remote/` | `stop` directive missing or rule order wrong | Put the network-source filter BEFORE local-write rules |
| Permission denied writing to `/var/log/remote/` | AppArmor profile blocks new dirs | `sudo aa-disable /etc/apparmor.d/usr.sbin.rsyslogd` (lab only; tighten in prod) |
| TLS handshake fails | CA cert mismatch or wrong CN | Verify `streamdriverpermittedpeers` matches server CN |
| Clock-skewed entries | Hosts not running NTP | See [Lab 14](../14-ntp-chrony/README.md) — synced clocks are mandatory |
| Disk fills up | logrotate not running | `sudo logrotate -d /etc/logrotate.d/remote-syslog` to debug |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| rsyslog daemon | `systemctl enable rsyslog` |
| Server config | `/etc/rsyslog.d/01-listener.conf` |
| Client config | `/etc/rsyslog.d/01-forward.conf` |
| Log files | `/var/log/remote/...` (with logrotate) |
| TLS certs | `/etc/rsyslog.d/certs/` |

---

## Next steps

- [Lab 14 — NTP (chrony)](../14-ntp-chrony/README.md) — synchronize clocks first!
- [Lab 16 — SNMP](../16-snmp/README.md) — pair logs with metrics for full observability
- [Lab 32 — Network Automation](../32-network-automation/README.md) — push these configs with Ansible
