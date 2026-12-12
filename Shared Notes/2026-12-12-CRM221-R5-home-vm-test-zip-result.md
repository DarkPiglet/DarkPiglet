# CRM 22.1 R5 — Controlled home-VM TEST ZIP result

**Assignment:** `CRM221-R5-HOMEVM-TESTZIP-20261212`

**Outcome:** **BUILD AND TEST PASS; ARCHIVE CONTENT GATE FAILED; ZIP PUBLICATION BLOCKED; STOP.**

The verified latest non-Git one-shot candidate copied into a new isolated non-Git stage with zero source mismatches and no operational seed. The seed-free self-contained Release `win-x64` build passed with 0 warnings/0 errors, and the exact fixture-independent slice passed 19/19 using deliberately nonexistent database paths.

One uniquely named database-free archive was created at the preflight-verified package destination with create-new semantics. Its completed-archive audit found 319 files, zero database/PDB/settings/log/temp/traversal entries, every required file present, and a fresh 319/319 extraction with zero hash mismatches. However, both application DLLs embed the staging machine's absolute user path in PE CodeView debug records. That violates the controlling prohibition on machine/user-specific protected paths.

The failed archive was therefore moved off the shared package destination into private recoverable evidence. Attempt archive: 56,581,306 bytes; SHA-256 `30336D6DD8C0D176371D86AADD3296BEBDAF6F881223FC6CEEFFEE10B2660217`. **No valid assignment ZIP remains published, and no second ZIP, rebuild, binary rewrite, source change, or remediation phase was attempted.**

The staged fail-closed launcher passed syntax validation and a missing-database stop check, but any future launch remains blocked pending both a compliant rebuilt archive and a separately verified disposable writable schema-25 database/profile. VM-01 through VM-06 are NOT RUN. Nineteen missing-fictional-fixture tests remain BLOCKED; Designer/manual/DPI checks remain deferred.

Protected candidates/source, CRM 22.0, databases including `Z:\CRM.sqlite`, settings, integrations, and operational/recovery evidence stayed unchanged. No source promotion, install, deployment, live message, or operational database access occurred.

[Full project result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-12-crm221-r5-home-vm-test-zip-result.md). Project documentation commit: `e1119283b27cded21f6adedbfee3425e905d25a9`.

Resolving the embedded machine-path defect requires a separately authorized packaging remediation/rebuild decision. **STOP for Rob/Priya review.**
