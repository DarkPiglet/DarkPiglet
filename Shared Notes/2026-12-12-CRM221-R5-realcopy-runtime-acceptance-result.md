# CRM 22.1 R5 real-copy runtime acceptance — sanitized result

**Assignment:** `CRM221-R5-REALCOPY-RUNTIME-ACCEPTANCE-20261212`  
**Date:** December 12, 2026  
**Classification:** **BLOCKED AT APPLICATION STARTUP; STOP FOR ROB/PRIYA REVIEW**

The approved contained run verified the existing real CRM copy, created separate private source/pre-test/working copies, migrated only the disposable working copy to schema 25, and passed every database-routing and external-action isolation gate before launch. The protected `Z:` source and both snapshots retained SHA-256 `F787B3...EC20`; `Z:` remained sidecar-free. No order, report or backup output was created.

The clean Debug build passed with 0 errors (two offline NuGet vulnerability-feed warnings). The exact fixture-independent Site Information/contact slice passed **18/18**. The application then stopped before database load or customer display: `Form1` construction threw `InvalidOperationException` because its initial `SplitterDistance` was outside the valid panel bounds.

The real-data Edit/Cancel/Save/Reload, contact rendering/borders/scrolling, activity mapping, viewport/spacing and ordinary window-resize matrix is therefore **BLOCKED / NOT RUN**. The 19 fictional-fixture-dependent tests remain **BLOCKED** and were not relabeled as real-data passes. Actual 100/125/150% DPI remains **NOT RUN / DEFERRED**.

Postflight confirmed the working database remained schema 25 with integrity `ok` and no reported foreign-key violations. No source, protected database, CRM 22.0, integration or shared setting changed; no real customer record, raw log or screenshot is published. Full project result: [2026-12-12-crm221-r5-realcopy-runtime-acceptance-result.md](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-12-crm221-r5-realcopy-runtime-acceptance-result.md). Project documentation commit: `f7e57fcbcc285696983eb29ff61603608fe6e249`.

**STOP for Rob/Priya review.** Diagnosing or repairing the startup splitter failure requires a separate assignment.
