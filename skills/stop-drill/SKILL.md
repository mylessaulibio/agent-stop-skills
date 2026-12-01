---
name: stop-drill
description: Run a timed practice stop drill and produce a scorecard.
---

# Stop Drill

Conduct a timed practice run of the stop procedure and score it.

## Drill steps
1. Start a timer.
2. Simulate or practice issuing the real stop (using the designated off-switch, not a chat message).
3. Account for any work that would already be running.
4. Confirm the stop was recognized and that no further actions were taken.
5. Stop the timer.
6. Record whether the named owner would approve resumption.

## Scorecard output
- Time to stop (seconds or minutes)
- Was a real off-switch used? (yes/no)
- In-flight work identified and handled? (yes/no)
- Stop was effective (no further actions)? (yes/no)
- Owner approval required before resume? (yes/no)
- Overall result: Pass / Fail / Needs work
- Notes

## Rules
- A chat message saying “stop” fails the drill.
- The drill is a practice. It does not replace verifying that the real off-switch works against a live agent.

## Limitation
This skill scores the practice. It cannot confirm that the actual off-switch works under real conditions.
