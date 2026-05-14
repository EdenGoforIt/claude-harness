---
name: add-feature
description: "Use when creating a complete Angular feature slice including routes, container component, data access, and models from a feature name."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Add Angular Feature

Create a feature slice from `$ARGUMENTS`.

## Include

- Feature folder structure.
- Route entry point.
- Smart container component.
- Supporting presentational components as needed.
- Data-access service or signal store.
- Initial models and tests.

## Workflow

1. Inspect neighboring features for naming and routing patterns.
2. Create the smallest coherent feature slice that can evolve safely.
3. Wire the route using lazy loading when the project already does so.
4. Add tests around core feature behavior.
5. Note any backend or navigation dependencies that remain external.
