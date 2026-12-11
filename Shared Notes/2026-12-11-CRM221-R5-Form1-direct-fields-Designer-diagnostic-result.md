# CRM 22.1 R5 Form1 direct-fields Designer diagnostic result

**Assignment:** `CRM221-R5-FORM1-DIRECT-FIELDS-DESIGNER-20261211`

**Repository / branch:** `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`

**Disposition:** Phase A1 PASS; Phase A2 FAIL; Phase A3 FAIL; Phase B NOT RUN. STOP for Rob/Priya review.

## Result

Read-only comparison established a narrowly testable explanation for the prior fresh-copy Designer-entry blocker: `CRM.vbproj` lacked explicit `Form1.vb` `SubType=Form` metadata while a working designable form had it. In one fresh non-Git copy of the intact recovered candidate, the only intentional edit added that subtype. Visual Studio 2026 then nested `Form1.Designer.vb` and `Form1.resx` under `Form1.vb` and opened the graphical Designer. Missing subtype is therefore established as the **entry-classification cause**.

The intact-baseline gate still failed. When the one authorized Designer opening completed, the document immediately became `Form1.vb [Design]*`; Undo identified `Change txtCompanyQuickSearch.Size`. The rendered/accessibility surface omitted `dgvSites As SiteCardGrid`, `siteInformationEditor As SiteInformationEditor`, and `contactCardsEditor As ContactCardsEditor`, even though the unchanged generated source constructs, names, parents, and declares all three. No loaded Form1 was saved.

The source, generated Designer, and resource hashes remained unchanged before/after the opening:

| File | SHA-256 |
|---|---|
| `Form1.vb` | `214896AD7016CCB37DCECC712A57BEA6BCB3304EFC0BAC24E66E280EDD882DE1` |
| `Form1.Designer.vb` | `187A8687FEAFED678FFBADA9143D79E22A86D3632EC867B8203C17928C96DF38` |
| `Form1.resx` | `BF631B9902A3DF8D7710710591B4791BAFEAFF91D0BAA041C5999B88AC349ACF` |

`CRM.vbproj` changed only for the subtype, from `6F959E171DAB411F1DEA2AB091AADB721A746317EF1C162134350225BD81B4EB` to `AEA4E1AA4E1AAD10B57335F034B04C53CA70E58B3B979C1D973AF72055B078CE`.

The project handoff and full result were published in documentation-only commit `200d4b395aacd1ddabac1266713d45955af7a89e`. Phase B was prohibited and not run: no diagnostic controls, Designer save, build, repair, retry, runtime, eight-field migration, alternative panel, protected source/data change, integration, package, merge or deployment occurred.

The two older retained-prompt Visual Studio windows were untouched. The new disposable instance remains open at its unsaved dirty Designer surface because closing it could create or destroy unresolved in-memory state. The exact cause of project-defined-control omission and dirty-on-open remains unresolved. The out-of-process Designer's documented/recorded `LicenseManager.UsageMode` limitation and Form1's two pre-`InitializeComponent()` preflight calls remain a supported concern, not proven causation.

**STOP:** direct-on-Form1 fields are not safe to test on the current Form1 baseline. No Phase 3/eight-field implementation or reserved separate-panel pivot is authorized. CRM 22.0 remains daily-use; CRM 22.1 remains unapproved for release.
