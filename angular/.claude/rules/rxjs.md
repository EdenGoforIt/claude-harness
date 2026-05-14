# Angular RxJS Rules

- Use RxJS where the problem is naturally stream-based: HTTP, router events, websockets, or complex async composition.
- Prefer `takeUntilDestroyed()` for subscriptions tied to Angular lifecycles.
- Convert observables to signals at component boundaries when signal consumption improves clarity.
- Prefer declarative pipelines over manual nested subscriptions.
- Keep operators readable; break large pipelines into named helpers when needed.

## Operator Preferences

- `switchMap` for request replacement.
- `concatMap` for ordered writes.
- `exhaustMap` for drop-while-busy behavior.
- `combineLatest` for long-lived joined state.
- `forkJoin` for one-time parallel requests.
- `shareReplay` only when caching semantics are intentional and documented.

## Avoid

- `subscribe` inside `subscribe`.
- Silent streams that swallow errors without UI handling.
- Subject-heavy orchestration when signals or direct composition would be simpler.
