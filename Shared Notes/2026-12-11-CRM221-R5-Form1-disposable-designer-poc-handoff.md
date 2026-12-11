# CRM 22.1 R5 — Disposable Form1 Designer serialization proof of concept

**Assignment ID:** `CRM221-R5-FORM1-DESIGNER-POC-20261211`  
**Prepared:** December 11, 2026 (America/Los_Angeles)  
**Status:** PREPARED — **await Rob's separate Codex launch**; publication is not execution.  
**Execution context:** Rob's existing `CRM-22.1-R5-Layout-Fixes` Codex project; repository `DarkPiglet/Weekly-Logger-Search-Application`, designated branch `crm-22.1-r5-manual-layout-fixes`.  
**Authority:** A *single disposable, isolated VB.NET WinForms Designer proof of concept*, with local source edits/build/actual Designer save/reopen **only inside that disposable test folder**. Read-only inspection of CRM source and protected recovery evidence is allowed. **No production CRM Form1 implementation, recovery continuation, or source migration is authorized.**

## 1. Purpose and fixed distinctions

Answer the narrowly defined question: **Can a newly created Form1, built with the same Visual Studio 2026/WinForms toolchain, reliably retain six individually Designer-owned nullable Site date controls, two individually Designer-owned Site dropdowns, and the two fixed custom host instances across actual Designer saves, closes, and reopens?** Distinguish a bad legacy Form1/Designer surface from design-time type loading or serialization faults. Do not infer that the original Form1 is fixed if a small form passes.

Rob's fixed fields *outside the grids* must be selectable, moved, and resized independently in Form1 Designer, with independent Designer-managed labels:

| Fixed field | Stable instance name | Type |
|---|---|---|
| Last Follow Up | `dtpLastFollowUp` | `NullableDatePicker` |
| Last Pickup | `dtpLastPickup` | `NullableDatePicker` |
| Last Box Order | `dtpLastBoxOrder` | `NullableDatePicker` |
| Last Return | `dtpLastReturn` | `NullableDatePicker` |
| Last Ship Label | `dtpLastShippingLabel` | `NullableDatePicker` |
| Posters Sent | `dtpPostersSent` | `NullableDatePicker` |
| Receiving | `cmbReceiving` | `CompleteBorderComboBox` |
| Preferred Carrier | `cmbPreferredCarrier` | `CompleteBorderComboBox` |

`NullableDatePicker` is **not** equivalent to an ordinary `DateTimePicker`; preserve its blank/unchecked `DateText` and clear semantics. The combos' valid values/defaults are Receiving = Boxes/Labels (default Labels), Carrier = FedEx/UPS (default FedEx). No persistence test or modification is required for this Designer-only PoC.

**Preserve both dynamic systems:** `dgvSites` is the fixed `SiteCardGrid` *host* whose site-card rows/painting remain programmatic; `contactCardsEditor` is the fixed `ContactCardsEditor` *host* whose repeating Contact cards/bindings remain programmatic. Do **not** convert the rows or cards to static Designer controls, or remove/rewrite their production logic.

## 2. Required source and environment preflight — no writes to existing CRM worktrees

1. Read applicable `AGENTS.md`, CRM `HANDOFF.md`, current shared `Shared Notes/Handoff.md`, [approved governance](https://github.com/DarkPiglet/DarkPiglet/blob/main/Development%20Governance/Approved-Rules.md), [December 11 feasibility result](https://github.com/DarkPiglet/DarkPiglet/blob/main/Shared%20Notes/2026-12-11-CRM221-R5-Form1-standalone-controls-feasibility-result.md), and [December 11 controlled Designer recovery outcome](https://github.com/DarkPiglet/DarkPiglet/blob/main/Shared%20Notes/Handoff.md). This PoC supersedes prior STOP **only for the isolated experiment**; all prior recovery STOP/protections remain.
2. Read-only verify actual local repository identity, designated branch, commit, status, and the unchanged existing worktrees. Clean source baseline is `4047011e712071ef3c7a38a302df42c568767bf6`. The detached `crm-r5-designer-recovery-20261210` remains protected, with prior uncommitted work. Do not switch/reset/stash/clean/commit or run the Designer in any existing CRM checkout.
3. Identify and inspect the exact baseline `NullableDatePicker`, `CompleteBorderComboBox`, `SiteCardGrid`, and `ContactCardsEditor` definitions, required direct dependencies, project target/framework/style, and their constructors for design-host side effects. Do not open a potentially unsafe Designer or execute code capable of reaching live databases, network, production settings, reports, or email. If safe fidelity cannot be established, mark **BLOCKED** with concrete evidence rather than using stand-ins and claiming success.
4. Select **one new disposable local directory outside all existing repositories/worktrees and operational data folders**. Document it. Copy only source/dependencies essential to reproduce the actual custom control behavior into a *new* VB.NET WinForms scratch project with the same applicable project style/framework/toolchain. No new Git branch/worktree; no app source edits. Record any PoC-only adaptation and its limits. Do not make a counterfeit `SiteCardGrid` or `ContactCardsEditor` and count it as an actual-host PASS.

## 3. One bounded diagnostic experiment — stop at first failure

**Stage A — eight standalone fields.** In the disposable scratch project create a fresh Form1 through the actual Visual Studio 2026 WinForms Designer, using the eight named custom field controls and eight separately selectable labels as individual Form1 children. Keep their stable names and sane tab order. Build the scratch project. Record hashes and relevant `Form1.Designer.vb`/`Form1.resx` source snapshots before a save. In Designer, verify the controls are present/selectable, move or resize one date and one combo, save, close Designer, reopen, inspect again, save a second time, and inspect exact diffs/hashes after each step. Confirm **all eight** declarations, constructions, parenting and properties survive with no duplicates or unexplained churn. A command-line build, visual rendering, or reopening without saving is **not** a substitute for the actual Designer save/close/reopen gate.

**Stage B — actual Sites host.** Only after A passes, add **one actual** `dgvSites As SiteCardGrid` fixed host in this scratch Form1; do not create production site-card rows or use data. Repeat actual Designer load, save, close, reopen and second save with before/after snapshots and structural checks for eight fields plus this host.

**Stage C — actual Contact host.** Only after B passes, add **one actual** `contactCardsEditor As ContactCardsEditor` fixed host without customer bindings/data. Repeat the same actual Designer tests, verifying all eight standalone fields and both hosts survive. Inspect constructor effects before attempting this step. Stop at the first failure; preserve failing before/after snapshots and exact design-host warnings/errors rather than repeatedly saving or repairing.

If minimal isolated A–C passes, an additional *small, read-only recommendation* may describe what same-project design-time reference/assembly experiment would discriminate a legacy Form1 failure. **Do not migrate, rebuild, open, save, or repair the real CRM Form1** under this assignment.

**STOP / FAIL gates:** missing type/instance, lost declaration/construction/parent link, failed Designer load, unexpected bulk Designer/resx rewrite, unexplained file changes, unsafe constructor behavior, a dependency requiring changes to CRM, data/network side effects, or inability to perform the GUI Designer steps. Restore/undo **only within the disposable scratch project if safe**, retain failure evidence, and stop; do not label a blocked test PASS.

## 4. Evidence and decision output

Provide a concise results matrix with stages A/B/C, exact project/source provenance, Visual Studio version, fresh scratch build result, control inventory, first/second-save and reopen results, relevant file hashes/diffs, warnings/diagnostics, PASS/FAIL/BLOCKED/NOT RUN, and reason for stopping. Compare source/worktree status before/after read-only; do not claim to verify inaccessible local state.

Recommend one next choice **for later approval**:
- All A–C PASS: standalone fields are viable in this scratch setup; propose a *separately authorized* narrow Option B migration of only the eight fields, with production Form1 Designer verification. This result does **not** prove the existing Form1 or broader rebuild is safe.
- A FAIL: investigate the nullable-date/combo control definitions or design-time environment, not a broad Form1 rebuild.
- B/C FAIL: investigate the identified actual host and type-resolution/design-host context before any migration.
- BLOCKED: identify what access/evidence is missing; no simulated PASS or unsanctioned workaround.

Include the later regression requirements without executing them here: real Form1 Designer save/reopen; fresh Release build/focused tests; six NULL/clear/load/save/reload paths with fictional isolated data; both dropdown defaults/domains; unchanged SiteCardGrid painting/selection, ContactCardsEditor lifecycle/bindings/events, dirty-change suppression, navigation, and actual 100/125/150% DPI. These remain **NOT RUN** for this PoC.

## 5. Scope and publication safeguards

Never modify the current CRM Form1/Designer/resx, protected recovered or damaged worktrees, application/test source in any CRM checkout, project resources, schema, master/USB/Z: databases, customer records, production LocalAppData, Graph/Outlook/email/carrier services, or other production integrations. No cleanup of other worktrees, code commit/push/merge, release package, deployment, or production promotion. CRM 22.0 remains daily-use. Do not select a different old handoff because it appears in source history.

Report results in Codex chat first. Prepare a sanitized local Markdown result; documentation-only commit/push to the exact project/shared handoff/report locations is permissible **only if a clean, independently verified, non-destructive documentation workflow is available**, without committing scratch or application code; otherwise leave documentation local and report why. Verify any published files by refetch. STOP at reporting; **Rob must separately authorize any real Form1 changes**.

## 6. Review loop incorporated into this assignment

- **Scope/logic:** Disposable Designer reproducibility is the only executable goal; the eight fixed fields are distinct from the two dynamic host instances and their generated contents.
- **Reliability:** Actual save/close/reopen with before/after diff and a second save; prior 17/17 tests and the child-control Designer pass are historical evidence, not PoC passes.
- **Safety:** Stop on design-time side effects, protected-state changes, missing real types, unknown serializer churn, or missing GUI access. No silent consent to broaden.
- **Efficiency:** One scratch project, incremental A/B/C, first-failure stop; no full Form1 rebuild or premature application migration.
- **Review-of-review:** Even an A–C PASS is not production Designer acceptance; no downstream implementation is implied. No need for special user instruction if this file is explicitly routed at the top of both controlling HANDOFF.md files.
