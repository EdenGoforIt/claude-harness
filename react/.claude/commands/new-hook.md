---
name: new-hook
description: "Use when creating a custom React hook with typed inputs and outputs, cleanup behavior, and tests from a hook name."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# New React Hook

Create a hook from `$ARGUMENTS`.

## Requirements

- Start the name with `use`.
- Keep the return type explicit when it improves clarity.
- Encapsulate side effects and cleanup inside the hook.
- Add `renderHook` tests for the main behavior.

## Workflow

1. Inspect nearby hooks for naming and file patterns.
2. Implement the smallest useful abstraction.
3. Add tests for state transitions, cleanup, and edge cases.
4. Document any dependencies the caller must provide.
