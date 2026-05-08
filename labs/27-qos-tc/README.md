# Lab 27 — Quality of Service with `tc` (Traffic Control)

## Why this lab matters

**QoS (Quality of Service)** is what keeps voice calls clear, video conferences smooth, and bulk downloads from starving real-time traffic on a constrained link. On Cisco gear you configure QoS via **MQC** (Modular QoS CLI). On Linux you use **`tc`** (Traffic Control), part of the `iproute2` suite — different syntax, identical semantics. Linux's QoS engine is actually **richer** than most vendor implementations (FQ_CoDel, CAKE, BPF programs as classifiers, …).

By the end of this lab, you will:
- Mark traffic with DSCP
- Build a hierarchical token-bucket (HTB) shaper for per-class bandwidth guarantees
- Add a Low-Latency Queue (LLQ-equivalent) for voice
- Apply RED/CoDel for active queue management
- Persist QoS rules across reboots

---

## QoS concepts (the only model you need)

| Concept | Cisco term | Linux equivalent |
|---------|------------|------------------|
| **Classification** | class-map | tc filters (u32, fw, bpf) |
| **Marking** | policy-map `set dscp` | nftables `meta priority`, tc `action skbedit` |
| **Queueing** | CBWFQ / LLQ | tc qdiscs (`htb`, `prio`, `fq_codel`, `cake`) |
| **Policing** | `police` action | `tc filter ... action police` |
| **Shaping** | shape avg | `tc qdisc add ... htb` or `tbf` |
| **WRED** | random-detect | `tc qdisc ... red` / `gred` |
| **DSCP markings** | EF, AFxx, CSx | identical (it's a wire-level value) |

The mental model:
1. Packets enter a queueing discipline (`qdisc`) on egress.
2. Filters inside the qdisc classify them into classes (logical buckets).
3. Each class gets a guaranteed/maximum rate and its own sub-qdisc.
4. The kernel pulls packets from classes according to priority/weights.

---

## Architecture

We need just **1 Linux router** to demonstrate. We'll shape egress traffic on its WAN interface (`eth0`) to simulate a 100 Mbps link with priority for voice (EF), guaranteed bandwidth for business apps (AF31), and best-effort for everything else.

### Topology

```
       LAN traffic ───┐
                      ▼
                ┌────────────┐                  ┌─────────────┐
                │ router-R   │ eth0 (100 Mbps) │  Internet   │
                │ tc qdiscs  │─────────────────│             │
                │  on eth0   │                  │             │
                └────────────┘                  └─────────────┘

      Egress shaping plan:
        Total ceil:  100 Mbps
          ├── EF (voice/video real-time):   guaranteed 20 Mbps, prio 0
          ├── AF31 (business):              guaranteed 50 Mbps, prio 1
          └── BE (best-effort, default):    guaranteed 30 Mbps, prio 7
```

---

## Step 1 — Verify `tc` is available

```bash
# tc ships with iproute2 — should already be installed
tc -V

# We'll use a couple of qdiscs that may need explicit modules
sudo modprobe sch_htb sch_fq_codel cls_u32 sch_prio
```

---

## Step 2 — Build the HTB hierarchy on egress

This is a one-shot script for clarity; we'll persist it in Step 6.

```bash
DEV=eth0
TOTAL=100mbit

# Wipe any existing qdisc on the interface
sudo tc qdisc del dev $DEV root 2>/dev/null

# 1. Root HTB qdisc (the dispatcher)
sudo tc qdisc add dev $DEV root handle 1: htb default 30
#   handle 1:      -> identifier we'll reference later
#   default 30     -> any unclassified traffic goes to class 1:30 (best-effort)

# 2. Top class — caps total egress at 100 Mbps
sudo tc class add dev $DEV parent 1: classid 1:1 \
    htb rate $TOTAL ceil $TOTAL
#   rate -> guaranteed bandwidth (here it's the only class so equal to ceil)
#   ceil -> hard upper bound

# 3. EF class — voice/real-time (priority 0 = highest)
sudo tc class add dev $DEV parent 1:1 classid 1:10 \
    htb rate 20mbit ceil 100mbit prio 0 burst 15k
#   prio 0 -> dequeued before lower-prio classes when rate is exceeded
#   burst  -> token bucket size; small for low latency

# 4. AF31 class — business apps (priority 1)
sudo tc class add dev $DEV parent 1:1 classid 1:20 \
    htb rate 50mbit ceil 100mbit prio 1 burst 15k

# 5. Best-effort class (priority 7 = lowest)
sudo tc class add dev $DEV parent 1:1 classid 1:30 \
    htb rate 30mbit ceil 100mbit prio 7 burst 15k

# 6. Inside each leaf class, attach a fq_codel qdisc
#    (Active queue management — keeps latency low even when queues fill)
sudo tc qdisc add dev $DEV parent 1:10 handle 10: fq_codel
sudo tc qdisc add dev $DEV parent 1:20 handle 20: fq_codel
sudo tc qdisc add dev $DEV parent 1:30 handle 30: fq_codel
```

Verify the hierarchy:

```bash
tc -s qdisc show dev eth0
tc -s class show dev eth0
```

---

## Step 3 — Classify packets (filters)

We'll use the **u32** classifier to match by DSCP value.

```bash
DEV=eth0

# Match DSCP EF (decimal 46 = binary 101110); shifted left 2 = 0xB8 in TOS byte
sudo tc filter add dev $DEV parent 1:0 protocol ip prio 1 \
    u32 match ip dsfield 0xB8 0xFC \
    flowid 1:10
#   match ip dsfield V M -> match the IP TOS byte against value V with mask M
#                            (mask 0xFC ignores the ECN bits)
#   flowid 1:10           -> route matching packets into class 1:10 (EF)

# Match DSCP AF31 (decimal 26 = 0x68 in TOS byte)
sudo tc filter add dev $DEV parent 1:0 protocol ip prio 2 \
    u32 match ip dsfield 0x68 0xFC \
    flowid 1:20

# Anything else falls through to the default (1:30) thanks to "default 30" on root
```

---

## Step 4 — Mark packets at the source (so DSCP filters work)

If your application doesn't already mark packets, mark them with **nftables** before they hit `tc`:

```nft
# In /etc/nftables.conf, add a mangle-style chain
table inet mangle {
    chain output {
        type filter hook output priority mangle;

        # Voice (RTP on UDP/16384-32767) -> DSCP EF (46)
        udp dport 16384-32767 ip dscp set ef

        # Business HTTPS to a specific subnet -> DSCP AF31 (26)
        tcp dport 443 ip daddr 203.0.113.0/24 ip dscp set af31
    }
}
```

Reload:
```bash
sudo systemctl reload nftables
```

---

## Step 5 — Test the policy

```bash
# Generate background traffic (best-effort)
iperf3 -c <server-ip> -t 60 -b 200M -p 5201 &

# At the same time, test voice latency (should stay <5 ms)
ping -c 100 -i 0.01 -Q 0xB8 <server-ip>           # -Q sets DSCP EF
```

Even with the BE traffic saturating the link, the EF-marked pings should keep low latency thanks to the priority class.

Watch counters in real time:

```bash
watch -n 1 'tc -s class show dev eth0'
```

You'll see byte/packet counts climb in the matched classes.

---

## Step 6 — Persistence

`tc` settings don't survive a reboot by themselves. Wrap them in a systemd unit.

Save the script as `/usr/local/sbin/setup-qos.sh`:

```bash
sudo tee /usr/local/sbin/setup-qos.sh > /dev/null <<'EOF'
#!/bin/bash
set -e

DEV=eth0
TOTAL=100mbit

tc qdisc del dev $DEV root 2>/dev/null || true

# Root HTB
tc qdisc add dev $DEV root handle 1: htb default 30
tc class add dev $DEV parent 1:    classid 1:1  htb rate $TOTAL ceil $TOTAL

# EF
tc class add dev $DEV parent 1:1   classid 1:10 htb rate 20mbit ceil 100mbit prio 0 burst 15k
tc qdisc add dev $DEV parent 1:10  handle 10:   fq_codel

# AF31
tc class add dev $DEV parent 1:1   classid 1:20 htb rate 50mbit ceil 100mbit prio 1 burst 15k
tc qdisc add dev $DEV parent 1:20  handle 20:   fq_codel

# BE
tc class add dev $DEV parent 1:1   classid 1:30 htb rate 30mbit ceil 100mbit prio 7 burst 15k
tc qdisc add dev $DEV parent 1:30  handle 30:   fq_codel

# Filters
tc filter add dev $DEV parent 1:0 protocol ip prio 1 u32 match ip dsfield 0xB8 0xFC flowid 1:10
tc filter add dev $DEV parent 1:0 protocol ip prio 2 u32 match ip dsfield 0x68 0xFC flowid 1:20
EOF

sudo chmod +x /usr/local/sbin/setup-qos.sh
```

Create a systemd unit at `/etc/systemd/system/qos.service`:

```ini
[Unit]
Description=Custom egress QoS (HTB + DSCP)
After=network-online.target systemd-networkd.service
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/sbin/setup-qos.sh
ExecStop=/sbin/tc qdisc del dev eth0 root

[Install]
WantedBy=multi-user.target
```

Enable:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now qos
```

After reboot, `tc -s qdisc show dev eth0` should reflect the policy.

---

## Step 7 — Modern alternative: CAKE qdisc

If you just want sane defaults for an internet uplink (single command does shape + AQM + flow fairness + DSCP awareness):

```bash
sudo tc qdisc add dev eth0 root cake bandwidth 100Mbit diffserv4
#   bandwidth   -> shape to this rate
#   diffserv4   -> 4-tier DSCP awareness (Voice / Video / Best Effort / Background)
```

CAKE is the "hands-off" option for home/SOHO routers and is generally recommended for asymmetric internet links over hand-built HTB hierarchies.

Verify:
```bash
tc -s qdisc show dev eth0
```

Persist with the same systemd-unit pattern.

---

## Step 8 — Inbound (ingress) shaping with IFB

`tc` is fundamentally an **egress** tool. To shape **incoming** traffic, redirect it through an **IFB (Intermediate Functional Block)** virtual device:

```bash
# Create the IFB
sudo modprobe ifb numifbs=1
sudo ip link set ifb0 up

# Redirect ingress of eth0 -> egress of ifb0
sudo tc qdisc add dev eth0 handle ffff: ingress
sudo tc filter add dev eth0 parent ffff: protocol all u32 \
    match u32 0 0 \
    action mirred egress redirect dev ifb0

# Now apply your shaping qdiscs on ifb0 instead of eth0
sudo tc qdisc add dev ifb0 root cake bandwidth 50Mbit
```

---

## Step 9 — Policing (drop excess instead of shaping)

Shaping buffers excess traffic; policing drops it. For an SLA enforcement point:

```bash
# Drop UDP traffic from a single source over 10 Mbps
sudo tc qdisc add dev eth0 handle ffff: ingress
sudo tc filter add dev eth0 parent ffff: protocol ip prio 1 \
    u32 match ip src 10.0.0.50/32 \
    action police rate 10mbit burst 32k drop
```

---

## Step 10 — eBPF classifier (advanced)

For complex matching (e.g., L7 inspection), use an eBPF program as the classifier:

```bash
# Compile your BPF program (out of scope here)
sudo tc qdisc add dev eth0 clsact
sudo tc filter add dev eth0 ingress bpf da obj /path/to/classifier.o sec classifier
```

This unlocks full programmability — Cisco can't compete here.

---

## Verification checklist

- [ ] `tc qdisc show dev eth0` shows your hierarchy
- [ ] `tc -s class show dev eth0` counters increment per class
- [ ] EF-marked traffic stays low-latency under saturation
- [ ] BE traffic gets shaped down once it reaches its `ceil`
- [ ] `tcpdump -i eth0 -nn -v` confirms DSCP markings
- [ ] After reboot, `qos.service` recreates the policy automatically

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `RTNETLINK answers: No such file or directory` | qdisc module not loaded | `modprobe sch_htb` (or relevant) |
| All traffic stays in default class | Filter not matching (DSCP mask wrong) | Use `0xFC` mask to ignore ECN; verify with `tcpdump -v` |
| Traffic doesn't see expected priorities | Filters at wrong parent or hierarchy mistakes | `tc -d qdisc show` for verbose hierarchy |
| Voice quality drops despite priority class | EF rate set too low | Increase `rate` of EF class |
| Burst-y throughput | `burst` parameter too small | Bump to 32k–64k for higher rates |
| Shaping below configured rate | Hardware queue full / NIC can't keep up | Reduce TSO/GSO with `ethtool -K eth0 tso off gso off` |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| Setup script | `/usr/local/sbin/setup-qos.sh` |
| Auto-start | `qos.service` (systemd unit) |
| Required modules | Auto-loaded by `tc` on first use |
| DSCP marking | `/etc/nftables.conf` (mangle chain) |

---

## When to use what

| Scenario | Recommendation |
|----------|----------------|
| Home/SOHO uplink with mixed traffic | `cake bandwidth X diffserv4` (one-liner) |
| Enterprise WAN edge with strict SLAs | HTB hierarchy + DSCP filters (this lab) |
| Datacenter east-west | Trust app marking + `fq_codel` everywhere |
| Defending against bursts | Police on ingress IFB |
| Complex L7 classification | eBPF classifier |

---

## Next steps

- [Lab 05 — nftables Firewall](../05-nftables-firewall/README.md) — combine ACLs + DSCP marking
- [Lab 28 — BFD](../28-bfd/README.md) — make sure your real-time path stays up
- [Lab 17 — GRE](../17-gre-tunnel/README.md) — QoS over tunnels (mind the MTU)
