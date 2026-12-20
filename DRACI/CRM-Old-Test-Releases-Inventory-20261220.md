# Old test releases — targeted CRM inventory, December 20, 2026

**Two different Test 14 ZIPs now share one filename. Neither is authenticated as the original.** Windows Dev completed the [authorized recursive inventory](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/DRACI/Handoff.md#L3-L13) only under `Z:\CRM\Old test releases`. All paths below are relative to that folder unless absolute. Comparison used the [prior inventory](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/DRACI/CRM-History-Inventory-20261220.md#L7-L35) without rescanning `Z:\CRM`.

## Row 12 — distinct Test 14 files

| Path | Bytes | Modified UTC | SHA-256 measured here |
|---|---:|---|---|
| `CRM-v10-test.14-win-x64.zip` | 58,241,572 | 2026-09-29 12:35:39 | `768DD17A667A73E7A8CC48859407218BABFA60BF9D39F239C90164750C9EC833` |
| `CRM Manual Acceptance Test Plan test.14.docx` | 39,392 | 2026-09-29 12:33:55 | `838D5F1D08D6E538BBA2F720F26DEAF6643D9FCF75E472453E689AA81A4E3384` |
| `CRM-v10-test.14-win-x64\CRM.exe` | 156,160 | 2026-09-29 12:32:54 | `67198F3DC11691CA1FAE88BBB85E85DCC7F83EEB431DE380C8F3C1DC9BD5FE71` |
| `CRM-v10-test.14-win-x64\CRM.dll` | 338,432 | 2026-09-29 12:32:54 | `D6624DC17869B58EBD4ACC213966F29A2AD6EDDE8B28F30FC7FDCDBA676D9E9D` |

The ZIP is 1,394 bytes smaller and the plan 29 bytes larger than their [September 30 counterparts](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/DRACI/CRM-History-Inventory-20261220.md#L25-L42) directly under `Z:\CRM`. The existing EXE and DLL both report `10.0.0-test.14+01ffe15b7844da49b9e65a81a908278f47b58851`. Both lengths and CRC-32 values match their entries in this 335-entry ZIP. That supports an application match only. The [rebuild record](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/Shared%20Notes/Handoff-history-002.md#L1629-L1641) names the original ZIP and revised plan but supplies no archive digest. No Test 14 checksum manifest surfaced here.

**Minimum next verification.** Compare both ZIPs against a trusted original digest or a custody record identifying the release used. Dates alone cannot select it. Verify the [working database snapshot](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/Shared%20Notes/Handoff.md#L2614-L2618) separately. Its digest cannot authenticate either archive.

## Rows 29 and 31 — no new direct evidence

- **29.** No `CRM-Test22-ContactSave-Synthetic-win-x64.zip`, other 108,989,846-byte ZIP or matching extracted label surfaced. The [synthetic package record](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/Shared%20Notes/Handoff-history-002.md#L1275-L1281) distinguishes build source `52d7f15` from branch tip `5d25089`. Preserve and verify the original tip, tree and ancestry independently off-VM.
- **31.** No distinct focused release or test record was identifiable. All 15 TRX files were under tests 7, 9, 11 or 13. The [focused work](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/Shared%20Notes/Handoff-history-002.md#L1348-L1355) did not produce a package. Independently preserve and verify both [original commits and trees](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/DRACI/CRM-Seven-Branch-Recovery-Gates-20261220.md#L29-L32) and the parent link from `149b4a7` to `d502271`. Both rows require isolated Git recovery verification. A ZIP cannot establish it.

## Duplicate and unmatched evidence

Of 27 ZIPs, Test 14 differed, six matched prior SHA-256 values and 20 matched only by filename and size. The latter comprise CRM tests 7, 11, 13 and 16–19, four ZIPs under `old Weekly log versions` and nine 22.1 packages. None establishes contact-save provenance.

- **Six exact duplicates.** The [October 7, 8, 12 and 14 ZIPs and row 27 portable ZIP](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/DRACI/CRM-History-Inventory-20261220.md#L28-L32) match their historical digests under the same filenames here. `CRM-v10-test.15-win-x64.zip` matches the [prior measurement](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/DRACI/CRM-History-Inventory-20261220.md#L26) only.
- **New extracted evidence for row 27.** Under `CRM-Test22-Portable-ProductionData-win-x64-ac25089-FF4EC6C9-NOT-DEPLOYED\`, `CRM.exe` and `CRM.dll` match the [release hashes](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/Shared%20Notes/Handoff.md#L5155). `PACKAGE-IDENTITY.txt` and `CRM Test22 Production Manual Acceptance Plan.md` match the [portable record](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/Shared%20Notes/Handoff.md#L4990). This confirms four files only. The separate root file [`CRM_Test22_Production_Manual_Acceptance_Matched_Formatting.docx`](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/Shared%20Notes/Handoff.md#L4974) also matches by SHA-256.
- **Other plans.** `CRM Manual Acceptance Test Plan test.20.pdf` differs from the [prior PDF](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/DRACI/CRM-History-Inventory-20261220.md#L41-L46) (16,839 versus 9,118 bytes). `Test21_Manual_Acceptance_Plan.docx` (26,634 bytes) has no matching name in the prior listing. Neither identifies a focused branch by filename.

**Extracted applications.** The scan found 23 `CRM.exe` paths and three Weekly Logger executables. The [directory listing](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/DRACI/CRM-Folder-Visibility-20261220.md#L29-L59) preserves the top-level labels. The two October 14 folders (`CRM-v10-test.20-october14-win-x64` and its ` - BackUp` sibling) have identical EXE and DLL hashes despite both binaries reporting `10.0.0-test.17`. Folder labels alone cannot establish build identity. No full-tree or database equivalence is claimed.

**STOP for Rob and Priya.** [Independent storage and custody](https://github.com/DarkPiglet/DarkPiglet/blob/400a423036691bd8fbd19013bcdbf43a88d06ae5/DRACI/CRM-Seven-Branch-Recovery-Execution-20261220.md#L5-L13) remain unverified. All seven holds remain (12, 16, 17, 18, 27, 29, 31). No Gate A pass or Gate B deletion. No ZIP extraction, database or sidecar access, CRM execution, restore, file changes in the collection or CRM ref changes.
