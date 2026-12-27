---
name: catch-up
description:
  Get back into flow on an old thread or clear it out when the work is no longer
  needed. Use when the user says 'catch up' or 'catch me up'.
---

# Catch Up

Get the user back into flow on an old thread with minimal cognitive load, or
clear it out if the work is no longer needed.

## Invariants

- **Approval gate:** Step 1 is strictly read-only. Every local or remote
  mutation waits for an approved plan in step 2; execute **only** approved items
  (respecting trims/overrides) and leave unapproved, unverified, or unreachable
  items untouched.
- **Stop on surprises:** On any failure or surprise (rebase conflict, failing
  check, unexpected `git range-diff`, rejected lease push, or a needed step
  outside the plan), stop before pushing or doing further mutations, report
  state and blockers (receipt on DROP, ELI5 on CONTINUE), and re-ask.
- **Comments:** Format every PR, issue, or Jira comment with `leaving-comments`.
- **Hard limits:** Never merge or close a teammate's PR. Never transition Jira
  ticket status — suggest transitions for the user to apply instead. Use T3 Code
  tools only when available, and never call `settle` on CONTINUE.

## 1. Check if the work is still needed (read-only)

Only read-only work runs here: fetching `origin`, reading PR, CI/build, review,
issue, or Jira state, and inspecting git history, worktrees, and diffs.

Fetch latest `origin`, detect the repo's default branch (do not assume `main`),
and verify live forge state via the environment's PR integration (forge tools,
MCP servers, or CLIs) on GitHub or Bitbucket. If live PR state cannot be
verified, stop and ask rather than guessing.

- Was our PR already merged or closed?
- Does the problem still exist on the default branch (not fixed, removed, or
  obsoleted by newer commits)?
- Is it still worth the user's attention?

For each open PR on this thread, record its live remote head SHA
(`<remote-head-SHA>`) and compare it with local `HEAD` (note if local `HEAD` is
behind, ahead, or diverged).

Check related issues by forge:

- **GitHub:** read issues we opened for this thread via CLI or MCP.
- **Bitbucket:** tickets live in Jira, never Bitbucket Issues. Find linked Jira
  tickets from the branch name, PR title/description, or thread context and read
  status via Atlassian MCP.
- If an issue tracker or Atlassian MCP is unreachable, note tickets as
  unverified and continue with the PR evidence.

Choose **DROP** only when the evidence is clear; choose **CONTINUE** when still
needed or borderline. On CONTINUE, inspect commits landed on the default branch
since divergence for conceptual conflicts (changed APIs, contracts, invariants,
or deleted/moved paths) — a clean rebase does not prove the implementation still
fits. If the goal holds but the implementation no longer fits, propose zero
mutations and skip straight to the ELI5 with the smallest credible rewrite.

## 2. Confirm the mutation plan

If zero mutations are proposed, skip this gate and report directly (receipt or
ELI5). Otherwise present one concrete, trimmable plan and wait for explicit
approval:

- **Closes (DROP):** each PR or GitHub issue to close, paired with its verbatim
  one-line close-reason comment (including `leaving-comments` attribution).
- **Standalone comments:** any Jira or other standalone comment with its target
  and verbatim Markdown (including attribution).
- **Local mutations:** commit/branch to rebase and target base (flagging any
  unpushed or diverged local `HEAD` commits so the user can choose which head to
  rebase); disposable worktree creation and removal (detached HEAD or temp
  branch, when the active worktree has uncommitted user edits); focused checks;
  and on DROP, cleanup targets by recorded handle.
- **Push (CONTINUE only):** exact command using step 1's recorded SHA:
  `git push --force-with-lease=<branch>:<remote-head-SHA> origin <branch>`.
- **T3 Code (DROP only, if available):** `unwatch_pull_request` (if watching)
  and `t3_thread_organize` with `settle` as separate trimmable items.
- **User actions / skipped (never executed by agent):** suggested Jira status
  transitions and any unverified or unreachable tickets.

## 3A. DROP — close, clean up, settle

1. **Close:**
   - Close each PR or GitHub issue via the platform integration and post its
     one-line close reason **exactly once** with attribution (via a
     close-with-comment option that posts your exact Markdown verbatim on
     success, or close then comment). If a close fails, skip its close-reason
     comment and record the failure.
   - Post any standalone Jira comments via Atlassian MCP.
2. **Clean up:**
   - Stop task-started resources (dev servers, watchers, tunnels, preview
     processes, temp databases/branches) strictly by recorded handle (task ID,
     PID after checking its command line, DB/branch name) — never by port,
     process name, or pattern.
   - Leave shared data, unhandled items, and user-owned dirty worktree files
     untouched and note them.
   - Call `unwatch_pull_request` if available.
3. **Settle and receipt:**
   - Call `t3_thread_organize` with `settle` (as your last tool call before the
     receipt) only if `settle` was approved, available, and **no** approved
     close, comment, cleanup, or unwatch failed. Suggested Jira transitions do
     not block settling.
   - Post a brief receipt: what closed or was cleaned up, comments posted or
     skipped (and why), failures or skipped items, and suggested Jira
     transitions.

## 3B. CONTINUE — modernize and ELI5

1. **Modernize:**
   - **Open PR:** rebase `<remote-head-SHA>` (or the head approved in step 2 if
     local `HEAD` had unpushed/diverged commits) onto the freshly fetched base,
     using the disposable worktree if the active worktree has uncommitted user
     edits. Verify intent with `git range-diff` and run the focused checks.
   - **Push:** push with the exact step 1 lease command (never bare
     `--force-with-lease` or a SHA re-resolved after another fetch) only after
     rebase, `git range-diff`, and checks pass and the implementation still
     fits. If rebase or `range-diff` reveals the implementation no longer fits,
     stop before pushing and note the smallest credible rewrite in the ELI5.
   - **Worktree cleanup:** remove a disposable worktree when done (or when
     reporting a conflicted one) only if its removal was approved.
   - **No PR yet:** rebase a clean local branch onto latest base; leave dirty
     edits untouched; do not push.
   - **Standalone comments:** post Jira comments via Atlassian MCP.
2. **ELI5:** Leave the thread unsettled and summarize in plain English,
   scannable in 15 seconds (no commit logs or diff play-by-play):
   - **What this is:** one sentence on the problem and why it still matters.
   - **Where it's at:** PR and issue/Jira links, what's built, rebase/rework and
     push status (including if push failed or was not approved, and whether
     local `HEAD` in the active worktree still points to pre-rebase commits),
     and live CI/build and review/approval state.
   - **What's left:** 1–3 bullets on actual blockers or remaining work,
     including suggested Jira status changes and any approved steps skipped
     after a failure.
   - **Next step:** one concrete action or single decision, recommendation
     first.
