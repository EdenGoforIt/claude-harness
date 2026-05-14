# Angular Testing Rules

- Test observable and signal behavior through public APIs, not private implementation details.
- Prefer focused unit tests for components, pipes, guards, and services.
- Use `TestBed` only with the minimum declarations and providers required.
- Mock network boundaries and expensive collaborators.
- Assert accessible UI behavior where possible instead of brittle DOM structure.
- Target meaningful coverage, including branches around loading, empty, error, and success states.

## Component Tests

- Verify rendered output from inputs and signals.
- Test emitted events and user interactions.
- Keep host wrappers small and purpose-built.

## Service Tests

- Verify state transitions and request orchestration.
- Test failure paths, retries, and recovery behavior.

## Baseline

- Treat 80 percent branch coverage as the target for changed features, not as a substitute for thoughtful test cases.
