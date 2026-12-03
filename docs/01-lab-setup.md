# Lab setup

## Environment

| VM           | OS                  | Resources                    | Network                              | Address        |
| ------------ | ------------------- | ---------------------------- | ------------------------------------ | -------------- |
| Wazuh-Server | Ubuntu Server 22.04 | 8 GB RAM, 4 vCPU, 50 GB disk | Adapter 1: NAT; Adapter 2: Host-only | 192.168.56.101 |
| agent-ubuntu | Ubuntu clone        | 2 GB RAM, 2 vCPU             | Adapter 1: NAT; Adapter 2: Host-only | 192.168.56.102 |

Both VMs reach each other on the Host-only network (`192.168.56.0/24`). Wazuh traffic uses this network; the agent route to the manager is via `enp0s8`.

## Wazuh components (4.10.5)

- **Agent:** collects endpoint logs and sends events.
- **Manager:** decodes events and applies rules.
- **Indexer:** stores searchable alerts.
- **Dashboard:** lets you investigate alerts.

The manager also monitors itself as agent `000`.

## Linux Audit on `agent-ubuntu`

`auditd` is installed and active. The Wazuh agent is configured to collect `/var/log/audit/audit.log`. The tested execution rules are saved in [`detections/audit/soc-lab.rules`](../detections/audit/soc-lab.rules); they record `execve` events for effective user ID 1000 on 32-bit and 64-bit syscall interfaces using the `audit-wazuh-c` key. Wazuh rule 100501 uses these records to detect Bash scripts launched from `/tmp`.

**Persistent rules are installed and loaded** on `agent-ubuntu` in `/etc/audit/rules.d/soc-lab.rules`. They record `execve` events for effective UID 1000 on both 64-bit and 32-bit syscall interfaces. The tracked copy is [`detections/audit/soc-lab.rules`](../detections/audit/soc-lab.rules).

Installation and load commands used:

```bash
sudo tee /etc/audit/rules.d/soc-lab.rules >/dev/null <<'EOF'
# Record program executions by the lab account, UID 1000.
-a always,exit -F arch=b64 -S execve -F euid=1000 -k audit-wazuh-c
-a always,exit -F arch=b32 -S execve -F euid=1000 -k audit-wazuh-c
EOF

sudo augenrules --check
sudo augenrules --load
sudo auditctl -l | grep 'audit-wazuh-c'
```

`augenrules` combines `.rules` files from `/etc/audit/rules.d/` and loads them into Audit. Saving the rules there makes them available at boot; `auditctl -l` confirms the rules are active now. [Ubuntu `augenrules` manual](https://manpages.ubuntu.com/manpages/focal/man8/augenrules.8.html)

These rules record every program execution by the lab account, so normal activity can create many routine Audit events. The scope is limited to effective UID 1000.

**Persistence check (Nov 27, 2026):** after rebooting `agent-ubuntu`, `auditd` was `active`, both `audit-wazuh-c` rules appeared in `sudo auditctl -l`, and the Wazuh agent state was `connected`. This confirms the rules loaded again at startup.

## Enrollment and snapshots

`agent-ubuntu` is enrolled as agent `001`. The dashboard has shown it Active.

![Agents page showing agent-ubuntu Active](../images/agents-active.png)

- `wazuh-installe-ok` — Wazuh-Server
- `agent-enrolle-ok` — agent-ubuntu

## Clone note

The clone inherited a VirtualBox shared-folder line in `/etc/fstab`. It was commented out on <2026-12-03 11:07:21>. The reboot on Nov 27, 2026 completed normally, and `systemctl --failed` listed no failed units. See [Troubleshooting](02-troubleshooting.md).
