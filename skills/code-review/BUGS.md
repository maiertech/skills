# Bugs checklist

## Logic

- Off-by-one mistakes.
- Incorrect conditionals or operator precedence.
- Guards that are missing or on the wrong branch.
- Unreachable code.

## Boundary values and collection invariants

- Null, empty, undefined, zero, negative, single-element, duplicate, unsorted,
  or unbounded inputs.
- Integer overflow, precision loss, or rounding mistakes.
- Whitespace, casing, Unicode, or locale assumptions.

## Error handling

- Failures that are swallowed or logged without propagating.
- Thrown or returned errors that nothing catches or checks.

## Async and concurrency

- Missing `await`.
- Unhandled promise rejections.
- Fire-and-forget work whose errors nothing observes.
- Race conditions, stale async responses overwriting newer state, and
  re-entrancy or double-execution bugs.

## State, mutation, and lifecycle

- Unintentional mutation of shared objects or arrays (aliasing).
- Stale caches, closures, or memoized values after underlying state changes.
- Partial state left behind when an operation fails mid-way.
- Initialization or teardown ordering bugs.

## Resource cleanup

- Files, connections, timers, subscriptions, and locks not released on error or
  early return.

## Callers and sibling consistency

- Changed signatures, return shapes, or semantics that existing callers don't
  handle. Search the repo for call sites; the diff alone won't show them.
- Mirror paths left out of sync: updating one path (create vs update, read vs
  write, sync vs async, one handler/branch) while a parallel sibling still
  enforces the old invariant.

## Contracts and compatibility

- Breaking API, event, serialization, or database schema/migration changes.
- `null` vs omitted field vs empty string mismatches across boundaries.
- Non-exhaustive enum or union handling when variants change.
- Broken pagination, sorting, or duplicate-item assumptions.

## External I/O, timeouts, and retries

- Missing timeouts or cancellation on network or external calls.
- Unbounded retries or retries without backoff on transient errors.
- Unchecked non-2xx or partial-failure responses on external calls or batches.

## Data consistency

- Multi-step updates not wrapped in a transaction.
- Non-idempotent operations that may be retried.

## Types, time, and money

- Unsafe type assertions or casts (`as`, `!`, `any`) or loose equality (`==`)
  hiding runtime shape or nullability mismatches.
- Timezone, DST, and date arithmetic mistakes.
- Floating-point arithmetic for currency.

## Config, defaults, and feature flags

- Missing environment/config fallbacks or unsafe defaults.
- Regressions on the off-path when a feature flag or optional setting is
  disabled.

## Performance

- Quadratic work on unbounded data, N+1 queries, or blocking I/O on hot paths.

## Behaviour changes

- Any change in observable behaviour that looks unintentional.
