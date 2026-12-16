# DRACI — CRM development retrospective

**DRAFT v0.3 | December 15, 2026 | For Rob and Priya to review | Unapproved · No execution authority**

## 1. Objective and launch conditions

Use the [DRACI framework](Retrospective-Analysis-Framework-DRAFT.md) to identify decisions Rob, Priya and Codex can make better on future projects. Explain how to reduce avoidable rework and preserve effective practices. CRM fixes and historical branch organization remain secondary.

**Stage B requires a separate, explicit assignment and launch.** Before starting the Stage B investigation, confirm the following in that assignment or its cited records.

- **Approval and readiness.** Identify the exact framework and assignment revisions approved by Rob and Priya. Cite the CRM 22.1 acceptance decision, merge evidence and Rob and Priya’s dated confirmation of stable daily use, including the observations supporting that judgment. A staged package or merge alone cannot establish daily stability.
- **Period and evidence.** Specify the approved stabilization cutoff with date, time and time zone. Identify the permitted repositories, branches, exact revisions, sources and read permissions. Separate the state at the cutoff from later branch tips or corrections. If the earlier state cannot be established, mark that gap.
- **Delivery.** Confirm the report destination, handoff path, target repository and branch for each authorized write, publication permissions and stopping point. Use the compact appendix in B4 unless a specific retention decision warrants an expressly assigned full inventory.

If a required launch condition is missing, identify it for Rob and Priya and keep Stage B on hold. A calendar target creates no authority. Formal Version 1 completion is unnecessary. January’s full GoGreen mass-send validation remains pending until verified. It is separate from the stabilization gate. Report its status at cutoff. Any follow-up requires separate authorization.

## 2. Stages and method

### Stage A — Independent review completed

The [December 15 review](https://github.com/DarkPiglet/DarkPiglet/blob/e7eebb4f7e1213caceab9719ed0c09cc1368f775/DRACI/Handoff.md#L3-L40) challenged both v0.1 drafts for bias, evidence quality, gaps, investigative freedom, safeguards, effort and practical value. It stopped after publishing recommendations. This revision incorporates those findings for Rob and Priya to consider. Stage A supplied no historical CRM findings or approval to proceed.

### Preliminary mapping — separate from Stage B

Rob’s [December 15 preparation assignment](https://github.com/DarkPiglet/DarkPiglet/blob/696a9c06a24ca37112a6ae01aa4c1b9f27ed0d5a/DRACI/Handoff.md#L3-L13) covers one read-only [map of sources, milestones, overlaps and gaps](CRM-Source-and-Milestone-Map-PRELIMINARY.md) before the daily-use decision. Its provisional endpoint sets no stabilization cutoff. The preparation excludes judgments about decision quality, branch dispositions and the Stage B report. Stop for Rob and Priya’s review and a usage check before deeper analysis. This draft grants no authority to repeat the mapping or begin Stage B.

### Stage B — Proposed CRM retrospective, pending approval and launch

Cover the full relevant lineage from the earliest Recycle Log and Recycle Contacts–Agreements development through the approved CRM 22.1 stabilization cutoff. Include canceled, superseded and abandoned approaches. If early records are unavailable, show where coverage starts and which conclusions the gap limits.

#### B1. Establish coverage and assemble evidence

- Begin with the approved revisions of `DarkPiglet/Weekly-Logger-Search-Application`, `DarkPiglet/DarkPiglet` and `DarkPiglet/GoGreenMonthlyDrafts`. Use the standalone GoGreen repository only to trace monthly-draft work imported into CRM. Distinguish its history from the copy under `GoGreenMonthlyDrafts/` in the CRM repository and subsequent CRM changes. Exclude unrelated GoGreen work. Read the current project and shared handoffs and applicable instructions. When historical handoff evidence is needed, start at the [permanent index](../Shared%20Notes/Handoff-history.md) and follow only relevant volumes, newest first. Only pursue a link to another repository where primary evidence establishes its relevance. Obtain separate authority before accessing any source outside scope.
- Map milestones, workstreams, branch ancestry, decision records, governance versions, source changes, acceptance reports and gaps. Identify which source supports which event. Keep remote refs, local workspaces, tested packages, deployed versions and actual daily use distinct.
- Reuse the November 7 [assignment](../Shared%20Notes/CRM-22.1-Historical-Retrospective-ReadOnly-Authorized-20261107.md), [report](../Shared%20Notes/CRM-22.1-Historical-Retrospective-Report-20261107.md) and [inventory](../Shared%20Notes/CRM-22.1-Cleanup-Inventory-Report-20261107.md) as starting evidence within approved scope. Check material claims against available originals, reconcile later changes and preserve earlier failures alongside corrections. These records carry no current execution authority.
- Apply the framework’s evidence labels to material claims. Record event dates, report dates, contradictions and missing evidence. Identify later corrections separately where permitted. Limit claims of absence to sources examined.

#### B2. Reconstruct and challenge significant decisions

Build a chronology around decisions and outcomes. Evaluate Rob’s, Priya’s and Codex’s contributions fairly against the information, rules, authority and alternatives available then. An abandoned approach may have ruled out a costly path. A later success alone cannot establish that an earlier choice was a mistake.

Use these examples to guide inquiry. They leave room for unexpected findings and carry no presumption of error or requirement to rerun work.

- Architecture, version and audit design, migration choices and rollback planning.
- Branch and workspace practices, execution identity, handoffs, approvals, publication checks and stale information.
- Site and contact layout, Designer serialization, programmatic controls, manual recovery and the evidence that changed the investigation.
- Form-close failures, contact display, RCLog export, order-form replacement and mass-email behavior. Separate reported production observations, controlled results, hands-on acceptance, corrected attribution and unresolved failures.
- Package readiness, recorded differences between synthetic and isolated real-data tests, work-PC evidence, automation versus human judgment, UI latency, logging and trace quality. Assess which checks protected users or data and which added avoidable effort.
- Retries, changes in direction, diminishing returns and practices that prevented rework.

Group routine work by milestone. Explore consequential, recurring or uncertain choices in depth. For a material causal claim, look for an exception or comparable success. Weigh plausible alternatives against existing evidence and explain what remains uncertain. Check whether copied reports describe the same incident. Qualify uncertain impacts and distinguish elapsed time from effort. Stop a lead when further evidence is unlikely to change a decision. Record remaining gaps and continue safe, independent work within scope.

#### B3. Turn findings into decisions

Prioritize a small set of transferable lessons using [framework §4](Retrospective-Analysis-Framework-DRAFT.md#4-findings-and-proposed-improvements). For each, connect evidence to a future decision, proposed owner, trigger and conditions where the lesson applies or may fail. Compare the proposed response with current practice. Identify a baseline or comparable case, evidence source, safeguard and checkpoint for judging use and benefit. Explain what would change the recommendation. Use existing records and flag weak comparisons. Leave effectiveness checks for a later authorized review.

Separate successful practices to retain, proposed governance refinements, near-term opportunities, longer-term options, CRM backlog candidates and questions requiring more evidence. State where no change is warranted.

#### B4. Include a proportionate retention appendix

Recheck the prior inventory where relevant to the approved scope. Group refs only where evidence demonstrates equivalent history, dependencies and disposition. Detail unique, changed, uncertain or rollback-dependent cases. Give the ref or class, known tip and observation date, purpose, ancestry, evidence, dependencies, recommendation and preservation or recovery needs. Identify uncovered areas. Expand to a full inventory only if expressly assigned.

| Recommendation | When to use it |
| --- | --- |
| KEEP | Active work or material required for ongoing use. |
| PRESERVE pending a separate archive decision | Uncertain history or local state, unique or unmerged work, dirty workspaces, required evidence, protected or recovery material, and rollback or pending validation dependencies. |
| CANDIDATE FOR REMOVAL | A later review may consider it only if evidence establishes equivalence or supersession, preservation of unique evidence and no remaining dependency. A merge alone is insufficient. |

Where categories overlap, use **PRESERVE pending a separate archive decision**. Record inaccessible state as **UNKNOWN** and preserve it. Explicitly consider CRM 22.0 rollback and pending GoGreen validation dependencies. Where future archiving might be warranted, propose a manifest mapping refs and evidence to recoverable copies, integrity checks and a way to verify recovery. Any archive or removal requires a separate exact decision by Rob. No disposition authorizes action.

#### B5. Review the complete report

Apply the [framework’s completion review](Retrospective-Analysis-Framework-DRAFT.md#5-critical-review-and-completion) and current approved review loop. Check the complete report and affected references after substantive changes until a full pass identifies no further meaningful improvement. Can a reader trace each priority recommendation to evidence, recognize a counterexample and decide what to do next? If evidence is missing or review stalls, state unresolved questions, their owners and effects on conclusions. Preserve valid independent findings. Follow the delivery and stop conditions below.

## 3. Proposed delivery and restrictions

Use one evidence-linked report with a short executive summary, coverage and limits, decision chronology, findings, prioritized recommendations, retention appendix and references. The proposed destination is `DRACI/Reports/CRM-Retrospective-[approved-cutoff].md`. Put only a short status and link in the [DRACI handoff](Handoff.md). Confirm exact destinations at launch. Publish only authorized documentation and independently retrieve and compare the published content and changed paths. Report the verified commit or precise blocker and stop for Rob and Priya’s review.

The [approved governance rules](../Development%20Governance/Approved-Rules.md) and applicable [repository instructions](../AGENTS.md) apply. Research is read-only. Prefer authorized remote sources. Any necessary local evidence requires explicit authority, exact path, provenance and read-only safeguards. Leave the locally modified shared checkout untouched, including its pending reconciliation. Never bypass access controls or change Git ownership or security settings.

No builds, test runs, protected data or database access, external integrations, application or package changes, merge, release, deployment, archive, move, reset, deletion, cleanup or history rewrite are authorized. Findings cannot adopt governance, approve product changes or start further work.
