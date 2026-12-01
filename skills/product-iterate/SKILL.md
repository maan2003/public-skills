---
name: product-iterate
description: "Multi-agent product improvement workflow split into two decoupled loops around product/ using five review lenses (Rethink, Model, Code, Live QA, Craft): Loop 1 keeps human attention strictly on product decisions; Loop 2 autonomously clusters and rewrites code to conform via product-conform."
user-invocable: true
---

# Product Iterate

This skill coordinates multiple agents around `product/` while keeping human attention strictly on product decisions. Load `product-model`, `product-form`, and `product-review` first.

The core design: **separate product decisions from code conformance into two decoupled loops**, using `product/*.md` as the contract between them. Rank both loops by `runs × cost` (high-frequency daily loops first; respect deferred or on-hold areas).

**Fear global complexity, never local grunt work.** Agent implementation effort is cheap when complexity stays local and well-contained; what is expensive is **global complexity** — extra concepts/exceptions in `product/` or cross-module architectural coupling in `code`. Never settle for a narrow product band-aid to save lines of code; prefer ambitious, self-contained implementations that simplify the global model.

- **Loop 1 — Product Loop (human in the loop):** makes `product/` itself great (essence, bets, journeys, edge cases, missing primitives, design language). Every edit to `product/` triggers manual owner review.
- **Loop 2 — Code Conformance Loop (autonomous, minimal human oversight):** makes the built app cleanly match `product/`. Never dispatches one agent per bug — clusters code bugs by root model and delegates each cluster to a builder running `product-conform` so broken abstractions get rewritten instead of patched with narrow `if` band-aids.

## Five lenses (concurrent, static before live)

Run fast static lenses before booting the app, and treat all five lenses as a concurrent system rather than a rigid one-way waterfall:

- **Rethink (structural & paradigm shifts, static):** run **per major `## day` slice** (plus cross-product when bets collide) so secondary daily jobs are never starved by the primary one. Keeping the product's essence intact, challenge core bets, missing loops, and screen shapes — even proposing explicit edits to `product/index.md` when a rule there boxes out a cleaner workflow. **Also consult `Rethink` equally when fixing issues found by `Model` or `Craft`** instead of bolting local patches onto a weak concept.
- **Model (static `product/` review):** fan out parallel `product-review` agents primarily by **`## day`** slice (walking every journey in that `day`, gaps between journeys, failure/offline/retry/safety seams, and 95th–99th percentile user-intent variations) plus one whole-product coherence pass (`rejected:` ripples, key collisions). Deduplicate findings and present **one compact batch** of `Kind: product` decisions to the owner — placing **local fixes and deeper `Rethink` alternatives side-by-side** whenever a finding wants new fields, modes, or exception rules (short text for 1–3 calls, local HTML review page for 4+ calls).
- **Code (static `product/` ↔ `code` audit):** fan out parallel `product-review` agents by **`## day`** slice end-to-end across UI, backend, protocols, and storage (or by subsystem when targeted) with messy real-world inputs to find spec divergences (`product/ → code`), **silent code defaults & product gaps (`code → product/`)** where code lazily filled an unspecified blank (raw prompts as titles, raw debug errors, bad tie-breaks, missing automation), undocumented features, zombies, fighting abstractions, and real-world scale/failure/security traps. Route `Kind: product` gaps and undocumented features through Loop 1 first; cluster settled `Kind: code` bugs and confirmed zombies into Loop 2 conformance waves.
- **Live QA (running app, autonomous Loop 2):** maintain one shared Heavy-Workday Fixture + mock external APIs + deterministic Capture Matrix (`Screen × Messy State` PNGs + short WebM flow videos + `manifest.json`) + live QA launcher. Run the Capture Matrix plus parallel adversarial exploratory QA agents (`journey × device`) hunting focus/scroll/key/flicker/reconnect/latency bugs with video/screenshot repro → fix autonomously in Loop 2.
- **Craft (screens, real pixels & visual feel):** calibrated by `decided:` —
  - *Before `decided:` on foundational screens/shell and every `## screen` (Loop 1):* run lean full-viewport interactive HTML visual labs (`product-form`), lock choices with `decided:`, then sweep the remaining screens.
  - *After building (3-second gut check + real-capture Before/After):* inspect every fresh real capture side-by-side against the baseline for glare, layer depth, typography weight, alignment, density, and workflow smell. Fix clear craft regressions autonomously (`Kind: code`), use a fast live HTML pixel tuner when multiple visual tensions need owner eyes, and pull `Rethink` straight in whenever a real screen feels clunky.

Run Loop 2 conformance waves in the background on already-settled subsystems while Loop 1 settles the next wave's decisions, re-run fast static checks after large edits, and let real-pixel `Craft` discoveries trigger `Rethink` directly whenever they expose a deeper flaw.

After each owner decision pass in Loop 1:

- Update `product/*.md` for settled choices, record owner-affirmed declarations with `decided: YYYY-MM-DD · …`, record acknowledged un-designed future work under `todo:`, and record turned-down options under `rejected:` (pruning contradicted entries) so future agents do not churn settled calls or re-propose rejected ones.
- Surface all `product/` diffs explicitly for manual owner review (and update `product/reviews/` if maintaining persistent review files).

## Loop 2: Code Conformance Loop (autonomous)

Runs against any subsystem where `product/` is already settled (hold subsystems whose Loop 1 product decision is still open to avoid throwaway rework).

### 1. Cluster `Kind: code` findings by root model
Read open `Kind: code` findings from `product/reviews/*.md` (from any lens). **Never dispatch one agent per bug.** Group findings that share an underlying subsystem, trait, or UI component into one root-cause cluster — optimize clusters for clean architectural ownership, not avoiding rebases.

### 2. Delegate each cluster via `product-conform`
Give each cluster to one builder agent in an isolated workspace/branch running `product-conform`, passing only the cluster's finding data and relevant review file paths (so instructions live in `product-conform`, not ad-hoc prompts). The builder diagnoses the root model before coding, rewrites or simplifies the broken abstraction instead of adding narrow `if` patches, deletes dead legacy code, runs tests, captures **Before / After** screenshots or short videos when UI changes, and reports net simplification and any questions back to Loop 1.

### 3. Integrate and verify waves
As cluster branches finish, integrate them sequentially onto the main branch — delegating heavy rebase, conflict resolution, and full test/build/lint verification to an integrator helper to keep coordinator context clean. Update resolved findings' `Status:` in `product/reviews/` and remove stale `status:` lines in `product/*.md`, surfacing any `product/` diffs for manual owner review.

## Local HTML Review Server (for 4+ decisions or visual `Craft` passes)

When presenting a batch of decisions, real captures, or visual tuning to the owner, serve a lightweight local HTML review page (never committed to git) with:

- **Decisions view:** one card per `Kind: product` decision written in plain, human prose — a concrete "what happens today" moment, crisp options (including deeper `Rethink` options beside local fixes when relevant), and honest trade-offs, with optional captures/videos or HTML prototypes in `product/design.md` tokens, and keyboard controls (`j`/`k`, `1`/`2`/`3`, `x` skip, `c` note) that auto-save to a local `decisions.json`.
- **Visual / Conformance view:** full-viewport interactive HTML labs, live pixel tuners, or real-capture Before/After galleries (side-by-side + single-key flip + playable flow videos) so the owner inspects real pixels in a minute and only intervenes on exceptions.
