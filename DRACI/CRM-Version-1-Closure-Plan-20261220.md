# CRM Version 1 closure — planning checklist
Date: 2026-12-20
Status: DRAFT PLAN / NOT ACCEPTANCE SIGN-OFF
Owner of acceptance: Rob
Scope: planning and documentation only; no CRM code, database, packaging or branch changes.

## Purpose and sequencing
Establish a stable, evidenced Version 1 baseline before starting incremental refactoring. Version 1.1 is a later formal stamp and the agreed trigger for reconsidering retained historical branches; these are separate milestones. Do not interpret this checklist as approval to refactor or close a release.

## 1. Confirm current operational baseline
- [ ] Identify the exact 22.1 daily-use executable/package, source commit, build identity and schema-25 database; record where the accepted copy is stored.
- [ ] Confirm the daily-use observation period and any defects found since the December 15 work tests and December 19 daily-use declaration.
- [ ] Confirm the prior 22.0 rollback/archive remains available and version-compatible. Do not open or migrate operational databases for this planning exercise.
- [ ] Record known test results and distinguish documented evidence from tests that still need to run.

## 2. Version 1 acceptance gate
- [ ] Verify critical business rules: audit/version history, soft delete and restore-as-new-revision, optimistic concurrency, agreement exclusivity/overlap, and schema mismatch fail-closed.
- [ ] Confirm customer, site, contact and contact-method workflows with representative synthetic tests; include the previously intermittent contact-method display issue.
- [ ] Confirm exports, order-file overwrite/cancel behavior, email draft-versus-send date handling, and approved GoGreen/UPS flows as applicable to the accepted baseline.
- [ ] Verify package contents include a compatible Data/CRM.sqlite and that a fresh-folder launch uses the intended database without modifying the archived baseline.
- [ ] Record outstanding defects, severity, workaround, acceptance decision, evidence location and responsible reviewer. Do not claim an unrun test passed.
- [ ] Obtain explicit Version 1 acceptance decision, date, accepted commit/package and known limitations.

## 3. Separate post-baseline work
- [ ] Build a small, prioritized refactoring backlog from verified duplication, complexity and maintainability findings; one isolated change at a time.
- [ ] Preserve database/business rules and behavior; require tests and regression evidence after each change.
- [ ] Keep feature backlog separate: UI compaction, tracking display, Settings regroup, Posters Sent edit, mailbox dashboard and January mass-email work, as still applicable.
- [ ] After code stabilizes, create developer/maintainer documentation and user/admin guidance from the accepted implementation.

## 4. Governance and historical branches
- [x] Weekend DRACI branch review and remote cleanup documented: 5 remote names removed, 16 retained.
- [x] Current 16 classified: 2 keep, 7 recovery holds, 7 other pending review.
- [ ] Do not alter retained remote branches, local branches, worktrees or evidence during this planning/closure stage.
- [ ] After Version 1.1 is formally stamped, separately reassess retained branches under the existing recovery/no-loss gates. No automatic deletion or expiration.

## Suggested next working sequence
1. Review this checklist with Rob; confirm what is actually required for Version 1 closure versus deferred enhancements.
2. Inventory existing acceptance evidence only (no broad new historical search).
3. Perform narrowly scoped missing acceptance tests on synthetic or authorized offline copies, with explicit authorization and a test plan.
4. Decide and record Version 1 acceptance.
5. Begin incremental refactoring in a separately approved phase next week; test each small change.
6. Stabilize/document, then stamp Version 1.1 when its own criteria are met.
7. Revisit branch retention after the Version 1.1 stamp.

## Continuous review (documentation only)
Pass 1: scope separates Version 1 acceptance, refactoring and Version 1.1 branch reassessment.
Pass 2: unresolved defects and tests are not presented as verified passes; real databases remain protected.
Pass 3: no branch, recovery or code changes are implicitly authorized. No material planning gaps identified.

## References
- DRACI/CRM-Branch-Weekend-Closure-20261220.md
- DRACI/CRM-Five-Branch-Removal-Execution-20261220.md
- DRACI/CRM-Old-Test-Releases-Inventory-20261220.md
- DRACI/Handoff.md

STOP for Rob's review. This is a planning document, not a Codex execution handoff.
