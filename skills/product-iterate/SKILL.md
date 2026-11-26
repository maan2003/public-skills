---
name: product-iterate
description: "Multi-agent product improvement loop optimized for unlimited agents and scarce human time: works top-down (high-level spine -> flows -> polish), fans out tightly scoped product-review agents, auto-fixes obvious issues with visual proof, and batches owner decisions into a local HTML Visual Review Deck with videos, HTML prototypes, and product/ diffs."
user-invocable: true
---

# Product Iterate

This skill coordinates multiple agents to audit, redesign, and fix a product while keeping human review time to a few minutes per batch. Load `product-model`, `product-form`, and `product-review` first.

The core constraint: **agent work is cheap and parallel; owner attention is scarce and visual.** Agents do all exploration, capture, auto-fixing, and prototyping asynchronously, then present the owner with visual comparisons instead of prose.

## Work top-down in three passes

Always settle higher zoom levels before spending agent cycles polishing lower ones:

1. **Pass 1 — High-level spine (`high-level`, static):**
   - Scope: fan out a small number of `product-review` agents over `product/` and the codebase (for example, 1 per core journey/cluster or cross-cutting seam — keep the count manageable, such as 2–5 agents). No need to boot the app or record videos.
   - Goal: surface structural flaws, bad bets, awkward screen shapes, weird implementations, and cross-area contradictions.
   - Gate: talk through the synthesized `decide` items directly with the owner (plain discussion is enough; add optional HTML prototypes only where a visual makes a shape trade-off clearer) and settle the high-level direction before zooming into Pass 2.
2. **Pass 2 — Flows and interactions (`flow`):**
   - Scope: fan out 1 `product-review` agent per `flow × device` (`laptop` and `phone` separately), grouped in waves by `runs:` (Wave 1: daily heavyweights such as `>= 10/day`; Wave 2: rarer flows).
   - Goal: eliminate extra steps, bad chords, broken modes, phone thumb friction, and edge/error failures, backed by short recorded videos.
   - Escalation: if a flow review exposes a broken high-level shape, tag it `high-level` and bubble it up instead of hacking around it.
3. **Pass 3 — Visual and craft polish (`polish`):**
   - Scope: fan out 1 `product-review` agent per `screen × device` across all declared states (`empty`, `loading`, `partial`, `error`, `full`).
   - Goal: fix clipping, overlaps, wrapping, token drift, unagreed states, and stale copy.

## The loop within each pass

### 1. Fan out scoped reviews
Spawn parallel `product-review` agents — one per bounded unit — so no agent has too much on its plate. Each writes its living report to `product/reviews/<YYYY-MM-DD>-<scope>.md` with reproducible screenshots and short videos.

### 2. Synthesize and split work
One coordinator reads the wave's `product/reviews/*.md` files, merges duplicate findings across areas, ranks by `runs × cost`, and separates the work into two tracks:

- **`fix` track (clear bugs, visual glitches, spec drift, obvious value violations):** dispatch parallel implementation agents in isolated workspaces/branches grouped by area to avoid merge conflicts. Each builder fixes the code, updates `product/*.md` if behavior changed, runs tests, records **Before / After** screenshots or short videos, and updates the finding's status in `product/reviews/`.
- **`decide` track (shape calls, trade-offs, unagreed states, `index.md` proposals):** cap each owner batch at ~8–15 highest-impact items. For Pass 1 (`high-level`), a concise written discussion of the trade-offs is usually enough (add HTML prototypes only when a visual clarifies a shape call). For Pass 2/3 (`flow` and `polish`), build **2–3 sharply contrasted HTML prototypes** styled with `product/design.md` tokens (renderable at both laptop and phone widths), draft any `product/*.md` diff, and pair them with the **current-build video or screenshots** in a local HTML Visual Review Deck.

### 3. Build the local HTML Visual Review Deck
Generate a single self-contained local HTML page (stored outside git or in a temporary review output directory, opened in the owner's browser) with two views:

- **Decisions view (`decide` cards, one at a time):**
  - Header: 1-line problem statement, zoom level, affected flow(s), and `runs:` weight.
  - Left: **current built product** — looping short `<video>` or stepped PNGs with laptop/phone toggle.
  - Right: **Option A / Option B (/ Option C)** — live embedded **HTML prototypes** (interactive where flow matters, laptop/phone toggle), plus 2 lines per option: what changes and what it costs.
  - Expandable preview of any drafted `product/*.md` diff.
  - Fast keyboard controls (`1` / `2` / `3` pick option, `x` keep current, `s` skip, `c` optional 1-line note), exporting `decisions.json` with one click or key.
- **Fixes & `product/` Review view (fast visual + spec sign-off):**
  - Compact **Before / After** screenshot or video pairs for every `fix` landed by agents, plus the exact `product/*.md` diff for every file agents edited under `product/` (honoring the rule that all `product/` edits receive manual owner review).
  - Quick approve / flag controls so the owner can skim 20 fixes in a minute and only stop on exceptions.

### 4. Land rulings and verify
Read the owner's `decisions.json`:

1. Update `product/*.md` for approved options and record turned-down options under `rejected:` (pruning contradicted entries) so future agents do not re-propose them.
2. Implement approved `decide` items in parallel isolated workspaces/branches.
3. Re-run the capture harness on laptop and phone to verify every change visually (recording updated screenshots/videos), run the project's test suite, and mark findings `fixed` or `decided` in `product/reviews/`.
4. Present final PRs/branches with the updated `product/` diffs clearly called out for manual merge.
