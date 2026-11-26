---
name: product-iterate
description: "Multi-agent product improvement workflow split into two decoupled loops around product/ across three review layers (Layer 1 Product, Layer 2 Code, Layer 3 Live): Loop 1 keeps human attention strictly on product decisions; Loop 2 autonomously clusters and rewrites code to conform via product-conform."
user-invocable: true
---

# Product Iterate

This skill coordinates multiple agents around `product/` while keeping human attention strictly on product decisions. Load `product-model`, `product-form`, and `product-review` first.

The core design: **separate product decisions from code conformance into two decoupled loops**, using `product/*.md` as the contract between them.

- **Loop 1 — Product Loop (human in the loop):** makes `product/` itself great (bets, journeys, edge cases, missing primitives, design language). Every edit to `product/` triggers manual owner review.
- **Loop 2 — Code Conformance Loop (autonomous, minimal human oversight):** makes the built app cleanly match `product/`. Never dispatches one agent per bug — clusters code bugs by root model and delegates each cluster to a builder running `product-conform` so broken abstractions get rewritten instead of patched with narrow `if` band-aids.

## Work through the three layers in order

1. **Layer 1 — Product Review (`product/` only, static, fast):**
   - Fan out parallel `product-review` agents over `product/*.md` — **1 per `journey`** (pushing on realistic variations, edge cases, and non-happy-path situations a heavy daily user hits) plus **1 whole-`product/` coherence pass** (including `rejected:` ripples). No GUI boot.
   - Present the synthesized `Kind: product` decisions to the owner (plain discussion or the local HTML review page) and settle `product/*.md` before investing in code rewrites or live captures.
2. **Layer 2 — Code Audit (`product/` ↔ `code`, static, fast):**
   - Fan out parallel `product-review` agents by subsystem (e.g. GUI crates vs host/protocols) to find forward divergences (`product/ → code`), zombies, undocumented live features, and structural model drift (`code → product/`).
   - Route `undocumented` features to Loop 1 ("document or cut?"); cluster all `Kind: code` bugs and zombies into Loop 2 conformance waves.
3. **Layer 3 — Live Review (running app, videos + screenshots):**
   - Once Layers 1 and 2 settle, fan out `product-review` agents per **`journey × device`** (ordered by `runs:`) — plus focused **`screen × device`** state passes where visual polish needs depth.
   - Capture short videos for journeys/transitions and screenshots for states/defects. Escalate any structural surprise to Loop 1; route runtime/visual defects (`Kind: code`) to Loop 2.

After each owner decision pass in Loop 1:

- Update `product/*.md` for settled choices and record turned-down options under `rejected:` (pruning contradicted entries) so future agents do not re-propose them.
- Surface all `product/` diffs explicitly for manual owner review, and mark settled findings `decided` in `product/reviews/`.

## Loop 2: Code Conformance Loop (autonomous)

Runs against any subsystem where `product/` is already settled (hold subsystems whose Loop 1 product decision is still open to avoid throwaway rework).

### 1. Collect and cluster `Kind: code` findings by root model
Read open `Kind: code` findings from `product/reviews/*.md` (from any layer). **Never dispatch one agent per bug.** Group findings that share an underlying subsystem, trait, or UI component into one root-cause cluster (for example: all surface-vs-card identity bugs together, all raw-place escape/focus bugs together, all zombie deletions + stale test fixes together).

### 2. Delegate each cluster via `product-conform`
Give each cluster to one builder agent in an isolated workspace/branch running the `product-conform` skill, passing only the cluster's finding data and relevant review file paths (so instructions live in `product-conform`, not ad-hoc prompts). The builder diagnoses the root model before coding, rewrites or simplifies the broken abstraction instead of adding narrow `if` patches, deletes dead legacy code, runs tests, captures **Before / After** screenshots or short videos when UI changes, and reports net simplification and any escalations back to Loop 1.

## Local HTML Review Server (optional for Layer 1/2, standard for Layer 3)

When presenting a batch of decisions or clusters to the owner, serve a lightweight local HTML review page (never committed to git) with:

- **Decisions view:** one card per `Kind: product` decision, showing relevant evidence/captures/videos, crisp options, optional HTML prototypes in `product/design.md` tokens, and keyboard controls (`j`/`k`, `1`/`2`/`3`, `x` defer, `c` note) that auto-save to a local `decisions.json`.
- **Conformance view:** the clustered Loop 2 work (with approve/hold toggles before execution, or Before/After visual strips + `product/` diffs afterward) so the owner can skim in a minute and only intervene on exceptions.
