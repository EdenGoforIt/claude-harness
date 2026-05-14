---
name: scaffold-crud
description: "Use when scaffolding a React CRUD feature for an entity with Zod types, React Query hooks, forms, pages, and routes."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Scaffold React CRUD

Scaffold CRUD for `$ARGUMENTS`.

## Requirements

- Create entity types and Zod schemas when the project uses Zod.
- Add React Query hooks for list, detail, create, update, and delete.
- Add list, detail, and form UI.
- Follow the app's routing conventions.
- Add focused tests for one query hook and one behavior-heavy UI path.

## Workflow

1. Infer naming, routes, and pluralization.
2. Match existing form and page conventions.
3. Generate the feature with minimal assumptions beyond local patterns.
4. Note any placeholder endpoints or server contracts.
