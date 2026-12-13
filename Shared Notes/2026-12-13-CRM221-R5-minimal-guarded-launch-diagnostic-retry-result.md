# CRM 22.1 R5 — Minimal guarded launcher diagnostic retry result

## READY FOR HANDS-ON TESTING — EXACT LOCAL EXTRACTION AND PRIVATE PROFILE ONLY

Assignment `CRM221-R5-MINIMAL-GUARDED-LAUNCH-RETRY-20261213` completed. The failed helper had no redundant preflight; it contained only the required packaged-launcher call, so no safety guard was removed. A new private consumed-once helper added restricted stage/stdout/stderr/exit evidence outside `Run`. All path/hash/sidecar/reparse/lock, contained-route, environment-sanitization, and disabled-integration controls remained.

The single authorized retry passed:

- helper/packaged PowerShell launcher returned 0 with empty stderr;
- reported PID verified as CRM and a responsive main window appeared;
- approved working DB had WAL/SHM while running; source snapshot had no sidecar;
- normal main-window close was accepted and bounded process exit observed;
- no forced termination and no CRM/GoGreen process remained;
- source/working hashes remained approved and both were sidecar-free after close;
- one contained backup matched the working DB exactly;
- settings/output routes remained contained, Graph disabled, carrier accounts blank, carrier URLs loopback, and mail identities reserved.

The raw outer observer reported `OUTCOME=FAIL` only after normal close because its process object's numeric `ExitCode` property was blank and the observer treated blank as nonzero. That false negative is preserved. CRM's numeric exit code is unavailable; launcher exit 0, directly observed responsive startup/accepted close/bounded exit, no force, final process state, DB preservation, and contained outputs support the application PASS. No second launch occurred.

[Full sanitized project result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-13-crm221-r5-minimal-guarded-launch-diagnostic-retry-result.md). Project documentation commit: `0fae74e56285b884199f9503aa9a2b965644fba0`.

A private dated READY status and tested-invocation-equivalent helper record the exact paths/hashes. The immutable ZIP/README retain their historical blocked-at-packaging status. VM-01–VM-06 remain **NOT RUN** by Codex; VM-01 startup/close/reopen must precede any saved DB change because the helper is pinned to the approved working hash. Designer/actual DPI remain manual/deferred; 19 exact-fictional-fixture-dependent tests remain blocked. No record, source/schema, ZIP/extraction, historical data, CRM 22.0, persistent policy, live integration, or deployment changed. **STOP for Rob/Priya review.**
