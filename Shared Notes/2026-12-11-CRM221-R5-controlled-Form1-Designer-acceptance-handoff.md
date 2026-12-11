# CRM 22.1 R5 — Controlled Form1 Designer acceptance decision

**Assignment ID:** CRM221-R5-FORM1-DESIGNER-ACCEPTANCE-20261211
**Status:** AUTHORIZED FOR CODEX WHEN ROB LAUNCHES HIS NORMAL INSTRUCTION; publication alone is not execution.
**Project:** CRM-22.1-R5-Layout-Fixes
**CRM repository:** DarkPiglet/Weekly-Logger-Search-Application
**Designated branch:** crm-22.1-r5-manual-layout-fixes

## Objective
Determine, through **one bounded actual Visual Studio Designer acceptance attempt in an isolated disposable copy**, whether the recovered Form1 candidate can safely support a future targeted Option B: six individually Designer-managed nullable date fields, two individually Designer-managed dropdowns and associated labels, while retaining programmatically generated SiteCardGrid rows and ContactCardsEditor cards. **Do not implement Option B or rebuild Form1.**

## Preparation and protected state
Read AGENTS.md, the CRM HANDOFF.md, this shared handoff, the December 11 SiteCardGrid investigation result, the disposable Form1 proof-of-concept report, and the controlled recovery evidence. Verify exact repository, branch, clean baseline, recovery candidate, and worktree status. Preserve all uncommitted work and first-failure evidence. Do not repeat D1–D4 or reopen the broad investigation. If the recovered candidate cannot be copied and verified without touching protected state, report BLOCKED and stop.

## One authorized acceptance attempt
Create **one new isolated disposable copy** of the previously recovered Form1 candidate, outside protected CRM worktrees. Do not save or alter the original. Before opening the Designer, snapshot and hash Form1.Designer.vb, Form1.resx and any directly implicated Designer files; inventory the eight intended controls and labels plus all three existing custom-control construction, Name, parent/Controls.Add and WithEvents relationships. Confirm that the copy is safe to open, has the intended dependencies, and is reversible.

Using the actual Visual Studio Designer, attempt **one** controlled save, close and reopen of Form1. Inspect the serialized output, compare pre/post hashes and diffs, and verify all control identities and parent links. Distinguish harmless generated formatting from structural deletion. Do not run repeated retries, unrelated builds, UI layout changes or additional experiments. On missing controls, deleted links, unexpected destructive rewrite, or unsafe side effects, stop the attempt immediately and preserve the first-failure evidence. Do not repair or retry the failed copy.

## Acceptance and decision
PASS requires successful Designer save, close and reopen; all intended controls and custom-control links intact; no unexplained destructive serialization. A successful build or scratch-grid result alone is not acceptance. FAIL means a confirmed destructive or loader failure; BLOCKED means the isolated attempt cannot safely or meaningfully run. Explicitly report which of the eight target fields are *already* Designer-managed versus merely feasible for later migration; this assignment does not convert them.

Recommend only one next decision for Rob/Priya approval: (A) authorize a separately scoped targeted Option B implementation if existing Form1 Designer safety is demonstrated; (B) consider a controlled Form1 reconstruction if evidence shows the existing Form1 cannot be safely maintained; or (C) defer pending a specific missing prerequisite. A failed attempt does **not** prove a rebuild will fix the problem. No implementation is authorized here.

## Reporting and stop
Record ordered actions, expected/actual result, PASS/FAIL/BLOCKED, Visual Studio/SDK versions, diagnostic text, before/after SHA-256, exact structural counts, diffs, candidate provenance, and protected-state verification. Publish only sanitized documentation to the established shared GitHub documentation location after verifying a documentation-only diff and refetching published files. Do not stage or modify unrelated files.

**Boundaries:** No real CRM Form1 Designer save, application/source/test changes in protected worktrees, database/schema/USB/Z: access, Graph/Outlook integration, Option B migration, rebuild, merge, package, deployment or promotion. CRM 22.0 remains daily-use. **STOP for Rob/Priya review.**

## Preparation review loop
Logic: a single real Designer acceptance gate, not another root-cause matrix. Efficiency: reuse prior evidence and recovered candidate. Safety: isolated copy and first-failure stop. Verification: hashes, structural signatures and actual save/close/reopen. Loop-against-loop: no implied implementation, no repeat testing and no promotion from scratch PASS.