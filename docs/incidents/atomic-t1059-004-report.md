# Incident report: Atomic T1059.004

**Type:** Authorized, benign lab simulation  
**Date:** Nov 27, 2026  
**Host:** `agent-ubuntu` (Wazuh agent `001`)  
**Test:** Atomic Red Team T1059.004, test 5 — New script file in `/tmp`

## Summary

The test created a temporary Bash script containing `id`, ran it as `azza`, and removed it. After Audit collection was configured, Wazuh recorded the execution and custom rule **100501** raised a level-7 alert.

## Evidence

- Test started at **13:04:55 UTC**. The script was `/tmp/tmp.Qxaw5MQe6L`.
- The command completed as `uid=1000(azza)`; Audit reported successful execution (`success=yes`).
- The decoded event showed `audit.exe=/usr/bin/bash`, `audit.execve.a1=/tmp/tmp.Qxaw5MQe6L`, and `audit.euid=1000`.
- Built-in rule **80792** matched the Audit command event. Custom rule **100501** matched Bash executing a script from `/tmp` and mapped it to **T1059.004 — Unix Shell**.
- The dashboard showed the rule-100501 alert at about **14:04:56**. The dashboard shows local time, one hour ahead of UTC (for example, the 5502 alert on Oct 18 had JSON timestamp 20:14:09Z and was displayed as 21:14:09). The 14:04:56 display time is consistent with the 13:04:55 UTC start. I have not yet read the JSON timestamp of the 100501 alert.

## Assessment

The evidence confirms that the tested Bash execution was logged and matched by rule 100501. It does **not** establish malicious intent: the script only ran `id`. The rule detects this behavior, which can also be legitimate, and does not prevent execution.

The benign check `bash -c 'echo "SOC lab benign command test"'` produced generic rule-80792 command events but no new 100501 alert. This supports that the rule is specific to a Bash script path under `/tmp` for the tested examples; it is not a broad false-positive study.

## Response and cleanup

The temporary script was deleted. The temporary Audit rules used during testing were removed. Persistent Audit rules were later installed and verified after reboot; see [lab setup](../01-lab-setup.md).

## References

- [Atomic exercise notes](../04-atomic-exercise.md)
- [Detection rule 100501](../../detections/wazuh/audit-bash-tmp-script.xml)
