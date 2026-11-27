# Phase 2 — Atomic Red Team

**Status:** not started. The manual SSH test is documented in [Manual SSH test](04-ssh-bruteforce-test.md); it is not an Atomic Red Team test.

Before running an Atomic test:

1. Confirm the alert pipeline works and `agent-ubuntu` is Active.
2. Take a clean VM snapshot.
3. Choose a Linux test and read its prerequisites, commands, expected changes, and cleanup instructions.
4. Record the exact test, time, Wazuh events, and cleanup result here.

After restarting the agent, wait 30 seconds before testing. If alerts stop, save agent and manager logs before restarting either machine.
