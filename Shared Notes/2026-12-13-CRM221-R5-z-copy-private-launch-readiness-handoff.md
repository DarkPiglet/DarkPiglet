# CRM 22.1 R5 — Z-drive database copy to private guarded launch readiness

**Assignment:** `CRM221-R5-ZCOPY-PRIVATE-LAUNCH-READINESS-20261213`  
**Prepared:** December 13, 2026 (America/Los_Angeles)  
**Target:** Existing `CRM-22.1-R5-Layout-Fixes` Codex project; `DarkPiglet/Weekly-Logger-Search-Application`, branch `crm-22.1-r5-manual-layout-fixes`.  
**Current status: HANDOFF PREPARED; CODEX NOT LAUNCHED. EXISTING CORRECTED ZIP IS BUILD/PACKAGE PASS BUT LAUNCH BLOCKED.**

## 1. Rob's specific decision and scope

Rob confirmed that `Z:\CRM.sqlite` is already a **copy** of his operational CRM database, not the live working master. He expressly agreed to the narrow proposal to **use that named Z-drive file as read-only input**, prepare a **separate isolated working database**, inspect schema and integrity, **migrate only the isolated copy if required**, configure the guarded launcher for the existing corrected ZIP, and perform a bounded, integration-disabled launch-readiness smoke. This is a new one-assignment authorization for that named protected customer-derived test input; it is **not** an approval to operate on other protected files, and being a copy does not make customer information fictional or publishable.

The simplest reliable solution is to retain `Z:\CRM.sqlite` as the unchanged repeatable starting point. Do not open CRM against it directly, edit/migrate/rebaseline it, checkpoint its sidecars, delete it, or use it as a writable target. Rob does not need another permission request for the precise, already approved operations within these safeguards.

**Goal:** turn the **already-built** corrected-layout test ZIP into a private **READY FOR HANDS-ON TESTING** extraction/profile for Rob's subsequent **VM-03 (100%)** and **VM-06 (125%)** manual checks. If any readiness gate fails, report **BLOCKED** with the smallest corrective action. No new build/package is needed.

## 2. Controlling authority and exact artifact

Before protected access, read applicable project and shared `AGENTS.md`, project `HANDOFF.md`, shared `DarkPiglet/DarkPiglet:main/Shared Notes/Handoff.md`, and `Development Governance/Approved-Rules.md`. In particular reconcile:

- `docs/investigations/2026-12-13-crm221-r5-corrected-layout-testzip-readiness-result.md` (current package BLOCKED; actual publish and archive audits).
- `docs/investigations/2026-12-13-crm221-r5-home-vm-database-launch-preflight-result.md` (launcher arguments and migration ordering; an earlier `Z:` copy was schema 24, **not proof of the current file's version**).
- `docs/investigations/2026-12-13-crm221-r5-authorized-existing-db-profile-smoke-result.md` and `docs/investigations/2026-12-13-crm221-r5-minimal-guarded-launch-diagnostic-retry-result.md` (proven private copy and one-smoke procedure; evidence only, **not** permission to reuse that old private source/working profile or its helper).

Verify the real execution identity/Dev context and current relevant GitHub branch/authority without modifying protected local checkout. Verify the exact ZIP on the named Z-drive destination **read-only**, then extract to a **new private local** directory; do not reuse an older extraction, helper or profile:

- `Z:\CRM221-R5-Test-Zips\CRM221-R5-HomeVM-Test-CorrectedLayout-20261213-060916-45dd57a2.zip`
- Size **56,581,748 bytes**; SHA-256 `7E0F4A1F244F3F704B0DDB0358C6E519646880C28EDF1B96CDE0F7C5423CCBEA`.
- Existing audit: **319 entries; 319/319 fresh extraction hashes matched; 0 forbidden DB/PDB/credential paths**; seed-free Release build 0 warnings/errors, focused suite **21/21 PASS**. Those results are already established and are **not** an actual startup or real-VM DPI pass.
- Packaged launcher SHA-256 `632A19B2547D813AE0E427E16AF149A75617E33C05D9283FD48567D38C2DB094`. Independently check launcher/README and key binaries against the existing manifest. Do not edit the ZIP or republish its historical BLOCKED README.

If package, identity, current instructions, or the named input cannot be established, STOP only the affected operation and report the mismatch; never guess paths or substitute another DB.

## 3. Approved protected-input capture and private profile

1. **Classify before opening.** The exact `Z:\CRM.sqlite` is **protected/customer-derived, test-copy role**, not fictional. Inspect only metadata needed to establish exact path/identity, size, lock/active-writer state and possible SQLite `-wal`, `-shm`, `-journal` companions. Authorize access to *this file and its necessary companions only* for a consistent read-only capture. No scans of the Z drive, source customer-record exports, other historical snapshots, CRM 22.0 or operational/master databases.
2. **Leave Z untouched.** Prove a safe, consistent snapshot with writers absent/denied and without creating/modifying source-side sidecars. If there are WAL/SHM files, handle the *complete consistent file set* safely; never blindly copy a live main file or separately mutate/checkpoint the originals. Record before/after file identities, sizes, hashes and sidecar state, in private evidence. If a read-only capture cannot be proven without source writes, BLOCK instead of weakening protection.
3. **Prepare a new short-path private local, access-restricted, non-Git test root** outside Z, application checkouts, operational folders and earlier test profiles. Use a verified consistent private capture to create (a) preserved immutable input evidence and (b) the **distinct source snapshot / writable working roles** required by the packaged launcher, with independent identities and known hashes. Limit ACLs appropriately and forbid customer database files from Git, ZIP, logs, shared notes and any external service.
4. **Verify actual version and quality on private data only.** Inspect `PRAGMA user_version`, migration-history consistency, `PRAGMA integrity_check`, `PRAGMA foreign_key_check`, and required schema/tables. The **earlier** Z copy was documented as schema 24; inspect the current authorized capture rather than assuming 24 or 25.
5. **If schema 24**, use the existing validated 24→25 CRM migration procedure **only on a private working/derived copy**, preserve the unmigrated capture, and verify post-migration schema 25, one coherent migration-history row for version 25, integrity OK, zero FK violations and required tables. Ensure the distinct read-only launcher source role and writable working role each meet the packaged guard's actual version/hash requirements; if needed, derive the clean schema-25 source snapshot from the validated private migrated result, **not by migrating Z**. No ad hoc schema repair, changing business records, silent data cleanup or startup-triggered unknown migration. If unsupported, ambiguous, or failed, BLOCK and preserve evidence.
6. Finish with explicit private accepted hashes, no unaccepted `-wal/-shm/-journal` or locks, a read-only source role, a separately writable working role, and a private baseline that can be restored. Preserve Z-drive identity/hash/sidecar state exactly. Do not call the customer-derived working copy a fictional fixture.

## 4. Guarded launch-readiness smoke — one bounded attempt

Verify the new 319-entry extraction and exact package launcher, then prepare **one** minimal private, hash-pinned launch procedure **outside the immutable ZIP**, bound to the exact extraction, private source, private working database and accepted hashes. Preserve every path/containment/reparse/sidecar/hash/lock check and the guard's refusal of Z as a live DB route. Do not alter application/Designer/source, launcher logic, packaged DLLs, schema scripts, or permanent PowerShell policy. A process-only execution-policy option may be used only as previously proven appropriate.

Before starting, confirm effective settings, output and startup backups stay beneath the isolated private root; sanitize inherited CRM/GoGreen variables; disable Microsoft Graph, email sending/drafts, Outlook and live carrier/order/report integrations; keep carrier accounts blank, carrier endpoints loopback-only and all test mail identities in `.example.test`. No live requests, customer contact messages, or real-data export.

With prerequisites verified, perform **one non-record-changing CRM startup / responsive main-window / normal-close smoke** from the exact corrected package. Capture launcher stage/stdout/stderr, process/window evidence, accepted normal close, post-run locks/sidecars, hashes and contained backup/routes. A blank CRM process `ExitCode` must not be invented as a numeric success or failure; use the actual available launch/close evidence. Do not browse/edit customer records, use Save/Cancel or manually perform VM-03/VM-06. If startup has unanticipated persistent record/schema effects, stop and report instead of silently rebaselining.

A successful smoke plus all identity, database and isolation checks may establish **READY FOR HANDS-ON TESTING — exact new ZIP/extraction/private profile only**. Produce a clear private supplement/status and one-step operator procedure (including exact file/hash pinning, launch/close, and prohibition of record saves); the original ZIP's old README remains unchanged. If anything required is absent, **BLOCKED — NOT READY FOR HANDS-ON TESTING**, with no operator launch instruction. An authorized attempt is not automatically a pass.

## 5. Manual boundary, evidence and STOP

Rob, **not Codex**, subsequently retests:
- **VM-03, 100% scaling:** five date-picker widths/anchors versus Last Follow Up, alignment, buttons and unaffected dropdowns.
- **VM-06, 125% scaling:** preferably original **1680 × 1050** Windows resolution, close/reopen CRM after DPI change; note date fields, State/Province, Add Contact and any clipping. Record actual dimensions if a second resolution is used. **150% remains NOT RUN.**

Historical manual tally is **VM-01 PASS; VM-02 PASS; VM-03 FAIL pending this retest; VM-04 DEFERRED/NOT RUN; VM-05 PASS as Rob reported; VM-06 FAIL pending this retest; 150% NOT RUN**. VM-01/02/05 belong to the older extraction. **Do not perform VM-04 Save/Cancel**; it requires its own bounded write/hash approval. Leave Contact Email-versus-Notes optical width, Designer survival, broad scaling redesign and all new features deferred. Do not merge, deploy, release or change CRM 22.0.

Publish a **sanitized** dated result and concise project/shared HANDOFF updates: exact ZIP name/size/hash; private source/profile identity in **non-sensitive abstract terms only**; actual schema/migration and integrity findings; launcher smoke evidence; explicit READY/BLOCKED with operator next step; preserved Z hash/state; and manual test statuses. Keep raw absolute private paths, credentials and customer data only in access-restricted local evidence. Independently fetch/verify both authoritative remote handoff records and the new result. Then **terminal STOP for Rob/Priya review**; do not initiate Rob's manual tests or a next assignment automatically.

## 6. Continuous-improvement preparation review

- **Authority / safety:** This is Rob's new narrow permission for `Z:\CRM.sqlite` as read-only input, not historical one-time authorization reuse; preserved source and all other protected roles stay outside scope.
- **Correctness / simplicity:** No rebuild, second ZIP, unnecessary broad test suite or fictional fixture creation. Support actual schema 24 or 25 with private-copy-only validation/migration; distinct pinned source/working roles.
- **Test honesty / failure handling:** BUILD/PACKAGE PASS stays separate from launch READY, and from manual VM passes. One guarded smoke with bounded capture; blocked gates produce actionable STOP, not an improvised retry.
- **Final complete review:** Scope, data provenance and preservation, migration dependency, isolation/external effects, minimum viable work, tested-versus-untested claims, operator usability, records, publication, and stop conditions checked. No further material correction identified. Documentation publication is **not** the launch or READY approval; Rob's normal Codex dispatch is still required.
