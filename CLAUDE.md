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

# Things to put in your memory

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.
