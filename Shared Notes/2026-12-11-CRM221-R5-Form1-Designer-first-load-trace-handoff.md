# CRM 22.1 R5 — Existing Form1 Designer first-load trace (one attempt)

**Assignment ID:** CRM221-R5-FORM1-FIRST-LOAD-TRACE-20261211  
**Status:** Handoff published; Codex has **not** run this assignment  
**Codex project:** CRM-22.1-R5-Layout-Fixes — continue existing conversation  
**Source:** `DarkPiglet/Weekly-Logger-Search-Application`, branch `crm-22.1-r5-manual-layout-fixes`  
**Rob's authorization:** December 11, 2026: load the existing Form1 and trace the failure. This supersedes the earlier investigation STOP **solely for the diagnostic below**, not for repairs, additional tests, or implementation.

## The one question

**During the first actual Visual Studio WinForms Designer load of existing Form1, what is the earliest directly evidenced failing operation that causes the project-defined controls to be absent from the Designer's model?** Determine where the path breaks if evidence permits: type/assembly resolution; constructor invocation/completion; designer component-container registration; naming/parent addition; or surface representation. Do not equate invisibility with non-instantiation. Keep the automatic dirty state (`txtCompanyQuickSearch.Size`) and destructive save distinct unless a captured trace connects them.

## Preflight: reuse evidence and protect source

1. Read the complete current shared `DarkPiglet/DarkPiglet:main/Shared Notes/Handoff.md`, project `HANDOFF.md`, `AGENTS.md`, this handoff, and the latest [causal analysis result](2026-12-11-CRM221-R5-Form1-Designer-missing-controls-causal-analysis-result.md). Reuse the recorded A/B, direct-fields, serialization, and SiteCardGrid findings. The cause was **NARROWED, NOT ESTABLISHED**; do not repeat those experiments.
2. Verify the previously pinned protected Form1 recovery baseline `4047011e712071ef3c7a38a302df42c568767bf6`. Work only in **one new isolated, disposable non-Git copy** of that exact baseline. Record source/branch/copy identity and pre-load hashes of `Form1.vb`, `Form1.Designer.vb`, `Form1.resx`, and project metadata. No interaction with the protected worktree/recovery, historical/USB/Z databases, customer data or external services.
3. If needed to enter the graphical Designer, make only the previously validated **`Form1.vb` `SubType=Form`** project metadata adjustment **in that disposable copy**; record it and no other changes. This fixes only entry classification. STOP if source identity, isolation, or safe Designer entry cannot be verified.
4. The **five previously preserved Visual Studio dirty/prompt windows** are off-limits. Do not switch to them, click their dialogs, close them, save/discard, or terminate their processes. Use a separately identifiable Visual Studio 2026 instance. If a new instance cannot be isolated safely, STOP before opening Form1.

## One instrumented first load

1. **Before opening Form1**, enable the documented out-of-process WinForms Designer **Verbose** logging in **Tools > Options > Windows Forms Designer > General > Logging Level** (menu may vary by installed VS build). Record the prior setting. Prepare **Output > Windows Forms**; if a Visual Studio activity log can be captured from this separate process without disturbance, it may supplement the main log. Record exact VS build/target framework, timestamps, and any identifiable `DesignToolsServer.exe` process. References: [Microsoft Designer settings](https://learn.microsoft.com/en-us/visualstudio/ide/configure-windows-forms-designer-options) and [WinForms troubleshooting guide](https://github.com/dotnet/winforms/blob/main/docs/designer/troubleshooting.md).
2. Open the **unchanged existing Form1** in the disposable copy's graphical Designer **exactly once**. Capture the complete relevant first-load log interval, earliest warnings/exceptions, any stack traces, messages and timestamps, Designer error banner, immediate dirty state, and missing-control hierarchy. Read (but do not invoke) the first Undo entry only if doing so leaves state unchanged. Do not mistake a later close/save prompt for the load failure.
3. Correlate any first-load diagnostics with **ordinary controls that render** versus project-defined components: `SiteCardGrid`/`dgvSites`, `SiteInformationEditor`, `ContactCardsEditor`, `CompleteBorderComboBox`, `DataGridViewNullableCalendarColumn`, and `RecordedActivityChart`. For resolution, construction, registration, parenting and representation, say **OBSERVED / NOT OBSERVED / NOT DETERMINABLE**. The source's `New` and `Controls.Add` calls prove intent, not execution; accessibility omission proves non-representation, not absence of construction.
4. A limited managed-debugger inspection of the **unambiguously identified current DesignToolsServer process** is permitted only if it can be done in this same session without a second Form1 load, source change, or interference. A post-failure attachment cannot retroactively establish an earlier call path. **Do not start a second test to obtain a deeper trace.**
5. **Never save** the Designer, even if the document looks intact or prompts for changes. Do not Undo, resize, edit controls, regenerate source, explicitly rebuild/clean, clear caches, reset VS, update dependencies, repair code, or retry. Do not launch CRM, open databases, or access Graph/email/carrier integrations. If the new Designer presents a save/discard prompt on closing, leave it untouched and report that window's identity/state; never force-terminate.
6. Verify final hashes of disposable and protected source/Designer/resource files (only the explicitly permitted disposable project metadata difference is acceptable). Report any unexpected change as FAIL/STOP without correction. Keep raw trace files local if they contain private or machine details; publish only redacted diagnostic excerpts.

## Report and mandatory STOP

Begin with one of:
- **CAUSE ESTABLISHED** — identify the first failing operation and the exact timestamped exception/call stack or equivalent direct evidence tying it to missing project-defined controls.
- **CAUSE NARROWED, NOT ESTABLISHED** — explain precisely which earlier alternatives the trace excludes and the **single most decisive remaining missing observation**.
- **TRACE NOT DECISIVE / BLOCKED** — explain why the capture did not identify the initial failure.

Include an evidence table separating observations, inference, and unknown; log origin/timestamps; VS build/process identity; statuses for custom versus ordinary controls; dirty state; source hashes and window/prompt disposition. Explicitly answer the original **WHY** question, or state it remains unanswered. Verbose logging may not expose internal constructor/container events; do not invent what it cannot prove.

Publish a sanitized result and update **current project/shared handoffs** per `AGENTS.md` after the attempt; verify publication and commit identity, then **STOP for Rob/Priya review**. Only documentation commits are permitted. No second Designer opening, A/B comparison, layout revision, Contact-card removal, UserControl rewrite, repair, migration, merge, package, release, deployment, or database work. CRM 22.0 remains daily use; CRM 22.1 remains unapproved.
