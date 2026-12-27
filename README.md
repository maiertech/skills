# maiertech/skills

A collection of AI coding skills.

## Installation

Install interactively:

```sh
npx skills add maiertech/skills
```

Or install individual skills below. The `skills` CLI installs into your AI agent
(Claude Code, Cursor, Codex, OpenCode, and others — see the
[Skills.sh agent list](https://skills.sh/agent)).

## Skills

### catch-up

Checks live PR and issue state on an old GitHub or Bitbucket thread, then
proposes a confirmed plan to drop and clean up or rebase and summarize in a
15-second ELI5.

```sh
npx skills add maiertech/skills --skill catch-up leaving-comments
```

### code-review

Runs a five-axis parallel code review (Bugs, Security, Tests, Standards, Spec)
of git changes since a fixed point.

```sh
npx skills add maiertech/skills --skill code-review
```

### grilling

Interviews you relentlessly about a plan, decision, or idea, one question at a
time, until you reach a shared understanding.

```sh
npx skills add maiertech/skills --skill grilling
```

### leaving-comments

Formats agent-authored comments for GitHub, Bitbucket, and Jira with a plain
Markdown blockquote attribution, secrets check, and direct reply style.

```sh
npx skills add maiertech/skills --skill leaving-comments
```

### resolve-pr

Verifies PR review comments against the codebase, walks through Fix/Reject/Skip
verdicts one at a time, applies and checks fixes, and confirms before pushing
and replying.

```sh
npx skills add maiertech/skills --skill resolve-pr leaving-comments
```

### review-pr

Reviews someone else's GitHub or Bitbucket PR read-only with `code-review`,
prioritizes findings, walks through Comment/Skip decisions one at a time, and
confirms before posting comments.

```sh
npx skills add maiertech/skills --skill review-pr code-review leaving-comments
```

## Attribution

- `code-review` and `grilling` adapt MIT-licensed skills from
  [mattpocock/skills](https://github.com/mattpocock/skills) and the `/review`
  command from [OpenCode](https://github.com/anomalyco/opencode).
- `catch-up` and `leaving-comments` adapt MIT-licensed skills from
  [t3dotgg/tstack](https://github.com/t3dotgg/tstack).
