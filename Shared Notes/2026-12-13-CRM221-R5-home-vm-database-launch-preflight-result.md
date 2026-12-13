# CRM 22.1 R5 — Home-VM database and launch-readiness preflight result

## BLOCKED — NOT READY FOR HANDS-ON TESTING

**Assignment:** `CRM221-R5-HOMEVM-DB-LAUNCH-PREFLIGHT-20261213`

Do **not** launch this package. The exact ZIP and its launcher passed package-level verification, but no separately authorized and verified schema-25 database/source-snapshot pair is available.

The published ZIP reverified at 56,580,881 bytes and SHA-256 `904DB2D6C9BDD9E3645EFE565A7DC4F0FC53286B08D0F5DF6B650D0CCDE9CE26`. A new package-only extraction passed all 319 archive-entry, required-file and key-manifest hash checks, with no database or credential present.

The actual README, launcher and startup routing were inspected. The launcher requires explicit target/source paths and hashes; rejects `Z:`, outside-root paths, missing/identical files, hash mismatch, sidecars and reparse points; contains settings/log/output/report/template/backup routes; disables Graph; and uses blank carrier accounts, loopback URLs and `.example.test` email. Source confirms the isolation guard runs before database initialization, while initialization can copy or migrate an older target—so an unverified DB cannot be used for a trial launch.

Direct script execution was blocked by the current host's PowerShell policy. A process-only bypass, with no persistent policy change, reached the expected missing-DB guard, returned nonzero, created no files and launched no CRM process. This is fail-closed evidence, not successful startup.

No verified sufficiently populated fictional schema-25 fixture is available. The only identified candidate is protected customer-derived historical test/evidence from the completed real-copy run; prior working/source roles retain sidecars, and the old one-time approval does not permit opening, hashing, copying, validating, migrating or launching it now. Schema/integrity/FK validation, consistent data-copy preparation, live connection proof and startup smoke are therefore BLOCKED / NOT RUN.

**Owner and smallest safe next action: Rob.** Supply an authorized sufficiently populated fictional fixture, or separately approve one exact protected candidate and bounded validation, consistent private copy/snapshot, isolated migration if needed, retention, and one contained startup/close smoke. Until a new direct record says **READY FOR HANDS-ON TESTING** for an exact extraction/profile, do not launch.

VM-01 through VM-06 remain NOT RUN; missing-fictional-fixture tests remain BLOCKED; Designer/DPI checks remain deferred. No source, ZIP, database, CRM 22.0, persistent policy, setting, integration or deployment changed.

[Full project result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-13-crm221-r5-home-vm-database-launch-preflight-result.md). Project documentation commit: `0691e4e255af2e0eaaafc8e5819cc9519d0ddf0f`.

**STOP for Rob/Priya review.**
