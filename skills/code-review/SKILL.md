---
name: code-review
description:
  Run a five-axis code review of git changes. Use when asked to review a branch,
  PR, or diff since a fixed point.
---

# Code Review

Five-axis parallel review of changes since a fixed point (**Bugs**,
**Security**, **Tests**, **Standards**, **Spec**). Run every active axis in a
fresh, parallel sub-agent so axes do not pollute each other, then aggregate
their findings without merging or reranking across axes.

## 1. Pin the fixed point

Use the fixed point the user supplied (commit SHA, branch, tag, `main`,
`HEAD~5`, etc.); ask if none was given.

- Diff: `git diff --merge-base <fixed-point>`
- Untracked files: `git ls-files --others --exclude-standard`
- Commits: `git log <fixed-point>..HEAD --oneline`

Confirm `git rev-parse <fixed-point>` succeeds and the diff (including untracked
files) is non-empty before spawning sub-agents.

## 2. Identify the spec source

Check for the originating spec in this order:

1. Issue references in commit messages (`#123`, `Closes #45`, `PROJ-123`, GitLab
   `!67`, etc.), fetched via the repo's documented issue-tracker workflow or
   available tracker tools (CLI/MCP).
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name
   or feature.
4. If nothing is found, ask the user where the spec is. If there is none, skip
   the **Spec** sub-agent and note "no spec available".

## 3. Identify standards sources and test setup

- **Standards:** find every file documenting coding standards in the repo
  (always include `CODING_STANDARDS.md` and `CONTRIBUTING.md` if present).
- **Tests:** check whether the repo has a test setup (test files, test config,
  or a test script). If none exists, skip the **Tests** sub-agent and note "no
  test setup found".

## 4. Spawn active sub-agents in parallel

Read [BUGS.md](BUGS.md), [SECURITY.md](SECURITY.md), [TESTS.md](TESTS.md), and
[STANDARDS.md](STANDARDS.md) from this skill's directory so you can paste each
checklist in full into its sub-agent prompt (sub-agents run in the target repo
and cannot read skill files directly).

**Bugs**, **Security**, and **Standards** always run; **Tests** and **Spec**
skip only when unavailable per steps 2–3. Spawn all active sub-agents together
in the foreground.

### Shared prompt rules (every sub-agent)

- Include the diff command, commit list, and untracked files from step 1.
- Read every modified file and every untracked file in full before judging any
  hunk.
- Write each finding plainly in one tight paragraph or bullet (facts only, no
  praise or filler). Report every real finding regardless of length.

### Shared reporting format (Bugs and Security)

Group findings into **Confirmed** (verified against surrounding code, callers,
and called APIs) and **Needs verification** (plausible risks depending on
unproven assumptions—state what needs checking). For each finding, include file
and line, realistic trigger scenario/input/environment, wrong result, and
severity (`high`, `medium`, or `low`) rated by realistic impact with its
factors.

### Axis briefs

- **Bugs:** Paste [BUGS.md](BUGS.md) in full. Trace every changed branch against
  concrete boundary inputs, failure paths, state transitions, and contracts.
  Follow direct callers, called APIs/types/schemas, sibling paths, and
  corresponding tests outside the diff to verify assumptions and catch forgotten
  mirror updates. Report only defects introduced, exposed, or left inconsistent
  by this change, checking every checklist category. Leave security to Security,
  tests to Tests, and style/naming/structure to Standards.
- **Security:** Paste [SECURITY.md](SECURITY.md) in full. Trace untrusted inputs
  across trust boundaries and follow direct callers, called APIs, auth guards,
  and sibling endpoints outside the diff to confirm protections rather than
  assuming them. Report only vulnerabilities introduced, exposed, or left
  inconsistent by this change, checking every checklist category. Leave logic
  defects to Bugs, test gaps to Tests, and style to Standards.
- **Tests** _(skip if no test setup)_: Paste [TESTS.md](TESTS.md) in full.
  Static review only—do not run the test suite. Locate and read in full the
  corresponding test files for every modified production file. Check every
  checklist category: (a) missing protection for changed branches, error paths,
  edge cases, bug-fix regressions, or contract changes; and (b) garbage or
  low-value tests in modified or corresponding test files to remove or rewrite
  (label pre-existing ones as **cleanup candidate**). For each finding, give
  file and line (or target test file), checklist category, unprotected behaviour
  or why the test adds no signal, and severity (`high`, `medium`, or `low`).
- **Standards:** Pass the standards files from step 3 and paste
  [STANDARDS.md](STANDARDS.md) in full. Report per file/hunk: (a) documented
  standard violations (cite file + rule); and (b) baseline smells (name the
  smell and quote the hunk), applying the override and judgement-call rules in
  [STANDARDS.md](STANDARDS.md).
- **Spec** _(skip if no spec)_: Pass the spec path or fetched contents. Report:
  (a) missing or partial spec requirements; (b) unrequested behaviour (scope
  creep); and (c) implemented requirements that look wrong. Quote the spec line
  for each finding.

## 5. Aggregate

Present the five reports under `## Bugs`, `## Security`, `## Tests`,
`## Standards`, and `## Spec`, verbatim or lightly cleaned. Keep axes
separate—never merge or rerank findings across axes so one axis cannot mask
another.

End with a one-line summary: total findings per axis (noting skipped axes and
separating `Needs verification` or `cleanup candidate` counts where present) and
the worst issue _within each axis_ (if any). Do not pick a single winner across
axes.
