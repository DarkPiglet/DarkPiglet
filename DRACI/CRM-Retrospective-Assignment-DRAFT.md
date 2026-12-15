# DRACI — CRM development retrospective: proposed work assignment

**DRAFT v0.1 | December 14, 2026 | PLANNING ONLY — NO CODEX EXECUTION AUTHORIZATION**

## 1. Objective and intended timing

Apply the [DRACI draft retrospective framework](Retrospective-Analysis-Framework-DRAFT.md) to the CRM development history. Learn how Rob, Priya and Codex can make better future project decisions, reduce avoidable rework, preserve reliable practices and improve their development workflow. Improvements to CRM itself and branch organization are secondary outcomes. Evaluate facts, decisions, and alternatives rather than simply recounting history.

Begin the historical investigation only after Rob and Priya have approved the framework, confirmed CRM 22.1's acceptance, merge and stable daily-use status, and issued an explicit, separate controlling assignment. The anticipated weekend is a planning target, not a deadline or authorization. Formal Version 1 completion is not a prerequisite. The full January GoGreen mass-send validation remains separately pending until performed; represent this accurately at the eventual evidence cutoff.

## 2. Proposed two-stage sequence

### Stage A — Challenge the framework before execution

When separately authorized, Codex shall critically assess the framework and this proposed assignment, without conducting the full CRM retrospective:

- Determine whether the questions, scope, evidence standard, analytical latitude, and expected deliverables are adequate for discovering useful lessons.
- Challenge bias, unsupported assumptions, unnecessary constraints or procedures, unclear requirements, inadequate safeguards, missing investigative dimensions, and redundant outputs.
- Propose specific changes with reasoning and tradeoffs; identify where no change is needed. Distinguish meaningful improvements from stylistic preferences.
- Review the proposed changes until a complete pass finds no further meaningful improvements. Deliver a concise review to Rob/Priya and stop. Do not self-approve changes to the framework, adopt governance modifications, or proceed automatically to Stage B.

The exact instruction, approved publication paths, and permitted operations for Stage A shall be confirmed in the separate controlling assignment. A review of the draft is not approval of that draft.

### Stage B — Full evidence-backed CRM retrospective

When separately approved and launched, follow the final approved framework and the project-specific assignment. The proposed scope is the full relevant CRM lineage from the earliest Recycle Log / Recycle Contacts–Agreements development through the approved CRM 22.1 stabilization cutoff, including canceled or superseded approaches. Confirm the exact scope and evidence cutoff before starting; if early records are unavailable, explicitly report the coverage limitation rather than inventing a complete history.

#### B1. Establish coverage and assemble evidence

- Verify the authoritative project repository and refs on the approved cutoff, beginning with `DarkPiglet/Weekly-Logger-Search-Application`, the shared `DarkPiglet/DarkPiglet` documentation, and associated historical branch/commit records. Identify other relevant repositories only where primary evidence establishes their connection; do not search unrelated projects or expand the approved data perimeter.
- Start from the current project and shared handoffs, the historical handoff index and relevant volumes, approved governance versions/decision records, dated acceptance and investigation reports, source history and prior inventory. Record which artifact or ref is authoritative for which event.
- Reuse the November 7 [retrospective report](../Shared%20Notes/CRM-22.1-Historical-Retrospective-Report-20261107.md) and [cleanup inventory](../Shared%20Notes/CRM-22.1-Cleanup-Inventory-Report-20261107.md) as prior evidence. Verify any relied-on claims against available primary sources; reconcile changes since that cutoff rather than redoing every earlier investigation.
- Use a coverage map of branch lineage, meaningful workstreams, evidence and gaps. Preserve the distinction between remote refs, local workspaces and actual deployed artifacts. Codex may inspect more deeply when material findings warrant it, but need not reproduce every routine commit or log.

#### B2. Reconstruct and analyze significant decisions

Build an evidence-linked chronology and assess significant decisions in the information context of the time. Investigate successes, failures, recurring issues, root cause versus contributing factors, costs/benefits, alternatives, and preventable versus unavoidable rework. Consider the roles and decisions of all three participants fairly. Do not assume an abandoned effort was inherently wasteful or a later success proves an earlier approach was wrong.

Illustrative lines of inquiry—not predetermined mistakes, required re-execution, or exhaustive categories:

- Application history, architectural changes, protected database/version/audit design, migration and rollback decisions, and original rationale for the major approaches.
- Branch and workspace strategy; shared handoff practices; changes in scope, authority, execution identity, and communication; publication verification; avoidable approval loops or stale-source confusion.
- Site/contact layout and designer-generated versus programmatic controls; Designer serialization investigation, manual recovery and what information eventually resolved it; cost and value of alternate approaches.
- Close-form crash, contact-method display, RCLog export, order-form replacement and mass-email evolution. Distinguish known production observations, controlled technical results, actual hands-on tests, unresolved failures, and corrected attribution.
- Release/test package readiness, synthetic versus approved disposable real-data test copies, physical work-PC checks, manual versus automation allocation, UI automation latency, logging and trace quality, scope and safety controls. Evaluate which checks were essential, redundant, or insufficient using evidence and actual risk—not an arbitrary preference for fewer checks.
- Repeated retries and diminishing returns, scope creep, overengineering, and rework. Identify effective checkpoints and practices worth retaining. Quantify demonstrable consequences where possible; do not fabricate elapsed labor, costs, benefits or counts.
- Cross-project relevance: distinguish CRM-specific business or technical choices from transferable methods, and identify where different project constraints might change a recommendation.

#### B3. Synthesize practical improvements

Develop a concise prioritization of lessons, recommendations and proposed governance refinements. For each material action include supporting evidence, target failure mode or positive practice, practical change, applicability, tradeoffs, and an effectiveness check. Separate immediate process improvements, future work, project-specific backlog candidates and issues requiring additional evidence. Favor a small set of meaningful conclusions over a long generic checklist.

#### B4. Assess branch retention without cleanup

Prepare an evidence-based retention matrix: branch/ref and tip identity, lineage/purpose, merged/superseded or unique work, active dependencies/rollback relevance, available evidence, recommendation (KEEP, ARCHIVE BEFORE REVIEW, CANDIDATE FOR REMOVAL, UNKNOWN), and preservation/recovery requirements. Include relevant workspace classes only where safely authorized and identifiable; unverified or inaccessible local state remains UNKNOWN.

Propose a verifiable archive manifest and recovery method where appropriate. Retain unique history, unmerged or dirty work, required test evidence, protected/recovery material, and rollback dependencies. In particular, do not assume CRM 22.0 rollback support or the pending monthly-email validation can be discarded after merging 22.1. No archive, deletion, move, reset, cleanup or history rewrite occurs during this stage. Rob approves exact actions separately after the report is accepted.

#### B5. Review results and stop

Critically review the report and recommendations against the approved framework, source chronology, documented contradictions, significant omissions, evidence strength, fairness, applicability, proportionality and actionable value. Repeat review and improvements until a complete pass finds no further meaningful improvements. Record residual uncertainty and unresolved questions; avoid artificial review counts or repetitive cosmetic polishing.

## 3. Proposed reporting and authority boundaries

Use one substantive, evidence-linked report with a short executive summary, analysis, decision findings, lessons, actionable recommendations, retention matrix, limitations, and references. A concise pointer/status update in the DRACI handoff is sufficient. Proposed report destination: `DRACI/Reports/CRM-Retrospective-[approved-cutoff].md`. The report delivery format and destination shall be finalized at authorization; do not create a placeholder report or claim completion now.

The investigation is **read-only research plus expressly approved documentation publication**. Use authorized remote repository inspection in preference to touching existing local checkouts. No application builds, test runs, protected data/database access, external integrations, source modification, package changes, merge, release, deployment or cleanup. If local material is necessary, identify the exact path, provenance, authority and read-only safeguards before access. Report inaccessible evidence honestly; do not bypass a safety boundary, change Git ownership/security settings, or write to a protected checkout. In particular, the currently dirty shared local checkout is not to be repaired, stashed, reset or pulled as part of DRACI planning. Its reconciliation is a separate future decision.

Current approved rules and applicable AGENTS.md continue to control. The future authorized assignment shall specify the exact branch, refs, cutoff, publication paths and permissions. Run Stage A and Stage B only when individually authorized; each stops for review before the next phase. No recommendation automatically modifies governance or authorizes cleanup or product change.

**This document remains a draft. No active Codex work is requested tonight.**
