# CRM 22.1 R5 `SiteCardGrid` Designer loader investigation

Date: 2026-12-11
Assignment: `CRM221-R5-SITECARDGRID-DESIGNER-CAUSE-20261211`
Disposition: **bounded investigation complete; no production change; STOP for Rob/Priya review**

## Result

The authorized D1-D4 matrix did **not** reproduce the previously preserved `BasicDesignerLoader.DependentLoadComplete - _loadDependencyCount is 0` / ProjectWatcher `InvalidOperationException`. One permitted fresh-process follow-up also did not reproduce it. The smallest deterministic trigger is therefore **not established**.

The current evidence does establish three narrower points:

1. **The real `SiteCardGrid` type alone is not sufficient.** D2 loaded, saved, closed, reopened, saved and closed again before any explicit build. Its Designer and resx remained byte-identical and its four `dgvSites` structural signatures remained exactly one.
2. **A Debug build while any Designer is open is not sufficient.** D3 used a plain `DataGridView`, built successfully with the Designer open, then closed, reopened and saved again without corruption.
3. **The tested interaction is not reliably sufficient.** D4 and the fresh-process F1 follow-up both used the real `SiteCardGrid` and the exact save -> Debug build while Designer open -> close sequence. Both closed without the prior loader/ProjectWatcher exception and retained byte-identical files.

The earlier Stage B failure remains valid first-failure evidence; it is not reclassified as a pass. These results show that its trigger included additional transient Visual Studio Designer/session/reload state not isolated by type choice or open-Designer build timing alone.

## Authority, identity and containment

- Designated repository/branch: `DarkPiglet/Weekly-Logger-Search-Application`, `crm-22.1-r5-manual-layout-fixes`.
- Verified branch head before work: `9fb8658e0b1a89ae3d0743789aff015ec1642bbf`, matching fetched remote.
- Clean application source provenance: the five copied support sources matched clean baseline `4047011e712071ef3c7a38a302df42c568767bf6` byte-for-byte:
  - `SiteInformationEditor.vb`: `2ED41BA3ADEF8172DE80C805E6D45DE378E0E2EEEDE39CFF8FC391354EBD06AA`
  - `SiteCardGrid.vb`: `C3E69CD26E55934E08CF1A840A58EDDF48A5720C862957BE8A2917DF6E1BFBA9`
  - `SiteCardSummary.vb`: `EB1DEB79BB1C1501917F99391DDC1546F07A20505ADF67BC0A3852567F7691E9`
  - `Data/CRMSiteRecord.vb`: `C5A9168C57FD372CAEB175A50C90788B39038015994DB7187C3B1EA9A7192DE0`
  - `ContactCardsEditor.vb`: `8D7715E50D10B469589C0D196F85435345D2C46DFC1FE1C8D2DC1E31F80AA4FC`
- Toolchain: Visual Studio Community 2026 18.12.2 (`18.12.12430.235`), .NET SDK 11.0.101, MSBuild 18.12.4, `net10.0-windows`, root namespace `CRM`.
- All execution occurred in new disposable scratch projects under `C:\Users\Dev\AppData\Local\Temp\CRM221-R5-SiteCardGrid-Diagnostic-20261211-0425`.
- The earlier PoC and its evidence were not changed. No CRM Form1, application source/data, protected worktree, database, integration, package, merge or deployment was opened or modified.

Visual Studio's native Open dialog did not expose its transient child window reliably to the automation API. To keep projects independent without changing the matrix, each untouched project was temporarily mounted at the already verified recent-project path, run, then restored to its named canonical directory. The verified `CRMDesignerPoc.vbproj.user` Form subtype metadata generated during D1 was copied to D2-D4/F1 so Visual Studio would select the same Windows Forms Designer. This metadata contains only `SubType` declarations and does not change runtime or Designer source.

## Matrix

| Run | Control / timing | Required actions | Build result | Designer result | File/structure result |
|---|---|---|---|---|---|
| D1 | plain `DataGridView`; no build open | save, close, reopen, second save, close, then build | PASS: `1 succeeded, 0 failed, 0 up-to-date, 0 skipped` | PASS | Designer `EC4A98...179F`; resx `A122F3...3432`; 1/1/1/1 |
| D2 | real `SiteCardGrid`; no build open | save, close, reopen, second save, close, then build | PASS: `1 succeeded, 0 failed, 0 up-to-date, 0 skipped` | PASS WITH WARNING | Designer `5BF2EA...7CB3`; resx `A122F3...3432`; 1/1/1/1 |
| D3 | plain `DataGridView`; build open | save, Debug build open, close, reopen, second save, close | PASS: `1 succeeded, 0 failed, 0 up-to-date, 0 skipped` | PASS | Designer `EC4A98...179F`; resx `A122F3...3432`; 1/1/1/1 |
| D4 | real `SiteCardGrid`; build open | first save, Debug build open, close | PASS: `1 succeeded, 0 failed, 0 up-to-date, 0 skipped` | PASS; prior loader failure not reproduced | Designer `5BF2EA...7CB3`; resx `A122F3...3432`; 1/1/1/1 |
| F1 | real `SiteCardGrid`; clean project + fresh VS process | save, Debug build open, close | build artifact produced; summary displaced by Designer warning | PASS WITH WARNING; prior loader failure not reproduced | Designer `5BF2EA...7CB3`; resx `A122F3...3432`; 1/1/1/1 |

`1/1/1/1` means one construction, one `Name`, one `Controls.Add`, and one `Friend WithEvents` declaration for `dgvSites`. A build pass is reported separately from a Designer pass.

## Ordered evidence

- D1 completed two save/close cycles and a closed-Designer Debug build. The final DLL timestamp was `2026-12-11T12:53:46.904Z`.
- D2 first save: `2026-12-11T13:35:31.739Z`; second save: `2026-12-11T13:36:36.598Z`. Both hashes were unchanged. After the second close, the Windows Forms output reported `[05:36:37.206526] fail: Request failures: Properties/GetValue.` followed by a `Microsoft.DotNet.DesignTools.Client.DesignToolsServerException` object-reference diagnostic. It did not block close or change files. The required closed-Designer build then succeeded; DLL timestamp `2026-12-11T13:38:07.352Z`.
- D3 save before open-Designer build: `2026-12-11T13:40:30.103Z`; build output reported `1 succeeded, 0 failed, 0 up-to-date, 0 skipped` and 7.786 seconds. Close/reopen/second save completed at `2026-12-11T13:42:51.345Z`; hashes and counts were unchanged.
- D4 first save: `2026-12-11T13:45:04.447Z`; build output reported `1 succeeded, 0 failed, 0 up-to-date, 0 skipped` and 6.227 seconds. Close began `2026-12-11T13:46:08.643Z` and completed without loader or ProjectWatcher diagnostic. Post-close hashes and counts were unchanged.
- F1 used a clean copy and new Visual Studio process/window identities. Save: `2026-12-11T13:52:11.386Z`; the Debug DLL was produced at `2026-12-11T13:52:24.947Z`, 51,712 bytes. The Windows Forms output reported `[05:52:34.036788] fail: Request failures: Properties/GetValue.`; the visible continuation was the same `DesignToolsServerException` object-reference class seen in D2. Close began `2026-12-11T13:53:17.126Z` and completed without `DependentLoadComplete`, ProjectWatcher or `InvalidOperationException`. Files and counts were unchanged.

The `Properties/GetValue` message is a real retained warning, not the prior failure. The Visual Studio accessibility surface exposed its first line and exception class but not the complete stack. No stack content was invented.

## Assessment

- **Class/type resolution failure:** not supported as a sufficient trigger. D2 repeatedly loaded and persisted the unchanged real type.
- **ProjectWatcher/reload/dependency-count failure from an open-Designer build:** remains consistent with the earlier preserved failure, but was not reproduced by D3, D4 or F1 and is therefore not sufficient by itself.
- **Interaction:** the real type plus open-Designer build may contribute to a transient Designer service state, but the controlled evidence does not prove that interaction as a deterministic trigger.
- **Confidence:** high that D1-D4/F1 did not corrupt Designer/resx output and that the two named factors are not independently sufficient; moderate that the narrow `Properties/GetValue` warning is associated with the custom control's design-time property surface; low on the exact root cause of the earlier loader failure.

## Recommendation and stop

Use **save -> close the Form Designer -> build** as the temporary low-risk workflow for this scratch/diagnostic path, and do not implement a CRM source workaround from this evidence. If Rob/Priya separately authorize another diagnostic, collect a full Visual Studio ActivityLog/WinForms Designer trace from the *next naturally occurring first failure* before changing code; do not broaden into another matrix.

No production repair, Option B migration, real Form1 save, package, merge, deployment or promotion is authorized. CRM 22.0 remains daily-use. **STOP for Rob/Priya review.**
