# .NET Vertical Slice Rules

- Group each feature by use case.
- Prefer one command or query per behavior.
- Keep handlers small and explicit.
- Keep validators, endpoints, request types, and tests close to the owning slice.
- Avoid generic service layers that simply forward to repositories.
- Repositories are optional; use them only where they simplify a meaningful persistence boundary.

## Preferred Shape

```text
Features/
  Users/
    CreateUser/
      Command.cs
      Validator.cs
      Handler.cs
      Endpoint.cs
      Tests.cs
```

## Avoid

- Shared base handlers.
- Huge feature folders with many unrelated behaviors.
- Cross-slice internal coupling.
