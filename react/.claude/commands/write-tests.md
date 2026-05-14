---
name: write-tests
description: "Use when adding or improving React component, hook, or query tests from a target file path."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Write React Tests

Write tests for `$ARGUMENTS`.

## Workflow

1. Read the target and the closest existing tests.
2. Focus on public behavior and user-visible states.
3. Use `msw` for networked flows where the project supports it.
4. Cover loading, success, empty, and error states when relevant.
5. Keep assertions accessible and resilient.
