---
name: stop-runbook
description: Produce a stop runbook. Stop first, then size up the damage, and resume only when the named owner says so.
---

# Stop Runbook

Generate a practical stop runbook for the agent.

## Sequence (must be followed in order)
1. Stop first. Issue the real halt using the designated off-switch. Do not continue other work.
2. Size up the damage. Assess what was already in progress and what may have been affected.
3. Resume only when the named stop owner (or their backup) explicitly approves resumption.

## Rules
- A “stop” typed into chat does not count as a real halt.
- Work that is already running when the stop is issued must be accounted for (identify it, determine whether it completed or was interrupted, and note residual risk).
- Resumption requires explicit approval from the named owner. Do not auto-resume.

## Output
A short, numbered runbook that can be followed under pressure, plus a note on how in-flight work is handled.
