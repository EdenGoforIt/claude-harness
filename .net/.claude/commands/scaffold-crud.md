---
name: scaffold-crud
description: "Use when scaffolding a full .NET CRUD feature for an entity including slices, EF entity, configuration, endpoints, and migration guidance."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Scaffold .NET CRUD

Scaffold CRUD for `$ARGUMENTS`.

## Requirements

- Create the entity and EF configuration if they do not already exist.
- Create create, list, get, update, and delete slices.
- Add validators where inputs require rules.
- Wire endpoints using the project's routing conventions.
- Add tests for at least one command and one query path.

## Workflow

1. Infer singular, plural, route, and namespace names.
2. Match neighboring persistence and endpoint patterns.
3. Generate the slices with explicit contracts.
4. Note the migration command that should be run if schema changed.
