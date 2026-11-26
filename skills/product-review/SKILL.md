---
name: product-review
description: "Scoped product review organized into three layers — Layer 1 Product Review (static on product/), Layer 2 Code Audit (static product/ <-> code), and Layer 3 Live Review (running app with videos and screenshots) — writing living findings to product/reviews/<date>-<scope>.md. Load product-model and product-form first."
user-invocable: true
---

# Product Review

A review inspects one artifact layer at a time and writes living findings to `product/reviews/<YYYY-MM-DD>-<scope>.md`. Work through the layers in order so you never waste slow live-app cycles catching spec flaws or dead code.

## Three layers (one per artifact)

Every review picks **one layer** and **one bounded scope**:

### Layer 1 — Product Review (`product/` only, static, fast)
*Core question: "If I lived in this product — on normal days and messy 99th-percentile days — where does the model contradict itself, trap me, or leave a real goal impossible?"*

Do **not** boot the app. Pick one scope:
- **One `journey` (variations & edge cases):** walk the journey step by step, pushing on realistic variations at every step — different kinds of work, one-off exceptions to defaults, every mode/state, multi-item or multi-actor concurrency, mistakes/undo/interruptions, offline or second-device handoffs, and lingering consequences of `rejected:` choices.
- **Whole `product/` (coherence & messy workday):** trace `product/*.md` and `product/design.md` against each other (including every `rejected:` entry against other modules' `does:`, `rule:`, and `states:`, plus `not agreed` gaps) and walk a realistic, messy workday across `index.md`'s `day:` goals to surface cross-module contradictions and missing paths.

Only peek at code during Layer 1 when needed to tell whether a surprising behavior is a `product` spec flaw or a `code` bug.

### Layer 2 — Code Audit (`product/` ↔ `code`, static, fast)
*Core question: "Where does code fail `product/`, keep zombies, or use an internal structure that fights the model?"*

Do **not** boot the app. Scope to **one subsystem** (for example, GUI crates vs host/protocols) and check both directions:
- **Forward (`product/ → code`):** behaviors, keys, or rules in `product/` that code implements wrong or omits (`Kind: code`).
- **Reverse (`code → product/`):** screens, commands, keybindings, protocols, crates, or tables that serve nothing in `product/` — tagged **zombie** (leftover from retired designs → `Kind: code`, delete) vs **undocumented** (real live feature → `Kind: product`, document or cut) — plus places where internal code structure still reflects a retired mental model and fights `product/`.

### Layer 3 — Live Review (running app, videos + screenshots)
*Core question: "Driving this with real hands and eyes, what feels broken, clunky, or visually wrong?"*

Run **after** Layers 1 and 2 settle. Scope to **one `journey` × one device** (or **one `screen` × all declared states × one device** for focused visual polish):
- Launch disposable fixture state via the capture harness in `product/design/` and drive the built app as the user does (keyboard on laptop, thumb on phone).
- Record **short videos** for journeys, transitions, typing, and scrolling; capture **screenshots** for static states and visual defects. Inspect every capture yourself before reporting.
- Focus on what static reading can never catch: runtime bugs (focus loss, scroll jumps, broken hit targets, latency), hands-on flow cost (`value` `test:`s, key/tap friction, `escape`/`undo` mid-flow), and visual craft (`product-form`'s 8-point critique across all declared `states:`).

To cover a whole product, run parallel `product-review` agents — one per journey, subsystem, or `journey × device` — rather than expanding one agent's scope.

## Evaluation rules

- **Work from the user's goal backward, not just the doc forward:** verifying written bullets catches contradictions; trying messy real-world intents catches missing primitives and dead ends.
- **Targeted reference comparison (when judging shape or a core interaction):** compare against the best-in-class product for that specific job, noting whether an intentional `bet` justifies any extra cost. Flag borrowed-genre controls (e.g. modal buttons inside a keyboard-first editor).
- **Require concrete evidence:** every finding must cite something verified — exact `product/<file>.md:<line>` clauses (Layer 1), exact `file:line` code behavior (Layer 2), or observed video clip/screenshot paths (Layer 3). Drop speculative filler.

## Output: `product/reviews/<YYYY-MM-DD>-<scope>.md`

Write the review to a separate living Markdown file under `product/reviews/` (for example `product/reviews/2026-11-26-journey-idea.md`, `product/reviews/2026-11-26-audit-gui.md`, or `product/reviews/2026-11-26-live-clear-waits-laptop.md`). Update statuses in place as findings are resolved.

```markdown
# Review: <scope> (Layer <1|2|3>: <product|code|live>)

- **Date:** YYYY-MM-DD
- **Commit:** <short sha>
- **Device:** static | laptop | phone
- **Harness / captures:** <none, or paths to videos and screenshots>

## Summary
2–4 sentences: what works well, and the single worst problem found.

## Findings (ranked by `runs × cost`)

### 1. <short concrete title>
- **Kind:** product | code
- **Layer:** product | code | live
- **Status:** open | fixed | decided | wontfix
- **Where:** `<module>.<Journey, Flow, or Screen>`
- **Evidence:** `<product/ clause>`, `<file:line>`, or `<video/screenshot path>` + exact behavior
- **Cost:** what the user pays per visit × `runs:` (and which `value`, `bet`, `token`, or `rule` it violates)
- **Direction:** concrete root-cause fix (for `code`), or 2–3 crisp options worth deciding (for `product`)
```

Tag every finding by **Kind** so product judgment and engineering fixes stay separate:

- `product`: something in `product/` itself is wrong, missing (`not agreed`), contradictory, or traps the user — belongs to the **Product Loop** (owner decision).
- `code`: `product/` already defines the right behavior, and the implementation is broken, zombie, or weirdly modeled — belongs to the **Code Conformance Loop** (autonomous engineering fix).

Do not modify product code during a review. Update `product/*.md` during a review only if explicitly asked; otherwise leave edits to the decision/implementation pass.
