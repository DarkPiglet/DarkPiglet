# CRM 22.1 R5 — Form1 Designer recognition and individual-fields diagnostic

**Assignment ID:** `CRM221-R5-FORM1-DIRECT-FIELDS-DESIGNER-20261211`  
**Status:** Published preparation; execution begins only after Rob launches Codex using his unchanged normal three-paragraph instruction.  
**Codex project:** `CRM-22.1-R5-Layout-Fixes`  
**Source repository / branch:** `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`  
**Governing scope:** This handoff supersedes prior STOP dispositions **only for Phase A and the strictly conditional Phase B below**. It does not resume previous reconstruction work or authorize source implementation.

## 1. Objective and architectural decision

Rob's preferred outcome is to have **six nullable Site date fields, two Site dropdowns, and eight labels individually positioned and resized in the actual Form1 Visual Studio WinForms Designer**. The goal is not to preserve or perfect the current programmatically laid-out composite `SiteInformationEditor`. The repeating Site and Contact card behavior remains untouched.

Investigate Form1's Designer recognition, loading of project-defined control types, and design-time initialization sufficiently to decide whether a limited **direct-on-Form1** field test is safe and meaningful. Then, **only if the gate is satisfied**, perform one isolated actual-Form1 test using one date field, one dropdown, and their labels. Do **not** migrate all eight fields in this assignment.

A separately Designer-managed UserControl/panel is a **reserved alternative for a future Rob/Priya decision**, not part of this assignment. Likewise, full code-generated layout, card replacement, and full Form1 reconstruction are not authorized.

## 2. Required preparation and existing evidence

1. Read the applicable `AGENTS.md`, project `HANDOFF.md`, latest shared `Shared Notes/Handoff.md`, and this entire assignment. Review the already published December 11 Designer acceptance, two-phase reconstruction, standalone field PoC, SiteCardGrid loader, and A–C diagnostic reports. Verify repository, branch, baseline commit, and protected dirty worktrees; preserve recorded hashes and artifacts.
2. Reuse prior observations; do not rerun an entire known matrix:
   - **Standalone success:** An isolated `net10.0-windows` VB WinForms Designer PoC successfully saved, closed, reopened, and independently selected the six `NullableDatePicker` fields, two `CompleteBorderComboBox` fields, and eight labels. That success does **not** prove full Form1 acceptance.
   - **Actual Form1 destruction:** The first saved actual Form1 copy lost construction/parenting for **all project-defined control types present**, including both custom combo boxes, seven `DataGridViewNullableCalendarColumn` instances, `RecordedActivityChart`, `SiteInformationEditor`, `SiteCardGrid`, and `ContactCardsEditor`; ordinary WinForms controls survived. Declarations remained. This is broader than repeating-card generation.
   - **One-host A–C blocker:** A fresh isolated Form1 was treated as a generic code item: no **View Designer**, no Designer under **Open With**, and no Designer on `Shift+F7`. `CRM.vbproj` enables WinForms but lacks explicit `Form1.vb` `SubType=Form` metadata. Missing metadata is a hypothesis, not a proven cause of the earlier destructive save.
   - **Dirty-document symptoms:** An original Form1 was marked modified on opening (Undo referenced `txtCompanyQuickSearch.Size`); two separate reconstructed Form1 attempts later displayed unexpected `Save changes ... Form1.vb*` prompts following reopen. These prompts and actual disk rewrites must not be conflated. **Two older VS windows remain at untouched prompts** and must not be interacted with.
   - **Card-generation evidence:** `SiteCardGrid` does not construct repeating cards in its constructor; `ContactCardsEditor` requires a non-null runtime data source to create repeating cards; `SiteInformationEditor` has no repeating-card generator. Do not blame card generation without new evidence.
3. Relevant external leads to evaluate, not assume: [WinForms design-time `LicenseManager.UsageMode` issue #10960](https://github.com/dotnet/winforms/issues/10960) and [Windows Forms Designer verbose-logging documentation](https://learn.microsoft.com/en-us/visualstudio/ide/configure-windows-forms-designer-options). The current Form1 constructor calls two startup preflight methods **before** `InitializeComponent()` and checks `LicenseManager.UsageMode` **after** it. Inspect this sequence; do not presume it executes a harmful path in the actual Designer.

## 3. Phase A — recognize Form1 and examine the design-time boundary

**A1 — Read-only first.** Inspect the current project file, form partial classes, generated attributes, file nesting, designer selection metadata, prior loader/ActivityLog/WinForms Designer logs, design-time type and assembly resolution, and the previously captured modified-on-open evidence. Compare Form1 with working designable forms in this project. Identify exactly what existing logs prove and what is merely suspected.

**A2 — One conditional metadata trial.** Only if A1 makes the missing form subtype a specific plausible explanation for the **Designer-entry blocker**, create **one fresh disposable non-Git Form1 copy** outside protected worktrees. Preserve a before snapshot. Add only the minimum `Form1.vb` `SubType=Form` project metadata in that copy, without changing other metadata, dependencies, source behavior, or the actual recovered candidate. Attempt **one fresh Visual Studio 2026 Designer opening**. Record the context menu/editor behavior, changes to the in-memory modified indicator, verbose diagnostics where safely available, and the before/after on-disk hashes. Do **not** save a loaded Form1 during Phase A.

**A3 — Meaningful baseline gate.** Opening the graphical Designer alone is **not** a pass. Before considering Phase B, the full Form1 design-time representation must visibly contain the existing project-defined controls, with valid design-time type resolution and parent relationships; no relevant unresolved loader/type errors, unexpected loss, or unexplained dirty-on-open state may be ignored. Confirm whether Form1's constructor/preflight/design-time guards execute safely using available evidence; do not run CRM operational startup to find out.

**A disposition:**
- If a specific root cause is established sufficiently from evidence, document it and **STOP**, without implementing a fix.
- If Form1 cannot enter Designer mode or its design-time representation is still incomplete/unsafe, mark **BLOCKED or FAIL**, preserve the first failure, and **STOP**. Do not force an editor, repair the original, retry, or proceed to Phase B.
- If the gate is genuinely satisfied but root cause is still unproven, proceed to the single conditional Phase B. Explain why this is a meaningful new experiment rather than a repetition.

## 4. Phase B — one small direct-on-Form1 field experiment, only after Phase A passes

Use a **fresh, independent, disposable non-Git copy of the intact recovered Form1**, carrying forward only the minimum proven-safe Phase A metadata if necessary. Keep existing controls, names, parent hierarchy, card functionality, and source logic unchanged. Verify before-save source/resx/project hashes.

Using the actual graphical Designer, add **one `NullableDatePicker`, one `CompleteBorderComboBox`, and two separate labels**, each directly Designer-managed in Form1's existing intended Site area. Assign distinct **temporary diagnostic names**, avoiding any collisions with the eight production field names. Check individual selection, resizing/repositioning, naming, parenting, and property persistence. **Do not** remove or migrate `SiteInformationEditor` or modify data binding/persistence to complete the test.

Perform **one authorized Designer save**, then the required close and reopen, with the following gates:
- Before saving, confirm *every existing project-defined control* is represented and its relationships are correct; otherwise **STOP without saving**.
- Compare before/after `Form1.Designer.vb`, `Form1.resx`, `Form1.vb`, and project metadata, including SHA-256 values and construction/Name/parent/declaration counts. Confirm existing custom controls **and** the four new diagnostic objects survive.
- Verify the diagnostic controls are still independently selectable and resizable after reopening.
- Capture the actual Designer load/save/close errors and in-memory dirty-state/prompt behavior. Unchanged disk hashes **alone** never establish a PASS. If an unexplained `Form1.vb*` save prompt appears, do not dismiss it or call the test a pass.
- Preserve any first failure without repeated saves, repairs, or a second test configuration.

If a critical failure occurs in Phase B, **STOP**. Do not attempt another host configuration, a new project structure, another build-order permutation, or a replacement-control workaround.

## 5. Containment and prohibited changes

- No edits to protected source worktrees, CRM 22.0, existing dirty state, recovered Form1 originals, or operational databases. No live data, settings migrations, mail, Outlook, Graph, FedEx/UPS, shipping or other production integrations.
- No programmatic migration of the eight fields, new composite editor implementation, independent-panel fallback, card replacement, full Form1 rebuild, or any extra investigation outside Phase A/B.
- No protected source commit/push, merge, packaging, deployment, release or promotion. **Documentation-only** publication of sanitized results via the existing established GitHub workflow is allowed.
- Do not interact with the two older Visual Studio windows at retained save prompts. Only close Visual Studio instances Codex opened if they can be closed safely without destroying unresolved state.
- No application runtime tests or actual customer database loading. If a diagnostic build would be needed, report the need rather than silently expanding the assignment; do not build with a Designer open.
- A blocked gate is a valid result. Do not force progress, treat prompts as harmless, or invent additional tests to achieve PASS.

## 6. Reporting and STOP

Report for each Phase A/B step: purpose, preconditions, exact source/baseline, setup, actions, expected result, observed result, PASS/FAIL/BLOCKED/INCONCLUSIVE/NOT RUN, logs, relevant file/line and hash comparisons, and limitations. Separate **observed facts**, **working hypotheses**, and **recommended next decisions**. Indicate whether the direct Form1 design preference appears feasible and what remains unproved.

Publish sanitized results and a documentation-only handoff update through the established GitHub process. Verify what changed and return the documentation commit(s). Preserve all evidence.

**STOP for Rob/Priya review.** No Phase 3 / eight-field implementation is authorized. If this attempt is inconclusive, stop and report; do not unilaterally pivot to the reserved separately designed panel. CRM 22.0 remains daily-use, and CRM 22.1 remains unapproved for release.
