# CRM folder visibility — December 20, 2026

**Visible in Windows Dev.** At 13:45:32 PST, Codex ran the [read-only diagnostic](https://github.com/DarkPiglet/DarkPiglet/blob/fe0b5adacf1e2922d319999321b11ff352da7682/DRACI/Handoff.md#L3-L11) as `desktop-uh85jc0\dev` in Windows session 1 (PowerShell 7.7.0, session name unset). This was the same Dev account and execution method as the [earlier failed lookup](https://github.com/DarkPiglet/DarkPiglet/blob/e2d062978d1245cb0243ab9e52310197a5cee6c1/DRACI/CRM-Old-Test-Releases-Followup-20261220.md). The earlier report gives no session ID, so session continuity is unverified.

`Get-Item -LiteralPath` confirmed all four directories without error. The drive root `Z:\` and nested folder `Z:\CRM\Old test releases\old Weekly log versions` were checked for directory visibility only. Both `Z:\CRM` and `Z:\CRM\Old test releases` were accessible and listed successfully with `Get-ChildItem -Directory -Force`. The earlier lowercase lookup failed. The reason remains unknown, and this result does not establish a capitalization issue.

### `Z:\CRM` — 17 immediate directories

```text
11-12-26_22.1_CRM
CRM Backup 20
CRM_Recovery
CRM-22.1-At-Work-Test-20261204-A
CRM-22.1-Daily-Staging-20261204-A
CRM-22.1-Daily-Staging-20261204-B
CRM-22.1-Daily-Staging-20261215
CRM-22.1-R5-AT-WORK-TEST-CANDIDATE-20261209-88543fc
CRM-22.1-TEST-CANDIDATE-win-x64-20261104-NOT-FOR-PRODUCTION
CRM-22.1-Workplace-Test-20261108
CRM-v10-test.20-october14-win-x64
CRM-v10-test.8-win-x64
CRM221-R5-Test-Zips
Data for CRM Update
Old test releases
Test22Portable-20261027-dd223e6
Weekly Logger - Standalone Test Build
```

### `Z:\CRM\Old test releases` — 27 immediate directories

```text
11-12-26_22.1_CRM
CRM-22.1-At-Work-Test-20261204-A
CRM-22.1-Daily-Staging-20261215
CRM-22.1-Manual-Acceptance-Test
CRM-22.1-R5-AT-WORK-TEST-CANDIDATE-20261209-88543fc
CRM-22.1-TEST-CANDIDATE-win-x64-20261104-NOT-FOR-PRODUCTION
CRM-22.1-Updated-Database-Test-20261201-B
CRM-22.1-Updated-Database-Test-20261202-C
CRM-22.1-Workplace-Test-20261108
CRM-Test22-Portable-ProductionData-win-x64-ac25089-FF4EC6C9-NOT-DEPLOYED
CRM-v10-test.11-win-x64
CRM-v10-test.13-win-x64
CRM-v10-test.14-win-x64
CRM-v10-test.15-win-x64
CRM-v10-test.17-win-x64
CRM-v10-test.18-win-x64
CRM-v10-test.19-win-x64
CRM-v10-test.20-october12-recovery-win-x64
CRM-v10-test.20-october14-win-x64
CRM-v10-test.20-october14-win-x64 - BackUp
CRM-v10-test.20-october7-win-x64
CRM-v10-test.20-october8-recovery-win-x64
CRM-v10-test.7
CRM-v10-test.9
CRM221
old Weekly log versions
Untitled Folder
```

**STOP for Rob and Priya.** No recursion, file inspection, hashing, database access, recovery tests or changes to the Windows environment or CRM. All seven branch holds remain (12, 16, 17, 18, 27, 29, 31). Neither gate advanced. Inventory requires separate authorization.
