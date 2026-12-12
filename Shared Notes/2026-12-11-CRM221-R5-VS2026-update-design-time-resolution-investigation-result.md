# CRM 22.1 R5 — Visual Studio update versus Form1 type-resolution result

**Assignment:** `CRM221-R5-VS2026-UPDATE-RESOLUTION-20261211`

**Project repository / branch:** `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`

**Published project commit:** `ccdf73776131e7399e4aabafae4606995c4edb52`

**Classification:** **PLAUSIBLE ONLY**

## Result

Existing December 9 Visual Studio setup logs independently verify the reported environment sequence:

- The 16:33–16:56 PST operation updated Visual Studio Community from **18.10.1** (`18.10.12210.168`) to **18.12.2** (`18.12.12430.235`). `Microsoft.VisualStudio.Workload.ManagedDesktop` was then absent and not selected.
- The separate 17:13–17:14 PST modify operation selected that absent workload, planned it for installation, and completed successfully at 17:14:48.
- The workload installation therefore preceded the published 19:27 Form1 dirty-on-load observation, the inferred ~22:48 destructive serialization, and the December 11 first-load trace that directly recorded six project-defined CRM types as not found.

The timing makes an update/workload contribution credible, but it does not establish causation. There is no tested working pre-update Form1 Designer baseline, pre-update design-host trace, or before/after CRM assembly-binding/load-context evidence. The installed workload also preceded, but did not prevent, the later observed type-resolution failure.

Keep these findings separate:

1. Missing `Form1.vb` `SubType=Form` is the proven generic-item/Designer-entry cause only.
2. The December 11 trace proves same-project CRM type-resolution failure, not its lower-level cause.
3. Dirty-on-load and later close prompts are observed but not proven to share that cause.
4. Destructive Designer serialization is a downstream consequence, not the captured initiating failure.

The strongest supported explanation remains an unresolved Visual Studio design-host failure to resolve same-project CRM types in the Form1 context. Possible update involvement, design-time output/restore state, SDK/MSBuild selection, assembly identity/probing, load-context mismatch, and session/cache state remain unproven alternatives.

[Full project result](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-11-crm221-r5-vs2026-update-design-time-resolution-investigation-result.md)

## Smallest separately approvable diagnostic

If a causal update comparison is required, perform one first-load verbose trace only in a disposable, isolated Visual Studio 18.10.1 environment matched to the December 11 workload, SDK, byte-identical source, and prepared design-time outputs. Do not roll back or modify the current workstation. Stop after the first completed load or first failure; no save, build, restore, retry, or retained-window operation. If exact matching is unavailable, report `NOT VERIFIED` and stop.

## Safety and stop

No Visual Studio window/prompt, Designer, build, SDK, restore, installation, repair, rollback, cache, registry, settings, source/test/resource, CRN, database, integration, runtime, package, merge, release, or deployment action occurred. Only existing read-only evidence and metadata were inspected. CRM 22.0 remains daily-use; CRM 22.1 remains unapproved. **STOP for Rob/Priya review; no further phase is authorized.**
