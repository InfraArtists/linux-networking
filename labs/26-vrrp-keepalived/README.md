# Lab 26 — VRRP Gateway Redundancy with keepalived

## Why this lab matters

When LAN hosts have a single default gateway, what happens if that gateway dies? **VRRP (Virtual Router Redundancy Protocol, RFC 5798)** answers that question: two or more routers share a **virtual IP** and **virtual MAC**. One is the "Master" and forwards traffic; the others are "Backups." If the Master fails, a Backup takes over in **under one second**, transparently to the hosts.

VRRP is the open-standard equivalent of Cisco HSRP and GLBP. On Linux, **keepalived** is the most widely deployed VRRP daemon — it also includes a load-balancer (LVS) component, but we'll focus on VRRP here.

By the end of this lab, you will:
- Configure VRRPv3 between two Linux gateways
- Watch sub-second failover when the Master is killed
- Track an interface (drop priority when uplink dies)
- Run a custom health-check script
- Persist everything

---

## Architecture

We need **2 Linux gateways** and **at least one client** on a LAN.

### Topology

```
                 Internet (or upstream)
                    │
                    │
         ┌──────────┴─────────┐
         │                    │
   eth0  │              eth0  │
   ┌─────┴───┐          ┌─────┴───┐
   │  gw1    │          │  gw2    │
   │         │          │         │
   │  Master │          │ Backup  │
   │ priority│          │ priority│
   │   200   │          │   100   │
   └────┬────┘          └────┬────┘
   eth1 │                    │ eth1
        │                    │
        ├────────┬───────────┤
        │   LAN  │           │
        │ 192.168.1.0/24     │
        │                    │
   ┌────┴───┐                │
   │ client │                │
   │ .50/24 │ ───── default GW ────► 192.168.1.1 (VIP)
   └────────┘

   gw1.eth1 = 192.168.1.2/24  (real IP)
   gw2.eth1 = 192.168.1.3/24  (real IP)
   VIP     = 192.168.1.1/32  (floats between gw1 and gw2)
```

### IP plan

| Device | Real IP | VRRP VIP |
|--------|---------|----------|
| gw1 (Master) | 192.168.1.2/24 | 192.168.1.1 |
| gw2 (Backup) | 192.168.1.3/24 | 192.168.1.1 |
| client | 192.168.1.50/24 | default GW: 192.168.1.1 |

---

## Step 1 — Install keepalived on both gateways

```bash
sudo apt update
sudo apt install -y keepalived

# Enable and start the service
sudo systemctl enable keepalived

# It will fail to start until we provide a config — that's fine
```

> **Persistence note:** `keepalived.service` reads `/etc/keepalived/keepalived.conf` on every start.

---

## Step 2 — Enable IP forwarding (these are routers!)

```bash
sudo tee /etc/sysctl.d/99-vrrp.conf > /dev/null <<EOF
net.ipv4.ip_forward = 1
# Allow VRRP to bind a non-local source IP (the VIP)
net.ipv4.ip_nonlocal_bind = 1
EOF
sudo sysctl --system
```

---

## Step 3 — Configure keepalived on gw1 (Master)

Edit `/etc/keepalived/keepalived.conf` on **gw1**:

```
# /etc/keepalived/keepalived.conf  — gw1 (intended Master)

global_defs {
    router_id gw1                         # cosmetic
    enable_script_security                # only run scripts owned by trusted users
}

# (Optional) a script that returns 0 if the upstream is reachable
vrrp_script chk_uplink {
    script   "/usr/lib/keepalived/chk_uplink.sh"
    interval 2                            # run every 2 seconds
    timeout  2
    fall     2                            # consider failed after 2 consecutive failures
    rise     2                            # consider OK after 2 consecutive successes
    weight   -50                          # subtract 50 from priority on failure
}

vrrp_instance VI_1 {
    state         MASTER                  # initial role (only matters at startup)
    interface     eth1                    # interface VRRP runs on (LAN side)
    virtual_router_id 51                  # MUST match on both gateways (1-255)
    priority      200                     # higher wins (Master = highest priority)
    advert_int    1                       # send adverts every 1s (default 1s; lower for faster fail)

    version       3                       # VRRPv3 (supports IPv6 and sub-second timers)
    unicast_src_ip 192.168.1.2            # send adverts FROM our IP
    unicast_peer { 192.168.1.3 }          # TO this peer (avoids multicast issues)

    authentication {
        auth_type PASS
        auth_pass MyVrrpSecret             # must match peer
    }

    virtual_ipaddress {
        192.168.1.1/24 dev eth1            # the VIP that floats between us
    }

    track_script {
        chk_uplink                         # decrease priority if uplink is down
    }

    track_interface {
        eth0                               # also drop priority if eth0 (uplink) is link-down
    }

    # Optional: notify a script of state transitions
    notify_master "/usr/lib/keepalived/notify.sh master"
    notify_backup "/usr/lib/keepalived/notify.sh backup"
    notify_fault  "/usr/lib/keepalived/notify.sh fault"
}
```

---

## Step 4 — Configure keepalived on gw2 (Backup)

Almost identical, with a lower priority and the peer/source IPs swapped:

```
# /etc/keepalived/keepalived.conf  — gw2 (intended Backup)

global_defs {
    router_id gw2
    enable_script_security
}

vrrp_script chk_uplink {
    script   "/usr/lib/keepalived/chk_uplink.sh"
    interval 2
    timeout  2
    fall     2
    rise     2
    weight   -50
}

vrrp_instance VI_1 {
    state         BACKUP
    interface     eth1
    virtual_router_id 51                  # MUST be the same as gw1
    priority      100                     # lower than gw1 (200)
    advert_int    1
    version       3

    unicast_src_ip 192.168.1.3
    unicast_peer { 192.168.1.2 }

    authentication {
        auth_type PASS
        auth_pass MyVrrpSecret             # MUST match gw1
    }

    virtual_ipaddress {
        192.168.1.1/24 dev eth1
    }

    track_script  { chk_uplink }
    track_interface { eth0 }
}
```

---

## Step 5 — Create the health-check script

Drop this on **both** gateways at `/usr/lib/keepalived/chk_uplink.sh`:

```bash
#!/bin/bash
# Returns 0 if upstream is reachable, 1 otherwise.
# keepalived reduces the VRRP priority by 'weight' on failure.

ping -c 1 -W 1 8.8.8.8 > /dev/null 2>&1
exit $?
```

```bash
sudo install -m 750 -o root -g root /tmp/chk_uplink.sh /usr/lib/keepalived/chk_uplink.sh
# Make sure ownership/permissions match what enable_script_security expects (owned by root, 750/755)
```

A simple notify script (optional) at `/usr/lib/keepalived/notify.sh`:

```bash
#!/bin/bash
logger "VRRP transitioned to: $1"
```

```bash
sudo install -m 750 -o root -g root /tmp/notify.sh /usr/lib/keepalived/notify.sh
```

---

## Step 6 — Start keepalived

```bash
# On both gateways
sudo systemctl restart keepalived
sudo systemctl status keepalived --no-pager
```

Watch the logs in real time:

```bash
sudo journalctl -u keepalived -f
```

You should see lines like:
```
Keepalived_vrrp[12345]: VRRP_Instance(VI_1) Transition to MASTER STATE
Keepalived_vrrp[12345]: VRRP_Instance(VI_1) setting protocol VIPs
```

---

## Step 7 — Verify Master/Backup roles

**On gw1:**

```bash
# Check that the VIP is bound to eth1 only on the Master
ip -4 addr show eth1
# Expected on Master:
#   inet 192.168.1.2/24 ... eth1
#   inet 192.168.1.1/24 ... eth1   <- the VIP
```

**On gw2:**

```bash
ip -4 addr show eth1
# Expected on Backup:  ONLY 192.168.1.3/24 (no VIP)
```

---

## Step 8 — Test failover

**Set the client's default gateway to the VIP:**

```bash
# On client
sudo ip route add default via 192.168.1.1
```

**Run a continuous ping** to a destination that goes through the gateway:

```bash
# On client
ping 8.8.8.8
```

**Now kill the Master** (gw1):

```bash
# On gw1
sudo systemctl stop keepalived
# OR simulate a crash:  sudo killall -9 keepalived
```

Within ~1 second the ping should resume — gw2 has taken over the VIP.

```bash
# On gw2: check the VIP is now bound here
ip -4 addr show eth1
# Should now include  inet 192.168.1.1/24 ... eth1
```

Bring gw1 back:

```bash
sudo systemctl start keepalived
```

If `priority` is higher and **preempt is enabled** (default), gw1 will reclaim the Master role.

To **disable preemption** (Backup keeps the VIP after a failover until *it* fails):

```
vrrp_instance VI_1 {
    nopreempt                              # don't take back from a working Backup
    state BACKUP                           # MUST be BACKUP if using nopreempt
    ...
}
```

---

## Step 9 — Verify ARP behavior

When the VIP migrates, the new Master sends a **gratuitous ARP** to update everyone's ARP cache:

```bash
# On the client, watch ARP entries
arp -n
```

The MAC for `192.168.1.1` should change from gw1's eth1 MAC to gw2's eth1 MAC after failover.

VRRP also defines a **virtual MAC** (`00:00:5E:00:01:<vrid>`) that's used by hardware platforms — keepalived can use it via `use_vmac vrrp.51`:

```
vrrp_instance VI_1 {
    use_vmac vrrp.51                        # creates a vrrp.51 macvlan interface
    vmac_xmit_base                          # send traffic out the underlying interface
    ...
}
```

This is the closer-to-Cisco behavior; without it, Linux uses the underlying NIC's MAC.

---

## Step 10 — IPv6 VRRP (RFC 5798 v3)

```
vrrp_instance VI_1_v6 {
    state         MASTER
    interface     eth1
    virtual_router_id 52
    priority      200
    version       3                         # required for IPv6

    virtual_ipaddress {
        2001:db8::1/64 dev eth1
    }
    virtual_ipaddress_excluded {
        # Link-local (must be present, used as source for adverts)
        fe80::dead:beef:cafe:1/64 dev eth1
    }
}
```

---

## Step 11 — Multi-instance (load-sharing across two VIPs)

You can have **two VRRP groups** on the same LAN — make gw1 Master for VIP-1 and gw2 Master for VIP-2. Half the clients use VIP-1 as default GW, half use VIP-2.

Add a second `vrrp_instance VI_2 { ... }` with a different `virtual_router_id` and inverted priorities on each gw.

---

## Verification checklist

- [ ] `systemctl is-enabled keepalived` is `enabled` on both gws
- [ ] Only the Master has the VIP bound (`ip addr show`)
- [ ] Logs show `Transition to MASTER STATE` on the right node
- [ ] Continuous ping survives killing the Master with ≤1 packet loss
- [ ] Stopping the Master script (e.g., disconnect uplink) drops priority and triggers failover
- [ ] After reboot of either gw, VRRP comes back automatically
- [ ] Gratuitous ARP visible in `tcpdump -i eth1 arp` on failover

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Both gws think they're Master ("split-brain") | Adverts not reaching each other | Confirm `unicast_peer` IPs and that no firewall blocks IP protocol 112 (vrrp) or VRRP multicast 224.0.0.18 |
| keepalived fails to start with "script ... is not executable" | Wrong permissions/ownership | Script must be owned by root, mode 755 (or 750), and `enable_script_security` is set |
| Failover takes 3+ seconds | Default `advert_int 1` and 3x miss before declaring dead | Set `advert_int 0.2` for sub-second failover, plus enable `unicast_peer` to avoid multicast issues |
| VIP appears on both at boot, then resolves to one | Normal during election | Wait ~3 seconds; if persists, see split-brain row above |
| Notify script doesn't run | `enable_script_security` blocking it | Match ownership and `chmod`, or temporarily drop `enable_script_security` to debug |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| keepalived service | `systemctl enable keepalived` |
| Config | `/etc/keepalived/keepalived.conf` |
| IP forwarding | `/etc/sysctl.d/99-vrrp.conf` |
| Health-check / notify scripts | `/usr/lib/keepalived/*.sh` (root-owned, 750) |

---

## Next steps

- [Lab 06 — NAT/PAT](../06-nat-pat/README.md) — pair VRRP with NAT for HA gateways
- [Lab 28 — BFD](../28-bfd/README.md) — sub-second failure detection paired with VRRP
- [Lab 18 — IPsec](../18-ipsec-strongswan/README.md) — HA IPsec gateway concentrators
