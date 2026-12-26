---
name: resolve-review-comments
description:
  Resolve pull request review comments by verifying each against the codebase,
  walking through verdicts one at a time, and confirming before mutating the
  remote. Use when the user wants to address PR review feedback, respond to
  human or AI reviewer comments, or clear open review threads.
---

Address pull request review comments across any forge (GitHub, Bitbucket, etc.)
using the environment's PR integration (forge tools, MCP servers, or CLIs).

- **Review thread**: inline comment thread on a file/line (typically
  resolvable).
- **Top-level comment**: PR review summary or general comment (not an inline
  thread).
- **Review item**: one logical issue walked through with the user, mapped back
  to its underlying thread(s) or comment(s).
- **Verdicts**: **Fix**, **Reject** (with justification), **Skip** (untouched).

## Process

### 1. Locate PR and check local state

Target the given PR URL/ID or infer the open PR for the current branch (ask if
none or multiple match; fail fast if no forge integration can access the PR).

Verify local `HEAD` is on the PR's head branch, synced with its remote, and has
a clean working tree. Stop and ask the user before switching branches, pulling,
or touching dirty state.

### 2. Fetch, filter, and assess

Fetch all unresolved **review threads** and **top-level comments** from human
and AI/agent reviewers with full thread history and diff context.

Filter out (recording counts per category): already-resolved threads,
approval/LGTM-only comments, non-review bot noise (deploy previews, coverage, CI
summaries), and open threads where the PR author spoke last (**awaiting reviewer
reply**—keep with full history once a reviewer replies after the author). If
nothing actionable remains, report the counts and stop.

Verify every remaining comment skeptically against the codebase—read full files,
callers, tests, and repo standards/specs, since human and AI reviewers can be
wrong or hallucinate:

- **1–3 comments** (or one file): assess in the main context.
- **4+ comments across multiple files**: group by file/area and dispatch
  parallel sub-agents (fresh context window each) with the comments, full thread
  histories, file paths, and this verification brief, then aggregate.

Group into **review items**, keeping an explicit map back to every underlying
thread/comment for Step 5: merge duplicates across reviewers, pair contradictory
comments side by side, and split multi-point top-level comments where points
merit separate verdicts. Order by impact: conflicts and architectural/blocking →
bugs/security → style/nits. Account for every fetched thread and comment before
moving on.

### 3. Walk through one item at a time

Open with the review-item count and filtered counts by category.

Present **one review item per turn** in impact order and wait for the user's
verdict—keep each message to a single item even when all assessments are ready.
Word each item so `"yes"` accepts your recommendation, giving a brief fix plan
or rejection rationale (defer verbatim reply copy to Step 5):

```
**1/N — <title>** (<file:line or top-level>)
- **Reviewer(s)**: <names, noting AI/bot>
- **Comment**: <summary; both sides for conflicts>
- **Assessment**: <codebase-backed merit check>
- **Recommendation**: **Fix** | **Reject** | **Skip** — <brief plan or rationale>
```

Record the verdict and any adjustments for every item `1/N` through `N/N` before
acting.

### 4. Apply fixes, verify, review, and commit

Skip this step when zero items are marked **Fix**.

1. Record `<pre-fix-HEAD>` (`git rev-parse HEAD`), then apply all **Fix** items
   in one batch.
2. Run the repo's verification suite (tests, typecheck, lint from repo config),
   separating any pre-existing failures from fix failures.
3. Run **one bounded post-fix review pass** scoped strictly to changes since
   `<pre-fix-HEAD>` (`git diff <pre-fix-HEAD>` plus
   `git ls-files --others --exclude-standard`): read modified files in full for
   introduced bugs, regressions, broken callers, or security issues, and confirm
   every **Fix** item is completely addressed with no out-of-scope edits.
   Present any findings, apply user-approved adjustments, re-verify, and
   stop—this pass runs once.
4. Create **one combined new commit** on top of `<pre-fix-HEAD>` and record its
   SHA. Never amend or force-push pushed history unless explicitly asked.

### 5. Confirm once, then push, reply, and resolve

If every item was **Skip**, report no local or remote changes and stop.

Hold all remote mutations behind **one final confirmation gate**, fanning each
verdict back out to every underlying thread/comment. Present:

- **Commit and checks** (if fixes were made): commit SHA, diff summary
  (`<pre-fix-HEAD>..HEAD`), verification results, and post-fix review outcome.
- **Verbatim drafted replies** (on GitHub and Bitbucket drafted with
  `leaving-comments`, including its attribution block): **Fix** replies cite the
  commit SHA and change; **Reject** replies give concise codebase-backed
  justification; split multi-point top-level comments get one combined reply
  covering every **Fix** and **Reject** point.
- **Resolution plan** per underlying thread (user can override any thread):
  - **Fix**: reply + resolve (where the forge supports it).
  - **Reject**: reply + resolve AI/bot threads; leave human threads open.
  - **Skip**: untouched.

Wait for explicit confirmation and apply any edits or overrides. Then push the
commit (if any), post each reply, resolve approved threads, and report the
outcome—including any threads that could not be resolved automatically
(top-level comments or forge/tool limits).
