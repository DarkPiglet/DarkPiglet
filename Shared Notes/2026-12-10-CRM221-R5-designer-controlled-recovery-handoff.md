# CRM 22.1 R5 — Controlled Designer Recovery After December 9 Serialization Drift

**Assignment ID:** CRM221-R5-DESIGNER-RECOVERY-20261210  
**Prepared:** December 10, 2026 (America/Los_Angeles)  
**Status:** PREPARED FOR ROB'S SEPARATE CODEX LAUNCH — NOT EXECUTED  
**Assignment:** Bounded recovery of the December 9 R5 Site/Contact Designer changes; unattended execution permitted only within the explicit gates below.  
**Controlling repository:** DarkPiglet/Weekly-Logger-Search-Application. **Do not execute under Weekly Logger Search as an unrelated app task or under DarkPiglet/Test governance work.**

## 1. Why this assignment exists and what success means

The December 10 read-only investigation found that the uncommitted December 9 recovery worktree has since drifted. Its Form1.Designer.vb declares but does not construct or parent dgvSites, siteInformationEditor, and contactCardsEditor. The December 9 Designer work reportedly built and passed 17 focused tests BEFORE the subsequent suspected Visual Studio serialization/save around 22:48 local. These are different source states. Do not treat the prior PASS as proof of the current files.

Recover the smallest maintainable implementation of the documented December 9 intent **in a new isolated worktree**, preserving all existing work and evidence. Required outcomes:

1. Form1's fixed controls, including all three named custom controls, are genuinely constructed, initialized, and correctly parented in InitializeComponent and survive any attempted Designer serialization.
2. The eight fixed Site Information fields are individually editable in the **SiteInformationEditor** WinForms Designer, with behavior preserved. The correct Designer is the child UserControl's own Designer, not necessarily the parent Form1 surface.
3. Dynamically repeating Contact cards stay runtime-generated; correct their documented lower-row label/geometry defects without broad refactoring.
4. Preserve existing R5 business behavior, bindings, events, date clearing/nullability, buttons, scrolling, tab order, borders, notes positioning, and the accepted layout. No new features.
5. Deliver a reviewable isolated working copy, truthful automated/manual test status, a recoverable source diff and sanitized evidence. **No production-ready or fully Designer-verified claim without a successful actual Visual Studio load/save/reopen test.**

## 2. Authoritative evidence and instruction precedence

Read these in full, not just snippets, before any change:

- Current repository root AGENTS.md and project HANDOFF.md, plus applicable narrower AGENTS.md files.
- Shared governance policy: https://github.com/DarkPiglet/DarkPiglet/blob/main/Development%20Governance/Approved-Rules.md
- December 10 investigation (controlling factual starting evidence): https://github.com/DarkPiglet/DarkPiglet/blob/main/Shared%20Notes/2026-12-10-CRM221-R5-read-only-worktree-designer-investigation.md
- December 9 completed-result report: https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/f322516417fb161fb33f9df0d48e8e81595a52f6/docs/investigations/2026-12-09-crm221-r5-main-form-designer-recovery-result.md
- December 9 original authorized assignment (historical intent/scope; already executed, not permission to repeat broadly): https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/f322516417fb161fb33f9df0d48e8e81595a52f6/docs/investigations/2026-12-09-crm221-r5-main-form-designer-recovery-authorized.md

This is a **new separately authorized recovery assignment only after Rob explicitly launches it in Codex**. It supersedes the December 9 assignment's STOP **only for the narrowly scoped recovery specified here**. The previous prohibition on creating any worktree is replaced by permission to create **one** new, isolated recovery worktree/branch; no existing worktree may be repurposed, cleaned, reset, overwritten, or switched. All other protective restrictions remain.

Do not infer authority from whichever historical handoff appears newest, a Codex project title, or a stale local Shared Notes/Handoff.md. Verify the actual repository identity and that this exact handoff is the one Rob launched. If unavailable or inconsistent, STOP before modifying source.

## 3. Verified-in-report identities to recheck on the VM

- Clean R5 baseline checkout: C:\Users\Dev\Documents\GitHub\CRM-22.1-R5-Layout-Fixes
- Clean baseline branch: crm-22.1-r5-manual-layout-fixes
- Clean baseline commit: 4047011e712071ef3c7a38a302df42c568767bf6
- Earlier integrated R5 source ancestor: 88543fc603090eae77acea94dc4875fb0dca11c7
- Damaged detached December 9 worktree: C:\Users\Dev\.codex\visualizations\2026\12\06\01a24c13-bb3c-7420-b95a-abaef6e5f274\crm-go-green-investigation-20261207
- Damaged worktree reported HEAD: f322516417fb161fb33f9df0d48e8e81595a52f6, with 38 uncommitted entries at investigation time.
- Original older checkout: C:\Users\Dev\source\repos\Weekly-Logger-Search-Application, previously 328 changes; **do not touch**.
- Shared-notes local checkout: C:\Users\Dev\source\repos\DarkPiglet; known stale/dirty with modified Shared Notes/Handoff.md and untracked Test/. **Do not use it for commit/push or overwrite either path.**

These are observations from the prior report, not permission to assume the state is unchanged. Record full repo origin, paths, branch/HEAD, source ancestry, Git status, changed/untracked paths, and worktree registration. The only authorized operational source baseline is the exact 4047011 commit, or a provably identical application source tree with a documented docs-only HEAD difference. STOP on inconsistent identity, overlapping writes, missing original evidence, or unsafe workspace state.

## 4. Stage A — Preserve evidence before recovering anything

Perform read-only inspection of the damaged worktree; do not open/save its Designer or edit files there. Preserve a byte-recoverable local copy/patch of the **relevant source and test changes**, including the three untracked Site Information source/resource files and hashes, in a newly named private recovery-evidence directory **outside all existing worktrees**. Record dirty status, staged/unstaged/untracked distinctions, file SHA-256, and exact protected path; verify copy consistency. Preserve existing test artifacts without uploading potentially sensitive or unclassified snapshots.

Conduct a **targeted, non-destructive** search for a trustworthy pre-22:48 December 9 Visual Studio backup, AutoRecover/undo, or previous-version source copy in relevant CRM/editor locations. Do not scan unrelated personal folders, open unknown databases, or alter recovery history. Distinguish the existing PRE-CHANGE snapshot from a true POST-RECOVERY/PRE-SAVE copy. If a candidate exists, compare timestamp, content, control inventory, diff and provenance; never silently adopt it.

If no credible recovered copy exists, explicitly record that fact and proceed using only the evidence-supported December 9 design intent. Do not guess missing source bytes or transplant the corrupt Form1.Designer.vb wholesale.

## 5. Stage B — Create one isolated source workspace and restore narrowly

This assignment specifically authorizes **one newly named Git worktree and one local branch** rooted in the verified clean 4047011 commit, for example:
- Recovery worktree: C:\Users\Dev\source\repos\CRM221-R5-Designer-Recovery-20261210
- Recovery branch: codex/crm221-r5-designer-recovery-20261210

Before creation, verify both names are unused and the parent directory is suitable. If either already exists or identity is uncertain, STOP rather than reuse/overwrite. Registration of the new worktree/branch is the only permitted Git structural mutation. Do not modify the clean baseline checkout or dirty detached source; no stash, clean, reset, forced checkout, rebase, cherry-pick, merge or branch pruning.

Start Form1.Designer.vb and Form1.resx from the clean baseline. Preserve the construction/property initialization/parenting of **dgvSites**, **siteInformationEditor**, and **contactCardsEditor**. For Form1.resx, retain baseline content unless a narrow, explained resource change is technically required. Do not automatically copy the current damaged Designer or resx.

Recover only the documented December 9 changes:
- Convert SiteInformationEditor to normal code-behind calling InitializeComponent, and add a genuine SiteInformationEditor.Designer.vb (and normal .resx/project metadata where required) with the fixed two-column/four-row layout, **eight field panels, eight labels, six nullable date pickers, and two complete-border combos**. Fields: Last Follow Up, Last Pickup, Receiving (combo), Preferred Carrier (combo), Last Box Order, Last Return, Last Ship Label and Posters Sent. Maintain public API, editable/clearable date behavior, dirty/change events, bindings, tab order, ReadOnly behavior, and current selection choices.
- Keep reusable Site field control behavior in SiteInformationControls.vb only to the degree required for Designer ownership; no redundant control trees, event subscriptions or broad border-painting redesign.
- Apply only the reviewed Site Notes label/panel overlap fix, compact Street Address and Site field widths, retained borders and Contact-region geometry, and specific dynamic Contact-card lower-row label/action/Salesforce checkbox layout corrections. Preserve the accepted Company/Site stacked buttons, field-label placement, and Contact-only scrolling.
- Reuse relevant focused tests where valid and add only a small regression assertion specifically covering all three Form1 custom-control constructions/parenting and correct Site editor ownership.

Treat the damaged source as comparison evidence, not a trusted replacement. Keep edits within CRM.vbproj, Form1.Designer.vb, Form1.resx (only if necessary), SiteInformationEditor.vb, SiteInformationEditor.Designer.vb, SiteInformationEditor.resx, SiteInformationControls.vb, ContactCardsEditor.vb and directly related focused UI tests. Any additional production-file change or unrelated resource rewrite requires a documented narrow reason; STOP on material scope expansion.

## 6. Stage C — Independent verification and fail-closed gates

Run only checks possible safely in the verified isolated environment, preserving original evidence and test outputs. Report initial failure as well as any corrected final result.

1. Git status/diff and git diff --check: **PASS required**; record exact changed files, whitespace errors, and unexpected paths.
2. Source/control-inventory tests: assert Form1 constructs and parents the three named controls (not merely declares them); verify the fixed Site editor ownership, all eight fields and no duplicate control trees. **PASS required**.
3. Build CRM.vbproj in Release; record command, warnings, errors and effective environment. **PASS required**. Avoid uncontrolled restore, SDK setup side effects, or network dependencies.
4. Run the existing focused Site/Contact UI suite (17 previously passed on the **earlier** source state) and new narrowly targeted regression checks; report actual test count, pass/fail/skipped with source identity. **PASS required**; do not reuse prior pass as current pass.
5. Inspect simulated 100%, 125%, 150% layout/render checks when contained and feasible. These do not substitute for actual Windows 125%/150% scaling. Record clipping, labels, borders, Site Notes, Contact actions/scroll behavior and any unsupported coverage.
6. If an already verified **fictional and isolated** DB plus fully contained settings/runtime are available, perform a minimal local startup/Main Form smoke and focused interaction (Site/Contact, empty/filled dates, Posters Sent, navigation exit survival), with live integrations disabled. Never open any production/USB/master/Z: CRM DB or unknown data. If containment is uncertain, mark the runtime checks BLOCKED/NOT RUN and continue safe independent checks.
7. **Critical actual-Designer gate:** If safe Visual Studio interaction is available, open Form1 and the child SiteInformationEditor in the new recovery workspace; inspect selectable fixed controls, save both once, close/reopen both, and compare code, resx and Git diff before/after for disappearing/duplicate controls and unrelated serialization. Verify all three Form1 instances remain constructed/parented. If this actual save/reopen cannot be performed or fails, state **DESIGNER SAVE/REOPEN NOT VERIFIED or FAIL**; do not claim full recovery, and do not silently repair by repeated Designer saves. Preserve evidence of the failure and STOP the affected Designer work.

A successful build, static assertions or simulated render is **not** proof of Designer editability or save/reopen survival. No real-workplace DPI acceptance or full end-to-end persistence/Monthly Drafts result may be inferred from focused checks. A GUI limitation is not permission for unsafe file edits.

## 6A. Clarification and unattended execution rules

- **Minor ambiguity:** If the existing handoff and source evidence clearly support one low-risk interpretation, use the simplest supported option within this authorized scope. Record the assumption and evidence in the result; do not infer new features or broaden testing.
- **Material ambiguity:** If resolving it would change source identity, control behavior, required tests, scope, risk or publication, formulate one concise question for Rob **before the affected action**. While Rob is unavailable overnight, record the question and defer that specific step; never infer approval from silence.
- **Safety, repository, permissions, protected data, or control-loss concern:** Honor the strict STOP/preflight gates above. Do not guess a baseline, override a safeguard, overwrite anything, or use the question as authority to proceed.
- **Keep independent work moving:** Continue only other clearly authorized, safely contained steps that do not depend on the answer or share the unresolved risk. Mark blocked/dependent work **BLOCKED** or **NOT RUN**, and include the exact question, evidence, and smallest safe next step in the final report. No repetitive prompts, unbounded retries, or silent scope expansion.
- **Unattended completion:** A clarification request is not a demand for an immediate response. Finish and document all independent safe work, then STOP at the assignment's final reporting boundary for Rob's review. The source-push, deployment, live integration, protected-data and Designer-verification restrictions remain in force.

## 7. Deliverables and statuses

- Leave the original clean and dirty worktrees untouched; retain the isolated recovery worktree with source **uncommitted and unpushed** for Rob's Visual Studio review. Do not prepare a ZIP or deploy.
- Keep a private pre-change evidence manifest/hashes and recoverable source patch; provide exact local paths. Do not include secrets, customer data or unclassified evidence in any published report.
- Create a concise detailed result in the isolated worktree: docs/investigations/2026-12-10-crm221-r5-designer-controlled-recovery-result.md, identifying source commit, recovery branch/worktree, changed files, origin of recovered portions, before/after control inventory, tests and actual/expected evidence, residual issues and manual steps.
- To permit Rob and Priya to read the result remotely, **documentation-only** publication is authorized: safely publish a sanitized copy of the result under DarkPiglet/DarkPiglet / Shared Notes, and make the smallest appropriate additive handoff updates required by AGENTS.md **only if** this can be done through a clean isolated documentation checkout or approved direct GitHub workflow with verified remote file state, without touching the stale/dirty local shared checkout. Stage/commit/push only exact authorized documentation paths. Independently retrieve the published remote content and report URL plus commit SHA. On remote conflict or unsafe documentation state, leave local result and clearly mark publication BLOCKED; do not force, reset or silently incorporate unrelated files.
- Codex final response must begin with: **CRM221-R5-DESIGNER-RECOVERY-20261210 — [OUTCOME]**. Include a 5–10-line executive summary; exact recovery worktree path/branch/base SHA; VERIFIED vs INFERRED vs NOT VERIFIED findings; changed files; tests with denominators; Designer actual-save status; report path and published URL or publication blocker; and one precise next action for Rob.
- Use one of these non-deployment outcomes: **READY FOR ROB MANUAL VISUAL REVIEW** (automated gates passed and actual Designer gate passed, but user acceptance outstanding), **AUTOMATED RECOVERY PASS / DESIGNER MANUAL GATE PENDING** (automated gates passed, actual save/reopen not verified), or **BLOCKED / FAILED** with root evidence and safe next step. Never call this production-ready.
- STOP after reporting. Do not start additional tasks, attempt branch cleanup, commit/push operational source, promote CRM 22.1, switch daily CRM 22.0, or send messages.

## 8. Explicit exclusions and stop radius

No production or operational DB access/changes; no schema/migration; no live Microsoft Graph, Outlook, draft/email sending, GoGreen monthly transactions, carriers, orders, or settings; no package or deployment; no new features (Notes, Undo, Save/Cancel, salesperson administration); no unrelated tests or broad UX rewrites. The December Monthly Drafts crash and live-mail defects are **not** independent remediation assignments here. No Git housekeeping or deletion in any of the 35 reported worktrees. Never include protected data in reports or Git.

If source provenance or permission is missing, preserve evidence and STOP before writes. On a bounded test/environment failure, record it and continue only independent authorized safe checks; do not extend scope or repeatedly retry without a specific corrective reason. Source and GitHub publication permissions are separate; documentation permission never authorizes source publication.

## 9. Authoring review loop, repeated

**Pass 1 — scope/logic:** baseline pinned; original source preservation; one isolated worktree explicitly allowed; fixed-vs-dynamic control ownership clear; no full damaged Designer transplant; only proven December 9 corrections; no new feature or production path.  
**Pass 2 — safety/reliability/efficiency:** snapshot before any implementation; tests on actual recovered source, not historical PASS; no unverified DB/settings; actual Designer save/reopen independently gated; stale shared-doc checkout protected; documentation-only publication constrained; explicit STOP after evidence and truthful outcome.  
**Pass 3 — clarity/unattended behavior:** minor ambiguities use documented low-risk interpretations; material questions block only dependent steps; safety/identity risks retain mandatory STOP; no answer means no consent; independent safe checks continue and results distinguish verified, blocked and unrun.  
**Review of review:** New branch/worktree exception is intentional because December 9 no-new-worktree instruction belonged to the completed task; no source commits/pushes; no broad branch cleanups; no release claim; avoid waiting for overnight user decisions—stop only the blocked action and report what completed. Historical handoffs remain unchanged.

**No work is launched merely by publishing this handoff. Rob must give Codex a separate explicit launch instruction in the CRM project.**