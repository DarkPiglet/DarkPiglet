# CRM history inventory in `Z:\CRM`

December 20, 2026 · [Read-only assignment](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/DRACI/Handoff.md#L3-L13) · [Seven held refs and SHAs](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/DRACI/Handoff.md#L43-L49) · [Previous storage decision](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/DRACI/CRM-Seven-Branch-Recovery-Execution-20261220.md#L5-L17)

**Four held rows now have exact ZIP matches in the working collection.** Rows 16–18 and 27 match the recorded SHA-256 values. Row 12 still lacks original ZIP provenance. Rows 29 and 31 require original Git history. All seven holds remain. No recovery test ran and Gate B stayed closed.

## Seven-row findings

| Row | Inventory result | Minimum remaining verification |
|---|---|---|
| [12](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/DRACI/CRM-Branch-Blocked-Candidates-Verification-20261220.md#L52) | **Possible match.** Test.14 and test.15 ZIPs and plans are present. The [working snapshot hash](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff.md#L2614-L2618) belongs to the recovered database. Neither ZIP has an authenticated original digest. | Obtain a trusted original test.14 archive digest or custody record. Verify the working snapshot separately. |
| [16](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/DRACI/CRM-Branch-Blocked-Candidates-Verification-20261220.md#L58) | **Exact** October 7 schema-23 ZIP. Distinct from the base release. | Verify an independently held copy against this digest. |
| [17](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/DRACI/CRM-Branch-Blocked-Candidates-Verification-20261220.md#L59) | **Exact** October 8 recovery ZIP. The historical record lists 315 entries. | Verify its own independent copy and manifest. |
| [18](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/DRACI/CRM-Branch-Blocked-Candidates-Verification-20261220.md#L60) | **Exact** October 12 schema-24 recovery ZIP. The record lists 316 entries. | Verify its independent copy and restored schema. |
| [27](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/DRACI/CRM-Branch-Blocked-Candidates-Verification-20261220.md#L64-L83) | **Exact** `ac25089` portable ZIP. No matching extracted folder or separate Stage 7 release ZIP found here. The `dd223e6` package is a different build. | Verify independent custody and an isolated restore of the correct package and coherent offline database set. |
| [29](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff-history-002.md#L1275-L1281) | **Missing here.** No `CRM-Test22-ContactSave-Synthetic-win-x64.zip` or other 108,989,846-byte ZIP found. The [former Z copy was removed](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff.md#L5008-L5012). | Retain the [synthetic test evidence](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff-history-002.md#L1261-L1269). Verify original commit and tree recovery off-VM. |
| [31](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/DRACI/CRM-Branch-Retention-Reconciliation-20261220.md#L26-L27) | **No distinct matching package or test record identified.** Contact-save evidence and ordered replays can support the history only. | Verify [both original commits, trees and parent link](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/DRACI/CRM-Seven-Branch-Recovery-Gates-20261220.md#L29-L32) from independent storage. |

## ZIP identities

Paths are relative to the verified `Z:\CRM` root. Dates throughout are last modified in UTC. Exact means a full-file SHA-256 matched the linked historical record. Current-only hashes identify the files found today. ZIPs were hashed as whole files without reading individual members or extracting them.

| Row or role | Current relative path | Bytes | Modified | Evidence | SHA-256 |
|---|---|---:|---|---|---|
| 12 | `CRM-v10-test.14-win-x64.zip` | 58,242,966 | 2026-09-30 | Current only | `C782CB2074A9BBE9F3502FB7E3ACD514FD65F121BC3A2E480763DC7B42A3CEA2` |
| 12 context | `CRM-v10-test.15-win-x64.zip` | 58,249,021 | 2026-09-30 | Current only | `0BB040B2A298F654D48443E92F3CDB708F517866A091B821C543BAE0FE8F943B` |
| Base | `CRM-v10-test.20-win-x64.zip` | 57,217,032 | 2026-10-07 | [Exact](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff-history-002.md#L1673) | `1B9DD2C77DBE21E89D3F2F35674DF43ED230C82BB040A3E8CDE8279341EB00A7` |
| 16 | `CRM-v10-test.20-october7-win-x64.zip` | 57,231,754 | 2026-10-07 | [Exact](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff-history-002.md#L1611) | `FB6DBDDF900F3C90BF532E2D2DB9078DF51E49ED40C7C20C8EC61D6364030AC6` |
| 17 | `CRM-v10-test.20-october8-recovery-win-x64.zip` | 57,232,300 | 2026-10-09 | [Exact](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff-history-002.md#L1603) | `185F6395339B405CB11906C5E9626DA6A65F4450DC30CF617253ABA1BC2FC86B` |
| 18 | `CRM-v10-test.20-october12-recovery-win-x64.zip` | 57,264,414 | 2026-10-13 | [Exact](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff-history-002.md#L1598) | `DC92F57936BC5B86BFA2508D0FD64EA8775D0FB0F39685092C2788BD97109ECE` |
| Rollback | `CRM-v10-test.20-october14-win-x64.zip` | 57,270,619 | 2026-10-14 | [Exact](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff.md#L5046) | `73A705321CFA2858B52ABBD0409581361ADD0542EBF45393E2B6754DDE676CA0` |
| 27 | `CRM-Test22-Portable-ProductionData-win-x64-ac25089-FF4EC6C9-NOT-DEPLOYED.zip` | 56,925,531 | 2026-10-26 | [Exact](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff.md#L4990) | `37C63631111AD32E1B40CB90E247E25A29CB13971FB970E97C9E13E4CE3CECCE` |
| Later build | `Test22Portable-20261027-dd223e6\CRM-Test22-Portable-win-x64-dd223e6-NOT-DEPLOYED.zip` | 56,489,490 | 2026-10-27 | [Exact](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff-history-002.md#L125) | `4D2ADEA775DEB155A85A104A37013C78FF183C4173AF6216DACB50D39476E784` |

**Former locations.** The [test.14 and .15 records](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff-history-002.md#L1629-L1641), [October records](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/DRACI/CRM-Branch-Blocked-Candidates-Verification-20261220.md#L54-L62), [rollback record](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff.md#L5046) and [portable listing](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff.md#L4178) place those same filenames directly under `Z:\`. The October local source folders remain mapped in the prior report. The [later build](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff.md#L4840) originated under `C:\Users\Dev\source\repos\Weekly-Logger-Search-Application\artifacts\Test22Portable-20261027-dd223e6`. Row 29’s original path was `artifacts\test22-contact-save-20261021\CRM-Test22-ContactSave-Synthetic-win-x64.zip` in its build checkout. All filesystem inventory work stayed inside the collection.

## Related plans, manifest and spreadsheets

| Current relative path | Bytes | Modified | Evidence |
|---|---:|---|---|
| `CRM Manual Acceptance Test Plan test.14.docx` | 39,363 | 2026-09-30 | Name only |
| `CRM Manual Acceptance Test Plan test.15.docx` | 38,206 | 2026-09-30 | Name only |
| `CRM Manual Acceptance Test Plan test.20.pdf` | 9,118 | 2026-10-07 | [Exact](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff-history-002.md#L1624) |
| `CRM Test 22 Manual Acceptance Test Plan.docx` | 74,720 | 2026-10-16 | [Exact](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff-history-001.md#L143) |
| `CRM_Test22_Production_Manual_Acceptance_Matched_Formatting.docx` | 221,709 | 2026-10-26 | [Exact](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff.md#L4974) |
| `CRM_correction_manifest.json` | 58,389 | 2026-10-21 | [Exact](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff.md#L4818) |
| `Recycle Contact Log (6).xlsx` | 163,809 | 2026-09-24 | Metadata |
| `Data for CRM Update\DeltaTrak_All_Products_With_Images.xlsx` | 16,560,960 | 2026-09-19 | Metadata |
| `Data for CRM Update\Recycle Contact Log (6).xlsx` | 250,987 | 2026-09-18 | Metadata |
| `Data for CRM Update\Recylce Agreement table.xlsx` | 38,039 | 2026-09-18 | Metadata |

The plans and correction manifest in this table were recorded under `Z:\` with the same names. The October 16 plan predates the October 21 contact-save package. The three [original input workbooks](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff.md#L5046) under `Z:\Data for CRM Update` total 16,849,986 bytes here, matching the recorded aggregate. The root contact log is a different length. No workbook contents were examined for those records.

## Extracted folders

| Current relative folder | Counted files | Counted bytes | Modified |
|---|---:|---:|---|
| `CRM Backup 20\CRM-v10-test.20-october14-win-x64` | 315 | 138,025,005 | 2026-10-14 |
| `CRM-v10-test.20-october14-win-x64` | 315 | 138,025,005 | 2026-10-14 |
| `CRM-v10-test.8-win-x64\CRM-v10-test.8` | 338 | 142,435,197 | 2026-09-17 |
| `Test22Portable-20261027-dd223e6\CRM-Test22-Portable-win-x64-dd223e6-NOT-DEPLOYED` | 291 | 137,996,975 | 2026-10-27 |
| `Weekly Logger - Standalone Test Build` | 5,792 | 4,906,245,525 | 2026-09-15 |

These are filtered logical totals, excluding database and sidecar names and Office lock files. The [two October 14 trees](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff.md#L5046-L5052) formerly had the same relative names under `Z:\`. Their counted totals agree, but one was the protected rollback source and the other an older extraction. Treat them separately. `CRM_Recovery` was present (2026-10-20). Its protected contents were excluded.

The first folder count excluded `Microsoft.Data.Sqlite.dll` by name. Counting the application library corrected the totals. The later build now matches all 291 paths and lengths in its adjacent `verification-inventory.csv`. Its `PACKAGE-IDENTITY.txt` matches the CSV digest and its blank order form matches the [published template hash](https://github.com/DarkPiglet/DarkPiglet/blob/7fc2a3600a0b410993651698c65d088877d91227/Shared%20Notes/Handoff-history-002.md#L129). In `Test22Portable-20261027-dd223e6`, `verification-inventory.csv` (32,078 bytes) and `verification-summary.txt` (2,521 bytes) match the published hash fragments only. The identity file is 1,421 bytes. All three are dated 2026-10-27. Full folder content equality was not tested. The October 27 package cannot stand in for the October 25 build.

<details>
<summary>Earlier CRM and Weekly Logger inventory · bytes and UTC dates</summary>

These are metadata matches only. The search covered 46 ZIP names in the collection. Later 22.1 staging and test sets fall outside the seven-row scope.

Root CRM names follow `CRM-v10-test.N-win-x64.zip` and `CRM Manual Acceptance Test Plan test.N.docx` (PDF for 17). A dash means no corresponding file was found. Tests 14, 15 and 20 are above.

| N | ZIP | Plan |
|---|---:|---:|
| 7 | 58,281,184 · 2026-09-16 | — |
| 8 | 58,273,642 · 2026-09-16 | 44,522 · 2026-09-16 |
| 9 | 58,291,858 · 2026-09-17 | 43,066 · 2026-09-17 |
| 10 | 58,281,177 · 2026-09-17 | 40,929 · 2026-09-17 |
| 11 | 56,633,701 · 2026-09-18 | 41,913 · 2026-09-18 |
| 12 | 56,630,666 · 2026-09-19 | 40,108 · 2026-09-19 |
| 13 | 58,374,682 · 2026-09-28 | 166,657 · 2026-09-28 |
| 16 | 56,172,073 · 2026-10-01 | 43,601 · 2026-10-01 |
| 17 | 57,568,315 · 2026-10-02 | 139,146 · 2026-10-02 |
| 18 | 57,654,915 · 2026-10-04 | — |
| 19 | 57,571,757 · 2026-10-06 | — |

Root `CRM Manual Acceptance Test Plan.docx` is 47,874 bytes · 2026-09-18. The same filename under `CRM-v10-test.8-win-x64\CRM-v10-test.8` is 44,522 bytes · 2026-09-16. Root `Weekly Logger Manual Test Plan.docx` is 44,330 bytes · 2026-09-15.

Under `Weekly Logger - Standalone Test Build\` (formerly directly under `Z:\`), ZIPs follow `WeeklyLogger-v10-test.N.zip` with these sizes and dates.

- 3 · 8,596,094 · 2026-09-10
- 4 · 44,039,930 · 2026-09-11
- 5 · 58,744,295 · 2026-09-14
- 6 · 58,783,932 · 2026-09-15

| Relative build folder | Filtered bytes · date | Weekly Logger Manual Test Plan.docx |
|---|---:|---:|
| `2026-08-31-v8` | 1,061,352,439 · 2026-09-03 | 41,658 · 2026-08-31 |
| `2026-09-01-v9` | 1,038,648,390 · 2026-09-01 | 41,658 · 2026-08-31 |
| `2026-09-03-v10` | 1,038,662,596 · 2026-09-03 | 41,658 · 2026-08-31 |
| `2026-09-03-v10-fixed` | 1,043,557,258 · 2026-09-03 | 41,658 · 2026-08-31 |
| `2026-09-03-v10-no-map` | 144,199,389 · 2026-09-03 | 41,658 · 2026-08-31 |
| `WeeklyLogger-v10-test.1` | 24,624,952 · 2026-09-04 | 42,939 · 2026-09-04 |
| `WeeklyLogger-v10-test.4` | 96,541,007 · 2026-09-15 | 44,330 · 2026-09-15 |
| `WeeklyLogger-v10-test.5` | 144,227,888 · 2026-09-15 | — |
| `WeeklyLogger-v10-test.6` | 144,267,355 · 2026-09-15 | 44,330 · 2026-09-15 |

For tests 5 and 6 the payload repeats the folder name one level down. Test 4 also contains `Weekly Logger Manual Test Plan.md` (9,880 · 2026-09-11) and test 5 contains `Weekly Logger Manual Acceptance Test Plan.md` (11,272 · 2026-09-14).

The payloads above and the test.8 payload contain `Blank Order Form.xlsx` (44,204) and `Call test list.xlsx` (38,380). All except v8 also contain `GOGREEN Recycle Call List.xlsx` (103,309). Dates are 2026-08-25. Both October 14 payloads have the same-sized blank template dated 2026-08-25. The later Test 22 blank template is 44,204 bytes · 2026-10-27.

</details>

**STOP for Rob and Priya.** This working collection does not establish independent storage or restore readiness. Any restore requires separate scoped instructions. No database, WAL or SHM was inspected. No collection item or CRM ref was changed.
