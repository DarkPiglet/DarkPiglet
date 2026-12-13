# CRM 22.1 R5 — Home-VM TEST ZIP debug-path remediation result

**Assignment:** `CRM221-R5-HOMEVM-DEBUGPATH-PACKAGE-REPAIR-20261212`

**Outcome:** **BUILD/PACKAGE PASS — TEST ZIP PUBLISHED — LAUNCH BLOCKED — STOP.**

A fresh non-Git stage matched all 462 files from the verified latest one-shot candidate. Command-line build/publish properties `DebugType=None` and `DebugSymbols=false`, with `CRMIncludeOperationalSeed=false`, removed PE CodeView staging-user paths from both application DLLs without application-source edits or binary patching. The Release self-contained `win-x64` build passed with 0 warnings/0 errors. After preserving an initial invalid-filter zero-test invocation, the corrected fixture-independent run passed 19/19 with nonexistent contained database paths.

Published TEST ZIP:

- `Z:\CRM221-R5-Test-Zips\CRM221-R5-HomeVM-Test-DebugPathRepair-20261212-162518-af16ce9e.zip`
- 56,580,881 bytes
- SHA-256 `904DB2D6C9BDD9E3645EFE565A7DC4F0FC53286B08D0F5DF6B650D0CCDE9CE26`

The completed archive contains 319 files, with zero forbidden/unsafe/missing entries and zero machine/user protected-path matches. A fresh private extraction contained the same 319 files with zero missing, unexpected, or hash-mismatched entries. Both extracted DLLs contain only the normal reproducible debug entry. No database, PDB, settings, credential, log, temp build tree, or customer record is included.

The retained launcher parsed successfully. The current host required process-only Windows PowerShell execution-policy bypass to run the dry check; it then stopped on the expected missing database, returned nonzero, created no files, and launched no CRM process. Artifact status remains **BUILD/PACKAGE PASS — LAUNCH BLOCKED** pending a separately authorized and verified disposable writable schema-25 database/profile.

VM-01 through VM-06 are NOT RUN. The missing-fictional-fixture cases remain BLOCKED; Designer/manual/DPI checks remain deferred. Structured dated/author-attributed Notes remain deferred to CRM 22.2. Protected source/candidates, CRM 22.0, all databases including `Z:\CRM.sqlite`, settings and integrations remained untouched. No source promotion, install or deployment occurred.

[Full project result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-12-crm221-r5-home-vm-debugpath-package-repair-result.md). Project documentation commit: `16ffa876b95ed33737e8849eeef04000891df8d8`.

**STOP for Rob/Priya review.**
