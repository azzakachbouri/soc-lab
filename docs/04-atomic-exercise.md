# Phase 2 — Atomic Red Team

**Status:** first Atomic test completed. The manual SSH test in [Manual SSH test](04-ssh-bruteforce-test.md) is separate.

## Selected test

- **Technique:** [T1059.004 — Unix Shell](https://attack.mitre.org/techniques/T1059/004/)
- **Atomic test #5:** New script file in `/tmp` (Atomic Red Team)
- **What it does:** creates a temporary shell script, runs `id` to print the current user and groups, then removes the script.
- **Prerequisites:** Linux shell; no extra packages, root access, or internet connection required.
- **Expected impact:** one temporary file under `/tmp`; no account, service, or persistent system setting changes.

### Atomic test metadata

Source: [Atomic Red Team T1059.004, test #5](https://github.com/redcanaryco/atomic-red-team/blob/master/atomics/T1059.004/T1059.004.md#atomic-test-5-new-script-file-in-the-tmp-directory)

- **name:** New script file in the tmp directory
- **description:** Creates a temporary script containing `id` and executes it with Bash.
- **supported_platforms:** Linux
- **input_arguments:** none; `mktemp` creates the temporary path at runtime.
- **executor.name:** `sh` (the command invokes `bash` to execute the temporary script)
- **executor.command:**

  ```sh
  TMPFILE=$(mktemp)
  echo "id" > $TMPFILE
  bash $TMPFILE
  ```

- **executor.cleanup_command:**

  ```sh
  rm $TMPFILE
  unset TMPFILE
  ```

The lab run added a `printf` line to show the temporary path and quoted the variable; it produced the same test behavior.

## Before running

1. Confirm `agent-ubuntu` is Active in Wazuh and the agent reports `status='connected'`.
2. Send a harmless probe and confirm its alert appears. If the pipeline is down, stop here and troubleshoot first.
3. Confirm the `before-atomic` VM snapshot exists.
4. Note the UTC start time.

## Test commands

Run these in one terminal session on `agent-ubuntu` so cleanup can use the same temporary-file variable:

```sh
TMPFILE=$(mktemp)
printf 'Temporary test script: %s\n' "$TMPFILE"
echo "id" > "$TMPFILE"
bash "$TMPFILE"
```

The output should show the Ubuntu account and its group IDs. This is the harmless simulated behavior, not evidence that Wazuh detected it.

## Cleanup

In the same terminal session, run:

```sh
rm -f "$TMPFILE"
unset TMPFILE
```

Confirm cleanup with `test -z "$TMPFILE" && echo "temporary script removed"`. The test prints its exact temporary-file path; if the terminal session closes, remove only that printed file with `sudo rm -f /tmp/tmp...`.

## Results

- Run date: Nov 27, 2026; exact UTC time was not recorded
- Agent status before test: connected
- Probe alert confirmed: yes (SSH invalid-user rule 5710)
- Test output: succeeded; `id` printed `uid=1000(azza)` and the user's groups
- Wazuh events / rule IDs: no process-execution alert was observed. The dashboard showed a PAM login-session event (rule 5501); it confirms a login session, not detection of the script, and was not attributed to the test.
- Detection result: the shell-script execution was not visibly detected in Wazuh during this run.
- Cleanup confirmed: yes; `/tmp/tmp.WSN0q6luwP` was removed and `TMPFILE` unset
- Notes: the SSH probe confirmed the alert pipeline was working before the test.

## Audited rerun

After installing and starting `auditd`, configuring Wazuh to collect `/var/log/audit/audit.log`, and adding temporary `execve` audit rules for `euid=1000`, the same Atomic test was run again as `azza`.

- **Dashboard result:** four level-3 events, rule **80792** (`Audit: Command`), at `2026-11-27 12:42:28.180 UTC` in the event JSON.
- **Commands shown:** `/usr/bin/date`, `/usr/bin/mktemp`, `/usr/bin/bash`, and `/usr/bin/id`.
- **Bash event detail:** `audit.exe=/usr/bin/bash`, `audit.execve.a0=bash`, `audit.execve.a1=/tmp/tmp.4GQv1LtCym`, `audit.euid=1000`, and `audit.success=yes`.
- **Interpretation:** the `id` event is the test's command. The Bash event proves the script path was decoded. This confirms the Linux Audit → Wazuh agent → manager → dashboard path for `azza`; rule 80792 is the built-in audit event.
- **Cleanup:** the test script and temporary audit rules were removed after the rerun; cleanup commands are recorded below with the custom-rule validation.

## Custom detection validation

After rule 100501 was added to the manager and the manager restarted, the test was run again.

- **Start time:** `2026-11-27 13:04:55 UTC`.
- **Test file:** `/tmp/tmp.Qxaw5MQe6L`.
- **Output:** `uid=1000(azza)` and the user's groups.
- **Wazuh result:** one level-7 alert, rule **100501**, `Audit: Bash executed a script from /tmp.` The dashboard displayed it at about Nov 27, 2026 14:04:56. The dashboard shows local time, one hour ahead of UTC (for example, the 5502 alert on Oct 18 had JSON timestamp 20:14:09Z and was displayed as 21:14:09). The 14:04:56 display time is consistent with the 13:04:55 UTC start. I have not yet read the JSON timestamp of the 100501 alert.
- **Cleanup:** `rm -- "$TMPFILE"` and both `auditctl -d` commands were run; no errors were shown.
- **Conclusion:** the custom rule matched the Bash execution and distinguished it from generic level-3 rule 80792 events.

### Persistent Audit configuration

After the test and near-miss checks, I installed the same `execve` rules persistently on `agent-ubuntu` in `/etc/audit/rules.d/soc-lab.rules` and loaded them with `sudo augenrules --load`. After reboot, both rules were present, `auditd` was active, and the Wazuh agent was connected. The tracked rule file is [`../detections/audit/soc-lab.rules`](../detections/audit/soc-lab.rules).

## Benign near-miss check

The command `bash -c 'echo "SOC lab benign command test"'` was run as `azza` while the temporary Audit rules were active. Wazuh showed the expected level-3 rule 80792 events for `/usr/bin/bash` and `/usr/bin/date` around Nov 27, 2026 14:16:31 (dashboard time; timezone not confirmed). No new rule 100501 alert appeared at that time; the only result was the earlier positive Atomic-test alert around 14:04. This confirms the benign Bash command reached Wazuh and the custom rule did not overmatch it.
