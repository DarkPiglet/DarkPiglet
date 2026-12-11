# CRM 22.1 R5 — ContactCardsEditor A/B Designer check

**Assignment ID:** `CRM221-R5-CONTACT-CARDS-AB-20261211`  
**Status:** Published preparation, NOT EXECUTED; Rob launches Codex separately.  
**Project:** `CRM-22.1-R5-Layout-Fixes`  
**Repository / branch:** `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`

## Objective

Run **one paired comparison**, then STOP. Determine whether the real `ContactCardsEditor` host is a material contributor to the current Form1 WinForms Designer control-loading/dirty-state problem.

- **A:** full recovered Form1, including `contactCardsEditor`.
- **B:** identical Form1 with **only the ContactCardsEditor host instance and its directly dependent Designer initialization/parent linkage omitted**. Keep the type's definition and other controls intact; retain source declarations as necessary. If this requires unrelated Form1 code changes, mocks, or broad null-handling rewrites, report BLOCKED. Do not produce a misleading comparison.

This tests the host's presence in this Form1 context. It does **not** separately test runtime-generated per-contact cards, which normally require a non-null data source.

## Known evidence to reuse

Read repo `AGENTS.md` and `HANDOFF.md`, the authoritative shared handoff, approved governance, and December 11 A–C, first-save, reconstruction, and direct-field diagnostic results. Prior destructive saves removed other unrelated project-defined controls, too. A prior host-free reconstruction still produced an unexpected save prompt. The latest test established that **`Form1.vb` `SubType=Form` fixes Designer entry classification**, but the real form remained dirty on open, and `dgvSites`, `siteInformationEditor`, and `contactCardsEditor` did not appear. These facts already show that ContactCardsEditor alone is not required for *every* observed symptom.

## Exactly two controlled copies

1. Read-only verify the branch and clean application source baseline `4047011e712071ef3c7a38a302df42c568767bf6` (or byte-identical source with documentation-only advancement), protected statuses and existing evidence. Make **two fresh, independent, disposable non-Git copies** from the same source. Exclude `.git`, `.vs`, `bin`, `obj` and operational data.
2. Apply the **same minimal `Form1.vb` `SubType=Form` project metadata** to both copies. Use equivalent Visual Studio 2026 environments/settings. Any needed build must be safe, isolated, equivalent for both copies, and done with Designers closed; no CRM runtime or production-data access.
3. Make only B's defined ContactCardsEditor-host omission. Preserve `SiteCardGrid`, `SiteInformationEditor`, every other project-defined control and column type, `RecordedActivityChart`, all remaining Form1 layout, preflight and design-time logic. Record A/B source diffs and before hashes. If B cannot compile or open without further unrelated changes, mark BLOCKED; do not repair or substitute controls.
4. Open the actual graphical Form1 Designer **once in each separate copy**, preferably fresh Visual Studio processes. In both, record any load exception, Designer log/type-resolution warning, `Form1.vb [Design]*` marker, Undo's first mutation, and visible/accessibility control hierarchy. Confirm that A's **source** constructs/parents `contactCardsEditor` and B's source intentionally does not. **Do not assume A's Designer will render it**: record whether each control actually appears on the surface, including all other project-defined controls and their parents. Distinguish absent rendering from proven type-resolution failure.
5. **Do not save a form with missing expected controls, an unexplained dirty marker, or a loading failure.** Preserve its state and evidence. Still inspect the *other independent copy* even if the first fails: the pair is the experiment. If a copy is genuinely intact and clean, allow at most **one** isolated Designer save, close, and reopen for that copy, comparing Designer/resx/project/source hashes and construction/name/parent/declaration counts. Stop that copy at its first anomaly. No second save, extra configuration, repeated matrix, or forced editor.

## Decision table

| A vs B | Supported conclusion |
|---|---|
| A fails, B intact and clean | Contact host **contributes to this particular Designer outcome**; specific mechanism not established. |
| Both fail similarly | Contact host is **not necessary** for the shared failure; other contributory effects are not ruled out. |
| Both pass | Earlier failure was not reproduced; **inconclusive** for the original cause. |
| Different failures, invalid B, environment mismatch | **Inconclusive/BLOCKED**; do not infer causation. |

Document exact observations, limitations and the strongest supported conclusion. Do **not** promise this single comparison proves every possible card effect. A clean source hash alone is not a Designer PASS.

## Scope, protection and reporting

Only disposable scratch source can change. Preserve all protected worktrees and recovery data. **Do not touch the two older unresolved Visual Studio save-prompt windows or the newer unsaved dirty diagnostic Designer.** No database, customer records, Graph/email/shipping, main-source edit/commit, eight-field migration, card replacement, panel fallback, broad diagnosis, merge, package or deployment.

Report both tests with purpose, preconditions, steps, expected/actual result, PASS/FAIL/BLOCKED/INCONCLUSIVE, source delta, logs, before/after hashes, control inventory, dirty prompts, protected-state status and any VS instances left open. Publish only sanitized result documentation through established GitHub workflow; verify the documentation commits. **STOP for Rob/Priya review.** This assignment grants no follow-up investigation or redesign. CRM 22.0 remains daily-use; CRM 22.1 is not approved for release.
