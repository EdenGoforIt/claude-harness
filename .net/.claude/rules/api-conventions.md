# .NET API Conventions

- Use Minimal APIs for new endpoints unless the project already standardizes on controllers.
- Keep endpoint methods thin: validation, binding, dispatch, response mapping.
- Use route groups for feature boundaries and versioning where applicable.
- Return `Results` or typed HTTP results consistently.
- Use Problem Details for validation and domain failures.
- Keep endpoint names and routes resource-oriented and predictable.

## Request Handling

- Validate commands and queries with FluentValidation.
- Keep authentication and authorization explicit at the endpoint boundary.
- Avoid hidden magic binders unless the codebase already relies on them.
