# CRM 22.1 R5 — isolated Designer investigation result

**Assignment:** `CRM221-R5-DESIGNER-ISOLATED-BROAD-20261212`
**Date:** December 12, 2026 (Pacific)
**Project branch:** `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`
**Classification:** **REPAIRED IN ISOLATED COPY / VALIDATED; NOT PROMOTED**

## Sanitized result

The investigation stayed inside a verified, non-Git disposable copy of the protected CRM 22.1 recovered candidate. A source-matched Debug build caused Form1 to load in the Visual Studio graphical Designer with all six formerly unresolved same-project types represented: `SiteInformationEditor`, `DataGridViewNullableCalendarColumn`, `ContactCardsEditor`, `RecordedActivityChart`, `SiteCardGrid`, and `CompleteBorderComboBox`.

One authorized Designer save retained every custom-control construction, field, name, parent relationship and relevant property. It normalized stale layout serialization rather than repeating the prior destructive removal. The evidence supports an effective missing-current-Debug-output condition at the Designer-evaluated build location. The exact internal assembly request and probe path were not captured: the single bounded WPR start was rejected by Windows with access denied before a trace session existed, and it was neither retried nor elevated.

A distinct dirty-on-open transaction was reproduced as `Change txtCompanyQuickSearch.Size`, even though the live and serialized size were both `466, 23`. In the copy, adding `txtCompanyQuickSearch.AutoSize = False` immediately before its existing `Dock = Fill` assignment eliminated the no-op transaction. After rebuilding, Form1 opened without an error, dirty marker or Undo entry; two clean saves were byte-identical; close produced no prompt.

Verification completed:

- Debug build: 0 warnings, 0 errors.
- All six custom types remained represented after save/reopen.
- Copy-only `Form1.Designer.vb` and `Form1.resx` hashes remained identical across two final saves.
- Focused offline `SiteInformationEditorTests` and `ContactCardsEditorTests`: **17 passed, 0 failed, 0 skipped**.
- No operational CRM executable, customer/production database, external integration, deployment or release path was exercised.
- Protected project source, recovery material, CRM 22.0, shared VS/Windows configuration and operational data remained unchanged.

[Full project result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-12-crm221-r5-designer-isolated-investigation-broad-result.md). Project documentation commit: `6334c364de7a05ee12e5dafd43023177e9a320a8`.

The remaining DesignToolsServer `Properties/GetValue` null-reference message was nonblocking and is not evidenced as the former six-type cause. The exact loader probe remains unobserved, but no further trace is needed to establish the validated disposable-copy behavior. The candidate's normalized Designer output and one-line dirty-state repair have **not** been promoted to protected source.

The canonical review loop completed with zero necessary corrections on its final pass. CRM 22.0 remains daily-use; CRM 22.1 remains unapproved. **STOP for Rob/Priya review; no source promotion, acceptance, release or deployment phase is authorized.**
