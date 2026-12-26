# AGENTS.md

Terms are defined in `GLOSSARY.md`.

## Derived skills

- `skills/catch-up/` is derived from the base skill `.agents/skills/catch-up/`.
  Keep the read-only check then DROP / CONTINUE flow, the four-part 15-second
  ELI5, and safety rules (never merge or close a teammate's PR, clean up only by
  recorded handle and never by port or process pattern, leave shared data and
  user dirty files untouched, leave shared issues open when closing in favor of
  a teammate's open PR). Use the environment's PR integration (forge tools, MCP
  servers, or CLIs) for GitHub and Bitbucket; stop and ask if live PR state
  can't be verified. Issues by forge: GitHub issues on GitHub; Jira via
  Atlassian MCP on Bitbucket (never Bitbucket Issues) — never transition Jira
  status (suggest transitions to the user, and leave them non-blocking for
  `settle`); Jira comments only when approved. Gate every mutation, local and
  remote (rebase, worktrees, cleanup, push, closes, comments, T3 unwatch and
  `settle`), behind one user-approved itemized plan showing verbatim comments
  with attribution; execute only approved items and stop and re-ask on
  surprises. Reference `leaving-comments` for posted comments. Use T3 Code tools
  only when available and approved, and never `settle` on CONTINUE.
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
- `skills/grilling/` is derived from the base skill `.agents/skills/grilling/`.
  Keep one question at a time, not rounds.
- `skills/leaving-comments/` is derived from the base skill
  `.agents/skills/leaving-pr-comments/` and renamed from `leaving-pr-comments`.
  Keep the plain blockquote attribution
  `> 🤖 **<model> responding on behalf of <user>**` (never `[!NOTE]`), the
  model-name honesty and fallback rules, the secrets check, direct reply style,
  preview before posting, and post verification via the platform's integration.
  Scope it to GitHub PR and issue comments, Bitbucket PR comments, and Jira
  issue comments; exclude PR/issue descriptions, commit messages, Jira field
  values, and requested-verbatim text. It is a reference skill of `catch-up` and
  `resolve-review-comments`.

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues for `maiertech/skills`, using the `gh` CLI.
See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See
`docs/agents/domain.md`.
