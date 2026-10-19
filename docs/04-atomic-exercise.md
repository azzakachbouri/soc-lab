# Phase 2 — Atomic Red Team exercise worksheet

This is a planning and evidence template only. No Atomic test or VM action has been run by the assistant. The owner selects and manually runs the test.

## Owner decisions before the run

- Atomic Red Team technique and exact test: **TODO(owner)**
- ATT&CK technique choice and rationale: **TODO(owner)**
- Target VM and snapshot: **TODO(owner)**
- Test prerequisites and expected system changes: **TODO(owner)**
- Exact test commands reviewed from the upstream definition: **TODO(owner)**
- Cleanup procedure reviewed from the upstream definition: **TODO(owner)**
- Telemetry expected in Wazuh: **TODO(owner)**

Use the test's current upstream definition. Read the full procedure, prerequisites, effects, and cleanup before running it. Run only on the isolated lab endpoint selected by the owner.

## Record the manual run

| Item | Owner's result |
|---|---|
| UTC start/end | TODO(owner) |
| Target VM / agent state before and after | TODO(owner) |
| Atomic technique, test name, and version/commit | TODO(owner) |
| Raw Wazuh event(s), decoder, and fields | TODO(owner) |
| Existing Wazuh alert/rule ID, or no alert | TODO(owner) |
| Detection gap and interpretation | TODO(owner) |
| Cleanup and snapshot status | TODO(owner) |

## Owner verification

The owner chooses a harmless sample event from the actual telemetry and uses `/var/ossec/bin/wazuh-logtest` after writing a rule. Record the exact input and output in the evidence table. Do not treat an absent alert as evidence that the test did not run; first confirm the relevant telemetry arrived.

