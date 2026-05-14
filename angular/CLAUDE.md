# Angular Claude Context

Use this folder for Angular 17+ applications built with standalone components.

## Default Stack

- Angular 17+ with standalone APIs.
- TypeScript strict mode.
- Signals first for local and feature state.
- RxJS only where streams are the natural boundary.
- Angular Material when a component library is needed.

## Working Rules

- Prefer feature slices over shared dumping grounds.
- Default components to `ChangeDetectionStrategy.OnPush`.
- Use `inject()` instead of constructor injection in new code.
- Prefer signal inputs, `computed`, and `effect` over manual subscription state.
- Keep templates simple; move branching and mapping into the component class.
- Add or update tests alongside behavior changes.

## Validation

- Use the workspace's existing Angular scripts when present.
- Prefer focused test runs for the changed feature.
- Verify lint and typecheck before considering a change complete.

## Rule Imports

@.claude/rules/architecture.md
@.claude/rules/components.md
@.claude/rules/state-management.md
@.claude/rules/rxjs.md
@.claude/rules/testing.md
