# Lab 00 — Containerlab: Your Networking Lab on a Single Linux Host

## Why this lab matters

Before you can practice routing, switching, BGP, OSPF, or any other protocol, you need a place to run multiple "routers" and "switches" without buying physical hardware. Traditional options like GNS3 or EVE-NG require heavy VMs and more RAM. **Containerlab** runs network operating systems (FRR, BIRD, SONiC, Arista cEOS, Nokia SR Linux, etc.) as **containers** on a single Linux host — fast, lightweight, and declarative.

By the end of this lab, you will:
- Have Containerlab installed and running on Ubuntu/Debian
- Know how to define a topology in YAML
- Spin up a 2-router FRR lab and ping between routers
- Tear it down and clean up

Every later lab in this repository assumes Containerlab is installed.

---

## Prerequisites

| Requirement | Why |
|-------------|-----|
| Ubuntu 22.04+ or Debian 12+ | Recent kernel needed for namespaces and bridges |
| 4 GB RAM minimum (8 GB recommended) | Each router uses ~50–200 MB |
| 10 GB free disk | Container images are ~100–500 MB each |
| `sudo` access | Containerlab needs to create namespaces, bridges, veth pairs |
| Internet access | To pull container images |

---

## Architecture

This is a **single-host lab**. You only need **one Linux machine** (your laptop, a VM, or a cloud VM). Containerlab will create as many "routers" as you ask for inside Linux network namespaces, all running on that single host.

### Topology for this lab (2 routers connected back-to-back)

```
   Host: ubuntu-lab (your machine)
   ┌──────────────────────────────────────┐
   │                                      │
   │   ┌──────────┐         ┌──────────┐  │
   │   │  r1      │ eth1    │   r2     │  │
   │   │  FRR     │─────────│   FRR    │  │
   │   │ 10.0.0.1 │  /30    │ 10.0.0.2 │  │
   │   └──────────┘         └──────────┘  │
   │                                      │
   │   (Each router is a container in a   │
   │    Linux network namespace)          │
   └──────────────────────────────────────┘
```

### IP addressing plan

| Device | Interface | IP | Purpose |
|--------|-----------|-----|---------|
| r1     | eth1      | 10.0.0.1/30 | Link to r2 |
| r1     | lo (loopback) | 1.1.1.1/32 | Router ID |
| r2     | eth1      | 10.0.0.2/30 | Link to r1 |
| r2     | lo (loopback) | 2.2.2.2/32 | Router ID |

---

## Step 1 — Install Docker (Containerlab's runtime)

Containerlab uses Docker (or Podman) under the hood to run each router as a container.

```bash
# Update package index and install prerequisites
sudo apt update                                          # refresh apt cache
sudo apt install -y ca-certificates curl gnupg lsb-release

# Add Docker's official GPG key (so apt can verify the package)
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the Docker repository to apt sources
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker engine and CLI
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin

# Make Docker start automatically on boot (PERSISTENCE)
sudo systemctl enable --now docker                       # enable + start now
sudo systemctl status docker --no-pager                  # verify it's running

# Allow your user to run docker without sudo (logout/login required after)
sudo usermod -aG docker $USER
```

> **Persistence note:** `systemctl enable docker` writes a symlink in `/etc/systemd/system/multi-user.target.wants/docker.service`, ensuring Docker starts on every reboot.

---

## Step 2 — Install Containerlab

```bash
# Download and install Containerlab using its official installer
bash -c "$(curl -sL https://get.containerlab.dev)"

# Verify installation
containerlab version                                     # should print version info
```

The installer places the `containerlab` binary at `/usr/bin/containerlab`. No systemd service is needed — Containerlab is a CLI tool that orchestrates Docker containers on demand.

---

## Step 3 — Pull the FRR container image

[FRRouting (FRR)](https://frrouting.org/) is the open-source routing suite we'll use as our "router OS" throughout these labs.

```bash
# Pull the latest FRR image (~150 MB)
docker pull frrouting/frr:latest

# Confirm the image is local
docker images | grep frr
```

---

## Step 4 — Define the topology in YAML

Create a folder for this lab and write a topology file.

```bash
mkdir -p ~/clab-labs/00-hello-frr
cd ~/clab-labs/00-hello-frr
```

Create the file `topology.clab.yml`:

```yaml
# topology.clab.yml — minimal 2-router FRR lab
name: hello-frr                  # name of the lab; becomes the container prefix

topology:
  nodes:
    r1:                          # first router
      kind: linux                # generic Linux kind (we'll use FRR image)
      image: frrouting/frr:latest
      exec:                      # commands to run inside container at startup
        - touch /etc/frr/vtysh.conf
        - sed -i 's/^zebra=no/zebra=yes/' /etc/frr/daemons
        - /usr/lib/frr/frrinit.sh start

    r2:
      kind: linux
      image: frrouting/frr:latest
      exec:
        - touch /etc/frr/vtysh.conf
        - sed -i 's/^zebra=no/zebra=yes/' /etc/frr/daemons
        - /usr/lib/frr/frrinit.sh start

  links:
    # One physical link between r1 and r2; eth1 on each side
    - endpoints: ["r1:eth1", "r2:eth1"]
```

**What this file says:**
- `name: hello-frr` — Containerlab will prefix containers with `clab-hello-frr-`
- `kind: linux` — generic Linux container (vs. `nokia_srlinux`, `arista_ceos`, etc.)
- `exec:` — commands run inside each container after creation, here starting FRR's daemons
- `links:` — defines a virtual ethernet (veth) pair connecting the two routers

---

## Step 5 — Deploy the lab

```bash
# Start the lab (must be run from the directory containing the YAML)
sudo containerlab deploy -t topology.clab.yml

# Expected output: a table listing both routers with their IPv4/IPv6 mgmt IPs
```

Containerlab will:
1. Pull the FRR image if missing
2. Create a Docker bridge `clab` (management network) — one-time
3. Start two containers `clab-hello-frr-r1` and `clab-hello-frr-r2`
4. Create a veth pair connecting `r1:eth1 ↔ r2:eth1`
5. Run the `exec` commands to start FRR

---

## Step 6 — Configure IP addresses and ping

Open a shell on r1:

```bash
# Drop into r1's shell
sudo docker exec -it clab-hello-frr-r1 bash
```

Inside r1, configure the link:

```bash
# Bring eth1 up and assign an IP
ip link set eth1 up                                      # bring interface up
ip addr add 10.0.0.1/30 dev eth1                         # assign IPv4

# Assign a loopback (used as Router ID later)
ip addr add 1.1.1.1/32 dev lo                            # add to existing loopback

# Exit back to host
exit
```

Now r2 (in another terminal):

```bash
sudo docker exec -it clab-hello-frr-r2 bash
ip link set eth1 up
ip addr add 10.0.0.2/30 dev eth1
ip addr add 2.2.2.2/32 dev lo
exit
```

---

## Step 7 — Verify connectivity

```bash
# From the host, ping r2's link IP via r1's namespace
sudo docker exec clab-hello-frr-r1 ping -c 3 10.0.0.2

# Expected: 3 successful pings, 0% packet loss
```

You can also enter FRR's CLI (vtysh):

```bash
sudo docker exec -it clab-hello-frr-r1 vtysh
```

Inside vtysh:
```
r1# show interface eth1
r1# show ip route
r1# exit
```

---

## Step 8 — Tear down the lab

```bash
# From the directory containing topology.clab.yml
sudo containerlab destroy -t topology.clab.yml --cleanup

# --cleanup also removes the lab directory and any persistent files
```

---

## Persistence summary

| What | How it persists |
|------|-----------------|
| Docker daemon | `systemctl enable docker` |
| Containerlab binary | Installed to `/usr/bin/`, available globally |
| Lab topologies | Saved as YAML in `~/clab-labs/<name>/` |
| Lab state between reboots | **Containers stop on reboot.** Re-run `containerlab deploy -t topology.clab.yml` to recreate. Persistent in-container config requires bind-mounting `/etc/frr/` (covered in later labs) |

---

## Verification checklist

- [ ] `docker --version` returns a version
- [ ] `containerlab version` returns a version
- [ ] `sudo containerlab deploy` succeeds with no errors
- [ ] `docker ps` shows two `clab-hello-frr-*` containers
- [ ] `ping` between r1 and r2 succeeds
- [ ] `sudo containerlab destroy` cleans everything up

---

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `permission denied` on `docker ps` | User not in `docker` group yet | Logout / login; run `newgrp docker` |
| `image not found` | FRR image not pulled | `docker pull frrouting/frr:latest` |
| ping fails between r1 and r2 | IP not configured or interface down | `ip link show eth1`, `ip addr show eth1` inside container |
| Lab survives reboot but routers are unreachable | Containers stopped | Re-run `containerlab deploy -t topology.clab.yml` |

---

## Next steps

You now have a functional networking lab. Move on to:
- [Lab 01 — VLANs (802.1Q)](../01-vlans-8021q/README.md)
- [Lab 04 — Static Routing](../04-static-routing/README.md)
- [Lab 09 — OSPF with FRR](../09-ospf-frr/README.md)
