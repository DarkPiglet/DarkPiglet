# CRM 22.1 R5 — Narrow SiteCardGrid / Visual Studio Designer loader investigation

**Assignment ID:** `CRM221-R5-SITECARDGRID-DESIGNER-CAUSE-20261211`  
**Prepared:** December 11, 2026 (America/Los_Angeles)  
**Status:** PREPARED; Codex execution begins only when Rob starts a **new chat in his existing `CRM-22.1-R5-Layout-Fixes` Codex project** with his normal three-paragraph instruction. Publication is not execution.  
**Repository:** `DarkPiglet/Weekly-Logger-Search-Application`; designated branch `crm-22.1-r5-manual-layout-fixes`.  
**Authority:** Read-only inspection of relevant CRM source and prior test evidence; bounded repeatable Visual Studio 2026 Designer tests and scratch-only code changes **outside all CRM repositories/worktrees**; sanitized documentation-only reporting. This supersedes the previous investigation's STOP **only for this newly authorized isolated diagnostic**, not for Form1 recovery or implementation.

## 1. Decision and exact question

Rob wants fixed, non-repeating WinForms controls maintained in the Visual Studio Designer by default. Site-card rows and repeating contact cards may remain generated programmatically where necessary. Recreating Form1 manually may be faster in the short term, but the current designer failure must be understood or bounded so it does not recur.

**Find the smallest reproducible trigger for the Designer failure when the real `dgvSites As SiteCardGrid` host is introduced.** Discriminate, with actual controlled results rather than assumptions, among: (a) custom `SiteCardGrid` design-time behavior/type resolution; (b) a Visual Studio ProjectWatcher/reload/dependency-count error triggered by building or project changes while the Designer is open; and (c) an interaction of these factors. If the platform's internal root cause cannot be proven safely, document the minimum trigger and evidence-backed workaround hypothesis. **Do not implement a workaround in production.**

## 2. Retain the existing facts; do not repeat completed work gratuitously

Read `AGENTS.md`, current CRM `HANDOFF.md`, current shared `Shared Notes/Handoff.md`, the approved governance rules, and the prior [December 11 disposable Designer PoC report](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-11-crm221-r5-form1-disposable-designer-poc-result.md).

- **Stage A PASS:** six actual `NullableDatePicker` fields, two actual `CompleteBorderComboBox` fields, and eight individual labels survived actual Designer save/close/reopen/second save with identical final Designer/resx hashes and a clean Debug build.
- **Stage B FAIL:** a real `SiteCardGrid` host was inserted; its first Designer save, structural check and Debug build passed. **Subsequent Designer close** produced `BasicDesignerLoader.DependentLoadComplete - _loadDependencyCount is 0`, `System.InvalidOperationException`, and a `ProjectWatcher...RecreateDesignerSessionAndReloadDesignerAsync` stack path. The failing Designer/resx files did **not** change during that close.
- **Stage C NOT RUN:** `ContactCardsEditor` was deliberately not tried after Stage B.
- Separate property-grid `Properties/GetValue` null-reference diagnostics occurred in both A and B; they are **not independently proven causal**. The build-before-close sequence is a **hypothesis to test**, not an established cause.
- Prior controlled recovery's 17/17 focused tests and successful child-control Designer cycle are historical evidence, not evidence that the real Form1 save works.

Verify source/branch/worktree identity and protect the detached recovery worktree and all its uncommitted state. The prior PoC scratch folder and evidence are **preserved first**, not repaired or reset in place. Check exact copied `SiteCardGrid.vb` dependencies, constructor/design-time side effects, root namespace, project references and the Visual Studio/SDK versions before running any GUI experiment. The real class inherits `DataGridView`; do not assume its custom drawing code causes a design-loader exception.

## 3. Minimum discriminating experiments

Use clean, **separately snapshotted disposable scratch copies** outside CRM repositories, with the original actual custom-control source and dependencies unchanged unless a later expressly allowed scratch-only isolation variant is justified. Use the **real Visual Studio WinForms Designer**, not only builds, unit tests, reflection, synthetic XML, or code review. Keep the known-good eight-field Form1 baseline when safely reproducible; reuse existing Stage A evidence instead of needlessly rebuilding it. Use no operational databases, site records, external services or production paths.

Control all other variables, especially type, host name, same-project/reference relationship, source identity, whether the Designer is open during a build, and the **order** of build/save/close/reopen.

| ID | Controlled case | Distinguishing evidence |
|---|---|---|
| D1 | Baseline Form1 + **plain `DataGridView`** in place of the Site host; Designer save/close/reopen/second save, **without building while Designer is open**. | Establish clean plain-grid behavior; reuse an equivalent proven baseline if available. |
| D2 | Equivalent fresh baseline + **unchanged real `SiteCardGrid`**; save and **close/reopen before any build**; second save and hashes, then build with Designer closed. | Determine whether the actual class fails independently of live-Designer build/reload. |
| D3 | Equivalent plain-grid scratch form; reproduce prior **build while Designer is open**, then close/reopen. | Determine whether the ProjectWatcher/reload path can fail without `SiteCardGrid`. |
| D4 | Equivalent real-`SiteCardGrid` scratch form; reproduce the exact **first save → Debug build with Designer open → close** sequence from Stage B. | Determine whether the original failure is reproducible and depends on build timing, real type, or their interaction. |

Run the least duplicative ordering justified by prior evidence. A new variant must be isolated from any failed Designer session; do **not** repeatedly save a failing state. For each attempted case record the ordered actions and timestamps, Visual Studio Designer/ProjectWatcher output and full relevant error stack, installed VS/SDK/target versions, exact pre/post `Form1.Designer.vb` and `Form1.resx` SHA-256 and diff, and construction/`Name`/parent/`Friend WithEvents` counts. A clean build is not a Designer PASS; a failure after close is not proof the class is defective.

If D1–D4 isolate the actual class and still leave a meaningful ambiguity, allow **at most the smallest useful follow-up contrast** in a *fresh, clearly labeled scratch-only copy*: a trivial `DataGridView` subclass versus the unchanged `SiteCardGrid`, followed only if useful by a carefully controlled constructor/override or same-project-versus-referenced-assembly comparison. Keep actual-class results separate from modified/stand-in results. **No large combinatorial matrix, broad refactor, arbitrary retries, VS installation changes, or registry/permission changes.** If a decisive contrast cannot be executed safely, report it as BLOCKED/NOT VERIFIED.

Preserve evidence from the first failure of **each** isolated condition. A failed condition does not prohibit the next independent authorized safe comparison. Stop the affected run on unsafe constructor, unexpected protected write, unexplained destructive Designer rewrite, missing type, uncontained side effect, or unavailable actual Designer. Do not convert an unexplained fail into PASS after a retry.

## 4. Outcome, stopping point and required report

Conclude with one of: **(1) reproducible minimal trigger with evidence**, **(2) bounded design-host interaction with competing explanations and a proposed next discriminating check**, or **(3) no safe reproducibility / BLOCKED with precise missing evidence**. Attribute a root cause only when the evidence distinguishes it from the alternatives; a `ProjectWatcher` stack frame alone or a `SiteCardGrid`-only reproduction does not prove the underlying defect.

Produce a compact evidence table for D1–D4 (ID, purpose, preconditions, exact steps, expected, actual, PASS/FAIL/BLOCKED/NOT RUN, notes/evidence), a dated error/event timeline, source and snapshot identities/hashes, a clear conclusion with confidence, and **one smallest subsequent recommendation** (e.g., Designer usage practice, specific control design-time adjustment, or a separate platform/version check) **for Rob/Priya approval only**. Keep potentially sensitive logs/paths sanitized. Confirm existing repo/worktrees/production data remain unchanged; do not claim checks that were not run.

Even a scratch PASS does not authorize Option B, a Form1 rebuild, or actual CRM Designer save. Real Form1 Designer acceptance, SiteCardGrid painting/selection, ContactCardsEditor lifecycle, date NULL/load/save/reload, dropdown defaults, navigation, 100/125/150% DPI, Release build and full regression remain **NOT RUN** by this investigation.

## 5. Non-negotiable boundaries and handoff closeout

**Do not open/save/modify the real CRM Form1 or its Designer/resx, any protected CRM worktree or operational/test application source, any SQLite data/schema, master/USB/Z: file, Graph/Outlook/email or other integration.** No Option B migration, production fix, Designer rewrite, package, merge, deployment or promotion. All diagnostic source edits, if any, are restricted to disposable scratch copies. CRM 22.0 remains daily-use.

Report findings in Codex first; documentation-only commit/push to the designated project investigation report and the two authoritative handoffs is allowed **only after verifying exact repo/branch/path and the proposed diff contains no operational source/data**. Independently refetch published documentation; if unsafe, report locally without publishing. Stop after the bounded conclusion and sanitized evidence; any actual application correction requires Rob's later authorization. Rob's normal three paragraphs are unchanged.

## 6. Completed review loop on this handoff (preparation, not test execution)

**Logic:** Separate type-specific failure from Designer build/reload timing; preserve Stage A PASS and Stage B diagnostic wording; do not presume cause.  
**Efficiency:** Four discriminating cases, conditional minimal follow-up only, independent scratch snapshots; no broad rebuild or repetitive baseline testing.  
**Safety:** Explicit scratch-only edits and protected-state boundaries, first-failure retention, independently authorized next tests, separate implementation gate.  
**Verification:** Actual VS Designer events and sequence, hashes, structural counts, diagnostics, counterexamples; distinguish build PASS from Designer PASS.  
**Loop-against-loop:** Checked that the review itself does not demand unnecessary tests, authorize production writes, suppress contrary evidence, or turn a suspected cause into fact. **Result: ready as a bounded investigative handoff; not executed.**

## 7. External Microsoft/WinForms evidence located after preparation (read as leads, not diagnoses)

A December 11, 2026 web check found relevant upstream reports. **No known upstream issue was verified as the exact cause of CRM's VS 2026 18.12.2 failure**, and no fix is preapproved.

- [dotnet/winforms #11749](https://github.com/dotnet/winforms/issues/11749) and [#12297](https://github.com/dotnet/winforms/issues/12297) both contain the exact `BasicDesignerLoader.DependentLoadComplete - _loadDependencyCount is 0` log message, but have **different preceding causes** (designer-server launch/namespace conflict in #11749; mismatched framework/dependency loading in #12297). Thus treat that log line as a **downstream symptom until earlier diagnostics prove otherwise**.
- [dotnet/winforms #13974](https://github.com/dotnet/winforms/issues/13974), reported for VS 2026, describes a `DesignToolsServer` file lock during rebuild with a custom control. This motivates D2-versus-D4 build-while-open comparison, but the reported case had `MSB3026` build warnings whereas the CRM scratch build **succeeded**. Record assembly locks if visible; do not claim this is the same failure.
- [dotnet/winforms #8327](https://github.com/dotnet/winforms/issues/8327) describes an **older** out-of-process Designer type-loading regression in which a referenced custom control could disappear from the design surface. Different Visual Studio version and error; relevant only to cautious type/assembly-resolution verification.
- [Microsoft WinForms Designer troubleshooting](https://github.com/dotnet/winforms/blob/main/docs/designer/troubleshooting.md) documents verbose log collection under **Tools → Options → Windows Forms Designer → General → Logging Level**, then the Visual Studio Output window. Use this built-in diagnostic in the scratch environment if available.
- [Microsoft's OOP Designer serialization note](https://github.com/dotnet/winforms/blob/main/docs/designer/modernization-of-code-behind-in-OOP-designer/modernization-of-code-behind-in-oop-designer.md) explains Roslyn-backed `Form1.Designer.vb` regeneration can produce one-time formatting/code churn; **deleting control construction/parent links is not to be dismissed as normal churn**.

**No scope expansion:** These are investigation references only. Run the same minimum D1–D4 contrasts, check the **first error before the loader's terminal message**, and distinguish custom type loading, design-server assembly issues and open-Designer rebuild/reload. Do not modify Visual Studio installation, system security, cache, project framework, or any CRM source; any optional scratch-only diagnostic must remain inside Section 3's limits.

**Post-addendum review:** External issue matches are contextual, not proof. The original control/timing comparison remains the minimum useful test. Earlier safety and stopping rules remain unchanged. Publication of this addendum does **not** launch Codex.

## 8. Public-reporting gap and reproducibility requirement

Only a few related upstream reports were found in the initial web search. **That does not establish the failure is rare, new, or limited to CRM**: public issue titles, diagnostics, Visual Studio versions, and reporting practices vary; the same terminal loader message can follow different earlier errors. Do not assume an unreported Visual Studio defect or an application-code defect.

In the scratch-only tests, preserve the **first error before** `DependentLoadComplete`, ordered timestamps for Designer open/save/build/close/reload, Visual Studio Output/Designer diagnostics and relevant assembly/load/build messages, exact VS + SDK + target-framework versions, control assembly/reference context, affected source/resx diffs and hashes, and the smallest repeatable action sequence. Clearly identify which conditions reproduce, do not reproduce, or remain untested. If possible within the authorized disposable scope, describe a **sanitized minimal reproduction** that another developer could follow; redact user/environment specifics. Note where diagnostics are missing and what would be needed to distinguish platform versus application causes. **Do not file an external bug report or upload code/logs without Rob's separate approval.** This is evidence preparation only and does not expand the original D1–D4 test matrix.
