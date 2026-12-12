# CRM 22.1 R5 headless closeout and deferred acceptance — sanitized result

**Assignment:** `CRM221-R5-HEADLESS-CLOSEOUT-DEFER-MANUAL-20261212`  
**Date:** December 12, 2026  
**Classification:** **HEADLESS CLOSEOUT COMPLETE; SOURCE-LEVEL RESIZE DEFECT FOUND; MANUAL ACCEPTANCE DEFERRED; STOP**

The preserved non-Git repair candidate matches every recorded hash, contains no operational seed, and remains distinct from the integrated candidate. Its exact non-generated delta is still `Form1.vb`, `Form1.Designer.vb`, and `Form1SplitterStartupTests.cs`; `Form1.resx` and all other compared source/Designer assets remain unchanged.

Headless review confirmed the repaired construction-time bounds, one runtime handler connection and the `txtCompanyQuickSearch.AutoSize = False` invariant. It also demonstrated one source defect: the permanent `splHistorySummary.SizeChanged` handler resets any valid user-adjusted History divider back to 350 on the next ordinary resize. The current regression test covers constructor/bounds initialization but not post-user-move preservation. The smallest separate correction is one-shot deferred initialization plus a focused assertion that a valid user position survives a later parent resize. No source change was authorized or made here.

Designer serialization remains **NOT VERIFIED**: runtime splitter configuration occurs after the design-time early return, while the Designer file no longer serializes the intended minimums/distance. Prior build 0 errors, focused tests 19/19 and contained startup remain prior evidence and were not redundantly rerun. No CRM, Visual Studio, database, integration or screenshot action occurred. The missing-fixture cases remain blocked; visual/contact/resize, one-date/one-dropdown Save/Cancel and DPI acceptance remain deferred.

Full project result: [2026-12-12-crm221-r5-headless-closeout-deferred-manual-acceptance-result.md](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-12-crm221-r5-headless-closeout-deferred-manual-acceptance-result.md). Project documentation commit: `766e274f2449563a9cdc30210a5eb68a791d0d46`.

**STOP for Rob/Priya review.** Repair and promotion require separate authorization.
