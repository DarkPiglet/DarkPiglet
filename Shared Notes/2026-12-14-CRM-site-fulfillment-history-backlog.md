# CRM Future To-Do — Site Fulfillment History and Return Cadence
Date captured: 2026-12-14
Status: BACKLOG ONLY — no implementation or change to tonight's CRM 22.1 acceptance scope authorized.

## User need
When an existing box-order form is encountered, Rob currently reviews the prior form to see how many boxes were sent. Example: if 20 boxes were supplied and the site has not returned material for four or five months, he may send only five next time to encourage more frequent returns. The present workflow may refuse to create a same-name order form, leading him to delete the existing file and regenerate it. Do not silently change that behavior as part of this backlog note; confirm actual version-specific behavior later.

## Desired future behavior
- Retain historical records of what was requested/sent for each company, site, and relevant contact: box quantities, shipping labels, scheduled pickups, dates, and statuses as applicable.
- Make prior orders visible in site/contact/company history, so a new order does not erase useful historical evidence.
- Use the recorded order and actual return dates to understand each site's normal cadence (monthly, every two months, quarterly, etc.).
- Eventually provide a simple report or chart of typical intervals and flag sites that are overdue relative to *their own* observed history, rather than applying the same outreach threshold to all sites.
- Distinguish requests, shipments, pickups and actual returns; orders alone do not prove units collected or returned. Avoid inferring volume from box counts without actual return data.

## Future design constraints
Investigate existing order/label/pickup/return records before adding tables. Prefer append-only dated event history with company/site keys and optional contact attribution; avoid duplicating data or overwriting historical transactions. Define cadence using actual return events where available and handle sparse history explicitly. Separate operational history from analytics/reporting. Scope and acceptance tests require a later explicit decision.

Priority: Future quality-of-life / operational analytics, after CRM 22.1 stability and adoption. No code changes, migrations, or production actions authorized.
