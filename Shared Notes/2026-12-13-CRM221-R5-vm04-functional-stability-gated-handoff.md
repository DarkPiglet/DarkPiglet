# CRM 22.1 R5 — VM-04 persistence → form-exit stability → bounded functional acceptance

**Assignment:** `CRM221-R5-VM04-FUNCTIONAL-STABILITY-GATED-20261213`  
**Decision:** Rob, December 13, 2026: visual review shows no material remaining layout defects; minor Site label-to-control vertical spacing will be adjusted later in Visual Studio Designer. Rob authorizes continuing the next planned testing gates, aiming for a possible December 14 work-day decision **only if evidence supports it**.  
**Repository/branch:** `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`. Shared governing handoff: `DarkPiglet/DarkPiglet:main/Shared Notes/Handoff.md`.

## BLOCKED — NOT READY FOR HANDS-ON TESTING (VM-04 OR DAILY USE); PLAN ONLY, NOT EXECUTED

This is a **new controlling, documentation-only next assignment**, not a claim that Codex has started, the final visual review session has closed, VM-04 is READY, release has passed, or CRM 22.1 can be used tomorrow. The previous assignment ended in terminal STOP with one guarded maximized visual-only CRM **open when last verified**. Its **final normal close and full postflight remain unverified**, so do not assume the process is still open or already closed. Rob reports that the layout is acceptable for moving to validation, with a small nonblocking label-spacing refinement deferred. That refinement is **not present in the audited ZIP** and must not be silently introduced into a test result.

**Latest tested evidence:** [December 13 visual-alignment result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-13-crm221-r5-visual-alignment-refinement-100pct-result.md). It reported the audited database-free file `Z:\CRM221-R5-Test-Zips\CRM221-R5-Visual-Alignment-Refinement-20261213-1420.zip` (56,579,711 bytes; SHA-256 `FCC006349C24F9A32CF0D367EC3CC596FC108FC3F095131576BD6C2242191DA7`), 319/319 entries, exact source lineage, 7/7 focused tests and isolated visual/smoke passes at 1680 × 1050 / 100%. **Those checks qualify only their exact prior visual-only session; they do not qualify database-write testing, tomorrow's work machine, or daily deployment.** No new build or ZIP is requested unless evidence proves the existing verified one cannot meet a mandatory gate.

Read both current authoritative handoffs, applicable `AGENTS.md`, the exact December 13 result, prior immutable-safe SQLite incident/recovery evidence, approved VM test rules and actual available runtime artifacts. Verify source/package/profile/helper lineage and authority. Do not substitute repository-branch binaries, a different extraction, a stale ZIP, or an unverified local package for the specific tested candidate.

## Gate 0 — reconcile and close the previous visual review

1. Confirm whether the exact prior visual-only CRM process/session is still running; do not infer live state from an old PID or handoff. **If open, Rob closes it normally**; do not force-close it or start a second CRM. If already closed, do not reopen it merely to close it again.
2. Use the proven immutable-safe, sidecar-free inspection procedure to establish final zero-process state, guarded file/path identity, unchanged private source/baseline hashes, private working role provenance, schema-25 / 36-table facts, integrity `ok`, zero FK violations, and no unexpected WAL/SHM sidecars or changes. Record any expected *working-copy* change separately from immutable source; never paper over unexplained changes.
3. If the original profile, helper, permission, identity, final close, or any postflight evidence cannot be verified, **STOP — BLOCKED** before any dependent launch or data-write test. Preserve evidence. No direct access to `Z:\CRM.sqlite` or protected USB/master/daily databases.

## Gate 1 — qualify VM-04 Save / Cancel on disposable data

1. Only if Gate 0 passes, independently establish **READY FOR HANDS-ON TESTING — EXACT VM-04 DISPOSABLE SESSION** before launching/typing/saving: same audited application package or a separately requalified exact package; SHA-256 and 319/319 fresh-extraction/manifest checks; unambiguous paths; current Windows identity and launcher/helper; accepted schema/integrity/FK/source/working-copy checks; verified non-production **new private disposable writable schema-25 working copy** from an already approved clean source, with protected reference/source snapshot retained read-only; and no active CRM process/sidecars. Explicitly prove all integrations (Graph, email, carrier/pickup, external delivery) disabled. A ZIP's existence, or previous visual-only READY, is insufficient.
2. Use one **non-sensitive, easily identified test record in the disposable working copy only**. Before any edit, record the original field value, exact record identity, relevant audit/version counts, all database role hashes and sidecar state; verify there is no connection to a protected or live DB. Do not assume a contact/company/site from a production record is safe to alter.
3. **Cancel path:** change one ordinary supported editable field, then Cancel; confirm UI reverts, reopen shows original value, and no persistent row/audit/version mutation occurred. **Save path:** change one ordinary field in a separate bounded trial; Save, reopen, confirm exactly the intended new value and expected audit/version behavior, and no unrelated record change. Avoid Delete, Restore, bulk edits, import, Send or external actions. If the field cannot be safely identified, STOP. A post-Save disposable **working DB hash may legitimately change**; verify expected row/audit differences, unchanged read-only source, integrity/FK and backup/sidecar conditions, rather than falsely requiring unchanged writable working hash.
4. Close normally and perform full process/SQLite/containment postflight. Record **PASS, FAIL or BLOCKED** for Cancel and Save separately, including exact observed value/audit effects, without exposing personal customer data. Any failure or uncertainty stops the dependent regression stages; do not patch source or data under this assignment.

## Gate 2 — regression for the known form-exit hang/crash (conditional)

Only if VM-04 passes, use another newly qualified, independent disposable private profile and the exact package. Reproduce the historical sequence using UI controls only:
- Open Monthly Drafts → Monthly Draft Creator (including its Settings subform); exit Settings by **Cancel**, exit the Creator by **X**, then open a different sub-menu (e.g. Export Data or Settings). Check responsiveness and that CRM stays running. 
- Repeat the distinct **Settings X** path (and Creator X) on a fresh verified session when necessary; check the next menu, normal-close ability and zero unhandled exceptions/hangs. Historical failure was "Not Responding" followed by exit after about ten seconds; **do not infer failure or success from elapsed time alone**.
- If the current UI's actual menu flow differs, document exact observed steps rather than fabricating a reproduction. No drafts created/sent, real mailbox opened, external authentication, email or carrier action. If safe isolation cannot be proven, STOP; source-only inspection is not a runtime PASS.

Record actual responsive/closed state, any diagnostic logs, and normal-close plus full postflight. On a reproduced hang/crash, STOP and report exact steps/evidence and a separately proposed minimal fix; **no autonomous code repair, new package, or repeat-until-pass loop**.

## Gate 3 — bounded functional confidence (conditional)

Only if Gate 2 passes, perform the already established relevant automated tests and a short non-destructive UI check on a fresh disposable/disabled-integration session, focused on:
- company/site/contact selection, search, correct email/office/mobile rendering, and Site/Contact History display;
- ordinary edit binding and audit integrity already covered by VM-04; no additional protected-data write tests;
- the date fields (including Last Return and Posters Sent), Site Notes, label alignment and controls being usable at **1680 × 1050 / 100%**; record the small label-gap observation as deferred rather than counting it as fixed;
- normal exit/reopen and no recurrence of form-close crash; obvious regressions or serious warnings are blockers.

No mass email, shared mailbox integration, UPS/FedEx live operation, import, schema migration, source merge, broad UI redesign or unrelated backlog feature. Record tests actually run, gaps, exact executable/profile, failures and pass counts; do not relabel a subset as comprehensive regression.

## Gate 4 — decision and publication

Report **READY FOR HANDS-ON TESTING** only for a particular session/package with **all applicable launch prerequisites actually verified** and exact permissible actions; otherwise begin direct status / README / completion report with **BLOCKED — NOT READY FOR HANDS-ON TESTING**, name unmet prerequisites, owner and safe next action. Distinguish test readiness from release/daily-use approval. Publish sanitized stage-by-stage evidence in project and shared handoffs, independently refetch published content, and terminal STOP.

For **Monday, December 14**, daily-use remains **BLOCKED** until: Gate 0–3 PASS (or explicit, justified scope-specific disposition of an untested noncritical feature); actual **work-PC geometry/scaling and supported workflows** checked; protected original/database-source isolation verified; tested source **promoted and re-built/repackaged** with identical provenance and independently accepted hashes; any subsequent manual Designer label change itself retested and requalified; stability and essential production tasks accepted by Rob; and an explicit limited deployment decision. Do not represent the 1680 × 1050 VM or a disposable pass as evidence that Rob's physical work PC was checked. Leave **CRM 22.0** as the live daily version unless and until Rob separately approves cutover. Defer 125%/150%/VM-06 as previously agreed, not as PASS.

**Boundaries:** no changes to protected Git/worktrees, source code, schema, operational databases, deployment, mail/external integrations, display settings or CRM 22.0 under this assignment. Preserve all evidence and stop at any failed integrity/safety/readiness gate. Treat the next normal Codex instruction from Rob as the execution trigger; publishing this documentation does not launch Codex.

**Self-review complete for preparation:** gate order does not assume closure or write approval; baseline immutability is distinct from permitted disposable writes; a visual-only package pass is not VM-04 READY; the known crash has two exit paths; deferred DPI tests remain deferred; Monday approval stays conditional; no source changes are authorized by this plan.
