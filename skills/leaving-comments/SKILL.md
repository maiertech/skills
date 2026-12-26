---
name: leaving-comments
description:
  Format agent-authored comments with cross-platform plain-blockquote
  attribution and concise reply rules. Use when leaving comments on GitHub pull
  requests or issues, Bitbucket pull requests, or Jira issues.
---

# Leaving Comments

Prefix every agent-authored comment left on the user's behalf with this plain
Markdown blockquote, which renders on GitHub, Bitbucket, and Jira without
platform-specific callout syntax:

```md
> 🤖 **<model> responding on behalf of <user>**

Actual comment starts here.
```

Use the human-readable name of the model that wrote the comment, as reported by
the harness, runtime info, or model catalog, and the user's name or account
handle (forge login or Jira display name). Treat models reported by the harness
as public by default; do not omit or replace a known model name because it is
newer than your training cutoff or unfamiliar.

Use the harness name alone only when the harness does not expose a model name.
Do not guess or substitute another model's name.

Before posting, check the entire comment, including quoted text and attachments,
for secrets and private details.

Keep the attribution inside the blockquote and the actual reply outside it. The
context line must start with the robot emoji. Do not add a `[!NOTE]` or other
callout tag, a horizontal rule, a Setext underline, a heading, a signature
footer, or a second attribution.

Apply this format to top-level PR comments, inline review comments, replies to
bots or reviewers, and written explanations used before resolving or dismissing
feedback on GitHub or Bitbucket PRs, to issue comments on GitHub, and to Jira
issue comments. Do not add it to PR or issue descriptions, commit messages, Jira
field values, or text the user explicitly asked to post verbatim without
attribution.

Write the comment itself in a direct style:

- Lead with the conclusion.
- Cite the relevant code, behavior, check, or reproduction.
- Keep it concise and avoid filler, canned thanks, or status narration.
- Distinguish verified facts from judgment.

Preview the final Markdown before posting so quoting and blank lines render as
shown. Post via the platform's integration (forge tools, MCP servers, or CLIs
for GitHub and Bitbucket; Atlassian MCP for Jira — pass Markdown using its
Markdown body/format option when the tool offers one). After posting, verify
that the integration confirms the comment was posted and capture its URL when
one is returned; on Jira, confirm the blockquote rendered rather than literal
`>` characters, and report raw-Markdown rendering to the user before posting any
replacement so you never post duplicates. Resolve a review thread only after its
response was posted successfully.
