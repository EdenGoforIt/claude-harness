# React Data Fetching Rules

- Use TanStack Query for remote data.
- Build stable query keys with clear feature ownership.
- Keep fetchers small and typed.
- Validate unknown API payloads at the boundary when the app relies on runtime guarantees.
- Use `useQuery` for reads and `useMutation` for writes.
- Invalidate or update caches deliberately after mutations.
- Prefer optimistic updates only when rollback behavior is clearly handled.

## Avoid

- Manual duplicated loading and error state when React Query already provides it.
- Reusing vague query keys across unrelated resources.
- Large components that fetch, transform, and render all in one place.
