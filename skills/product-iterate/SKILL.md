---
name: product-iterate
description: "Multi-agent product improvement workflow split into two decoupled loops around product/ across four review layers (Layer 0 Rethink, Layer 1 Product, Layer 2 Code, Layer 3 Live): Loop 1 keeps human attention strictly on product decisions; Loop 2 autonomously clusters and rewrites code to conform via product-conform."
user-invocable: true
---

# Product Iterate

This skill coordinates multiple agents around `product/` while keeping human attention strictly on product decisions. Load `product-model`, `product-form`, and `product-review` first.

The core design: **separate product decisions from code conformance into two decoupled loops**, using `product/*.md` as the contract between them. Rank both loops by `runs × cost` (high-frequency daily loops first; respect deferred or on-hold areas).

**Fear global complexity, never local grunt work.** Agent implementation effort is cheap when complexity stays local and well-contained; what is expensive is **global complexity** — extra concepts/exceptions in `product/` or cross-module architectural coupling in `code`. Never settle for a narrow product band-aid to save lines of code; prefer ambitious, self-contained implementations that simplify the global model.

- **Loop 1 — Product Loop (human in the loop):** makes `product/` itself great (bets, journeys, edge cases, missing primitives, design language). Every edit to `product/` triggers manual owner review.
- **Loop 2 — Code Conformance Loop (autonomous, minimal human oversight):** makes the built app cleanly match `product/`. Never dispatches one agent per bug — clusters code bugs by root model and delegates each cluster to a builder running `product-conform` so broken abstractions get rewritten instead of patched with narrow `if` band-aids.

## Work through the layers (and loop back as needed)

0. **Layer 0 — Rethink (`index.md` vs all `bet`s, static, periodic):**
   - Run periodically (or whenever rules/exceptions start piling up) before deep polish: ask 1–2 strong reviewers holding ONLY `product/index.md` fixed to challenge the core `bet`s and screen shapes and propose 2–4 radical simplifications. Settle any paradigm shift with the owner first, because a bet change invalidates everything below it.
1. **Layer 1 — Product Review (`product/` only, static, fast):**
   - Fan out parallel `product-review` agents over `product/*.md` across its four distinct lenses (no GUI boot):
     1. **Journey walkthroughs** (1 per `journey` — transitions, failure modes, offline/retry seams).
     2. **Coherence audit** (whole `product/` — contradictions, key collisions, `rejected:` ripples).
     3. **Missing journeys audit** (`index.md` vs existing `## journey`s — unowned recurring loops and the traps inside them).
     4. **User-intent variations** (1 per major `## day` slice — 95th–99th percentile slight twists a heavy daily user wants right inside a flow, hunting missing primitives and dead ends that happy-path walkthroughs glide past).
   - Deduplicate across reviewers and present **one compact batch** of `Kind: product` decisions to the owner (short text for 1–3 calls, local HTML review page for 4+ calls) before investing in code rewrites or live captures.
2. **Layer 2 — Code Audit (`product/` ↔ `code`, static, fast):**
   - Fan out parallel `product-review` agents by subsystem (e.g. GUI crates vs host/protocols) to find forward divergences (`product/ → code`), zombies, undocumented live features, and structural model drift (`code → product/`).
   - Route `undocumented` features and ambiguous deletions through Loop 1 first (*"Kill or Document?"*); cluster settled `Kind: code` bugs and confirmed zombies into Loop 2 conformance waves.
3. **Layer 3 — Live Review (running app, videos + screenshots):**
   - **Shared Heavy-Workday Fixture:** maintain one fast, realistic seeded fixture + mock external APIs + deterministic Capture Matrix (`Screen × Messy State` PNGs + short WebM flow videos + `manifest.json`) + live QA session launcher.
   - **Layer 3A — Live Runtime QA (autonomous, Loop 2):** run the Capture Matrix plus parallel adversarial exploratory QA agents (`journey × device`) hunting focus/scroll/key/flicker/latency bugs with video/screenshot repro → fix autonomously in Loop 2.
   - **Layer 3B — Screen Visual Craft & Upward Discovery:** has two modes calibrated by `decided:` —
     - *Before `decided:` on foundational screens/shell (Loop 1):* run lean full-viewport interactive HTML visual labs (`product-form`) starting with the primary daily screen + shared shell, lock them with `decided:`, then sweep the remaining screens.
     - *After `decided:` (Loop 2, low human load):* vision-capable agents inspect the real messy captures to autonomously fix visual craft & regressions (proven with Before/After real captures), while remaining free to escalate upward to Layer 1 or Layer 0 whenever visual friction exposes a deeper product-model flaw.

This is a concurrent loop, not a one-way waterfall — **layers are starting lenses, not walls**: run Loop 2 conformance waves in the background on already-settled subsystems while Loop 1 / Layer 3B settles the next wave's decisions, re-run fast static checks after large edits, and let Layer 3 real-pixel discoveries feed breakthroughs straight back up to Layers 0–1.

After each owner decision pass in Loop 1:

- Update `product/*.md` for settled choices, record owner-affirmed declarations with `decided: YYYY-MM-DD · …`, and record turned-down options under `rejected:` (pruning contradicted entries) so future agents do not churn settled calls or re-propose rejected ones.
- Surface all `product/` diffs explicitly for manual owner review (and update `product/reviews/` if maintaining persistent review files).

## Loop 2: Code Conformance Loop (autonomous)

Runs against any subsystem where `product/` is already settled (hold subsystems whose Loop 1 product decision is still open to avoid throwaway rework).

### 1. Cluster `Kind: code` findings by root model
Read open `Kind: code` findings from `product/reviews/*.md` (from any layer). **Never dispatch one agent per bug.** Group findings that share an underlying subsystem, trait, or UI component into one root-cause cluster — optimize clusters for clean architectural ownership, not avoiding rebases.

### 2. Delegate each cluster via `product-conform`
Give each cluster to one builder agent in an isolated workspace/branch running `product-conform`, passing only the cluster's finding data and relevant review file paths (so instructions live in `product-conform`, not ad-hoc prompts). The builder diagnoses the root model before coding, rewrites or simplifies the broken abstraction instead of adding narrow `if` patches, deletes dead legacy code, runs tests, captures **Before / After** screenshots or short videos when UI changes, and reports net simplification and any escalations back to Loop 1.

### 3. Integrate and verify waves
As cluster branches finish, integrate them sequentially onto the main branch — delegating heavy rebase, conflict resolution, and full test/build/lint verification to an integrator helper to keep coordinator context clean. Update resolved findings' `Status:` in `product/reviews/` and remove stale `status:` lines in `product/*.md`, surfacing any `product/` diffs for manual owner review.

## Local HTML Review Server (for 4+ decisions or visual Layer 3 passes)

When presenting a batch of decisions or clusters to the owner, serve a lightweight local HTML review page (never committed to git) with:

- **Decisions view:** one card per `Kind: product` decision written in plain, human prose — a concrete "what happens today" moment, crisp options, and honest trade-offs (never dense spec-citation walls or robotic `(1)/(2)` jargon), with optional captures/videos or HTML prototypes in `product/design.md` tokens, and keyboard controls (`j`/`k`, `1`/`2`/`3`, `x` skip, `c` note) that auto-save to a local `decisions.json`.
- **Conformance view:** the clustered Loop 2 work (with approve/hold toggles before execution, or Before/After visual strips + `product/` diffs afterward) so the owner can skim in a minute and only intervene on exceptions.
