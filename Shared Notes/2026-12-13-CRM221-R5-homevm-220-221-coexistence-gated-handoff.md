# CRM 22.1 R5 — home VM two-version coexistence / guarded-launch compatibility check

**BLOCKED — NOT READY FOR HANDS-ON TESTING. DOCUMENTATION-ONLY HANDOFF, NOT EXECUTED.** No actual two-window launch, process-compatibility verification, package change or daily-use authorization has occurred.

**Assignment:** `CRM221-R5-HOMEVM-220-221-COEXISTENCE-GATED-20261213`  
**Decision:** Rob, Sunday December 13, 2026, requested a narrow Codex test **today**, before leaving, to learn whether CRM 22.0 and the current CRM 22.1 R5 can run visibly side by side on his **home Windows VM**. He previously ran CRM 22.0 and an *older* 22.1 version at the same time for interface comparison; that history is useful but does not qualify today's guarded launcher. If coexistence is blocked, provide the **minimal safe remedy and evidence needed**, not an unauthorized code change. Rob will trigger Codex separately using his normal instruction.  
**Authoritative project:** `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`. Shared authority: `DarkPiglet/DarkPiglet:main/Shared Notes/Handoff.md`. Read current `AGENTS.md`, both handoffs and approved isolation/governance rules before acting.

## Priority and strict scope

This **single compatibility check takes precedence over the pending work-PC test-ZIP packaging assignment** while Rob decides whether to launch Codex. Keep that separate packaging assignment intact and **do not execute it as part of this one**. No new ZIP, Release build, project source change, script modification, installation, promotion, schema migration, cleanup or unrelated test. No mutation to CRM 22.0 daily-use application, live/customer/master/USB/`Z:\CRM.sqlite` database, protected worktree, user profile or original order files. No live Graph/Outlook/email/shipping/carrier/box-order actions. This is **read-only UI coexistence**, not Save/Cancel, copy of real daily transactions, box-form replacement, or deployment.

**Exact current R5 candidate (verify independently):** `Z:\CRM221-R5-Test-Zips\CRM221-R5-Visual-Alignment-Refinement-20261213-1420.zip`; 56,579,711 bytes; SHA-256 `FCC006349C24F9A32CF0D367EC3CC596FC108FC3F095131576BD6C2242191DA7`; 319-entry audit previously passed. Within it `CRM.exe` SHA-256 `BB2FE618DDBDE3047791B883D4CE72492F76A8C9508CA8E459906D6C36711F0D`, `CRM.dll` `C778278965E518D1BBE52D1F3BFCB94F1F7B3E631C4FE30BF457AA66544AFCC7`, guarded launcher `632A19B2547D813AE0E427E16AF149A75617E33C05D9283FD48567D38C2DB094`. The [latest VM-04 result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-13-crm221-r5-vm04-functional-stability-gated-result.md) tested this **unchanged** package with all sessions independently closed. That prior success does **not** establish two-process readiness.

**Known shared-setting risk:** `docs/CRM Settings Storage.md` records that CRM settings default to `%LOCALAPPDATA%\DeltaTrak\CRM\settings.json`, overridable for isolated use with `CRM_SETTINGS_PATH`. The per-user GoGreen settings and token cache also have default locations. Two separate executable folders do **not** prove database, settings, log, backup, template, document or output-folder separation. Independently verify both versions' actual effective routes and whether the older 22.0 can be safely isolated; never assume both versions honor the same override or integration-disable switches.

## Gate A — read-only determination before launching anything

1. Read the **actual byte-verified R5 package's guarded launcher** and its relevant external helpers; identify precise existing-process checks and handling, output/input requirements, enabled integrations, PowerShell host and fail-closed behavior. Record whether the current launcher rejects all `CRM.exe` instances or only the selected test target. **Do not infer behavior from a historical script, a Git branch copy or the old 22.1 build.**
2. Find the **exact previously available 22.0 test executable** (if any), its own verified launch/configuration rules and a separately approved **fictional/disposable compatible DB source**. Do not launch daily-use 22.0 itself or connect to its live DB. Check that 22.0 and 22.1 require compatible but **separate** test schemas (no schema 25 opened by 22.0 unless separately proven safe); inspect default and overridden data/settings paths, process identity/single-instance behavior, and read/write/backup/log/Excel-output paths. If no safe isolated 22.0 artifact or fixture exists, **STOP — BLOCKED**, report the exact missing item and owner.
3. Inspect current processes, launch identity, exact isolated path containment, SQLite source/working-role hashes, integrity and FK results, sidecars, and credential/integration routes using previously approved immutable-safe procedures. Record actual state; do not assume the prior end-of-run process state persists. **No live databases or real customer files.**
4. If static inspection conclusively proves the existing guarded launcher will refuse a second CRM, **do not run an expected-to-be-rejected or bypassed launch merely to confirm it**. Report `CONCURRENT MODE BLOCKED BY GUARD` with the exact script condition, and propose a *separately approvable* minimal compatibility validation/guard design; leave all code unchanged.

## Gate B — conditional single contained two-window attempt

Only if Gate A identifies a genuinely supported and authorized path that preserves **all original guards** and both isolated profiles, independently verify **READY FOR HANDS-ON TESTING — EXACT HOME-VM TWO-PROCESS SESSION**:

- exact audited R5 ZIP, launcher, binaries and fresh extracted hashes; verified safe separate 22.0 artifact;
- current Windows identity and script host; two independent, approved fictional/disposable DB sources/baselines/working copies with distinct paths; correct respective schema, integrity `ok`, zero FK violations and initial zero sidecars;
- separate settings, logs, backups, template/order-output, GoGreen and all other writable or import paths; no shared production/default-user configuration; both integrations/email/Graph/carrier/shipping paths proved inert;
- no unrelated processes/open profiles, exact allowed process state for each step, agreed normal-close/postflight and rollback procedure.

If **any** condition cannot be independently proved, issue **BLOCKED — NOT READY FOR HANDS-ON TESTING** and STOP without starting either application. Never change the launcher, skip a no-process guard, launch `CRM.exe` directly, force-close CRM, or run both against the same writable DB.

If fully READY, **one** bounded attempt only:
1. Open isolated 22.0 by its verified safe procedure (not the real daily 22.0). Confirm UI responsive and record its actual process identity + exact isolated database/settings routes.
2. With 22.0 open, invoke the **unchanged guarded R5 launcher** exactly as approved. If it fails closed on the 22.0 process, record the explicit guard refusal, **do not retry/bypass**, close isolated 22.0 normally and proceed to postflight.
3. If R5 opens safely, observe both windows responsive; navigate harmless read-only controls and visually compare at the same time. **No Save, new record, order forms, email, approvals, downloads or external actions.** Close R5 normally, then 22.0, and verify final zero-process state, isolated DB schema/integrity/FK, source/baseline hashes, recorded allowable working changes, sidecars, logs and backup/output containment.
4. On any unexpected process collision, real file route, crash, unhandled exception or unresolved write, **STOP** with evidence; never repair and retry under this assignment.

## Required result / decision for Rob

The result's first line and Codex's direct handoff must say either:
- **READY FOR HANDS-ON TESTING — EXACT HOME-VM SESSION** only if *all prerequisites actually verified*, followed by the observed `PASS: TWO ISOLATED WINDOWS OPENED AND CLOSED` after the one approved test, if it passed; **or**
- **BLOCKED — NOT READY FOR HANDS-ON TESTING**, with exact missing prerequisites, process/script blocker, owner and safe next step. On an observed product or process failure, use `FAIL` for that test case without representing the session as passed.

Report Gate A static conclusions separately from Gate B runtime results: `PASS / FAIL / BLOCKED / NOT RUN` with exact artifacts and IDs; sanitized evidence only. Identify the smallest corrective design if blocked, **do not implement** it without a new explicit authorization. If the session is not cleared, do not invite Rob to run it himself.

Even a successful **home VM** test would establish coexistence **only for that tested environment**, not prove that the physical work PC can safely run both and not authorize daily-use 22.1. The previously planned [work-PC acceptance ZIP + written test-plan assignment](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-13-crm221-r5-workpc-testzip-and-testplan-preparation-handoff.md) remains **pending and separate**. CRM 22.0 remains daily until normal work-PC acceptance, release build and Rob's explicit cutover.

Publish findings to the project and shared authoritative handoffs only if allowed, independently refetch both, run the continuous-improvement loop against the actual evidence and this assignment until no meaningful defect remains, then **terminal STOP for Rob/Priya**. Do not chain into the packaging assignment or another test.
