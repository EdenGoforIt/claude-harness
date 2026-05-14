# Claude Code Harness Framework — Implementation Plan

## Overview

Multi-language Claude Code harness providing CLAUDE.md configurations, architecture rules,
and reusable skills (slash commands) for Angular, React, and .NET projects.

Each language folder is a self-contained context. Open Claude Code from within that folder
to activate its CLAUDE.md, rules, and skills automatically.

---

## File Structure (39 files total)

```
claude-harness/
├── CLAUDE.md                          # Root: repo orientation + universal conventions
│
├── angular/
│   ├── CLAUDE.md                      # Tech stack, commands, @imports to rules
│   └── .claude/
│       ├── rules/
│       │   ├── architecture.md        # Standalone, feature slices, dependency direction
│       │   ├── components.md          # Naming, OnPush, signal inputs, smart vs dumb
│       │   ├── state-management.md    # Signals first, signalStore, no BehaviorSubject
│       │   ├── rxjs.md                # takeUntilDestroyed, operator preferences
│       │   └── testing.md             # TestBed, signal testing, coverage targets
│       └── skills/
│           ├── new-component/SKILL.md
│           ├── new-service/SKILL.md
│           ├── add-feature/SKILL.md
│           ├── scaffold-crud/SKILL.md
│           ├── write-tests/SKILL.md
│           ├── migrate-standalone/SKILL.md
│           └── explain-signals/SKILL.md
│
├── react/
│   ├── CLAUDE.md
│   └── .claude/
│       ├── rules/
│       │   ├── architecture.md        # Feature slices, barrel exports, type safety
│       │   ├── components.md          # PascalCase, props interface, memoization rules
│       │   ├── state-management.md    # Zustand vs Context, no server state in Zustand
│       │   ├── data-fetching.md       # React Query, query keys, optimistic updates
│       │   └── testing.md             # RTL, msw, accessible queries
│       └── skills/
│           ├── new-component/SKILL.md
│           ├── new-hook/SKILL.md
│           ├── add-feature/SKILL.md
│           ├── scaffold-crud/SKILL.md
│           ├── write-tests/SKILL.md
│           ├── new-page/SKILL.md
│           └── add-query/SKILL.md
│
└── .net/
    ├── CLAUDE.md
    └── .claude/
        ├── rules/
        │   ├── architecture.md        # Layer deps, Result pattern, no AutoMapper
        │   ├── api-conventions.md     # Minimal APIs, Problem Details, versioning
        │   ├── database.md            # EF config classes, migrations, soft delete
        │   ├── vertical-slice.md      # Feature folders, no shared base classes
        │   └── testing.md             # xUnit, FluentAssertions, Testcontainers
        └── skills/
            ├── new-feature/SKILL.md
            ├── scaffold-crud/SKILL.md
            ├── add-endpoint/SKILL.md
            ├── write-tests/SKILL.md
            ├── add-migration/SKILL.md
            └── new-validator/SKILL.md
```

---

## Implementation Phases

### Phase 1 — Root

- [x] `CLAUDE.md` — repo orientation, universal git conventions, cross-language rules

### Phase 2 — Angular (14 files)

- [x] `angular/CLAUDE.md`
- [x] `angular/.claude/rules/architecture.md`
- [x] `angular/.claude/rules/components.md`
- [x] `angular/.claude/rules/state-management.md`
- [x] `angular/.claude/rules/rxjs.md`
- [x] `angular/.claude/rules/testing.md`
- [x] `angular/.claude/skills/new-component/SKILL.md`
- [x] `angular/.claude/skills/new-service/SKILL.md`
- [x] `angular/.claude/skills/add-feature/SKILL.md`
- [x] `angular/.claude/skills/scaffold-crud/SKILL.md`
- [x] `angular/.claude/skills/write-tests/SKILL.md`
- [x] `angular/.claude/skills/migrate-standalone/SKILL.md`
- [x] `angular/.claude/skills/explain-signals/SKILL.md`

### Phase 3 — React (13 files)

- [x] `react/CLAUDE.md`
- [x] `react/.claude/rules/architecture.md`
- [x] `react/.claude/rules/components.md`
- [x] `react/.claude/rules/state-management.md`
- [x] `react/.claude/rules/data-fetching.md`
- [x] `react/.claude/rules/testing.md`
- [x] `react/.claude/skills/new-component/SKILL.md`
- [x] `react/.claude/skills/new-hook/SKILL.md`
- [x] `react/.claude/skills/add-feature/SKILL.md`
- [x] `react/.claude/skills/scaffold-crud/SKILL.md`
- [x] `react/.claude/skills/write-tests/SKILL.md`
- [x] `react/.claude/skills/new-page/SKILL.md`
- [x] `react/.claude/skills/add-query/SKILL.md`

### Phase 4 — .NET (12 files)

- [x] `.net/CLAUDE.md`
- [x] `.net/.claude/rules/architecture.md`
- [x] `.net/.claude/rules/api-conventions.md`
- [x] `.net/.claude/rules/database.md`
- [x] `.net/.claude/rules/vertical-slice.md`
- [x] `.net/.claude/rules/testing.md`
- [x] `.net/.claude/skills/new-feature/SKILL.md`
- [x] `.net/.claude/skills/scaffold-crud/SKILL.md`
- [x] `.net/.claude/skills/add-endpoint/SKILL.md`
- [x] `.net/.claude/skills/write-tests/SKILL.md`
- [x] `.net/.claude/skills/add-migration/SKILL.md`
- [x] `.net/.claude/skills/new-validator/SKILL.md`

---

## Key Design Decisions

| Decision                                          | Rationale                                                                                                              |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `skills/<name>/SKILL.md` over flat `commands/`    | Supports supporting files, frontmatter, and subagent forking                                                           |
| `disable-model-invocation: true` on action skills | Prevents Claude from spontaneously scaffolding mid-conversation                                                        |
| `@.claude/rules/*.md` imports in CLAUDE.md        | Keeps CLAUDE.md under 80 lines; detail lives in focused rule files                                                     |
| `$ARGUMENTS` in skills                            | Single-arg skills use `$ARGUMENTS`; multi-arg uses `$0`/`$1`                                                           |
| `allowed-tools` scoped per skill                  | Minimizes permission grants — e.g. `add-migration` gets `Bash(dotnet ef *)`, `write-tests` gets `Read Write Glob` only |

---

## Skills Reference

### Angular Skills

| Skill              | Command                                   | Purpose                                                            |
| ------------------ | ----------------------------------------- | ------------------------------------------------------------------ |
| new-component      | `/new-component <path/name>`              | Standalone component with OnPush, signal inputs, spec file         |
| new-service        | `/new-service <path/name>`                | Injectable service with inject(), HTTP methods, spec file          |
| add-feature        | `/add-feature <feature-name>`             | Full feature slice: routes, smart component, service, models       |
| scaffold-crud      | `/scaffold-crud <entity-name>`            | Complete CRUD: model, service, list/detail/form components, routes |
| write-tests        | `/write-tests <path/file.ts>`             | Unit tests for component or service, 80% branch coverage target    |
| migrate-standalone | `/migrate-standalone <path/component.ts>` | Migrate NgModule-based component to standalone                     |
| explain-signals    | `/explain-signals [path/file.ts]`         | Analyze reactive state and suggest Signal migrations               |

### React Skills

| Skill         | Command                             | Purpose                                                                  |
| ------------- | ----------------------------------- | ------------------------------------------------------------------------ |
| new-component | `/new-component <ComponentName>`    | Function component with typed props, Tailwind, test file                 |
| new-hook      | `/new-hook <useHookName>`           | Custom hook with TypeScript return type, cleanup, renderHook tests       |
| add-feature   | `/add-feature <feature-name>`       | Feature slice: types, api hooks, store, components, barrel export        |
| scaffold-crud | `/scaffold-crud <EntityName>`       | Full CRUD: Zod types, React Query hooks, list/form/detail, pages, routes |
| write-tests   | `/write-tests <path/Component.tsx>` | Vitest + RTL tests with msw mocking                                      |
| new-page      | `/new-page <PageName> </route>`     | Route page component wired into router config                            |
| add-query     | `/add-query <endpoint description>` | useQuery or useMutation hook with Zod validation and test                |

### .NET Skills

| Skill         | Command                               | Purpose                                                                   |
| ------------- | ------------------------------------- | ------------------------------------------------------------------------- |
| new-feature   | `/new-feature <FeatureName>`          | Vertical Slice: command/query, handler, validator, endpoint, tests        |
| scaffold-crud | `/scaffold-crud <EntityName>`         | Full CRUD: 5 slices, EF entity, configuration, endpoints, migrations hint |
| add-endpoint  | `/add-endpoint <CommandOrQueryName>`  | Minimal API endpoint for an existing MediatR command/query                |
| write-tests   | `/write-tests <path/File.cs>`         | xUnit + FluentAssertions tests for handler, validator, or entity          |
| add-migration | `/add-migration <MigrationName>`      | EF Core migration with build verification and diff review                 |
| new-validator | `/new-validator <CommandOrQueryName>` | FluentValidation AbstractValidator with rules and test coverage           |

---

## Tech Stack per Language

### Angular

- Angular 17+ (standalone components, no NgModules)
- TypeScript 5.x strict mode
- Angular Signals + `@ngrx/signals` signalStore
- RxJS 7.x (interop via `toSignal` / `toObservable`)
- Angular Material 17+
- Nx (optional monorepo)
- Jasmine/Karma or Jest + Testing Library
- Playwright or Cypress for E2E

### React

- React 18+ with TypeScript 5.x strict mode
- Vite 5+
- React Router v6
- Zustand (UI state) / Redux Toolkit (domain state)
- TanStack Query v5
- shadcn/ui + Tailwind CSS v3
- Zod + React Hook Form
- Vitest + React Testing Library + msw
- Playwright for E2E

### .NET

- .NET 8/9, ASP.NET Core Minimal APIs
- Entity Framework Core 8 with SQL Server or PostgreSQL
- MediatR 12 (CQRS)
- FluentValidation 11
- Mapster (not AutoMapper)
- xUnit + FluentAssertions + NSubstitute
- Testcontainers for integration tests
- Scalar (OpenAPI UI)
