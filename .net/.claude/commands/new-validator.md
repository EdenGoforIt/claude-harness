---
name: new-validator
description: "Use when creating a FluentValidation validator for an existing .NET command or query and adding test coverage."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# New FluentValidation Validator

Create a validator for `$ARGUMENTS`.

## Workflow

1. Locate the command or query type.
2. Infer required business and shape validation from the contract and neighboring validators.
3. Implement an `AbstractValidator<T>` with explicit rules and messages where useful.
4. Add tests for valid and invalid cases.
5. Wire the validator into the feature only if local patterns require explicit registration.
