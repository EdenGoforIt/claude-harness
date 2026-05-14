# React Claude Context

Use this folder for React 18+ applications built with TypeScript.

## Default Stack

- React 18+ with TypeScript strict mode.
- Vite-based tooling unless the project shows otherwise.
- React Router for routing.
- TanStack Query for server state.
- Zustand for lightweight UI state or Redux Toolkit for broader domain state.
- Tailwind and headless component primitives when a UI system is present.

## Working Rules

- Organize by feature slices.
- Keep components small, typed, and explicit about props.
- Prefer React Query for async data over hand-rolled fetch state.
- Avoid putting server cache data in Zustand.
- Validate external data at the boundary with Zod when practical.
- Add or update tests with behavior changes.

## Validation

- Use focused Vitest runs where available.
- Verify typecheck and lint before closing work.
- Exercise affected routes and loading states.

## Rule Imports

@.claude/rules/architecture.md
@.claude/rules/components.md
@.claude/rules/state-management.md
@.claude/rules/data-fetching.md
@.claude/rules/testing.md
