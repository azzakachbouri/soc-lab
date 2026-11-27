# soc-lab: mini-SOC and detection engineering lab

A small Wazuh lab for learning alert investigation and detection engineering. Simulations run only on the isolated lab machines.

## Lab

| Machine | Role | Address | Network |
|---|---|---|---|
| Windows PC | Test client / admin | 192.168.56.1 | Host-only |
| Wazuh-Server (Ubuntu 22.04) | Wazuh 4.10.5 manager, indexer, dashboard | 192.168.56.101 | NAT + Host-only |
| agent-ubuntu | Monitored Ubuntu endpoint | 192.168.56.102 | NAT + Host-only |

## Progress

| Phase | Status |
|---|---|
| 1. Lab setup | Running; agent enrolled |
| 2. Attack simulation | Manual SSH test documented; Atomic T1059.004 test generated an alert |
| 3. Custom detections | Rule 100501 passed positive and benign near-miss checks |
| 4. TCP-proxy logs | Planned |
| 5. Incident report | Planned |
| 6. Cloud logs (optional) | Planned |

## Documentation

- [Lab setup](docs/01-lab-setup.md)
- [Troubleshooting](docs/02-troubleshooting.md)
- [First alerts](docs/03-first-alerts.md)
- [Manual SSH test](docs/04-ssh-bruteforce-test.md)
- [Atomic Red Team](docs/04-atomic-exercise.md)
- [Detection engineering](docs/05-detections.md)
- [TCP-proxy integration](docs/06-proxy-integration.md)
- [Incident report template](docs/incidents/incident-report-template.md)

## Architecture

```mermaid
flowchart LR
  Host[Windows host\n192.168.56.1] -->|SSH / test traffic| Agent[Ubuntu agent\n192.168.56.102]
  Agent -->|collected events| Manager[Wazuh manager\n192.168.56.101]
  Manager --> Indexer[Wazuh indexer]
  Indexer --> Dashboard[Wazuh dashboard]
```

## Before the Atomic test

Confirm `agent-ubuntu` is Active, send a probe and verify its alert, wait 30 seconds after any agent restart, then take a clean VM snapshot. Read the selected test's prerequisites and cleanup instructions before running it.

## Security

No passwords, keys, or VM files belong in this repository. See `.gitignore`.
