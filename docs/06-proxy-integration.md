# TCP-proxy monitoring log integration

**Status:** in progress. The proxy project remains separate from this Wazuh lab. I replayed saved JSON events through `agent-ubuntu` and confirmed that Wazuh can decode them. A live scan from my PC produced a new event in `events.jsonl` on Dec 13, 2026, but I have not forwarded it to Wazuh or written the final detection.

## Proxy event source

The proxy project is in the separate `teleinfo` folder on the Windows host. It writes one JSON event per line to `events.jsonl`. The replayed records are historical examples, not live activity. In the events I tested, `source_ip` is `172.18.0.1`, the gateway of the Docker network `teleinfo_default`, not the address of a real client. Same-IP correlation with SSH alerts therefore does not work with the proxy running in Docker (see "Findings and limitations").

## Replay check (Dec 2, 2026)

1. I copied three saved `SCAN_DETECTED` lines to `/var/log/proxy/events.jsonl` on `agent-ubuntu`.
2. I added a JSON `<localfile>` entry for that path in the agent's `/var/ossec/etc/ossec.conf`. The log collector reported `Analyzing file: '/var/log/proxy/events.jsonl'`, and the agent was connected.
3. On the manager, `wazuh-logtest` decoded the sample as `json` and extracted `type`, `source_ip`, `severity`, `mitre_technique`, and other fields.
4. For an end-to-end check, I added temporary rule **100502**, matching JSON events with `type=SCAN_DETECTED`. The rule configuration check returned `exit=0`; after restarting the manager, both manager and agent were Active. Appending the sample twice produced two rule-100502 alerts in the dashboard.

![Wazuh dashboard showing two proxy pipeline-check alerts](../images/proxy-scan-pipeline-check.png)

**What this proves:** the agent read the JSON file, sent the events, and the manager decoded and matched them. These were replayed records, not new scans.

## Remaining work

- Confirm that temporary rule 100502 is removed from the manager's rules file; keep the JSON log-collection setting on the agent.
- Fill in the detection table (event types, levels, ATT&CK IDs).
- Write and test the chosen rule or rules, including a benign near-miss, then document the outcome.
- Correlate proxy scans with SSH alerts by time window, not by address, and state the weakness: no identity link between the two events.
- Clean up the lab: remove the temporary firewall rule "temp-proxy-6000", turn off firewall drop logging, run `docker compose down`.

## Event format

The Docker Compose project `teleinfo` writes one JSON event per line to `events.jsonl`. A real event has this format:

```json
{"timestamp": "...", "agent_id": null, "type": "SCAN_DETECTED", "source_ip": "172.18.0.1", "severity": "medium", "mitre_technique": "T1046", "message": "..."}
```

In `wazuh-logtest`, the built-in `json` decoder extracts `type`, `source_ip`, `severity`, `mitre_technique`, `message`, and `timestamp`. Phase 3 shows no matching rule, so these events currently produce no alert.

Built-in rule 86600 is level 0 and has the name `Suricata messages`. It requires `timestamp` and `event_type`. The proxy uses `type`, so rule 86600 does not match. The proxy rules will be standalone rules based on `decoded_as json`.

## Findings and limitations

The Docker network `teleinfo_default` has subnet `172.18.0.0/16` and gateway `172.18.0.1`. The proxy publishes host port `6000` with `6000:6000`. Two listeners exist on port 6000 on the host:

| Listener | Address |
|---|---|
| `com.docker.backend` | `0.0.0.0:6000` |
| `wslrelay` | `127.0.0.1:6000` |

A scan from the PC through `localhost:6000` made six zero-byte connections and produced a `SCAN_DETECTED` event. The event had `source_ip` `172.18.0.1` and timestamp `2026-12-13T11:00:39`.

From `agent-ubuntu`, `nc` to `192.168.56.1:6000` timed out. Routing was correct:

```text
ip route get 192.168.56.1
```

The route uses `enp0s8` and source `192.168.56.102`. From the PC, this check succeeded:

```powershell
Test-NetConnection 192.168.56.1 -Port 6000
```

The Windows Firewall log showed DROP entries for TCP traffic from `192.168.56.102` to `192.168.56.1:6000`, process PID `24980` (`com.docker.backend`). A temporary inbound allow rule restricted to `192.168.56.102` did not fix the timeout.

An inbound Block rule named `com.docker.backend.exe` exists on the Public profile. The host-only adapter does not appear in `Get-NetConnectionProfile`; only the Wi-Fi network appears, as Public.

**Hypothesis:** the `com.docker.backend.exe` Block rule takes precedence over the temporary allow rule and causes the drops.

**Hypothesis:** Docker rewrites the source address of connections arriving through its port publishing, which would explain `172.18.0.1`.

**Not tested:** whether Docker would preserve the VM source address `192.168.56.102` on the VM-to-proxy path.

## Design decision: correlation by time window

Proxy events report `172.18.0.1`, while SSH alerts report `192.168.56.1`. The source addresses do not match, so correlation by source address does not work in this setup.

The current design correlates the proxy event and the failed SSH login by time window. The weakness is that a time window has no identity link: any scan plus any failed SSH login in the window would match. This is acceptable for a one-attacker lab.

Fresh proxy events will be sent to the agent by appending lines over SSH from the PC.

## Detection table

| Event type | Alert? | Level | ATT&CK ID | Why |
|---|---|---|---|---|
| TODO(owner) | TODO(owner) | TODO(owner) | TODO(owner) | TODO(owner) |

## Test log

| Date (UTC) | What I ran | Expected | Observed |
|---|---|---|---|
| TODO(owner) | TODO(owner) | TODO(owner) | TODO(owner) |

## Cleanup

- [ ] Remove the temporary firewall rule `temp-proxy-6000`
- [ ] Turn off firewall drop logging
- [ ] Run `docker compose down`
