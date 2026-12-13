# CRM 22.1 R5 visual-alignment refinement at 100% — shared result

Date: 2026-12-13  
Assignment: `CRM221-R5-VISUAL-ALIGNMENT-REFINEMENT-100PCT-20261213`  
Repository/branch: `DarkPiglet/Weekly-Logger-Search-Application` / `crm-22.1-r5-manual-layout-fixes`  
Outcome: **READY for Rob's visual-only review in the exact open session; release/daily-use acceptance remains BLOCKED.**

Authority, repository/branch, clean starting state, approved governance/review loop and the exact controlling assignment were verified before execution. A database-free, non-Git successor preserved the exact combined Site-layout/maximized-startup lineage. Its only source/test differences are `Form1.Designer.vb`, `ContactCardsEditor.vb` and their two focused test files.

The authorized correction makes the six Site date controls and Receiving/Preferred Carrier fixed-width/right-anchored, raises affected labels clear of input borders, aligns the group's far-right edge with Site Notes, redistributes freed space to Alias/Address and adjacent fields without crossing the right group, and aligns Contact Email's writable edge with the Notes writable edge excluding its scrollbar. Existing maximized startup and normal Restore/resizing are preserved. Seed-excluded Release build passed; after the documented corrective loop the focused tests passed **7/7**.

The unique database-free package is `Z:\CRM221-R5-Test-Zips\CRM221-R5-Visual-Alignment-Refinement-20261213-1420.zip`, 56,579,711 bytes, SHA-256 `FCC006349C24F9A32CF0D367EC3CC596FC108FC3F095131576BD6C2242191DA7`. Fresh extraction matched **319/319** files with zero missing/mismatch/database/seed/PDB/settings/log entries; the Z: copy's in-place hash matches the audited local ZIP.

Distinct private schema-25 smoke and VM-03 profiles used the already authorized clean source. Each preflight had 36 tables, 25 migrations with maximum 25, integrity `ok`, zero foreign-key violations and zero sidecars. Both guarded launches opened the exact package responsive and maximized, closed normally, and passed zero-process/no-sidecar/unchanged-source/schema/integrity/FK postflight.

Actual VM-03 was **1680 × 1050**, working area/window capture **1680 × 1002**, **96 DPI / 100%**, maximized. All five targeted visual outcomes passed. A third fresh final-review profile then passed preflight and launched the same audited package. Exactly one responsive maximized CRM, PID `12680` when verified, is **OPEN for Rob**; its normal close and final-session postflight are intentionally pending.

No customer record, protected database, CRM 22.0 installation, display setting, live integration, release branch, deployment or external system was changed. Final review found no additional meaningful in-scope correction. Daily use/release remain blocked pending Rob's visual decision, normal close/postflight, VM-04 protected-data Save/Cancel, form-close stability/functional regression, actual production geometry, and subsequent release authorization. VM-06, 125%/150%, other resolutions and the historical 1920 × 1200 failure remain deferred/unresolved. CRM 22.0 stays daily.

One unrelated SDK side effect is recorded: the initial .NET 11 first-run restore installed the current user's ASP.NET Core HTTPS development certificate before first-run generation was disabled. It did not affect the CRM artifact and was not removed because cleanup was outside scope.

**Terminal stop:** leave the verified CRM review session open and stop for Rob's review.
