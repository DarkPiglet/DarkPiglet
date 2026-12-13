# CRM 22.1 R5 — Authorized existing-test-DB profile and smoke result

## BLOCKED — NOT READY FOR HANDS-ON TESTING

Assignment `CRM221-R5-AUTHORIZED-DB-PROFILE-SMOKE-20261213` completed at its mandatory one-launch stop. The exact approved historical customer-derived schema-25 working role was unambiguously matched and preserved. A writer-denying read-only capture included its main file, empty WAL, and SHM; final main/WAL/SHM hashes match the recorded pre-copy values.

SQLite backup created distinct access-restricted private source and working roles. Both passed before the attempt and again afterward: schema 25, integrity `ok`, zero foreign-key rows, migration history through version 25, all required tables, and no active SQLite sidecars. The private source remains read-only and the working role remains writable. No historical DB or sidecar was checkpointed, migrated, repaired, or modified.

The exact approved 56,580,881-byte ZIP reverified at SHA-256 `904DB2D6C9BDD9E3645EFE565A7DC4F0FC53286B08D0F5DF6B650D0CCDE9CE26`; its audited 319-file extraction, guarded routes, disabled external effects, explicit private paths/hashes, and private helper passed prelaunch checks.

The single authorized helper invocation then left no CRM/GoGreen process but also created no contained `Run` tree, settings, log, backup, or runtime output. Application startup and normal close therefore are not evidenced. The command output was not retained in a bounded usable form, so no cause is claimed. Per the first-failure/no-retry rule, no second launch or expanded diagnosis occurred.

[Full sanitized project result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-13-crm221-r5-authorized-existing-db-profile-smoke-result.md). Project documentation commit: `5205d942a9d70f1bbe4d9cccd182923eaa5f8c39`.

The private dated status file records exact local paths/hashes and says not to launch. VM-01 through VM-06 and record/UI acceptance remain **NOT RUN**; Designer/DPI remain deferred; 19 fictional-fixture-dependent tests remain blocked. No source code, ZIP, CRM 22.0, persistent policy, record, external integration, deployment, or original evidence changed.

Rob/Priya must issue a new bounded assignment before any further launch. The smallest safe next scope is to preserve this private profile, diagnose why the helper did not reach `Run`-tree creation, and—only after review—authorize one new contained startup/normal-close attempt. **STOP for Rob/Priya review.**
