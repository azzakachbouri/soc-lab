# Detection engineering worksheet

Wazuh does not execute Sigma YAML directly. Sigma is a portable way to describe detection logic; the owner must decide the behavior, fields, conditions, false-positive handling, and ATT&CK mapping, then author an implementation appropriate for Wazuh's decoded events.

## Owner decisions for each detection

- Behavior to detect and why it matters: **TODO(owner)**
- Confirmed event source and raw sample: **TODO(owner)**
- Field names and decoder confirmed from Wazuh: **TODO(owner)**
- Detection conditions and threshold: **TODO(owner)**
- ATT&CK technique and mapping rationale: **TODO(owner)**
- Expected false positives and exclusions: **TODO(owner)**
- Positive and benign near-miss samples: **TODO(owner)**

The repository records these Wazuh facts for reference: rule 5710 (level 5) matches `illegal user|invalid user` under parent rule 5700; rule 5712 correlates eight matches of 5710 from the same source IP within 120 seconds, with a 60 second ignore period. Both machines' logs are collected from journald. These facts do not decide whether to create another rule or which ATT&CK mapping to use.

## Validation worksheet

After the owner writes a detection, test representative one-line events with `/var/ossec/bin/wazuh-logtest`. Record the exact sample and output. Then confirm the event reaches Wazuh during a manual lab run and check for duplicate built-in alerts. Do not edit packaged default Wazuh rules.

