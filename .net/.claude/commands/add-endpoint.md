---
name: add-endpoint
description: "Use when adding a Minimal API endpoint for an existing .NET command or query type from its name."
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Add .NET Endpoint

Add an endpoint for `$ARGUMENTS`.

## Workflow

1. Locate the existing command or query and its handler.
2. Determine the appropriate HTTP verb, route, and response codes.
3. Add the endpoint with explicit binding and response mapping.
4. Ensure authorization and validation stay visible at the boundary.
5. Add or update endpoint tests when the project has them.
