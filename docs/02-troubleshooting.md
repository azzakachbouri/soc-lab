# Troubleshooting

## VM cannot reach the proxy port (Windows Firewall)

**Symptom:** `agent-ubuntu` cannot reach `192.168.56.1:6000`; `nc` to the address timed out.

**Checks:**

```text
ip route get 192.168.56.1
```

The route uses `enp0s8` with source `192.168.56.102`. From the PC, `Test-NetConnection 192.168.56.1 -Port 6000` succeeded.

**Evidence:** the Windows Firewall log showed DROP entries for TCP traffic from `192.168.56.102` to `192.168.56.1:6000`, process PID `24980` (`com.docker.backend`). A temporary inbound allow rule restricted to `192.168.56.102` did not fix the timeout. An inbound Block rule named `com.docker.backend.exe` exists on the Public profile. `Get-NetConnectionProfile` showed only the Wi-Fi network as Public; the host-only adapter did not appear.

**Cause (hypothesis):** the `com.docker.backend.exe` Block rule takes precedence over the temporary allow rule and causes the drops.

**Decision:** do not disable or change Windows Firewall rules to finish this test.

**Lesson:** a successful PC-to-host connection does not prove that `agent-ubuntu` can reach the published proxy port. The route on the VM and the firewall logs must be checked separately.

## Agent boots into emergency mode

The cloned VM inherited a VirtualBox shared-folder mount (`linux_access`) in `/etc/fstab`. The entry is now commented out, so Ubuntu skips it. The line was commented out on <date>, and the next boot was normal (`systemctl --failed` listed no failed units).

![Agent console in emergency mode](../images/agent-emergency-mode.png)

## SSH alerts stopped while the agent showed Active (Nov 26–27)

**Observed:** `sshd` logged invalid-user attempts, and `wazuh-logtest` matched rule 5710, but the manager had no matching alert during the affected periods. The agent reported `connected`. Wazuh raw-event archiving was off, so we could not verify whether unalerted events reached the manager.

**Checks:** the server had about 5 GB available memory, 74% disk use, and no host sleep or kernel link event. The agent kernel recorded soft lockups lasting 6.5 and 3.4 hours. Server journal alerts stopped at 09:19 UTC, and its log rotated at 09:17 UTC. These clues do not establish the cause.

**Recovery:** restarting the agent on Nov 26 restored alerts. On Nov 27, both agent and manager were restarted and alerts returned. Since more than one component was restarted, the cause remains **unknown**.

**For the next occurrence:** save `/var/ossec/logs/ossec.log` from both machines before restarting. After an agent restart, wait 30 seconds, confirm it is Active, send one test event, and verify the matching alert in `/var/ossec/logs/alerts/alerts.json` before running an exercise.

`probe2` has zero matches in `alerts.json`. It was logged before the agent's journald reader started; it may have been missed, but that is not confirmed.
