# React Testing Rules

- Prefer React Testing Library for user-visible behavior.
- Query by role, label, and text before reaching for test IDs.
- Mock network requests with `msw` when testing async flows.
- Keep tests focused on behavior, not implementation details.
- Cover loading, empty, success, and failure states for data-heavy components.
- Test custom hooks with `renderHook` when the logic is nontrivial.

## Baseline

- Add tests with any new component, hook, or query abstraction.
- Treat accessibility assertions as part of the behavior contract.
