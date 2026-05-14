# .NET Architecture Rules

- Use vertical slices with clear feature ownership.
- Keep domain logic in handlers, domain services, and entities, not in endpoints.
- Favor explicit request and response models.
- Avoid shared base classes for handlers, endpoints, or entities unless they remove real duplication without hiding behavior.
- Prefer `Result`-style outcomes or typed failures over exception-driven control flow for expected business failures.
- Do not introduce AutoMapper. Use Mapster or explicit mapping.

## Dependency Direction

- Endpoints depend on application features.
- Application features depend on abstractions and domain behavior.
- Infrastructure implements interfaces and data access boundaries.
- No slice should reach into another slice's internals.
