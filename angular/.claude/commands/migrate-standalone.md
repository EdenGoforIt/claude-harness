---
name: migrate-standalone
description: "Use when migrating an Angular NgModule-based component or feature to standalone APIs from a file path."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Migrate To Standalone

Migrate the Angular target in `$ARGUMENTS` to standalone APIs.

## Workflow

1. Read the component, module, and current imports.
2. Convert declarations and imports to standalone component metadata.
3. Update route or parent imports as needed.
4. Remove only the module code made obsolete by the migration.
5. Update or add tests covering the migrated setup.
