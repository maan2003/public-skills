---
name: product-review
description: "Scoped, hands-on product review that drives the built application, captures screenshots and short videos, evaluates against product/index.md and product/design.md, and records living findings in product/reviews/<date>-<scope>.md. Load product-model and product-form first."
user-invocable: true
---

# Product Review

A review judges the product at one explicit zoom level and writes its findings to a separate living file in `product/reviews/`. High-level reviews work statically from `product/` and the codebase; flow and polish reviews drive the built product with hands and inspect real screenshots and short videos.

## Scope tightly (one bounded unit per review)

An agent given the whole product spreads thin, skips edge cases, and produces generic surface remarks. Every review takes **one small, explicit scope** matched to its zoom level:

- **`high-level` review (static: `product/` + code):** one `journey` end-to-end, one core area cluster, or one cross-cutting seam (such as keyboard/navigation consistency across screens, or phone ergonomics). Focus strictly on screen shapes, bets, mental model, cross-area friction, and weird or dumb flows revealed by `product/` and the implementation. Ignore minor visual nits; no need to boot the app.
- **`flow-spec` review (static: `product/`-first, deep flow & state-machine walkthrough):** **one `flow` (or tightly coupled pair, e.g. `deal.Clear what waits` + `chat.Answer a message`)**. Do NOT boot the GUI. Walk every step, `rule`, `does:`, `states:`, and `cases:` exhaustively on paper from the user's mental model — testing combinatorial and temporal edge cases that slow live-GUI runs miss:
  - **Multi-actor & multi-item:** two items/agents in the same place at once; arriving mid-flow; repeated actions in a row.
  - **Temporal & ordering:** what goes first on the next pull/open; what happens when something edits, arrives, or expires *before* vs *after* a user action (`done`, `reply`, `snooze`, `undo`).
  - **Failure, offline & interruption:** leaving mid-flow, returning cold, undo/redo, offline queuing, refused actions, second device.
  - **`rejected:` ripples:** whether any `does:` or `rule:` in this flow still carries consequences of a design listed under `rejected:` in this or another module.
  Verify surprising spec rules against code only when needed to tell `Kind: product` (the spec itself is wrong/surprising) from `Kind: code` (code diverges from `product/`).
- **`flow` review (live app):** **one `flow` × one device** (for example, `chat.Write an idea` on `phone`). Boot the app ONLY once the spec/logic is solid, to judge hands-on feel, keystrokes/mode transitions, focus/scroll smoothness, and real runtime behavior across the happy path and key edge cases. Record short videos and screenshots.
- **`polish` review (live app):** **one `screen` × all declared states × one device** (for example, `chat.Thread` across empty, short, long history, stuck draft, flash, error, unpaired on `phone`). Run the visual critique from `product-form` on every state.
- **`consistency` review (static):** cross-check `product/*.md` and `product/design.md` against each other and against the codebase for contradictions, stale wording, deleted concepts, broken token links, `not agreed` gaps, and **half-retired bets** — trace every `rejected:` entry across all other modules' `does:`, `rule:`, and `states:` to catch lingering consequences of a retired design that still live in another file.
- **`reverse` review (`code → product/`, static):** walk the codebase in reverse against `product/*.md` to find (1) screens, actions, keybindings, protocols, crates, or tables that serve nothing in `product/` — tagged **zombie** (leftover from retired designs → `Kind: code` to delete) vs **undocumented** (real built feature → `Kind: product` to document or cut) — and (2) places where internal code structure is still modeled around a retired mental model and fights `product/`.

To review a whole product, run parallel `product-review` agents — one per bounded unit — rather than expanding one agent's scope.

## Method

1. **Load context:** read `product/index.md`, `product/design.md`, the module(s) in scope, and any existing `product/reviews/` files touching the same scope so you don't duplicate already-logged findings.
2. **Gather real evidence for your zoom level:**
   - For **`high-level`**, **`flow-spec`**, **`consistency`**, and **`reverse`**: inspect `product/*.md`, any existing captures in `product/design/`, and the actual implementation code to verify how flows, keys, states, and internal models really work (not just what the docs claim).
   - For **`flow`** and **`polish`**: launch disposable fixture state via the capture harness in `product/design/` and drive the built product the way the user does (keyboard on laptop, taps/flicks on phone). Record **short videos** for flows, typing, scrolling, and multi-step interactions; capture **screenshots** for static states and layout defects. Inspect every capture yourself.
3. **Evaluate at the right zoom level:**
   - **Shape & mental model (`high-level`):** does each screen's shape serve the heaviest flow landing on it, or does it force scrolling, hunting, or holding state in memory? Are there unnecessary screens, redundant concepts, or broken boundaries between areas?
   - **Targeted reference comparison (when judging shape or a core interaction):** compare the part or flow against the best-in-class product for that specific job (not the closest whole product). Note what costs more here and whether an intentional `bet` justifies the difference. Do not stall on capturing external references for obvious bugs or minor parts.
   - **Borrowed genre:** flag controls or words imported from the wrong kind of product (e.g., redundant modal buttons or desktop toolbars inside a keyboard-first editor) and name what belongs there instead.
   - **Hands-on flow cost (`flow`):** count keys/taps and mode transitions, test `escape` and `undo` mid-flow, and test every `value` `test:` from `product/index.md` — especially whether the system could eliminate a step and whether phone works comfortably with one thumb. A flow that cannot be finished with the documented keys/gestures is a failed flow.
   - **Visual craft (`polish`):** run the 8-point critique from `product-form` across all captured states.
4. **Require concrete evidence:** every finding must cite something verified — an observed video clip/timestamp or screenshot path (for `flow`/`polish`), or exact `product/` clauses, existing captures, and code behavior (for `high-level`/`consistency`). Drop speculative filler.

## Output: `product/reviews/<YYYY-MM-DD>-<scope>.md`

Write the review to a separate living Markdown file under `product/reviews/` (for example `product/reviews/2026-11-26-idea-phone.md` or `product/reviews/2026-11-26-spine-idea-journey.md`). Update statuses in place as findings are resolved.

Structure the file concisely:

```markdown
# Review: <scope> (<zoom level>)

- **Date:** YYYY-MM-DD
- **Commit:** <short sha>
- **Device:** laptop | phone | both | static
- **Harness / captures:** <paths to videos and screenshots>

## Summary
2–4 sentences: what works well, and the single worst problem observed.

## Findings (ranked by `runs × cost`)

### 1. <short concrete title>
- **Kind:** product | code
- **Level:** high-level | flow-spec | flow | polish | consistency | reverse
- **Status:** open | fixed | decided | wontfix
- **Where:** `<module>.<Flow or Screen>` (step or state)
- **Evidence:** `<video or screenshot path>` or `<product/ clause + file:line>` + exact observed behavior
- **Cost:** what the user pays per visit × flow `runs:` (and which `value`, `bet`, `token`, or `rule` it violates)
- **Direction:** concrete fix / underlying model issue (for `code`), or the 2–3 options worth deciding (for `product`)
```

Tag every finding by **Kind** so product judgment and engineering fixes stay separate:

- `product`: something in `product/` itself is wrong, missing (`not agreed`), contradictory, or suboptimal — belongs to the **Product Loop** (owner decision).
- `code`: `product/` already defines the right behavior, and the implementation is broken, divergent, or weirdly modeled — belongs to the **Code Conformance Loop** (autonomous engineering fix).

Do not modify product code during a review. Update `product/*.md` during a review only if explicitly asked; otherwise leave edits to the implementation pass.
