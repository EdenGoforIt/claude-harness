---
name: new-service
description: "Use when creating a new Angular service for data access, feature state, or orchestration from a path or service name."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# New Angular Service

Create a service from `$ARGUMENTS`.

## Requirements

- Use `@Injectable` with the narrowest sensible provider scope.
- Use `inject()` for collaborators.
- Expose typed methods and readonly state.
- Prefer signals for stateful services.
- Add a matching spec file.

## Workflow

1. Find the owning feature or shared boundary.
2. Choose whether the service is pure data access, feature state, or orchestration.
3. Generate the service with intention-revealing method names.
4. Add tests for success and failure behavior.
5. Report any module, route, or component wiring left to the caller.
