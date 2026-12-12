CAUSE ESTABLISHED

# CRM 22.1 R5 Form1 Designer first-load trace result — 2026-12-11

## Answer

Assignment `CRM221-R5-FORM1-FIRST-LOAD-TRACE-20261211` completed the one authorized first load on `DarkPiglet/Weekly-Logger-Search-Application` branch `crm-22.1-r5-manual-layout-fixes`. The earliest directly evidenced failure for a project-defined control was:

```text
[17:48:40.375676] info: [CRM]: TypeResolution: type = CRM.SiteInformationEditor not found, TimeTaken = 0 ms.
```

The same trace reported `not found` for `CRM.DataGridViewNullableCalendarColumn` at `17:48:40.385687`, `CRM.ContactCardsEditor` at `17:48:40.505743`, `CRM.RecordedActivityChart` and `CRM.SiteCardGrid` at `17:48:40.508740`, and `CRM.CompleteBorderComboBox` at `17:48:43.698265`. Ordinary Windows Forms controls resolved and appeared in Document Outline while these project-defined types and their hosts were absent. The requested failure stage is therefore established as **type resolution**, before construction completion, Designer-container registration, naming/parenting, or surface representation could be evidenced for those types.

The trace does not establish the lower-level assembly/load-context reason. Its earlier `CRM.Data.CRMSiteRecord not found` line at `17:48:40.094621` is a project data-type failure, but no evidence ties that lookup itself to the later control omissions. No exception, warning, `fail` marker, stack trace, or Designer error banner appeared.

## Attempt and evidence

- Protected recovered candidate `4047011e712071ef3c7a38a302df42c568767bf6` was checked read-only and copied once to a new disposable non-Git directory.
- The only intentional disposable metadata change was the validated `Form1.vb` `SubType=Form` entry.
- Logging changed from prior `Warnings` to `Verbose` before Form1 opened and was safely restored to `Warnings` after capture.
- Form1 opened in the graphical Designer exactly once at `2026-12-12T01:47:27.888Z`; `VSDesignerLoader` was created at `17:47:28.458586`.
- Same-day verified toolchain: Visual Studio Community 2026 18.12.2 (`18.12.12430.235`), .NET SDK 11.0.101, MSBuild 18.12.4, target `net10.0-windows`.
- The UI boundary did not expose an unambiguous `DesignToolsServer.exe` process identity. No debugger was needed or attached.

| Stage | Status | Evidence |
|---|---|---|
| Type/assembly resolution | **OBSERVED — FAIL** | Named project-defined types reported `not found` |
| Constructor invocation/completion | **NOT OBSERVED** | No constructor event after failed resolution |
| Component-container registration | **NOT OBSERVED** | No registration event; types absent from Document Outline |
| Naming/parent addition | **NOT OBSERVED** | `dgvSites`, `siteInformationEditor`, and `contactCardsEditor` absent |
| Surface representation | **OBSERVED — ABSENT** | Ordinary controls rendered; project-defined types did not |

The completed load became `Form1.vb [Design]*`. The read-only Undo dropdown showed one `Dummy Item`; it was not invoked. This dirty state is not connected by the trace to the resolution failure and remains distinct from destructive save.

## Integrity and disposition

Final hashes of disposable `Form1.vb`, `Form1.Designer.vb`, and `Form1.resx` matched the protected candidate exactly: `214896AD...82DE1`, `187A8687...DF38`, and `BF631B99...9ACF`. Protected `CRM.vbproj` remained `6F959E17...B4EB`; disposable metadata was `D56D7440...194B`, reflecting only the permitted subtype. Visual Studio-generated disposable `.vs`, `obj`, and `.user` state was not published.

No save, Undo, edit, explicit build/clean, retry, second load, runtime, database, external integration, CRN change, repair, merge, package, release, or deployment occurred. The isolated dirty Designer remains open without a save/discard prompt because it was not closed. The five preserved Visual Studio windows remain present and untouched.

Project documentation was published in `DarkPiglet/Weekly-Logger-Search-Application` commit `19f2251f0535b2f15f872b7151e5532c34102355`.

## STOP

The WHY question is answered at the authorized stage: the Form1 design host reports the project-defined control types as unresolved, so they do not progress to evidenced construction/registration/parenting and are absent from the Designer model. Why the design host cannot resolve those types remains unestablished and is not authorized for follow-up here. CRM 22.0 remains daily use; CRM 22.1 remains unapproved. **STOP for Rob/Priya review.**
