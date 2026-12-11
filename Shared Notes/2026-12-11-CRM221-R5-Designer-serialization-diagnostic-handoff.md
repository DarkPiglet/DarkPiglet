# CRM 22.1 R5 — Form1 Designer serialization investigation (Tests A–C)

**Assignment ID:** `CRM221-R5-FORM1-SERIALIZATION-ABC-20261211`  
**Status:** Prepared and reviewed; execute only after Rob separately launches Codex using his normal three-paragraph instruction.  
**Project:** `CRM-22.1-R5-Layout-Fixes`  
**Source repository / branch:** `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`  
**Control:** This assignment supersedes earlier STOP dispositions *only* for the diagnostic work explicitly authorized below. Do not treat earlier reconstruction or implementation scope as newly authorized.

## 1. Objective and question

Determine what distinguishes the three custom controls that Form1's Designer removed from the controls it preserved, and whether their programmatically generated Site/Contact cards contribute to the destructive serialization.

The test program is **A (read-only evidence comparison) → B (individual host tests only if needed) → C (card-generation comparison only if supported by B)**. Avoid repeating completed tests and avoid an open-ended investigation. Do not rebuild Form1 or implement a workaround. The fully programmatic-layout alternative is **reserved for a later Rob/Priya decision**, not part of this assignment.

## 2. Read these sources and protect the baseline

Read applicable `AGENTS.md`, the CRM project `HANDOFF.md`, the latest shared `Shared Notes/Handoff.md`, this complete assignment, and the December 11 controlled Form1 acceptance, two-phase reconstruction, disposable Form1 PoC, and SiteCardGrid diagnostic results. Verify repository and branch, existing dirty worktrees, source provenance and baseline hashes; keep recovered candidates and prior failure evidence unchanged.

Established facts to reuse:
- Actual recovered Form1 initially rendered but the **first Designer save** removed construction, `Name` assignment and parent linkage for `dgvSites`, `siteInformationEditor`, and `contactCardsEditor`; each declaration remained. Form1 was already dirty on Designer load, with Undo mentioning `Change txtCompanyQuickSearch.Size`. The damaged files changed 134/271 inserted/deleted lines in `Form1.Designer.vb` and 3/18 in `Form1.resx`.
- The six nullable Site dates and two dropdowns, with their separate labels, currently belong to `SiteInformationEditor`; do not assume they are Form1-owned. Repeating Site/Contact cards are programmatic.
- Standalone fixed-field feasibility and scratch SiteCardGrid investigations provided partial positive evidence; the earlier loader error was not consistently reproduced.
- In the latest two-phase reconstruction, the host-free variant and the programmatic-host variant each saved byte-for-byte unchanged and reopened, **but each hit an unexpected `Save changes ... Form1.vb*` prompt on final close**. Neither reached full acceptance; builds and focused tests were not run. An unchanged on-disk file is not proof that the Designer is safe or that an unexplained prompt is harmless.

## 3. Test A — existing-evidence comparison, read-only, FIRST

Without opening/saving Form1 in Visual Studio:
1. Compare retained pre-save Form1 code/resx against the actual first-save damaged versions. Identify exact removed and surviving constructor, `Name`, properties, parent assignments and declarations for the three custom hosts.
2. Inspect how the Company information cards/containers are constructed and managed, whether they are programmatic, and what the retained diff actually proves about their survival; **do not assume all unaffected controls were verified**.
3. Compare design-time ownership, `InitializeComponent` construction, control types, initialization, parent hierarchy and relevant design-time behavior between disappearing hosts and surviving controls.
4. Analyze existing evidence of the dirty-on-open `txtCompanyQuickSearch.Size` action and the separate later `Form1.vb*` prompts. Distinguish an in-memory dirty state from an on-disk source rewrite; do not assert a shared root cause without proof.
5. Explicitly list hypotheses ruled in, ruled out, and still untested, with concrete file/line evidence where available.

**Conditional gate:** If Test A identifies a specific cause with adequate evidence, report it and STOP: no edits or implementation. Otherwise proceed to Test B only if it can provide a meaningful new comparison.

## 4. Test B — one custom host at a time, independent copies

Use the already studied host-free architecture as comparative evidence; **do not rerun a host-free baseline simply to duplicate the prior result**. The prior baseline's unexpected final-close prompt is a known limitation, *not* a clean PASS.

When feasible, create a separate, clean, disposable **non-Git** copy for each host and test in this order:
- **B1:** `siteInformationEditor` (fixed-field host; no repeating Site/Contact card generation).
- **B2:** `dgvSites As SiteCardGrid`, with repeating Site card generation inactive if safely isolatable.
- **B3:** `contactCardsEditor`, with repeating Contact card generation inactive if safely isolatable.

For each:
1. Change only the host under test relative to its known isolated baseline; preserve needed dependencies and document every diagnostic edit. Do not change protected files or production logic.
2. Record actual design-time control construction, `Name`, parenting, declarations, expected relationships, file hashes and snapshot before an actual Visual Studio Designer save.
3. Perform the bounded save, close, reopen and structural/source-resx comparison **only as far as safety permits**. Record any dirty-on-load/dirty-on-close prompt, whether any on-disk bytes changed, and whether the *same* symptom already occurs in the host-free comparison. Do not equate a prompt to destructive serialization.
4. On a destructive rewrite, loader failure, or unexpected unsaved-changes prompt, **do not dismiss, repair, repeatedly retry or discard**. Preserve first-failure evidence and stop that individual test.
5. Continue another independent test only in a fresh clean copy and only if no broader environment/protection risk exists. Report BLOCKED/NOT RUN instead of forcing a control to initialize, changing application business logic, or contaminating subsequent tests.

**Validity condition:** A difference seen only after replacing a custom grid with a standard `DataGridView` does **not** itself prove that card generation is the cause. A baseline-matched prompt does not establish either success or new damage.

## 5. Test C — card-generation behavior, only if B supports a valid comparison

If an independently tested host provides a meaningful and safe host-only comparison, use separate fresh disposable copies to test that **same host** with repeating-card generation inactive versus active, changing nothing else.

Before interpreting any result, establish whether that generation path **actually executes during design time**; runtime-only generation cannot be blamed on Designer serialization without additional evidence. Compare Designer loading, saving, close/reopen, construction and parent relationships, bytes/hashes, and distinct in-memory dirty states. Preserve any first failure.

If isolation is impractical, the prompt state precludes a valid comparison, or generation does not occur in the design-time context, report **INCONCLUSIVE or NOT RUN**. Do not force an implementation edit to make Test C happen.

## 6. Strict boundaries and stop conditions

- No CRM 22.0 edits, source/worktree recovery edits, production database/schema access, live email/Graph/integration operations, business-feature fixes, migration or programmatic-layout fallback.
- No Form1 reconstruction, third diagnostic path, prior D1–D4 rerun, unbounded permutations, repeated failed saves, unapproved tooling workaround, merge, package, deployment or release.
- Isolated diagnostic source edits only if essential to B/C, fully reversible and documented; no application/test source commit or push. Maintain evidence and exact protected hashes/status.
- Unexpected unsaved-changes prompts: preserve prompt evidence and don't click Save/Discard/Cancel automatically in violation of the stop gate.
- Close only Visual Studio instances Codex opened that are no longer needed **when safe**. If a prompt prevents safe closure, report the still-open instance and why rather than silently leaving it running.
- Any broad safety risk, inaccessible baseline, or inability to establish meaningful comparisons → STOP and report. No unauthorized alternative.

## 7. Findings, publication and STOP

Report Test A/B1/B2/B3/C separately: purpose, preconditions, steps, expected/actual behavior, exact before/after source/resx diffs and SHA-256 hashes, control counts/relationships, prompts, PASS/FAIL/BLOCKED/INCONCLUSIVE/NOT RUN, and evidence limitations. State which steps actually ran. A build passing (if any) is not Designer acceptance.

Conclude with **one**:
- **Cause supported:** Cite the concrete evidence; recommend the smallest targeted correction, but do not implement.
- **Cause narrowed:** Precisely name what was ruled out/in and what remains uncertain.
- **Inconclusive:** Preserve evidence, stop, and return for Rob/Priya decision. **Do not propose or launch further experiments or programmatic-layout workaround within this assignment.**

Publish only sanitized handoff/result documentation to the established GitHub shared path after verifying a documentation-only diff; return exact URLs and commit IDs. Preserve historic handoff entries. **STOP for Rob/Priya review.** CRM 22.0 remains daily-use; CRM 22.1 is not approved for release.
