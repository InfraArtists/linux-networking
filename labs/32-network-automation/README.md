# Lab 32 — Network Automation: Ansible + FRR + CI/CD

## Why this lab matters

Configuring routers by hand doesn't scale beyond a handful of devices. Once you have ten routers, you need a repeatable, auditable, version-controlled way to push config — and that's **network automation**. The Linux ecosystem leads the open-source automation world: **Ansible**, **Netmiko**, **NAPALM**, **gnmic**, **Containerlab + tests in CI**.

By the end of this lab, you will:
- Use Ansible to push FRR config to multiple routers
- Validate config in CI before merging (Containerlab + pyATS)
- Stream telemetry with **gNMI** (modern push-based monitoring)
- Manage everything in Git with proper review workflows

---

## Prerequisites

- [Lab 00 — Containerlab](../00-lab-setup-containerlab/README.md) — for the lab environment
- [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md) — your routers should already work manually
- Comfort with Git, basic Python, YAML

---

## Architecture

We need:
- **1 control node** (your laptop / a CI runner) running Ansible
- **N target devices** running FRR (any number — from a 2-router lab to a 200-router fabric)

```
                     ┌─────────────────────────┐
                     │   control node          │
                     │   (Ansible + Git)       │
                     │                          │
                     │   /etc/ansible/...       │
                     │   inventory.yaml         │
                     │   group_vars/all.yaml    │
                     │   roles/frr-base/        │
                     └────────────┬────────────┘
                                  │ SSH (port 22)
                ┌─────────────────┼─────────────────┐
                ▼                 ▼                 ▼
         ┌──────────┐       ┌──────────┐       ┌──────────┐
         │   r1     │       │   r2     │       │   r3     │
         │ FRR      │       │ FRR      │       │ FRR      │
         └──────────┘       └──────────┘       └──────────┘
```

---

## Step 1 — Install Ansible (on the control node)

```bash
sudo apt update
sudo apt install -y ansible python3-pip openssh-client

# The collections we'll use
ansible-galaxy collection install ansible.posix
ansible-galaxy collection install community.general
ansible-galaxy collection install community.network        # legacy network modules
ansible-galaxy collection install ansible.netcommon

# Verify
ansible --version
```

---

## Step 2 — SSH key prep

```bash
# Generate a key (if you don't already have one)
ssh-keygen -t ed25519 -f ~/.ssh/lab -C "lab-automation"

# Copy public key to each FRR router (assume root access)
for host in r1 r2 r3; do
  ssh-copy-id -i ~/.ssh/lab.pub root@$host
done

# Test passwordless login
ssh -i ~/.ssh/lab root@r1 hostname
```

---

## Step 3 — Project layout

```bash
mkdir -p ~/network-automation/{group_vars,host_vars,roles/frr-base/{tasks,templates,handlers,defaults}}
cd ~/network-automation

git init
```

Final layout:
```
network-automation/
├── inventory.yaml           # which hosts exist
├── group_vars/
│   └── all.yaml             # vars for all hosts
├── host_vars/
│   ├── r1.yaml              # per-host vars
│   ├── r2.yaml
│   └── r3.yaml
├── roles/
│   └── frr-base/
│       ├── tasks/main.yaml
│       ├── templates/frr.conf.j2
│       └── handlers/main.yaml
└── playbooks/
    └── deploy-frr.yaml
```

---

## Step 4 — Inventory

`inventory.yaml`:

```yaml
all:
  hosts:
    r1:
      ansible_host: 192.168.122.11
      router_id: 1.1.1.1
      asn: 65001
    r2:
      ansible_host: 192.168.122.12
      router_id: 2.2.2.2
      asn: 65001
    r3:
      ansible_host: 192.168.122.13
      router_id: 3.3.3.3
      asn: 65001
  children:
    routers:
      hosts:
        r1: {}
        r2: {}
        r3: {}
```

---

## Step 5 — Group variables

`group_vars/all.yaml`:

```yaml
ansible_user: root
ansible_ssh_private_key_file: ~/.ssh/lab
ansible_python_interpreter: /usr/bin/python3

# Common FRR settings
frr_password: ChangeMeReally
frr_enable_password: ChangeMeAlsoReally
frr_log_level: informational

# OSPF
ospf_area: 0
ospf_networks:
  - 10.0.0.0/8

# BGP
bgp_neighbors: []                # overridden per host
```

---

## Step 6 — Per-host variables

`host_vars/r1.yaml`:

```yaml
loopback_ip: 1.1.1.1
interfaces:
  eth1:
    ip: 10.0.12.1/30
    description: "to r2"
  eth2:
    ip: 10.0.13.1/30
    description: "to r3"

bgp_neighbors:
  - peer_ip: 10.0.13.3
    remote_as: 65002
    description: "eBGP to r3"
```

(Similar files for r2 and r3.)

---

## Step 7 — FRR config template

`roles/frr-base/templates/frr.conf.j2`:

```jinja
! Managed by Ansible — do not edit by hand
frr version 8.x
frr defaults traditional
hostname {{ inventory_hostname }}
log syslog informational

password {{ frr_password }}
enable password {{ frr_enable_password }}

!
interface lo
 ip address {{ loopback_ip }}/32
!
{% for iface, cfg in interfaces.items() %}
interface {{ iface }}
 description {{ cfg.description }}
 ip address {{ cfg.ip }}
!
{% endfor %}

router ospf
 ospf router-id {{ router_id }}
{% for net in ospf_networks %}
 network {{ net }} area {{ ospf_area }}
{% endfor %}
 passive-interface lo
!

router bgp {{ asn }}
 bgp router-id {{ router_id }}
{% for nbr in bgp_neighbors %}
 neighbor {{ nbr.peer_ip }} remote-as {{ nbr.remote_as }}
 neighbor {{ nbr.peer_ip }} description "{{ nbr.description }}"
{% endfor %}
 !
 address-family ipv4 unicast
{% for nbr in bgp_neighbors %}
  neighbor {{ nbr.peer_ip }} activate
{% endfor %}
  network {{ loopback_ip }}/32
 exit-address-family
!
line vty
!
```

---

## Step 8 — Tasks

`roles/frr-base/tasks/main.yaml`:

```yaml
---
- name: Ensure FRR is installed
  apt:
    name:
      - frr
      - frr-pythontools
    state: present
    update_cache: yes

- name: Enable required FRR daemons
  lineinfile:
    path: /etc/frr/daemons
    regexp: "^{{ item }}=.*"
    line: "{{ item }}=yes"
  loop:
    - ospfd
    - bgpd
    - bfdd
  notify: restart frr

- name: Render frr.conf
  template:
    src: frr.conf.j2
    dest: /etc/frr/frr.conf
    owner: frr
    group: frr
    mode: '0640'
    backup: yes
  notify: reload frr

- name: Ensure FRR is enabled at boot and running
  systemd:
    name: frr
    enabled: yes
    state: started
```

`roles/frr-base/handlers/main.yaml`:

```yaml
---
- name: restart frr
  systemd:
    name: frr
    state: restarted

- name: reload frr
  command: vtysh -b
  # 'vtysh -b' is FRR's safe reload — applies frr.conf without dropping sessions
```

---

## Step 9 — Top-level playbook

`playbooks/deploy-frr.yaml`:

```yaml
---
- name: Deploy FRR baseline + OSPF + BGP
  hosts: routers
  gather_facts: yes
  become: yes

  pre_tasks:
    - name: Verify SSH connectivity
      ping:

  roles:
    - role: ../roles/frr-base
```

Run it:

```bash
ansible-playbook -i inventory.yaml playbooks/deploy-frr.yaml --check         # dry-run
ansible-playbook -i inventory.yaml playbooks/deploy-frr.yaml                  # apply
ansible-playbook -i inventory.yaml playbooks/deploy-frr.yaml --diff           # show what changed
```

---

## Step 10 — Verify

```bash
# Run an ad-hoc command on every router
ansible -i inventory.yaml routers -m shell -a "vtysh -c 'show ip ospf neighbor'"
ansible -i inventory.yaml routers -m shell -a "vtysh -c 'show bgp summary'"

# Or use Ansible's network_cli (if you prefer):
# ansible -i inventory.yaml routers -m frr_command -a "commands='show running-config'"
```

---

## Step 11 — Validate in CI with Containerlab + pyATS

Pre-merge validation: every PR spins up a temporary Containerlab topology, applies the proposed config, runs tests.

`.github/workflows/test.yaml`:

```yaml
name: network-validation
on:
  pull_request:

jobs:
  validate:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4

      - name: Install Containerlab
        run: bash -c "$(curl -sL https://get.containerlab.dev)"

      - name: Spin up topology
        run: sudo containerlab deploy -t test/topology.clab.yml

      - name: Apply Ansible config
        run: |
          ansible-playbook -i inventory.yaml playbooks/deploy-frr.yaml

      - name: Run pyATS tests
        run: |
          pip install pyats genie
          pyats run job test/connectivity_job.py

      - name: Tear down
        if: always()
        run: sudo containerlab destroy -t test/topology.clab.yml --cleanup
```

A simple pyATS job (`test/connectivity_job.py`):

```python
from pyats.easypy import run

def main():
    run(testscript='test/test_ospf.py')
```

`test/test_ospf.py`:

```python
import re
from pyats import aetest, topology

class CommonSetup(aetest.CommonSetup):
    @aetest.subsection
    def connect_to_devices(self, testbed):
        testbed.connect()

class CheckOSPF(aetest.Testcase):
    @aetest.test
    def all_neighbors_full(self, testbed):
        for dev in testbed.devices.values():
            out = dev.execute("vtysh -c 'show ip ospf neighbor'")
            assert "Full" in out, f"{dev.name} has no OSPF neighbor in Full state"
```

Now every PR gets automatically tested before it can merge.

---

## Step 12 — Streaming telemetry with gNMI

`gnmic` is the de-facto Linux gNMI client.

```bash
# Install
sudo apt install -y wget
bash -c "$(curl -sL https://get-gnmic.openconfig.net)"

# Subscribe to interface counters from r1 (FRR has gNMI exposure via gobgp+grpc)
gnmic -a r1:57400 --insecure subscribe \
    --path "/interfaces/interface[name=eth1]/state/counters" \
    --mode stream
```

For full-stack telemetry, pair with **Telegraf** (gnmi input plugin) → **InfluxDB** → **Grafana**.

---

## Step 13 — Inventory from a single source of truth (NetBox)

In production, don't hand-maintain `inventory.yaml`. Pull from **NetBox**:

```bash
ansible-galaxy collection install netbox.netbox
```

`inventory.yaml`:
```yaml
plugin: netbox.netbox.nb_inventory
api_endpoint: https://netbox.example.com
token: <netbox token>
group_by:
  - role
  - site
```

Now `ansible-inventory` queries NetBox at runtime — your single source of truth.

---

## Verification checklist

- [ ] `ansible -m ping all` succeeds on every host
- [ ] `--check` shows no diff after a clean apply
- [ ] FRR `vtysh -c 'show running-config'` matches the rendered template
- [ ] OSPF and BGP converge correctly across all routers
- [ ] After config change, `--diff` highlights only the intended lines
- [ ] CI pipeline blocks merges that break OSPF adjacency

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Authentication failure` | Wrong SSH key / user | Check `ansible_ssh_private_key_file` and `ansible_user` |
| Template syntax error | Jinja2 mistake | `ansible-playbook --check` highlights the line |
| `vtysh -b` not reloading config | Some changes need `restart` not `reload` | Use the `restart frr` handler when daemons added/removed |
| Idempotency broken | Module producing different output each run | Use `template` (file-based) over `command`/`shell` for config |
| CI passes but prod breaks | Lab differs from prod (versions, vendor mix) | Pin FRR version in both; Containerlab supports specific images |

---

## Persistence summary

| Component | Mechanism |
|-----------|-----------|
| Source of truth | Git repo |
| Variables | `inventory.yaml` + `group_vars/` + `host_vars/` |
| Config template | Jinja2 → `/etc/frr/frr.conf` (atomic write) |
| Validation | CI pipeline (GitHub Actions / GitLab CI) |
| Runtime config | Ansible-managed `/etc/frr/frr.conf` (with `backup: yes`) |

---

## Recommended workflow

```
┌────────────┐   git push    ┌────────────┐   merge  ┌────────────┐
│  developer │ ─────────────►│   CI tests │─────────►│  prod apply│
│  (laptop)  │               │ Containerlab│          │ Ansible    │
└────────────┘               │ + pyATS     │          │ on routers │
                             └────────────┘          └────────────┘
```

1. Developer edits a `host_vars/*.yaml` file or template, opens a PR.
2. CI spins up Containerlab, applies the config, runs pyATS tests.
3. If tests pass and a reviewer approves, the PR merges.
4. A protected branch trigger runs `ansible-playbook` against production.

This is **how modern networks run**.

---

## Next steps

- [Lab 09 — OSPF (FRR)](../09-ospf-frr/README.md) — the protocol you're automating
- [Lab 11 — BGP (FRR)](../11-bgp-frr/README.md) — automating BGP at scale
- [Lab 00 — Containerlab](../00-lab-setup-containerlab/README.md) — the CI lab platform
