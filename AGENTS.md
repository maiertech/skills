# AGENTS.md

Terms are defined in `GLOSSARY.md`.

## Derived skills

- `skills/code-review/` is derived from the base skill
  `.agents/skills/code-review/`. Keep five axes: Bugs (ours, not the base
  skill's), Security (split out of Bugs), Tests (authored, static, skips when
  the repo has no test setup), Standards, and Spec. Keep the checklists in
  `BUGS.md`, `SECURITY.md`, and `TESTS.md`, and keep step 4 pasting each
  checklist in full into its sub-agent prompt. Keep the step 4 shared rules:
  pass untracked files to all sub-agents, read all modified and untracked files
  in full, omit total word caps in favour of concise per-finding reporting,
  trace cross-file context (callers, callees, sibling paths, corresponding
  tests) for Bugs/Security/Tests, and split Bugs/Security findings into
  Confirmed vs Needs verification. Keep the Bugs brief as plain text, not a
  quote.
- `skills/grilling/` is derived from the base skill
  `.agents/skills/grilling/`. Keep one question at a time, not rounds.

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues for `maiertech/skills`, using the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
