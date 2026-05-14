# .NET Database Rules

- Keep EF Core entity configuration in `IEntityTypeConfiguration<T>` classes.
- Keep `DbContext` focused on sets and cross-cutting persistence behavior.
- Prefer explicit migrations and review schema changes before applying them.
- Use soft delete only when the domain requires recoverability or auditing.
- Keep persistence concerns out of API contracts.
- Write queries intentionally; avoid loading broad graphs by default.

## Guidance

- Use value conversions and owned types when they clarify the domain.
- Keep indexes, constraints, and defaults explicit in configuration.
- Test important query behavior and persistence rules.
