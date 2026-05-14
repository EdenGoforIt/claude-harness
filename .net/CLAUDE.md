# .NET Claude Context

Use this folder for .NET 8 or .NET 9 applications using ASP.NET Core Minimal APIs.

## Default Stack

- ASP.NET Core Minimal APIs.
- Vertical slice architecture with MediatR.
- EF Core for persistence.
- FluentValidation for request validation.
- Mapster when mapping is required.
- xUnit, FluentAssertions, and Testcontainers for testing.

## Working Rules

- Organize by feature slice, not by technical layer folders across the whole solution.
- Keep endpoints thin and handlers responsible for behavior.
- Return explicit results and Problem Details for failures.
- Prefer composition and small services over base classes.
- Keep EF configuration separate from entities.
- Add or update tests with behavior changes.

## Validation

- Build the touched project or solution.
- Run the narrowest relevant test project first.
- Review migrations and schema-impacting changes carefully.

## Rule Imports

@.claude/rules/architecture.md
@.claude/rules/api-conventions.md
@.claude/rules/database.md
@.claude/rules/vertical-slice.md
@.claude/rules/testing.md
