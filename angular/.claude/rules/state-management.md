# Angular State Management Rules

- Prefer Signals for local and feature state.
- Use `signal`, `computed`, and `effect` before reaching for RxJS subjects.
- Do not introduce `BehaviorSubject` for new stateful services unless an external stream boundary requires it.
- Use `@ngrx/signals` `signalStore` when feature state has multiple derived values, async lifecycle, or update orchestration.
- Keep server cache state separate from transient UI state.
- Make state transitions explicit with small updater methods.
- Normalize only when the feature truly benefits; do not over-engineer small view models.

## Service Guidance

- Services may expose readonly signals for consumers.
- Keep mutation methods intention-revealing: `loadUsers`, `saveUser`, `selectUser`.
- Avoid exposing writable signals directly to components.

## Anti-Patterns

- Recreating Redux patterns for simple local state.
- Mirroring every observable into a signal without a clear consumer need.
- Packing unrelated feature state into a single root service.
