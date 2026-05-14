---
name: add-feature
description: "Use when creating a new React feature slice with types, API hooks, store or local state, components, and exports from a feature name."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Add React Feature

Create a feature slice from `$ARGUMENTS`.

## Workflow

1. Read neighboring features to match folder shape and routing style.
2. Create the smallest complete feature boundary.
3. Include typed models, API hooks, and the minimum UI needed to make the feature coherent.
4. Export only the intended public surface.
5. Add tests around the most important feature behavior.
