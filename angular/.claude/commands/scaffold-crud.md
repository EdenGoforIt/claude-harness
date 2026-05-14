---
name: scaffold-crud
description: "Use when scaffolding Angular CRUD flows for an entity including model, service, list, detail, form, and routes."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Scaffold Angular CRUD

Scaffold CRUD for `$ARGUMENTS`.

## Requirements

- Create typed entity model interfaces.
- Create a feature data-access service.
- Add list, detail, and form components.
- Keep forms typed and validation explicit.
- Create route configuration for common CRUD screens.

## Workflow

1. Infer pluralization, URL segments, and file names.
2. Inspect the app's existing form and route conventions.
3. Generate the CRUD slice with minimal but coherent UI flow.
4. Add tests for the service and the most behavior-heavy component.
5. Call out any placeholder API endpoints or backend assumptions.
