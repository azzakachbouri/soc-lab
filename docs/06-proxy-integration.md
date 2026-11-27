# TCP-proxy monitoring log integration

**Status:** not started. I have not added the proxy source code, log format, or a sample event to this repository, so I will confirm those before choosing fields or writing a detection.

## What I need to identify

- Where the proxy runs and which Wazuh agent can read its log.
- The proxy's actual output format and one sample line with secrets removed.
- Which fields Wazuh decodes after collection.
- A suspicious traffic behavior that the proxy can observe and a benign comparison.

## Integration steps

1. I will locate the proxy project and confirm its log destination and permissions.
2. I will configure the appropriate Wazuh agent to collect the log using its real format.
3. I will generate a harmless test record and confirm it appears in Wazuh with the expected fields.
4. From observed proxy behavior, I will choose a suspicious pattern and justify its ATT&CK mapping.
5. I will write a Wazuh rule, then test both a matching event and a benign near-miss and record the results here.
