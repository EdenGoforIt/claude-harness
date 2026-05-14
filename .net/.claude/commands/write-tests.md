---
name: write-tests
description: "Use when adding or improving .NET tests for a handler, validator, endpoint, or entity from a target file path."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Write .NET Tests

Write tests for `$ARGUMENTS`.

## Workflow

1. Read the target file and the closest test project patterns.
2. Focus on public behavior and failure cases.
3. Use FluentAssertions for readable expectations.
4. Add integration coverage when the HTTP or persistence contract matters.
5. Keep tests deterministic and isolated.
