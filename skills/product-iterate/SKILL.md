---
name: product-iterate
description: "Multi-agent product improvement workflow split into two decoupled loops around product/: Loop 1 (Product Loop, human-guided top-down passes to make product/ itself great) and Loop 2 (Code Conformance Loop, autonomous root-cause clustering and model rewrites so code cleanly matches product/ with minimal human oversight)."
user-invocable: true
---

# Product Iterate

This skill coordinates multiple agents around `product/` while keeping human attention strictly on product decisions. Load `product-model`, `product-form`, and `product-review` first.

The core design: **separate product decisions from code conformance into two decoupled loops**, using `product/*.md` as the contract between them.

- **Loop 1 — Product Loop (human in the loop):** makes `product/` itself great (bets, screen shapes, flows, phone ergonomics, design language). Works top-down. Every edit to `product/` triggers manual owner review.
- **Loop 2 — Code Conformance Loop (autonomous, minimal human oversight):** makes the built app cleanly match `product/`. Never dispatches one agent per bug — clusters code bugs by root model and rewrites broken abstractions instead of adding narrow `if` band-aids.

## Loop 1: Product Loop (top-down)

Work through three zoom passes, settling higher levels before spending cycles polishing lower ones:

1. **Pass 1 — High-level spine (`high-level`, static):**
   - Fan out a small number of `product-review` agents (typically 2–5) over `product/` and the codebase — e.g., by core journey cluster or cross-cutting seam (navigation/keys, phone ergonomics). No need to boot the app or record videos.
   - Surface structural flaws, bad bets, awkward screen shapes, `not agreed` holes, and cross-area contradictions (`Kind: product`).
   - Present the synthesized `product` decisions to the owner (plain discussion or a lightweight local HTML review page showing existing captures + optional visual options) and settle the spine before zooming into Pass 2.
2. **Pass 2 — Flows and interactions (`flow`, live app):**
   - Fan out 1 `product-review` agent per `flow × device` (`laptop` and `phone` separately), ordered in waves by `runs:` (daily heavyweights first, rarer flows second).
   - Capture short videos of real interactions and edge cases. Escalate any flow finding that exposes a broken high-level shape back to `high-level`.
   - For `Kind: product` decisions, present a local HTML Visual Review Deck with current flow videos beside 2–3 HTML prototypes styled with `product/design.md` tokens.
3. **Pass 3 — Visual and craft polish (`polish`, live app):**
   - Fan out 1 `product-review` agent per `screen × device` across all declared states (`empty`, `loading`, `partial`, `error`, `full`).
   - Resolve remaining `Kind: product` gaps (such as `not agreed` state wording or token choices) visually; route concrete visual defects (`Kind: code`) to Loop 2.

After each owner decision pass:

- Update `product/*.md` for settled choices and record turned-down options under `rejected:` (pruning contradicted entries) so future agents do not re-propose them.
- Surface all `product/` diffs explicitly for manual owner review, and mark settled findings `decided` in `product/reviews/`.

## Loop 2: Code Conformance Loop (autonomous)

Runs against any subsystem where `product/` is already settled (hold subsystems whose Loop 1 product decision is still open to avoid throwaway rework).

### 1. Collect and cluster `Kind: code` findings by root model
Read open `Kind: code` findings from `product/reviews/*.md` (from static reviews, live flow reviews, or polish reviews). **Never dispatch one agent per bug.** Group findings that share an underlying subsystem, trait, or UI component into one root-cause cluster (for example: all surface-vs-card identity bugs together, all phone-bar composition bugs together, all overlay/focus key-leak bugs together).

### 2. Diagnose before coding (rewrite over band-aid)
Give each cluster to one builder agent in an isolated workspace/branch. Before editing code, the builder writes a short root-cause diagnosis:

- **Old model:** how the subsystem currently represents this concept.
- **Why these bugs happen together:** the broken assumption or dead legacy path causing the whole cluster.
- **Clean replacement model:** the simpler abstraction that eliminates the entire bug class (and dead code to delete).

Rule: if a proposed fix adds special-case `if` branches to work around a trait or struct's wrong assumption, fix or rewrite the trait or struct instead. Prefer deleting dead legacy paths and simplifying over surgical symptom patches.

### 3. Build, prove visually, and ship
Each cluster builder:

1. Implements the clean model fix and deletes dead legacy paths.
2. Runs unit/integration tests and captures **Before / After** screenshots or short videos through the project's capture harness on every affected device.
3. Updates findings to `fixed` in `product/reviews/` and reports: what old abstraction was deleted, which bug class is now impossible, net LOC delta, and visual proof paths.
4. Escalates back to Loop 1 **only** if implementing `product/` cleanly exposes a real contradiction or flaw in `product/` itself.

## Local HTML Visual Review Server (optional for Pass 1, standard for Pass 2/3)

When presenting a batch of findings or decisions to the owner, serve a lightweight local HTML review page (never committed to git) with:

- **Loop 1 Decisions view:** one card per `product` decision (or overview grid), showing current screenshots/videos from `product/design/`, crisp trade-offs, optional interactive HTML prototypes at laptop/phone widths, and keyboard controls (`1`/`2`/`3` pick, `x` keep, `c` short note) that persist directly to a local `decisions.json`.
- **Loop 2 Overview / Proof view:** the root-cause code clusters (with quick approve/hold toggles before implementation, or Before/After visual strips + any `product/` diffs after implementation) so the owner can skim in a minute and only intervene on exceptions.
