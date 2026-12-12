# CRM 22.1 R5 — Site Information Designer transfer result

**Assignment:** `CRM221-R5-SITEINFO-DESIGNER-TRANSFER-20261212`
**Date:** December 12, 2026
**Classification:** **ISOLATED INTEGRATION COMPLETE; DESIGNER/BUILD PASS; FULL RUNTIME ACCEPTANCE BLOCKED; NOT PROMOTED.**

The uniquely current final saved manual prototype was identified by its common final save time and exact relevant hashes, snapshotted, and compared with the previously validated repaired candidate. Its accepted direct Form1-owned Site Information controls and `SiteInformationFieldController` behavior were transferred only into a verified non-Git isolated development candidate.

The bounded delta is exactly four changed and two added non-generated files: `Form1.vb`, `Form1.Designer.vb`, `ContactCardsEditor.vb`, `tests/CRM.Ui.Tests/ContactCardsEditorTests.cs`, new `SiteInformationFieldController.vb`, and new `tests/CRM.Ui.Tests/SiteInformationFieldControllerTests.cs`. No files were removed. The final manual three-column arrangement, `Address:` caption, blank redundant Site Information caption and Site Notes position were retained without importing unrelated Designer normalization. `txtCompanyQuickSearch.AutoSize = False` remains present.

All six dynamic contact inputs—Name, Title, Email, Office, Mobile and Notes—use `BorderStyle.FixedSingle`; the outer card frame and persistence behavior were not changed. Company/Site and Site/Contacts gaps are both 12 pixels, and the Contacts viewport gained 39 pixels versus the repaired baseline combination.

## Verification

- Final Debug application build: **PASS**, 0 warnings and 0 errors.
- Source/delta allowlist: **PASS**, exactly the six authorized files.
- Actual Visual Studio Form1 Designer: **PASS**. Form1 rendered without an error surface; two saves left the Designer/resource byte-identical; close was prompt-free; reopen rendered cleanly; the quick-search guard remained present.
- Focused fixture-independent UI checks: **PASS WITH RUNNER LIMIT**. In the completed bounded combined run, all 18 Site Information/controller/contact-card tests that reached assertions passed, including the six contact-field border and unchanged outer-frame check. A separate clean rerun later aborted before results because VSTest could not connect to testhost.
- Database-backed save/runtime checks: **BLOCKED / NOT RUN**. The harness requires the approved fictional schema-24 fixture of exactly 421,888 bytes and SHA-256 `0EFDF5FD7BEB5E445CE344D2A5460153E6F3EE0F956A723CC7E330D5837C43A7`. It was unavailable at the approved/documented locations. Nineteen cases stopped at fixture/precondition setup; no unknown or operational database was substituted.
- Six nullable-date and two dropdown Edit/Cancel/Save/Reload checks, populated/multiple-contact runtime visuals and runtime window resizing: **BLOCKED / NOT RUN** with the fictional fixture absent.
- Actual 100/125/150% DPI: **NOT RUN / DEFERRED**; no shared display setting was changed.

Full project evidence: [Site Information Designer transfer result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-12-crm221-r5-siteinfo-designer-transfer-result.md), project documentation commit `e3bd928a68fbf2891acc041fd725c103ed1c3128`.

No protected source/project worktree, operational/customer database, CRM 22.0 installation, integration, shared Visual Studio/Windows setting, branch source, release or deployment target changed. No source commit, source push, merge, package, promotion or deployment occurred.

**STOP for Rob/Priya review.** Full runtime acceptance remains unresolved. The smallest next decision is to restore/provide the exact approved fictional fixture for the remaining isolated runtime matrix or explicitly authorize a manual fictional-data acceptance. Source promotion is a separate later authorization.
