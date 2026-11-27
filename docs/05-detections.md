# Detection engineering worksheet

Wazuh does not execute Sigma YAML directly. Sigma is a portable way to describe detection logic; the owner must decide the behavior, fields, conditions, false-positive handling, and ATT&CK mapping, then author an implementation appropriate for Wazuh's decoded events.

## Worksheet for future detections

- Behavior to detect and why it matters: **TODO(owner)**
- Confirmed event source and raw sample: **TODO(owner)**
- Field names and decoder confirmed from Wazuh: **TODO(owner)**
- Detection conditions and threshold: **TODO(owner)**
- ATT&CK technique and mapping rationale: **TODO(owner)**
- Expected false positives and exclusions: **TODO(owner)**
- Positive and benign near-miss samples: **TODO(owner)**

The repository records these Wazuh facts for reference: rule 5710 (level 5) matches `illegal user|invalid user` under parent rule 5700; rule 5712 correlates eight matches of 5710 from the same source IP within 120 seconds, with a 60 second ignore period. Both machines collect journald logs; `agent-ubuntu` also sends `/var/log/audit/audit.log` to Wazuh.

## Detection 1 — Bash script launched from `/tmp`

**Status:** deployed and validated with the Atomic Red Team test.

- **Behavior:** Bash executes a script whose first argument is under `/tmp`.
- **Why monitor it:** temporary directories are writable and can be used to stage scripts. This behavior can also be legitimate, so investigate the user, parent process, and surrounding activity.
- **Evidence:** the audited Atomic test produced rule 80792 with `audit.exe=/usr/bin/bash`, `audit.command=bash`, `audit.execve.a1=/tmp/tmp.4GQv1LtCym`, `audit.euid=1000`, and `audit.success=yes`.
- **Fields used:** `audit.exe` and `audit.execve.a1`; Wazuh's audit decoder exposes the EXECVE arguments as dynamic fields.
- **ATT&CK:** T1059.004, Unix Shell. The test created and executed a shell script.
- **Rule:** [`audit-bash-tmp-script.xml`](../detections/wazuh/audit-bash-tmp-script.xml), ID 100501, level 7, child of built-in rule 80792.
- **Validation:** after manager restart, a fresh run generated one rule 100501 alert: `Audit: Bash executed a script from /tmp.` The initial rule syntax check returned exit 0.
- **Benign near-miss:** `bash -c 'echo "SOC lab benign command test"'` produced a base rule 80792 Bash event. No new rule 100501 alert appeared at about 14:16:31 dashboard time; the only 100501 result was the earlier Atomic test around 14:04. Positive and benign checks passed.
- **False positives:** legitimate installers and user scripts may execute from `/tmp`. The rule is a lab starting point; tune it with observed benign activity before using it beyond this lab.

### Deployment record

- Manager rule file: `/var/ossec/etc/rules/soc_lab_audit_rules.xml`
- Configuration validation: `/var/ossec/bin/wazuh-analysisd -t` returned `exit=0`.
- The Wazuh manager was restarted before the live test.
- The temporary endpoint Audit rules were removed after the test.
- **Next validation:** tune the rule if benign `bash /tmp/...` activity creates too many alerts, and record any real-world false positives from the lab workload.

## Validation worksheet

After the owner writes a detection, test representative one-line events with `/var/ossec/bin/wazuh-logtest`. Record the exact sample and output. Then confirm the event reaches Wazuh during a manual lab run and check for duplicate built-in alerts. Do not edit packaged default Wazuh rules.

