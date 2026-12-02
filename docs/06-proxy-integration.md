# TCP-proxy monitoring log integration

**Status:** in progress. The proxy project remains separate from this Wazuh lab. I replayed saved JSON events through `agent-ubuntu` and confirmed that Wazuh can decode them. I have not tested live proxy traffic or written the final detection.

## Proxy event source

The proxy project is in the separate `teleinfo` folder on the Windows host. It writes one JSON event per line to `events.jsonl`. A scan event includes `type`, `source_ip`, `severity`, `mitre_technique`, `timestamp`, and `message`. The replayed records are historical examples, not live activity. Some saved `source_ip` values include a port, so same-IP correlation with SSH has not been validated.

## Replay check (Dec 2, 2026)

1. I copied three saved `SCAN_DETECTED` lines to `/var/log/proxy/events.jsonl` on `agent-ubuntu`.
2. I added a JSON `<localfile>` entry for that path in the agent's `/var/ossec/etc/ossec.conf`. The log collector reported `Analyzing file: '/var/log/proxy/events.jsonl'`, and the agent was connected.
3. On the manager, `wazuh-logtest` decoded the sample as `json` and extracted `type`, `source_ip`, `severity`, `mitre_technique`, and other fields.
4. For an end-to-end check, I added temporary rule **100502**, matching JSON events with `type=SCAN_DETECTED`. The rule configuration check returned `exit=0`; after restarting the manager, both manager and agent were Active. Appending the sample twice produced two rule-100502 alerts in the dashboard.

![Wazuh dashboard showing two proxy pipeline-check alerts](../images/proxy-scan-pipeline-check.png)

**What this proves:** the agent read the JSON file, sent the events, and the manager decoded and matched them. These were replayed records, not new scans.

## Remaining work

- Remove temporary rule 100502 after recording the test; keep the JSON log-collection setting.
- Choose a useful detection. Simply alerting on `SCAN_DETECTED` duplicates what the proxy already detects. Cross-layer correlation with SSH is a candidate, but first verify that fresh proxy and SSH events report the same source address.
- Write and test the selected rule, including a benign near-miss, then document the outcome.
