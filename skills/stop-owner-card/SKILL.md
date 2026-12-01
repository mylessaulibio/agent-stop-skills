---
name: stop-owner-card
description: Create a stop owner card that names who can halt the agent, their backup, where the off switch is, and the maximum time to stop.
---

# Stop Owner Card

Generate a clear stop owner card for the current agent or workflow.

## Required information to collect or infer
- Primary person who can halt the agent
- Backup person
- Exact location or mechanism of the off switch (how a real stop is issued)
- Maximum allowed time to stop once the decision is made

## Output format
Produce a concise card with:
- Primary stop owner
- Backup stop owner
- Off-switch location / method
- Maximum stop time
- Notes (if any)

## Rules
- A message typed into chat that says “stop” is not a real halt.
- The card must name a real, reachable off-switch, not a chat message.
- If information is missing, state what is unknown rather than inventing it.

## Limitation
This skill records where the off-switch is. It does not test that the switch works.
