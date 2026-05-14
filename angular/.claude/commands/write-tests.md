---
name: write-tests
description: "Use when adding or improving Angular unit tests for a component, service, guard, or pipe from a target file path."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Write Angular Tests

Write tests for `$ARGUMENTS`.

## Workflow

1. Read the target file and nearest existing specs.
2. Identify the highest-value public behaviors.
3. Add tests for success, empty, loading, and failure branches when relevant.
4. Prefer stable assertions over implementation-detail checks.
5. Aim for 80 percent branch coverage on the changed unit.
