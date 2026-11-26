# soc-lab: mini-SOC and detection engineering lab

A small home SOC built with Wazuh to learn detection engineering: simulate
attacks, read the alerts, and write my own detection rules mapped to MITRE ATT&CK.

All attack simulations run only on my own isolated lab VMs.

## Lab

| Machine                            | Role                                     | Address        |
| ---------------------------------- | ---------------------------------------- | -------------- |
| Windows PC (VirtualBox host)       | attacker / admin workstation             | 192.168.56.1   |
| Wazuh-Server (Ubuntu Server 22.04) | Wazuh 4.10.5 manager, indexer, dashboard | 192.168.56.101 |
| agent-ubuntu (Ubuntu)              | monitored endpoint with the Wazuh agent  | 192.168.56.102 |

## Progress

| Phase                                       | Status  |
| ------------------------------------------- | ------- |
| 1. Lab setup                                | installed; verify agent after fixing clone boot issue |
| 2. Attack simulation (Atomic Red Team)      | next    |
| 3. Own detection rules mapped to ATT&CK     | planned |
| 4. Integrate my TCP-proxy monitoring logs   | planned |
| 5. Incident report and architecture diagram | planned |
| 6. Cloud log extension (optional)           | planned |

## Documentation

- [01 Lab setup](docs/01-lab-setup.md)
- [02 Troubleshooting](docs/02-troubleshooting.md)
- [03 First alerts](docs/03-first-alerts.md)
- [04 Atomic Red Team exercise](docs/04-atomic-exercise.md)
- [05 Detection engineering](docs/05-detections.md)
- [06 TCP-proxy integration](docs/06-proxy-integration.md)
- [Incident report worksheet](docs/incidents/incident-report-template.md)

## Architecture

```mermaid
flowchart LR
  Host[Windows host\n192.168.56.1] -->|SSH / lab traffic| Agent[Ubuntu endpoint + Wazuh agent\n192.168.56.102]
  Agent -->|collected events| Manager[Wazuh manager\n192.168.56.101]
  Manager --> Indexer[Wazuh indexer]
  Indexer --> Dashboard[Wazuh dashboard]
  Manager -->|self-monitoring agent 000| Indexer
```

## Current next step

Before running an Atomic Red Team test, fix the cloned endpoint's stale shared-folder
entry in `/etc/fstab` and reboot it once. The current entry can send the VM into
emergency mode on boot; see [troubleshooting](docs/02-troubleshooting.md). Then
confirm `agent-ubuntu` is Active in Wazuh and take a clean snapshot. Phase 2 is a
manual lab exercise: select a test, inspect its prerequisites, effects, and cleanup,
and record the observed events in the worksheet. No attack simulation is claimed
until that evidence is filled in.

## Security note

No passwords, keys or VM files are stored in this repository (see `.gitignore`).
