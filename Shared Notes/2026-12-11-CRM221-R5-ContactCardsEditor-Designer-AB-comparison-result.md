# CRM 22.1 R5 ContactCardsEditor Designer A/B comparison result — 2026-12-11

## Disposition

Assignment `CRM221-R5-CONTACT-CARDS-AB-20261211` completed its one authorized paired comparison on `DarkPiglet/Weekly-Logger-Search-Application` branch `crm-22.1-r5-manual-layout-fixes`.

**Both sides failed similarly.** Removing only the Form1 `ContactCardsEditor` host construction, direct parent add and dependent Designer property block did not remove the dirty-on-load partial-render failure. Under the controlling decision rule, the ContactCards host is not necessary for the shared failure reproduced here. A contributory effect in other Designer states remains unruled-out, and the exact cause remains unresolved.

Project documentation was published at commit `cf6345ef30f4738e7a4399be807d4ac8c1bb0a89`.

## Controlled pair

Both fresh independent non-Git copies used application source byte-identical to clean baseline `4047011e712071ef3c7a38a302df42c568767bf6` and received the same minimum `Form1.vb` `SubType=Form` metadata.

- **A:** complete baseline Form1, including `contactCardsEditor` construction, direct `grpSite` parent add, dependent Designer properties and declaration (counts 1/1/1/1).
- **B:** removed only host construction, parent add and dependent property block; retained the type, all other controls and declaration (counts 0/0/0/1).
- Apart from the common subtype metadata, the sole A/B source difference was the authorized 11-line B removal.
- No mock, runtime/null-handling change or unrelated repair was required.

## Actual Visual Studio 2026 evidence

Each side was opened once in its own fresh Visual Studio 2026 process. Both produced:

- graphical Form1 Designer load with no surfaced load-error/type-resolution banner;
- immediate `Form1.vb [Design]*` dirty state;
- first Undo mutation `Change txtCompanyQuickSearch.Size`;
- the same partial visible surface;
- the same relevant accessibility hierarchy of ordinary Form1 containers/controls, including the individual site fields and `dgvContactInfo`;
- omission of `dgvSites`, `siteInformationEditor`, and `contactCardsEditor`;
- the same five nonvisual component-tray items.

A's unchanged source proves `contactCardsEditor` was constructed and parented even though the loaded Designer did not expose it in the rendered hierarchy. B intentionally had no host instance or parent linkage. Neither side was intact/clean, so neither qualified for the optional save/close/reopen. Both new dirty windows remain open without save/discard. The three pre-existing dirty/prompt Designer windows were untouched.

Final source/Designer/resource/project hashes matched the prepared post-setup hashes on both sides. A's `Form1.Designer.vb` retained clean-baseline SHA-256 `83C32789164B3EF42C39755197260D21102D288751C2806A7DF192EC14DDC745`; B retained authorized-host-omission SHA-256 `1A9B5788B1F74CF1A12F244411475F8C983A506E0A90783435607EF6913A277C`. Common `Form1.vb`, `Form1.resx` and disposable `CRM.vbproj` hashes were unchanged after load. No Designer content was saved.

## Boundaries and STOP

No build, runtime, retry, repair, database/customer data access, production integration, application/test source commit, eight-field migration, card redesign, panel fallback, package, merge or deployment occurred. The protected recovered worktree and retained evidence were unchanged.

**STOP for Rob/Priya review.** No further diagnostic, migration, reconstruction or new phase is authorized.
