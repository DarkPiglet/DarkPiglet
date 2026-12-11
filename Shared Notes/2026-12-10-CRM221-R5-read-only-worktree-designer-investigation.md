# CRM 22.1 R5 read-only worktree and Designer investigation

Date: December 10, 2026 (America/Los_Angeles)  
Disposition: Read-only investigation complete; no application source, branch, index, commit, remote, or existing documentation file was changed. This report is intentionally uncommitted.

## Executive finding

The environment contains 35 registered or standalone working trees of the same `DarkPiglet/Weekly-Logger-Search-Application` repository: 27 clean and 8 dirty. The current clean manual-layout checkout is at `4047011e712071ef3c7a38a302df42c568767bf6`. The December 9 operational Designer-recovery work is in a separate detached worktree at `f322516417fb161fb33f9df0d48e8e81595a52f6` and remains uncommitted.

The December 9 shared-note entry is supported by the repository evidence: it reported an intentional uncommitted conversion of the eight fixed Site Information fields from constructor-generated controls into `SiteInformationEditor.Designer.vb`, while retaining dynamic Contact cards in code. The current detached worktree has drifted after that report. `Form1.resx` is now additionally modified, `git diff --check` now fails on trailing whitespace in `Form1.Designer.vb`, and the current `Form1.Designer.vb` no longer instantiates or parents three critical custom controls: `dgvSites`, `siteInformationEditor`, and `contactCardsEditor`. The clean baseline does instantiate and add all three. Code-behind dereferences them immediately during normal loading, so the current dirty Designer state is statically unsafe and should not be committed or used as a recovery baseline.

Evidence strongly indicates a later Visual Studio Designer serialization/save: `Form1.Designer.vb`, `Form1.resx`, `SiteInformationEditor.Designer.vb`, and `SiteInformationEditor.resx` share timestamps around December 9 at 22:48 local, approximately 3 hours 21 minutes after the result commit at 19:27. The exact action, Visual Studio state, and reason the three custom controls were omitted are not recoverable from Git alone and remain unverified.

## Scope and method

- Read the required project `HANDOFF.md` before inspection.
- Enumerated the three independent local checkouts whose `origin` is `https://github.com/DarkPiglet/Weekly-Logger-Search-Application.git`, then enumerated every registered worktree in each checkout.
- Used only read-only Git commands (`worktree list`, `status`, `rev-parse`, `symbolic-ref`, `log`, `show`, `diff`, and ancestry checks) and source-text inspection.
- Did not fetch. Remote statements below refer to locally present remote-tracking refs. One `git remote show origin` network query failed because DNS was unavailable and did not change repository state.
- Did not build, run CRM, open Visual Studio, switch branches, merge, commit, push, reset, clean, delete, or edit application files.
- Inventory scope is the same-origin checkouts found in the standard local repository roots `C:\Users\Dev\Documents\GitHub` and `C:\Users\Dev\source\repos`, plus every worktree registered by those repositories. An unregistered clone elsewhere on disk cannot be ruled out.

## Repository and worktree inventory

Three independent same-origin checkouts were found:

1. `C:\Users\Dev\Documents\GitHub\CRM-22.1-R5-Layout-Fixes` — one clean worktree.
2. `C:\Users\Dev\source\repos\Weekly-Logger-Search-Application` — main checkout plus 32 registered linked worktrees.
3. `C:\Users\Dev\source\repos\Weekly Logger Search Application - test - Refactored` — one clean legacy standalone checkout.

| Full path | Branch | HEAD | Uncommitted entries |
|---|---|---|---:|
| `C:\Users\Dev\.codex\visualizations\2026\11\13\01a1d272-d85a-7e52-9f90-333c04e7b0bc\crm-completion-docs-worktree` | `detached` | `40298640941067141000758f78273fea53a0fe87` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\11\13\01a1d272-d85a-7e52-9f90-333c04e7b0bc\crm-corrections-docs-worktree` | `codex/contact-method-bounded-corrections-docs-20261113` | `1d745b44c99053982e51d25373e758a6b81b8563` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\11\13\01a1d272-d85a-7e52-9f90-333c04e7b0bc\crm-docs-worktree` | `codex/contact-method-rendered-acceptance-docs-20261112` | `3f1e079ed11c4db10b2f673066df9e3d26f73979` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\11\13\01a1d272-d85a-7e52-9f90-333c04e7b0bc\crm-gate3-continuation-docs-worktree` | `detached` | `924c3e2da89213945caf17b951ceeb7b73513e07` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\11\13\01a1d272-d85a-7e52-9f90-333c04e7b0bc\crm-review-docs-worktree` | `codex/contact-method-independent-source-review-docs-20261112` | `d55390a032cb875cd5091584ae0b29610465b891` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\05\01a24490-de65-7e31-8982-0abd30eb7a9f\crm-doc-publish` | `detached` | `2240ca03fd93e8484f5e71600011f23e0028e19e` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\05\01a24490-de65-7e31-8982-0abd30eb7a9f\crm-doc-publish-20261205` | `detached` | `cf6ea7c9bc562061b5b72609883a99545bc38d40` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\05\01a24490-de65-7e31-8982-0abd30eb7a9f\crm-r2-doc-publish-20261205` | `detached` | `595292e97e69d7cd81c00333c22db9d582e53daf` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\05\01a24490-de65-7e31-8982-0abd30eb7a9f\CRM-r3-docs-worktree` | `detached` | `5830d37391181acffdeb6bcce14eac8178b28b1e` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\05\01a24490-de65-7e31-8982-0abd30eb7a9f\CRM-r4-docs-worktree` | `detached` | `c2888235b8e414d3c83b343e53518662cf21b955` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\05\01a24490-de65-7e31-8982-0abd30eb7a9f\CRM-r5-docs-worktree` | `detached` | `6fd15a6976b612052f8d87e3beb7076d6138c441` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\05\01a24490-de65-7e31-8982-0abd30eb7a9f\CRM-r5-final-polish-docs-worktree` | `detached` | `4e7b59d9992819438a47ca017f861f7dba5ed9a5` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\05\01a24490-de65-7e31-8982-0abd30eb7a9f\CRM-r5-main-form-correction-docs-worktree` | `detached` | `26c27f28e2a9c8e22e35f262de5dcd17090b9e6d` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\05\01a24490-de65-7e31-8982-0abd30eb7a9f\CRM-r5-scaling-results-docs-worktree` | `detached` | `3a410bf743bbbff3992a838ad2df5bc8d1fec777` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\06\01a24c13-bb3c-7420-b95a-abaef6e5f274\crm-dated-notes-docs` | `detached` | `3e20daf66815bb3630a73e818284e95ef03ee987` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\06\01a24c13-bb3c-7420-b95a-abaef6e5f274\crm-docs-publish-20261207` | `detached` | `55730c30e5b8bef6c97aa43fb3ed28086c8529db` | 0 |
| `C:\Users\Dev\.codex\visualizations\2026\12\06\01a24c13-bb3c-7420-b95a-abaef6e5f274\crm-go-green-investigation-20261207` | `detached` | `f322516417fb161fb33f9df0d48e8e81595a52f6` | 38 |
| `C:\Users\Dev\.codex\visualizations\2026\12\06\01a24c13-bb3c-7420-b95a-abaef6e5f274\crm-subform-docs-publish-20261207` | `detached` | `f3e6080a46a21e47727247b56ccce3889ed04755` | 0 |
| `C:\Users\Dev\.codex\worktrees\crm-contact-save-fix\Weekly-Logger-Search-Application` | `codex/crm-contact-save-focused-follow-up` | `149b4a7d7513ac11bf26780c9ef0f3b97b58cd12` | 0 |
| `C:\Users\Dev\.codex\worktrees\crm-test22-contact-integration\Weekly-Logger-Search-Application` | `codex/crm-test22-contact-save-integration-20261021` | `bc537a415d2bd622b27a38f38579b4d1d7889dca` | 0 |
| `C:\Users\Dev\.codex\worktrees\crm-test22-contact-save-package\Weekly-Logger-Search-Application` | `codex/crm-test22-contact-save-synthetic-package-20261021` | `5d250890226cc1560158e57f5836cfde7f5df47e` | 0 |
| `C:\Users\Dev\.codex\worktrees\crm-test22-five-coverage-tests\Weekly-Logger-Search-Application` | `codex/t22-m2-agreement-doc-correction-20261021` | `8970720c17942afa240816c5f78574d6cd8e2c9a` | 0 |
| `C:\Users\Dev\.codex\worktrees\policy-a-fictional-validation\Weekly-Logger-Search-Application` | `codex/contact-method-entry-validation-20261110` | `a1416eed1c6837604f235ec09990b19e979b3176` | 47 |
| `C:\Users\Dev\.codex\worktrees\t22-m1-upgrade-audit\Weekly-Logger-Search-Application` | `codex/t22-m1-upgrade-audit` | `26ceb24a77b25b4d44dabed31db1b5465d70f2b4` | 0 |
| `C:\Users\Dev\.codex\worktrees\t22-m1-windows-validation\Weekly-Logger-Search-Application` | `codex/t22-m1-semantic-verification-fix-20261022` | `5fd418a1eff2015f98c01e2d27b97f757f9fa306` | 0 |
| `C:\Users\Dev\.codex\worktrees\t22-synthetic-preparation\Weekly-Logger-Search-Application` | `detached` | `f33612578537d40e1ee303589689666664024fea` | 313 |
| `C:\Users\Dev\.codex\worktrees\test22\Weekly-Logger-Search-Application` | `codex/test22` | `97ed38f311a26f8bd5282cebf13b73d623629982` | 0 |
| `C:\Users\Dev\AppData\Local\Temp\CRM-Schema24-Provenance-Docs-20261113` | `detached` | `9be2b58aecfdd77be0f33fbf7ee42fd80ce9549e` | 391 |
| `C:\Users\Dev\AppData\Local\Temp\CRM-Schema25-Docs-20261113` | `detached` | `17097887aa8b0a9e4a9c2c1348c098a62019a693` | 389 |
| `C:\Users\Dev\AppData\Local\Temp\CRMDocsFreshAcceptance-20261113-A` | `detached` | `61c38fe78c231634c7660af9ec66db7939349922` | 395 |
| `C:\Users\Dev\AppData\Local\Temp\CRMDocsGate3Continuation-20261113-A` | `detached` | `5fffcf80c45617a909d16c80169b41dc516e3849` | 396 |
| `C:\Users\Dev\Documents\GitHub\CRM-22.1-R5-Layout-Fixes` | `crm-22.1-r5-manual-layout-fixes` | `4047011e712071ef3c7a38a302df42c568767bf6` | 0 |
| `C:\Users\Dev\source\repos\Weekly Logger Search Application - test - Refactored` | `master` | `291947407ae7c93d4f7ea4ffc231d155fcf1a016` | 0 |
| `C:\Users\Dev\source\repos\Weekly-Logger-Search-Application` | `codex/crm-option-a-p1-20261029` | `295845912f5a4fefe56464b490dffd5ab502e7a3` | 328 |
| `C:\Users\Dev\source\repos\Weekly-Logger-Search-Application-Daily-Staging-20261204` | `codex/crm-22-1-contact-method-phase1-20261203` | `7894f1a46cd20ecab0514f1b8d8c680c9f69222c` | 0 |

## Dirty worktree details

### 1. Main legacy checkout — 328 entries

Path: `C:\Users\Dev\source\repos\Weekly-Logger-Search-Application`

- 326 staged additions: 318 paths under `output/` and 8 under `s2/`.
- 2 unstaged modifications: `GoGreenMonthlyDrafts/src/GoGreenMonthlyDrafts/Data/RecycleManagementDatabase.vb` and `HANDOFF.md`.
- No untracked paths.
- This is the older workspace specifically called out for protection in the December 9 shared note. It is not the Designer-recovery worktree.

### 2. December 9 R5 Designer-recovery worktree — 38 entries

Path: `C:\Users\Dev\.codex\visualizations\2026\12\06\01a24c13-bb3c-7420-b95a-abaef6e5f274\crm-go-green-investigation-20261207`

Seven tracked modifications:

- `CRM.vbproj`
- `ContactCardsEditor.vb`
- `Form1.Designer.vb`
- `Form1.resx`
- `SiteInformationEditor.vb`
- `tests/CRM.Ui.Tests/ContactCardsEditorTests.cs`
- `tests/CRM.Ui.Tests/SiteInformationEditorTests.cs`

Thirty-one untracked paths:

- Three source/resource files: `SiteInformationControls.vb`, `SiteInformationEditor.Designer.vb`, and `SiteInformationEditor.resx`.
- Twenty-eight test/evidence paths under `.test-results/`, including the pre-change snapshot, render PNGs, and TRX files.

Current tracked diff summary: 177 insertions, 520 deletions across the seven tracked files. Current `git diff --check` reports 16 trailing-whitespace errors in `Form1.Designer.vb`.

### 3. Policy-A fictional-validation worktree — 47 entries

Path: `C:\Users\Dev\.codex\worktrees\policy-a-fictional-validation\Weekly-Logger-Search-Application`

- 16 tracked modifications: `CRM.vbproj`; `Data/CRMDatabase.vb`; `Data/CRMRepository.vb`; `Form1.vb`; `HANDOFF.md`; `Test22RealProfileAuditPolicy.vb`; three CRM data-test files/project; and seven CRM UI test files.
- 31 untracked paths: four package-artifact files; `Data/CRMContactMethodFieldResolution.vb`; `Database/CRM_v25.sql`; 22 investigation result files; and three test source files.
- No staged changes.

### 4. T22 synthetic-preparation worktree — 313 entries

Path: `C:\Users\Dev\.codex\worktrees\t22-synthetic-preparation\Weekly-Logger-Search-Application`

- 313 untracked paths, all under `phase2-prep-20261024-f9e6c77a/`.
- No tracked or staged changes.

### 5–8. Four temporary documentation worktrees with missing tracked files

- `C:\Users\Dev\AppData\Local\Temp\CRM-Schema24-Provenance-Docs-20261113`: 391 unstaged tracked deletions.
- `C:\Users\Dev\AppData\Local\Temp\CRM-Schema25-Docs-20261113`: 389 unstaged tracked deletions.
- `C:\Users\Dev\AppData\Local\Temp\CRMDocsFreshAcceptance-20261113-A`: 395 unstaged tracked deletions.
- `C:\Users\Dev\AppData\Local\Temp\CRMDocsGate3Continuation-20261113-A`: 396 unstaged tracked deletions.

The deleted paths span nearly the full checked-out trees: `GoGreenMonthlyDrafts/`, `docs/`, `tools/`, `tests/`, `Data/`, `Database/`, `scripts/`, and root project files. This is consistent with temporary worktree content having been externally removed while the Git registrations remain. No cleanup or repair was attempted.

## December 8–9 source provenance

The apparent conflict between older statements about six uncommitted R5 files and the current clean manual-layout checkout is explained by the commit history:

- `88543fc603090eae77acea94dc4875fb0dca11c7` (December 8) committed the previously uncommitted six reviewed R5 UI files plus the authorized ReportWriter containment work.
- `71a4b3f1c3841c9086e551a1323da9633d6d775e` added documentation only.
- `4047011e712071ef3c7a38a302df42c568767bf6` added the December 9 Designer-consolidation handoff only. Its application source tree is therefore the clean post-`88543fc` R5 baseline.
- The designated R5 branch then received documentation-only commits `0608f3b`, `7c62025`, and `f322516`. A tree comparison from `71a4b3f` to `f322516` changes only `HANDOFF.md` and two December 9 investigation documents; application source remains identical until the detached worktree's uncommitted changes are applied.
- Locally present `origin/codex/crm-22-1-contact-method-phase1-20261203` points to `f322516417fb161fb33f9df0d48e8e81595a52f6`. The local named branch checked out in `Weekly-Logger-Search-Application-Daily-Staging-20261204` remains at the older clean `7894f1a...`; the operational December 9 source work is in the detached worktree, not that clean staging checkout.

## December 9 shared-note evidence

The checked-out shared repository at `C:\Users\Dev\source\repos\DarkPiglet` is stale and dirty: local `main` is ahead 1 and behind the locally present `origin/main` by 491 commits; `Shared Notes/Handoff.md` is modified and `Test/` is untracked. The working copy of `Shared Notes/Handoff.md` ends at November 11 and therefore does not contain December 9.

The local remote-tracking commit `a548bc845c73266fe8fee5bd5b9f54e956a4754b` (December 9 at 19:27:10 local) does contain the authoritative entry titled `CRM 22.1 R5 DESIGNER RECOVERY COMPLETE; SOURCE UNCOMMITTED; STOP FOR ROB`. It says:

- Work started from `7c620253cc93e9e6223c49d09f4f741eabfbcf44` with required source ancestor `88543fc603090eae77acea94dc4875fb0dca11c7`.
- The older 328-change workspace and structural-reference worktree were protected.
- Operational source and focused tests were intentionally uncommitted.
- Fixed Site Information controls received explicit Designer serialization.
- Dynamic Contact cards remained dynamic; lower-row labels and geometry were corrected in code.
- Release build, 17 focused tests, and simulated scaling passed; `git diff --check` passed at that recorded checkpoint.
- Actual 125%/150% Windows scaling and broad persistence/Monthly Drafts testing were not run.

The corresponding committed result at `docs/investigations/2026-12-09-crm221-r5-main-form-designer-recovery-result.md` on `f322516` lists the tracked source/test changes at publication time as `CRM.vbproj`, `ContactCardsEditor.vb`, `Form1.Designer.vb`, `SiteInformationEditor.vb`, and two focused test files, with three untracked source/resource files. It explicitly states that the in-memory Form1 Designer buffer was dirty on load but was not saved and that disk status had no additional tracked change. In particular, it did not list `Form1.resx` as modified.

## Designer-managed versus code-generated controls

### Clean committed R5 baseline

`Form1.Designer.vb` owns the fixed main-form surface and constructs its controls in `InitializeComponent`, including:

- Company controls: company selector, customer number, salesperson, territory number, Company Notes, and Company action buttons.
- Fixed Site controls: site selector, alias, street, city, state/province, postal code, country, Site Notes label/panel/editor, and the composite `siteInformationEditor`.
- The composite `contactCardsEditor` instance.
- The custom `dgvSites` site grid and other fixed panels, menus, status/footer controls, and history controls.

The clean file explicitly constructs `siteInformationEditor` (line 66), `contactCardsEditor` (line 85), and `dgvSites` (line 107), adds the first two to `grpSite`, and adds `dgvSites` to `SplitContainer1.Panel1`.

Before the December 9 recovery, `SiteInformationEditor.vb` itself was mixed ownership: Form1 owned one composite instance in the Designer, but the composite's internal eight fixed fields were generated in code. Its constructor built a `TableLayoutPanel` and called helper methods that created labels, nullable date pickers, combo boxes, and field panels at runtime. These internal controls were fixed in count and meaning but were not individually selectable in the Visual Studio Designer.

`ContactCardsEditor.vb` is intentionally runtime-generated below the composite level:

- The editor creates its toolbar, add button, summary label, and cards panel in code.
- `RefreshCards` destroys/recreates a `ContactCard` per current data row.
- Each `ContactCard` creates Name, Title, Email, Office, Mobile, Last Interaction, Salesforce, Notes, Delete, and Actions controls and their labels at runtime.
- This is appropriate for a repeating, data-dependent control set. Moving these per-row controls into Form1 Designer would be a design error.

`dgvSites` is a Designer-owned control instance whose rows are populated dynamically. Row generation is data-driven; the grid instance and its layout should remain Designer-owned.

### Intended December 9 recovery

The uncommitted recovery separates the Site editor correctly in concept:

- `SiteInformationEditor.vb` becomes code-behind and calls `InitializeComponent()`.
- New `SiteInformationEditor.Designer.vb` serializes the root layout plus eight field panels, eight labels, six nullable date pickers, and two complete-border combo boxes.
- New `SiteInformationControls.vb` contains reusable custom control behavior formerly embedded in `SiteInformationEditor.vb`.
- `SiteInformationEditor.resx` is the generated resource companion.
- Contact cards remain generated by `ContactCardsEditor.vb`; only layout geometry/tests changed.

This distinction matches the December 9 shared note: fixed Site fields are justified Designer-managed controls, while repeating Contact cards remain code-generated.

### Current post-report Designer state

The current uncommitted `Form1.Designer.vb` is materially different from both the clean baseline and the state described by the result:

- It still declares `dgvSites`, `siteInformationEditor`, and `contactCardsEditor` at the bottom of the partial class.
- It contains no `New SiteCardGrid`, `New SiteInformationEditor`, or `New ContactCardsEditor` assignment.
- It contains no `Controls.Add(...)` for those three objects and no property initialization block for them.
- `Form1.vb` does not create replacements. Its first normal-load uses include `contactCardsEditor.DataSource = bsContacts` (line 175), followed by extensive `dgvSites` and `siteInformationEditor` use.

Therefore the current file leaves all three fields as `Nothing`. A normal code path is expected to throw on dereference before the intended UI can function. This is a static source conclusion; no build or runtime test was performed.

`Form1.resx` is also now modified. Its current diff removes `UserAddedColumn` metadata for six Site grid columns and adds metadata for `colReceiving`. This is characteristic of Designer reserialization, but the reason and runtime consequence have not been tested.

## Evidence about the later uncommitted Designer rewrite

Verified chronology:

- Result commit `f322516`: December 9, 19:27:14 local.
- Shared-note commit `a548bc8`: December 9, 19:27:10 local.
- Current file timestamps:
  - `SiteInformationEditor.Designer.vb`: 22:48:24.694 local.
  - `Form1.Designer.vb`: 22:48:24.734 local.
  - `SiteInformationEditor.resx`: 22:48:24.748 local.
  - `Form1.resx`: 22:48:25.256 local.

The near-identical timestamps, the added `Form1.resx` diff, removal/reordering of Designer metadata, and loss of custom-control initialization constitute strong evidence of one later coordinated Designer serialization/save. They also explain why the current `git diff --check` and file list conflict with the report while allowing the report to have been accurate at publication time.

Unverified details:

- Which user/process saved the files.
- Whether Visual Studio showed a Designer load error, missing assembly, partial component tray, or warning banner at 22:48.
- Whether the three controls disappeared from the design surface before save or were removed during serialization.
- The exact byte content of the intended recovery immediately before the later save. It was never committed or preserved as a post-change patch/hash. The `.test-results/private-snapshots/...-prechange` directory contains the baseline, not the completed pre-save recovery.
- Whether a recoverable Visual Studio backup, AutoRecover file, editor undo buffer, Windows Previous Version, or filesystem snapshot exists.

## Findings and confidence

1. **Verified — current worktree risk:** The present detached Designer-recovery worktree is not a safe source candidate because its main Designer omits construction and parenting of three required custom controls.
2. **Verified — mixed control ownership was real:** Before recovery, Form1's fixed controls and composite instances were Designer-managed, SiteInformationEditor internally generated eight fixed controls in code, and ContactCardsEditor generated repeating cards in code.
3. **Verified — the December 9 conversion direction was conceptually sound:** Moving only the eight fixed Site fields into their own Designer file while keeping dynamic Contact cards in code matches their lifecycle.
4. **High confidence inference — post-report Designer save caused current drift:** Synchronized timestamps and serialization diffs support this. Git does not prove the exact Visual Studio state or human action.
5. **Verified — earlier six-file R5 work is not currently uncommitted in the clean manual-layout checkout:** it was committed in `88543fc`. The newer December 9 recovery work is the uncommitted layer.
6. **Inconclusive — exact intended December 9 final source:** no committed source, post-change patch, or file hashes were recorded. The report and render evidence establish intent/results but cannot reconstruct every byte.

## Recommended next action

Do not commit, push, build from, or manually continue editing the current detached Designer-recovery worktree.

Request explicit authorization for one controlled recovery pass that preserves the dirty worktree untouched and uses the clean `4047011` / `71a4b3f` source tree as the recovery baseline. Before any implementation:

1. Capture a byte-for-byte patch and hashes of the current dirty source/test files and search non-destructively for Visual Studio/Windows recovery copies from before 22:48.
2. If a trustworthy pre-save recovery copy exists, compare it against the clean baseline and the current dirty state before adopting anything.
3. If none exists, reconstruct only the reviewed December 9 intent: retain clean Form1 construction/parenting for `dgvSites`, `siteInformationEditor`, and `contactCardsEditor`; reapply the fixed SiteInformationEditor Designer split and the narrowly documented geometry/test changes; keep Contact cards dynamic.
4. Gate the reconstruction on `git diff --check`, exact control-inventory assertions, a clean Release build, Visual Studio Designer load/save/reload without file loss, startup/main-form smoke, and focused Site/Contact tests. Stop if saving the Designer again removes any custom control or changes unrelated resources.

This is the smallest path that preserves evidence, avoids guessing at the corrupted Designer serialization, and does not risk the older 328-change workspace. It requires separate authorization; no recovery action was taken in this investigation.

## Documentation and mutation record

- Application source files changed by this investigation: none.
- Existing project/shared handoff files changed: none.
- Branch/index/commit/remote operations: none.
- New document requested by the user: this Markdown report only, to be copied into the existing `Shared Notes` documentation area and left uncommitted.
