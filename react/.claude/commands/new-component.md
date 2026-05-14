---
name: new-component
description: "Use when creating a new React component with typed props, colocated styles, and a test file from a component name."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# New React Component

Create a component from `$ARGUMENTS`.

## Requirements

- Use a function component.
- Type props explicitly.
- Follow the local feature structure.
- Add a test file when the project already tests nearby components.
- Use the existing styling approach in the feature.

## Workflow

1. Locate the target feature and nearby conventions.
2. Generate the component with a minimal public API.
3. Add behavior-oriented tests.
4. Export it from the correct boundary only if needed.
