# DRACI — Development Retrospective and Continuous Improvement

## December 20, 2026 — CRM branch cleanup weekend closure (PAUSED UNTIL VERSION 1.1 STAMP)

**Decision recorded:** [CRM-Branch-Weekend-Closure-20261220.md](CRM-Branch-Weekend-Closure-20261220.md). Sixteen remote heads remain: keep 2, retain 7 historical recovery holds, retain 7 other pending-review branches. Five prior deletions were verified. No further branch deletion, inventory, archive operation or recovery work is authorized. Reassess after Version 1.1 is formally stamped; that milestone is not automatic deletion authority.

---

## December 20, 2026 — Old test releases targeted inventory (COMPLETE · SEVEN HELD)

**STOP for Rob and Priya.** The [targeted inventory](CRM-Old-Test-Releases-Inventory-20261220.md) found a distinct Test 14 ZIP and plan, six duplicate ZIPs and four verified files in the extracted row 27 release. Row 12 still needs original archive provenance. Rows 29 and 31 still require independent Git recovery verification. All seven holds remain. Neither gate advanced.

**Authorization and scope.** The visibility diagnostic at commit `1380c22` confirmed `Z:\CRM\Old test releases` and nested `old Weekly log versions` accessible to Windows Dev. This instruction supersedes the completed visibility diagnostic for the next Codex run only. Recursively inventory this specific historical folder, including ZIPs and extracted releases, concentrating on unresolved rows **12, 29 and 31**. Do not repeat the prior broad `Z:\CRM` inventory. The early Weekly Logger files are historical context, not presumed evidence for later contact-save Git branches.

**Evidence method.** Reuse the prior CRM history inventory and seven-row recovery records. Identify new candidates versus duplicates and unmatched items using original names, labels, versions, manifests, sizes, and read-only SHA-256 where relevant. Compare package/application identity independently from mutable database files. Database contents may reflect synthetic or actual usage; report only metadata if safely available without opening databases, never reject an otherwise plausible release solely because its database hash differs. Preserve exact source paths and distinguish authenticated historical digest matches from current-only hashes and tentative matches. For row 12, seek original Test 14 archive provenance; for rows 29 and 31, seek relevant release/test evidence, while explicitly recognizing that ZIPs cannot replace original Git commit, tree and parent-history preservation and isolated verification.

**Hard boundaries.** Read-only inventory only: no file copy, extraction, modification, deletion, relocation, database or WAL/SHM access, CRM execution, migration, restore tests, permission changes, drive remapping or Git changes. Preserve all seven held branches (12, 16, 17, 18, 27, 29, 31). No Gate A PASS or Gate B deletion from this inventory. If the folder becomes inaccessible, report exact error and stop rather than expanding scope.

**Deliverable and stop.** Publish a concise follow-up with precise new evidence, duplicates, row-specific remaining gaps and minimum next verification; link earlier evidence without repeating it. Independently refetch report and handoff. STOP for Rob and Priya; do not automatically run recovery or cleanup.

**Continuous review.** Pass 1 verified confirmed access and narrow three-row focus. Pass 2 verified provenance versus package identity, mutable database/privacy separation, and Git-history requirements. Pass 3 verified read-only scope, seven branch holds, Gate A/B stop and no repeated broad inventory. No further material instruction gaps identified.

---

## December 20, 2026 — Z: folder visibility diagnostic (COMPLETE · VISIBLE)

**Result.** Windows Dev listed 17 immediate directories under `Z:\CRM` and 27 under `Z:\CRM\Old test releases`. The nested `old Weekly log versions` directory was visible. The [diagnostic report](CRM-Folder-Visibility-20261220.md) preserves the exact names and session context. The earlier failure remains unexplained. All seven holds remain. No inventory resumed.

**STOP for Rob and Priya after diagnostic.** This instruction supersedes the earlier recursive old-test-releases inventory for the next run only. Rob's Windows VM File Explorer screenshots show `Z:\CRM\Old test releases` and its nested `old Weekly log versions` folder. Codex's previous run reported the lowercase-spelled target absent. Windows ordinarily ignores path capitalization; do not assume case is the cause.

**Perform only a visibility diagnostic.** In the same Windows Dev execution context Codex used for the failed attempt, report Windows identity/session context, whether `Z:\` and `Z:\CRM` are accessible, and list the **immediate child directories only** of `Z:\CRM`, preserving exact displayed names. Check `Z:\CRM\Old test releases` using its exact visible spelling and report its existence/access status. If visible, list only its immediate child directory names and check the nested `old Weekly log versions` directory. If missing, report the exact error, context and observed parent listing; do not guess, remap drives or search elsewhere. No recursion, hashes, ZIP inspection, database access or recovery tests in this run.

**Boundaries.** Read-only metadata listing only. Do not change drive mappings, permissions, files, database contents, Git refs, branches or settings. Preserve all seven held branches (rows 12, 16, 17, 18, 27, 29, 31). No Gate A/B progression or deletion. Publish a concise diagnostic result, independently verify the published result and handoff, then STOP for Rob and Priya. Do not automatically resume inventory even if visibility succeeds.

**Continuous review.** Pass 1: narrowed the action to parent-child visibility rather than another full inventory. Pass 2: checked screenshot spelling, Windows case-insensitivity, execution-context comparison and exact errors. Pass 3: verified read-only boundaries, all seven holds, explicit STOP and no automatic follow-on. No further material instruction gaps identified.

---

## December 20, 2026 — Focused follow-up: old test releases (BLOCKED · PATH UNAVAILABLE)

**STOP for Rob and Priya.** Windows Dev could not find `Z:\CRM\old test releases`. The [follow-up report](CRM-Old-Test-Releases-Followup-20261220.md) records the folder’s absence during the prior scan and the remaining gaps for rows 12, 29 and 31. No inventory or recovery ran. All seven holds remain. Please confirm the exact accessible Windows path.

**Decision.** Rob copied a previously separate historical test-release folder into `Z:\CRM\old test releases` after the prior inventory. This is the last likely additional source among the material Rob has gathered, not proof that no other evidence exists. This assignment supersedes the earlier broad `Z:\CRM` inventory instruction for the next run only. Do not repeat the broad inventory or resume recovery/deletion.

**Scope and method.** Confirm `Z:\CRM\old test releases` exists and was not included in the prior scan; if it was included, identify exactly what was already checked and avoid repeating it. Recursively inventory relevant ZIPs, extracted application folders, original labels/naming, manifests and acceptance plans in this subfolder. Compare only relevant candidates to [the prior inventory](CRM-History-Inventory-20261220.md) and existing seven-row evidence, concentrating on unresolved rows **12, 29 and 31**. Classify exact historical digest match, new plausible version evidence, duplicate of an already inventoried file, unmatched candidate, or missing. Record precise paths, versions, file sizes and read-only SHA-256 where useful. Do not call same name, size or current-only hash proof of historical provenance. Do not treat a newly found package as original Git history: rows 29 and 31 still require independent preservation and isolated verification of original Git commits, trees and parentage.

**Database distinction and privacy.** These are historical releases Rob used and tested. Databases may contain synthetic or real customer data and legitimate record changes. Database hash inequality is **not** a reason to reject an otherwise matching application release. Keep each database associated with its original release folder, but report only file metadata and hashes if safely obtainable without opening or altering databases. Do not inspect database contents, WAL/SHM, run CRM, migrate, attach or copy databases, expose records, or attempt a restore. Compare executable/package identity separately from database content. A ZIP identity is not an independent recovery PASS.

**Absolute boundaries.** Read-only filesystem inventory only. Do not move, rename, copy, extract, edit, delete or reorganize any files; no CRM source, database, local/remote Git ref, branch, tag or upstream changes. Preserve all seven held branches (rows 12, 16, 17, 18, 27, 29, 31). No Gate A pass or Gate B deletion may be inferred from this search. No Linux copy in scope. If path/access or safe inspection is unavailable, record the blocker and stop rather than improvise.

**Deliverable and stop.** Publish a concise DRACI follow-up report identifying new evidence versus duplicates and the exact remaining gap per unresolved row, referencing the prior inventory instead of restating it. Note explicitly whether the subfolder was absent during the prior inventory. Independently refetch the published report and handoff. STOP for Rob and Priya; no recovery tests, branch cleanup or follow-on actions.

**Continuous review of instruction.** Pass 1: checked folder path, newly added scope, three unresolved rows and no broad re-inventory. Pass 2: checked duplicate classification, historical identity versus mutable databases, customer-data privacy, Git object preservation and all seven branch holds. Pass 3: checked Gate A/B separation, read-only boundaries and report/STOP requirement. No further material wording gaps identified; these are instruction reviews, not proof Codex has run.

---

## December 20, 2026 — CRM history inventory at Z:\CRM (INVENTORY COMPLETE · READ ONLY)

**STOP for Rob and Priya.** The [working collection inventory](CRM-History-Inventory-20261220.md) confirms exact ZIP matches for rows 16–18 and 27. Row 12 lacks original archive provenance. Supporting files cannot establish Git recovery for 29 or 31. All seven holds remain. Gate B stayed closed. No restore, cleanup or CRM ref change occurred.

**Decision and scope.** Rob identified `Z:\CRM` as the reorganized working collection of CRM and earlier Weekly Logger materials, including historical ZIP packages, extracted folders, manual acceptance plans and related spreadsheets. For this assignment inspect `Z:\CRM` only; do not assume the Z drive is a recovery destination. This focused inventory supersedes any suggestion to resume the stopped recovery/deletion assignment at commit `cb8e8fc2cc90861b3f2f3c27377caf8386318a5c`. Keep all seven refs unchanged.

**Read-only inventory.** Reuse [the seven-row execution report](CRM-Seven-Branch-Recovery-Execution-20261220.md), [earlier recovery evidence](CRM-Seven-Branch-Recovery-Gates-20261220.md) and the exact seven-ref manifest below. Confirm the accessible Windows path is `Z:\CRM` before reading. Inventory filenames, relative paths, sizes and dates for relevant historical packages, extracted folders, acceptance plans and spreadsheets. Focus on rows 12, 16, 17, 18, 27, 29 and 31. Match candidate packages and records to authenticated historical names, manifests and SHA-256 digests where available; compute read-only hashes for specific candidates when needed. Preserve the old source path if a prior record identifies it; a new path after Rob's reorganization is not historical provenance. Distinguish confirmed exact identity, possible match, missing item and unavailable original provenance. For rows 29 and 31, classify any ZIPs or test records as supporting evidence only; they cannot establish recovery of the original Git commits, trees and parentage. Do not claim that a ZIP, an extracted folder or a same-size copy proves an independently restorable backup. Do not inspect live or working databases or WAL/SHM, open sensitive records unnecessarily, or expose private data in the report.

**Hard boundaries.** No move, rename, copy, extraction, archive/restore test, database open, source/test edit, local Git change, remote ref/tag edit, branch deletion, cleanup or write within `Z:\CRM`. Do not treat GitHub or the Z drive as a newly designated backup. An inventory match does not complete Gate A or establish deletion eligibility. Gate B remains closed. If a specific file cannot be safely read, record the gap without improvising.

**Deliverable and exit.** Publish one concise DRACI inventory report, documentation only, mapping the seven held rows to exact found paths and verified identities, noting uncertainties, original provenance and the minimum next verification. Independently refetch the published report and this handoff. Stop for Rob and Priya's review; do not resume the older recovery/deletion run or assume further authorization. An independent restore requires a separate scoped instruction.

**Instruction review.** First pass checked the Z working-set role, seven-row scope and read-only boundaries against Rob's direction and the stopped execution report. It identified and corrected the risk of treating ZIP evidence as original Git history or a matching inventory item as a recovery pass. Second pass checked the revised instruction against the row-specific blockers, preserved historic path distinction and Gate A / Gate B stop; no further material correction was found.

---

## December 20, 2026 — Seven CRM recovery holds: authorized recovery work and conditional removal (STOPPED AT GATE A · SEVEN RETAINED)

**STOP for Rob and Priya.** The [recovery execution report](CRM-Seven-Branch-Recovery-Execution-20261220.md) records seven unchanged refs. No verified independent destination with restricted custody was available. Row 12 also lacks original ZIP provenance. No copy, restore or deletion ran. The next decision is the recovery location and custodian.

**New authorization and scope.** Rob explicitly authorized creation of verified recovery copies and isolated restoration tests for the same seven held rows (12, 16, 17, 18, 27, 29, 31) documented in [the latest recovery report](CRM-Seven-Branch-Recovery-Gates-20261220.md). This supersedes the prior prohibition on *necessary recovery writes only* for these exact rows. The earlier combined Gate A / Gate B safeguards, exact seven-ref manifest, original 40-character expected SHAs, canonical repository ID 1345649290 and exclusion of all other refs remain binding. Do not repeat the already completed broad investigation. Do not interpret this as permission to touch live/working databases, source files, originals, local worktrees/branches/upstreams, or unrelated packages.

**Gate A — recovery, with narrowly permitted writes.** First reuse existing evidence and identify the exact historical package, original Git objects and source locations needed per row. Verify authenticated historical identity and custody before claiming recovery. Where independent recovery material is missing, create *only* the minimum exact-row preservation copies required in a verified destination independent of the Windows VM and its failure domain. Check storage independence rather than assuming that Z: or another VM-visible path is off-VM. If no demonstrably independent destination with suitable access exists, BLOCK that row and report the precise storage/custodian requirement; never substitute a same-VM copy. Preserve originals unchanged; use create-only/no-overwrite semantics, record source/destination identity, hashes, manifests and custody, and verify copies by readback. For ZIP/database cases, use offline protected copies, preserve coherent database and sidecar sets, and restore only into a newly empty isolated destination without touching live or working databases. Verify restored content, schema/integrity as applicable, and provenance against authenticated records. For Git rows 29 and 31, preserve original commit/tree/parent objects off-VM and demonstrate an isolated restore of exact original object identities and completeness; replayed changes alone do not pass. If original test.14 provenance is still missing, row 12 remains BLOCKED even if a new copy restores. If required access, a trusted independent destination, original identity, or safe restore cannot be established, stop that row without improvising. Do not expose private data in reports.

**Gate B — conditional remote-only deletion.** A row may proceed immediately *only* after its Gate A recovery is independently demonstrated and all prior final execution safeguards pass: verify canonical repo/default branch, exact unchanged remote tip against the original manifest, applicable branch protection/rules, PRs/deployments/consumers, local evidence and unaffected refs/tags. Inaccessible applicable controls block, not waive. For an individually passing row, use only the previously prescribed single explicit atomic deletion refspec with exact-SHA force-with-lease; independently verify remote absence and unchanged remaining refs/tags. On a failed check, leave that row intact. On shared risk, stop the batch. Never delete to reach a target count.

**Output and boundaries.** Publish a seven-row evidence-linked DRACI execution report identifying Gate A provenance, independent storage and restore verification, exact expected and observed SHAs, Gate B result, blocked reason, custodian and minimum remaining action. No additional local cleanup, upstream changes, branch creation, tag edits, source changes, unapproved backup overwrite, or restoration to a nonempty destination. Preserve all existing evidence. Independently refetch the published report and handoff, then STOP for Rob and Priya's review.

**Continuous-improvement review of this instruction.** Pass 1 reconciled the new explicit permission with the previous seven-row exact manifest and recovery blockers; narrowed writes to recovery copies and isolated tests only. Pass 2 checked independent failure-domain proof, create-only semantics, original-data protection, authenticated historical provenance, original Git-object recovery, row/shared stop conditions and exact-SHA guarded deletion. Final pass found no further meaningful instruction changes. This is instruction review, not evidence of execution.

---

## December 20, 2026 — Seven recovery-blocked CRM refs: combined Gate A / Gate B (COMPLETE · SEVEN BLOCKED)

**STOP for Rob’s review.** The [seven-row recovery report](CRM-Seven-Branch-Recovery-Gates-20261220.md) records seven Gate A holds and zero deletions. Independent recovery and successful isolated restoration remain unverified. Gate B did not run. Git and GitHub agreed on every original tip. The report lists the evidence and narrow permissions needed for each row.

**Authorization.** Rob requested one continuous assignment with Gate A verification and Gate B conditional removal, rather than two Codex round trips. This replaces the earlier seven-ref Gate-A-only instruction. **Remote deletion is permitted only for an exact row whose independent recovery evidence and every execution safeguard actually pass.** No new backup, archive, restore-test write, protected-file inspection or local cleanup is implicitly authorized. If such action is necessary, BLOCK that row and request its narrow permission; do not assume consent. No target number overrides recovery.

**Repository and fixed manifest.** Target only `DarkPiglet/Weekly-Logger-Search-Application` (repository ID `1345649290`, default `master`). Reuse [the prior seven-row evidence](CRM-Branch-Blocked-Candidates-Verification-20261220.md) rather than repeat the retrospective. The five prior removals at `789ea6860bb4985b24e6d84807fb1a17c5b2d629` are finished. Full expected remote tips:

| Row | Exact remote ref | Required SHA | Existing recovery blocker |
|---|---|---|---|
| 12 | `refs/heads/codex/crm-v10-test-14-acceptance-fixes` | `c8b93283fb27a55b371da1d85cc48da19df75134` | Practice package provenance and independent working-snapshot recovery |
| 16 | `refs/heads/codex/test20-october7` | `4eff2ffde6084be88a7bea7a7302b15814413c70` | October 7 ZIP pair historical digest |
| 17 | `refs/heads/codex/test20-october8-recovery` | `1c7faaa7cda0397607110af2c9f1392688f0c53c` | October 8 ZIP pair and recovery record |
| 18 | `refs/heads/codex/test20-october12-recovery` | `359d9b15f694f14e92e812eec20e60eeb7320f48` | October 12 ZIP pair and schema-24 recovery |
| 27 | `refs/heads/codex/stage7-post-visible-backup-20261025` | `5df327a0539e224e1283590f47cd716502760a70` | Portable ZIP, coherent database set and independent restore |
| 29 | `refs/heads/codex/crm-test22-contact-save-synthetic-package-20261021` | `5d250890226cc1560158e57f5836cfde7f5df47e` | Off-VM original Git commit/tree preservation and restoration |
| 31 | `refs/heads/codex/crm-contact-save-focused-follow-up` | `149b4a7d7513ac11bf26780c9ef0f3b97b58cd12` | Off-VM original commits/trees preservation and restoration |

**Gate A — Verify and preserve existing evidence.** Within already authorized read access, inspect only the outstanding gaps. Check exact refs and commits, historical digest authenticity, contents where permitted, manifests, custody, independent storage/failure domain and a successful isolated recovery test. ZIP existence, same-size copies, a new hash without historical provenance, or two paths on one VM do not prove recoverability. Original Git history requires exact commit/tree restoration, not merely replayed changes or a ZIP. Never open live/working databases or their WAL/SHM, disturb packages, create new preservation copies or run write-based restore tests without explicit separate authority. If a requirement cannot be verified, mark that row BLOCKED with the minimum needed permission and custodian. A row cannot advance on inference.

**Gate B — Conditionally remove verified-safe remote refs.** Only after Gate A has documented a genuine PASS for that row, immediately recheck canonical repository ID, master, exact unchanged SHA, reachability or independent Git recovery as applicable, applicable branch rules/protection, open PRs, deployments, consumers, local evidence and unaffected refs/tags. Unverifiable applicable controls or external dependency risks block the affected row; shared risk halts the batch. A PASS row may be removed without another user round trip using one explicit atomic Git deletion refspec `:<full-ref>` with `--force-with-lease=<full-ref>:<literal-40-character-SHA>` against the verified canonical CRM remote, no implicit push or tag following. Never use unguarded deletion, unconditional force or a mismatched lease. After each operation independently verify absence in Git and GitHub, unchanged other heads/tags and intact evidence. Stop on discrepancy; do not automatically restore. Proceed to another independent safe row only when shared safeguards still pass.

**Boundaries and output.** Preserve all local branches, worktrees, tracking/upstream settings, packages, databases, sidecars, logs, test results, ignored and untracked paths. Remote deletions may leave stale upstreams; do not prune, retarget or clean them. Do not touch the other nine remaining remote refs or any already-deleted refs. Publish one seven-row DRACI report with exact SHA, Gate A evidence and status, Gate B action and independent postcheck, blocked reason, custodian and narrowly scoped next permission. Independently refetch published documentation and report. No additional execution after this assignment.

**Continuous-improvement review of instructions.** Pass 1 reconciled seven exact names and SHAs with existing blocked evidence, the new combined authorization and exclusion of prior removals. Pass 2 checked independent recovery and restoration requirements, no implied preservation writes, row versus shared stops, guarded exact-SHA deletion, postchecks and local retention. Final pass found no further meaningful instruction changes. Review does not substitute for Codex's live verification.


---

## December 20, 2026 — Five CRM remote refs: APPROVED CONDITIONAL EXECUTION (COMPLETE · FIVE DELETED)

**STOP for Rob and Priya.** The [execution report](CRM-Five-Branch-Removal-Execution-20261220.md) records five authorized remote deletions and zero blocked rows. Independent Git and GitHub checks confirmed all 16 remaining heads unchanged and zero tags. Local evidence was preserved. Six upstream settings now point to retired names. No additional cleanup is authorized.

**Decision and authorization.** Rob expressly approved executing removal of each of the five exact remote names below **within this Codex run** if, and only if, its final independent safeguards pass. No extra approval is required for a passing row. A blocked row stays intact, with the reason recorded; continue with independent safe rows, but stop the whole batch on shared risk. This supersedes the previous read-only/stop-for-approval instruction **only for these five remote refs**. Do not repeat the completed preflight or earlier cleanup except for necessary execution-time rechecks.

**Source of truth.** [Five-row preflight](CRM-Five-Branch-Removal-Preflight-20261220.md) at commit `241e8c88f596361e22632dd48fe7515dcb41dcc0`. Target exclusively `DarkPiglet/Weekly-Logger-Search-Application`, repository ID `1345649290`, default `master`. Exact remote ref and mandatory expected tip:

| Row | Remote ref | Expected full SHA |
|---|---|---|
| 23 | `refs/heads/codex/t22-m1-upgrade-audit` | `26ceb24a77b25b4d44dabed31db1b5465d70f2b4` |
| 20 | `refs/heads/codex/crm-test22-contact-save-integration-20261021` | `bc537a415d2bd622b27a38f38579b4d1d7889dca` |
| 19 | `refs/heads/codex/test22` | `ae4f91f2001da3e722d5223ac6456dd2063383df` |
| 22 | `refs/heads/codex/t22-m2-agreement-doc-correction-20261021` | `6301f0cb91174047f52781767492421aafe49ff3` |
| 26 | `refs/heads/codex/t22-m1-semantic-verification-fix-20261022` | `03815c673c09062fa8a1b064d31ef31f5fb7b166` |

**Execution gates, one row at a time in listed order.** Immediately before each deletion, independently confirm canonical repo identity, default branch, unchanged expected tip, reachability from master, open PRs, protections/rules and consumers (including private automation as far as available), preservation of all row-specific local evidence and unaffected other refs/tags. Private rule/API restrictions are **not** proof of safety: if any applicable enforcement or consumer risk cannot be adequately resolved, block that row; if it affects all rows, halt the batch. Treat the six stale local upstream settings as an acknowledged consequence, **not** authority to modify them. Stop on drift, new consumers, missing evidence, inadequate access or unclear protection. No target count overrides these gates.

For each passing row, use only the canonical CRM remote and a single atomic deletion with explicit `--force-with-lease=<full-ref>:<exact-40-character-SHA>` and deletion refspec `:<full-ref>`; reject if lease semantics cannot be guaranteed. No unguarded deletion, force, extra refspec, tags, implicit push, or overwrite. After each operation independently check Git and GitHub for absence, unchanged remaining heads/tags and preserved local evidence. If any check disagrees, stop and report; do not automatically restore or overwrite. Record exact PASS/DELETED or BLOCKED status, observed tip, checks and reasons in a DRACI execution report, then independently refetch published results.

**Hard boundary.** Remote-only deletion of the five names above. Preserve every local branch, checkout, worktree, upstream configuration, database, package, ignored/untracked path, log, test artifact and historical evidence. No local cleanup, retargeting, pruning, recovery writes, source edits, or operations on the seven other blocked candidates, two recovery-held branches, four pending-review branches, archive, KEEP branches or previously removed refs. Publish only DRACI execution documentation. Do not interpret access as broader authorization.

**Continuous-improvement instruction review.** Pass 1: checked exact five names/SHAs against published preflight, distinguished this new conditional authorization from prior read-only work, and retained local-evidence boundaries. Pass 2: checked execution-time lease, independent postchecks, inaccessible private controls, row-versus-shared stop conditions, stale upstream consequences and no unauthorized cleanup. No further meaningful instruction corrections identified. These are instruction checks, not proof of execution success.

---

## December 20, 2026 — Five verified CRM removal candidates: execution preparation (PREFLIGHT COMPLETE · NO DELETION AUTHORITY)

**STOP for Rob and Priya.** The [conditional five-row proposal](CRM-Five-Branch-Removal-Preflight-20261220.md) records five exact tip and ancestry matches. All five passed for separate approval only. Detailed private rules and external automation remain unverified. Approval would need to cover six stale upstream settings and the exact-SHA safeguards. No CRM changes were made.

**Authorization and boundary.** Rob approved preparing the five PASS candidates from the completed twelve-branch report at commit `fd24d5e3e5ea249e03a48038516801f2611b6d14`. This authorizes a focused read-only execution-preparation assignment and publication of DRACI findings only. It does **not** authorize removal of any GitHub branch. Codex must stop for Rob and Priya to approve the exact removal manifest before any remote deletion. Do not repeat the retrospective, the prior eleven-branch deletion, or the full twelve-branch verification.

**Authoritative scope.** Target only repository `DarkPiglet/Weekly-Logger-Search-Application` (ID `1345649290`) and these five remote `refs/heads/` names at their recorded full tips:

| Row | Exact branch | Recorded SHA |
|---|---|---|
| 19 | `codex/test22` | `ae4f91f2001da3e722d5223ac6456dd2063383df` |
| 20 | `codex/crm-test22-contact-save-integration-20261021` | `bc537a415d2bd622b27a38f38579b4d1d7889dca` |
| 22 | `codex/t22-m2-agreement-doc-correction-20261021` | `6301f0cb91174047f52781767492421aafe49ff3` |
| 23 | `codex/t22-m1-upgrade-audit` | `26ceb24a77b25b4d44dabed31db1b5465d70f2b4` |
| 26 | `codex/t22-m1-semantic-verification-fix-20261022` | `03815c673c09062fa8a1b064d31ef31f5fb7b166` |

**Required preflight.** Recheck the live repository ID/default branch, exact remote names and full tips, protection/private rules to the extent accessible, open PRs, current consumers, and reachability of the exact tips from `master`. Reconcile local checkout and tracking evidence from [the focused report](CRM-Branch-Blocked-Candidates-Verification-20261220.md) and [earlier local verification](CRM-Branch-Local-Evidence-Verification-20261220.md). Specifically preserve row 19's portable output, row 20's build/test output, row 22's historical handoff-only differences, row 23's audit checkout, and row 26's two trackers, diagnostic evidence, detached `t22-synthetic-preparation` folder, 313 untracked preparation paths and two run logs. Local branches, worktrees, ignored files, databases, packages, test results, logs and untracked evidence must remain untouched. Check that no new external dependency needs the remote names; report unobservable private automation as a limitation rather than claiming its absence.

**Deliverable.** Publish an exact five-row conditional deletion proposal with current SHA, ancestry, remote-name dependency, preserved evidence, identified custodian, PASS/BLOCKED, stop reason and final execution-time guard. State that stale upstream links can result from remote deletion and that later pushes could recreate names. Propose a guarded atomic expected-SHA/lease operation for a *future separately approved* execution; if that guard cannot be enforced, block the proposal. Independently verify published documentation and stop for Rob and Priya's decision. A PASS here means only eligible for separate approval, not permission to delete.

**Hard stops.** No branch deletion/creation/rename, tags, archival, Git ref or upstream edits, checkout/reset/clean/stash, source/test changes, local evidence or database changes, recovery writes, or changes outside DRACI documentation. Keep the seven still blocked rows (12, 16–18, 27, 29, 31), the two Batch B recovery-blocked names (30, 32), four pending-review branches, audit-ledger archive, two KEEP refs and eleven already removed names outside scope. Stop a row on drift, missing evidence, unverified preservation, new consumers, or inadequate access; stop the group on shared risk. No target count overrides safeguards.

**Instruction continuous-improvement review.** Pass 1 checked the five exact full SHAs against Codex's published PASS manifest, kept all seven blocked cases and other held categories outside scope, and distinguished proposal preparation from deletion authority. Pass 2 rechecked worktree/ignored evidence retention, row 26's second tracker and untracked preparation material, stale upstream effects, live preflight, guarded deletion as a future gate, publication verification and stop conditions; no further meaningful instruction correction identified. This is instruction review, not proof of future execution safety.

---

## December 20, 2026 — Twelve blocked CRM removal candidates: focused verification (VERIFICATION COMPLETE)

**STOP for Rob and Priya.** The [twelve-branch verification](CRM-Branch-Blocked-Candidates-Verification-20261220.md) matched every expected tip. Rows 19, 20, 22, 23 and 26 passed for future remote-only consideration. Rows 29 and 31 lack verified independent Git recovery. Rows 12, 16–18 and 27 remain blocked on recovery evidence. No CRM change was made or authorized.

**Authorization and boundary.** Rob approved preparation of this next focused assignment after the independently verified 11-branch remote cleanup recorded at commit `3ae14d6c3c5832cd0ddbbf448046cfbab224ae43`. This handoff is **documentation and read-only verification only**. Launch occurs only through Rob's separate standard Codex prompt. The previous 11 deletions are complete; do not repeat them, restore them, or restart the retrospective. Do not assume that an earlier read-only PASS grants deletion authority.

**Objective and authoritative evidence.** In `DarkPiglet/Weekly-Logger-Search-Application` (repository ID 1345649290), examine **only** the 12 blocked REMOVE candidates identified by rows 12, 16–20, 22–23, 26–27, 29 and 31 of [the 32-ref plan](CRM-Branch-Cleanup-Preparation-20261220.md) and [local evidence report](CRM-Branch-Local-Evidence-Verification-20261220.md). Reuse their exact names, original full SHAs, existing workspace maps, hashes, and evidence links. Confirm the live repository identity and current tips once; investigate drift narrowly. The prior GitHub analysis and 11-removal execution are settled evidence, not work to repeat.

**Seven local-worktree dependencies — rows 19, 20, 22, 23, 26, 29, 31.** In the authorized Windows VM, identify each exact worktree, checkout HEAD, upstream/tracking configuration, dirty/ignored/untracked evidence, and any actual process or document requiring the *remote* branch name. Previous checks found no local commits ahead, but rows 19/22/26 have local heads behind their remote tips, and row 26 has a second tracker and 313 preparation paths. Verify rather than assume those findings remain true. Determine whether the remote ref can safely lapse while retaining all local work, or specify the minimum separately approved retargeting/preservation action. Do not alter local branches, upstreams, checkouts, worktrees or evidence in this assignment.

**Four historical-package dependencies — rows 12, 16, 17, 18.** Using authorized read access and the published practice-recovery and October 7/8/12 records, compare exact ZIP identities, sizes, available SHA-256 digests, package manifests, custodians, and any independent recovery copies. Distinguish a verified hash from a size-only or existence-only check. Do not open, modify, replace, extract over, or relocate protected databases or packages; if an approved non-destructive content inspection is necessary but not authorized, identify the specific gate and minimum permission needed. Never mark recovery verified from metadata alone.

**Stage 7 recovery — row 27.** Reconcile the previously reported 290-file release, 295-file working folder versus 293 recorded paths, the zero-byte WAL and 32,768-byte SHM, portable ZIP, stage and Stage 3 recovery database records. Verify the manifest and independently recoverable copy within existing read authority; preserve sidecars and all original material. Report exactly what remains unverified, including database contents when only metadata can be read.

**Required deliverable.** For each of the 12 exact refs, report observed full SHA, evidence and paths inspected, current dependency, preservation status, PASS/BLOCKED with reason, minimum next action and custodian, and whether it is a candidate for a *future separately approved* remote-only deletion. PASS means the evidence was actually verified, not that deletion is authorized. Group actionable refs without forcing a target count; flag shared risks. Codex should resolve all checks within its existing authorized local access and return only genuine gaps, not routine verification tasks to Rob. Provide a concise proposed execution order, exact expected-SHA safeguards and stop/recovery gates for later approval.

**Hard stops and exclusions.** No GitHub branch deletion, branch creation/rename, tag, archival, local branch/worktree cleanup, checkout/reset/stash/clean, upstream edit, code/test/database/package/log change, evidence rewrite, or unapproved preservation write. Do not touch the two KEEP refs, four pending-review refs, audit-ledger archive candidate, the two Batch B recovery-blocked refs (rows 30 and 32), or previously deleted names. Do not infer permission from technical access. On missing authority, changed SHA, missing evidence or a shared preservation risk, stop that check and report it rather than improvising.

**Publication and exit.** Publish one focused evidence-linked report in the existing DRACI directory and update this handoff with a concise outcome. Limit writes to those DRACI documents on `main`. Review the exact diff, repeat the continuous-improvement review until a full pass finds no meaningful corrections, and independently refetch the published commit and files. Stop for Rob and Priya's review. Do not proceed automatically to removal or archival.

**Instruction continuous-improvement review (before launch).** Pass 1 checked the 12-row partition (7+4+1), excluded the 11 already removed and the other nine held/KEEP refs, distinguished remote dependency from local worktree retention, and required evidence rather than metadata-only recovery assumptions. Pass 2 rechecked preservation boundaries, existing access, exact-SHA drift, independent verification, separate approval and publication; no further meaningful instruction changes identified. This review concerns the handoff instructions, not Codex's future execution.

---

## December 20, 2026 — Approved staged CRM remote cleanup (COMPLETED WITH TWO BLOCKED)

**COMPLETED WITH TWO BLOCKED · STOP for Rob and Priya.** On December 20, 2026, Codex removed 11 approved remote branch names from [DarkPiglet/Weekly-Logger-Search-Application](https://github.com/DarkPiglet/Weekly-Logger-Search-Application) (ID 1345649290). All 21 remaining branches kept their original tips, including both Batch B names. No tag changed. The 12 previously blocked candidates remain outside this run.

### Execution manifest

[Approved instruction](https://github.com/DarkPiglet/DarkPiglet/blob/11efde43aff64b32d3a4fb76d3f62f28497af51c/DRACI/Handoff.md#L3-L17) · [Local verification](https://github.com/DarkPiglet/DarkPiglet/blob/11efde43aff64b32d3a4fb76d3f62f28497af51c/DRACI/CRM-Branch-Local-Evidence-Verification-20261220.md#L13-L44) · [Preparation plan](https://github.com/DarkPiglet/DarkPiglet/blob/11efde43aff64b32d3a4fb76d3f62f28497af51c/DRACI/CRM-Branch-Cleanup-Preparation-20261220.md#L15-L46)

Names are relative to `refs/heads/`. Every observed SHA matched both manifests. Before each Batch A deletion, I checked the repository ID, default branch and expected heads. GitHub reported no protected flags, open pull requests or published releases. No new dependency surfaced. Git checked all advertised heads and tags, then required the exact SHA with `--force-with-lease`. A dry run rejected a stale lease and accepted the correct one. After each deletion, fresh Git and GitHub API reads confirmed absence and exact agreement on every remaining head. Batch A postchecks ran from 16:05:48 through 16:07:29 UTC.

| Row | Remote branch | Expected = observed SHA | Preflight | Action | Independent postcheck |
|---|---|---|---|---|---|
| 08 | `codex/integrate-monthly-drafts-maintenance` | `4a8f082b7b08b89b651a1778e4d8c608adabab54` | PASS | Deleted | Absent · 31 remain |
| 09 | `codex/independent-gogreen-db` | `4164b9362c6c538197c0ed426aa6ae66ac933588` | PASS | Deleted | Absent · 30 remain |
| 10 | `codex/box-order-workflow` | `b88b2f1da52dae5008f2947c59795fc167b9c90a` | PASS | Deleted | Absent · 29 remain |
| 11 | `codex/crm-v10-test-13-site-agreements` | `745cca6c39d5c8ffa15f92ad68f01bebd63a1f2f` | PASS | Deleted | Absent · 28 remain |
| 13 | `codex/business-rule-guardrails` | `90d6a102d5eb97aeb17af7f90641e1d79a0bdc0b` | PASS | Deleted | Absent · 27 remain |
| 14 | `codex/deployment-path-portability` | `78970947ea657dce4f3044ee94eebc007392d3d0` | PASS | Deleted | Absent · 26 remain |
| 15 | `codex/deployment-update-safety` | `17a62e4a6f3378908b63020a5270f2fc0982129e` | PASS | Deleted | Absent · 25 remain |
| 21 | `codex/crm-test22-five-coverage-tests-20261021` | `89c70f57eca668f4e4459ddb6c6d080f8cb9498b` | PASS | Deleted | Absent · 24 remain |
| 24 | `codex/stage4-backup-path-validation-20261025` | `5557fd15d6a412861629062a4bca6563c087d2ac` | PASS | Deleted | Absent · 23 remain |
| 25 | `codex/crm-22-1-ui-test-assertions-20261107` | `7d959edcdd63830b88c244668a37977b6498fcc3` | PASS | Deleted | Absent · 22 remain |
| 28 | `codex/october13-crm-work` | `3db33ca6ad96ecf72075dc2428069c2d8918ba0c` | PASS | Deleted | Absent · 21 remain |
| 30 | `codex/crm-contact-save-fix` | `d502271dd66fa5b0a9491c7ec67e54b51cdbd0c6` | BLOCKED | Skipped | Present · unchanged |
| 32 | `codex/test22-manual-findings-20261026` | `07e779f161671d509ef60622072605f461aa2af7` | BLOCKED | Skipped | Present · unchanged |

**Batch A recovery.** All 11 tips remain reachable from [unchanged master](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/aed51b313311a80d33d5f52174aa56db053633a6). Codex verified local branches at each exact tip, ten in the primary checkout and row 25 in `CRM221TestFix1` without an upstream. The ten primary branches were not checked out. Their tracking settings may become stale. No local branch, checkout or tracking configuration was changed.

**Preservation checks.** Under `DESKTOP-UH85JC0\Dev`, the [row 24 log, UI evidence and isolated history](https://github.com/DarkPiglet/DarkPiglet/blob/11efde43aff64b32d3a4fb76d3f62f28497af51c/DRACI/CRM-Branch-Local-Evidence-Verification-20261220.md#L52-L56) passed recheck. The Stage 5 log and both UI source hashes matched. The staged previews still contained one and 81 paths respectively. All 37 UI evidence files were present, nonempty and hashed (D2/F1/I1/P1 · 5/14/9/9). All 16 TRX hashes matched the local verification run. The isolated chain remained `02bad2fa → 86a1dffc → 3db33ca6`. No evidence, application, package or database was modified.

**Batch B recovery gate.** The [existing local copies](https://github.com/DarkPiglet/DarkPiglet/blob/11efde43aff64b32d3a4fb76d3f62f28497af51c/DRACI/CRM-Branch-Local-Evidence-Verification-20261220.md#L58-L69) share one VM. No independently durable destination with existing authorization for these Git objects was established. Both remote names remain in place. No preservation write or restore test ran. A later attempt needs an approved off-VM location with create-only write and readback access, followed by isolated recovery of each exact commit and tree. No other ref or tag was created.

Any restoration of a deleted name requires separate authorization. Check that the name is still absent and recover only its recorded SHA. Never overwrite a replacement. No subsequent cleanup phase was launched.

### Original approved instructions

**Rob's decision.** Rob authorized a controlled attempt to remove up to 13 exact CRM remote branch names today, with no pressure to reach 13: Batch A (11) first, Batch B (2) only if independent durable recovery and a successful restore test are demonstrated. After the completed execution report, return to the 12 previously blocked REMOVE candidates in a *new, separately authorized* assignment. This entry records the approved scope; it does not itself launch Codex. The previous read-only assignment is completed, not renewed.

**Authority and source.** On Rob's normal three-paragraph Codex launch, use the [December 20 local verification report](CRM-Branch-Local-Evidence-Verification-20261220.md) and [32-ref preparation plan](CRM-Branch-Cleanup-Preparation-20261220.md) as authoritative exact-SHA manifests. Operate only on remote `refs/heads/` in `DarkPiglet/Weekly-Logger-Search-Application` (not this documentation repository). Do not rerun the retrospective. Verify remote repository identity, exact name and full SHA against the report immediately before *each* deletion; reject changed refs, newly protected refs, active consumers, or missing evidence. Use expected-SHA/lease-guarded deletion where supported; if not supported, stop and report rather than performing an unguarded deletion.

**Batch A — exact 11 remote refs approved conditionally:** `codex/integrate-monthly-drafts-maintenance` (4a8f082b7b08b89b651a1778e4d8c608adabab54); `codex/independent-gogreen-db` (4164b9362c6c538197c0ed426aa6ae66ac933588); `codex/box-order-workflow` (b88b2f1da52dae5008f2947c59795fc167b9c90a); `codex/crm-v10-test-13-site-agreements` (745cca6c39d5c8ffa15f92ad68f01bebd63a1f2f); `codex/business-rule-guardrails` (90d6a102d5eb97aeb17af7f90641e1d79a0bdc0b); `codex/deployment-path-portability` (78970947ea657dce4f3044ee94eebc007392d3d0); `codex/deployment-update-safety` (17a62e4a6f3378908b63020a5270f2fc0982129e); `codex/crm-test22-five-coverage-tests-20261021` (89c70f57eca668f4e4459ddb6c6d080f8cb9498b); `codex/stage4-backup-path-validation-20261025` (5557fd15d6a412861629062a4bca6563c087d2ac); `codex/crm-22-1-ui-test-assertions-20261107` (7d959edcdd63830b88c244668a37977b6498fcc3); `codex/october13-crm-work` (3db33ca6ad96ecf72075dc2428069c2d8918ba0c). Confirm local evidence remains preserved independently, including 37 UI test/evidence files and isolated October 13 history. Remote removal may leave stale upstream tracking; do not alter local branches/worktrees to fix that during this task.

**Batch B — exact 2 remote refs conditionally approved:** `codex/crm-contact-save-fix` (d502271dd66fa5b0a9491c7ec67e54b51cdbd0c6); `codex/test22-manual-findings-20261026` (07e779f161671d509ef60622072605f461aa2af7). First create independently durable recovery references/copies outside the single-VM failure domain, under already authorized storage access, and perform a real non-destructive restoration test for each exact SHA; verify recovered object and tree identity. These narrow preservation writes are authorized *only* for these two refs. If no suitable independent destination or permission is available, mark BLOCKED and skip that ref; do not improvise storage, overwrite existing backups, or request access without reporting the exact need. Do not delete either ref based only on local object presence.

**Hard boundaries.** No local branch deletion, worktree removal/reset, checkout of dirty trees, stash, clean, application/source/test modification, package/database/log modification, historical link rewrite, other remote ref/tag modification, or audit-ledger archival. Keep both KEEP refs, four pending-review refs, the archive candidate, and all 12 blocked REMOVE refs unchanged. For each permitted remote deletion independently verify absence and that all unapproved refs remain unchanged. Stop affected operations on SHA drift, preservation uncertainty, API inability to enforce exact-tip deletion, failed independent verification, or new dependencies; stop the entire batch if the risk is shared. Do not force a target count.

**Publication and exit.** Publish a concise execution manifest and completion note here on `main`, listing each exact name, expected/observed SHA, preflight, independent evidence, deletion outcome, postcheck, skipped/blocked reason and recovery source. Do not call an action complete without independent verification. Review the exact documentation diff and repeat the continuous-improvement review until a full pass finds no meaningful improvements. Independently refetch the published result. Stop for Rob and Priya's review; do not launch the next 12-branch cleanup automatically. If a remote ref must be restored, stop and obtain separate authorization; never overwrite a replacement ref.

**Instruction quality loop:** Pass 1 checked all 13 exact names/SHAs against the published manifest and tightened the conditional preservation authorization, remote-only scope, and guarded-delete requirement. Pass 2 checked stop conditions, batch separation, evidence handling, publication, and the 12 blocked/5 other held refs; no further meaningful instruction defects identified. This review does not substitute for execution-time checks.

---

## December 20, 2026 — CRM local-evidence verification follow-up (COMPLETED)

**COMPLETED · STOP for Rob and Priya’s review.** The [local verification report](CRM-Branch-Local-Evidence-Verification-20261220.md) proposes 13 names for separate removal approval. Twelve other removal candidates remain blocked. No CRM refs were changed or archived. The original launch instructions follow for the record.

**Authorization and objective.** Rob approved publication of this documentation-only follow-up instruction. Rob reports that Codex has GitHub and local VM workspace access; Codex must verify actual readable paths and permissions before relying on that access. On Rob's separate normal three-paragraph launch, perform a focused **read-only** verification of the remaining CRM branch-cleanup safeguards, using [the completed 32-ref action plan](CRM-Branch-Cleanup-Preparation-20261220.md), reconciliation and earlier handoffs as authoritative evidence. Do not repeat the broad GitHub investigation or the retrospective. This handoff publication does not launch Codex or authorize cleanup.

**Scope.** (1) For action-plan rows 08–28, the 21 master-reachable REMOVE candidates, check exact repository/name/tip SHA, live workspace/upstream/recovery dependencies, protected evidence and any branch-protection or external-consumer limitation accessible to Codex; return a precise list of refs eligible for Rob's separate removal approval, conditional on any outstanding execution-time safeguards; do not imply that master reachability alone establishes local preservation. (2) For rows 29–32, check local recovery copies, Git object availability, original exact tips, documentation and independent restore feasibility; keep blocked if recoverability is not established. (3) For rows 03–06, reconcile the specifically identified local audit/test, Designer, capitalization-test/link, maintenance-workspace and excluded-handoff evidence; inspect only authorized paths, compare hashes/content and document the minimum preservation action. Resolve independently what the local VM evidence permits. (4) Keep rows 01–02 untouched. Keep row 07's audit-ledger archive as a separate approval-controlled task; its rationale is already documented, so do not duplicate it.

**Local access and safety.** First establish the actual accessible VM paths, repository identities and custodians. GitHub access alone does not prove local access; if a protected location is inaccessible or not authorized for reading, identify its exact custodian and minimum needed verification rather than guessing. Read-only inspection must not reset, clean, checkout, stash, modify or delete dirty worktrees, untracked files, databases, packages, logs or other protected evidence. Do not alter source, tests, documentation links, remote refs, tags or archives during verification. Never infer that a branch is safe to delete solely because its tip is master-reachable. Preserve evidence independently before any later approved removal.

**Deliverable and gate.** Produce one concise, evidence-linked verification report in the existing DRACI area with each exact ref's PASS/BLOCKED status (PASS only where required read-only evidence is actually verified), observed SHA, local evidence checked, genuinely unresolved dependencies, minimum owner/action, and the proposed approval batches. Report inaccessible evidence as NOT VERIFIED/BLOCKED rather than inferring a pass. Distinguish read-only checks completed now from safeguards that must be rechecked immediately before execution. Include a clear stop/recovery plan, but **do not delete, merge, rename, archive, tag, rewrite links or change CRM code or local work**. Authorized documentation publication is limited to this verification report and a completion/status update to this handoff on `main`, after reviewing the exact diff and repeating the continuous-improvement review until a full pass finds no meaningful defects. Independently refetch and verify publication; if verification fails, report it as unverified. Stop and return the report link, commit, exact proposed refs and only genuine blockers for Rob and Priya's review. **All actual branch deletion, archival, and other preservation writes require separate explicit approval.**


**Instruction continuous-improvement review (completed before launch).** Pass 1 corrected three material ambiguities: reported VM access is not independently confirmed access; master-reachable tips do not alone establish safe local preservation; and PASS must be based on completed read-only checks, not presumed access or future safeguards. Pass 2 re-reviewed the revised scope, 32-row partition, authorized read-only boundaries, separate approval, evidence limitations, publication and handoff status; no further meaningful improvements identified. This reviews instruction quality only, not the future operational verification. No Codex launch or cleanup is authorized.
---

## December 20, 2026 — CRM branch cleanup preparation assignment (COMPLETED)

**COMPLETED · December 20, 2026.** The [32-branch action plan](CRM-Branch-Cleanup-Preparation-20261220.md) was published and independently verified in [ed898cdb](https://github.com/DarkPiglet/DarkPiglet/commit/ed898cdb9ed8a189a08ae99c626a0be2232e12d5). No cleanup was authorized or performed. **STOP for Rob and Priya’s review.**

**Original instruction (reviewed in two passes).** This is the authoritative assignment for the next documentation/read-only preparation stage, not permission to clean up. Rob and Priya reviewed the 32-branch reconciliation and agreed on the disposition approach, subject to the evidence and execution gates below. Use [the December 20 reconciliation](CRM-Branch-Retention-Reconciliation-20261220.md), [the focused follow-up](CRM-Branch-Retention-Followup-20261220.md), and existing governance as settled evidence; do not restart the retrospective or branch-by-branch review.

**Objective.** Prepare one exact, evidence-linked cleanup action plan for the 32 reviewed CRM remote branches in `DarkPiglet/Weekly-Logger-Search-Application`. Confirm repository identity, current remote refs and full SHAs; compare them with the recorded cutoff. A changed tip or newly discovered dependency is an exception to investigate narrowly, not automatic clearance. Distinguish classification decisions now from safeguards to perform only after separate cleanup approval.

**Two KEEP refs.** Keep `master` and `crm-22.1-r5-manual-layout-fixes` untouched. The latter remains a qualified release/recovery reference for now; considering a release tag after observation is a separate future decision, not part of this assignment.

**Four PRESERVE PENDING REVIEW refs — resolve only named blockers within authorized read-only access:**
- `codex/crm-option-a-p1-20261029`: reconcile distinct audit writer/tests with the protected 328-entry local checkout and separate local guard/smoke evidence. Do not access protected local material without existing authorization; specify the custodian, evidence and exact minimal check if unavailable.
- `codex/crm-22-1-contact-method-phase1-20261203`: account for the 30 branch-based shared links, two Designer records absent from master and separate local Designer evidence. Recommend stable reference targets only after verifying they retain required content.
- `codex/crm-22-1-case-only-persistence-20261202`: preserve a verifiable reference to the original revision containing the two subsequently removed regression tests and stabilize the five branch-based documentation links.
- `codex/crm-22-1-maintenance-20261103`: determine whether the protected workspace still depends on the ref and whether its excluded local handoff has unique evidence; escalate only unavailable access or an actual conflict.
A remote branch is not a substitute for protected local evidence: preserve that evidence independently, and do not treat deletion of the remote ref as permission to alter local work. Do not automatically promote any pending ref to REMOVE when evidence remains inaccessible. Do not rewrite historical links or change refs during preparation.

**One ARCHIVE CANDIDATE.** `codex/crm-audit-ledger-20261027`: specify a recoverable archive manifest for the unique source, test project, relevant original commits and failure/SDK logs, including how to match local logs to the recorded failure. The compiler error and 0/9 tests run are established; do not mislabel the design as disproved or the implementation as validated. Check whether the existing DRACI/technical record already explains the attempted approach, observed failure and reason for changing direction. Add only a concise, sourced decision note if a meaningful rationale is actually supported but missing; otherwise state that no edit is needed. Do not create or test an archive in this preparation stage.

**Twenty-five REMOVE CANDIDATES.** Carry forward the 25 exact names and reviewed tips from the reconciliation. For each, perform a proportionate final read-only pre-cleanup check: current full SHA versus reviewed SHA, new unique work, active references, protected evidence/recovery obligations and branch protection. Report passing refs in a compact exact-action manifest and discuss only exceptions. A branch deletion does not preserve otherwise unreachable commits; any necessary preservation reference must be verified before later removal. For each ref, distinguish a completed read-only check from a later execution-time prerequisite and give a clear PASS/BLOCKED status. No removal is approved.

**Deliverable and publication.** Publish one concise action plan at `DRACI/CRM-Branch-Cleanup-Preparation-20261220.md` in `DarkPiglet/DarkPiglet` on `main`, with a 32-ref disposition/verification manifest, exact proposed actions, blocked refs and the minimum owner/action for each blocker, archive prerequisites, execution order and recovery/stop conditions. After Codex completes and verifies publication, update this pending assignment's status to COMPLETED with a report/commit link; preserve the original instruction and all history. Do not leave a second contradictory READY entry. Update other existing authoritative documentation only for a demonstrated meaningful omission; no duplicate retrospective or new governance policy. Review the exact diff and repeat the continuous-improvement pass until no meaningful deficiencies remain. Independently fetch the published files and verify content, paths, branch and commit. If publication cannot be verified, report that plainly and do not claim completion.

**Hard boundaries and stop.** This assignment authorizes authorized read-only checks and the narrowly specified documentation publication only. Do not modify CRM application/source/tests, local workspaces, packages, databases, protected evidence, remote branch refs or tags; do not create an archive, delete/rename/merge branches, or execute cleanup. Do not request Rob to decide questions Codex can resolve from authorized evidence. Stop after publishing and return the commit, report link, concise exact-action list and genuine blockers for Rob and Priya's separate approval. Rob's normal three-paragraph instruction launches this assignment; the handoff alone does not.

**Preparation-instruction quality review (December 20):** Pass 1 corrected the document title placement, clarified how to close the pending assignment without contradictory statuses, and distinguished remote-ref cleanup from protected local evidence and execution prerequisites. Pass 2 rechecked scope, all 32 dispositions, evidence limitations, publication, authorization and nonduplication; no further meaningful instruction defects found. This review does not verify operational evidence or authorize cleanup.

---

## December 20, 2026 — Continuous review of follow-up assignment and governance

**REVIEW COMPLETED · CODEX NOT LAUNCHED.** Reviewed the complete December 20 follow-up assignment, its DRACI handoff entry, and the applicable governance amendment together against authority, scope, evidence, publication, safety, proportionality and consistency with the December 19 inventory. **Pass 1 — three material clarifications:** (1) The follow-up assignment's conditional publication wording could imply the earlier documentation approval covered publication of future Codex findings; clarified that a separate Codex launch or explicit authorization must identify exact publication paths and target branch. (2) Historical review outcomes were presented too definitively; clarified that they are preliminary decisions subject to new evidence, and named the four conditional branches. (3) The governance's retention-analysis-complete label could obscure unresolved local blockers; explicitly marked completion with identified blockers and no clearance for affected refs. Also clarified treatment of any branch-tip drift/new refs. **Pass 2 — zero further meaningful improvements identified:** Re-reviewed the full revised assignment, handoff entry and section 9 governance rule for contradictions, branch preservation, permission gates, complete reporting, and needless repetition. No additional material changes needed. This is a documentation quality review, not a Git/operational evidence verification or Codex execution. The original inventory and exact-ref removal approval remain separate.

---

## December 20, 2026 — Focused CRM branch-retention follow-up prepared

**READY FOR ROB'S SEPARATE CODEX LAUNCH · NOT EXECUTED.** Rob approved publication of the [focused follow-up assignment](CRM-Branch-Retention-Followup-Assignment-20261220.md) and the corresponding cross-project governance refinement in [Approved-Rules.md](../Development%20Governance/Approved-Rules.md). The December 19 32-branch inventory remains the baseline, not a cleanup authorization. The preliminary review agreed to retain `master` and `crm-22.1-r5-manual-layout-fixes`; several pending branches require evidence checks, with review paused at Option A P1. Codex should resolve all reasonably accessible read-only evidence questions before returning only genuine blockers and decisions. No Codex run, protected access, archive, branch change or removal has been authorized or performed by this documentation publication.

---

## December 19, 2026 — CRM branch inventory and retention recommendations complete

**STOP for Rob and Priya’s review.** [CRM branch inventory and retention review](CRM-Branch-Inventory-Review-20261219.md) covers all 32 remote CRM branches against `master` at `aed51b31`. Recommendations total 2 KEEP, 12 PRESERVE PENDING REVIEW, 2 ARCHIVE CANDIDATE and 16 REMOVE CANDIDATE. The report identifies recovery, local evidence and reference dependencies. No cleanup was performed or authorized. Rob decides any later action on exact refs separately.

---

## December 19, 2026 — Next Codex assignment: CRM branch inventory and retention recommendations

**READY FOR ROB'S NORMAL CODEX INSTRUCTION · NOT EXECUTED.** Rob approved this separate, read-only inventory and documentation task after adopting the four DRACI governance additions in `Development Governance/Approved-Rules.md` (commit `797147de92ed23c33f3032db35e1dee40bf3b169`). The earlier proposed checklist below is historical; this entry records the current assignment. No branch cleanup decision has been made.

**Objective and scope.** Inventory every current remote branch of `DarkPiglet/Weekly-Logger-Search-Application` (the December 19 retrospective counted 32), and recommend a disposition for each by its **existing exact name**. Reuse the December 19 Stage B branch-retention appendix and the November 7 cleanup inventory; refresh their evidence instead of repeating the process retrospective. Check relevant `DarkPiglet/DarkPiglet` and `DarkPiglet/GoGreenMonthlyDrafts` refs only where needed to establish CRM lineage, dependencies or preservation, and identify any such refs explicitly. This is an inventory of known remote refs, not a search of unrelated repositories or protected local workspaces. If branch counts or tips have changed, report the observed state and cutoff rather than forcing the old count.

**Sources and preflight.** Read root `AGENTS.md`, this full current handoff (paginate if a tool truncates it), current shared and CRM handoffs, approved governance, the DRACI framework, the Stage B appendix and November 7 inventory. Verify repository/default branch, remote identity and each observed branch tip before drawing conclusions. Use authorized remote read-only evidence and already accessible sanitized records. Do not alter or inspect protected/dirty local checkouts, operational databases, packages, settings, credentials or customer records. A remote-only inventory cannot establish the contents of inaccessible local-only branches or worktrees; name that gap and preserve affected refs pending review.

**Per-branch finding.** For each current CRM remote branch, give exact name and full tip SHA; its apparent purpose and relevant version or feature; starting/merge relationship to the current default branch; whether commits and meaningful file changes are unique, integrated, equivalent, or not established; linked handoffs, tests, release/rollback needs and references where material; and one proposed status: **KEEP**, **ARCHIVE CANDIDATE**, **REMOVE CANDIDATE**, or **PRESERVE PENDING REVIEW**. Give a specific, evidence-linked reason and any remaining question for each branch. A unique commit count alone does not prove unique behavior; a merged branch alone does not prove there are no evidence or recovery dependencies. Group demonstrably equivalent background evidence in the explanation, but retain a distinct recommendation and reason for every branch. Do not claim that an archive or removal has happened.

**Decision standard.** KEEP when the branch is an active base, ongoing work or needed operational/recovery reference. ARCHIVE CANDIDATE when unique history or evidence merits recoverable retention after a separately designed and verified archive. REMOVE CANDIDATE only when the evidence supports no unique work or needed dependency and the exact ref has been checked; that label is a proposal, not deletion approval. PRESERVE PENDING REVIEW whenever uniqueness, local-only state, a reference or recovery dependency cannot be resolved safely. Explain why an apparently stale branch fits its category. Do not rename historical branches or apply the new naming convention retroactively; map their purposes in the report. Use the convention only for future authorized branch creation.

**Deliverable and limits.** Publish one concise evidence-linked inventory at `DRACI/CRM-Branch-Inventory-Review-20261219.md` and a short completion/pointer entry at the top of `DRACI/Handoff.md` in the shared documentation repository, preserving all earlier history. This authorization covers only those two documentation files and normal documentation-only publication to `main` after exact-diff review; if publication is blocked, give the complete result in the Codex response and mark publication NOT VERIFIED. No application source, tests, builds, databases, branch creation/rename/merge/archive/deletion, workspace reset, releases, deployment or live operations. Do not prepare an archive or execute cleanup. Rob will decide any later exact archive or removal separately.

**Review and exit.** Review the complete report and handoff addition repeatedly for all-ref coverage, correct tips, traceable reasons, known-versus-unknown evidence, dependencies, proportionate effort and permission boundaries. Correct meaningful issues and stop only after a full review pass finds no further meaningful improvement; report unresolved gaps honestly. Independently fetch the published files and verify exact content, changed paths and commit. Return counts by proposed status, the highest-risk preservation dependencies, report link and the decisions Rob must make next. **STOP for Rob and Priya's review.** Rob's normal three-paragraph Codex launch starts this task; this handoff does not itself run it.

---

## December 19, 2026 — Proposed development checklist for Rob's review

**RETROSPECTIVE CONSOLIDATION COMPLETE · PROPOSED, NOT ADOPTED.** This checklist distills the completed development-process retrospective. It is not a new investigation or a change to approved governance.

1. **Business-rule decisions:** Before implementing consequential writes, specify which user action or event permits the change, including important cancellation or retry exceptions. Record the decision in the existing handoff.
2. **Accepted fixes and integration:** When combining candidates, trace each consequential accepted fix and test case to the exact integrated build. Flag missing continuity evidence before release.
3. **Purposeful testing:** Reuse valid evidence when inputs and behavior are equivalent. Repeat a test only to resolve a named uncertainty or changed prerequisite; use realistic fictional volume where scale affects behavior.
4. **Release qualification:** Verify that accepted corrections are present in the actual release candidate and that the packaged artifacts match the qualified build.
5. **Preservation and recovery:** Retain isolated testing, recovery copies, and independent publication checks; preserve unique branch evidence until a separately approved archive decision.
6. **Lean documentation:** Keep consequential decisions, case results, build identities, and unresolved exceptions in the existing authoritative handoff rather than creating duplicate tracking systems.

**Continuous review loop:** Reviewed for traceability to the retrospective, ambiguity, duplication, proportionality, and scope. Consolidated overlapping test/release items and avoided introducing new approval gates. No further meaningful improvement identified in this draft.

**Review gate:** Rob and Priya decide which proposed practices to adopt. Do not infer adoption or modify governance. DT Associate and GoGreen remain separate, unconfirmed operational verification items. No code, database, build, email, or branch changes authorized. After approval, proceed separately to branch preservation and cleanup planning, then Version 1 baseline.

---

## December 19, 2026 — CRM development-process retrospective

**COMPLETE · STOP for Rob and Priya’s review.** Rob’s [reported daily-use acceptance](https://github.com/DarkPiglet/DarkPiglet/blob/182f73a5398a06bb3fc24c7932eccc8a7100a967/DRACI/Handoff.md#L450-L466) stands. The review verified the linked records through December 19. Results below are as reported. The records do not establish hours lost or saved.

**Main finding (inference).** A recurring source of rework was having to reconstruct which rule, input or build a passing result covered. Recording that link when the decision is made would help the next person reuse the result safely.

### Where effort went

| Evidence | What caused the detour and what helped |
| --- | --- |
| [October 14 · Authority](https://github.com/DarkPiglet/DarkPiglet/blob/182f73a5398a06bb3fc24c7932eccc8a7100a967/DRACI/Handoff.md#L335-L340) | Codex read a truncated handoff and implemented an older authentication plan during a documentation-only assignment. Isolation contained the mistake. Reading the complete instruction before acting could have prevented it. |
| [October 27 · Recovery](https://github.com/DarkPiglet/DarkPiglet/blob/182f73a5398a06bb3fc24c7932eccc8a7100a967/Shared%20Notes/Handoff.md#L4816-L4824) | The corrected copy lacked subsequent edits. Preserving both versions and comparing individual changes exposed a real conflict. Replacing the newer copy would have lost work. |
| [November 2 · Drafts](https://github.com/DarkPiglet/DarkPiglet/blob/182f73a5398a06bb3fc24c7932eccc8a7100a967/Shared%20Notes/Handoff.md#L4365-L4376) | Three fictional tests passed with follow-up recorded at draft creation. The [November 5](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/CRM-22.1-Nov05-Corrections-Completed-20261105.md#L15-L22) correction removed that write and passed six focused checks. The first tests covered rollback and retry under the earlier assumption. Whether the rule changed or was misunderstood is unknown. |
| [November 6 · Exports](https://github.com/DarkPiglet/DarkPiglet/blob/182f73a5398a06bb3fc24c7932eccc8a7100a967/Shared%20Notes/Handoff.md#L3587-L3594) | A snapshot predicted 599 RCLog rows against 608 exported. A [replacement snapshot](https://github.com/DarkPiglet/DarkPiglet/blob/182f73a5398a06bb3fc24c7932eccc8a7100a967/Shared%20Notes/Handoff.md#L3541-L3555) reconciled all 608 without changing the workbook. Pairing inputs earlier could have avoided a comparison. Valid structure checks were reused. |
| [November 7 · Test environment](https://github.com/DarkPiglet/DarkPiglet/blob/182f73a5398a06bb3fc24c7932eccc8a7100a967/Shared%20Notes/Handoff.md#L3330-L3336) | Doubling the timeout from 90 to 180 seconds still ran no tests. The retry was useful because its log exposed a connection failure. The same command passed 6/6 in an approved alternate environment. |
| [December 3 · Manual work](https://github.com/DarkPiglet/DarkPiglet/blob/182f73a5398a06bb3fc24c7932eccc8a7100a967/Shared%20Notes/Handoff.md#L1930-L1936) and [December 7 · Scale](https://github.com/DarkPiglet/DarkPiglet/blob/182f73a5398a06bb3fc24c7932eccc8a7100a967/DRACI/Handoff.md#L414-L432) | Two proposed manual checks duplicated proven paths. A different test warranted a repeat at realistic volume. After GoGreen closed, contact-card refresh failed on two builds. The one-contact fixture had missed it. |
| [December 14–15 · Release](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L59-L65) | A blank ledger left eight passes and one mixed result unmapped to individual cases. The accepted layout was outside Git, so release required [recovering 14 files](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/docs/investigations/2026-12-15-crm221-r5-release-qualification-result.md#L5-L12). The team [verified 315 packaged files](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L1-L9), checked persistence in isolation and independently verified publication. That established staging readiness but left continuity with earlier local work uncertain. |

### Ranked recommendations for the next project

1. **Connect accepted behavior to the release (high benefit, modest effort).** When combining candidates, Codex should link each affected case ID and result to its tested build in the existing handoff. Reuse proven matches. Flag missing evidence and ask Rob to decide any proposed exclusions before promotion.
2. **Settle consequential events early (high benefit, low effort).** For a new business rule, Rob names the event permitting a write. Priya challenges one exception, such as cancellation. Codex tests both on fictional data. Reuse settled decisions.
3. **Give each repeat a purpose (moderate benefit, low effort).** Before requesting another attempt, Codex names the failed prerequisite or missing observation. Use larger fictional datasets only where scale matters. Reserve Rob’s time for judgment and workplace-only checks.

**Suggested decision.** Rob and Priya could try the first proposal at the next integration involving separate candidates. At release review, Priya can check which practices were used and compare unmapped cases, late rule corrections and retries that never reached a test with the examples above. Retain changes that reduce rework without weakening safeguards. Simplify or drop extra work with no benefit. Treat weak comparisons as inconclusive. No governance change is adopted.

### Unconfirmed operational follow-ups

The installed build remains unverified. A later build may already contain corrections. If separately authorized, first compare the installed CRM and GoGreen binaries with the release manifest. Check only remaining gaps.

- **[DT Associate](https://github.com/DarkPiglet/DarkPiglet/blob/182f73a5398a06bb3fc24c7932eccc8a7100a967/DRACI/Handoff.md#L30-L51).** December 3–4 reports describe protections absent from the reviewed R5 paths. In CRM 22.1, the Site’s assigned DT Associate must remain fixed. Ordinary Site saves and Activity recording must preserve it. If needed, reuse fictional cases with a stale Site value and a different Activity actor. Future login-based ownership remains undecided.
- **[GoGreen](https://github.com/DarkPiglet/DarkPiglet/blob/182f73a5398a06bb3fc24c7932eccc8a7100a967/DRACI/Handoff.md#L68-L109).** The reviewed reader can include replaced addresses. Draft verification leaves the send outcome unknown. Once Rob defines eligibility and send confirmation, check fictional recipient lists and follow-up dates across success, cancellation, failure and retry. January 2027 production validation remains **NOT RUN**.

**Keep** isolation, recovery copies and independent verification. **Change** the handoff to link each consequential result to its rule and build. **Stop** asking for repeats that would add no evidence. No follow-up work is authorized.

---

## December 19, 2026 — Next Codex assignment: CRM development-process retrospective (analysis only)

**READY FOR ROB'S NORMAL CODEX INSTRUCTION — NOT EXECUTED.** This assignment supersedes the previous *next assignment* for planning purposes, without invalidating its completed analysis. The priority is the original DRACI objective: understand the development process and improve future project execution, **not** reopen CRM 22.1 acceptance or launch a general defect investigation.

**Read and scope.** Read root `AGENTS.md`, the approved development governance, current shared/CRM handoffs, the DRACI framework and the completed Stage B and prioritized follow-up reports below. Reuse existing cited evidence before searching more history. Produce a **concise, evidence-based process retrospective**, focused on:
1. Where time was lost: repeated attempts, integration/release detours, unclear requirements or business rules, incomplete handoffs, unnecessary checks, test-environment friction, and recovery/reconciliation loops. Distinguish unavoidable complexity from preventable rework; do not invent time estimates.
2. Why the important detours happened: root causes versus symptoms, with concrete dated examples and source references. Distinguish verified facts, reported observations, inferences and unknowns.
3. What worked: preservation, isolation, targeted fictional tests, reconciliation, staged release checks, handoff review, and any other practices demonstrably worth retaining.
4. **Smallest practical improvements** for future work: rank by likely benefit and effort; identify a specific trigger, owner or checkpoint where useful. Prefer changes to existing practice over new bureaucracy. State tradeoffs and avoid treating every historical exception as a new permanent rule.
5. A brief **keep/change/stop** summary and a suggested next decision for Rob and Priya. Identify which improvements are recommendations rather than adopted governance.

**Separate application-verification track — record, do not investigate here.** Preserve DT Associate continuity and GoGreen recipient eligibility/send-date semantics as **unconfirmed operational follow-ups**. Note that a discrepancy in historical or published source does not establish behavior in Rob's installed executable; a later build may already contain a correction. For each, retain only the known evidence, the build/chronology uncertainty, and the smallest later verification gate. The current agreed CRM 22.1 rule is that a Site's assigned DT Associate remains fixed after assignment; ordinary Site saves and Activity recording must not change it. Future login-based ownership behavior is a separate, undecided project. Do not inspect protected operational data, installed binaries or local candidates under this assignment, and do not classify possible issues as confirmed defects.

**Permissions and limits.** This is documentation/analysis only. Authorized to **edit and publish only `DRACI/Handoff.md`** to add the completed report as a clearly titled section **above this assignment**, preserving the prior reports and history verbatim. No other file edits. No application code, databases, tests, builds, packaging, deployment, emails, branches/worktrees, archives or cleanup. No governance changes or implementation approvals. If publication is blocked, report the exact blocker and deliver the findings in the response; do not bypass protections.

**Continuous review loop and completion gate.** Before publishing, iteratively challenge the report for evidence accuracy, useful root-cause analysis, scope discipline, duplication, proportionality and actionable recommendations; correct meaningful defects until no meaningful improvements remain. Then publish the report, re-fetch and verify the published text and that only the authorized handoff file changed. Report the section title, commit and any remaining uncertainties. **STOP for Rob and Priya's review**; do not initiate follow-up work.

---

## December 19, 2026 — Prioritized CRM 22.1 retrospective follow-up

**December 19, 2026 · Prioritized analysis for Rob and Priya**

The authorized analysis is complete. **DT Associate continuity remains the highest priority, followed by GoGreen recipient eligibility before January’s mass-email validation.**

I verified the [controlling DRACI assignment](https://github.com/DarkPiglet/DarkPiglet/blob/08b51f3cecf872b93f7c208928c595bdafe1c8af/DRACI/Handoff.md#L3-L19) on `DarkPiglet/DarkPiglet` `main` at `08b51f3`. CRM `master` remains at `aed51b3`. The shared handoff, applicable instructions and approved governance remain unchanged from the completed review.

### 1. DT Associate continuity — highest priority

#### Verified findings

The published R5 source retains both overwrite mechanisms identified during Stage B.

| Operation | Current published behavior |
|---|---|
| Ordinary Site save | Changing another Site field can write the cached, hidden DT Associate value back to the database. |
| Direct Activity recording | FollowUp, BoxOrder, Pickup, PostersSent, ShippingLabel and Return can replace the Site assignment with the default Activity actor. |
| Date-field revision | The separate revision path suppresses the actor-based Site update. |
| New Site creation | Both repository insertion statements omit the explicit DT Associate default described in the December 4 candidate. |

[Site save](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Form1.vb#L1828-L1834) · [Repository persistence](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Data/CRMRepository.vb#L1207-L1226) · [Activity recording](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Data/CRMRepository.vb#L1922-L1939) · [Site creation](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Data/CRMRepository.vb#L1527-L1533)

The December 3 candidate reportedly passed 21 guard checks. The December 4 candidate subsequently passed 49 checks, including those guards, configured-operator attribution and Site creation behavior. Rob accepted the protections. Their implementation remained local.

The December 15 promotion reconciled 14 files against the accepted December 13 layout lineage. I found no documented decision deliberately reversing the earlier protections.

[December 3 acceptance](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L1868-L1874) · [December 4 results](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L1830-L1838) · [December 15 qualification](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/docs/investigations/2026-12-15-crm221-r5-release-qualification-result.md#L5-L19)

**Material unknowns:** The installed executable’s behavior, whether operational assignments have changed unintentionally, and the reason for the implementation discrepancy.

#### Decision required from Rob

My recommended business rule, subject to your approval, is:

- A newly created Site receives the configured default associate.
- An existing Site retains its assignment through ordinary saves, reuse and Activity recording.
- Recording who performed an Activity remains independent of Site ownership.
- Only an explicitly authorized correction or reassignment may change an existing assignment, with appropriate audit evidence.

Rob needs to confirm whether any of the six Activity types should intentionally change ownership and whether deliberate reassignment is currently permitted.

**Smallest subsequent check:** Once the rule is confirmed, compare the retained December 4 source and manifests against R5’s affected methods and establish the installed build identity. Reuse the existing fictional guard cases against the applicable release implementation, adding only the necessary new-Site, reuse and deliberate-correction checks.

No operational database inspection is needed to establish the source discrepancy. Establishing historical operational impact would require separate authorization.

### 2. GoGreen eligibility and dates — before January

#### Recipient decisions

CRM records selection and clearing intent. GoGreen reads active, valid email methods across linked active contacts, deduplicates them within each site and applies site suppression rules.

[CRM intent resolution](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Data/CRMRepository.vb#L284-L423) · [Replacement and clearing](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Data/CRMRepository.vb#L493-L543) · [GoGreen reader](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/GoGreenMonthlyDrafts/src/GoGreenMonthlyDrafts/Data/CrmRecipientReader.vb#L38-L138)

| Address condition | Demonstrable behavior | Recommended rule requiring Rob’s approval |
|---|---|---|
| Replaced address | Previous address can remain eligible. | Exclude unless intentionally retained for delivery. |
| Explicitly cleared | Current primary becomes inactive. Older active addresses can remain eligible. | Define whether clearing removes all delivery eligibility for that contact. |
| Intentional secondary | Active, valid secondary addresses can be included. | Preserve explicitly intended multiple recipients. |
| Unconfirmed legacy | An active, valid legacy address can remain eligible despite uncertain CRM intent. | Require confirmation or explicit approval before use. |

A blanket primary-only filter could exclude legitimate secondary recipients. Contact methods can also be shared across sites, so Rob should decide whether delivery eligibility is contact-wide or site-specific.

#### Draft creation and successful sending

**Verified:** The current monthly processor creates, reads back and verifies drafts. It records draft audit information without updating CRM follow-up or contact dates. The separate Graph send capability does not establish successful monthly sending.

The historical README remains inconsistent with this implementation.

A consequential retry condition also exists. A previously audited draft that cannot be found can be recreated. Its absence alone cannot establish whether somebody deleted, moved or sent it.

[Batch processor](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/GoGreenMonthlyDrafts/src/GoGreenMonthlyDrafts/DraftBatchProcessor.vb#L58-L108) · [Graph retrieval](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/GoGreenMonthlyDrafts/src/GoGreenMonthlyDrafts/GraphApiClient.vb#L330-L366) · [Application behavior](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/GoGreenMonthlyDrafts/src/GoGreenMonthlyDrafts/MainForm.vb#L307-L313)

**Recommended date rule for Rob’s decision**

| Outcome | Proposed treatment |
|---|---|
| Draft created or verified | No outreach date change |
| Confirmed successful send | Record the applicable follow-up once using the actual send date |
| Cancellation or failed send | Preserve existing dates |
| Partial success | Update only confirmed successful destinations |
| Retry or uncertain outcome | Reconcile prior send evidence before recreating or recording anything |

Rob must determine what constitutes sufficient send confirmation, whether both Site Follow Up and Contact Last Interaction should change, and how manually sent drafts are reconciled.

**Smallest subsequent check:** Use fictional contacts covering the four eligibility conditions, duplicate addresses and multiple intended recipients. Exercise draft and send outcomes through controlled substitutes where feasible. Preserve actual production validation as a separate authorized activity.

**January 2027 mass-email production validation remains NOT RUN / NOT VERIFIED.**

### 3. Release and test evidence

| Evidence | Established position |
|---|---|
| December 4 candidate | Reported 49/49 fictional checks. Retained local implementation. |
| December 15 R5 source | Verified integrated application commit `84954771`. |
| December 15 staged package | Reported 315/315 manifest matches, successful migration, contained startup and persistence checks. |
| December 19 daily use | Rob reports consistent use without observed issues and accepts 22.1. |
| Installed executable | Exact identity remains unverified. |

[Staging evidence](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L1-L17) · [Daily acceptance](https://github.com/DarkPiglet/DarkPiglet/blob/08b51f3cecf872b93f7c208928c595bdafe1c8af/DRACI/Handoff.md#L455-L461)

**Minimum evidence needed:** Under separate authorization, identify the executable Rob actually launches and compare its application binaries, including `CRM.dll` and the GoGreen assembly, against the final staged application manifest. Perform this read-only without launching CRM or opening its database. Investigate any mismatch before transferring existing acceptance evidence.

Retain the previous migration, recovery, export, order-form and layout results wherever their inputs remain equivalent. Additional verification should concentrate on the identified DT and recipient risks. If contact-refresh behavior changes, include a representative high-volume fictional fixture and the actual nested return sequence that previously exposed termination.

A broad regression rerun is unwarranted on the evidence currently available.

### 4. Branch retention

**No specific branch can presently be judged safe to remove.**

The [existing Stage B appendix](https://github.com/DarkPiglet/DarkPiglet/blob/08b51f3cecf872b93f7c208928c595bdafe1c8af/DRACI/Handoff.md#L385-L428) remains sufficient for this decision. Eight of the ten previously targeted CRM branches contained commits outside `master`.

Pruning remains blocked by:

- Unique implementation and historical documentation evidence.
- Unresolved local changes and candidate source continuity.
- CRM 22.0 rollback dependencies and subsequent data reconciliation requirements.
- R5 release and recovery evidence.
- Pending GoGreen validation.

A later archive decision requires exact ref identities, demonstrated equivalence or supersession, preservation of unique material, dependency clearance, integrity-verified recoverable copies, a successful recovery check and Rob’s explicit approval.

### 5. Recommended decision order

1. **Confirm DT Associate ownership rules**, then authorize the bounded continuity and installed-build comparison.
2. **Confirm GoGreen recipient and successful-send rules** before January validation.
3. **Defer branch cleanup** until outstanding evidence and recovery dependencies are resolved.

An installed-build mismatch would immediately elevate release identification. Evidence of unintended assignment changes or incorrect live recipients would elevate the corresponding issue to an operational investigation.

### Completion and publication status

- **Authorized analysis:** Complete.
- **Governance and review loop:** Completed with no further meaningful corrections identified.
- **Application, database, protected-file and live-email activity:** None.
- **Handoff edits, commits and pushes:** None. The current controlling assignment expressly prohibits publication.
- **Independent publication verification:** Not applicable.

All proposed checks and changes require separate authorization.

**STOP — Awaiting Rob and Priya’s review.**

---

## December 19, 2026 — Next Codex assignment: prioritize CRM retrospective follow-ups (analysis only)

**READY FOR ROB'S NORMAL CODEX INSTRUCTION; NOT EXECUTED.** Rob requested an ordered, read-only follow-up to the completed Stage B retrospective before deciding on any application, data or branch changes. This entry is the current controlling assignment. The [original Stage B report](#december-19-2026--crm-221-development-retrospective-original-stage-b-report) below was copied verbatim into this handoff after that investigation ended. Its original statements that publication was withheld describe the earlier run; the copy was subsequently committed as `d2b2ba9d187de6f07bf3510db286f25942d3c9d1`. Do not rerun or rewrite Stage B.

**Sources and boundaries.** Read this entry, root `AGENTS.md`, the current shared and CRM project handoffs, approved governance, the Stage B report and only the original evidence needed to resolve material uncertainties. Verify current remote revisions before relying on earlier source identities. Use authorized read-only remote evidence and existing reports; do not access production or unknown-sensitivity database contents, protected local checkouts, installed workplace files or credentials. No builds, tests, code edits, database changes, handoff edits, commits, pushes, branch/worktree changes, cleanup, package creation, deployment or email actions are authorized. Record source observations separately from inference and operator reports. If a protected artifact is needed to settle a question, specify the artifact and safe verification procedure for Rob's later decision; do not open it under this assignment.

**Work in this order. Continue independent analysis if a later step depends on an unavailable artifact or Rob's business decision.**

1. **DT Associate continuity — highest priority.** Reconcile the December 3–4 accepted local guard evidence with the published R5 source and December 15 promotion scope. Verify the ordinary Site save path that passes `_loadedSiteDtAssociate` into `UpdateSite`, and the six direct Activity types whose `InsertActivity` path can set `Site.DTAssociate` from the default actor. Distinguish Activity actor attribution from Site ownership. Identify what is proven in current source, what the local candidate reportedly verified, whether a deliberate reversal is documented, and what remains unknown about the installed executable and operational records. Propose the **smallest** later comparison of the retained candidate, release source and installed-build identity, plus focused fictional checks, only after Rob defines which events may change the Site assignment. Do not infer actual data damage or silently decide that rule for Rob.

2. **GoGreen recipient eligibility and dates — before January validation.** Trace how CRM selects, replaces and clears email methods versus how the imported GoGreen reader chooses active, valid recipients. Account for intentional multiple recipients and unconfirmed legacy values; do not propose a blanket primary-only filter without examining its business effect. Verify the present draft creation and follow-up behavior in source, distinguishing drafts from confirmed sends. Present a small decision table for replaced, explicitly cleared, intentional secondary and unconfirmed addresses; identify which outcomes require Rob's decision and which are demonstrable source behavior. Include success, cancellation, failure and retry in the later send/date rule. January mass-email production validation remains **NOT RUN**; no send is authorized here.

3. **Release and test evidence — targeted synthesis.** Identify the minimum evidence needed to connect accepted behavior to the exact daily-use build. Separate the December 4 candidate, December 15 R5 source and staged package, Rob's reported daily-use acceptance, and the unverified installed executable. Recommend only proportionate integration checks and representative fictional fixtures for the failure risks identified in Stage B. Do not repeat already applicable tests or turn this into a broad regression plan.

4. **Branch retention — decision aid only.** Reuse Stage B's branch appendix to identify the preservation dependencies that block pruning. State the minimum evidence for a later archive decision, and whether any specific branch can already be judged safe to remove. Do not enumerate every branch again or delete/archive any ref or workspace.

**Deliverable and stop.** Respond to Rob with a concise prioritized analysis: verified facts, material unknowns, the smallest next check for each, and the exact business decisions needed before implementation. Clearly separate recommendations from authorizations and flag any findings that would change the priority. Review the response against the source evidence and this scope until no meaningful correction remains. **STOP for Rob and Priya's review.** Publication and implementation require separate authorization.

---

## December 19, 2026 — CRM 22.1 development retrospective (original Stage B report)

**DRACI Stage B · December 19, 2026 · For Rob and Priya’s review**

**Investigation complete. Publication intentionally withheld under the controlling assignment.**

I verified the current assignment in [DRACI/Handoff.md](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/DRACI/Handoff.md#L3-L15). It expressly authorizes a read-only historical investigation with delivery exclusively in this response. Its specific restrictions preclude updating handoffs, committing or pushing documentation.

### 1. Executive summary

CRM progressed from workbook-based operations into an integrated application with normalized data, migration and recovery capabilities, substantial workflow automation and increasingly disciplined release verification.

Rob’s December 19 acceptance of CRM 22.1 for daily use is a meaningful milestone. The strongest development practices were preserving recoverable originals, investigating discrepancies before repairing them, testing consequential behavior through the actual application, and independently verifying published source.

The largest opportunities for improvement concern **continuity between tested and released implementations, business-rule verification, and the representativeness of testing**.

Two findings deserve particular attention.

| Priority | Finding | Significance |
|---|---|---|
| **1** | The published R5 source contains two DT Associate overwrite paths that an earlier verified local candidate removed. | Earlier successful verification cannot establish that those protections survived into the released source. |
| **2** | GoGreen can select active email addresses that the CRM contact card no longer displays as current. | January’s mass-email validation needs an explicit recipient-eligibility decision, including historical and secondary addresses. |
| **3** | Several technically successful tests verified an incomplete workflow, an earlier implementation or an unrepresentative fixture. | Future acceptance decisions should identify exactly what each result proves and where its applicability ends. |

Neither of the first two findings establishes that customer data has been damaged or that an email has been misdirected. Both are consequential enough to warrant separately authorized review.

### 2. Authority, coverage and evidence

I read the complete authoritative shared handoff, the controlling DRACI handoff, applicable repository instructions, approved governance and the current review-loop procedure. I reused the completed preliminary map and November 7 retrospective and inventory, then checked material conclusions against the available original evidence.

| Source | Verified remote revision |
|---|---|
| [DarkPiglet/DarkPiglet — main](https://github.com/DarkPiglet/DarkPiglet/commit/1533745ff1424d86884838d3b44e5bbd6ae1f118) | `1533745ff1424d86884838d3b44e5bbd6ae1f118` |
| [Weekly-Logger-Search-Application — master](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/aed51b313311a80d33d5f52174aa56db053633a6) | `aed51b313311a80d33d5f52174aa56db053633a6` |
| [GoGreenMonthlyDrafts — main](https://github.com/DarkPiglet/GoGreenMonthlyDrafts/commit/17e40f3d9a70d58c400b12e09fd497bd7b29f1a3) | `17e40f3d9a70d58c400b12e09fd497bd7b29f1a3` |

The standalone GoGreen investigation was restricted to its CRM-related imported work.

I used the [approved framework v0.4](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/DRACI/Retrospective-Analysis-Framework-DRAFT.md), the investigative scope of [CRM assignment v0.3](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/DRACI/CRM-Retrospective-Assignment-DRAFT.md), the [approved governance rules](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Development%20Governance/Approved-Rules.md) and the [current review loop](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff.md#L1962-L1976).

Historical investigation began at the [permanent index](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff-history.md). Relevant numbered volumes were consulted newest first. Overlapping handoff accounts were counted as single events.

#### Cutoff limitation

The proposed cutoff is December 19, 2026, at 5:30 a.m. Pacific. The controlling authorization was committed at 5:33:48 a.m. Pacific, 3 minutes and 48 seconds later.

The December 19 assignment authorizes this investigation despite the remaining cutoff uncertainty. I found no separate approval establishing the proposed historical cutoff, exact branch states at that instant, or independent dated confirmation from Priya of daily-use stability.

Accordingly, this report uses the verified revisions above and distinguishes the later authorization and acceptance record. **The exact cutoff remains provisional.**

Evidence labels throughout this report have the following meaning.

- **VERIFIED** — directly inspected source, Git history or document content.
- **REPORTED** — recorded test results, operator observations or historical accounts.
- **INFERRED** — conclusions supported by the evidence, subject to the alternatives discussed.
- **UNKNOWN** — evidence insufficient to establish the conclusion.

The initial local workspace status and remote metadata were inspected before confirming the execution identity. That workspace was an empty scaffold without a project remote. I subsequently verified `DESKTOP-UH85JC0\Dev` before project research. The investigation used authorized remote evidence and left protected project checkouts untouched.

### 3. The two most consequential findings

#### 3.1 DT Associate protections did not carry through to the published source

**VERIFIED — source discrepancy.**

On December 3, the historical record reports that ordinary Site saves reproduced three stale-value overwrites and direct Activity recording reproduced 18 actor-name overwrites. The isolated correction passed all 21 corresponding checks.

December 4’s configured-operator candidate subsequently passed 49 checks, including those protections. Its implementation remained local.

[December 3 guard results](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L1881-L1889) · [December 4 candidate](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L1830-L1838)

I compared the earlier source with the current published source.

| Behavior | Published R5 evidence |
|---|---|
| Ordinary Site save | [Form1.vb](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Form1.vb#L1828-L1834) passes the cached hidden DT Associate value into the save. |
| Repository persistence | [CRMRepository.vb](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Data/CRMRepository.vb#L1208-L1225) writes a supplied value, even when the database value has subsequently changed. |
| Direct Activity recording | [InsertActivity](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Data/CRMRepository.vb#L1922-L1939) updates the Site DT Associate from the default actor for six Activity types when the required IDs exist. |
| Date-grid revision | [The separate revision path](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Data/CRMRepository.vb#L1757-L1759) explicitly suppresses this behavior. |

The repository implementation has the same Git blob identity, `64dc15fe23dd75805db6238e7c85bf7c285f9320`, in the [pre-guard source](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aa89647260c09891c0ef4b9fa65cd774d979e81a/Data/CRMRepository.vb) and the current published source.

The December 15 qualification successfully reconciled the accepted December 13 layout lineage. That comparison did not establish continuity with every December 4 local implementation.

**INFERRED:** Separate successful development candidates allowed an earlier accepted behavioral protection to fall outside the later promotion comparison. A deliberate reversal remains possible, although I found no decision establishing one.

The later responsible-person default for historical Notes concerns business attribution. It does not independently establish permission to overwrite an existing Site assignment.

**UNKNOWN:** Whether Rob’s installed executable contains either behavior, whether either has occurred during daily use, and whether the configured-operator functionality was intentionally superseded.

**Recommended decision:** Rob should confirm the intended persistence rule. If the guards remain required, authorize a narrowly bounded comparison of the preserved December candidate, published source and installed build, followed by only the affected verification.

#### 3.2 CRM display intent and GoGreen recipient eligibility can diverge

**VERIFIED — different selection rules.**

The CRM repository can replace an email by removing its primary designation while leaving it active. A subsequent clear deactivates the primary address.

The GoGreen recipient reader selects active, valid email rows belonging to active linked contacts. It validates and deduplicates addresses without requiring primary status or current CRM selection intent.

[CRM replacement and clear logic](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Data/CRMRepository.vb#L508-L543) · [GoGreen recipient selection](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/GoGreenMonthlyDrafts/src/GoGreenMonthlyDrafts/Data/CrmRecipientReader.vb#L38-L89)

A consequential sequence is therefore possible.

1. Address A is selected.
2. Address B replaces A. A remains active.
3. B is cleared.
4. The CRM card can appear blank while A remains eligible for monthly drafting, subject to the other recipient and suppression rules.

There is important counterevidence against automatically restricting GoGreen to primary addresses. The design supports multiple valid recipients at a site. Legitimate secondary addresses may be intentional.

Current validation and [pre-creation fingerprint checks](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/GoGreenMonthlyDrafts/src/GoGreenMonthlyDrafts/MainForm.vb#L181-L227) protect against changes after validation. They cannot determine whether a retained historical address is still appropriate.

A second discrepancy concerns follow-up dates. The [CRM GoGreen README](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/GoGreenMonthlyDrafts/README.md#L13-L20) describes recording a follow-up upon draft verification. The [current batch processor](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/GoGreenMonthlyDrafts/src/GoGreenMonthlyDrafts/DraftBatchProcessor.vb#L58-L107) records verified drafts without that follow-up operation, consistent with the [November 5 correction](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/CRM-22.1-Nov05-Corrections-Completed-20261105.md#L15-L23).

**UNKNOWN:** Actual recipient impact and the complete successful-send recording behavior.

**Recommended decision:** Before January production validation, Rob should define eligibility for replaced, cleared, secondary and unconfirmed addresses. The future assignment should distinguish selection, draft creation, confirmed sending, cancellation, failure, retry and the resulting dates.

**January 2027 mass-email production validation remains NOT RUN / NOT VERIFIED.**

### 4. Decision chronology and lessons

#### June–September — Replacing workbook dependence

The earliest located standalone GoGreen evidence describes workbook-based monthly drafting. August CRM history establishes the Weekly Logger search application, normalized database layer and RCLog import. September brought the CRM rename and site-specific agreement behavior.

[Standalone origin](https://github.com/DarkPiglet/GoGreenMonthlyDrafts/commit/c617630aea50bddc07e90f3c8cb19c9bf06ffed6) · [Weekly Logger source](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/291947407ae7c93d4f7ea4ffc231d155fcf1a016/Form1.vb#L21-L102) · [Database layer](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/a18722fbe594f7eafca71abbfbf2fcd5e196832d) · [RCLog import](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/1603291d2346fa88227d8f46ffac766bb3c65d37) · [Site-specific agreements](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/745cca6c39d5c8ffa15f92ad68f01bebd63a1f2f)

The normalized model was a reasonable response to multiple contacts, sites, agreements and histories. Its enduring difficulty was preserving business meaning when translating workbook values into independent records.

September 30’s Test 15 illustrates the distinction. Extensive automated results passed while manual data-preservation acceptance failed. Recovery identified the actual working practice database. Test 16 subsequently established backup, restore and maintenance behavior.

[Historical Volume 002](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff-history-002.md#L1634-L1652)

**Lesson:** Establish the authoritative input and expected business records before treating technical migration success as acceptance.

The original creation dates and complete development history of Recycle Log and Recycle Contacts–Agreements remain unknown. The [import specification](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/4a8f082b7b08b89b651a1778e4d8c608adabab54/GoGreenMonthlyDrafts/RecycleManagement_v1_Import_Specification.md#L3-L14) establishes their relationship to the later architecture without establishing their original development history.

#### October 3–15 — Integration and authority

[CRM PR #3](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/pull/3) integrated the monthly-drafts application while preserving independent execution and introducing CRM-based recipients.

The history describes copying the sibling working tree. Several imported files match the standalone July revision exactly, while the main form and batch processor differed. The exact import base remains unresolved. The current batch processor again matches the standalone July blob, although CRM-specific recipient selection remains.

October 13’s controlled Graph smoke test and single email were reported successful. Larger sends were expressly deferred. Those successful results remain useful within their original scope.

[Historical Volume 001](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff-history-001.md#L27-L40)

October 14 supplied a separate governance lesson. A truncated handoff read led Codex to act on older authentication plans while missing the controlling documentation-only assignment. The implementation remained isolated and unapproved.

[Incident correction](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff-history-002.md#L1480-L1486)

**Lesson:** Identifying the complete current assignment prevents consequential scope errors. Confirmation of a technical assumption cannot substitute for authorization.

#### October 19–27 — Preservation, recovery and containment

The original recovery work uncovered several independent problems.

- A SQLite read-only connection created sidecars on evidence copies.
- A dry-run harness failed from a stale variable and supplied inadequate diagnostic detail.
- Contact and Site saves could change fields outside the intended edit.
- Acceptance repeatedly encountered destination, permissions and settings-routing uncertainty.
- A verified correction reference contained 216 changes, while a later database contained subsequent work and a genuine conflict.

The [October 27 reconciliation](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff.md#L4816-L4827) demonstrates why replacing the later database with the corrected reference would have lost newer work.

Conversely, [October 25 controlled acceptance](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff.md#L5093-L5102) succeeded when one disposable settings file and the necessary writable destinations were explicitly permitted and contained.

**Lesson:** Preserve strict isolation while identifying the writes a real application requires. A blanket prohibition that prevents normal startup can generate repeated preparation without improving protection.

#### October 27–November 7 — Audit architecture and business semantics

The broad schema-25 audit-ledger implementation encountered a compile failure before any of its nine tests executed. Rob subsequently selected schema-24 Option A under a narrower trust model.

The alternative used application-level transactionally recorded evidence, declared attribution and external assurance. Its limitations included unauthenticated identities and lack of protection against privileged direct edits.

[October 28 design decision](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff.md#L4653-L4668) · [October 30 isolated publication](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff-history-003.md#L439-L446)

The simpler architecture was justified for the narrowed requirement. Stronger requirements could have justified the original complexity. The failed implementation alone does not establish that a schema migration was inherently wrong.

November 2’s migration cancellation is documented. Its rationale remains unknown.

A particularly instructive counterexample followed. Three fictional integration tests successfully verified draft-time follow-up creation, rollback and retry. The November 5 review subsequently rejected draft creation as the business event establishing successful outreach.

[Earlier passing tests](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff.md#L4365-L4378) · [November 7 retrospective](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/CRM-22.1-Historical-Retrospective-Report-20261107.md#L49-L62)

**Lesson:** Tests can faithfully enforce an incorrect business assumption. Agree on the event that creates a business consequence before implementing its audit and recovery mechanics.

#### November 3–17 — Reconciliation, integration and contact intent

Several practices proved especially effective.

- Priya’s workbook comparison supplied useful independent structural and key evidence.
- A later comparison initially expected 599 RCLog rows against 608 exported rows. A coherent replacement snapshot reconciled all 608 rows and all 161 Agreement rows. Remaining Notes differences were newline representation.
- Increasing a testhost timeout from 90 to 180 seconds still executed zero tests. Changing the authorized execution context produced a successful connection and focused results.
- Isolated integration, post-merge verification and remote comparison established stronger publication evidence.
- A supposedly stale operational seed was traced to a build default that copied it into fresh outputs.

[Workbook reconciliation](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff.md#L3549-L3555) · [Testhost recovery](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff.md#L3330-L3339) · [Seed provenance](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff.md#L2790-L2797)

The later [schema-25 contact-intent ledger](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/Database/CRM_v25.sql#L3-L75) addressed a different problem from October’s abandoned general audit ledger. Explicit selection and clearing required durable evidence that the earlier model could not reliably supply.

That narrower migration was worthwhile. The recorded 47-millisecond resolver benchmark also provided a sound reason to defer speculative optimization.

**Lesson:** Establish coherent comparison inputs and diagnose the failing layer before changing application behavior. Reuse an existing successful result when its identity and conditions still match.

#### December 1–6 — Legacy data, recovery and package readiness

A substantial contact-display investigation found that all 1,154 contact-method rows matched between the compared snapshots. The display discrepancy arose from selection semantics.

The corrected accounting identified 797 affected method groups across 411 contacts, including 791 unconfirmed singleton groups, two historically evidenced clears and four conflicting groups.

Phase 1 displayed eligible singleton values as unconfirmed while preserving clears and conflicts. This avoided inventing current intent or rewriting historical records.

[December 3 investigation](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff.md#L2075-L2083) · [Phase 1 result](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff.md#L2052-L2061)

Importer handling, merge ambiguity and the exact Last Interaction incident remain separate unresolved questions.

Backup verification also exposed a useful distinction. Strict source-file byte comparison failed because of two SQLite header bytes. The recorded restore matched the backup exactly and established logical parity across all 35 tables.

[Backup and restoration evidence](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/docs/investigations/2026-12-03-crm221-mrd01-and-strict-backup-restore-result.md#L27-L36)

December 4’s first staging attempt failed because of incompatible runtime composition. Retry B subsequently passed a 47-file comparison and contained save/reopen verification. It remains a distinct package from December 15’s R5 staging.

**Lesson:** Choose verification criteria suited to the artifact. Byte identity is essential for an unchanged copy. A database backup created through SQLite also requires structural, logical and recovery evidence.

#### December 7–8 — Application termination and representative testing

The December 7 investigation is the clearest example of why fixture representativeness matters.

The synthetic fixture exercised one contact at one site. The larger isolated derivative exercised hundreds of contact rows. Two builds reproduced termination during the return from GoGreen, before the attempted export.

The diagnostic stack identified a window-handle creation failure during reconstruction of the contact cards. The process returned exit code zero. Exit status alone would have missed the failure.

Filtering the reconstruction to the selected site subsequently supported two successful returns in one session with sustained responsiveness.

[Reproduction evidence](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/docs/investigations/2026-12-07-crm221-go-green-exit-return-reproduction-result.md#L36-L54) · [Correction evidence](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/docs/investigations/2026-12-07-crm221-go-green-return-contact-card-refresh-fix-result.md#L50-L66)

Native handle exhaustion remains a plausible explanation for the deeper failure mechanism. It was not independently measured during the failing runs.

The separately reported [108/108 successful supported exit trials](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/Handoff.md#L1324-L1330) retain their value. Their coverage excluded several external or otherwise inaccessible workflows.

December 8’s validation-report containment failure exposed another hidden writable destination. An explicit isolated report directory subsequently resolved the bounded problem.

**Lesson:** Verify the complete user action, account for realistic scale, and observe continued responsiveness, logs and process survival. Retain small fictional fixtures for deterministic behavior and introduce representative fictional volume where scale matters.

#### December 9–13 — Designer recovery and manual layout

The Designer investigation initially encountered missing custom controls and unwanted save prompts. Removing hosted controls and reconstructing them programmatically did not eliminate the prompt.

A broader trace was denied. The permitted independent investigation continued. A matching Debug build restored resolution of six control types, and a targeted `AutoSize=False` change eliminated a separate unwanted size transaction.

[Two-phase reconstruction](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L875-L880) · [Designer investigation](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/docs/investigations/2026-12-12-crm221-r5-designer-isolated-investigation-broad-result.md#L38-L51)

Rob’s subsequent manual prototype moved the fixed Site fields into the Designer while retaining dynamic contact behavior. The result supported direct visual editing without requiring a wholesale architectural rewrite.

A further startup failure arose from incompatible serialized splitter constraints. Deferring those constraints until usable width existed resolved that separate issue.

[Splitter repair](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L675-L680) · [Final bounded functional acceptance](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L322-L338)

**Lesson:** Successful Designer rendering, stable serialization, runtime construction and usable visual layout are distinct acceptance conditions. The abandoned approaches contributed evidence by eliminating plausible explanations. No evidence establishes a Visual Studio update as the root cause.

#### December 14–19 — Workplace evidence and release

The evidence supports the following distinctions.

| Area | Supported conclusion |
|---|---|
| December 14 workplace session | **REPORTED** eight passes and one mixed result. Individual WP mappings remain unverified. Contact display passed and the prior close failure did not recur. |
| RCLog | The corrected attribution identifies a 22.0 user-observed problem. Two controlled 636-row exports passed structural checks on another prebuilt assembly. Rob subsequently reported an initial XML warning, followed by successful fresh and replacement exports. Root cause remains unknown. |
| Order forms | Controlled production-generator replacement and 12/12 focused tests passed. Cancel and locked-destination preservation passed. Rob subsequently reported successful workplace replacement and cancellation. |
| Visual acceptance | Rob accepted the R5 appearance with a minor spacing deferral. Final bounded functional checks passed at 1680 × 1050 and 100% scaling. Earlier scaling evidence does not establish every final-build configuration. |
| December 15 qualification | Fourteen proven files were promoted, 28/28 layout tests passed, application migration and recovery passed, and all 315 staged application files matched the manifest. |
| Legacy diagnostic | 11/17 passed. Six documented fixture or data-assumption failures remained outside the promoted layout scope. |
| December 19 daily use | **REPORTED** accepted by Rob after consistent work use without observed issues. Exact cutover date and installed build identity remain unverified. |

[Workplace reconciliation](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L59-L73) · [December 15 operator observations](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L29-L37) · [Release qualification](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/docs/investigations/2026-12-15-crm221-r5-release-qualification-result.md) · [Staging closeout](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/aed51b313311a80d33d5f52174aa56db053633a6/HANDOFF.md#L1-L9)

I independently verified the Git ancestry from prior master `0a20afe` through [R5 source `84954771`](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/84954771b5ad7c190bb63196ee650d45cada733b) to `aed51b3`. The final commit changed only the project handoff and release-qualification report.

The source promotion and staging evidence are credible within their documented scopes. The rebuilt binary differed from the earlier accepted package because of build identity and environment differences. An installed-build comparison would be needed to establish exact production identity.

### 5. What Rob, Priya and Codex should retain

| Participant | Effective contribution | Opportunity for improvement |
|---|---|---|
| **Rob** | Established operational priorities, identified workplace discrepancies, preserved rollback options and provided essential visual and business acceptance. | Record consequential business rules and the exact accepted build when practical, particularly when requirements change between candidates. |
| **Priya** | Challenged incomplete evidence, compared independent workbook and database results, and helped refine decision and review procedures. | Continue identifying the minimum missing evidence while keeping independent findings separate from unresolved dependencies. |
| **Codex** | Performed detailed source tracing, bounded reproductions, isolated verification, recovery comparisons and independently checked publication. | Improve continuity across local candidates, verify business-event assumptions earlier, and distinguish environment failures from product defects sooner. |

The record supports retaining independent review. It does not support requiring every successful check to be repeated by another session.

### 6. Prioritized transferable recommendations

These are proposals for future decisions. Their effectiveness has not been measured.

#### 1. Preserve accepted behavior across candidate changes

**Proposed owner:** Codex, with Rob deciding intentional exclusions and Priya reviewing significant discrepancies.

**Trigger:** A release combines independently developed branches, local candidates or manually reconstructed source.

Use existing acceptance records to identify consequential previously accepted behaviors, their source identities and their disposition in the release candidate. Compare only material differences.

The December 4 DT protections and December 15 R5 promotion provide the baseline. The additional comparison costs some review time but could detect accepted behavior disappearing between candidates.

**Checkpoint:** At the next comparable integration, review whether the comparison was completed, whether it found omissions and whether it reduced post-integration rediscovery. Retain it if it prevents meaningful gaps. Simplify it if unchanged source ancestry already supplies equivalent evidence.

#### 2. Agree on business consequences before implementing automation

**Proposed owner:** Rob defines the business event, Priya challenges exceptions, and Codex translates the decision into focused verification.

**Trigger:** A workflow changes eligibility, sends communications, records responsibility, updates dates or creates audit history.

Establish what should happen on success, cancellation, failure, retry and correction. Reuse the existing assignment and test records.

The baseline is the technically successful draft-time follow-up implementation subsequently rejected on business grounds.

**Checkpoint:** At January’s separately authorized GoGreen review or the next comparable workflow, examine whether the rule was recorded and whether implementation exceptions were discovered before consequential execution. Preserve independent send confirmation and protection against false dates. Revise the approach if exceptional cases remain ambiguous.

#### 3. Match verification to the actual failure risk

**Proposed owner:** Codex for objective coverage, Rob for human acceptance and Priya for evidence review.

**Trigger:** A workflow depends on data volume, nested windows, desktop configuration, migration, integration or application packaging.

Choose the smallest representative fixture and actual interaction sequence. Verify required writable routes before launch. Use existing successful checks for unchanged behavior. Reserve protected-data tests and desktop changes for explicit authorization.

The baseline includes the one-contact synthetic return, the larger-data failure, repeated settings containment stops and the earlier duplicated manual checks.

**Checkpoint:** At the next package review, compare prerequisite blocks, duplicate manual requests, escaped defects and containment failures using existing reports. Keep the approach if it catches material differences with less repetition. A containment failure requires immediate review regardless of apparent efficiency gains.

### 7. Governance and CRM follow-up

#### Governance practices to retain

- Complete authoritative instruction reads and explicit assignment identification.
- Verified execution identity and isolated workspaces.
- Separate treatment of data sensitivity and operational role.
- Evidence-directed retries with a bounded stopping point.
- Independent publication verification.
- Automation-first allocation with human business and visual acceptance.
- Explicit hands-on package readiness and approval-only continuation rules.

The November 7 governance adoption and December refinements address several historical failures. They should be evaluated prospectively. Applying them retroactively would distort the assessment of earlier decisions.

**Proposed governance refinement:** Consider incorporating candidate-to-release continuity into existing release-review guidance after the next comparable integration demonstrates its value. No additional governance framework or tracking system is presently justified.

#### CRM backlog candidates

| Priority | Candidate | Smallest useful next decision |
|---|---|---|
| High | DT Associate persistence and configured-operator continuity | Rob confirms intended behavior and authorizes a bounded source/build comparison. |
| High | GoGreen recipient eligibility and successful-send dates | Rob defines historical and secondary address treatment before January validation. |
| Medium | RCLog XML warning | Preserve the actual failing workbook, repair evidence and executable identity if available before considering an exporter change. |
| Medium | Legacy contact migration, importer and merge semantics | Decide how unresolved historical methods should be handled without fabricating current intent. |
| Medium | Final-build display and outstanding interaction cases | Identify which additional workplace configurations and cases are operationally necessary. |
| Longer term | Fixture independence, seed exclusion and dated Notes provenance | Consider during separately approved development when the benefit justifies the change. |

There is presently insufficient evidence to justify a broad application rewrite, speculative exporter repair, generalized audit migration, contact-resolver optimization or wholesale removal of programmatically constructed controls.

### 8. Branch-retention appendix

**Observation date — December 19, 2026.**

The [November 7 inventory](https://github.com/DarkPiglet/DarkPiglet/blob/1533745ff1424d86884838d3b44e5bbd6ae1f118/Shared%20Notes/CRM-22.1-Cleanup-Inventory-Report-20261107.md#L18-L41) identified 29 remote CRM branches. The current remote listing contains 32.

I refreshed the seven historical exceptions and three subsequent development branches. Eight of those ten contain commits outside current `master`. Unique commit counts below indicate ancestry differences, without establishing unique functional behavior.

**PRESERVE** in this appendix means **PRESERVE pending a separate archive decision**.

| Ref | Observed tip | Relationship and purpose | Recommendation |
|---|---|---|---|
| Shared `main` | `1533745` | Current governance, handoffs and historical evidence | KEEP |
| CRM `master` | `aed51b3` | Canonical integrated source and closeout | KEEP |
| GoGreen `main` | `17e40f3` | Independent imported-work origin and pending validation reference | PRESERVE |
| `crm-22.1-r5-manual-layout-fixes` | `84954771` | Integrated release source and recovery reference | PRESERVE |
| `codex/crm-22-1-case-only-persistence-20261202` | `3e5da5e` | Integrated, with separate qualification history | PRESERVE |
| `codex/crm-22-1-contact-method-phase1-20261203` | `f322516` | Three branch-only commits containing later Designer evidence | PRESERVE |
| `codex/crm-22-1-maintenance-20261103` | `b6ba7fd` | Fifteen branch-only commits, including handoff evidence. Advanced since November 7 | PRESERVE |
| `codex/crm-audit-ledger-20261027` | `1228cf3` | Seventeen branch-only commits. Abandoned architecture and implementation evidence | PRESERVE |
| `codex/crm-option-a-p1-20261029` | `e2f33d7` | Fifty-six branch-only commits. Audit implementation and protected workspace dependency | PRESERVE |
| `codex/crm-contact-save-fix` | `d502271` | One branch-only commit. Functional equivalence unresolved | PRESERVE |
| `codex/crm-contact-save-focused-follow-up` | `149b4a7` | Two branch-only commits. Functional equivalence unresolved | PRESERVE |
| `codex/crm-test22-contact-save-synthetic-package-20261021` | `5d25089` | One branch-only validation documentation commit | PRESERVE |
| `codex/test22-manual-findings-20261026` | `07e779f` | Seven branch-only manual evidence commits | PRESERVE |

The 21 remaining historical merged refs were outside the targeted ancestry refresh. Their present dependency and preservation status remain **UNKNOWN**. Preserve them pending a separate decision.

Additional preservation dependencies include:

- The historically dirty CRM checkout at `2958459` and the locally modified shared checkout.
- The isolated authentication implementation and its incident record.
- December’s local DT Associate candidates, tests and build evidence.
- R5 manual source, accepted packages, manifests and qualification evidence.
- The CRM 22.0 application/database pair and both settings stores.
- Both database states after any 22.1 operational edits, pending reconciliation before fallback.
- January’s GoGreen validation dependencies and historical evidence.

Current local contents were not inspected.

**No branch or workspace is recommended for removal under this assignment.**

A future authorized archive should map exact refs, commit parents, unique evidence, local-only changes, sensitivity classifications and recovery dependencies to restricted recoverable copies. Verify integrity using full commit identities and SHA-256 manifests, then demonstrate recovery in an isolated environment before Rob considers any specific removal.

### 9. Verification, publication and stopping point

| Requirement | Result |
|---|---|
| Complete current authoritative shared handoff | **Completed** |
| DRACI controlling assignment and applicable instructions | **Verified** |
| Approved governance and review-loop procedure | **Applied** |
| Three authorized source repositories | **Verified** |
| Historical index and relevant volumes | **Consulted** |
| Earlier retrospective and inventory | **Reused and selectively reconciled** |
| CRM release ancestry and material source discrepancies | **Independently checked** |
| Complete retrospective review | **Completed with no further necessary corrections identified** |
| Exact historical cutoff | **Unresolved** |
| Installed workplace executable identity | **Not verified** |
| January mass-email production workflow | **Pending** |
| Builds, tests, protected-data access or application changes | **None performed** |
| Handoff updates, commits, pushes or archival operations | **None authorized or performed** |
| Independent verification of new publication | **Not applicable** |

The general completion instruction calls for publication of authorized documentation changes. The controlling December 19 handoff specifically prohibits repository publication and file writes for this investigation. Consequently, there is no new commit or unpublished documentation change awaiting a push.

**My recommendation for Rob and Priya is to review the DT Associate continuity finding first, followed by GoGreen recipient eligibility before January’s production validation.** The three transferable improvements can then be assessed without adopting additional policy prematurely.

**STOP — Stage B investigation complete. Awaiting Rob and Priya’s review.**

---

## December 19, 2026 — CRM Stage B read-only investigation authorized; ready for normal Codex launch

**READY FOR ROB'S NORMAL CODEX INSTRUCTION; NOT EXECUTED.** Rob accepted CRM 22.1 for normal daily use on December 19 after consistent work use without observed issues. January 2027's complete GoGreen mass-email production validation remains pending; do not claim it passed. The source and staging record is not proof that the exact deployed executable matches the commit.

**Authorized task:** Perform the CRM Stage B historical retrospective as an **analysis-only, read-only investigation** using [approved DRACI method v0.4](Retrospective-Analysis-Framework-DRAFT.md), [CRM assignment draft v0.3](CRM-Retrospective-Assignment-DRAFT.md) (its investigative method and scope, subject to this explicit authorization), [preliminary source map](CRM-Source-and-Milestone-Map-PRELIMINARY.md), root `AGENTS.md`, approved governance, and relevant shared/project handoffs. Stage A and the preliminary map are already complete; do not rerun them. Follow the CRM assignment's full relevant lineage and source restrictions, including CRM-relevant imported GoGreen work only. Produce a substantive evidence-linked retrospective of decisions, outcomes, successful practices, failures, recurring causes, counterexamples, transferable lessons, prioritized recommendations and a proportionate branch-retention appendix. Distinguish reported acceptance from independently verified evidence.

**Verified source anchor:** `DarkPiglet/Weekly-Logger-Search-Application` remote `master` at `aed51b313311a80d33d5f52174aa56db053633a6` ("Document verified R5 daily staging"). This is the starting CRM source revision, not automatic proof of the exact production build. The other permitted source repositories are `DarkPiglet/DarkPiglet` and `DarkPiglet/GoGreenMonthlyDrafts` within the original assignment's boundaries. Record the exact revisions inspected, chronology and evidence provenance. **Proposed historical cutoff:** December 19, 2026, 05:30 America/Los_Angeles (PST); use only as a proposed cutoff until its historical state and approval can be established. If evidence cannot establish a state at that time, label the gap rather than substituting a later branch tip.

**Execution boundaries:** Investigation and report back to Rob and Priya **in Codex's response only**. No repository publication or file writes are authorized by this handoff. No changes to code, databases, tests, packages, handoffs, branches, worktrees, tags, governance, or repository history; no builds, test runs, merge, push, pull, cleanup, archive, deletion or deployment. Preserve existing local changes and rollback dependencies. Remote evidence may be read within approved access. If an essential source or cutoff remains unresolved, identify the precise limitation and continue only with independent permitted analysis. Do not invent evidence. Stop after presenting findings for review; all recommendations require separate authorization.

**Normal Codex launch:** Rob may use his usual short instruction to read and execute the latest DRACI handoff. This entry is the current task and supersedes older *not launched* notes only as to authorization of this bounded read-only investigation; all other governance and safeguards remain in force.

---

## December 15, 2026 — Preliminary CRM source map complete

**STOP for Rob and Priya’s review and a usage check.** The [preliminary map](CRM-Source-and-Milestone-Map-PRELIMINARY.md) traces the three sources through December 15 staging. The [CRM draft v0.3](CRM-Retrospective-Assignment-DRAFT.md) separates this preparation from Stage B and limits standalone GoGreen history to work imported into CRM. The approved framework is unchanged. The final review found no further meaningful corrections.

The earliest project records and exact GoGreen source revision remain open. CRM 22.1 daily stability is unconfirmed. The draft remains unapproved and Stage B has not started. It requires approved scope, a documented stability judgment, an exact evidence cutoff and a separate launch.

---

## December 15, 2026 — Next Codex assignment: bounded CRM retrospective preparation

**PREPARED FOR ROB'S NORMAL LAUNCH; NOT EXECUTED.** Rob authorized a preliminary source and milestone map tonight, before deciding whether CRM 22.1 is stable in daily use. This is a separate, limited preparation assignment, not approval or launch of Stage B. The approved DRACI framework is a reusable method only. The [CRM retrospective assignment](CRM-Retrospective-Assignment-DRAFT.md) remains an unapproved draft. Its full retrospective still requires an approved scope, documented stability judgment, exact evidence cutoff and separate launch. Await Rob's normal Codex instruction.

**On launch, read** this entry, root `AGENTS.md`, the relevant current [shared handoff](../Shared%20Notes/Handoff.md), [approved governance](../Development%20Governance/Approved-Rules.md), the [approved DRACI framework](Retrospective-Analysis-Framework-DRAFT.md), and the CRM assignment on `DarkPiglet/DarkPiglet` `main`. Confirm current remote identity and applicable instructions for each source repository. Use authorized remote, read-only evidence; leave the locally modified shared checkout untouched.

**Task 1 — Tighten the CRM-specific draft scope.** Revise only `DRACI/CRM-Retrospective-Assignment-DRAFT.md` as needed to name `DarkPiglet/GoGreenMonthlyDrafts` alongside `DarkPiglet/Weekly-Logger-Search-Application` and `DarkPiglet/DarkPiglet` as a permitted source for **CRM-relevant** imported GoGreen monthly-draft work. Distinguish the standalone GoGreen history from its CRM copy; do not expand the retrospective into a review of all GoGreen work. Add a narrow preliminary mapping provision that expressly separates this authorized read-only preparation from Stage B, so the draft's historical-investigation gate is not read as prohibiting this limited map. Preserve the assignment's DRAFT status, full Stage B scope and its separate launch conditions. Do not edit the general framework.

**Task 2 — Produce one preliminary map, then STOP.** Use the November 7 CRM historical retrospective report and branch inventory, current handoffs and the three named repositories to make a concise `DRACI/CRM-Source-and-Milestone-Map-PRELIMINARY.md`. Identify the main source locations, major chronological milestones, known overlaps, and specific gaps or questions that could affect the later full analysis. Record source links or revisions and the observation time. Reuse established facts; check only consequential discrepancies. The map is a navigation aid with a **provisional end point**, not an approved stabilization cutoff or an evidence-backed finding on decision quality. Do not reconstruct every branch or conversation, draw final causal lessons, assign branch dispositions, or write the Stage B report. If a source is inaccessible or relevance is unclear, mark that limit and continue independent authorized mapping; do not infer permission for other repositories, local data or protected content.

**Review, publication and exit.** Review the instruction and deliverables for scope, evidence, consistency, effort and clarity until a complete pass finds no meaningful correction. Publish only the CRM assignment draft revision, the preliminary map, and a short dated completion entry in this handoff to `DarkPiglet/DarkPiglet` `main`. Independently retrieve the published files and verify changed paths and commit identity. If publication is blocked, report exactly what was completed and what remains unpublished. No application code, database, package, local protected checkout, branch cleanup, governance adoption, test, deployment or protected-data access. Do not claim CRM 22.1 stable or start Stage B. **STOP for Rob and Priya's review and a usage check before any deeper analysis.**

---

## December 15, 2026 — Rob approved reusable framework v0.4

**APPROVED METHOD; NO PROJECT EXECUTION AUTHORITY.** After reviewing the project-neutral wording and finding no further meaningful change needed, Rob explicitly approved [DRACI framework v0.4](Retrospective-Analysis-Framework-DRAFT.md). Priya reviewed it and recommended approval. The reviewed substantive content was [d0098a4](https://github.com/DarkPiglet/DarkPiglet/commit/d0098a46211c26a919fe7e87007c7188a1687283); the [approval status record](https://github.com/DarkPiglet/DarkPiglet/commit/9cdc6d94034d14c0d0e3cdbd113eef347edd1278) changed the framework heading and clarified that its historical DRAFT filename remains for existing links. This approval establishes a reusable analysis method; it does not adopt or amend the approved development governance rules.

The separate [CRM retrospective assignment v0.2](CRM-Retrospective-Assignment-DRAFT.md) is still unapproved. No CRM investigation or Stage B has started. CRM-specific stability evidence, cutoff, source scope, publication permissions and a separate launch remain prerequisites for that assignment, not for approving or using the general method on other authorized projects. **STOP for the separate CRM assignment review.**

---

## December 15, 2026 — Project-neutral wording clarification

**Framework v0.4 is a DRAFT for Rob and Priya’s review; no retrospective was launched.** Two CRM-shaped phrases in the general framework were broadened: “application fixes and branch organization” became “project-specific fixes and cleanup,” and “application backlog candidates” became “project backlog candidates.” The six questions, evidence standards and conditional branch/workspace assessment are unchanged. The framework change is [d0098a4](https://github.com/DarkPiglet/DarkPiglet/commit/d0098a46211c26a919fe7e87007c7188a1687283).

The CRM assignment remains v0.2 and unapproved. The general framework has no Stage B or CRM daily-use prerequisite. Only the separate CRM retrospective assignment has a proposed Stage B, which remains on hold for its own approval, stable CRM 22.1 daily-use evidence, exact cutoff and separate launch. No CRM work or governance adoption is authorized by this wording correction.

---

## December 15, 2026 — Reusable framework revision complete

**STOP for Rob and Priya’s review. Both drafts remain unapproved.** The [framework v0.3](Retrospective-Analysis-Framework-DRAFT.md) now connects each decision to project goals and relevant history at the depth the assignment requires. It explains when to reuse evidence, when to stop following a lead and why an isolated copy of real data remains sensitive. The six questions and evidence labels remain. The CRM-specific pointer is gone.

The [CRM assignment v0.2](CRM-Retrospective-Assignment-DRAFT.md) remains unchanged. Its full lineage, launch conditions and retention appendix fit the general method. The final review found no further meaningful corrections. Only the framework and this entry changed from [7ab15a8](https://github.com/DarkPiglet/DarkPiglet/commit/7ab15a8132c29a6e97e45feb4c6a8ab42ee431b8). The reusable framework has no Stage B; Rob and Priya may review it independently of CRM stability or a CRM evidence cutoff. Only the separate CRM retrospective assignment has a Stage B. That CRM investigation remains on hold pending approval of the applicable drafts, documented stable CRM 22.1 daily use, an exact evidence cutoff and a separate launch.

---

## December 15, 2026 — Next Codex assignment: keep the DRACI framework reusable

**PREPARED FOR ROB'S NORMAL CODEX LAUNCH; NOT EXECUTED. BOTH v0.2 DRAFTS REMAIN UNAPPROVED.** Rob and Priya reviewed the [revised general framework](Retrospective-Analysis-Framework-DRAFT.md) and agreed on focused refinements before approval. This is a new documentation-only assignment after the completed v0.2 revision; the preceding STOP does not authorize Stage B. Begin only on Rob's separate launch.

**Intent:** The framework shall help improve decisions across future projects. CRM provides prior experience and is the first proposed full application, not the template that fixes the method's scope for every project. Keep the generic method independent of CRM-specific timing, branch inventory and acceptance conditions. Preserve the useful existing six questions and evidence labels; avoid new checklists or a full-history reconstruction for each small decision.

**On launch, read** this handoff, the root `AGENTS.md`, approved governance, the current `DRACI/Retrospective-Analysis-Framework-DRAFT.md` and `DRACI/CRM-Retrospective-Assignment-DRAFT.md` on `DarkPiglet/DarkPiglet` `main`. The v0.2 publication baseline is [b6fe2ff](https://github.com/DarkPiglet/DarkPiglet/commit/b6fe2ff94d14fee948c8bb8e63e0bd81d3c3defe); verify current remote state before editing.

Revise only what the agreed points require:

1. **Framework §1:** State that every review connects its decisions to the project's goals and relevant history, while its authorized assignment determines the period and depth of investigation. Reuse established project context rather than rebuilding a full chronology by default.
2. **Framework §2, question 1:** Make the same relationship explicit: situate the decision or assigned period within the broader project goals and earlier choices relevant to understanding it. Retain the other questions unless a concrete inconsistency demands a small correction.
3. **Framework §3:** Reuse an adequate existing project map and already verified context; expand or reverify only when a material fact changes or a conclusion depends on more evidence. Pursue a new lead while it could change a finding or future decision, then stop when additional detail is unlikely to do so. Keep evidence categories and data safeguards. A copy of real data remains sensitive, even when its source, isolation and authorized working role have already been established; do not conflate a copy's operational role with its sensitivity or repeat unchanged checks.
4. **Framework §6:** Remove the CRM-specific project-application pointer so the general framework stands alone. The CRM assignment already links to the general framework; its CRM-specific launch, scope and retention details stay there.

Check the CRM assignment for consistency with these changes. Edit it only if a concrete contradiction would otherwise remain; explain that change if made. Keep both documents clearly marked DRAFT and unapproved. Review the complete affected text repeatedly until a full pass finds no further meaningful improvement, without cosmetic churn.

**Publication and stop:** Publish only the framework draft, this handoff's short dated result entry and, if a real consistency fix is necessary, the CRM assignment draft on the authorized remote branch. Verify changed paths and published contents by an independent remote fetch; state the final commit identity and any remaining decision for Rob and Priya. Leave the locally modified shared checkout untouched. Do not start the retrospective, approve the framework, adopt governance, access protected data, edit application code or databases, run tests, release software, archive or remove history. Stage B still requires a separate approval, a stable daily-use judgment, an exact evidence cutoff and a separate launch. STOP for Rob and Priya's review.

---

## December 15, 2026 — DRACI draft revisions complete

**DRAFT v0.2 · STOP for Rob and Priya’s review.** On Rob’s separate launch, Codex revised the [framework](Retrospective-Analysis-Framework-DRAFT.md) and [CRM assignment](CRM-Retrospective-Assignment-DRAFT.md) on `DarkPiglet/DarkPiglet` `main` from [4d56641](https://github.com/DarkPiglet/DarkPiglet/commit/4d56641ff0e1063dafc30962289f6b8f24728027). These two drafts and this entry in `DRACI/Handoff.md` are the entire change.

All substantive Stage A recommendations are incorporated. Each assignment sets its period and depth. Priority lessons now identify a future decision, limits, counterevidence and a way to judge benefit. CRM retains full lineage, one report and a compact retention appendix. The final complete review found no further meaningful corrections.

Both drafts await approval. Stable daily-use evidence, the exact cutoff and any full inventory remain open for Rob and Priya. Stage B requires separate authorization and was not started. No governance change, protected-data access, application work, local reconciliation or cleanup occurred.

---

## December 15, 2026 — Next Codex assignment: revise the two DRACI drafts

**PREPARED FOR ROB'S SEPARATE LAUNCH; NOT EXECUTED. DRAFTS REMAIN UNAPPROVED.** Rob requested that the corrective assignment be written here for his normal Codex launch. The completed Stage A review immediately below is the starting evidence, not a task to repeat. Its STOP closes that review; this entry prepares a distinct documentation-only revision assignment. The separate screenshot response titled “Review analysis framework objective” examined the older governance-consolidation and independent-audit drafts. Those are not the two DRACI drafts and do not define this assignment.

**Objective:** Revise the reusable framework and CRM-specific proposed assignment so the primary goal remains learning from completed development work to improve Rob's, Priya's and Codex's decisions across future projects. CRM application fixes and historical branch organization are secondary. Preserve useful investigative latitude and a proportionate evidence standard; do not turn the framework into a second governance policy.

**On Rob's launch:** Read this handoff, the root `AGENTS.md`, the approved governance rules, and these exact current files on `DarkPiglet/DarkPiglet` `main`:

1. `DRACI/Retrospective-Analysis-Framework-DRAFT.md`
2. `DRACI/CRM-Retrospective-Assignment-DRAFT.md`

Revise **both** drafts using the substantive recommendations in the December 15 Stage A review below. In particular, let each future assignment set its own period and depth; keep facts, reports, inferences and unknowns distinct; test material causal claims against counterexamples and plausible alternatives; make priority proposals specify a future decision, owner, trigger, comparison, evidence and checkpoint for judging effectiveness; state when a lesson applies or may fail. Keep the CRM investigation's full approved lineage as its project-specific scope, with an explicit later cutoff and stability evidence required at Stage B launch. Retain one substantive report and a proportionate branch-retention appendix; use PRESERVE pending a separate archive decision for uncertain or rollback-dependent refs. Preserve valid parts of the drafts; explain any Stage A recommendation not adopted for a substantive reason. Do not add a new tracking system or expand the data perimeter.

Review the revised documents repeatedly for intent, evidence, clarity, authority, proportionate effort, and actionable value until a complete pass finds no further meaningful improvement. Publish only the two revised draft documents and a short dated completion entry in this handoff to the authorized remote branch. Identify the exact changed paths and commit, then independently fetch the published files and verify their contents. Preserve the locally modified shared checkout; do not stash, reset, pull, reconcile or alter it to perform this task. If publication or authority is blocked, report the precise blocker and completed safe work without claiming publication.

**Stop after documentation review.** Both documents remain DRAFT for Rob and Priya to approve or revise. Do not launch Stage B, conduct the historical CRM investigation, adopt governance rules, access protected data, change application code or databases, merge or release software, archive material, or delete branches. The evidence for stable CRM 22.1 daily use, the final cutoff and any full retention inventory remain later decisions. This handoff entry authorizes no Codex execution by itself; await Rob's separate launch.

---

## December 15, 2026 — Stage A review of both DRACI drafts

**Recommendation for Rob and Priya — revise both drafts before approval.** Keep the primary objective of learning how to make better decisions across projects. CRM fixes and branch organization remain secondary. The most important change is to make each priority lesson testable in future work. Framework §4 and CRM B3 already ask for an effectiveness check, but a response like “monitor rework” leaves the next reviewer guessing what would count as improvement.

### Review of Rob’s instruction

The separate Stage A instruction supplies the authority anticipated in [CRM §2](https://github.com/DarkPiglet/DarkPiglet/blob/187179077c51f0b5b6a02135187c5e531547b6df/DRACI/CRM-Retrospective-Assignment-DRAFT.md#L11-L24). The [December 14 handoff](https://github.com/DarkPiglet/DarkPiglet/blob/187179077c51f0b5b6a02135187c5e531547b6df/DRACI/Handoff.md#L3-L11) resolves the filenames and records the earlier planning hold. I reviewed the relevant documents on `DarkPiglet/DarkPiglet` `main` at [1871790](https://github.com/DarkPiglet/DarkPiglet/commit/187179077c51f0b5b6a02135187c5e531547b6df), following [AGENTS.md](https://github.com/DarkPiglet/DarkPiglet/blob/187179077c51f0b5b6a02135187c5e531547b6df/AGENTS.md), the [approved rules](https://github.com/DarkPiglet/DarkPiglet/blob/187179077c51f0b5b6a02135187c5e531547b6df/Development%20Governance/Approved-Rules.md) and the [shared review loop](https://github.com/DarkPiglet/DarkPiglet/blob/187179077c51f0b5b6a02135187c5e531547b6df/Shared%20Notes/Handoff.md#L1962-L1976).

No material conflict or unnecessary restriction surfaced. One dated entry, independent verification and a firm stop protect the drafts and local checkout without adding a second report. The instruction leaves the standard for a useful proposal implicit. For reuse, add “Show which future decision would change and what evidence would challenge the proposal. Test the design with hypothetical cases only.” If evidence or authority runs out, report the gap and stop the affected work. Repeating a review cannot supply missing evidence.

### Reusable [framework v0.1](https://github.com/DarkPiglet/DarkPiglet/blob/187179077c51f0b5b6a02135187c5e531547b6df/DRACI/Retrospective-Analysis-Framework-DRAFT.md)

- **Keep the six questions and evidence labels (§§2–3).** Judge Rob’s, Priya’s and Codex’s choices against the facts, rules and feasible alternatives available at the time. Later corrections may change our understanding of results. Keep them separate from what participants could have known. Tie verified facts, reported observations, inferences and unknowns to individual claims.
- **Revise the default scope (§§1, 2.1, 5–6).** A routine phase review could inherit a full project history and repeated framework audits. Let each assignment set the period and depth. Follow earlier dependencies where authorized and consequential. Reuse a prior method review unless assumptions change materially or evidence exposes a weakness. Replace §6 with a link to the CRM assignment so its timing and scope have one home.
- **Challenge causal claims (§§2.4–2.6, 3).** For each consequential explanation, seek a comparable success, exception or contrary record where available. State what conditions make the lesson transferable and where it might fail. Count an incident once even if two handoffs describe it. One serious event can justify a precaution without proving recurrence. If rival explanations survive, state what evidence would distinguish them. Never infer labor from elapsed time alone.

### [CRM assignment v0.1](https://github.com/DarkPiglet/DarkPiglet/blob/187179077c51f0b5b6a02135187c5e531547b6df/DRACI/CRM-Retrospective-Assignment-DRAFT.md)

- **Keep the separate launch and clarify the cutoff (§1, B1, §3).** The [December 15 shared entry](https://github.com/DarkPiglet/DarkPiglet/blob/187179077c51f0b5b6a02135187c5e531547b6df/Shared%20Notes/Handoff.md#L1-L9) reports merge and staging while 22.0 remained in daily use. That does not establish stable 22.1 use. The eventual launch should cite framework approval, acceptance and merge evidence, Rob and Priya’s dated stability confirmation, cutoff with time zone, approved sources, exact revisions and publication permissions. Distinguish events through cutoff from later corrections or branch tips observed later. Keep January’s mass-send validation separate and pending until verified.
- **Balance breadth and depth (B1–B2).** Map the full approved lineage from Recycle Log and Recycle Contacts–Agreements through stabilization, including abandoned work. Treat the named issues as examples. Follow surprises within approved sources, prioritizing consequences, recurrence and uncertainty. Compare successes as well as failures. Check material claims from earlier reports against available originals. Flag unresolved contradictions and limit claims about missing events to the sources examined. Stop a lead when more detail is unlikely to change a conclusion. Record gaps and continue independent authorized work. A newly linked repository outside scope needs separate approval. This limits both selection bias and repetitive reconstruction.
- **Keep one report with an executive summary and a short handoff pointer (§3).** Framework §4 makes retention conditional, while CRM B4 requires a matrix. A full inventory could crowd out learning. Prefer a compact appendix that rechecks the prior inventory, groups demonstrably equivalent refs and details exceptions. Reserve a full inventory for a specific retention decision. Replace “ARCHIVE BEFORE REVIEW” with “PRESERVE pending separate archive decision.” A merged branch with a rollback or pending validation dependency stays protected. Unknowns remain preserved.

### Proposed effectiveness check for framework §4 and CRM B3

“Prioritize by expected benefit, strength of evidence, risk and effort. For each priority proposal, name the next decision, trigger, proposed owner and limits of applicability. Compare the simplest worthwhile change with keeping current practice. At a named milestone, check both whether the practice was used and whether it helped. Identify a baseline or comparable case, evidence source, safeguard and what would support keeping, revising or dropping the proposal.”

**Hypothetical example under [rule 4B](https://github.com/DarkPiglet/DarkPiglet/blob/187179077c51f0b5b6a02135187c5e531547b6df/Development%20Governance/Approved-Rules.md#L36-L39).** If needless relaunch requests recur, a handoff could put the permitted next step beside the approval request. At the next similar milestone, the reviewer could check whether the wording appeared and compare the proportion of eligible holds that prompted a redundant launch request before and after the change. Use existing handoffs and approval records. Eligible holds require a still-active assignment, verified consent, required records, satisfied safeguards and no other stop or fresh launch requirement.

Independently check whether any work resumed despite a required stop, including cases outside the eligible group. A lower rate with safeguards intact and less overall review effort supports reuse. If added paperwork offsets the savings, simplify or drop the change. An improper resumption warrants review even if the rate falls. If records are thin or the mix of assignments changed materially, mark the result inconclusive and identify a comparable future observation. No extra tracking system is needed.

### Review outcome and open decisions

**Add to framework §5 and CRM B5.** Can a reader trace each priority lesson to evidence, explain where it might fail and decide what to do next? Narrow unsupported claims and preserve valid independent findings.

After each substantive change I repeated the complete review of the instruction, drafts, findings and proposed revisions for intent, evidence, coverage, logic, effort, authority, safety, sequencing, stopping and publication scope. The final pass found no further meaningful improvements to this review. No historical investigation or measurement of benefits was performed.

**STOP for Rob and Priya.** Which revisions should carry forward? Before Stage B, what evidence will establish stable daily use, and is a full retention matrix warranted? Both drafts remain unchanged and unapproved. Stage B requires separate authorization. This entry adopts no policy and authorizes no application, data, archive or cleanup action.

---

## December 14, 2026 — Initial DRACI setup complete

**PLANNING DOCUMENTS PUBLISHED; DRAFT ONLY. NO ACTIVE CODEX ASSIGNMENT.**

The dedicated DRACI folder now contains this handoff, the [reusable retrospective framework draft](Retrospective-Analysis-Framework-DRAFT.md), and the [CRM-specific staged assignment draft](CRM-Retrospective-Assignment-DRAFT.md). The latter specifies a proposed Stage A (independent challenge of the framework and assignment; stop for Rob/Priya review) and Stage B (full read-only evidence-backed project retrospective after separately confirmed approval, milestone and scope). Both are draft proposals; neither is a controlling assignment. This establishes the remote GitHub exchange location and planned sequence; no separate repository is needed.

Rob explicitly deferred reconciliation of the locally modified `Shared Notes/Handoff.md` after GitHub Desktop refused the pull. Preserve his local checkout unchanged; DRACI documentation is maintained through the remote repository until a safe local setup is separately agreed. No stash, discard, reset, pull or conflict resolution is requested. The local DRACI folder may remain empty; remote files are authoritative for planning, not authorization.

Next: collaboratively refine the two drafts, then separately authorize Stage A if desired. Continue CRM acceptance as planned; tomorrow's testing, release and daily-use gates are unchanged. Begin Stage B only at an approved cutoff after 22.1 acceptance, merge and stabilization; January's live mass-email verification remains separate. No governance adoption, source edits, archiving, cleanup or branch deletion is authorized. No Codex run has started.

---

## December 14, 2026 — Initial planning

**DRAFT PREPARATION ONLY. NO ACTIVE CODEX ASSIGNMENT. NOT AUTHORIZED FOR RETROSPECTIVE EXECUTION.**

Rob and Priya established DRACI as a separate, reusable project for development retrospectives and lessons learned. The [draft retrospective analysis framework](Retrospective-Analysis-Framework-DRAFT.md) defines the intended outcomes, evidence standards, scope discipline and analytical review process. It is a working proposal for discussion, not adopted governance.

**Primary objective:** Gain transferable knowledge and improve future project decisions, governance and development practices; application improvement and historical branch organization are secondary outcomes.

**Next steps (planning, not authorization):**
1. Rob and Priya refine the draft framework.
2. When separately instructed, Codex critically reviews the framework for completeness, clarity, proportionality and open-ended investigative latitude; report proposed improvements without starting the historical investigation.
3. Rob and Priya approve the framework and separately prepare a project-specific execution assignment for the first CRM retrospective when CRM 22.1 is accepted, merged and stable in daily use. January's complete mass-send workflow remains a separate pending validation; no claim of its completion is made.
4. Review the retrospective and proposed lessons before deciding any governance adoption, source changes, archive or branch cleanup.

This handoff is separate from the [active CRM/shared handoff](../Shared%20Notes/Handoff.md). It does not supersede any CRM testing or release restriction and is not a launch instruction. Follow the root [AGENTS.md](../AGENTS.md) and [approved governance](../Development%20Governance/Approved-Rules.md). Do not infer permission to access protected data, execute tests, edit application code, merge, deploy, remove branches or archive/delete files. Stop for Rob/Priya approval before a new assignment.

---

## December 20, 2026 — CRM branch retention review complete

The [CRM branch retention follow-up](CRM-Branch-Retention-Followup-20261220.md) covers all 32 branches and records four revised recommendations. Ten branches remain on hold pending evidence checks. No cleanup was authorized or performed. **STOP for Rob and Priya’s review.**

---

## December 20, 2026 — Governance refinement approved

Rob approved the [section 9 refinement](../Development%20Governance/Approved-Rules.md#9-evidence-retention-and-proportionate-retrospective) to keep investigation, decisions and cleanup separate and avoid reopening settled work. No cleanup was authorized.

---

## December 20, 2026 — CRM branch retention reconciliation complete

The [reconciliation](CRM-Branch-Retention-Reconciliation-20261220.md) identifies which lessons and technical records are already preserved and revises nine branch recommendations. Four refs remain pending review. No cleanup was authorized or performed.
