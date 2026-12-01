---
name: code-review
description:
  'Review the changes since a fixed point (commit, branch, tag, pull request, or
  uncommitted work) along three axes: Bugs (is the changed code correct, secure,
  and robust at its edges?), Standards (does it follow this repo''s documented
  coding standards?), and Spec (does it match what the originating issue or spec
  asked for?). Runs all three in parallel sub-agents and reports them side by
  side. Use when the user wants to review a branch, a PR, work-in-progress
  changes, asks to "review since X", or asks to hunt for bugs or security issues
  in a diff.'
---

Three-axis review of the diff between `HEAD` and a fixed point the user
supplies:

- **Bugs**: is the changed code correct, secure, and robust at its edges?
  Adapted from the built-in `/review` command in OpenCode. Always runs.
- **Standards**: does the code conform to this repo's documented coding
  standards, plus a smell baseline?
- **Spec**: does the code faithfully implement the originating issue or spec?

All three axes run as **parallel sub-agents** so they don't pollute each other's
context, then this skill aggregates their findings. Start every sub-agent with a
fresh context window.

The issue tracker should have been provided to you. If not, tell the user to run
`/setup-matt-pocock-skills`.

## Process

### 1. Pin the fixed point

Whatever the user supplied is the fixed point: a commit SHA, branch name, tag,
`main`, `HEAD~5`, a pull request number or URL, or `uncommitted` for work that
isn't committed yet. If they didn't specify one, ask for it.

Capture the diff command once:

- Commits: `git diff <fixed-point>...HEAD` (three-dot, so the comparison is
  against the merge-base). Also note `git log <fixed-point>..HEAD --oneline`.
- Pull request: `gh pr diff <pr>`, with `gh pr view <pr>` for the description
  and linked issues.
- Uncommitted: `git diff HEAD`, plus the full contents of each file from
  `git ls-files --others --exclude-standard`.

Before going further, confirm the fixed point resolves
(`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty
diff should fail here, not inside three parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages or pull request description (`#123`,
   `Closes #45`, GitLab `!67`, etc.), fetched via the workflow in the tracker
   doc.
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

Each smell reads _what it is_ → _how to fix_. Match it against the diff:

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

### 4. Spawn the sub-agents in parallel

Issue all three sub-agent calls together, in the foreground, and aggregate the
reports they return.

**Bugs sub-agent prompt** should include:

- The diff command and commit list.
- The instruction to read each changed file in full, not only the hunks.
- The brief: "Review only the changed code. Read each modified file in full
  before judging a change, because code that looks wrong in isolation can be
  right given its surrounding logic. Look for:
  - Logic errors: off-by-one mistakes, incorrect conditionals, guards that are
    missing or on the wrong branch, unreachable code.
  - Edge cases: null, empty, and undefined inputs; error conditions; race
    conditions and ordering between concurrent steps.
  - Error handling: failures that are swallowed, or thrown or returned values
    that nothing catches.
  - Security:
    - Injection: untrusted input reaching a SQL, shell, template, or HTML
      interpreter, or a filesystem path (path traversal).
    - Authentication and authorization: every new or changed entry point checks
      who may call it, before it acts.
    - Data exposure: secrets, tokens, or personal data in logs, error messages,
      responses, or client-side code.
    - Unsafe deserialization or dynamic evaluation of untrusted input.
    - Server-side request forgery and open redirects from user-supplied URLs.
    - Insecure defaults: disabled certificate checks, wildcard CORS, permissive
      file modes.
    - Validation at each trust boundary.
  - Performance: only where obviously problematic, such as quadratic work on
    unbounded data, N+1 queries, or blocking I/O on hot paths.
  - Behaviour changes: any change in observable behaviour, especially one that
    looks unintentional.

  For each finding, give file and line, the realistic scenario, input, or
  environment that triggers it, the wrong result, and a severity (high, medium,
  or low) that states which of those factors it depends on. Report a bug only
  when you are confident it is one. If you can't verify a suspicion, say 'not
  sure about X' rather than reporting it as a bug. Use the surrounding code and
  called APIs to confirm each finding. Leave style, naming, and structure to the
  Standards axis. Under 500 words."

**Standards sub-agent prompt** should include:

- The full diff command and commit list.
- The list of standards-source files you found in step 3, **plus the smell
  baseline from step 3** pasted in full (the sub-agent has no other access to
  it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff
  violates a documented standard: cite the standard (file + the rule); and (b)
  any baseline smell you spot: name it and quote the hunk. Distinguish hard
  violations from judgement calls: documented-standard breaches can be hard, but
  baseline smells are always judgement calls, and a documented repo standard
  overrides the baseline. Skip anything tooling enforces. Under 400 words."

**Spec sub-agent prompt** should include:

- The diff command and commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or
  partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c)
  requirements that look implemented but where the implementation looks wrong.
  Quote the spec line for each finding. Under 400 words."

If the spec is missing, skip the Spec sub-agent and note this in the final
report. The Bugs and Standards sub-agents still run.

### 5. Aggregate

Present the three reports under `## Bugs`, `## Standards`, and `## Spec`
headings, verbatim or lightly cleaned. Do **not** merge or rerank findings,
because the three axes are deliberately separate (see _Why three axes_).

End with a one-line summary: total findings per axis, and the worst issue
_within each axis_ (if any). Don't pick a single winner across axes: that's the
reranking the separation exists to prevent.

## Why three axes

A change can pass one axis and fail another:

- Code that follows every standard and matches the spec, but has a null
  dereference → **Bugs fail, Standards and Spec pass.**
- Code that is correct and secure but implements the wrong thing → **Spec fail,
  Bugs pass.**
- Code that does exactly what the issue asked but breaks the project's
  conventions → **Standards fail, Spec pass.**

Reporting them separately stops one axis from masking the others.

## Attribution

Standards and Spec are adapted from Matt Pocock's
[code-review skill](https://github.com/mattpocock/skills) (MIT). The Bugs axis
is adapted from the built-in `/review` command in
[OpenCode](https://github.com/anomalyco/opencode) (MIT).
