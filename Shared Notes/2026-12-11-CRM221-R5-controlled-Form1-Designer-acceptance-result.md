# CRM 22.1 R5 controlled Form1 Designer acceptance result

Date: 2026-12-11
Assignment: `CRM221-R5-FORM1-DESIGNER-ACCEPTANCE-20261211`
Repository: `DarkPiglet/Weekly-Logger-Search-Application`
Branch: `crm-22.1-r5-manual-layout-fixes`
Outcome: **FAIL at the first save; mandatory stop applied**

## Scope and containment

The authorized work was one isolated, disposable, actual Visual Studio Designer save/close/reopen acceptance attempt against the recovered Form1 candidate. The protected recovered candidate was not opened in Visual Studio. Its exact dirty state and the hashes of directly implicated files were recorded before the attempt and verified unchanged afterward.

The disposable copy was created under:

`C:\Users\Dev\AppData\Local\Temp\CRM221-R5-Form1-Designer-Acceptance-20261211-0800`

Before and after evidence was retained under:

`C:\Users\Dev\AppData\Local\Temp\CRM221-R5-Form1-Designer-Acceptance-20261211-0800-evidence`

The copied worktree pointer file was removed before Visual Studio opened, so the disposable project could not write Git metadata for the protected candidate.

No Option B implementation, reconstruction, application source repair, broad diagnostic matrix, database access, integration access, package change, merge, or deployment was performed.

## Reused pre-attempt evidence

The recovered candidate already had the eight target fields in the Designer-managed `SiteInformationEditor` child:

- dates: `dtpLastFollowUp`, `dtpLastPickup`, `dtpLastBoxOrder`, `dtpLastReturn`, `dtpLastShippingLabel`, and `dtpPostersSent`;
- combos: `cmbReceiving` and `cmbPreferredCarrier`;
- corresponding Designer-managed labels: `_lastFollowUpLabel`, `_lastPickupLabel`, `_lastBoxOrderLabel`, `_lastReturnLabel`, `_lastShippingLabelLabel`, `_postersSentLabel`, `_receivingLabel`, and `_preferredCarrierLabel`.

Dynamic `SiteCardGrid` rows and contact cards remained programmatic. Before the attempt, each of the three custom Form1 hosts had exactly one construction, one `Name` assignment, one parent link, and one declaration:

- `dgvSites`
- `siteInformationEditor`
- `contactCardsEditor`

The protected candidate's recorded pre-attempt SHA-256 hashes were:

| File | SHA-256 |
| --- | --- |
| `Form1.Designer.vb` | `187A8687FEAFED678FFBADA9143D79E22A86D3632EC867B8203C17928C96DF38` |
| `Form1.resx` | `BF631B9902A3DF8D7710710591B4791BAFEAFF91D0BAA041C5999B88AC349ACF` |
| `Form1.vb` | `214896AD7016CCB37DCECC712A57BEA6BCB3304EFC0BAC24E66E280EDD882DE1` |
| `SiteInformationEditor.Designer.vb` | `F2682AEFCA02E0A928DEE2E3E290635A5F18410C541CCE26470E2B7ACA80C73B` |
| `SiteInformationEditor.resx` | `E0DE6E2F4BA5C3BA9C9DD075704E06ABF27DE3978E00D03AF4B81828FA5A362F` |
| `SiteInformationEditor.vb` | `54E240BF9025215FA868D482D85C74A74510B389362FEB61133D9ECBD4BE734E` |
| `SiteInformationControls.vb` | `AFA329F8B03E55B596FAF180C4AF2232338501B14A940CF4458BA13BD5F80FA1` |
| `SiteCardGrid.vb` | `C3E69CD26E55934E08CF1A840A58EDDF48A5720C862957BE8A2917DF6E1BFBA9` |
| `ContactCardsEditor.vb` | `E52F49B08581A76F5127DD4184C897CF91C9A38444F102F698C17C34BF37DEA4` |
| `CRM.vbproj` | `6F959E171DAB411F1DEA2AB091AADB721A746317EF1C162134350225BD81B4EB` |

## Actual Designer attempt

Visual Studio opened the disposable `CRM.sln`. `Form1.vb` was selected and Shift+F7 opened the actual Windows Forms Designer. The recovered form rendered without a load-error banner. The Designer tab was already dirty on load.

Exactly one authorized `Ctrl+S` was performed. Visual Studio reported `Item(s) Saved`; the tab remained dirty, and Undo exposed `Change txtCompanyQuickSearch.Size`.

The required immediate hash and diff gate found destructive output, so the attempt stopped at once. The authorized close/reopen step was not run, and there was no second save, repair, build, or test.

## First-save failure evidence

The disposable save changed only these directly implicated files:

- `Form1.Designer.vb`: SHA-256 changed to `A7F0A545B17FA79857DC3351EE0930FE21F045D5798EEA762B1F943E2ABD2C6F`; 134 insertions and 271 deletions; line count changed from 1,367 to 1,230.
- `Form1.resx`: SHA-256 changed to `AAC47397DB7FDE69661C63BA6F9944CE94FC12FD65F209FC40505E7B5946BF34`; 3 insertions and 18 deletions; line count changed from 177 to 162.

The save also introduced 16 trailing-whitespace lines. All other directly implicated files remained byte-identical.

For each of `dgvSites`, `siteInformationEditor`, and `contactCardsEditor`, the post-save structural counts were:

- construction: 0
- `Name` assignment: 0
- parent link: 0
- declaration: 1

The filtered diff confirmed removal of construction, properties, `Name`, parent linkage, and initialization for all three custom hosts. This is destructive Designer output and fails the acceptance gate even though the form initially rendered and no modal exception or Designer error banner appeared.

## Classification and protected-state verification

| Gate | Result |
| --- | --- |
| Actual Form1 Designer load | PASS |
| First Designer save | **FAIL** |
| Designer close/reopen | NOT RUN — prohibited after first failure |
| Downstream build/tests | NOT RUN — prohibited after first failure |
| Protected candidate unchanged | PASS |

After the disposable failure, the protected candidate's Git status and every recorded SHA-256 hash above matched the pre-attempt evidence exactly.

## Decision and stop

The only recommended next decision is **Decision B: controlled reconstruction**, subject to separate explicit authorization and a new acceptance gate. This failure proves that the current recovered Form1 candidate is not safe to accept through an actual Designer save. It does **not** prove that controlled reconstruction will work.

No reconstruction or other next phase is authorized by this result. Stop for Rob/Priya review.
