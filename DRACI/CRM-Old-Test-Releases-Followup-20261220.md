# CRM old test releases follow-up — December 20, 2026

**Blocked before inventory.** The saved directory listing from the [prior inventory](https://github.com/DarkPiglet/DarkPiglet/blob/124f912989f1120fb1ea556b3fea330406e73bb8/DRACI/CRM-History-Inventory-20261220.md#L7-L17) confirms that `old test releases` was absent from that scan. Under the verified Windows Dev account, `Get-Item -LiteralPath` returned “Cannot find path 'Z:\CRM\old test releases' because it does not exist.”

The [assignment](https://github.com/DarkPiglet/DarkPiglet/blob/0a6030792e1d23da8720d89794cf927f7f40a54c/DRACI/Handoff.md#L3-L15) required a stop there. No files were inspected or hashed. New evidence, duplicates and missing items in this folder remain unassessed. No other location was searched.

| Row | Remaining evidence gap |
| --- | --- |
| 12 | The original test.14 ZIP needs a trusted digest or custody record. The working database digest cannot authenticate the ZIP. |
| 29 | The synthetic ContactSave ZIP and associated records could not be checked here. The original Git commit, tree and parentage still require independent preservation and isolated verification. |
| 31 | A distinct follow-up release or test record remains unconfirmed. Both original commits, their trees and their parent link still require independent preservation and isolated verification. |

All seven holds remain in place (12, 16, 17, 18, 27, 29, 31). No Gate A pass or Gate B deletion. No recovery, cleanup or CRM changes.

**Stop for Rob and Priya.** Rob, please confirm the folder is visible to Windows Dev at the assigned path or provide the exact corrected Windows path for review.
