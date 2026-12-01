---
name: blast-radius-scan
description: Walk through the worst damage if every permission the agent has were used against you, and identify what would limit that damage.
---

# Blast Radius Scan

Assess the worst-case damage the agent could cause if all of its current permissions were used maliciously or incorrectly.

## Steps
1. List every permission or capability the agent currently has (tools, file access, network, credentials, actions it can take).
2. For each major capability, describe the worst realistic damage if it were abused.
3. Identify any existing limits (sandboxing, approval gates, scoped credentials, network restrictions, etc.) that would contain the damage.
4. Call out any capability with no meaningful limit.

## Output
- Summary of highest-risk capabilities
- Worst-case scenarios
- Existing limits that reduce blast radius
- Gaps where no limit exists

## Rules
- Be concrete. Name specific tools, files, systems, or actions.
- Do not assume limits that are not present.
