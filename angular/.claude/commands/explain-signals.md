---
name: explain-signals
description: "Use when reviewing Angular reactive code to explain where Signals fit and to suggest Signal-based refactors for a file or feature."
allowed-tools:
  - Read
  - Glob
---

# Explain Angular Signals

Analyze `$ARGUMENTS` when provided, or the nearest relevant feature when omitted.

## Workflow

1. Identify current state sources, subscriptions, and template bindings.
2. Explain which values should remain observables and which could become signals.
3. Suggest specific migrations using `signal`, `computed`, `effect`, `toSignal`, or `signalStore`.
4. Call out tradeoffs and migration risks.
5. Do not modify files unless explicitly asked in the follow-up.
