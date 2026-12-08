# Skills

This repo publishes skills in `skills/`. Each one is either authored from scratch or derived from a reference skill.

## Language

**Reference skill**:
A third-party skill that `skills update` keeps in `.agents/skills/`. We read it and build on it, but don't publish it.
_Avoid_: upstream, original, vendored

**Derived skill**:
A skill in `skills/` adapted from a reference skill.
_Avoid_: fork, copy

**Authored skill**:
A skill in `skills/` written from scratch, with no reference skill.
_Avoid_: original, native, own
