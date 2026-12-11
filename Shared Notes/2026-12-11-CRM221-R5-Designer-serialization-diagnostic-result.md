# CRM 22.1 R5 Form1 Designer serialization A-C diagnostic result

Date: 2026-12-11
Assignment: `CRM221-R5-FORM1-SERIALIZATION-ABC-20261211`
Repository/branch: `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`
Disposition: **cause narrowed; B stopped at clean-copy Designer load gate; STOP for Rob/Priya review**

## Result

Test A's retained first-save evidence shows that Form1 removed construction for every project-defined control present, not only `dgvSites`, `siteInformationEditor`, and `contactCardsEditor`. The removed set also included both `CompleteBorderComboBox` instances, all seven `DataGridViewNullableCalendarColumn` instances, and `RecordedActivityChart`. Their declarations survived. Ordinary WinForms controls survived and were reserialized.

Read-only call-path inspection found no common repeating-card trigger:

- `SiteCardGrid` generates no cards in its constructor; it paints runtime rows.
- `ContactCardsEditor` creates repeating cards only when `RefreshCards()` has a non-null hidden/nonserialized runtime data source; the clean design-time baseline leaves it `Nothing`.
- `SiteInformationEditor` has no repeating-card generation.

Programmatic Site/Contact card generation is therefore not a supported sufficient cause. The failure is narrowed to the Form1 project-defined-control serialization/type-resolution boundary; the exact root cause remains unproven.

## B/C gate results

Three independent non-Git one-host copies were prepared from the verified host-free Phase-1 baseline. B1 (`siteInformationEditor`) stopped before any Designer save: fresh Visual Studio 2026 exposed `Form1.vb` only as a generic code item, offered no **View Designer** command, did not open a Designer with `Shift+F7`, and listed no Windows Forms Designer in **Open With**. The unchanged project has `UseWindowsForms=true` but no explicit `Form1.vb` `SubType=Form` metadata.

Per the first-failure/no-retry rule, no metadata repair, build, forced editor, save, or retry followed. B2 (`dgvSites`) and B3 (`contactCardsEditor`) were not opened because the common clean-copy Designer precondition had failed and repetition would not isolate a host. Test C was not run because B established no meaningful safe baseline and the repeating-card paths do not execute in the clean design-time context.

All prepared Designer/resx/Form1 hashes and all ten protected recovery hashes remained unchanged. The fresh Visual Studio solution/start windows opened for B1 closed safely without a prompt. The two pre-existing untouched `Save changes ... Form1.vb*` windows remain open.

No protected application/test source, database, live integration, package, merge, release, or deployment changed. Project documentation commit: `c3f3776f6779ba1741196e3fc6b4774ea322fdc4`.

## STOP

Conclusion: **cause narrowed, exact root unresolved**. No further experiment is proposed or authorized inside this assignment. CRM 22.0 remains daily-use. **STOP for Rob/Priya review.**
