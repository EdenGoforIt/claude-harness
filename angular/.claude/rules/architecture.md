# Angular Architecture Rules

- Organize code by feature slice, not by artifact type across the whole app.
- Keep routes, containers, services, models, and tests close to the feature they support.
- Enforce one-way dependency flow: shared utilities may be imported by features, but features must not depend on each other implicitly.
- Keep `shared/` narrow. Shared code should be generic, stable, and reused by multiple features.
- Prefer standalone route trees and lazy loading for feature entry points.
- Use facades only when they simplify a complex boundary. Do not wrap trivial service calls.
- Keep domain types explicit and colocated with the feature unless they are truly cross-cutting.

## Preferred Feature Shape

```text
feature-name/
  feature.routes.ts
  containers/
  components/
  data-access/
  models/
  utils/
  *.spec.ts
```

## Anti-Patterns

- Global `services/` and `models/` folders that grow without ownership.
- Shared state hidden in unrelated singleton services.
- Re-export barrels that create circular dependencies.
- Pushing business logic into templates.
