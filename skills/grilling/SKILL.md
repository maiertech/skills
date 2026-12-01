---
name: grilling
description:
  Grill the user relentlessly about a plan, decision, or idea, one question at a
  time. Use when the user wants to stress-test their thinking, or uses any
  'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this
as a **design tree**: every decision branches into the decisions that hang off
it.

Work the tree **one question at a time**. The **frontier** is every decision
whose prerequisites are already settled: the questions you can ask _now_ without
guessing at answers you haven't heard yet. Pick one frontier question and ask it
alone. Give your recommended answer, then wait for the user's answer. Never put
more than one question in a message, even when several are settled.

Pick the frontier question whose answer would reshape the most of the tree. Ask
decisions that change the shape of the tree (what exists, what it is called,
what depends on what) before details (defaults, edge cases, wording). Leave the
rest of the frontier for later turns.

Format each question like so, numbering them Q1, Q2, and so on in the order you
ask them across the session:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each answer reshapes the tree: settled decisions push the frontier outward and
unblock questions that depended on them. Recompute the frontier from the answer
and pick the next question.

Finding _facts_ is your job, never the user's. When a frontier question needs a
fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a
fresh context window to find it; don't ask the user for anything you could look
up yourself. Don't block on it: while the sub-agent runs, only the questions
downstream of its result wait, so ask the next settled question that doesn't
depend on it. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree
visited, nothing left silently assumed. Do not act on it until the user confirms
you have reached a shared understanding.
