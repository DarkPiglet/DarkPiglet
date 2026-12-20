# CRM remote branch removal results

December 20, 2026 · [Rob’s authorization](https://github.com/DarkPiglet/DarkPiglet/blob/b8679e7fdec279e01449bd250a15ebb67b805da3/DRACI/Handoff.md#L3-L23) · [Approved manifest and retention requirements](https://github.com/DarkPiglet/DarkPiglet/blob/b8679e7fdec279e01449bd250a15ebb67b805da3/DRACI/CRM-Five-Branch-Removal-Preflight-20261220.md#L7-L32)

**Five remote names deleted, zero blocked.** [DarkPiglet/Weekly-Logger-Search-Application](https://github.com/DarkPiglet/Weekly-Logger-Search-Application) (ID `1345649290`) went from 21 heads to 16. Every remaining head kept its original SHA, including default [master at `aed51b313311a80d33d5f52174aa56db053633a6`](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/aed51b313311a80d33d5f52174aa56db053633a6). The tag count stayed at zero. All five original commits remain reachable from master.

## Execution record

Each observed tip exactly matched its authorized lease. Times are the completed independent postchecks in UTC.

| Row | Exact remote ref | Observed and required SHA | Result | UTC | Heads left |
|---|---|---|---|---|---:|
| 23 | `refs/heads/codex/t22-m1-upgrade-audit` | [`26ceb24a77b25b4d44dabed31db1b5465d70f2b4`](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/26ceb24a77b25b4d44dabed31db1b5465d70f2b4) | PASS/DELETED | 17:20:33 | 20 |
| 20 | `refs/heads/codex/crm-test22-contact-save-integration-20261021` | [`bc537a415d2bd622b27a38f38579b4d1d7889dca`](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/bc537a415d2bd622b27a38f38579b4d1d7889dca) | PASS/DELETED | 17:20:51 | 19 |
| 19 | `refs/heads/codex/test22` | [`ae4f91f2001da3e722d5223ac6456dd2063383df`](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/ae4f91f2001da3e722d5223ac6456dd2063383df) | PASS/DELETED | 17:21:08 | 18 |
| 22 | `refs/heads/codex/t22-m2-agreement-doc-correction-20261021` | [`6301f0cb91174047f52781767492421aafe49ff3`](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/6301f0cb91174047f52781767492421aafe49ff3) | PASS/DELETED | 17:21:27 | 17 |
| 26 | `refs/heads/codex/t22-m1-semantic-verification-fix-20261022` | [`03815c673c09062fa8a1b064d31ef31f5fb7b166`](https://github.com/DarkPiglet/Weekly-Logger-Search-Application/commit/03815c673c09062fa8a1b064d31ef31f5fb7b166) | PASS/DELETED | 17:21:46 | 16 |

## Safeguards and verification

- **Before each deletion** I confirmed the published authority, repository ID, canonical URL, default branch, exact ref, full tip and complete head and tag sets. GitHub’s comparison returned each tip as its own merge base with master, with zero candidate-only commits. GitHub returned no open pull requests, releases, workflows, repository webhooks or deployments for the checked names. No matching VM process or scheduled action surfaced, and no active local Git hook was present. I reused the [document and script review](https://github.com/DarkPiglet/DarkPiglet/blob/b8679e7fdec279e01449bd250a15ebb67b805da3/DRACI/CRM-Branch-Blocked-Candidates-Verification-20261220.md#L40-L46) for the same revisions.
- **Private controls** were checked independently after the earlier REST restrictions. GitHub GraphQL with administrator visibility returned zero branch protection rules and zero rulesets including inherited ones. Each target had no matching branch protection rule and zero effective rules. The branch API also reported each unprotected. The connector could not list tags, so GitHub GraphQL and Git independently checked them. Outside automation beyond the observable systems remains unverified.
- **One ref per operation.** From the isolated Dev workspace I used Git 2.55.0.windows.3 with `--atomic`, explicit `--force-with-lease=<full-ref>:<observed-SHA>`, only `:<full-ref>` and tag following disabled against `https://github.com/DarkPiglet/Weekly-Logger-Search-Application.git`. The [prior stale-lease rejection](https://github.com/DarkPiglet/DarkPiglet/blob/b8679e7fdec279e01449bd250a15ebb67b805da3/DRACI/Handoff.md#L85) remained applicable. After each success, fresh Git and GitHub reads verified absence of the target and exact agreement on every other head and tag before proceeding.
- **Local evidence** matched before and after each operation. I checked checkout identity, local HEAD, origin, upstream configuration, tracking tip, index and path counts. SHA-256 comparisons covered path metadata (names, sizes, modification times and attributes), without hashing protected file contents. The five checkouts retained 0, 840, 3,370, 840 and 1,262 ignored files respectively in execution order. These include row 19’s 1,523 portable files and row 20’s build and test outputs. Row 22 retains the historical handoff difference and row 23 the audit checkout. Row 26 retains its diagnostic history, both trackers, detached preparation checkout, 313 untracked paths and two ignored run logs.

**Remaining consequence.** Six unchanged local upstream settings now point to retired remote names. Pulls may fail and later pushes could recreate those names. No local branch, checkout, upstream, package, database, log, test artifact or other evidence was changed. No pruning, recovery write or other cleanup occurred.

**STOP for Rob and Priya’s review.** No further action is authorized by this report.
