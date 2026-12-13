# Development Governance Decision Records

## 2026-12-13 — Mandatory readiness gate for test-package handoffs
- **Decision owner:** Rob.
- **Decision:** Every test-package handoff shall explicitly report **READY FOR HANDS-ON TESTING** only when environment-specific launch prerequisites are verified, or **BLOCKED — NOT READY FOR HANDS-ON TESTING** with concrete remaining prerequisites, responsibility and next steps. That status must appear in the completion report, package README or equivalent launch instructions, and prominently in the direct Rob-facing handoff before any launch guidance; merely linking to a report that says BLOCKED is insufficient.
- **Reason:** The CRM 22.1 R5 Home-VM test ZIP was successfully built/published but its own README documented a blocking, unverified schema-25 database/source-snapshot preflight. Rob attempted launch without that distinction being surfaced beforehand.
- **Scope:** Governance reporting and launch-readiness verification only. A BLOCKED test ZIP may exist for explicitly authorized preparation, but must not be presented as ready for hands-on testing. Readiness is not production acceptance.
- **Safety and authority:** Do not auto-migrate, copy or inspect protected databases or bypass isolation, hash, or launcher gates without the applicable separate authorization. The current CRM R5 database prerequisite remains unresolved and must be verified in its intended VM environment.
- **Authorization:** Rob's explicit verbal approval on December 13, 2026. No CRM code, database, existing test artifact, or deployment change authorized by this decision.

## 2026-11-07 — Adoption of development governance rules
- **Decision owner:** Rob.
- **Decision:** Explicitly approved adoption of the finalized development governance policy as authoritative.
- **Authoritative location:** `Development Governance/Approved-Rules.md` on `DarkPiglet/DarkPiglet` `main`. Other projects reference this single source rather than copying it.
- **Approval model:** One-time informed approvals are the default. Rob may separately authorize narrowly bounded classes of repeated operations with specified limits and safeguards; adopting the policy does not grant any such class approval.
- **Basis:** Iterative Rob/Priya review and independent read-only Codex audit, which reported no remaining material issues on the prior draft. The subsequent business-decision wording and adopted publication were not separately audited by Codex.
- **Alternatives:** Duplicated project-level policy files rejected due to drift risk; blanket standing approvals rejected due to risk.
- **Scope:** Development governance process only. No authorization to change CRM, local workspaces, protected data, deployments, or unrelated files.
- **Authorization:** Rob's explicit verbal approval on November 7, 2026, after the finalized proposal was presented.
- **Change control:** Future policy changes require explicit Rob approval and a dated decision record. Higher-priority platform and repository constraints continue to apply.
