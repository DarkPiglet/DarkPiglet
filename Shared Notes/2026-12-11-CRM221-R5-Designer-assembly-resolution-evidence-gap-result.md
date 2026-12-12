# CRM 22.1 R5 — Designer assembly/type-resolution evidence result

**Assignment:** `CRM221-R5-DESIGNER-ASSEMBLY-RESOLUTION-GAP-20261211`

**Project repository / branch:** `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`

**Published project commit:** `a49024d3a8940dac78ba81fbf273ae1f044e4667`

**Verdict:** **NARROWED ONLY**

## Result

The retained first-load copy's 59 primary VB sources are byte-identical to the protected recovered source; its project differs only by the disposable `Form1.vb` `SubType=Form` metadata. A pre-existing Release `CRM.dll` is verifiably source-matched through portable-PDB SHA-256 records for all 59 primary documents. Non-executing PE metadata inspection found all six failed control types plus `CRM.Data.CRMSiteRecord` as public definitions in `CRM, Version=10.0.0.0`.

This rules out source omission, project exclusion, and absence from that matching binary. It does not establish what CRM assembly the Visual Studio design host selected or attempted to load during the failing first load.

The isolated first-load tree currently has no Debug CRM primary assembly at its evaluated `obj`/`bin` paths. Its contemporaneous Designer deps/runtimeconfig files identify .NET 10 frameworks and package probing but do not name the CRM root assembly. A later design-time-build cache names all relevant sources and expected Debug outputs, but it was updated after the trace and is not a contemporaneous load record. The generic `type ... not found` trace contains no assembly identity, path, load context, probe result, or exception. Present-day file absence therefore does not prove a missing-output mechanism.

[Full project result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-11-crm221-r5-designer-assembly-resolution-evidence-gap-result.md)

## Remaining evidence gap and proposed diagnostic

The unresolved boundary is selection/loading of the primary CRM assembly into the Designer's type-resolution context. Existing evidence cannot distinguish no load attempt, a missing expected output, wrong/stale assembly selection, load-context rejection, or a matching assembly loaded but not exposed to the type provider.

The single smallest separately approvable diagnostic is one process-scoped .NET runtime loader trace for a new `DesignToolsServer` during one isolated first Form1 load. It must stop at the first CRM resolution failure or completed load, with no save, build, restore, retry, retained-window operation, or tool installation. It would discriminate no CRM load, failed expected-path load, wrong identity/path, and successful loading of the source-matched assembly. This diagnostic was **not executed**.

## Safety and stop

No Visual Studio window/prompt, Designer, build, restore, SDK/MSBuild command, application/assembly execution, test, source/project/Designer/resource edit, install/repair/rollback, cache/config/registry change, CRN, database, integration, merge, package, release, or deployment action occurred. Existing files were inspected through hashes and non-executing PE/PDB/JSON metadata only. CRM 22.0 remains daily-use; CRM 22.1 remains unapproved. **STOP for Rob/Priya review; no further phase is authorized.**
