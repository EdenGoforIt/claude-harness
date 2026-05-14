---
name: add-migration
description: "Use when adding an EF Core migration from a migration name and reviewing the generated diff before it is accepted."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Bash(dotnet ef *)
---

# Add EF Core Migration

Create a migration from `$ARGUMENTS`.

## Workflow

1. Confirm which `DbContext` and startup project own the change.
2. Run the narrowest `dotnet ef migrations add` command needed.
3. Review the generated migration and snapshot for unintended schema changes.
4. Build the touched project after generation.
5. Summarize the schema delta and any rollback concerns.
