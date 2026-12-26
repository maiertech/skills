---
name: leaving-comments
description:
  Format and post agent-authored comments on GitHub pull requests or issues,
  Bitbucket pull requests, and Jira issues.
---

# Leaving Comments

## Scope

- **Apply to:** GitHub and Bitbucket PR comments (top-level, inline review,
  replies, and explanations before resolving or dismissing feedback), GitHub
  issue comments, and Jira issue comments.
- **Skip:** PR or issue descriptions, commit messages, Jira field values, and
  text the user explicitly asked to post verbatim without attribution.

## Attribution

Prefix every in-scope comment with this single plain Markdown blockquote line,
followed by a blank line and the reply outside the blockquote:

```md
> 🤖 **<model> responding on behalf of <user>**

Actual comment starts here.
```

- **Format:** Use only that single blockquote line starting with `🤖`. Never add
  `[!NOTE]` or other callout tags, horizontal rules, Setext underlines,
  headings, signature footers, or a second attribution.
- **Model and user:** Use the human-readable model name reported by the harness,
  runtime info, or model catalog, and the user's name or account handle (forge
  login or Jira display name). Treat harness-reported model names as public by
  default—do not omit or replace a known name because it is unfamiliar or past
  your training cutoff. Fall back to the harness name alone only when no model
  name is exposed; never guess or substitute another model.

## Style

Write the comment body directly:

- Lead with the conclusion.
- Cite the relevant code, behavior, check, or reproduction.
- Stay concise; omit filler, canned thanks, and status narration.
- Distinguish verified facts from judgment.

## Posting

1. **Check for secrets:** Inspect the full comment, including quoted text and
   attachments, for secrets or private details.
2. **Preview Markdown:** Verify quoting and blank lines match the format above.
3. **Post via integration:** Use forge tools, MCP servers, or CLIs for GitHub
   and Bitbucket, and Atlassian MCP for Jira (using its Markdown body/format
   option when offered).
4. **Verify:** Confirm the integration accepted the comment and capture its URL
   when returned. On Jira, confirm the blockquote rendered rather than literal
   `>`; if it rendered as raw Markdown, report it to the user before posting any
   replacement so you never create duplicates.
5. **Resolve threads last:** Resolve a review thread only after its reply posts
   successfully.
