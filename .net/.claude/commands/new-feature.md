---
name: new-feature
description: "Use when creating a new .NET vertical slice feature with command or query, handler, validator, endpoint, and tests from a feature name."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# New .NET Feature

Create a vertical slice from `$ARGUMENTS`.

## Workflow

1. Inspect neighboring features for naming, namespaces, and folder shape.
2. Decide whether the feature is a command or query first.
3. Generate request, handler, validator, endpoint, and tests.
4. Keep the slice self-contained and thin at the HTTP boundary.
5. Summarize any infrastructure registrations still needed.
