# Bugs checklist

## Logic

- Off-by-one mistakes.
- Incorrect conditionals.
- Guards that are missing or on the wrong branch.
- Unreachable code.

## Edge cases

- Null, empty, and undefined inputs.
- Error conditions.
- Race conditions and ordering between concurrent steps.

## Error handling

- Failures that are swallowed.
- Thrown or returned values that nothing catches.

## Async and concurrency

- Missing `await`.
- Unhandled promise rejections.
- Fire-and-forget work whose errors nothing observes.

## Resource cleanup

- Files, connections, timers, and locks not released when an error is thrown.
- Early returns or exceptions that skip cleanup.

## Callers

- Changed signatures, return shapes, or meanings that existing callers don't
  handle.
- Search the repo for call sites. The diff alone won't show them.

## Data consistency

- Multi-step updates that aren't wrapped in a transaction.
- Non-idempotent operations that may be retried.

## Types, time, and money

- Loose equality (`==`) where strict equality is needed.
- Timezone and date mistakes.
- Floating-point arithmetic for currency.

## Performance

Only where obviously problematic: quadratic work on unbounded data, N+1 queries,
or blocking I/O on hot paths.

## Behaviour changes

Any change in observable behaviour, especially one that looks unintentional.
