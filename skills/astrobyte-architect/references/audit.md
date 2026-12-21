# Architecture audit mode

Use this explicit procedure when the operator asks to audit an existing codebase for deepening or simplification opportunities.

This mode builds on `codebase-design` (**module**, **interface**, **depth**, **seam**, **adapter**, **leverage**, **locality**, the **deletion test**) and `domain-modeling` (`GLOSSARY.md`, `docs/adr/`).

## 1. Scope before scanning (YAGNI)

Deepening pays off most where code actually changes.

- If the operator named a module, subsystem, or pain point, scope to that area.
- Otherwise inspect recent commit history (`git log --oneline -n 50` or file churn) to locate active hotspots, and start there. Widen only when changes are evenly scattered.
- Read `GLOSSARY.md` (if present) and any ADRs in the touched area first.

## 2. Scan for shallow seams

Inspect the scoped area (using a fresh read-only subagent when delegation is available) and note concrete friction:

- Understanding one concept requires bouncing across many tiny modules.
- Modules are **shallow** (interface nearly as complex as implementation).
- Pure helpers were split out only for unit tests while real bugs hide in how callers wire them (low **locality**).
- Tightly coupled modules leak internals across their seams.
- Behavior is hard to test through its public interface.

Apply the **deletion test**: would collapsing or removing the wrapper concentrate complexity or merely move it? Keep only candidates that concentrate complexity cleanly.

## 3. Present candidates visually

Present each candidate with:

- **Files / modules** involved (using `GLOSSARY.md` and `codebase-design` terms)
- **Problem** (current friction)
- **Solution** (plain-English deepening change)
- **Benefits** (locality, leverage, and how tests improve)
- **Before / After visual** (side-by-side diagram or Mermaid/SVG showing the shallow split vs deepened module)
- **Recommendation strength:** `Strong`, `Worth exploring`, or `Speculative`
- **ADR conflict** (only when friction genuinely warrants revisiting an existing ADR)

End with a **Top recommendation** naming which candidate to tackle first and why.

- **Visual delivery:** when running in a harness with inline HTML rendering (such as T3 Code's `html_render`), preview and render the visual report inline. Otherwise write a self-contained HTML file to the OS temp directory (`$TMPDIR` / `/tmp` / `%TEMP%`) so nothing lands in the repository, and share the absolute path.
- Do not propose detailed interfaces yet. Ask the operator: *"Which of these would you like to explore?"*

## 4. Grill and settle the chosen candidate

Once the operator picks a candidate, load `grilling` and `domain-modeling` together at the start of the loop to walk the decision tree (constraints, dependencies, deepened interface, seam, surviving tests). If `grilling` or `domain-modeling` is not installed in a minimal subset, walk the same structured question rounds and inline `GLOSSARY.md` / `docs/adr/` updates directly.

Update domain artifacts inline as decisions crystallize (following `domain-modeling`):

- Add or sharpen terms in `GLOSSARY.md` lazily as concepts emerge.
- Offer an ADR in `docs/adr/` only when a rejection or design trade-off is hard to reverse and surprising without context.
- For competing interface shapes, use `codebase-design`'s design-it-twice pattern before writing code.

Adapted from Matt Pocock's `improve-codebase-architecture` skill (`mattpocock/skills`).
