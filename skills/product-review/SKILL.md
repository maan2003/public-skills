---
name: product-review
description: "Scoped product review across five plain lenses — Rethink (structural & paradigm shifts), Model (static product/ journeys, seams & variations), Code (static product/ <-> code audit), Live QA (running app runtime & interaction), and Craft (screens, real pixels & visual feel) — writing living findings to product/reviews/<date>-<scope>.md. Load product-model and product-form first."
user-invocable: true
---

# Product Review

A review inspects one bounded scope through one lens and writes living findings to `product/reviews/<YYYY-MM-DD>-<scope>.md`. Run static lenses (`Rethink`, `Model`, `Code`) before slow live passes (`Live QA`, `Craft`) so you do not spend live-app cycles polishing broken metaphors, spec flaws, or dead code.

## Five lenses

Every review picks **one lens** and **one bounded scope**. **Lenses are starting angles, not walls:** a lens sets where a reviewer looks first, never what they are allowed to notice. Most importantly, **finding an issue and choosing the depth of its fix are separate**: whenever `Model`, `Craft`, or `Live QA` finds friction — especially a fix that wants extra chrome, another mode, or another exception rule — consult `Rethink` as an equal partner alongside the local fix instead of defaulting to a patch.

### Rethink (structural & paradigm shifts, static)
*Core question: "Keeping the essence of the product intact, where are we fighting our own metaphor — what 2–4 radical inversions or concept deletions would collapse whole piles of rules and make the product dramatically simpler?"*

Do **not** boot the app or polish small edge cases. Scope to **one major `## day` slice** (so secondary daily jobs are never starved by the primary one) or cross-product when bets collide across `day` slices. Read `product/index.md` and every `product/*.md`, and hunt strictly for **paradigm-level stress**:
- **Patch accumulation:** places where one concept or screen needs piles of `rule`s, header fields, `rejected:` churn, or workarounds to stay livable — a sign the underlying shape is upside-down.
- **Fighting human or model nature:** places where the design forces people, thumbs, or AI models to behave against their grain.
- **Missing loops & bet collisions:** high-frequency real user loops that have no clean home (comparing the user's real day against existing `## journey`s), or two `bet`s grinding against each other across modules.

Hold the **essence of the product** (who the user is, their real day, what the product is fundamentally for) fixed — **`product/index.md` itself may be changed** when a `value`, `non-goal`, or `day` line is boxing out a markedly cleaner workflow, as long as the proposal preserves the essence and names the exact `index.md` edit explicitly. Propose 2–4 genuinely divergent alternatives (naming what each deletes, its honest new `costs:`, and why it serves the user better). Ignore minor nits.

### Model (static `product/` review)
*Core question: "Where does this model break, contradict itself, leave a gap between journeys, trap a heavy daily user, or leave a real goal with no clean path?"*

Do **not** boot the app. `Model` is unrestricted in what it can find inside `product/`. Slice parallel reviewers primarily by **`## day`** (plus one whole-product coherence pass) so secondary daily jobs are never starved and gaps *between* written journeys get caught:
- **`## day` walkthrough & variations (`one ## day` slice):** walk every `## journey` belonging to that `day` step by step (transitions, failure modes, offline/retry seams, multi-host/peer states, safety invariants), inspect the gaps *between* journeys, AND at every step of the happy path invent realistic **95th–99th percentile slight twists** in what a heavy daily user wants right then (such as starting one task on a different model, focusing attention on one area, or denying an action with instructions) to see whether `product/` gives a clean path, an awkward workaround, or a dead end.
- **Coherence audit (whole `product/`):** cross-check all `product/*.md` files and `product/design.md` against each other (including every `rejected:` entry against other modules' `does:`, `rule:`, and `states:`, key collisions, and `not agreed` gaps) to catch cross-module contradictions outside any single `day` slice.

**Weigh two fix depths:** never shrink what `Model` reports, and never assume every finding deserves a local patch. When solving a finding wants permanent fields/chrome on a high-frequency screen, another mode, or extra exception rules, present **both** the local fix within the current model **and** the deeper `Rethink` direction that removes the underlying tension.

Only peek at code during `Model` when needed to tell whether a surprising behavior is a `product` spec flaw or a `code` bug.

### Code (static `product/` ↔ `code` audit)
*Core question: "Walking this daily job end-to-end through the real code with messy real-world inputs, what will actually hurt, surprise, slow down, or annoy the user?"*

Do **not** boot the app. Slice parallel reviewers by **`## day`** (walking end-to-end across UI, backend/host, protocols, and storage — or by subsystem when targeting a single crate/layer) and inspect the code broadly without limiting yourself to a spec checklist:
- **Forward (`product/ → code`):** behaviors, keys, states (`empty`/`loading`/`partial`/`error`/`full`), or safety rules in `product/` that code implements wrong or omits (`Kind: code`).
- **Silent code defaults & product gaps (`code → product/`):** places where `product/` left a blank or used an abstract phrase and code quietly filled it with a lazy, jarring, or surprising default, plus undocumented live features (*kill or document?*) → `Kind: product` when the user needs to decide, `Kind: code` when the fix is obvious.
- **Zombies & fighting abstractions:** dead screens, commands, keybindings, protocols, crates, or tables left over from retired designs, or internal data models that still reflect an old mental model and fight `product/` (`Kind: code`).
- **Real-world traps visible in code:** what breaks or degrades under ugly real-world data (long pasted logs, thousands of items, flaky networks, crash/restart, concurrent sync, untrusted input, CPU/memory/latency waste) (`Kind: code`).

### Live QA (running app — runtime & interaction)
*Core question: "Driving the real app under realistic messy load, what breaks, drops input, lags, flickers, or traps focus?"*

Build and reuse **one shared "heavy workday" fixture** (instant seeded messy realistic state + local mock LLM/external APIs with zero external side effects, plus real host/app code for live transitions) so reviewers never waste time inventing toy state:
- **Scripted Capture Matrix:** one fast deterministic command that runs keystroke flows over the heavy-workday fixture and outputs the full `Screen × Messy State` PNG gallery, short playable WebM flow videos, and a `manifest.json` (giving automatic Before/After diffs across waves).
- **Adversarial Exploratory QA (1 agent per `journey × device`):** drops into the same live heavy-workday fixture and tries to break the app like an impatient power user (rapid input, `escape` mid-prompt, scrolling while live updates arrive, host drops/reconnects, resizing). Reports concrete runtime/interaction failures (focus traps, scroll jumps, dropped keys, flicker, latency, broken hitboxes) with video/screenshot repro + exact key sequence (`Kind: code`).

### Craft (screens, real pixels & visual feel)
*Core question: "Looking at every real screen for three seconds, what feels harsh, flat, misaligned, cramped, or clunky — and does any visual friction expose a deeper workflow flaw?"*

Vision-capable reviewers inspect every `## screen`'s real messy-data PNGs and WebMs like a principal designer — **never as a mechanical checkbox linter**:
- **Pre-build (`decided:` absent):** run lean full-viewport interactive HTML labs (`product-form`) starting with the primary daily screen + shared shell, lock them with `decided:`, then sweep every remaining `## screen`.
- **Post-build (3-second gut check + real-capture Before/After):** compare fresh real captures side-by-side against the baseline for glare/lightness comfort, layer separation (scrims/elevation/shadows), typography weight, alignment, breathing room, semantic color restraint, and overall workflow feel.
- Separate **craft fixes** (typography, contrast, hierarchy, depth, clipping, alignment, stale labels → `Kind: code`, fixed autonomously and proven via Before/After real captures, or tuned interactively via a live HTML pixel tuner when multiple visual tensions interact) from **deeper product flaws** (screens that feel empty, repetitive, or borrowed from another genre → `Kind: product`, pairing directly with `Model` or `Rethink`).

To cover a whole product, run parallel `product-review` agents — one per `day` slice, journey, subsystem, or `journey × device` — rather than expanding one agent's scope.

## Evaluation rules

- **Work from the user's goal backward, not just the doc forward:** verifying written bullets catches contradictions; trying messy real-world intents catches missing primitives and dead ends.
- **Keep reviewer prompts blind and zero-hint:** pass only the `## day` slice (or scope) and generic lens criteria — never seed reviewers with known bugs, recent wave summaries, or leading examples from prior conversation, which anchor attention and hide real blind spots.
- **Respect `decided:` and `todo:`, go bold on unreviewed canvas:** if a declaration (`screen`, `flow`, `journey`, `concept`, `bet`, `part`) carries `decided: YYYY-MM-DD · …`, the owner explicitly reviewed and chose it — do not churn it for taste or propose a full redesign unless the surrounding product/environment changed (new conflict, broken assumption, or regression). If a gap is already parked under `todo:`, the owner knows about it and intentionally deferred designing it — do not keep re-flagging it unless asked to review parked `todo:` items. Where neither applies, go ambitious: propose full redesigns and genuinely divergent alternatives rather than timid tweaks.
- **No Product Band-Aids — fear global complexity, never local grunt work:** when a flaw stems from a concept's core model (such as navigation history, command ranking, or verdict lifecycle), never recommend narrow special-case exceptions (`if destructive`, `if dealing`) to "keep changes small." Consult `Rethink` equally alongside local fixes and judge options by **global conceptual simplicity and user delight**, never by how much contained local implementation work an agent must write.
- **Targeted reference comparison (when judging shape or a core interaction):** compare against the best-in-class product for that specific job, noting whether an intentional `bet` justifies any extra cost. Flag borrowed-genre controls (e.g. modal buttons inside a keyboard-first editor).
- **Require concrete evidence:** every finding must cite something verified — exact `product/<file>.md:<line>` clauses (`Rethink` / `Model`), exact `file:line` code behavior (`Code`), or observed video clip/screenshot paths (`Live QA` / `Craft`). Drop speculative filler.

## Output: `product/reviews/<YYYY-MM-DD>-<scope>.md`

Write the review to a separate living Markdown file under `product/reviews/` (for example `product/reviews/2026-11-26-rethink-ideas.md`, `product/reviews/2026-11-26-code-gui.md`, or `product/reviews/2026-11-26-live-clear-waits-laptop.md`). Update statuses in place as findings are resolved.

```markdown
# Review: <scope> (<rethink|model|code|live-qa|craft>)

- **Date:** YYYY-MM-DD
- **Commit:** <short sha>
- **Device:** static | laptop | phone
- **Harness / captures:** <none, or paths to videos and screenshots>

## Summary
2–4 sentences: what works well, and the single worst problem found.

## Findings (ranked by `runs × cost`)

### 1. <short concrete title>
- **Kind:** product | code
- **Lens:** rethink | model | code | live-qa | craft
- **Status:** open | fixed | decided | wontfix
- **Where:** `<module>.<Journey, Flow, or Screen>`
- **Evidence:** `<product/ clause>`, `<file:line>`, or `<video/screenshot path>` + exact behavior
- **Cost:** what the user pays per visit × `runs:` (and which `value`, `bet`, `token`, or `rule` it violates)
- **Direction:** concrete root-cause fix (for `code`), or crisp local vs. deeper `Rethink` options worth deciding (for `product`)
```

Tag every finding by **Kind** so product judgment and engineering fixes stay separate:

- `product`: something in `product/` itself is wrong, missing (`not agreed`), contradictory, or traps the user — belongs to the **Product Loop** (owner decision).
- `code`: `product/` already defines the right behavior, and the implementation is broken, zombie, or weirdly modeled — belongs to the **Code Conformance Loop** (autonomous engineering fix).

Do not modify product code during a review. Update `product/*.md` during a review only if explicitly asked; otherwise leave edits to the decision/implementation pass.
