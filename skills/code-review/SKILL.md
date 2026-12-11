---
name: code-review
description:
  'Review the changes since a fixed point (commit, branch, tag, or merge-base)
  across five axes: Bugs, Security, Tests, Standards, and Spec. Each axis runs
  in a parallel sub-agent. Use when the user wants to review a branch, a PR,
  work-in-progress changes, or asks to "review since X".'
---

Five-axis review of the changes since a fixed point the user supplies:

- **Bugs**: is the changed code correct and robust at its edges and contracts?
  Adapted from the built-in `/review` command in OpenCode. Always runs.
- **Security**: is the changed code safe from attack and data exposure? Always
  runs.
- **Tests**: do the tests lock down the changed behaviour and edge cases, and
  are any touched or adjacent tests garbage worth removing? Skips when the repo
  has no test setup.
- **Standards**: does the code conform to this repo's documented coding
  standards?
- **Spec**: does the code faithfully implement the originating issue / spec?

All five axes run as **parallel sub-agents** so they don't pollute each other's
context, then this skill aggregates their findings. Start every sub-agent with a
fresh context window.

The issue tracker should have been provided to you. If not, tell the user to run
`/setup-matt-pocock-skills`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag,
`main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

The diff is `git diff --merge-base <fixed-point>` plus the untracked files
(`git ls-files --others --exclude-standard`). List the commits with
`git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves
(`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty
diff should fail here, not inside five parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`,
   etc.), fetched via the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name
   or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't
   one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When
`CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

On top of whatever the repo documents, the Standards axis always carries the
**smell baseline** below: a fixed set of Fowler code smells (_Refactoring_,
ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it
  endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible
  Feature Envy"), never a hard violation. Like any standard here, skip anything
  tooling already enforces.

Each smell reads _what it is_ → _how to fix_; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal
  what it does or holds. → rename it; if no honest name comes, the design's
  murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or
  file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than
  its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a
  type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain
  concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs
  across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many
  files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated
  reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs
  the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't
  depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut
  it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most
  of what it inherits. → drop the inheritance, use composition.

### 4. Spawn all five sub-agents in parallel

Before spawning, read [BUGS.md](BUGS.md), [SECURITY.md](SECURITY.md), and
[TESTS.md](TESTS.md) from this skill's directory so you can paste each checklist
in full into its sub-agent prompt—sub-agents run in the target repo and have no
other access to these files.

Check whether the repo has a test setup (test files, test config, or a test
script). If it has none, skip the **Tests** sub-agent and note "no test setup
found" in the final report. If the spec is missing, skip the **Spec** sub-agent
and note "no spec available" in the final report. Bugs, Security, and Standards
always run.

Issue all active sub-agent calls together, in the foreground, and aggregate the
reports they return. Include these **shared rules** in every sub-agent prompt:

- The diff command (`git diff --merge-base <fixed-point>`), the commit list, and
  the untracked files from step 1 (`git ls-files --others --exclude-standard`).
- Read every modified file and every untracked file in full before judging any
  hunk, because surrounding logic changes what a hunk means.
- Write each finding plainly in one tight paragraph or bullet (facts only, no
  praise or filler). Report every real finding regardless of length.

**Bugs sub-agent prompt** should also include:

- The full contents of [BUGS.md](BUGS.md) pasted inline.
- The brief: review the changed code for correctness and edge-case bugs.
  Actively trace every changed branch against concrete boundary inputs, failure
  paths, state transitions, and contracts. Follow direct callers, called
  APIs/types/schemas, sibling paths, and corresponding tests outside the diff to
  verify assumptions and catch forgotten mirror updates. Report only defects
  introduced, exposed, or left inconsistent by this change. Check every category
  in the pasted Bugs checklist.
- The reporting rules: group findings into **Confirmed** (verified against
  surrounding code, callers, and called APIs) and **Needs verification**
  (plausible edge-case risks that depend on assumptions you couldn't prove from
  the repo—state what needs checking). For each finding, give file and line, the
  realistic trigger scenario, input, or environment, the wrong result, and a
  severity (`high`, `medium`, or `low`) rated by realistic impact with the
  factors it depends on. Leave security to Security, test coverage and quality
  to Tests, and style, naming, and structure to Standards.

**Security sub-agent prompt** should also include:

- The full contents of [SECURITY.md](SECURITY.md) pasted inline.
- The brief: review the changed code for security problems. Actively trace
  untrusted inputs across trust boundaries and follow direct callers, called
  APIs, auth guards, and sibling endpoints outside the diff to confirm
  protections rather than assuming them. Report only vulnerabilities introduced,
  exposed, or left inconsistent by this change. Check every category in the
  pasted Security checklist.
- The reporting rules: same format and **Confirmed** / **Needs verification**
  split as the Bugs sub-agent. Leave logic defects to Bugs, test gaps to Tests,
  and style to Standards.

**Tests sub-agent prompt** _(skip if no test setup)_ should also include:

- The full contents of [TESTS.md](TESTS.md) pasted inline.
- The brief: static review only—inspect files without running the test suite.
  Locate and read in full the corresponding test file(s) for every modified
  production file. Check every category in the pasted Tests checklist: (a)
  missing protection for changed branches, error paths, edge cases, bug-fix
  regressions, or contract changes; and (b) garbage or low-value tests to remove
  or rewrite. Scope garbage-test checks to modified test files plus the
  corresponding test files for modified production code; label pre-existing
  garbage tests as **cleanup candidate** so they stay distinct from tests
  introduced in the diff. For each finding, give file and line (or target test
  file for missing tests), the checklist category, the unprotected behaviour or
  why the test adds no signal, and a severity (`high`, `medium`, or `low`).

**Standards sub-agent prompt** should also include:

- The list of standards-source files you found in step 3, **plus the smell
  baseline from step 3** pasted in full (the sub-agent has no other access to
  it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff
  violates a documented standard: cite the standard (file + the rule); and (b)
  any baseline smell you spot: name it and quote the hunk. Distinguish hard
  violations from judgement calls: documented-standard breaches can be hard, but
  baseline smells are always judgement calls, and a documented repo standard
  overrides the baseline. Skip anything tooling enforces."

**Spec sub-agent prompt** _(skip if no spec)_ should also include:

- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or
  partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c)
  requirements that look implemented but where the implementation looks wrong.
  Quote the spec line for each finding."

### 5. Aggregate

Present the five reports under `## Bugs`, `## Security`, `## Tests`,
`## Standards`, and `## Spec` headings, verbatim or lightly cleaned. Do **not**
merge or rerank findings, because the five axes are deliberately separate (see
_Why five axes_).

End with a one-line summary: total findings per axis (noting any skipped axis,
and separating `Needs verification` or `cleanup candidate` counts where present)
and the worst issue _within each axis_ (if any). Don't pick a single winner
across axes: that's the reranking the separation exists to prevent.

## Why five axes

A change can pass one axis and fail another:

- Code that follows every standard and matches the spec, but has a null
  dereference → **Bugs fail, Security, Tests, Standards, and Spec pass.**
- Code that is correct and matches the spec, but accepts requests without
  checking who sent them → **Security fail, Bugs and Spec pass.**
- Code that is correct, secure, clean, and matches the spec, but leaves edge
  cases untested or adds tautological mock tests → **Tests fail, Bugs, Security,
  Standards, and Spec pass.**
- Code that is correct and secure but implements the wrong thing → **Spec fail,
  Bugs and Security pass.**
- Code that does exactly what the issue asked but breaks the project's
  conventions → **Standards fail, Spec pass.**

Reporting them separately stops one axis from masking the others.
