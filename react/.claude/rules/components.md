# React Component Rules

- Use function components with PascalCase names.
- Type props explicitly with a `Props` interface or a clearly named type.
- Keep components focused on one UI responsibility.
- Prefer composition over prop-driven mode explosions.
- Pull nontrivial data or state logic into hooks before the component becomes hard to scan.
- Use memoization only when a measured or obvious rerender cost justifies it.
- Keep accessibility first-class: labels, roles, focus behavior, and keyboard support.

## UI Guidance

- Prefer declarative rendering over imperative DOM logic.
- Keep derived values inline when simple and extracted when they add clarity.
- Avoid anonymous callback pyramids in JSX; name handlers when behavior matters.
