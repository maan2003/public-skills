---
name: product-model
description: Use whenever designing, reviewing, judging, or changing anything a user sees or does in a project that adopts the Product Model convention, including when reading, citing, or editing its files (product/index.md, product/design.md, product/<area>.md, product/reviews/).
user-invocable: true
---

# Product Model

The Product Model describes a product the way its user experiences it, in Markdown modules written in the user's words. It sits between a project's values and its code: it states what the user sees and does, why, and what a visit costs them. Engineering knowledge, such as architecture, implementation contracts, and internal protocols, belongs elsewhere, for example in Linked Specs.

Agents reason from the richest text they can find. In most repositories that is the code, so a product question turns into a code question answered in code vocabulary. Modules in the user's language keep product reasoning at the user's level.

Consulting this skill does not mean a module should be created or changed. Ordinary work reads the modules and edits them only when what the user sees or does changes.

## Directory layout

The model lives in `product/` inside the repository root (or package root when a repository ships several products):

- `product/index.md`: the owner's constitution for the whole product (`user`, `day`, numbered `value`s, and `non-goal`s).
- `product/design.md`: the visual design language (`token`, `part`, `motion`, and visual `rule` declarations; defined in `product-form`).
- `product/<area>.md`: one module per user-facing area, such as `desk.md`, `chat.md`, or `notes.md`. Holds only the current product's bets, journeys, flows, concepts, screens, and rules.
- `product/reviews/<YYYY-MM-DD>-<scope>.md`: living review records created by `product-review` and updated as findings are fixed or decided. Do not put `reviewed:` dates or historical review notes inside area modules.
- `product/design/`: the project's scriptable capture harness and current built renders (screenshots and short videos).

`rg '^## (user|day|value|non-goal|bet|journey|flow|concept|screen|rule) ' product/*.md` lists every model declaration.

## Module grammar

Write every module in the third person: the user, they, their; never I or you. Start each module with `# <module>` and one or two sentences on what the area is for. Each `##` heading after that is a declaration. Put bets first, journeys second, then concepts, screens, flows, and rules. A declaration's body uses labeled lines (`label: text`) and lists under labels; plain prose is allowed anywhere.

Declarations and their labels:

- `user`: who they are, their situation, their devices, how often and how long they use the product, and what they carry in their head between visits. Prose, normally once in `index.md`.
- `day`: what the user does in the product, as a numbered list in order of weight (a bold name and one sentence each). These are the reasons the user is there at all, independent of implementation; every journey and flow serves one of them. A crosscutting line goes after the list. Normally once in `index.md`.
- `value <Name>`: one or two sentences in the user's situation, plus `test:` — a yes/no question to ask of any change. Number values in `index.md`; when two conflict, the earlier one wins. Cut any value no reasonable design would violate.
- `non-goal <Name>`: something a reasonable designer might add that this product refuses, with one sentence on what it does instead.
- `bet <Name>`: one large design choice stated as a sentence. A bet must shape more than one area, not already be stated in `index.md`, and have a real alternative under the same values. Labels: `instead of:` (the rejected alternative), `serves:` (the bold `day` line), `because:` (one or two sentences in the user's situation), `costs:` (what the user pays). Put a bet in the module it shapes most.
- `journey <Name>`: one end-to-end user goal across screens and areas. Labels: `goal:`, `starts when:`, `steps:` (numbered, each citing the serving flow by token, with branches indented), `done when:`, `day:`. Put a journey in the module where it starts.
- `flow <Name>`: one repeated task on one screen. Labels: `day:`, `runs:` (owner's rough frequency, such as `50 a day` or `1 a month`, used to rank effort by `runs × cost`), `when:`, `want:`, `so that:`, `steps:` (numbered user actions), `system:` (what the product does automatically), `user:` (what only the user supplies), `cases:` (optional edge situations worth testing).
- `concept <Name>`: one thing the user knows by name. Labels: `purpose:`, `principle:` (short scenario showing the purpose met), `sees:` (in priority order, list-row items first), `has:` (optional nested concepts marked `one` or `many`), `does:` (actions as `<action> <key or gesture>: what happens`).
- `screen <Name>`: a place the user recognizes on arrival. Labels: `answers:` (the one question the user can answer in one second), `shows:` (in priority order, naming the source concept), `states:` (`empty`, `loading`, `partial`, `error`, and `full` — one line each with what the user sees, or stating when a state is impossible), `keys:` (most used first, referencing window-level keys by token), `starts:` (flows beginning here), `captures:` (optional links to built screenshots or short videos in `product/design/`). Do not write ASCII `mock:` drawings; use real captures for built screens and HTML prototypes (`product-form`) for unbuilt proposals.
- `rule <name>`: one `when ... then ...` sentence stating how two or more concepts interact.

Optional labels on any declaration:

- `status:` right after the heading when the declaration describes an agreed design that is not built yet (or is on backlog), stating what the built product currently does instead.
- `decided:` `YYYY-MM-DD · <one-line summary of what the owner explicitly reviewed and chose>`. Signals to future reviewers: do not churn this declaration for taste or propose a ground-up redesign unless the surrounding product or environment changed (a new conflict, broken assumption, or regression). Declarations **without** `decided:` are unreviewed open canvas where reviewers should be bold and propose full ambitious redesigns.
- `todo:` acknowledged real gaps or future work that are **not designed yet** and intentionally parked for later — one bullet each (`<short description> · YYYY-MM-DD · <rough direction or why parked>`). Unlike `rejected:`, the owner does want to solve it later; unlike `status:`, it is not specified yet so Loop 2 must never build it, and reviewers should not re-flag parked `todo:` items unless asked.
- `rejected:` designs tried or proposed for this declaration and turned down — one line each with design, date, and reason. Keep `rejected:` current: when a design flips, prune entries that contradict the current choice so the list stays accurate memory rather than sediment.

Refer to any declaration or action with a backtick token: `` `Card` `` inside the same module, `` `deal.Card` `` across modules, `` `Card.done` `` for an action.

### Qualification

A concept is something the user names or needs a word for. A journey is a goal stated without naming a screen (five to eight per product is typical). A flow is something the user comes back to do on one screen (a one-time setup qualifies only when its cost matters). Every distinct interactive view or composer that takes the window or opens as an overlay gets its own `screen` declaration (never hidden solely inside a `flow`, so visual craft passes never skip it); a `screen` is a distinct place on arrival, not each state of one. A rule earns its place when forgetting it would make two concepts disagree. There is no completeness quota.

## The language rule

A module names only what the user can see, do, or know. Never name a function, type, crate, file, table, flag, or internal API inside `product/*.md`. The test: a user who has never seen the code understands every sentence and can check it against the running product.

State findings and proposals in the model's vocabulary first (the journey, flow, step, what the user sees, and what it costs them). Put code references in a separate section after the product statement.

## Review lenses

Product review and iteration use five plain lenses (defined in `product-review`), starting static before booting the app:

- **Rethink** *(structural & paradigm shifts, static):* challenge core bets, metaphors, and screen shapes per `day` slice or across the product — even proposing edits to `product/index.md` when a rule there boxes out a cleaner workflow while keeping the product's essence intact.
- **Model** *(static `product/`):* walk journeys (transitions, offline/retry/safety seams), check cross-module coherence (`rejected:` ripples), and push on realistic user-intent variations.
- **Code** *(static `product/` ↔ `code`):* bidirectional audit for forward drift, zombies, undocumented features, and code abstractions fighting the model.
- **Live QA** *(running app):* drive the heavy-workday fixture to catch runtime bugs (focus, scroll, keys, reconnects, hit targets, latency).
- **Craft** *(screens & real pixels):* interactive HTML labs before building, and real-capture Before/After gut checks & pixel tuning after building (`design.md`).

Any lens can uncover a problem. When fixing an issue found in `Model`, `Craft`, or `Live QA`, weigh a local fix equally against going one level deeper into `Rethink` rather than patching around a weak concept.

## Editing `product/` and manual review

Agents are allowed to edit `product/*.md`, `product/design.md`, and `product/reviews/` directly as part of product or implementation work, keeping the model aligned with the better product. When code and a module disagree, the design that costs the user less wins, and the other changes.

Every edit to files under `product/` triggers manual review of those changed files by the owner. Surface `product/` diffs explicitly (in the PR summary or visual review deck) instead of burying them inside large code changes. For `product/index.md` (`user`, `day`, `value`s, `non-goal`s), propose edits for the owner's decision rather than assuming approval.

## Related skills

- `product-model-bootstrapping`: creating a repository's first `product/` directory and starter capture harness.
- `product-form`: `product/design.md`, scriptable screenshot/video captures, interactive HTML labs and pixel tuners, and visual critique.
- `product-review`: scoped review across five lenses (`Rethink`, `Model`, `Code`, `Live QA`, `Craft`), saved to `product/reviews/`.
- `product-iterate`: coordinating Loop 1 (Product) and Loop 2 (Code Conformance) across the five lenses with an optional local HTML review page.
- `product-conform`: autonomous Loop 2 builder that diagnoses and rewrites broken code models for a cluster of code bugs instead of adding narrow `if` band-aids.

## Adopting the convention

Add to the project's root `AGENTS.md`:

```md
This project uses the Product Model convention; consult the `product-model`
skill before designing, reviewing, or changing anything the user sees or does.
```

Linked Specs records, code comments, and tests may cite Product Model tokens (such as `deal.Clear what waits`), while `product/*.md` never cites code.
