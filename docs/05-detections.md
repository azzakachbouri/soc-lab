# Detection engineering worksheet

Wazuh does not execute Sigma YAML directly. I use Sigma as a portable way to describe detection logic; this lab's Bash-from-`/tmp` detection is implemented as a Wazuh XML rule against the decoded Audit event.

## Notes for future detections

For each new detection, I record the behavior, a raw event sample, confirmed decoded fields, matching conditions, ATT&CK rationale, likely false positives, and positive and benign test results.

In this lab, rule 5710 (level 5) matches `illegal user|invalid user` under parent rule 5700; rule 5712 correlates eight matches of 5710 from the same source IP within 120 seconds, with a 60 second ignore period. Both machines collect journald logs; `agent-ubuntu` also sends `/var/log/audit/audit.log` to Wazuh.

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

## Limits of rule 100501 (not tested)

The Audit rules in [`detections/audit/soc-lab.rules`](../detections/audit/soc-lab.rules) record only `execve` events where the effective user ID is 1000. Commands run as root, including through `sudo`, are not recorded by these rules.

Rule 100501 requires `audit.exe = /usr/bin/bash` and `audit.execve.a1` starting with `/tmp/`.

- **Not tested:** `cd /tmp && bash x.sh` would not match.
- **Not tested:** `bash -x /tmp/x.sh` would not match.
- **Not tested:** `sh /tmp/x.sh` would not match.
- **Not tested:** `python3 /tmp/x.py` would not match.

### Deployment record

- Manager rule file: `/var/ossec/etc/rules/soc_lab_audit_rules.xml`
- Configuration validation: `/var/ossec/bin/wazuh-analysisd -t` returned `exit=0`.
- The Wazuh manager was restarted before the live test.
- The initial live tests used temporary endpoint Audit rules, which were removed after testing. I later installed the persistent rules on `agent-ubuntu` at `/etc/audit/rules.d/soc-lab.rules` and loaded them with `sudo augenrules --load`.
- **Persistent endpoint source:** [`soc-lab.rules`](../detections/audit/soc-lab.rules). After rebooting `agent-ubuntu`, both rules were present, `auditd` was active, and the Wazuh agent was connected.
- **Next tuning step:** record any benign Bash scripts launched from `/tmp` and adjust the detection if they create too many alerts.

## Validation worksheet

For each rule I add, I test representative events with `/var/ossec/bin/wazuh-logtest`, record the sample and output, confirm a live event reaches Wazuh, and check for duplicate built-in alerts. I keep custom rules under `/var/ossec/etc/rules/`, not in Wazuh's packaged ruleset.

