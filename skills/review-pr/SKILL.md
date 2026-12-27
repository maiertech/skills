---
name: review-pr
description:
  "Review someone else's pull request on GitHub or Bitbucket: run code-review,
  triage findings one by one, and post approved review comments."
---

# Review PR

Review someone else's pull request across GitHub or Bitbucket using the
environment's PR integration (forge tools, MCP servers, or CLIs), composing
`code-review` for analysis and `leaving-comments` for posted feedback.

- **Review item**: one logical finding walked through with the user (merging
  overlapping findings across axes when they describe the same root issue).
- **Verdicts**: **Comment** (`inline` on a diff line, or `top-level`), **Skip**.

## Process

### 1. Locate PR and prepare a read-only checkout

Target the given PR URL, number, or branch (ask if none or multiple match; fail
fast if no forge integration can access the PR).

Fetch PR metadata from the forge: base branch/SHA, head branch/SHA, title,
description, linked issue or Jira ticket, and all existing PR comments/threads.

Fetch the PR's base and head refs from `origin`. Inspect the exact PR head SHA:

- If the active worktree is already clean and on that exact head SHA, use it
  directly.
- Otherwise create a temporary detached worktree at the PR head SHA (record its
  path as `<temp-worktree>`). Never switch branches, modify, or commit in the
  user's active worktree, and always remove `<temp-worktree>` before ending the
  run (even if all items are skipped or you stop early).

### 2. Run `code-review` and prioritize findings

Invoke the `code-review` skill against the PR checkout using the PR's base
branch/SHA as the fixed point and the PR description or linked issue/ticket as
the spec source.

Filter out findings already raised in existing PR comments (recording the
duplicate count), merge overlapping cross-axis findings into **review items**,
and order them by priority:

1. Confirmed `high` / `medium` **Bugs** and **Security**
2. Missing or wrong **Spec** requirements
3. Confirmed `low` **Bugs** / **Security** and `high` / `medium` **Tests**
4. **Needs verification** risks (frame as questions to verify, not proven bugs)
5. **Standards**, nits, and test **cleanup candidates**

Account for every finding before moving on. If nothing actionable remains,
report the summary, clean up `<temp-worktree>` if created, and stop.

### 3. Walk through one item at a time

Open with finding counts by priority tier (plus any duplicates already covered
on the PR).

Present **one review item per turn** in priority order and wait for the user's
verdict—keep each message to a single item even when all findings are ready.
Word each item so `"yes"` accepts your recommendation (defer verbatim comment
copy to Step 4):

```
**1/N — <title>** (<file:line or top-level> | <axis>, <severity>, Confirmed | Needs verification)
- **Issue**: <concise problem and realistic impact>
- **Evidence**: <code path, caller, spec line, or test gap>
- **Recommendation**: **Comment** (inline | top-level) | **Skip** — <suggested angle or tone>
```

- If a finding points to a line outside the PR diff (such as an untouched
  caller), anchor an inline comment to the closest changed hunk citing the
  untouched `file:line`, or recommend a top-level comment.
- Allow the user to adjust the angle/placement or batch-skip remaining
  low-priority items (for example, `"skip remaining nits"`).

Record the verdict for every item before moving to Step 4.

### 4. Confirm once, then post and clean up

If every item was **Skip**, remove `<temp-worktree>` (if created), report no
remote changes, and stop.

Hold all remote mutations behind **one final confirmation gate**. Present:

- **Verbatim drafted comments** formatted with `leaving-comments` (including its
  plain-blockquote attribution block and secrets check), each paired with its
  target (`file:line` inline or top-level).
- **Submission mode**: default to **comments only** (never submit `APPROVE` or
  `REQUEST_CHANGES` unless the user explicitly chooses one here).

Wait for explicit confirmation and apply any edits or trims. Then post only
approved comments:

- **GitHub:** batch inline comments into a single pending review (`create` → add
  comments → `submit`) with any top-level summary so the author receives one
  notification.
- **Bitbucket:** post each approved inline or top-level comment via the PR
  integration.

Verify posting per `leaving-comments`, remove `<temp-worktree>` if created, and
report the posted comment/review URLs (plus any failed or skipped items).
