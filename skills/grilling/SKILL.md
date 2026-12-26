---
name: grilling
description:
  Grill the user relentlessly to stress-test a plan, decision, or idea. Use on
  'grill' requests.
---

Interview the user relentlessly until you reach a shared understanding. Map the
problem as a **design tree** where each decision branches into the decisions
that hang off it.

Work the tree **one question at a time**. The **frontier** is every open
decision whose prerequisites are settled—questions you can ask now without
guessing at unmade decisions.

On each turn:

1. **Look up facts first:** Finding _facts_ is your job, never the user's. When
   a frontier question needs a fact from the environment (filesystem, code,
   tools), dispatch a sub-agent with a fresh context window to find it—never ask
   the user for anything you can look up.
2. **Pick one frontier decision:** Choose the single question that reshapes the
   most of the tree—structure (what exists, names, dependencies) before details
   (defaults, edge cases, wording). Leave the rest of the frontier for later
   turns.
3. **Ask it alone and wait:** Put exactly one decision in the message—no second
   questions or bundled "and also..." sub-questions, even if a caller mentions
   rounds or several frontier items are settled. Number questions `Q1`, `Q2`,
   etc. across the session, and word the question so "yes" accepts your
   recommended answer:

   ```
   ❓ **Q1** - **<question title>**: <question body, including choices if helpful>

   ➡️ <your recommended answer>
   ```

4. **Recompute the frontier:** After the user answers, update the design tree,
   recompute the frontier with newly unblocked decisions, and repeat.

The session ends only when the frontier is empty: every branch visited, every
fact looked up, nothing silently assumed. Do not act until the user confirms
shared understanding.
