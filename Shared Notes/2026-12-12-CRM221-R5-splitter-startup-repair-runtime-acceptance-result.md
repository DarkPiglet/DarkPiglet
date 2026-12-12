# CRM 22.1 R5 splitter-startup repair and runtime acceptance — sanitized result

**Assignment:** `CRM221-R5-SPLITTER-STARTUP-RUNTIME-ACCEPTANCE-20261212`  
**Date:** December 12, 2026  
**Classification:** **ISOLATED STARTUP REPAIR PASS; REMAINING UI MATRIX BLOCKED; STOP**

The confirmed startup failure was the History-tab `splHistorySummary`, not the main splitter. Its serialized 176-pixel width could not satisfy 150/200 panel minimums and a 350-pixel distance when `EndInit` applied the second-panel constraint. In a new verified non-Git copy, the bounded repair removed those three invalid initialization-time assignments and applies the same limits/position only after usable width exists. The exact isolated source delta is `Form1.vb`, `Form1.Designer.vb`, and one focused regression test; the original integrated candidate remained unchanged.

Debug build passed with 0 errors (two offline NuGet vulnerability-feed warnings). Final focused run: **19 passed, 0 failed, 0 skipped**—the prior 18 fixture-independent tests plus the new constructor/layout regression. One fully isolated CRM launch constructed and loaded normally with no splitter exception or startup modal. The expected UI surfaces were present, all eight Site Information controls were initially read-only, and the running process held only the isolated schema-25 working database.

Protected source and snapshots retained `F787B3...EC20`; `Z:` remained sidecar-free. The working database remained byte-identical at `3C74FBB...1CB92`, schema 25 and integrity `ok`, with no foreign-key output. No order or Graph-report output was created. One normal 3,084,288-byte startup backup was retained inside the isolated backup folder; nothing escaped isolation.

The remaining real-data edit/contact/resize matrix is **BLOCKED / NOT RUN**. Screenshot-free accessibility could observe structure but could neither invoke controls nor advance focus after the required retry; continuing required an unredacted customer screenshot, which was not captured. Visual Studio opened the isolated solution but its windows could not bind to the Windows helper, so Designer open/save/reopen stability is **BLOCKED / NOT VERIFIED** and no Designer save occurred. The 19 fictional-fixture cases remain blocked; DPI remains deferred.

No source was committed or promoted. Full project result: [2026-12-12-crm221-r5-splitter-startup-repair-runtime-acceptance-result.md](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-12-crm221-r5-splitter-startup-repair-runtime-acceptance-result.md). Project documentation commit: `aa930c606e7a52a596709b353a5bc486330e4129`.

**STOP for Rob/Priya review.**
