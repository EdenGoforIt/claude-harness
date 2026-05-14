# .NET Testing Rules

- Use xUnit for unit and integration tests.
- Use FluentAssertions for readable assertions.
- Test handlers, validators, entities, and important endpoints through public behavior.
- Use Testcontainers when integration tests depend on real infrastructure.
- Keep tests deterministic and isolated.
- Cover success, validation failure, not-found, and authorization cases when relevant.

## Baseline

- Add validator tests for nontrivial FluentValidation rules.
- Add handler tests for branch-heavy business logic.
- Add endpoint integration tests for serialization and HTTP contract behavior when the slice is externally consumed.
