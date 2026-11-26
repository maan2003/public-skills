---
name: product-conform
description: "Autonomous Loop 2 code-conformance builder: takes a root-cause cluster of code bugs against product/*.md, diagnoses the broken code model before editing, rewrites or simplifies the abstraction instead of band-aiding with if-patches, deletes dead legacy code, and proves the fix with tests and visual captures."
user-invocable: true
---

# Product Conform

This skill drives **Loop 2 (Code Conformance)** from `product-iterate`. Your job is to make the built product cleanly honor `product/*.md` — **by fixing broken code models, never by bolting narrow `if` patches onto rotten abstractions.**

## Inputs you receive

The coordinator gives you:

- A **cluster of related findings** (symptoms that share a subsystem, trait, or UI component) and the relevant `product/reviews/*.md` paths.
- An isolated workspace or branch to work in.

## Procedure

### 1. Read the contract first
Read `product/index.md`, `product/design.md`, and the `product/<area>.md` files governing your cluster. Treat `product/*.md` as the target specification.

If implementing the cluster cleanly exposes a real contradiction or missing product decision in `product/*.md` that cannot be resolved from `product/index.md`, stop on that piece and escalate it to the coordinator as a Loop 1 `product` question instead of inventing behavior silently.

### 2. Root-cause diagnosis before editing any code
Inspect the whole subsystem around your cluster — traits, state structs, keymaps, event flows, and legacy paths left over from earlier redesigns. Write down a short diagnosis before editing:

- **Old model:** how the code currently represents this concept or seam.
- **Why these findings happen together:** the wrong assumption or leftover legacy path causing the whole cluster.
- **Clean replacement model:** the simpler abstraction that eliminates the entire bug class by construction.
- **Dead code to delete:** unreachable branches, obsolete modes, or rejected-feature remnants to remove alongside the rewrite.

**No band-aid rule:** if a fix adds special-case `if` guards (such as `if is_terminal`, `if is_undo`, `if is_overlay`) to work around a trait or struct's wrong assumption, stop and fix or rewrite the trait or struct instead. **Fear global coupling, never local grunt work:** substantial self-contained local code (clean rewrites, rich local tables/parsers, thorough tests) is cheap and welcome whenever it eliminates global complexity or makes the product strictly better.

### 3. Implement cleanly
- Refactor or rewrite the underlying model so every finding in your cluster is resolved structurally.
- Delete dead legacy code paths and stale comments in the subsystem you touch.
- Respect repository engineering boundaries and Linked Specs records (`specs/`).
- Do not modify `product/*.md` unless the coordinator explicitly asked or a mechanical doc-drift fix is part of your cluster; if you do touch `product/`, call out the exact diff for manual owner review.

### 4. Prove it
- Write or update unit and integration tests covering every finding in the cluster (especially regressions that would re-introduce the broken model).
- Run the repository's build, test, lint, and boundary checks.
- For user-visible changes, capture **Before / After** screenshots or short videos via the project's capture harness (`product/design/`) on the affected device(s) and inspect them yourself to confirm the fix looks and behaves right.
- Update the resolved findings' `Status:` to `fixed` in the relevant `product/reviews/*.md` file if working in the main review tree (otherwise report which finding IDs are fixed so the coordinator updates them).

### 5. Commit and report
Commit your changes cleanly on your local branch/workspace (do not push unless explicitly asked). Return a concise report:

- **Workspace / branch / commit**
- **Root-cause model change** (old model → new model, and which bug class is now structurally impossible)
- **Dead code removed & net LOC delta**
- **Findings resolved** (list each finding from the cluster)
- **Verification** (exact commands run + test/lint results + visual capture paths)
- **Escalations** (any genuine `product/` contradiction discovered, if any)
