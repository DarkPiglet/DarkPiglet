# CRM 22.1 R5 — Site/Contact Cards: Design Decision and Retrospective Note

**Recorded:** December 11, 2026  
**Status:** Future retrospective / decision-history item. **No replacement authorized.**  
**Applies to:** CRM 22.1 R5, Form1/Site/Contact UI; not CRM 22.0.  
**Purpose:** Preserve *why the card-based interface was pursued, what worked, what did not, and why any later alternative might be chosen*, rather than documenting only the final implementation.

## 1. Historical intent and distinctions

- The Site and Contact UI includes programmatically generated repeating card/row content, hosted in custom controls (`dgvSites As SiteCardGrid`, `contactCardsEditor As ContactCardsEditor`). The fixed Site dates/dropdowns and their labels are a separate concern and have been Designer-managed inside `SiteInformationEditor`.
- The card-based UI was pursued to present variable/repeating information in a usable form, with more flexible detail than a conventional grid. The historical rationale and exact acceptance criteria should be verified against original requirements/handoffs during the later review rather than reconstructed solely from memory.
- Company information cards/containers also exist. In the destructive save reports, the **confirmed losses** involved `dgvSites`, `siteInformationEditor`, and `contactCardsEditor`; whether every Company control survived must be established from the actual diff, not assumed.
- Rob wants reliable, maintainable **visual editing of fixed layouts**, with ordinary permanent controls managed through `.Designer.vb` where safe; dynamically repeating content may remain programmatic where justified.

## 2. Experience and evidence as of December 11

- Earlier programmatic construction displayed the needed interface and was functional enough to be considered a fallback, **but multiple attempts did not produce acceptable sizing/positioning/labels**. Rob therefore does **not** authorize an immediate return to an entirely programmatic layout.
- Saving the recovered **actual Form1** in Visual Studio destructively removed constructor/Name/parent initialization for the three custom hosts, preserving only declarations. The preserved report found `Form1.Designer.vb` 134 additions/271 deletions and `Form1.resx` 3 additions/18 deletions. The form was already marked modified on initial Designer load; Undo indicated `Change txtCompanyQuickSearch.Size`.
- Isolated fixed-field tests and SiteCardGrid experiments yielded positive or mixed evidence. The original loader failure was not consistently reproduced.
- In the later two-phase controlled reconstruction, both the host-free surface and the programmatically managed custom-host fallback saved their monitored files unchanged and reopened; **both stopped at an unexplained final-close `Form1.vb*` save prompt**. Neither approach passed full acceptance or subsequent build/tests.
- **Causation remains unproven:** programmatically generated cards, custom-control design-time instantiation/serialization, Form1 context, and an unrelated in-memory dirty-state condition must not be conflated. Do not state that card generation caused the Designer problem without evidence.

**Controlling diagnostic:** `CRM221-R5-FORM1-SERIALIZATION-ABC-20261211`, a read-only comparison followed conditionally by isolated host tests and, if meaningful, card-generation comparison. Its findings may update the retrospective later, but **it does not authorize UI replacement**.

## 3. If replacement is considered later

Capture a dated architectural decision record with:

1. **Before / after:** exact existing control/host, proposed replacement (e.g., conventional grid, Designer-managed static panels plus dynamic content, or other form), and reason the change was requested.
2. **Why the cards were originally selected:** original user needs, visual/interaction advantages, variable-height or repeating information, and which needs remain valid. Verify these against source requirements and test reports.
3. **Evidence supporting the change:** reproduced defect, scope of impact, original-versus-modified Designer/resx diffs, design-time/runtime behavior, and precisely what remained inconclusive.
4. **Tradeoffs:** layout editability, maintainability, code complexity, runtime rendering and sizing, Windows DPI/scaling, and whether a standard grid would lose valuable card functionality.
5. **Behavioral parity:** preserve/verify data bindings, null/date handling, validation, edit/save/cancel, selection/navigation, keyboard/focus, contact-method display, duplicate rules, audit/history, scroll behavior, and card-specific Site/Contact behavior. Record any intentional differences.
6. **Verification and authorization:** baseline commit/worktree, affected files/controls, responsible approval, focused regression evidence plus hands-on 100%/125%/150% UI checks, and explicit release status.
7. **Learning for future work:** distinguish Designer-managed hosts from dynamically generated children; identify the smallest reliable acceptance gates and why previous debugging or layout iterations did/did not succeed.

## 4. Explicit decision boundary

**As of this note:** No decision has been made to remove cards, restore an old grid, or adopt a fully programmatic layout. The fully programmatic fallback is held for Rob/Priya's future decision because the earlier approach displayed content but repeatedly missed the required layout.

Do not modify the current Codex A–C assignment, protected worktrees, source code, or databases on account of this retrospective note. Revisit **after Codex reports the present diagnostic and/or CRM stabilizes**, when the team can compare options against preserved requirements and evidence.
