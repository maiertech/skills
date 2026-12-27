# AGENTS.md

Terms are defined in `GLOSSARY.md`.

## Derived skills

Each derived skill below lists its base skill and the intentional differences to
preserve when syncing upstream changes:

### `skills/catch-up/` (base: `.agents/skills/catch-up/`)

- **Platforms:** GitHub (with GitHub Issues) and Bitbucket (with Jira via
  Atlassian MCP, never Bitbucket Issues); never transition Jira status.
- **Approval gate:** Gate every local and remote mutation behind one
  user-approved, trimmable itemized plan (base skill auto-authorizes mutations).
- **Scope:** Omit the competing-teammate-PR handoff workflow; focus on
  default-branch drift and getting CONTINUE branches ready to resume.
- **Comments:** Reference `leaving-comments` instead of `leaving-pr-comments`.

### `skills/code-review/` (base: `.agents/skills/code-review/`)

- **Axes & checklists:** Five axes instead of two — adds Bugs, Security, and
  Tests, with checklists in `BUGS.md`, `SECURITY.md`, `TESTS.md`, and
  `STANDARDS.md` pasted in full into sub-agent prompts.
- **Depth:** Pass untracked files, read all modified/untracked files in full,
  trace cross-file context for Bugs/Security/Tests, omit total word caps, and
  split Bugs/Security findings into Confirmed vs Needs verification.
- **Tracker-agnostic:** Remove the `/setup-matt-pocock-skills` prompt; fetch
  referenced issues via the repo's tracker doc or available CLI/MCP tools.

### `skills/grilling/` (base: `.agents/skills/grilling/`)

- **Flow:** Ask one question at a time instead of rounds.

### `skills/leaving-comments/` (base: `.agents/skills/leaving-pr-comments/`)

- **Scope & name:** Renamed from `leaving-pr-comments` and expanded from
  GitHub-only to GitHub PR/issue comments, Bitbucket PR comments, and Jira issue
  comments.
- **Attribution:** Plain Markdown blockquote instead of GitHub `[!NOTE]`
  callout.
- **Usage:** Reference skill of `catch-up`, `resolve-pr`, and `review-pr`.

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues for `maiertech/skills`, using the `gh` CLI.
See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See
`docs/agents/domain.md`.
