---
name: new-component
description: "Use when creating a new Angular standalone component, container, or presentational component from a path or feature name."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# New Angular Component

Create a standalone Angular component from `$ARGUMENTS`.

## Requirements

- Use standalone component syntax.
- Set `ChangeDetectionStrategy.OnPush`.
- Prefer `inject()` for dependencies.
- Use signal inputs or explicit `@Input`/`@Output` APIs.
- Create the HTML, SCSS, and spec file when the workspace structure supports them.

## Workflow

1. Resolve the target feature folder from `$ARGUMENTS`.
2. Infer whether the component is smart or presentational from the path and neighboring files.
3. Scaffold the component with clear selectors and typed public API.
4. Add a focused spec covering render and interaction behavior.
5. Summarize created files and any follow-up wiring still needed.
