# CRM 22.1 R5 — Three-level Designer ETW investigation result

**Assignment:** `CRM221-R5-ETW-THREE-LEVEL-20261212`

**Verdict:** **BLOCKED AT PREFLIGHT**

The exact WPR tracing gate passed: installed Windows Performance Recorder parsed a local 16-MB memory profile as `Microsoft-Windows-DotNETRuntime:0xC:0x04` (Loader `0x8` + Binder `0x4`, Informational `4`); WPR was not already recording; no `DesignToolsServer` existed; the stop mechanism, local ETL parser and disk capacity were available. A new non-Git copy contained 459/459 matching applicable retained-source files and all 59 primary VB sources.

The next preflight gate failed before tracing or opening Form1. Loading the fresh solution caused Visual Studio to create fresh NuGet restore state under `obj`—including `project.assets.json`, `project.nuget.cache`, `.nuget.g.*` and dependency-spec files—plus disposable `.vs`, `obj` and empty `bin` directories. The controlling assignment prohibited build/restore and required STOP on unexpected writes.

No ETW session was started, no Designer host appeared, and Form1 Designer was not opened. Final WPR status was not recording. Protected/disposable `Form1.vb`, `Form1.Designer.vb`, `Form1.resx` and `CRM.vbproj` hashes were unchanged; no source, project, Designer, resource, database, integration, registry, persistent environment, Visual Studio setting, output assembly or repository file changed. The clean isolated solution remains open without a document, Designer surface, prompt or dirty state.

Level 2 selected only Branch C: blocked/inconclusive. No event trace exists, and missing trace events are not evidence of no CRM assembly request. The exact design-host CRM assembly request, selected path/identity, load context and outcome remain unknown.

Ranked future options, none authorized here:

1. **Preferred:** separately authorize one automatic design-time NuGet restore and expected disposable `.vs`/`obj`/empty-`bin` writes before the same bounded one-session trace; retain every other prohibition, including no explicit build or source/project/resource change.
2. Provide and separately approve a fresh copy with path-valid restore assets already prepared; lower confidence because copied `obj` metadata may contain stale paths/state.
3. Retain the Visual Studio 18.10.1 VM-snapshot comparison as a higher-effort, higher-risk fallback requiring separate approval.

[Full sanitized project result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-12-crm221-r5-designer-three-level-etw-result.md). Final project documentation commit: `d108fa4b1571dcd0cbc85c721a5d1f8e44573b83` (result commit `2029c27ad79f103b5a05d3718703f4fa181a617b`).

**STOP for Rob/Priya review.** No trace retry, alternate copy, Designer open, restore exception, repair, rollback or follow-up phase is authorized. CRM 22.0 remains daily-use; CRM 22.1 remains unapproved.
