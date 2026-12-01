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
Replaces Matt Pocock's `code-review` skill. Normally used in combination with
the `implement` skill, which calls `code-review` after it commits, and the
`implement-spec` skill, which calls `code-review` on the integration branch once
all tickets are complete.

```sh
npx skills add maiertech/skills --skill code-review
```

### grilling

Interviews you about a plan, decision, or idea one question at a time, each with
a recommended answer, until you reach a shared understanding. Replaces Matt
Pocock's `grilling` skill. Use it in the context of Matt Pocock's skills, such
as `grill-with-docs` and `grill-me`, which call `grilling` by name. Install it
under the same name so those skills pick up this version.

```sh
npx skills add maiertech/skills --skill grilling
```

## Attribution

Some of my skills are derived from skills installed into `.agents/skills/`. The
skills are installed locally for reference.

`code-review` adapts two MIT-licensed sources. Its Standards and Spec axes come
from Matt Pocock's [code-review skill](https://github.com/mattpocock/skills).
Its Bugs axis comes from the built-in `/review` command in
[OpenCode](https://github.com/anomalyco/opencode).

`grilling` is derived from Matt Pocock's
[grilling skill](https://github.com/mattpocock/skills), changed to ask one
question at a time instead of a round of questions.
