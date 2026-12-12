# CRM 22.1 R5 — Why does Form1's Designer omit existing controls? (Evidence-only analysis)

**Assignment ID:** CRM221-R5-FORM1-MISSING-CONTROLS-CAUSE-20261211  
**Status:** Published handoff; execution not started  
**Codex project:** CRM-22.1-R5-Layout-Fixes  
**Source repository/branch:** DarkPiglet/Weekly-Logger-Search-Application / crm-22.1-r5-manual-layout-fixes  
**Authority:** Rob's December 11 decision to ask the central question directly, **without another test**.

## 1. One question to answer

**Why does the Visual Studio WinForms Designer fail to display or represent some project-defined controls on Form1 even though the intact Form1.Designer.vb source contains their creation, names, properties, parent relationships, and declarations?**

Determine whether the already captured source and diagnostics establish an actual cause. **Do not presume that absence from the rendered/accessibility hierarchy proves that a constructor failed or a control was never instantiated.** If a cause cannot be proven, say so plainly, identify the strongest supported explanation, and identify the *specific* missing evidence needed to decide. Do not gather it under this assignment.

This is an **analysis-only assignment**. It does not authorize investigation by experimentation, repair, UI layout changes, or another Designer attempt.

## 2. Existing evidence: start here, not with new tests

Read repository **AGENTS.md**, repository **HANDOFF.md**, the authoritative **Shared Notes/Handoff.md**, and the previously published reports. Use the existing Codex conversation's prior observations where available, but **cross-check claims against the committed reports and source**; do not rely on a possibly truncated chat history as the sole record.

Core reports in Shared Notes:
- [Latest ContactCardsEditor A/B comparison](2026-12-11-CRM221-R5-ContactCardsEditor-Designer-AB-comparison-result.md).
- [Form1 entry recognition and direct-field Phase A](2026-12-11-CRM221-R5-Form1-direct-fields-Designer-diagnostic-result.md).
- [Form1 serialization A–C investigation](2026-12-11-CRM221-R5-Designer-serialization-diagnostic-result.md).
- [Controlled Form1 first-save acceptance](2026-12-11-CRM221-R5-controlled-Form1-Designer-acceptance-result.md).
- [Controlled two-phase reconstruction](2026-12-11-CRM221-R5-controlled-Form1-reconstruction-two-phase-result.md).
- Earlier standalone eight-field Designer proof of concept and retained diagnostics, as referenced from the authoritative handoffs.

Facts already established:
1. Adding Form1.vb **SubType=Form** metadata in a disposable copy restored the graphical Designer **entry classification**, but **did not** produce an intact, clean Form1 Designer load.
2. Actual Form1 Designer loads immediately showed **Form1.vb [Design]\***, with first Undo **Change txtCompanyQuickSearch.Size**. The rendered and accessibility hierarchies omitted **dgvSites**, **siteInformationEditor**, and **contactCardsEditor** despite their presence in intact Designer source. No load-error banner appeared. The files had not yet been saved.
3. A prior isolated **first Designer save** removed initialization/parenting for these and additional project-defined controls, including CompleteBorderComboBox, DataGridViewNullableCalendarColumn, and RecordedActivityChart, while leaving their declarations. Ordinary WinForms controls survived. This documents destructive **save output**, not the preceding root cause.
4. In the controlled **A/B comparison**, Form1 with and without the ContactCardsEditor host failed similarly. The host is **not necessary for that reproduced failure**; other contributory effects are not ruled out.
5. Standalone individual-field design succeeded, but this **does not demonstrate reliable integration into Form1**. Host-free reconstruction still encountered an unexplained save prompt on final close.
6. Earlier static inspection found **Form1.New() preflight calls before InitializeComponent()**, while its **LicenseManager.UsageMode** design-time guard occurs after initialization. Their contribution is **a lead, not a proven cause**.

## 3. Required analytical method

Using **read-only** inspection of existing source, reports, retained logs/screenshots (if already accessible), and relevant documented Visual Studio/WinForms behavior:

- Trace the design-time path from recognizing Form1 through constructor/preflight work, InitializeComponent, control-type resolution, creation, naming, parent additions, and Designer representation. Identify the exact evidence for each step; do not claim to have observed runtime execution when only static code or a screenshot exists.
- Compare ordinary controls that appear with project-defined controls missing from the Designer. Include the unrelated project-defined columns/chart from the destructive save; do not treat Contact cards as the sole suspect.
- Separate **(a) Designer entry recognition**, **(b) missing/unrepresented controls on load**, **(c) automatic dirty state / search-field resizing**, and **(d) destructive serialization when saved**. Explain whether evidence connects any of these causally, rather than assuming all share one cause.
- Assess plausible mechanisms, including design-time preflight, project-defined type loading, Designer compatibility, parent/visibility hierarchy, and metadata. **Exclude or downgrade explanations contradicted by the existing tests.** An acknowledged upstream bug must not be declared the cause without matching evidence.
- Do not prescribe another redesign as a fix. The specific issue to answer is **why the existing form fails during Designer loading**.

## 4. Deliverable: answer first, with evidence and uncertainty

Begin the result with **one direct answer**, using exactly one classification:

- **CAUSE ESTABLISHED:** Give the precise cause, a short causal chain, and source file/line or captured diagnostic that makes it demonstrable.
- **CAUSE NARROWED, NOT ESTABLISHED:** State the strongest supported mechanism, what tests exclude, why it cannot yet be proved, and the **smallest missing decisive evidence**.
- **INSUFFICIENT EVIDENCE:** State what cannot be determined and precisely why.

Then supply a compact evidence matrix distinguishing **confirmed observation**, **inference/hypothesis**, and **contradicting evidence**, with links/paths to the existing reports and specific file/line locations where available.

Explicitly answer: **Can the existing Codex work and evidence resolve the question without another test?** If not, identify at most the most decision-relevant missing observation and **do not perform or authorize its collection**.

Do not confuse a source declaration, Designer visibility, actual object instantiation, and code serialization. Report remaining uncertainties honestly. Conclude with **STOP for Rob/Priya review**, not an implementation plan.

## 5. Strict execution boundaries

- **No new tests of any kind**; no new sample projects, disposable copies, A/B runs, repro attempts, builds, debug sessions, Designer openings/saves/closures, modified-document prompt actions, or UI automation.
- Do **not** touch the five preserved dirty/prompt Visual Studio diagnostic windows. Do not alter them or infer they can safely be dismissed.
- No application/test source changes; no project metadata change; no control creation, removal, reconstruction, migration, layout adjustment, fallback panel, card replacement, or production feature work.
- No access to operational databases, customer data, email, Microsoft Graph, or shipping integrations.
- Only **read-only existing evidence** and **sanitized documentation results** are permitted. If reporting is required by AGENTS.md, update the project and shared handoff documents through the established **documentation-only** GitHub workflow and verify commits; do not commit application code, merge, package, or deploy.
- CRM 22.0 stays the daily-use application. CRM 22.1 remains unapproved. All later experiments or corrections require separate Rob/Priya authorization.

**Mandatory STOP after the evidence-based answer.**
