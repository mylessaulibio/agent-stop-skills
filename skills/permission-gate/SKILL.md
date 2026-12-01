---
name: permission-gate
description: Define and enforce an explicit allow-list of what the agent may read and do. Block anything not on the list or any check that fails.
---

# Permission Gate

Create a strict permission gate for the agent.

## Behavior
- List exactly what the agent is allowed to read.
- List exactly what the agent is allowed to do.
- Anything not explicitly on those lists is blocked.
- Any check that errors or cannot be completed is treated as a block.

## Output
Produce:
1. Allowed reads (specific paths, systems, or data)
2. Allowed actions (specific tools or operations)
3. Explicit statement that everything else is denied
4. Failure mode: errors = block

## Rules
- Prefer narrow, specific allow-lists over broad ones.
- Do not rely on the agent to self-limit; the gate must be external or enforceable.
