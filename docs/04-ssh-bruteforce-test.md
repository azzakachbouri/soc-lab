# Manual SSH invalid-user test

**Status:** completed. This is a manual Wazuh test, not an Atomic Red Team test.

## Test

From the Windows host (`192.168.56.1`), SSH to `agent-ubuntu` (`192.168.56.102`) as the nonexistent user `nonexistentuser1`.

## Result

On Nov 26 (about 20:10 UTC) and Nov 27 at 10:19 UTC, Ubuntu logged the attempts from `192.168.56.1`, but no matching alert was written to the manager during the interruption. `wazuh-logtest` matched the invalid-user event to rule **5710**. Raw-event archiving was disabled, so receipt of an unalerted event could not be checked retrospectively.

After restarting the agent and manager, the pipeline worked. At 10:58 UTC, one SSH connection (source port `60186`) generated two rule-5710 alerts:

1. `Invalid user nonexistentuser1 from 192.168.56.1 port 60186`
2. `Connection reset by invalid user nonexistentuser1 192.168.56.1 port 60186 [preauth]`

Both alerts were decoded as `sshd` and showed source IP `192.168.56.1`. This confirms that one connection can create multiple matching events.

![Wazuh event list showing SSH invalid-user alerts and rule 5712](../images/ssh-bruteforce-events.png)

![Wazuh rule 5712 frequency and timeframe details](../images/ssh-rule-5712-details.png)

## Rule 5712

Wazuh rule **5712** is level 10. It correlates **8 rule-5710 events** from the same source IP within **120 seconds**, then ignores repeats for **60 seconds**. It counts matching events, not unique SSH connections; the number of connections needed can vary.

Rule 5712 fired during a 10-attempt test. The event-level count means that result does not establish how many distinct attempts triggered it.

## Conclusion

The alert pipeline recovered after restarting, but the cause of the earlier missing alerts is **unknown**. Before future exercises, confirm the agent is Active, wait 30 seconds after a restart, and send a probe event. Save both machines' Wazuh logs before restarting if alerts stop again.

**Follow-up:** `probe2` has zero matches in `alerts.json`; `grep -c probe2 on alerts.json` returned 0. **Hypothesis:** the line was written before the Wazuh agent's journal reader started after the agent restart. Not confirmed.

