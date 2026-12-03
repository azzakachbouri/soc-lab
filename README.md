# soc-lab: mini-SOC and detection engineering lab

A small Wazuh lab for learning alert investigation and detection engineering. Simulations run only on the isolated lab machines.

## Lab

| Machine | Role | Address | Network |
|---|---|---|---|
| Windows PC | Test client / admin | 192.168.56.1 | Host-only |
| Wazuh-Server (Ubuntu 22.04) | Wazuh 4.10.5 manager, indexer, dashboard | 192.168.56.101 | Adapter 1: NAT; Adapter 2: Host-only |
| agent-ubuntu | Monitored Ubuntu endpoint | 192.168.56.102 | Adapter 1: NAT; Adapter 2: Host-only |

## Progress

| Phase | Status |
|---|---|
| 1. Lab setup | **Completed** — agent enrolled; `auditd` is active and persistent `execve` rules are loaded on `agent-ubuntu` |
| 2. Attack simulation | **In progress** — manual SSH test documented; Atomic T1059.004 test generated an alert |
| 3. Custom detections | **Completed** — rule 100501 passed positive and benign near-miss checks; its Audit event source is configured persistently |
| 4. TCP-proxy logs | **In progress** — replayed proxy JSON was collected and decoded; final detection is pending |
| 5. Incident report | **Completed** — Atomic T1059.004 test documented with evidence and limitations |
| 6. Cloud logs (optional) | Planned |

## Documentation

- [Lab setup](docs/01-lab-setup.md)
- [Troubleshooting](docs/02-troubleshooting.md)
- [First alerts](docs/03-first-alerts.md)
- [Manual SSH test](docs/04-ssh-bruteforce-test.md)
- [Atomic Red Team](docs/04-atomic-exercise.md)
- [Detection engineering](docs/05-detections.md)
- [TCP-proxy integration](docs/06-proxy-integration.md)
- [Atomic test incident report](docs/incidents/atomic-t1059-004-report.md)
- [Incident report template](docs/incidents/incident-report-template.md)

## Architecture

```mermaid
flowchart LR
  Host[Windows host\n192.168.56.1] -->|SSH / test traffic| Agent[Ubuntu agent\n192.168.56.102\nWazuh agent + auditd]
  Agent -->|journald + /var/log/audit/audit.log| Manager[Wazuh manager\n192.168.56.101]
  Manager --> Indexer[Wazuh indexer]
  Indexer --> Dashboard[Wazuh dashboard]
```

On `agent-ubuntu`, `auditd` is active, persistent execution rules are loaded from `/etc/audit/rules.d/soc-lab.rules`, and Wazuh collects `/var/log/audit/audit.log`. The tracked copy is [`detections/audit/soc-lab.rules`](detections/audit/soc-lab.rules).

## Before the Atomic test

Confirm `agent-ubuntu` is Active, send a probe and verify its alert, wait 30 seconds after any agent restart, then take a clean VM snapshot. Read the selected test's prerequisites and cleanup instructions before running it.

## Security

No passwords, keys, or VM files belong in this repository. See `.gitignore`.

## AI use

AI assistance helped with troubleshooting, documentation, and drafting configuration and detection logic. I tested the rules and verified the results in my Wazuh lab.
