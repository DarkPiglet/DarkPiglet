# CRM 22.1 R5 controlled Form1 reconstruction — two-phase result

Date: 2026-12-11
Assignment: `CRM221-R5-FORM1-RECONSTRUCTION-TWO-PHASE-20261211`
Project repository/branch: `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`
Project documentation commit: `88e208d757e0721e43c392134b556d8948be2db3`
Disposition: **Phase 1 FAIL; Phase 2 FAIL; mandatory STOP for Rob/Priya review**

## Result

The two authorized alternatives ran in separate clean, non-Git copies of the protected recovered Form1 candidate.

- **Phase 1:** the host-free actual Visual Studio 2026 Designer surface loaded and visibly rendered, its one authorized save preserved the normalized Designer/resx byte-for-byte, the first close passed, and reopen rendered again. Closing the reopened Designer produced the unexpected `Save changes to the following items? Form1.vb*` prompt. The prompt was left untouched. Phase 1 stopped before custom-host integration.
- **Phase 2:** a fresh copy kept `dgvSites`, `siteInformationEditor`, and `contactCardsEditor` entirely outside Designer initialization while restoring each runtime construction, name, parent, and declaration exactly once in programmatic code; the surrounding ordinary controls remained Designer-managed. The actual Designer loaded/rendered, its one authorized save preserved all four relevant files byte-for-byte, the first close passed, and reopen rendered again. Closing the reopened Designer produced the same unexpected `Form1.vb*` save prompt. The prompt was left untouched and the mandatory Phase 2 STOP was applied.

No third approach, retry, prompt dismissal, repair, build, focused test, runtime, application/test source commit, database, integration, package, merge, release, or deployment followed.

## Preserved evidence

Phase 1 normalized hashes:

- `Form1.Designer.vb`: `A7F0A545B17FA79857DC3351EE0930FE21F045D5798EEA762B1F943E2ABD2C6F`
- `Form1.resx`: `AAC47397DB7FDE69661C63BA6F9944CE94FC12FD65F209FC40505E7B5946BF34`

Phase 2 hashes before/after the authorized save and at STOP:

- `Form1.Designer.vb`: `E9AD8D1440524A92996E1C87ABD7B91BEB40F46AB1734A3B07D1BEC0BC44D5BE`
- `Form1.resx`: `AAC47397DB7FDE69661C63BA6F9944CE94FC12FD65F209FC40505E7B5946BF34`
- `Form1.vb`: `754B8E9ED9BD4A1DC614DA0A86C3DE9248512280FE956FC1A1DA5D78F95F1519`
- `Form1.ProgrammaticHosts.vb`: `01CD2416C07021B6274A22639D683199D536878B1511F5299157B2D3283B0991`

The protected recovery retained all ten previously verified implicated hashes unchanged, including `Form1.Designer.vb` `187A8687...C96DF38`, `Form1.resx` `BF631B99...349ACF`, `Form1.vb` `214896AD...882DE1`, and `CRM.vbproj` `6F959E17...1B4EB`.

## Conclusion

Both authorized alternatives exhausted their defined first-failure gates. Phase 2 is not an accepted reconstruction because build and tests were correctly not run after its first critical failure.

**STOP for Rob/Priya review. A new explicit assignment is required for any further diagnosis, source implementation, build/test work, or alternative approach. CRM 22.0 remains daily-use.**
