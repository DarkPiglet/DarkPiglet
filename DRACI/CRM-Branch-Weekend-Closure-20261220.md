# CRM branch cleanup — weekend closure (2026-12-20)

**Decision: PAUSED. Reassess only after CRM Version 1.1 is formally stamped.** This is not an automatic deletion date. No further Codex execution or CRM branch modification is authorized by this record.

## Disposition of 16 remaining remote branches

**KEEP (2):** `master`; `crm-22.1-r5-manual-layout-fixes`.

**RETAIN — historical recovery holds (7):**
- `codex/crm-v10-test-14-acceptance-fixes` — row 12; original Test 14 archive provenance unresolved.
- `codex/test20-october7` — row 16; independent recovery unverified.
- `codex/test20-october8-recovery` — row 17; independent recovery unverified.
- `codex/test20-october12-recovery` — row 18; independent recovery unverified.
- `codex/stage7-post-visible-backup-20261025` — row 27; coherent independent recovery unverified.
- `codex/crm-test22-contact-save-synthetic-package-20261021` — row 29; original Git history not independently restored.
- `codex/crm-contact-save-focused-follow-up` — row 31; original commit/tree/parent chain not independently restored.

**RETAIN — other pending review (7):**
- `codex/crm-option-a-p1-20261029` — distinct audit/tests and local evidence.
- `codex/crm-22-1-contact-method-phase1-20261203` — Designer/handoff history.
- `codex/crm-22-1-case-only-persistence-20261202` — qualification links.
- `codex/crm-22-1-maintenance-20261103` — local work and handoff history.
- `codex/crm-audit-ledger-20261027` — archive candidate; distinct unmerged source/tests.
- `codex/crm-contact-save-fix` — parent commit of row 31.
- `codex/test22-manual-findings-20261026` — distinct decision history.

## Completed work and limits

The five remote deletions in `CRM-Five-Branch-Removal-Execution-20261220.md` were independently verified; all five tips remain reachable from master. No further deletion is cleared. Six local upstream settings may refer to removed names; do not prune or retarget as part of this closure. The read-only historical search in `CRM-Old-Test-Releases-Inventory-20261220.md` found additional evidence but did not clear rows 12, 29 or 31. All seven recovery holds remain blocked at Gate A.

## Reassessment after Version 1.1 stamp

Review exact remote tips, unique history, linked documents, local/untracked evidence and independent recovery for each retained branch. Record a separate KEEP, ARCHIVE or REMOVE decision with rationale and approval. Archiving must preserve required Git objects, ancestry and artifacts; ZIPs alone are insufficient. No automatic expiration, deletion or repeat search without a new lead.

**Controlling evidence:** `CRM-Branch-Cleanup-Preparation-20261220.md`, `CRM-Seven-Branch-Recovery-Gates-20261220.md`, `CRM-Seven-Branch-Recovery-Execution-20261220.md`, `CRM-Old-Test-Releases-Inventory-20261220.md`, `CRM-Five-Branch-Removal-Execution-20261220.md`.

**STOP for Rob and Priya.** Documentation only; no recovery writes, branch deletions, database changes, local cleanup or additional inventory authorized.
