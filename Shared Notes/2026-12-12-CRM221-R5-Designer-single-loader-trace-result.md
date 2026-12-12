# CRM 22.1 R5 — Designer-host assembly-loader trace preflight result

**Assignment:** `CRM221-R5-DESIGNER-LOADER-TRACE-20261212`

**Date:** December 12, 2026 (Pacific)

**Verdict:** **BLOCKED AT PREFLIGHT**

## Result

The mandatory early-capture gate failed before any Visual Studio or Designer action. No already-installed tool was proven able to capture the real future `DesignToolsServer` process, process-scoped, with .NET runtime Loader `0x8` and Binder `0x4` events enabled at Informational level before its first CRM assembly request.

- `dotnet-trace`, PerfView and Xperf were not installed in the inspected locations. Installation was prohibited.
- Installed WPR and `logman` can enable providers before the host exists, but no installed option was found that can scope that early session to a future process. The resulting provider-wide capture is expressly outside this assignment.
- Installed `VSDiagnostics.exe` supports attaching to an existing PID or launching an executable. Attaching after `DesignToolsServer` appears would not prove startup coverage; directly launching the host would not reproduce Visual Studio's private invocation. Its installed Events Viewer configuration did not prove both child following and exact Loader+Binder coverage. A CPU configuration follows children but loads the CPU agent, not the required runtime-event configuration.
- No `DesignToolsServer` process existed during preflight. Microsoft ETW documentation states that PID filters identify processes running when the provider is enabled, so the future host could not be safely prefiltered by PID.

No trace was started, no Designer was opened, no disposable project copy was needed, and no Visual Studio window or prompt was touched. No missing event was interpreted as proof of no assembly request.

The protected `Form1.vb`, `Form1.Designer.vb`, `Form1.resx` and `CRM.vbproj` pre/post SHA-256 values were identical. No application/test/project/Designer/resource, build output, database, integration, configuration, registry, environment, CRN or diagnostic artifact was written.

The exact design-host CRM assembly request, selected path/identity, load context and outcome remain unresolved. The one smallest separate proposal is one short provider-wide ETW Loader+Binder session, started immediately before the isolated first load, stopped at first failure and post-filtered to a positively identified host PID/start time. Raw data would remain local. This broad-provider exception requires Rob's explicit separate approval and was **not run**.

[Full sanitized project report](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/blob/crm-22.1-r5-manual-layout-fixes/docs/investigations/2026-12-12-crm221-r5-designer-single-loader-trace-result.md). Project documentation commit: `315896ea8e4e4d0e44fd2f000e2b572dd2cfb379`.

Microsoft references: [runtime loader/binder events](https://learn.microsoft.com/en-us/dotnet/fundamentals/diagnostics/runtime-loader-binder-events), [`dotnet-trace`](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-trace), [WPR command-line options](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options), and [ETW PID filter descriptor](https://learn.microsoft.com/en-us/windows/win32/api/evntprov/ns-evntprov-event_filter_descriptor).

**STOP for Rob/Priya review.** No retry, alternate diagnostic, installation, configuration change, repair, source change or follow-up phase is authorized. CRM 22.0 remains daily-use; CRM 22.1 remains unapproved.
