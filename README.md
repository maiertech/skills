# maiertech/skills

A collection of AI coding skills.

## Installation

Select which skills to install:

```sh
npx skills add maiertech/skills
```

Or install individual skills by name as shown below.

The `skills` CLI installs into the AI agent you are running (Claude Code,
Cursor, Codex, Windsurf, and others — see the
[Skills.sh agent list](https://skills.sh/agent) for the full set).

## Skills

### code-review

Reviews a diff against a fixed point on three axes, each run by a parallel
sub-agent: Bugs (correctness, security, edge cases), Standards (the repo's
documented standards plus a smell baseline), and Spec (the originating issue).
Replaces Matt Pocock's `code-review` skill.

```sh
npx skills add maiertech/skills --skill code-review
```

### triage-ticket

Reviews a ticket (GitHub or Jira) against the readiness checklist and surfaces
open questions the author needs to answer before it can be implemented. Stops if
the ticket cannot be fetched — no paste fallback.

```sh
npx skills add maiertech/skills --skill triage-ticket
```

## Locally installed skills

Some of my skills are derived from skills installed into `.agents/skills/`. The
skills are installed locally for reference.

## Attribution

`code-review` adapts two MIT-licensed sources. Its Standards and Spec axes come
from Matt Pocock's [code-review skill](https://github.com/mattpocock/skills).
Its Bugs axis comes from the built-in `/review` command in
[OpenCode](https://github.com/anomalyco/opencode).
