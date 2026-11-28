---
name: product-form
description: "The visual and interaction craft layer of the Product Model: design tokens in product/design.md, scriptable screenshot and video captures, interactive HTML visual labs and pixel tuners, and real-capture critique. Load product-model first when work touches appearance, captures, or visual proposals."
user-invocable: true
---

# Product Form

`product-model` defines what the user sees and does; `product-form` defines how it looks, moves, and is shown visually. Form hangs directly off the model's declarations and adds no separate vocabulary.

Do not polish layout or spacing on a screen whose underlying bets or journeys (`Rethink` / `Model`) are still about to change.

## The rule of reproducible visuals

Every screenshot or video in `product/` comes from a scriptable, runnable source — either the built product driven through a capture harness, or an HTML prototype. Never hand-draw pixels and never use ASCII art `mock:` blocks. Keep the command or scenario that produces each capture beside the harness so any agent can regenerate it after a change.

## `product/design.md`

`product/design.md` is the visual design language, written in the third person and user-visible terms. Code-to-token mapping lives in code comments or the theme module, not in `design.md`.

Declarations:

- `token <group>`: named semantic values in four groups — `color`, `type`, `space`, `time`. Name meanings, not raw hues (`attention`, not `yellow`). One line per token: `<name> · <value> · <meaning>`. Cut duplicate tokens that share a value without distinct meaning.
- `part <Name>`: a reusable UI piece appearing on multiple screens (status line, echo line, row, draft, prompt, phone bar). Labels: `purpose:`, `looks:` (layout naming tokens), `states:` (one line per visual state), `used on:` (screen tokens), `captures:` (optional links to built captures).
- `motion <Name>`: any change over time. Labels: `means:` (what the change communicates), `lasts:` (a `time` token). Cut decorative motion with no meaning.
- `rule <name>`: one `when ... then ...` sentence stating how two parts behave visually together.

## Captures and short videos

Every project with a GUI maintains **one fast, deterministic "heavy workday" capture harness** in `product/design/` (using the project's headless compositor, browser automation, or simulator) backed by realistic messy seeded state + local mock external APIs (zero external side effects) — never fragile manual prose recipes or empty toy fixtures:

- **Capture Matrix (`Screen × Messy State` + `Flow Videos`):** one command outputs PNG screenshots for every `## screen` across realistic hard states (overflow, long wrapped content, offline/away peers, inline errors, empty/loading), short playable WebM/MP4 flow videos (5–20s for transitions, typing cadence, scrolling, prompts), and a `manifest.json` for automatic Before/After visual comparison across waves.
- **Interactive QA Launcher:** boots the exact same heavy-workday fixture inside a live session so `Live QA` adversarial agents start immediately in realistic conditions.

Always inspect captured screenshots and videos yourself before citing them as evidence.

## Presenting visual proposals (never prose-only)

Never present `Craft` critiques, layout redesigns, or pixel-tuning options as text bullets alone — visual changes are useless until the owner sees them with their eyes. Always present them on the local HTML visual review page with the real built capture right beside or toggleable against the live HTML/CSS proposal styled with `design.md` tokens and the exact same messy content.

- **Full-viewport interactive labs (for layout redesigns):** render layout proposals **100% full-viewport** with a 1-key chrome-hide toggle and a toggleable overlay for the real built screenshot (never squeezed into tiny thumbnails). Run labs in **two lean phases**: first 4–6 bold, genuinely distinct architectures grounded in the product's `bet`s (no micro-knobs yet); once a spatial direction wins, lock settled choices and shrink the bar to **one slim row** of only the 2–3 open tensions. Auto-save every click and make key text fields live-editable so wrapping, overflow, and collision edge cases can be felt directly.
- **Real-capture Before/After gallery + live HTML pixel tuner (after building):** after a visual wave builds, present the real Before/After PNGs and flow WebMs in a side-by-side + single-key flip gallery. When real pixels reveal concrete craft tensions (glare/lightness, layer separation, heading weight/alignment, gutter or top breathing room, table width), spin up a single full-viewport live HTML pixel tuner with only those exact live controls, a 1-key real-PNG overlay toggle, a 1-key chrome-hide toggle, and auto-saved picks so the owner dials in the real pixels in one pass.
- **Keep owner review light:** reserve multi-option HTML labs for real `design.md`/model shifts or screens the owner asks to explore; fix clear clipping/alignment bugs autonomously and prove them with Before/After real captures.

## Visual craft & going deeper (`Craft`)

When reviewing rendered captures, confirm the target device/viewport posture if missing from `design.md`, and inspect every `## screen`'s real messy-state captures like a principal designer — **never as a mechanical checkbox linter**:

1. **Foundational screen + shared shell first, then sweep every `## screen`:** go deep once on the primary daily screen and shared shell (status, navigation, typography, geometry) until it carries `decided:`. Then sweep all remaining `## screen`s against the fresh captures — separating screens that simply inherit the locked grammar from the 1–2 screens that still have a genuine open layout choice worth a lean lab.
2. **Post-capture 3-second gut check:** open every real Before/After PNG and ask two honest questions before checking any rule list — *"does anything feel glaring, flat, cramped, misaligned, or noisy for all-day use?"* and *"does this screen itself feel clunky or awkward to use?"* Catch palette glare, weak overlay depth, bold-weight bloat, and unnecessary accent noise right on the real pixels.
3. **Calibration via `decided:`:** on a `screen` or `part` **without** `decided:`, be ambitious — propose full-screen redesigns and bold visual alternatives (layout, typography, spatial model, palette) shown interactively on the web. Once a `screen` or `part` carries `decided: YYYY-MM-DD · …`, respect the owner's chosen aesthetic and only report regressions, clipping/alignment bugs, real-pixel craft flaws, or brand-new elements added since that date unless the environment changed.
4. **Go one level deeper (`Rethink` / `Model`):** whenever a screen feels empty, crowded, repetitive, or awkward to lay out, first ask whether styling is fighting a deeper flow or bet flaw (for example, oldest-first threads forcing a stuck bottom draft, or a multi-header composer fighting how ideas arrive). Consult `Rethink` equally instead of polishing around a bad bet.
5. **Craft & hierarchy:** check scannability and squint-test hierarchy (at most three emphasis levels; each `color`/`type` token keeps one meaning), density and rhythm (`space` tokens; no clipping, overlapping gutters/cursors, dead chrome, or misaligned columns), consistency across shared `part`s, legibility/contrast/reach, meaningful `time`-token motion, exact current `product/` vocabulary, and full state coverage (`empty`, `loading`, `partial`, `error`, `full`).

Each finding cites the screen, device, state, capture path (screenshot or video timestamp), what is wrong (or what deeper model flaw it exposes), and which token, part, rule, or bet it affects.
