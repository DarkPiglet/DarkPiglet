# DRACI — Retrospective Analysis Framework

**APPROVED METHOD v0.4 | December 15, 2026 | Rob approved after Priya’s review | No execution authority**

The historical DRAFT filename is retained to preserve existing links. Approval applies to this reusable method only; each application still requires its own authorized assignment.

Development Retrospective and Continuous Improvement (DRACI) helps Rob, Priya and Codex learn from completed development work. **What should we keep or change the next time we face a similar decision, and how will we know whether it helped?** The primary goal is better decisions across future projects. Project-specific fixes and cleanup are secondary.

## 1. Authority and boundaries

The [approved governance rules](../Development%20Governance/Approved-Rules.md) and applicable [repository instructions](../AGENTS.md) govern the work. A separately authorized assignment sets the question, period and depth of investigation, evidence cutoff, repositories and revisions, permitted reads and writes, deliverables, publication limits and stopping point. This framework grants no permissions.

Connect every decision under review to the project’s goals and relevant history. Reuse established project context, including earlier choices that help explain a decision even if they predate the period under review. Trace earlier dependencies when they could change the conclusion and the assignment permits it. Reconstruct a full chronology only when the assignment calls for it.

Codex may choose and adapt the simplest suitable methods as evidence emerges within scope. Reserve deeper reasoning for consequential, recurring or uncertain decisions and for challenging the conclusions. Keep routine collection proportionate.

## 2. Six questions to guide the analysis

1. **History and intent.** What outcome was intended? How did the decision or the work during the assigned period relate to the project’s broader goals? Which earlier choices, milestones, dependencies, changes of direction or unfinished work help explain the result?
2. **Decision quality.** What could each participant reasonably know and do then? Judge choices against the rules, constraints and feasible alternatives at that time. A sound decision can have an unfortunate result. Attribute actions only where the record supports them.
3. **Execution and effectiveness.** What worked, failed, was repeated, abandoned or deferred? Examine material rework, delays, handoffs, integration, automation, testing and data integrity. What made successful work repeatable? Which steps produced useful evidence or reduced risk?
4. **Causes and alternatives.** What explains the outcome? Separate symptoms, demonstrated causes, contributing conditions and hypotheses. Compare plausible alternatives with the actual approach on benefit, cost, feasibility, maintenance and regression risk. An untried option carries uncertainty.
5. **Governance and proportionality.** Which safeguards prevented harm? Where was protection missing or ineffective? Where did the procedure add avoidable effort? Consider keeping, combining, simplifying or retiring a practice only where the evidence supports it. Preserve essential data, authorization and release safeguards.
6. **Transferable lessons.** What future decision could change? Explain why the practice might work elsewhere, which conditions it depends on, where it might fail and what remains project-specific. Include effective practices worth keeping and discoveries outside these questions.

## 3. Evidence and analytical conduct

Reuse an adequate project map of milestones, sources and gaps, along with context already verified for this scope. If no map exists, sketch only what the review needs. Expand the map or recheck evidence only when a material fact changes or a conclusion requires more support.

Group routine changes. Follow a new lead within scope while it could change a finding or a future decision. Stop when further detail is unlikely to change either. Record unresolved gaps and continue independent authorized analysis where safe.

**Support each material claim.** Cite the most precise available location, such as a repository path and revision, dated decision or test ID. Use the source suited to the claim. Distinguish the event date, report date and later correction. Later evidence may change our view of an outcome without changing what was knowable at the time.

| Evidence label | What it establishes |
| --- | --- |
| VERIFIED | Direct inspection supports the stated fact within the cited scope. A commit can establish a source change. Deployment and acceptance require separate evidence. |
| REPORTED | A person or record describes an observation. Reading a test report verifies what it says. The underlying run remains reported unless independently verified. |
| INFERRED | The cited observations support an interpretation. Explain the reasoning, competing explanations and limits. |
| UNKNOWN / NOT VERIFIED | Evidence is missing, inaccessible, contradictory or insufficient. Identify the gap and its effect on the conclusion. |

**Challenge important explanations.** For material claims from earlier analyses, reuse valid checks against primary evidence. Where support is missing, check the available originals. For each material causal claim, consider plausible alternatives and seek a contrary record, a comparable success or an exception where available. Explain how the evidence supports or weakens each explanation and what would distinguish those that remain plausible. Bound absence claims to the sources examined. Disclose unresolved contradictions. Do not turn a hunch into a cause or infer intent from an outcome.

Count an incident once even if several handoffs repeat it. A single severe incident may justify a precaution without establishing recurrence. Quantify time, effort, defects and rework only where the records support the measure. Elapsed time between updates alone cannot establish labor. Describe impact qualitatively when a number would mislead.

Use only authorized evidence. Never expose protected data or credentials. Report any necessary source outside scope for a separate decision. Historical completeness supplies no authority to inspect operational databases, sensitive artifacts or unrelated workspaces.

Assess sensitivity separately from operational role. A copy of real data remains sensitive even after its source, isolation and authorized use as a working copy have been verified. Reuse those checks while their scope and conditions hold. Access to protected data or data of unknown sensitivity requires explicit authority and safeguards.

## 4. Findings and proposed improvements

Lead with the decisions that matter. Fit the depth of the report to the assignment. Give a concise summary, scope and cutoff, coverage and limitations, and a traceable chronology. For each significant finding, connect the intended outcome, observed result, context at the time, evidence, cause or uncertainty, impact and feasible alternatives.

Rank proposals by expected benefit, evidence strength, risk and effort. Distinguish practices to keep, immediate opportunities, longer-term ideas, project backlog candidates and questions needing evidence. Explain where no change is warranted. Governance recommendations remain proposals for separate approval.

For each priority proposal, answer these questions briefly in the report. Plan the check using existing evidence where possible. Any follow-up depends on its own authorization.

- **Decision.** Who would own the next decision, what would trigger it and under what conditions would the lesson apply or fail? Compare the simplest worthwhile change with current practice, including costs and tradeoffs.
- **Comparison.** Identify an appropriate baseline or comparable case, the evidence source, the expected outcome and a safeguard that must hold. Distinguish evidence that the practice was used from evidence that it helped.
- **Checkpoint.** Name a future milestone and who would review the result. Say what would support keeping, revising or dropping the proposal. If the comparison is weak, mark the effect inconclusive and identify the smallest useful future observation.

**Hypothetical example.** Suppose people repeatedly ask who can approve a change. When a handoff needs a decision, its author could name the decision and owner in the opening line. At the next comparable milestone, a reviewer could use handoffs and replies to see which ones used that wording and compare the share of decision requests needing ownership clarification with the previous milestone. Fewer questions without added review effort or missed approvals would support reuse. Extra work would favor simplifying the wording. A missed approval warrants immediate review even if questions declined. Sparse records or materially different assignments leave the effect inconclusive. No new tracking system is needed.

Include a branch or workspace assessment only when assigned. Group demonstrably equivalent cases and explain exceptions. Use **PRESERVE pending a separate archive decision** for uncertain or rollback-dependent refs. Protect unique work and evidence. Describe any proposed archive manifest, verification and recovery method before a future removal decision. The review authorizes no archive or cleanup.

## 5. Critical review and completion

Check source accuracy, chronology, coverage, contradictions, alternative explanations, fairness, authority and effort. Can a reader trace each priority lesson to evidence, explain when it may fail and decide what to do next? Narrow unsupported claims and preserve valid independent findings.

After a substantive revision, review the complete analysis and affected references again until a full pass finds no further meaningful improvements. If evidence, authority or incompatible choices prevent resolution, identify the affected question, owner and smallest decision needed. Avoid fixed pass counts and cosmetic iterations. Reuse a completed review of the method unless its assumptions change materially or evidence exposes a weakness.

Keep the report distinct from this framework and the active project handoff. Stop for Rob and Priya’s review. Recommendations grant no authority to change policy, products or data, perform cleanup or start another assignment.
