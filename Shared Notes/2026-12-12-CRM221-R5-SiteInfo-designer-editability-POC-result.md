# CRM 22.1 R5 Site Information Form1 Designer editability POC result

**Date:** December 12, 2026

**Assignment:** `CRM221-R5-SITEINFO-DESIGNER-POC-20261212`

**Classification:** **PASS — DISPOSABLE-COPY PROTOTYPE ONLY; NOT PROMOTED**

In a second verified non-Git copy of the validated repaired candidate, the six Site Information nullable date fields, two dropdowns, and eight labels were made direct Designer-owned Form1 objects. Visual Studio's graphical Designer listed all sixteen objects separately in Document Outline. Each was individually selectable in Properties; a field and a label also accepted reversible property edits that persisted through save/reopen.

Final Designer verification was clean: no load error, dirty marker, or Undo entry; two no-op saves kept identical Designer/resource hashes; close/reopen produced no prompt and returned clean. The final Debug build passed with 0 warnings and 0 errors. Seven focused offline tests passed with 0 failures, covering load/no-dirty, nullable values, clear/defaults, read-only behavior, and dirty-event behavior. The existing six activity mappings and the `Boxes`/`Labels` and `FedEx`/`UPS` choices remain represented.

The final experiment delta versus its immutable baseline is exactly two changed files (`Form1.vb`, `Form1.Designer.vb`) and two added files (a nonvisual controller and focused tests). The temporary proof properties and unrelated Designer normalization were removed before final verification. The retained repaired candidate and the real project worktree remained unchanged.

[Full project result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-12-crm221-r5-siteinfo-designer-editability-poc-result.md). Project documentation commit: `f888b8def74b97405f2555c9151a7b5f794c3ae5`.

No application source was promoted or committed. No operational CRM, customer data, CRN, database, external integration, system trace, installation, shared setting, merge, release, or deployment action occurred. The pre-existing nonblocking Designer `Properties/GetValue` diagnostic remains observed. Per Rob's clarification, display scaling, DPI checks, and layout polish were not run and remain deferred.

**STOP for Rob/Priya review and Rob's manual Visual Studio acceptance. No promotion or next phase is authorized. CRM 22.0 remains daily-use; CRM 22.1 remains unapproved.**
