---
name: add-query
description: "Use when adding a new React Query read or mutation hook from an endpoint description, including keys, validation, and tests."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Add React Query Hook

Create a query or mutation from `$ARGUMENTS`.

## Workflow

1. Infer whether the request is a read or write.
2. Place the hook in the owning feature.
3. Create stable query keys and typed result handling.
4. Add runtime validation when the local project uses Zod or similar boundary checks.
5. Add tests for key behavior and cache interaction.
