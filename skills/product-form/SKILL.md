---
name: product-form
description: "The visual and interaction craft layer of the Product Model: design tokens in product/design.md, scriptable screenshot and video captures, HTML visual prototypes for proposals, and form critique. Load product-model first when work touches appearance, captures, or visual proposals."
user-invocable: true
---

# Product Form

`product-model` defines what the user sees and does; `product-form` defines how it looks, moves, and is shown visually. Form hangs directly off the model's declarations and adds no separate vocabulary.

Always judge form in layer order: do not polish layout or spacing on a screen whose underlying bets or journeys (Layers 0–1) are still about to change.

## The rule of reproducible visuals

Every screenshot or video in `product/` comes from a scriptable, runnable source — either the built product driven through a capture harness, or an HTML prototype. Never hand-draw pixels and never use ASCII art `mock:` blocks. Keep the command or scenario that produces each capture beside the harness so any agent can regenerate it after a change.

## `product/design.md`

`product/design.md` is the visual design language, written in the third person and user-visible terms. Code-to-token mapping lives in code comments or the theme module, not in `design.md`.

Declarations:

- `token <group>`: named semantic values in four groups — `color`, `type`, `space`, `time`. Name meanings, not raw hues (`attention`, not `yellow`). One line per token: `<name> · <value> · <meaning>`. Cut duplicate tokens that share a value without distinct meaning.
- `part <Name>`: a reusable UI piece appearing on multiple screens (status line, echo line, row, draft, menu, prompt, phone bar). Labels: `purpose:`, `looks:` (layout naming tokens), `states:` (one line per visual state), `used on:` (screen tokens), `captures:` (optional links to built captures).
- `motion <Name>`: any change over time. Labels: `means:` (what the change communicates), `lasts:` (a `time` token). Cut decorative motion with no meaning.
- `rule <name>`: one `when ... then ...` sentence stating how two parts behave visually together.

## Captures and short videos

Every project with a GUI maintains **one fast, deterministic "heavy workday" capture harness** in `product/design/` (using the project's headless compositor, browser automation, or simulator) backed by realistic messy seeded state + local mock external APIs (zero external side effects) — never fragile manual prose recipes or empty toy fixtures:

- **Capture Matrix (`Screen × Messy State` + `Flow Videos`):** one command outputs PNG screenshots for every core screen across realistic hard states (overflow, long wrapped content, offline/away peers, inline errors, empty/loading), short playable WebM/MP4 flow videos (5–20s for transitions, typing cadence, scrolling, menus/prompts), and a `manifest.json` for automatic Before/After visual comparison across waves.
- **Interactive QA Launcher:** boots the exact same heavy-workday fixture inside a live session so Layer 3A adversarial QA agents start immediately in realistic conditions.

Always inspect captured screenshots and videos yourself before citing them as evidence.

## HTML prototypes (on demand, not mandatory bloat)

When proposing a bold screen redesign, an unbuilt screen, or a Layer 0/1 structural inversion discovered from visual friction, build a self-contained **HTML/CSS prototype** styled with `design.md`'s tokens (`color`, `type`, `space`) using the same realistic messy content — never ASCII art.

- Keep owner review lightweight: do NOT force the owner through 3 mockups for every screen up front. Let agents fix clear visual craft weaknesses autonomously and show **Before/After real captures** first; reserve multi-option HTML prototypes for genuine `design.md`/model shifts or screens where the owner asks to explore alternatives.
- Make interactive proposals clickable/typeable when cadence or layout shift matters, and keep prototypes fast and throwaway.

## Visual craft & upward discovery

When reviewing rendered captures (Layer 3B), inspect real messy-state captures like a principal designer — **do not confine yourself to pixel nitpicks**:

1. **Upward model check (layers are lenses, not walls):** whenever a screen feels crowded, repetitive, or awkward to lay out, first ask whether styling is fighting a **Layer 1 flow or Layer 0 bet flaw** (for example, oldest-first threads forcing a stuck bottom draft and a recap fold). Escalate those boldly to Loop 1 instead of polishing around a bad bet.
2. **Craft & hierarchy:** check scannability and squint-test hierarchy (at most three emphasis levels; each `color`/`type` token keeps one meaning), density and rhythm (`space` tokens; no clipping, overlapping gutters/cursors, dead chrome, or misaligned columns), consistency across shared `part`s, legibility/contrast/reach, meaningful `time`-token motion, exact current `product/` vocabulary, and full state coverage (`empty`, `loading`, `partial`, `error`, `full`).

Each finding cites the screen, device, state, capture path (screenshot or video timestamp), what is wrong (or what higher-layer inversion it exposes), and which token, part, rule, or bet it affects.
