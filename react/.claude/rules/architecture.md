# React Architecture Rules

- Organize code by feature slice with clear ownership.
- Keep feature internals private by default; export only intentional entry points.
- Use barrel exports sparingly and only at stable boundaries.
- Separate UI components, hooks, API adapters, and types when that separation improves clarity.
- Keep route composition close to the page or feature boundary.
- Avoid giant `components/` or `utils/` folders with no owning feature.

## Preferred Feature Shape

```text
feature-name/
  api/
  components/
  hooks/
  pages/
  types/
  index.ts
```

## Dependency Direction

- Shared primitives may flow into features.
- Features should not reach into each other's internals.
- Pages compose features; they should not become dumping grounds for business logic.
