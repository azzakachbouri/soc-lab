# TCP-proxy monitoring log integration worksheet

No TCP-proxy source code, output format, or sample log was supplied. This file records the integration work still to be done; it does not prescribe an event schema or detection behavior.

## Owner decisions

- Where the proxy runs and which Wazuh agent can read its logs: **TODO(owner)**
- Proxy log format, sample with sensitive data removed: **TODO(owner)**
- Fields and decoder confirmed after collection: **TODO(owner)**
- Event patterns worth detecting: **TODO(owner)**
- Detection conditions and ATT&CK mapping: **TODO(owner)**

## Integration checklist

1. Choose a dedicated proxy log location readable by the selected Wazuh agent.
2. Configure collection using the actual format and the Wazuh 4.10.5 documentation.
3. Send a harmless test record and confirm the received event and decoded fields.
4. Have the owner define detection logic and ATT&CK mapping from observed project behavior.
5. Validate a positive sample and a benign near miss, recording the exact Wazuh output.

