# React State Management Rules

- Use local component state for local concerns.
- Use React Context for stable cross-cutting concerns with low write frequency.
- Use Zustand for lightweight client-side UI state when state must be shared across distant components.
- Use Redux Toolkit only when domain complexity or tooling needs justify it.
- Do not store server cache data in Zustand or Redux when React Query already owns that lifecycle.
- Keep selectors and actions intention-revealing.

## Guidance

- Derive state rather than duplicating it.
- Keep form state close to the form.
- Persist only the state that must survive reloads.
- Avoid global state for route-local behavior.
