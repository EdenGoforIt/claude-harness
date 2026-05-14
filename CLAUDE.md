# Claude Code Harness

This repository is a reusable harness for Claude Code project contexts.

## How To Use This Repo

- Open Claude Code from the language folder you want to work in: `angular/`, `react/`, or `.net/`.
- Treat each language folder as an isolated workspace with its own `CLAUDE.md`, rules, and skills.
- Keep framework-specific guidance in that framework's `.claude/rules/` folder.
- Keep task-oriented slash commands in that framework's `.claude/skills/` folder.

## Universal Conventions

- Prefer vertical or feature-slice organization over type-based folders.
- Keep public APIs small and explicit.
- Optimize for readable, testable code over clever abstractions.
- Add tests for new behavior and for regressions.
- Avoid broad refactors when a localized change solves the problem.
- Document architectural exceptions close to the code that requires them.

## Git And Change Discipline

- Work in small, reviewable commits.
- Do not mix unrelated cleanup into feature work.
- Preserve user edits unless the task explicitly requires replacement.
- Prefer targeted diffs and narrow validation after each meaningful change.

## Cross-Language Rules

- Use strict typing and fail fast on invalid input.
- Prefer composition over inheritance.
- Keep state ownership close to the feature that uses it.
- Isolate I/O boundaries so business logic remains easy to test.
- Use framework-native patterns before introducing extra libraries.

## Language Contexts

- Angular guidance lives in `angular/CLAUDE.md` and `angular/.claude/rules/`.
- React guidance lives in `react/CLAUDE.md` and `react/.claude/rules/`.
- .NET guidance lives in `.net/CLAUDE.md` and `.net/.claude/rules/`.

Open the language-specific folder before starting work so Claude loads the correct context automatically.
