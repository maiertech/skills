# Tests checklist

**Litmus test**: a test earns its keep only if it fails on a real regression in
observable behaviour and keeps passing across harmless internal refactors.

## Missing protection

- Changed or added logic branches without a test exercising each outcome.
- Error, fallback, authorization/rejection, and boundary inputs (null, empty,
  zero, duplicates, failure responses) left untested.
- Bug fixes without a regression test that would fail before the fix.
- Contract changes (public signatures, return shapes, events, schemas) without
  tests verifying the new contract at the public interface.

## Garbage or low-value tests

Flag these for removal or rewrite. Label pre-existing ones in corresponding test
files as **cleanup candidate** to separate them from tests introduced in the
diff.

- **Tautological**: expected value is recomputed using the same logic as the
  implementation, or the test only asserts what a mock was just configured to
  return.
- **No-signal**: tests constants, types, or trivial pass-through wrappers with
  no logic, or uses rubber-stamp assertions (only "didn't throw",
  `toBeDefined()`, or status-200-only checks) without verifying observable
  output or state.
- **Implementation-coupled**: mocks internal collaborators instead of system
  boundaries, tests private internals, asserts call counts/order, or verifies
  internal storage directly instead of through the public interface.
- **Redundant**: duplicates another test covering the same equivalence class and
  failure mode without testing a distinct edge case.
- **Obsolete or dead**: left skipped/commented out, or tests behaviour this
  change removed or superseded.

## Test reliability

- Flaky patterns: real wall-clock timers/sleeps, unseeded randomness, shared
  mutable state across tests, order dependence, or unmocked network calls.
- Silent false-pass tests: missing `await` on async assertions, or `try/catch`
  error tests that pass when nothing throws.
