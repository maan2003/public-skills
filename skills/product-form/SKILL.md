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

Every project with a GUI maintains a scriptable capture harness in `product/design/` (using the project's headless compositor, browser automation, or simulator) that drives disposable fixture state at every target device size (such as laptop and phone) with named scenarios — never manual prose recipes with fragile hand-typed steps.

Choose the medium by what is being examined:

- **Screenshots (PNG):** static layout, density, wrapping, alignment, clipping, contrast, and screen states (`empty`, `loading`, `partial`, `error`, `full`).
- **Short videos (WebM/MP4 playable in HTML `<video>`):** multi-step flows, typing/editing cadence, scrolling, transitions, menus/prompts opening and closing, phone thumb navigation, and error/reconnect behavior. Prefer a 5–20 second video over a wall of static frames whenever feel or sequence matters.

Always inspect captured screenshots and videos yourself before citing them as evidence.

## HTML prototypes for proposals

When proposing an unbuilt screen, a reshaped layout, or competing options for a `decide` item, build a self-contained **HTML/CSS prototype** styled with `design.md`'s exact tokens (`color`, `type`, `space`) rather than ASCII art or prose descriptions.

- Render every proposal at each relevant device viewport (e.g., laptop and phone widths side by side or toggleable).
- Make multi-step flow proposals interactive (clickable/key-driven state transitions or stepped frame toggles) so the owner experiences the proposed flow in seconds.
- Keep prototypes fast and throwaway — the goal is high-fidelity visual judgment before paying full implementation cost.

## Visual critique checklist

When reviewing a screen's form (Layer 3 `Live Review`, or after a visual change), inspect rendered captures across every declared state and device:

1. **Squint test:** what stands out first matches the top items in the screen's `shows:`.
2. **Hierarchy:** at most three emphasis levels per screen; each `color` and `type` token keeps one meaning.
3. **Consistency:** shared `part`s look and behave identically across every screen they appear on.
4. **Rhythm and geometry:** spacing obeys `space` tokens; no overlapping gutters/cursors, mid-line clipping, awkward wrapping, or dead chrome.
5. **States:** `empty`, `loading`, `partial`, `error`, and `full` are all rendered and coherent (not unstyled error dumps or blank screens).
6. **Legibility and reach:** text contrast is comfortable; attention states are distinguishable at a glance; touch targets on phone are comfortably reachable with one thumb.
7. **Motion:** every animation/update communicates meaning and uses a `time` token without flicker or jumpiness.
8. **Words:** every visible label uses the current `product/` vocabulary (no stale terminology from renamed features).

Each visual finding cites the screen, device, state, capture path (screenshot or video timestamp), what is wrong visually, and which token, part, or rule it violates.
