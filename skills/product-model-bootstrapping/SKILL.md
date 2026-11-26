---
name: product-model-bootstrapping
description: Use when introducing the Product Model convention to an existing product and writing its first product/ directory (index.md, design.md, area modules, and starter capture harness) from the built product and its code, or when filling in thin areas.
user-invocable: true
---

# Bootstrapping the Product Model

This skill extends `product-model` and `product-form` with the procedure for creating a repository's first `product/` directory. Load `product-model` first. Bootstrapping records the product as currently built — truthfully, not completely and not redesigned.

## Read everything, write user

Gather facts in this order of trust:

1. The built product, driven on every device or layout the user uses. Open every screen, menu, and prompt. What you drove is what you know.
2. The code: keymaps, screens, state transitions, and areas you could not drive. Code is a source, never a vocabulary.
3. Existing design docs and specs. Where they disagree with the built product, write what the built product does and report the disagreement.
4. The owner's stated words about the user, day, and values.

Drive the product against fresh, private state so bootstrapping has no side effects on shared data or remote hosts. Mark any area that could only be read from code in the closing report.

## `product/index.md`

Write `user` from what the product shows and the owner's words. Write `day` in the owner's priority order; if the owner has not ordered it, list the observed reasons unordered and ask them to rank it in the report. Write the owner's `value`s with yes/no `test:` lines, keeping their meaning intact. Add an inferred value only when the built product unmistakably embodies it, place it after the owner's values, and flag it in the report. Write `non-goal`s only for things the product visibly refuses.

## Area modules and `design.md`

Split the product into user-facing areas (usually five to ten), one `product/<area>.md` file each. Write `bet`s, `journey`s, `concept`s, `screen`s, `flow`s, and `rule`s from observation, applying the qualification rules from `product-model`. Do not write ASCII `mock:` blocks or `reviewed:` lines.

When the product has unnamed UI elements (a status dot, a bottom button bar, a command strip), give each a plain name, use it consistently across modules, and list every invented name in the report.

Write a starter `product/design.md` with the observed semantic tokens (`color`, `type`, `space`, `time`) and shared `part`s, and set up a minimal scriptable capture harness in `product/design/` that renders key screens on every supported device size (see `product-form`).

Describe the product as built without `status:` lines. When the product contradicts itself or its docs, record what it currently does and list the contradiction as an open question in the report.

Before committing, search `product/*.md` for code vocabulary (crates, packages, types, internal flags, protocol names) and rewrite every hit in the user's observable terms.

## Parallel delegation

When delegating bootstrapping across agents, assign one area module per agent with the same brief, and keep `index.md`, `design.md`, journeys, and cross-module tokens with one coordinator who reconciles shared names and cross-area rules.

## Delivery

Add the adoption note from `product-model` to the repository's root `AGENTS.md` and commit `product/` on a branch for manual owner review (do not push or merge unless asked).

Report in this order:

- Modules created (one line each listing declaration kinds and names).
- Coverage (areas driven on each device vs read from code only vs skipped).
- Any added values and all invented names for the owner to approve or rename.
- Open questions (contradictions between built behavior, docs, and owner intent — one sentence each).
- Starter capture harness status (what can be captured/recorded now and what still needs fixtures).
