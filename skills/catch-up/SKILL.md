---
name: catch-up
description:
  Get back into flow on an old thread or clear it out when the work is no longer
  needed. Use when the user says 'catch up' or 'catch me up'.
---

# Catch Up

Get the user back into flow on an old thread with minimal cognitive load, or
clear it out if the work is no longer needed.

Use `leaving-comments` for every PR, issue, or Jira comment you post. Never
merge or close a teammate's PR. Never transition Jira ticket status — suggest
Jira status changes for the user to apply instead.

## 1. Check if the work is still needed (read-only)

Only read-only work runs before approval: fetching `origin`, reading PR,
CI/build, review, issue, or Jira state, and inspecting git history, worktrees,
and diffs. Every mutation — local or remote — waits for an approved plan in
step 2.

Fetch latest `origin` and verify against live forge state via the environment's
PR integration (forge tools, MCP servers, or CLIs) on GitHub or Bitbucket and
the repo's current default branch (detect it rather than assuming `main`). If
live PR state can't be verified on the repo's forge, stop and ask rather than
guessing.

- Was our PR already merged or closed?
- Does the problem still exist on the default branch (not fixed, removed, or
  obsoleted by newer architecture)?
- Is a core teammate already further along (merged fix or further-along open
  PR)?
- Is it still significant enough to deserve the user's attention?

For each open PR on this thread, record its live remote head SHA from the PR
integration (`<remote-head-SHA>`) and compare it with local `HEAD` (note if the
local branch is behind or diverged from the remote head).

Check related issues by forge, also read-only:

- **GitHub repos:** read issues we opened that relate to the thread via the
  available issue integration (CLI or MCP).
- **Bitbucket repos:** tickets live in Jira, not Bitbucket Issues. Find linked
  Jira tickets from the branch name, PR title or description, or thread context,
  and read ticket status via Atlassian MCP.

If an issue tracker or Atlassian MCP is unreachable, leave its tickets
untouched, note their status as unverified, and continue with the PR evidence.

Choose **DROP** only when the evidence is clear. Choose **CONTINUE** when the
work is still needed or when dropping is a borderline call. For CONTINUE,
inspect base-branch changes since divergence for conceptual conflicts (changed
APIs, invariants, or deleted/moved paths) — a clean rebase does not prove the
implementation still fits. If the goal still holds but the implementation
already no longer fits, propose zero mutations and give the ELI5 directly with
the smallest credible rewrite.

## 2. Confirm the mutation plan

If you propose zero mutations, skip this gate and report directly with a receipt
or ELI5. Otherwise present one concrete mutation plan for **DROP** or
**CONTINUE** and wait for explicit approval before any mutation.

Itemize every proposed mutation so the user can approve the plan as a whole or
trim individual items:

- **Closes:** each PR or GitHub issue to close, paired with its verbatim
  one-line close-reason comment (formatted with `leaving-comments`). Note when a
  close is in favor of a teammate's open PR.
- **Standalone comments:** each remaining PR, issue, or Jira comment (teammate
  handoff comment or needed Jira comment) with its target and verbatim final
  Markdown **including its `leaving-comments` attribution block**. For a
  teammate handoff comment, name the close of our PR it depends on.
- **Local mutations:** commit/branch to rebase and base to rebase onto;
  disposable worktree creation and removal (on a detached HEAD or temp branch,
  proposed when the active worktree has uncommitted user edits); focused checks
  to run; and on DROP, cleanup targets by recorded handle (task ID, PID, temp DB
  or branch name).
- **Push (CONTINUE only):** exact push command with an explicit lease SHA from
  step 1:
  `git push --force-with-lease=<branch>:<remote-head-SHA> origin <branch>`.
- **T3 Code** (only if these tools are available): on DROP, list
  `unwatch_pull_request` (if watching) and `t3_thread_organize` with `settle` as
  separate trimmable items.

List separately as **user actions / skipped items** (never executed by the
agent): suggested Jira status transitions for the user to apply in Jira, and any
unverified or unreachable issues or Jira tickets left untouched.

Apply any trims or overrides the user gives — a user may approve closing a PR
while declining a proposed Jira comment or `settle` — and execute only approved
items. If execution hits failures or surprises (rebase conflicts, failing
checks, unexpected `git range-diff`, rejected lease push, or a needed step
outside the approved plan), stop before pushing or doing further mutations,
report the current state and blockers (ELI5 on CONTINUE, receipt on DROP), and
re-ask before proceeding.

## 3A. DROP — close, notify, clean up, settle

Run only the approved items from step 2:

1. **Close and notify:** For each approved PR or GitHub issue, close via the
   environment's integration and post its approved one-line close reason
   **exactly once** as a comment with its `leaving-comments` attribution (either
   via a close-with-comment option that posts your exact Markdown verbatim on
   success, or by closing first and then posting the comment). If a close fails,
   skip its close-reason comment and record the failure. Leave the shared GitHub
   issue or Jira ticket open when closing in favor of a teammate's _open_ PR.
   Post approved standalone comments: on a teammate's PR, post the handoff
   comment (saying ours, linked, was closed in favor of theirs and asking them
   to let the user know directly if theirs won't merge) **only if the close of
   our competing PR was approved and succeeded**; post approved Jira comments
   via Atlassian MCP. Leave unapproved, unverified, or unreachable items
   untouched.
2. **Clean up:** Stop task-started processes and resources (dev servers,
   watchers, tunnels, preview processes, temp databases/branches) strictly by
   approved recorded handle (task ID, PID after checking its command line,
   DB/branch name) — never by port, process name, or pattern. Leave shared data,
   unhandled items, and user-owned dirty worktree files untouched and note them.
   Call `unwatch_pull_request` only when approved and available.
3. **Settle and receipt:** Call `t3_thread_organize` with `settle` (as your last
   tool call before the receipt) only when `settle` was approved and not
   trimmed, `t3_thread_organize` is available, and no approved close, comment,
   cleanup, or unwatch step failed. Suggested Jira transitions left to the user
   do not block settling. Post a brief receipt summarizing what closed or was
   cleaned up, comments posted or skipped (and why), failures or other skipped
   items, and suggested Jira status transitions for the user.

## 3B. CONTINUE — modernize and ELI5

1. **Modernize (approved items only):**
   - With an open PR, rebase `<remote-head-SHA>` (the PR's live remote head
     recorded in step 1, so commits pushed from elsewhere are never omitted)
     onto the freshly fetched base. Use the approved disposable worktree when
     the active worktree has uncommitted user edits. Verify intent with
     `git range-diff` and run the approved focused checks for the touched area.
   - Push with
     `git push --force-with-lease=<branch>:<remote-head-SHA> origin <branch>`
     using the exact SHA recorded in step 1 (never bare `--force-with-lease` or
     a SHA re-resolved after another fetch) only if that push was approved,
     rebase, `git range-diff`, and checks all pass, and the implementation still
     fits. If the implementation no longer fits, stop before pushing and note
     the smallest credible rewrite in the ELI5; other failures follow step 2's
     stop-and-re-ask rule. Once finished with an approved disposable worktree
     (or when reporting a conflicted one to the user), remove it only if its
     removal was approved.
   - With no PR yet, rebase a clean local branch onto latest base only if that
     rebase was approved and leave dirty edits untouched; do not push.
   - Post any approved standalone comments (Jira comments via Atlassian MCP),
     reporting in the ELI5 any approved item skipped after a failure.
2. **ELI5:** Leave the thread unsettled (never call `settle` on CONTINUE) and
   summarize in plain English so the user can scan it in 15 seconds (no commit
   logs or diff play-by-play):
   - **What this is:** one sentence on the problem and why it still matters.
   - **Where it's at:** PR and issue/Jira links, what's built, rebase/rework and
     push status (including if push failed or was not approved, and whether
     local `HEAD` in the active worktree still points to pre-rebase commits),
     and live CI/build and review/approval state from the forge.
   - **What's left:** 1–3 bullets on actual blockers or remaining work,
     including suggested Jira status changes for the user to apply and any
     approved steps skipped after a failure.
   - **Next step:** one concrete action or single decision, recommendation
     first.
