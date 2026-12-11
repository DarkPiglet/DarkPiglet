# CRM 22.1 R5 — Form1 standalone-field and Designer feasibility investigation

**Assignment ID:** `CRM221-R5-FORM1-STANDALONE-FEASIBILITY-20261211`
**Prepared:** December 11, 2026 (America/Los_Angeles)
**Status:** Prepared for Rob's separate Codex launch; NOT executed.
**Owner / execution target:** `DarkPiglet/Weekly-Logger-Search-Application`, in Rob's `CRM-22.1-R5-Layout-Fixes` Codex project.
**Scope:** Read-only source/Designer-feasibility analysis, plus separately bounded sanitized documentation publication. **Do not implement, prototype, change or save application files under this assignment.**

## 1. Decision being investigated — Rob's clarified requirement

Rob originally wanted the **fixed Site Information fields outside the grids** to be **individually selectable, movable, resizable and editable on Form1 using Visual Studio's Designer**, rather than buried in a composite `SiteInformationEditor`. Specifically:

- **Six standalone nullable date fields:** Last Follow Up, Last Pickup, Last Box Order, Last Return, Last Ship Label, and Posters Sent.
- **Two standalone dropdowns:** Receiving (Boxes/Labels) and Preferred Carrier (FedEx/UPS).
- Each field's label and layout should be manageable independently in the Designer; preserve the existing control names when feasible, and do not casually rename controls or their bindings.

**Explicitly preserve the distinction between the fields and the dynamic cards:**

- **Site cards inside the Sites grid** are intentionally rendered/populated programmatically. `dgvSites` is a `SiteCardGrid` subclass of `DataGridView`; its **grid instance** is a fixed Form1 control, while its **rows/cards** are dynamically generated/custom-painted. Do not replace its card-generation model or rewrite the grid.
- **Repeating Contact cards** are intentionally created in code within `ContactCardsEditor` because the number and contents vary with data. Keep their programmatic construction, bindings and events. Their host can remain as a fixed Designer-managed instance or be considered separately only if evidence shows a necessary, low-risk host change.
- This investigation is about the **eight fixed Site Information fields**, and how Form1's Designer serializes its fixed control instances—not conversion of dynamic cards to design-time objects.

The change of direction is motivated by two concerns: Rob's preference for independently editable fixed controls, and the reproducible Visual Studio 2026 Form1 serializer issue. **Do not assume removing the composite editor will, by itself, fix the serializer failure.**

## 2. Controlling evidence and protected environment

Read the applicable repository `AGENTS.md` and CRM `HANDOFF.md`, the current shared `Shared Notes/Handoff.md`, [Approved Governance](https://github.com/DarkPiglet/DarkPiglet/blob/main/Development%20Governance/Approved-Rules.md), the [December 10 worktree/Designer investigation](https://github.com/DarkPiglet/DarkPiglet/blob/main/Shared%20Notes/2026-12-10-CRM221-R5-read-only-worktree-designer-investigation.md), and the [December 10 controlled recovery handoff](https://github.com/DarkPiglet/DarkPiglet/blob/main/Shared%20Notes/2026-12-10-CRM221-R5-designer-controlled-recovery-handoff.md). Read any locally available complete December 11 controlled-recovery result **without modifying it**. The shared December 11 outcome currently says:

- Clean baseline: `4047011e712071ef3c7a38a302df42c568767bf6` in `C:\Users\Dev\Documents\GitHub\CRM-22.1-R5-Layout-Fixes`.
- One isolated recovery worktree was created, and source remains local/uncommitted. Identify its **actual path, branch, HEAD and dirty state from evidence** rather than guessing its location.
- Recovery build: zero warnings/errors; focused tests: 17/17 PASS. `SiteInformationEditor` child Designer save/reopen passed.
- **Main Form1 Designer save did not pass**: it stripped construction/parenting of `dgvSites`, `siteInformationEditor`, `contactCardsEditor`, and rewrote 411 lines across Designer/resx. Codex reverted the induced save damage and stopped. A successful build/test is not proof of a safe Form1 Designer.
- No database persistence acceptance completed; CRM 22.0 remains daily use. These are *reported findings*, not independent tests for this assignment.

Preserve all previously identified worktrees, including the damaged December 9 tree, the recovered December 11 tree, the clean baseline, the old large-dirty checkout, and the dirty local shared-notes checkout. **No branch creation, worktree creation or switching; no Visual Studio opening/saving of Form1; no application source edits or tests that mutate protected resources.** Do not open customer/production/USB/Z: databases or external services.

## 3. Required investigation — evidence before design choice

1. **Verify source identities**: Read-only Git status/source-inspection of the clean baseline and recovered isolated copy (if safely accessible); list relevant modified/untracked files, stable provenance and any source discrepancies. If local recovery artifacts are unavailable, say so; do not infer their content from the published summary.
2. **Map dependencies**: Identify every `Form1.vb`, `Form1.Designer.vb`, `SiteInformationEditor.vb`, companion Designer/resource file, tests and project-metadata reference to `siteInformationEditor` and its API (including `SetValues`, `ClearValues`, `IsReadOnly`, `EditorValueChanged`, the six date-text getters, `Receiving`, and `PreferredCarrier`). Record direct event wiring, null/date normalization and dirty-change suppression.
3. **Map each fixed field** to its current backing type/control name/label, read/write behavior, validation, clear/blank semantics, focus/tab/disabled behavior and persistence path. The committed baseline uses `NullableDatePicker` (custom `DateText`) and `CompleteBorderComboBox`; ordinary `DateTimePicker` is **not automatically equivalent**. Distinguish keeping those lightweight subclasses as *individual* Designer controls from removing all custom types.
4. **Preserve the two dynamic systems**: Identify `SiteCardGrid` row painting/selection and `ContactCardsEditor` card generation, bindings and public events that Form1 relies upon. Note the fixed Designer-owned host versus dynamic contents. Do not recommend static Designer Contact cards.
5. **Analyze possible serializer causes**, marked VERIFIED, EVIDENCE-SUPPORTED or HYPOTHESIS: custom component design-time behavior, partial-class/resource serialization, assembly/design-time load, toolbox handling, ownership/parenting, or Visual Studio version. Do not attribute the failure to the Site editor merely because the three instances vanished together.
6. **Compare lean alternatives**:
   - A: minimal root-cause/Designer serialization correction, retaining the composite editor (simpler source impact but does **not** satisfy direct independent Form1 field editing);
   - B: narrowly migrate the eight fixed fields onto Form1 as standalone Designer controls while retaining dynamic card/grid systems, using only necessary compatibility changes;
   - C: rebuild Form1 Designer-managed fixed layout from a clean Form, preserving existing names, event wiring and application behavior, without rewriting CRM code-behind.
   Compare direct editing goal, scope/files affected, risks, validation burden and likely maintenance cost. Do not recommend broad rebuilding without evidence that B is insufficient.
7. **Define the smallest *future*, separately authorized proof of concept**: isolated disposable project/Form with individually placed six nullable dates and two combos; add a `SiteCardGrid` and `ContactCardsEditor` *host instances* only as needed for the failure hypothesis; verify actual Visual Studio load/save/close/reopen, inspect generated construction and parenting, and check for unrelated resx/Designer churn. Clearly identify stop criteria. **Describe this test only; do NOT create or execute it in this investigative assignment.**
8. **Identify exact regression gates before any future migration**: Form1 Designer save/reopen, build, existing focused tests (fresh results), all eight field bindings and NULL/blank/reload behavior using verified fictional fixture, unchanged site/contact dynamic cards, layout, 100/125/150% DPI and main-form navigation. Unrun checks remain NOT RUN.

## 4. Decision and reporting requirements

Return a compact, evidence-based recommendation to Rob/Priya: (a) whether standalone fixed controls appear feasible, (b) the minimal preferred route and why, (c) the precise dependencies/files likely affected, (d) credible risks and unknowns, (e) a narrowly scoped next assignment/proof-of-concept proposal **for Rob's later approval**. Include a clear statement that no implementation is approved and no Designer gate was tested by this investigation.

Provide the results in Codex chat first. Prepare a **sanitized, detailed Markdown report**; documentation-only publication under `DarkPiglet/DarkPiglet/Shared Notes` is permitted **only** via a clean verified documentation workflow, with exact-path staging/commit/push and independent remote refetch. Do not write to the stale/dirty local shared-notes checkout or stage unrelated files. If publication is unsafe, report the local result and blocker; no workaround that touches protected state. Application code, branches, source commits/pushes, database/schema, releases and deployment remain forbidden.

For minor ambiguity use the simplest evidence-based interpretation and document it. For material ambiguity, ask Rob a concise question before the affected action and keep other safe independent analysis moving; silence is never approval. STOP at final reporting for Rob/Priya review. Prior recovery STOP remains in force; this assignment grants **read-only investigation and bounded documentation publication only**.

## 5. Review-loop / authorization checks

- **Scope:** Distinguish fixed outside-grid Site dates/dropdowns from dynamic Site/Contact cards, with no false promise that everything can become a built-in control.
- **Reliability:** Do not treat an existing 17/17 pass as Form1 Designer acceptance; preserve NULL date/business/event behavior; avoid implicit loss of Source API.
- **Safety:** No source worktree edits or Designer saves; no code branches, customer databases or external effects; stage only a sanitized report if publication is safe.
- **Efficiency:** Do not rebuild Form1 or write a PoC before comparing targeted changes and verifying the serializer hypothesis.
- **Review of review:** No new implementation authority is inferred by wording such as "investigate", "compare", "recommend" or "proof of concept". **Rob must launch Codex separately.**
