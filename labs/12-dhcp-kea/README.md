# Lab 12 — DHCP Server with Kea

## Why this lab matters

Every network needs **DHCP** — the protocol that hands out IP addresses, subnet masks, default gateways, DNS servers, and dozens of optional parameters to clients automatically. Without it, you'd configure every laptop by hand.

**Kea** is the modern DHCP server from ISC (the same authors as the legacy `isc-dhcp-server`, which is now end-of-life). Kea is faster, more flexible, supports a REST/JSON-RPC API, hooks for high availability, and persistent leases via PostgreSQL/MySQL or memfile (default).

By the end of this lab, you will:
- Run Kea DHCPv4 with multiple subnets and reservations
- Configure a **DHCP relay** so a router can forward client requests across subnets
- Persist leases across restarts
- Serve DHCPv6 too (briefly)

---

## Architecture

We'll cover two scenarios:

### A. Single-subnet (server on the LAN)

```
   ┌────────────┐  eth0     ┌──────────────────────────────┐
   │ kea-server │───────────│  LAN  192.168.50.0/24       │
   │ 192.168    │            │  Pool: .100 - .200          │
   │ .50.1      │            │  GW:   192.168.50.1         │
   └────────────┘            │                              │
                              │  ┌─────┐  ┌─────┐  ┌─────┐ │
                              │  │ pc1 │  │ pc2 │  │ pc3 │ │
                              │  └─────┘  └─────┘  └─────┘ │
                              └──────────────────────────────┘
```

### B. Multi-subnet with DHCP relay (server behind a router)

```
                          ┌────────────┐
                          │ kea-server │
                          │ 10.0.0.10  │
                          └─────┬──────┘
                                │ eth0
                                │
                          ┌─────┴──────┐
                          │  router-R  │ (acts as DHCP relay)
                          │            │
                eth1      │            │ eth2
   ┌────────────┐         │            │         ┌────────────┐
   │ LAN-A      │─────────┘            └─────────│ LAN-B      │
   │ 192.168.10 │                                 │ 192.168.20 │
   │ .0/24      │                                 │ .0/24      │
   └────────────┘                                 └────────────┘
```

---

## Step 1 — Install Kea

```bash
# On Ubuntu 22.04+: Kea is in the default repos as 'kea'
sudo apt update
sudo apt install -y kea-dhcp4-server kea-dhcp6-server kea-ctrl-agent kea-admin

# Verify
kea-dhcp4 -V
```

> **Persistence note:** The package installs three systemd units:
> - `kea-dhcp4-server.service` (IPv4 DHCP)
> - `kea-dhcp6-server.service` (IPv6 DHCP)
> - `kea-ctrl-agent.service` (HTTP REST API for runtime control)
>
> All read JSON config from `/etc/kea/`.

---

## Step 2 — Disable the default config and write our own

The default config has a noop subnet that fights with whatever you'd otherwise serve.

`/etc/kea/kea-dhcp4.conf`:

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": ["eth0"]                        // listen on this NIC only
    },

    "valid-lifetime": 3600,                          // default lease 1 hour
    "renew-timer": 900,                              // T1 = renew at 15 min
    "rebind-timer": 1800,                            // T2 = rebind at 30 min

    "lease-database": {
      "type": "memfile",                             // simple file-based store
      "persist": true,                               // write leases to disk
      "lfc-interval": 1800,                          // periodic cleanup
      "name": "/var/lib/kea/dhcp4.leases"
    },

    "loggers": [{
      "name": "kea-dhcp4",
      "output_options": [{ "output": "stdout" }],
      "severity": "INFO"
    }],

    // ─── SUBNETS ───
    "subnet4": [
      {
        "id": 10,
        "subnet": "192.168.50.0/24",
        "pools": [
          { "pool": "192.168.50.100 - 192.168.50.200" }   // pool of leasable IPs
        ],
        "option-data": [
          { "name": "routers",        "data": "192.168.50.1"  },     // default GW
          { "name": "domain-name-servers", "data": "1.1.1.1, 9.9.9.9" },
          { "name": "domain-name",    "data": "lab.local"     }
        ],

        // ─── STATIC RESERVATIONS ───
        "reservations": [
          {
            "hw-address": "aa:bb:cc:dd:ee:01",
            "ip-address": "192.168.50.50",
            "hostname":   "printer1"
          },
          {
            "hw-address": "aa:bb:cc:dd:ee:02",
            "ip-address": "192.168.50.51",
            "hostname":   "ap1"
          }
        ]
      }
    ]
  }
}
```

Test syntax:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
#   -t  ->  test mode: parse and exit, prints any errors
```

Apply:

```bash
sudo systemctl restart kea-dhcp4-server
sudo systemctl enable kea-dhcp4-server
sudo systemctl status kea-dhcp4-server --no-pager
```

---

## Step 3 — Test from a client

On any client connected to the same LAN, request a lease:

```bash
# Modern Ubuntu uses systemd-networkd or NetworkManager — just bring the iface up and dhcp
sudo dhclient -v eth0
# OR (NetworkManager): sudo nmcli connection up <profile>
```

You should see Kea hand out an IP from `192.168.50.100 - 200`.

Inspect leases on the server:

```bash
sudo cat /var/lib/kea/dhcp4.leases
```

Or query via the control agent (Step 7).

---

## Step 4 — DHCP relay (multi-subnet via a router)

If clients are on a remote subnet, a router in between must **relay** broadcast DHCP requests to the unicast Kea server.

### On `router-R` (Linux gateway between LAN-A/LAN-B and the Kea server)

Use the `dhcrelay` from `isc-dhcp-relay` (the simplest option):

```bash
sudo apt install -y isc-dhcp-relay
```

Edit `/etc/default/isc-dhcp-relay`:

```bash
# /etc/default/isc-dhcp-relay
SERVERS="10.0.0.10"                                  # the Kea server's IP
INTERFACES="eth1 eth2"                               # client-facing interfaces
OPTIONS=""
```

Enable the service:

```bash
sudo systemctl enable --now isc-dhcp-relay
```

How it works:
1. Client sends DHCPDISCOVER as broadcast on LAN-A (eth1).
2. `dhcrelay` catches it, fills in `giaddr` (Gateway IP Address) = router's eth1 IP, and unicasts to `10.0.0.10`.
3. Kea reads `giaddr` to figure out which subnet the client is on.

### On the Kea server, add the matching subnet

Add to `subnet4` in `/etc/kea/kea-dhcp4.conf`:

```json
{
  "id": 20,
  "subnet": "192.168.10.0/24",
  "pools": [{ "pool": "192.168.10.100 - 192.168.10.200" }],
  "option-data": [
    { "name": "routers", "data": "192.168.10.1" }
  ],
  "relay": { "ip-addresses": ["192.168.10.1"] }      // router's IP on this subnet
},
{
  "id": 30,
  "subnet": "192.168.20.0/24",
  "pools": [{ "pool": "192.168.20.100 - 192.168.20.200" }],
  "option-data": [
    { "name": "routers", "data": "192.168.20.1" }
  ],
  "relay": { "ip-addresses": ["192.168.20.1"] }
}
```

Restart Kea:

```bash
sudo systemctl restart kea-dhcp4-server
```

---

## Step 5 — Watch the action

```bash
# Logs
sudo journalctl -u kea-dhcp4-server -f

# DHCP traffic (server side)
sudo tcpdump -i eth0 -nv port 67 or port 68
```

A successful exchange:
```
DISCOVER  (from client / relay)
OFFER     (from Kea)
REQUEST   (from client / relay)
ACK       (from Kea — lease granted)
```

---

## Step 6 — Common option-data you might want

| Option | Purpose |
|--------|---------|
| `routers` | Default gateway (option 3) |
| `domain-name-servers` | DNS servers (option 6) |
| `domain-name` | Default domain (option 15) |
| `ntp-servers` | NTP servers (option 42) |
| `tftp-server-name` | TFTP server (option 66) — for PXE |
| `boot-file-name` | Boot file (option 67) — PXE |
| `vendor-encapsulated-options` | Option 43 (e.g., for Cisco APs) |

Per-class options let you give different settings to different vendor classes (e.g., IP phones, APs):

```json
"client-classes": [{
  "name": "VOIP-PHONES",
  "test": "substring(option[60].hex,0,11) == 'Cisco-IP-PH'",
  "option-data": [
    { "name": "tftp-server-name", "data": "tftp.lab.local" }
  ]
}]
```

---

## Step 7 — Use the REST control agent (advanced)

`/etc/kea/kea-ctrl-agent.conf`:

```json
{
  "Control-agent": {
    "http-host": "127.0.0.1",
    "http-port": 8000,
    "control-sockets": {
      "dhcp4": {
        "socket-type": "unix",
        "socket-name": "/run/kea/kea4-ctrl-socket"
      }
    }
  }
}
```

Start the agent:

```bash
sudo systemctl enable --now kea-ctrl-agent
```

Query lease info live:

```bash
curl -X POST -H "Content-Type: application/json" \
    -d '{"command":"lease4-get-all","service":["dhcp4"]}' \
    http://127.0.0.1:8000/
```

This is gold for monitoring/automation.

---

## Step 8 — DHCPv6 (briefly)

Create `/etc/kea/kea-dhcp6.conf`:

```json
{
  "Dhcp6": {
    "interfaces-config": { "interfaces": ["eth0"] },
    "preferred-lifetime": 3600,
    "valid-lifetime": 7200,
    "lease-database": {
      "type": "memfile",
      "name": "/var/lib/kea/dhcp6.leases"
    },
    "subnet6": [{
      "id": 1,
      "subnet": "2001:db8:50::/64",
      "pools": [{ "pool": "2001:db8:50::1000 - 2001:db8:50::ffff" }],
      "option-data": [
        { "name": "dns-servers", "data": "2001:4860:4860::8888" }
      ]
    }]
  }
}
```

Enable:

```bash
sudo systemctl enable --now kea-dhcp6-server
```

> **Note:** For most IPv6 deployments you'll want **SLAAC** (via `radvd`) for addressing and **stateless DHCPv6** for DNS only. Stateful DHCPv6 (full lease assignment) is a deliberate choice.

---

## Step 9 — High availability (preview)

For production, run two Kea servers in a hot-standby pair using the `ha` hook library. Both servers share state via the control channel; if one dies, the other takes over within seconds. Setup is beyond this lab.

---

## Verification checklist

- [ ] `systemctl is-enabled kea-dhcp4-server` returns `enabled`
- [ ] `kea-dhcp4 -t /etc/kea/kea-dhcp4.conf` parses without errors
- [ ] A test client successfully gets a lease from the expected pool
- [ ] Static reservation gives the same IP on every renew
- [ ] Multi-subnet via relay works (clients on remote LANs get correct IPs)
- [ ] Leases survive a Kea restart (memfile persistence)
- [ ] After reboot of the server, Kea auto-starts and serves leases

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Clients don't get a lease | Server not listening on the right interface | Check `interfaces-config.interfaces` |
| Logs show "Could not find suitable subnet" | `giaddr` doesn't match any `relay.ip-addresses` | Make sure relay IP matches in the subnet config |
| `bind: Address already in use` | Old isc-dhcp-server still running | `sudo systemctl stop isc-dhcp-server && systemctl disable isc-dhcp-server` |
| No DHCP at all on multi-subnet | Router not relaying | Check `dhcrelay` is running on the router |
| Reservations ignored | Wrong MAC format (use lowercase, colons) | `aa:bb:cc:dd:ee:01` |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| Kea daemon | `systemctl enable kea-dhcp4-server` |
| Config | `/etc/kea/kea-dhcp4.conf` |
| Leases | `/var/lib/kea/dhcp4.leases` (`memfile`, `persist: true`) |
| Relay agent | `systemctl enable isc-dhcp-relay` + `/etc/default/isc-dhcp-relay` |

---

## Next steps

- [Lab 13 — DNS (Unbound)](../13-dns-unbound/README.md) — pair DHCP option 6 with a real DNS resolver
- [Lab 14 — NTP (chrony)](../14-ntp-chrony/README.md) — serve option 42 from the same network
- [Lab 31 — 802.1X](../31-8021x-radius/README.md) — combine DHCP with NAC
