# Skills

This repo publishes skills in `skills/`. Each one is either authored from
scratch or derived from one or more base skills.

## Language

**Base skill**: A skill that a **derived skill** is adapted from. When a base
skill changes, we re-check whether the derived skill needs an update. _Avoid_:
source skill, parent skill

**Derived skill**: A skill in `skills/` adapted from one or more **base
skills**. _Avoid_: fork, copy

**Authored skill**: A skill in `skills/` written from scratch, with no **base
skill**. _Avoid_: original, native, own

**Reference skill**: A skill that another skill references by name. When you
install a skill that references another skill, you need to ensure that the
reference skill is installed, too.
