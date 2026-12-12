# CRM 22.1 R5 History splitter one-shot repair — sanitized result

**Assignment:** `CRM221-R5-HISTORY-SPLITTER-ONESHOT-20261212`  
**Date:** December 12, 2026  
**Classification:** **ISOLATED ONE-SHOT REPAIR PASS; NOT PROMOTED; STOP**

The protected startup-repair candidate matched every controlling hash. A separate non-Git successor changed only `Form1.vb` and `Form1SplitterStartupTests.cs`. Deferred History-split initialization now completes once at the first usable width and detaches/guards the temporary resize handler. The 150/200 minimums, safe narrow construction and valid initial 350 position remain; later ordinary resizing uses normal WinForms behavior without an explicit reset to 350.

Debug build passed with 0 errors and two offline vulnerability-feed warnings. The first combined run passed the original 18 tests but exposed an overly strict new fixed-pixel assertion: normal WinForms resizing adjusted user-set 420 to legal 467 rather than resetting to 350. The test was corrected to require a legal post-resize position that is not 350 and remains closer to the user's position. The corrected focused test passed, and the final aggregate passed **19/19**.

Final successor hashes: `Form1.vb` `3CCF468E...10CF`; test `3C286796...4CC9`. `Form1.Designer.vb`, `Form1.resx`, the quick-search AutoSize guard and all non-allowlisted source remain unchanged. Tests used a fail-closed generated isolation root with deliberately nonexistent databases and created no isolation files. No CRM, Visual Studio, customer database, integration, source publication or deployment action occurred.

Full project result: [2026-12-12-crm221-r5-history-splitter-one-shot-repair-result.md](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-12-crm221-r5-history-splitter-one-shot-repair-result.md). Project documentation commit: `49c4bd6a88e94175affad206d050a1bd44058606`.

The missing-fixture suite remains blocked; Designer/visual/edit/resize/DPI acceptance remains deferred. **STOP for Rob/Priya review.**
