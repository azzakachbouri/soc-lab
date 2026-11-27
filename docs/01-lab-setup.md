# Lab setup

## Environment

| VM | OS | Resources | Network | Address |
|---|---|---|---|---|
| Wazuh-Server | Ubuntu Server 22.04 | 8 GB RAM, 4 vCPU, 50 GB disk | NAT + Host-only | 192.168.56.101 |
| agent-ubuntu | Ubuntu clone | 2 GB RAM, 2 vCPU | NAT + Host-only | 192.168.56.102 |

Both VMs reach each other on the Host-only network (`192.168.56.0/24`). Wazuh traffic uses this network; the agent route to the manager is via `enp0s8`.

## Wazuh components (4.10.5)

- **Agent:** collects endpoint logs and sends events.
- **Manager:** decodes events and applies rules.
- **Indexer:** stores searchable alerts.
- **Dashboard:** lets you investigate alerts.

The manager also monitors itself as agent `000`.

## Enrollment and snapshots

`agent-ubuntu` is enrolled as agent `001`. The dashboard has shown it Active.

- `wazuh-installe-ok` — Wazuh-Server
- `agent-enrolle-ok` — agent-ubuntu

## Clone note

The clone inherited a VirtualBox shared-folder line in `/etc/fstab`. It is now commented out. Confirm a normal boot after restart; see [Troubleshooting](02-troubleshooting.md).
