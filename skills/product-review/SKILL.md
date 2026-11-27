---
name: product-review
description: "Scoped product review organized into four layers — Layer 0 Rethink (challenging core bets & metaphors from product/index.md), Layer 1 Product Review (static on product/), Layer 2 Code Audit (static product/ <-> code), and Layer 3 Live Review (running app with videos and screenshots) — writing living findings to product/reviews/<date>-<scope>.md. Load product-model and product-form first."
user-invocable: true
---

# Product Review

A review inspects one layer at a time and writes living findings to `product/reviews/<YYYY-MM-DD>-<scope>.md`. Work through the layers in order so you never waste slow live-app cycles catching broken paradigms, spec flaws, or dead code.

## Four layers

Every review picks **one layer** and **one bounded scope**. **Layers are starting lenses, not walls:** a layer chooses where a reviewer starts so static passes stay fast and live passes start from real pixels, never to forbid noticing a higher-layer breakthrough. A Layer 3 reviewer is explicitly free to propose a Layer 1 flow change or Layer 0 bet inversion (with a quick HTML alternative when helpful) whenever visual or interaction friction reveals a deeper model flaw.

### Layer 0 — Rethink (`product/index.md` vs all `bet`s & `rule`s, static, periodic)
*Core question: "Holding ONLY `product/index.md` (`user`, `day`, `value`s) fixed, where are we fighting our own metaphor — what 2–3 radical inversions or bet replacements would collapse whole piles of rules and make the product dramatically simpler?"*

Do **not** boot the app or polish small edge cases. Read `product/index.md` and every `product/*.md`, and hunt strictly for **paradigm-level stress**:
- **Patch accumulation:** places where one concept or screen needs piles of `rule`s, exceptions, or workarounds to stay livable — a sign the underlying shape is upside-down.
- **Fighting human or model nature:** places where the design forces people, thumbs, or AI models to behave against their grain.
- **Bet-vs-bet collisions:** places where two core `bet`s grind against each other across modules.

Propose 2–4 bold, whole-product alternatives (each naming which `bet`s/`rule`s it deletes, what new `costs:` it introduces, and why it serves `index.md` better). Ignore minor nits.

### Layer 1 — Product Review (`product/` only, static, fast)
*Core question: "Where does this model break, contradict itself, trap a heavy daily user, or leave a real goal with no clean path?"*

Do **not** boot the app. Pick one of four distinct Layer 1 lenses:
- **Journey walkthrough (`one journey`):** walk an existing `## journey` step by step — transitions, failure modes, offline/retry seams, and edge cases — reporting where the model breaks, contradicts itself, or traps the user.
- **Coherence audit (whole `product/`):** cross-check all `product/*.md` files and `product/design.md` against each other (including every `rejected:` entry against other modules' `does:`, `rule:`, and `states:`, key collisions, and `not agreed` gaps) to catch cross-module contradictions outside any single journey.
- **Missing journeys audit (`index.md` vs all `## journey`s):** compare `product/index.md` (`user`, `day`, `value`s) against existing journeys to find high-frequency real user loops that have no journey at all — and the concrete traps that fall through the cracks because no journey owns them.
- **User-intent variations (one `## day` slice or group of modules):** NOT generic error handling or prose nits — at every step of the happy path, invent realistic **95th–99th percentile slight twists** in what a heavy daily power user wants right then (for example, starting one idea on a different model, focusing the deal on one project, denying a push with instructions, overriding a context target) and check whether `product/` gives a clean path, an infuriating workaround, or a complete dead end.

Only peek at code during Layer 1 when needed to tell whether a surprising behavior is a `product` spec flaw or a `code` bug.

### Layer 2 — Code Audit (`product/` ↔ `code`, static, fast)
*Core question: "Where does code fail `product/`, keep zombies, or use an internal structure that fights the model?"*

Do **not** boot the app. Scope to **one subsystem** (for example, GUI crates vs host/protocols) and check both directions:
- **Forward (`product/ → code`):** behaviors, keys, or rules in `product/` that code implements wrong or omits (`Kind: code`).
- **Reverse (`code → product/`):** screens, commands, keybindings, protocols, crates, or tables that serve nothing in `product/` — tagged **zombie** (leftover from retired designs → `Kind: code`, delete) vs **undocumented** (real live feature → `Kind: product`, document or cut) — plus places where internal code structure still reflects a retired mental model and fights `product/`.

### Layer 3 — Live Review (running app, videos + screenshots)
*Core question: "Driving and looking at the real app under realistic messy load, what breaks, feels clunky, looks weak, or reveals a deeper product flaw?"*

Run **after** Layers 1 and 2 settle. Build and reuse **one shared "heavy workday" fixture** (instant seeded messy realistic state + local mock LLM/external APIs with zero external side effects, plus real host/app code for live transitions) so reviewers never waste time inventing toy state. Split Layer 3 into two distinct lenses:

- **Layer 3A — Live Runtime QA (autonomous, Loop 2):**
  - **Scripted Capture Matrix:** one fast deterministic command that runs keystroke flows over the heavy-workday fixture and outputs the full `Screen × Messy State` PNG gallery, short playable WebM flow videos, and a `manifest.json` (giving automatic Before/After diffs across waves).
  - **Adversarial Exploratory QA (1 agent per `journey × device`):** drops into the same live heavy-workday fixture and tries to break the app like an impatient power user (rapid input, `escape` mid-prompt, scrolling while live updates arrive, host drops/reconnects, resizing). Reports concrete runtime/interaction failures (focus traps, scroll jumps, dropped keys, flicker, latency, broken hitboxes) with video/screenshot repro + exact key sequence (`Kind: code`).
- **Layer 3B — Screen Visual Craft & Upward Discovery (agent-first, low human load):**
  - Vision-capable reviewers inspect the real messy-data PNGs and WebMs like a principal designer — NOT merely running a mechanical linter checklist.
  - Separate **craft fixes** (typography, hierarchy, density, scannability, contrast, clipping, alignment, stale labels → `Kind: code`, fixed autonomously and proven via Before/After real captures) from **upward escalations** (visual crowding, duplicated chrome, or awkward layout that exposes a Layer 1 flow gap or Layer 0 bet inversion → `Kind: product`, freely proposing the model change and an HTML alternative when helpful).
  - Keep owner involvement light: present a crisp **Before/After real screenshot gallery** to skim and veto, reserving multi-option HTML redesign prototypes for genuine `design.md`/model shifts or screens the owner specifically wants alternatives for.

To cover a whole product, run parallel `product-review` agents — one per journey, subsystem, or `journey × device` — rather than expanding one agent's scope.

## Evaluation rules

- **Work from the user's goal backward, not just the doc forward:** verifying written bullets catches contradictions; trying messy real-world intents catches missing primitives and dead ends.
- **Respect `decided:` and `todo:`, go bold on unreviewed canvas:** if a declaration (`screen`, `flow`, `journey`, `concept`, `bet`, `part`) carries `decided: YYYY-MM-DD · …`, the owner explicitly reviewed and chose it — do not churn it for taste or propose a full redesign unless the surrounding product/environment changed (new conflict, broken assumption, or regression). If a gap is already parked under `todo:`, the owner knows about it and intentionally deferred designing it — do not keep re-flagging it unless asked to review parked `todo:` items. Where neither applies, go ambitious: propose full redesigns and genuinely divergent alternatives rather than timid tweaks.
- **No Product Band-Aids — fear global complexity, never local grunt work:** when a flaw stems from a concept's core model (such as navigation history, command ranking, or verdict lifecycle), never recommend narrow special-case exceptions (`if destructive`, `if dealing`) to "keep changes small." Step one level up and compare clean redesigns of the concept. Judge options by **global conceptual simplicity and user delight**, never by how much contained local implementation work an agent must write.
- **Targeted reference comparison (when judging shape or a core interaction):** compare against the best-in-class product for that specific job, noting whether an intentional `bet` justifies any extra cost. Flag borrowed-genre controls (e.g. modal buttons inside a keyboard-first editor).
- **Require concrete evidence:** every finding must cite something verified — exact `product/<file>.md:<line>` clauses (Layer 1), exact `file:line` code behavior (Layer 2), or observed video clip/screenshot paths (Layer 3). Drop speculative filler.

## Output: `product/reviews/<YYYY-MM-DD>-<scope>.md`

Write the review to a separate living Markdown file under `product/reviews/` (for example `product/reviews/2026-11-26-journey-idea.md`, `product/reviews/2026-11-26-audit-gui.md`, or `product/reviews/2026-11-26-live-clear-waits-laptop.md`). Update statuses in place as findings are resolved.

```markdown
# Review: <scope> (Layer <0|1|2|3>: <rethink|product|code|live>)

- **Date:** YYYY-MM-DD
- **Commit:** <short sha>
- **Device:** static | laptop | phone
- **Harness / captures:** <none, or paths to videos and screenshots>

## Summary
2–4 sentences: what works well, and the single worst problem found.

## Findings (ranked by `runs × cost`)

### 1. <short concrete title>
- **Kind:** product | code
- **Layer:** rethink | product | code | live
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
