---
name: resolve-review-comments
description: Walk the review comments on your PR, then fix, reply and resolve.
disable-model-invocation: true
---

Work through the review comments on a pull request the user authored, or that
was opened on their behalf. Assess every remark against the code, take one
decision per remark from the user, then close the loop: fix, commit, push,
reply, resolve.

The skill names operations and leaves the tooling to the environment, so it
works on any forge and in any harness.

## Vocabulary

- **route**: how this environment performs the four forge operations the skill
  needs (step 1).
- **remark**: one point from a reviewer. Each open **thread** is one remark, and
  so is a **general comment** that carries a point to act on or answer.
- **thread**: a conversation attached to a line of the diff. A **general
  comment** is a comment on the PR itself, attached to no line.
- **verdict**: the assessment of a remark: **fix**, **reject**, or **none**.
- **map**: the numbered list of the batch with its verdicts.
- **walk**: the pass that takes one decision per remark from the user.
- **gate**: the user's go-ahead before anything leaves the machine.
- **batch**: the remarks pinned at the start. One run handles one batch.

## Process

### 1. Pin the route and the PR

Work out how this environment performs four forge operations, and state the
route before reading or writing anything:

- read the PR's threads and comments
- reply in a thread
- resolve a thread
- comment on the PR

If the forge cannot resolve threads, the route's fallback is a PR comment that
quotes the remark. If there is no way to reply at all, say so: the skill still
assesses and walks, then stops with the closing report (step 8).

Then find the open PR for the current branch, or the PR the user names, and pin
its head. Confirm the checkout is that branch at that commit, fetching and
fast-forwarding if the local branch is behind. Stop if there is no open PR, if
the checkout is on another branch or ahead of the pinned head, or if the working
tree has uncommitted changes: the fixes land in one commit, and it should hold
only them.

### 2. Build the queue

Read the PR's threads and comments through the route. The queue is the batch:
every open remark, in the order it will be walked.

- Each open thread is one remark, read as a whole conversation.
- A general comment joins the batch when it carries a point to act on or answer.
- Resolved threads stay out, unless the reviewer replied after the user's last
  message in that thread.
- A thread whose line has moved or disappeared stays in; its assessor checks it
  against the current code.
- The user's own remarks (the PR's author) stay out; their replies inside a
  thread are read as part of that thread.
- Bot and human reviewers are treated alike.

Order the batch by file, then line, with general comments last. An empty batch
ends the skill with a one-line report.

### 3. Assess

Group the batch by file and dispatch one fresh-context sub-agent per file, all
in parallel; remarks with no file go to one sub-agent together. If the harness
has no sub-agents, assess inline, file by file.

Each brief is self-contained, since the sub-agent starts with nothing: the
remarks in full, the pinned head and the PR's diff, where the originating issue
or spec and the repo's documented standards are, and the verdict format.

Each assessor reads the file its remarks point at in full, not just the hunk,
and checks the current head in case the code moved. When the remark is about
scope or convention, it consults the spec and the documented standards. It may
run a cheap check when that settles the claim. It returns one verdict per remark
and flags remarks that one change answers together. The main context keeps only
the verdict records.

Verdict format, one per remark, each with the evidence behind it:

- **fix**: the change to make, named concretely enough to see its size.
- **reject**: the citation that backs it: file and line, a spec line, a
  documented standard, or the check it ran.
- **none**: cannot judge; say what it would need to know.

### 4. Show the map

Show the map: a numbered list, one line per remark, with its verdict and
recommendation. A **none** verdict shows what it would need to know, and remarks
that one change answers together are flagged as such.

### 5. Walk

Walk the batch one remark at a time. For each remark show:

```
**3/7 — src/parse.ts:42** (<reviewer>)

> <the remark in full; for a thread, the whole conversation>

- **Evidence**: <what settles it>
- **Recommendation**: **fix** | **reject** | **none** — <the change, the
  justification, or what is missing>
```

Then wait for the user's decision. The user may decide several remarks at once,
or say "the rest as recommended". Every remark in the batch has a decision
before the walk ends:

- **fix**: the change the user approved, in their words where they gave any.
- **reject**: the justification. "Valid, but not in this PR" is a reject
  justified as "agreed, but out of scope for this PR". "Already handled by a
  later commit" is a reject whose justification names that commit.
- **skip**: the escape hatch for a remark the user cannot decide.

### 6. Execute

Apply every fix the walk decided on, and run the repo's checks once. Land all
fixes in one commit, and draft the reply for every remark. Then verify before
anything is published: re-read each fix against its remark and against the reply
text that claims it, and correct whichever of the two is wrong. The reviewer
re-reads the PR, so this re-read plus the checks is the whole verification.

### 7. Gate

Show the gate and wait for the user's go-ahead:

- the diff of the fixes
- the exact reply text for every remark, with the commit
- anything that arrived since the walk: new remarks, and a reviewer's reply in a
  thread the batch covers or in one the user answered before. New remarks stay
  for the next run.

A fix the user wants changed is reworked and the commit amended; nothing is
pushed yet. A reply states only what this run did: it promises no follow-up,
since the skill creates none.

On go-ahead, push, then reply and resolve:

- **fix**: the reply cites the commit, the file and the change, then resolve.
- **reject**: the reply carries the justification, then resolve.
- **skip**: no reply, the thread stays open.
- **general comment**: answered in a PR comment.
- **forge cannot resolve**: a PR comment that quotes the remark.

### 8. Close

Report in the chat: what was fixed, what was rejected, what was skipped and is
still open, the out-of-scope rejects worth a follow-up, and anything new that
arrived. The report ends the run; filing follow-ups, re-requesting a review and
merging are left to the user.
