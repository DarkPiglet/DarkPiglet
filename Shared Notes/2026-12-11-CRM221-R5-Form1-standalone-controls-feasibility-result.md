# CRM 22.1 R5 Form1 standalone-controls feasibility result

**Assignment:** `CRM221-R5-FORM1-STANDALONE-FEASIBILITY-20261211`
**Date:** December 11, 2026 (America/Los_Angeles)
**Outcome:** **STANDALONE FIXED CONTROLS ARE FEASIBLE BY STATIC ANALYSIS; TARGETED MIGRATION (OPTION B) IS PREFERRED; IMPLEMENTATION AND DESIGNER ACCEPTANCE ARE NOT AUTHORIZED OR TESTED.**

## Scope and verified identities

This execution performed read-only source, Git, dependency, and Designer-evidence inspection. It did not edit application/test source, open or save a Visual Studio Designer, create or run a proof of concept, build, run tests, launch CRM, access a database, create a branch/worktree, package, deploy, or use an external integration.

- Authoritative shared assignment: `DarkPiglet/DarkPiglet` `main` at `bc5215198ed84e569cec67957eae5e2a05595c4a`.
- Designated project branch: `crm-22.1-r5-manual-layout-fixes`.
- Clean application baseline: `4047011e712071ef3c7a38a302df42c568767bf6` in `C:\Users\Dev\Documents\GitHub\CRM-22.1-R5-Layout-Fixes`.
- Fetched project branch head before this report: `6235a6500f140fdd603694ce7ccb685a7507bd43`; its only change from `4047011` is the December 10 documentation handoff. All application, test, project, and resource files are identical.
- Protected recovered copy: detached `4047011` at `C:\Users\Dev\.codex\visualizations\2026\12\11\01a26405-f3e8-7fb0-9249-f196bae8f310\crm-r5-designer-recovery-20261210`.
- The recovered copy remains dirty only with the previously reported Designer-recovery source/tests, its handoff, three new Site Information files, and `.test-results`; `git diff --check` still passes. This investigation changed none of it.

The current recovery result was read in full. It reports fresh Release builds (CRM 0 warnings/errors; UI tests 3 pre-existing warnings/0 errors), 17/17 focused tests, and a successful Site Information child-Designer save/reopen. Those are **reported prior results**, not rerun results from this investigation.

## Decision

Rob's eight fixed Site Information fields can be made individually selectable on Form1 without converting either dynamic card system. The smallest route that actually satisfies the requirement is **Option B: move only the six fixed nullable date controls, two fixed dropdowns, and their labels into `Form1.Designer.vb` while retaining their existing behavior and stable control names**.

That conclusion is static feasibility, not Designer proof. The unresolved Visual Studio 2026 Form1 serializer failure removed three unrelated application-defined custom control instances together. A disposable proof of concept must establish that the eight lightweight custom controls can survive actual Form1 load/save/close/reopen before any production migration is approved.

## Current dependency map

### Form1 integration points

The committed baseline owns one `siteInformationEditor` instance in `Form1.Designer.vb` (construction line 66, parenting line 370, properties lines 563–569, declaration line 1356). `Form1.vb` uses its public API as follows:

- `ClearValues`: lines 503, 2259, and 2395.
- `SetValues`: lines 543–547 after Form1 display normalization.
- `EditorValueChanged`: line 1445, routed to `MarkDirty`.
- `IsReadOnly`: line 1673, controlled by Site edit mode.
- `Receiving` and `PreferredCarrier`: lines 1753–1754, passed into site create/update.
- Six date-text getters: lines 1841–1846, mapped to `SetLatestSiteActivity` within the existing repository batch.

The composite API is internal to the CRM UI; no external package contract was found. A targeted migration may replace it with small private Form1 helpers or a nonvisual adapter, but it must preserve the same loading suppression and one-change notification behavior.

### Fixed-field behavior and persistence

| Label | Stable control name | Current type | Load / clear semantics | Persistence path |
|---|---|---|---|---|
| Last Follow Up | `dtpLastFollowUp` | `NullableDatePicker` | `MM/dd/yyyy`; blank is unchecked; clear `""` | current `FollowUp` Activity, via `SetLatestSiteActivity` |
| Last Pickup | `dtpLastPickup` | `NullableDatePicker` | same nullable-date behavior | current `Pickup` Activity |
| Receiving | `cmbReceiving` | `CompleteBorderComboBox` | `Boxes`/`Labels`; unknown/blank display normalizes to `Labels`; clear defaults `Labels` | `RecycleProgramProfile.SupplyMode` |
| Preferred Carrier | `cmbPreferredCarrier` | `CompleteBorderComboBox` | `FedEx`/`UPS`; unknown/blank display normalizes to `FedEx`; clear defaults `FedEx` | `RecycleProgramProfile.PreferredCarrier` |
| Last Box Order | `dtpLastBoxOrder` | `NullableDatePicker` | same nullable-date behavior | current `BoxOrder` Activity |
| Last Return | `dtpLastReturn` | `NullableDatePicker` | same nullable-date behavior | current `Return` Activity |
| Last Ship Label | `dtpLastShippingLabel` | `NullableDatePicker` | same nullable-date behavior | current `ShippingLabel` Activity |
| Posters Sent | `dtpPostersSent` | `NullableDatePicker` | same nullable-date behavior | current `PostersSent` Activity |

`NullableDatePicker` is not behaviorally interchangeable with an ordinary `DateTimePicker`: it uses a checkbox plus blank custom format, exposes non-serialized `DateText`, accepts typed/calendar values, clears with Delete/Backspace, and suppresses dirty notifications during programmatic loads. `IsReadOnly` disables all eight controls and removes them from tab navigation. The recovery Designer orders them 0–7 in the table's visual sequence.

The dropdown repositories enforce the same domains: Receiving is `Boxes` or `Labels` (blank becomes `Labels`); Preferred Carrier is `FedEx` or `UPS`. The six dates are derived from the latest non-superseded typed Activity rows rather than columns on `Site`. Clearing a date calls `SetLatestSiteActivity(..., Nothing, ...)`; it must not be converted to an arbitrary date or empty database string.

One visual implementation difference remains decision evidence, not a choice made here: the clean baseline custom controls draw complete borders in `WndProc`, while the protected recovery uses the lighter `FlatStyle.Standard` combo and removes the manual date/combo border drawing. A future migration must start from the source Rob accepts and preserve its approved border result; this investigation does not select between those variants.

### Dynamic systems that remain code-generated

- `dgvSites` is a fixed Designer-owned `SiteCardGrid` host. Its rows remain data-driven. `FormatRow` calculates row height; `OnCellPainting` renders company/site cards; Form1 supplies records, tags, selection, and reload behavior. No migration of rows/cards is justified.
- `contactCardsEditor` is a fixed Designer-owned host. Its constructor builds the toolbar and scrolling panel; `RefreshCards` disposes/recreates one `ContactCard` per `BindingSource` row; each card creates its fields, bindings, and events in code. Form1 relies on `DataSource`, `IsReadOnly`, selection/focus/search, validation, and four public events. Static Designer Contact cards would break the data-dependent lifecycle.

No production change to `SiteCardGrid.vb` or `ContactCardsEditor.vb` is required for the standalone-field objective.

## Form1 serializer evidence

### Verified

- The recovered main form loads in Visual Studio 2026, but one save reproducibly caused 411 changed lines across `Form1.Designer.vb`/`Form1.resx`, trailing whitespace, and removal of construction and parent links for `dgvSites`, `siteInformationEditor`, and `contactCardsEditor`.
- The save-induced delta was reversed and the pre-save hashes restored. The main-form save/close/reopen gate remains **PENDING**, not PASS.
- The Site Information child Designer loaded, exposed all eight controls, saved without a hash change, closed, and reopened intact.
- The three lost Form1 instances are unrelated custom types (`DataGridView` subclass and two `UserControl` subclasses). All have parameterless constructors and no custom Designer class/toolbox metadata.
- `SiteInformationEditor` becoming a partial class with a companion resx is not sufficient to explain the Form1 failure: its own child Designer save passed, while all three Form1 custom instances disappeared together.

### Evidence-supported

- The failure is at least Form1-context/design-host specific, not proof that the eight fields or partial-class split are inherently unserializable.
- A shared design-time type-resolution/assembly/cache/toolbox problem is more consistent with all three custom types vanishing together than a defect unique to `SiteInformationEditor`.
- The 411-line Designer/resx churn and `UserAddedColumn` metadata changes also support a Visual Studio version/design-host serialization issue in the large legacy Form1 surface.

### Hypotheses requiring a discriminating test

- Visual Studio 2026 loaded a stale or incomplete design-time assembly, toolbox cache, or project evaluation and therefore could not materialize same-project custom controls.
- One or more runtime-heavy constructors are not design-host safe; this is less convincing for the very small `SiteCardGrid`, but has not been ruled out.
- Form1 complexity, legacy resx/DataGridView metadata, or a VS2026 serializer defect triggers the omission only on the large form.
- Ownership/parenting may be a symptom rather than a cause: the generated file removed both construction and parenting, suggesting the design surface did not retain the instances at serialization time.

No Designer error banner/log, type-load exception, design-time assembly trace, or compatible-environment comparison was preserved. Root cause is therefore **NOT PROVEN**.

## Alternatives

| Option | Meets direct Form1 editing? | Likely files | Risk / cost | Decision |
|---|---:|---|---|---|
| A. Repair serializer while retaining composite editor | No; fields remain inside the child Designer | design-time metadata/attributes, possibly `CRM.vbproj`, Form1 Designer/resx | Smallest source change but misses Rob's clarified requirement; serializer cause still unknown | Do not choose as the requirement solution; useful only as diagnostic evidence |
| B. Move only eight fixed fields to Form1 | Yes | `Form1.Designer.vb`, narrowly `Form1.resx`, `Form1.vb`, `SiteInformationControls.vb` (or equivalent split), `CRM.vbproj`, Site Information files/tests | Moderate and bounded; requires API compatibility and Designer proof | **Preferred** |
| C. Rebuild all fixed Form1 layout from a clean Form | Yes | nearly all Form1 Designer/resx ownership plus extensive wiring verification | High regression burden across names, parenting, z-order, anchors, tab order, resources, events, bindings, and 100/125/150% layout | Not justified unless B fails with evidence |

For Option B, `Form1.Designer.vb` should own eight labels and eight control instances directly. `Form1.vb` should use a small private compatibility layer for set/clear/read-only/value access and dirty suppression so persistence code remains structurally unchanged. Retain `NullableDatePicker` because Contact cards also use it. After every usage/test is migrated, the visual `SiteInformationEditor` and its Designer/resx can be removed from the project; do not leave duplicate control trees. `Form1.resx` should change only where the Designer demonstrably requires it; unrelated column metadata churn is a stop condition.

## Smallest future proof of concept — proposal only

This proof is **not authorized by this report**.

1. Create one disposable WinForms project/form using the same target framework, Visual Studio 2026 build, project style, and exact accepted `NullableDatePicker`/combo implementations.
2. Place six date controls, two dropdowns, and eight labels individually on the form. Preserve the intended stable control names and tab order.
3. Build once, then use the actual Designer to load, move/resize one date and one combo, save once, close, reopen, and save once more. Compare source/resx hashes and exact diffs after each operation.
4. Add a `SiteCardGrid` host and repeat. Then add a `ContactCardsEditor` host and repeat. Add one host at a time so the first failing type/context is identifiable.
5. If the minimal form passes, repeat only the smallest same-project/partial-class configuration needed to distinguish external control-library loading from same-project control loading.

Stop immediately on a missing construction/parent link, duplicate control tree, unrelated resx/Designer churn, trailing-whitespace rewrite, Designer load warning/type error, or a change that cannot be attributed to the deliberate move/resize. Preserve the first failing before/after files and design-host diagnostics. Do not repeatedly save to repair damage.

## Required gates before any future migration can be accepted

1. Exact source/branch and clean isolated workspace verification; preserve both existing dirty Designer worktrees.
2. PoC actual Designer load/save/close/reopen PASS for the eight controls and necessary host combination.
3. Production Form1 actual Designer save/close/reopen with all constructions/parent links present and no unrelated resx/Designer churn.
4. Release build and fresh focused tests, including direct control inventory, stable names, tab/focus/disabled state, Set/Clear/default normalization, dirty suppression, and one user change notification.
5. Verified fictional isolated fixture coverage for all eight load/save/reload paths, six nullable clear paths, both dropdown domains/defaults, Activity supersession/current-value behavior, and no unrelated site/contact changes.
6. Unchanged `SiteCardGrid` painting/selection and `ContactCardsEditor` dynamic generation, bindings, events, validation, selection, and scrolling.
7. Main-form layout/navigation at actual 100%, 125%, and 150%, with Windows restored to its starting scale.
8. Git diff review proving no business-rule, schema, database, integration, package, or release change.

Existing 17/17 recovery tests and prior simulated scaling retain their recorded scope. No gate above was rerun or newly passed here. Database persistence and the Form1 Designer gate remain **NOT RUN / PENDING** for this assignment.

## Recommendation and stop

Approve, if desired, only the disposable PoC described above. If it passes, separately authorize Option B from one explicitly chosen accepted source state. Do not authorize a full Form1 rebuild unless the targeted approach fails with preserved evidence that B cannot serialize safely.

This investigation is complete. No implementation, source publication, Designer acceptance, database operation, release, or deployment is authorized. **STOP for Rob/Priya review.**
