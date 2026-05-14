# Angular Component Rules

- Use standalone components for all new UI work.
- Default to `ChangeDetectionStrategy.OnPush`.
- Name files with kebab-case and classes with PascalCase.
- Prefer smart container components at route or feature boundaries and presentational components below them.
- Keep inputs and outputs explicit; avoid hidden coupling to services in presentational components.
- Prefer signal-based `input()` and `model()` APIs when appropriate.
- Derive display state with `computed` instead of imperative assignment chains.
- Keep templates accessible: semantic elements, labels, button text, and keyboard-safe interactions.

## Template Guidance

- Avoid calling expensive methods from templates.
- Use Angular control flow syntax consistently.
- Keep loops keyed with stable identifiers.
- Extract repeated markup into child components before templates become hard to scan.

## Styling Guidance

- Scope styles to the component unless the design system explicitly requires global styles.
- Prefer host classes and clear state classes over deep selector tricks.
