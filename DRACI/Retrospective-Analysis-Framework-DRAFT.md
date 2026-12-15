# DRACI — Retrospective Analysis Framework

**DRAFT v0.1 | December 14, 2026 | For Rob/Priya review | NOT APPROVED OR AUTHORIZED FOR EXECUTION**

Development Retrospective and Continuous Improvement (DRACI) is a reusable method for learning from completed development phases. CRM 22.1 is the intended first comprehensive application. The primary objective is transferable knowledge and better future decisions; discovering application improvements and simplifying historical branch organization are secondary outcomes.

## 1. Authority and boundaries

This framework describes expected analytical outcomes and minimum evidence standards, not a controlling assignment or operating permission. The [approved development governance rules](../Development%20Governance/Approved-Rules.md) and applicable project instructions remain authoritative. A separate, approved project-specific assignment shall establish the exact scope, evidence cutoff, repositories, permitted read/write operations, deliverables, and stopping point. Do not launch retrospective execution merely because this draft exists.

Use the simplest suitable investigative methods. Codex may select and adapt its analytical techniques and pursue material findings beyond the categories below within the approved evidence scope. Prefer high reasoning effort for complex interpretation and critical review; routine collection need not use maximum effort. No technique or effort setting substitutes for evidence.

## 2. Required analytical questions

1. **History and intent:** What was attempted, in what sequence, for what business or technical reason? Identify major milestones, changes in direction, dependencies, and unresolved work. Trace the project from its earliest relevant development through the agreed cutoff, not only the most recent test version.
2. **Decision quality:** What information was reasonably available when a significant choice was made? What alternatives were feasible at that time? Distinguish a sound decision with an unfortunate outcome from a preventable mistake, an external limitation, and an unresolved cause. Examine Rob's, Priya's, and Codex's contributions fairly; do not assign blame without evidence.
3. **Execution and effectiveness:** What succeeded, failed, was repeated, deferred, abandoned, or unnecessarily complicated? Analyze material rework, delays, overengineering, approval loops, automation opportunities, communication or handoff gaps, integration, testing, and data integrity. Identify why effective approaches worked as well as why ineffective approaches did not.
4. **Causes and alternatives:** Separate observed symptoms, demonstrated causes, contributing conditions, and hypotheses. Compare plausible simpler approaches against the actual constraints, risks, costs, maintainability, and expected regression effects. Avoid hindsight certainty or asserting that an untried alternative would necessarily have worked.
5. **Governance and proportionality:** Evaluate existing governance rules against concrete cases. Identify controls that prevented harm, controls that were absent or ineffective, and procedures that added cost without meaningful benefit. Propose retaining, simplifying, revising, combining, or retiring rules only where evidence supports the recommendation. Do not weaken essential data, authorization, or release safeguards merely to reduce steps.
6. **Transferable lessons:** Identify recurring patterns across phases; distinguish project-specific lessons from principles applicable to other projects. Translate significant findings into concrete prevention, detection, decision, or workflow improvements. Include successful practices worth retaining and opportunities the initial questions did not anticipate.

## 3. Evidence and analytical conduct

- Establish the authoritative source and a coverage map before interpreting results. Use available branch/commit ancestry, source diffs, dated handoffs, approved rules, relevant issue/decision records, test reports, and primary evidence. Reuse and critically check earlier retrospectives and inventories rather than assuming they are complete or still current.
- Reconstruct the material chronology; distinguish actual event dates, report dates, and later corrections. Do not silently erase or reconcile contradictions by conjecture.
- Distinguish VERIFIED facts, REPORTED observations, INFERRED conclusions, and UNKNOWN/NOT VERIFIED evidence. A previous test report is not a newly executed test; a commit is not proof of deployment or user acceptance. Cite precise repository paths, commits, dates, or test/evidence IDs where available.
- Record material uncertainty, contradictory sources, coverage gaps, and reasonable alternative explanations. Avoid false precision, unsupported causal claims, speculative blame, and inventing unavailable evidence. Where time, rework, or defect counts can be supported, use them; otherwise qualify the impact rather than manufacture metrics.
- Respect the authorized evidence perimeter. Never expose protected business data or credentials; do not access operational databases, unrelated local folders, or sensitive artifacts merely for historical completeness. Report inaccessible evidence and continue independent authorized analysis.
- Prioritize depth on consequential or recurring issues; group routine changes by milestone. The objective is sufficient evidence coverage, not an exhaustive transcription of every commit, conversation, file, or log.

## 4. Expected outputs

Produce a concise decision-ready summary supported by a detailed, traceable report appropriate to the assignment:

- Scope, cutoff, sources and coverage/limitations; chronology of significant decisions and outcomes linked to evidence.
- Significant findings: intended outcome, observed result, known-at-the-time context, cause versus uncertainty, impact, feasible alternatives, and both positive and negative lessons.
- Cross-cutting lessons and recommended actions, prioritized by expected benefit, risk, effort, and applicability. Each meaningful recommendation shall identify its rationale, evidence, practical implementation or trigger, expected benefit, tradeoffs, and how effectiveness could be verified. Distinguish immediate opportunities from longer-term proposals and explicitly note where no change is warranted.
- Governance recommendations as **proposals**, not adopted rules; application improvements as backlog candidates, not implemented changes.
- Historical branch/workspace retention assessment, where specifically assigned: map active, merged, superseded, unique/unmerged, and unknown history; recommend KEEP, ARCHIVE BEFORE REVIEW, CANDIDATE FOR REMOVAL, or UNKNOWN individually or by justified class. Preserve unique history/evidence and propose a verifiable archive manifest and recovery method before any future deletion decision. Analysis does not authorize archive creation, branch deletion, cleanup, or source modifications.

## 5. Critical review and completion

Review the draft for source accuracy, chronology, coverage of significant events, contradictions, hindsight bias, unsupported attribution, alternative explanations, proportionality, usable recommendations, and redundant work. Repeatedly improve the analysis until a complete review finds no further meaningful improvements; do not manufacture extra work or claim certainty where evidence is missing. Before the full investigation, have Codex independently challenge the proposed framework itself for gaps, unnecessary restrictions, and ineffective requirements. Rob and Priya decide whether to approve revisions.

Keep the eventual report distinct from the framework and from the active project handoff. No findings automatically authorize process-rule adoption, code changes, production activity, cleanup, or the next assignment. Stop for Rob/Priya decision and preserve outstanding questions with ownership.

## 6. CRM 22.1 initial application (planning only)

The agreed target is after CRM 22.1 is approved, merged and stable in daily use, not after formal Version 1 completion. January's live mass-email workflow remains separately pending until verified; report this limitation rather than declaring all workflows complete. No active CRM test assignment is changed by DRACI.

Use the [November 7 historical retrospective assignment](../Shared%20Notes/CRM-22.1-Historical-Retrospective-ReadOnly-Authorized-20261107.md), its [report](../Shared%20Notes/CRM-22.1-Historical-Retrospective-Report-20261107.md), and prior cleanup inventory as starting evidence, not current execution authority. Expand across the entire relevant project history, reconcile subsequent events, and avoid unnecessarily repeating completed work. Particular areas for consideration include Designer/control serialization, prolonged investigation and retry patterns, acceptance-test/package readiness complexity, automation versus manual testing, authority/handoffs, and the tradeoffs of historical architecture. These examples are prompts, not predetermined findings. The exact evidence cutoff, branch heads, safe access, and scope will be specified when execution is separately approved.
