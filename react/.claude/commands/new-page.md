---
name: new-page
description: "Use when creating a React route page and wiring it into router configuration from a page name and route path."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# New React Page

Create a page from `$0` and route path `$1`.

## Workflow

1. Inspect current route configuration and page conventions.
2. Create the page component with typed props only if the router requires them.
3. Wire the new route into the nearest route definition.
4. Add a basic render test if the project tests pages.
5. Report any navigation links or layout updates left undone.
