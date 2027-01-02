# Account Brand backfill: what fires in production (checked Jan 1, 2027)

Change: set Account Brand = "Des-Case" on all 23,459 production accounts (the only field written). Run as Nick Vastano (System Administrator) through the Bulk API.

| Automation | Fires on this update? | Why |
|---|---|---|
| ACCT_Update_Shipping_to_Match_Billing_Address (before save) | No | Runs only when the record newly meets "Same Shipping/Billing = true"; Brand doesn't change that |
| ACCT_World_Region_Assignment_APAC / Americas / EMEA (before save) | No | Run only when Team newly matches their list; Team isn't changed |
| Account_Territory_Management (after save) | No | Runs on create or when Billing Country/State/Zip changes |
| Account_Territory_Recalculation (after save) | No | Runs only when Recalculate Territory changes to true |
| Automatic_Strategic_Account_Update (after save) | No | Needs Strategic Account Manager, Vendor Status, Top 50 or Recent Activity to change |
| City_Object_Updating_Flow (after save) | No | Runs only when Billing City changes |
| Update_Recent_Activity_Date (before save) | No | Runs only when Recent Activity changes |
| Factors_Account_Daily_Cleanup (scheduled) | No | Looks at accounts created by Nick's user, not modified ones |
| dlrs_AccountTrigger (Apex) | Runs, does nothing | No DLRS rollups use Account as the child object |
| PS_Account (Rollup Helper, Apex) | Runs, does nothing | No Rollup Helper rollups or real-time objects configured |
| SSDupeCatcherAccountTrigger (Apex) | Runs, does nothing | Account scenario not deployed; update action is "Do Nothing" |
| Duplicate rule "Standard Rule for Accounts" | No | Checks on insert only (no operations on update) |
| Validation rules (state code, country code) | No | Both exempt the System Administrator profile |
| Workflow rules, outbound messages, PushTopics, Account change events | None exist | |
| Field history | No | Account Brand isn't history-tracked |

Side effects that do happen:
- Every account's Last Modified Date / Last Modified By changes to the run time and Nick. Reports, list views or syncs that look at "recently modified" accounts will see all 23,459.
- Read-only integrations that pull changed records (CRM Analytics "Insights", Einstein Activity Capture, a Microsoft Power Query refresh) will re-read those accounts. They don't write back.

Sandbox rehearsal (973 accounts, Dec 30): only Account Brand changed; owners, territory, ISS, team, type and shipping unchanged; no cases created.

Plan: snapshot owner/territory/team/type/shipping/region fields, update a 50-account test batch, compare, then the rest in batches of 2,000 with the same comparison, stopping on the first unexpected change.

## Result (Jan 1, 2027, 10:10–10:30 pm Central)
- Account Brand was switched to a multi-select (Des-Case, Bijur Delimon) before the backfill; the 50 test accounts kept Des-Case.
- 50-account test batch, then 12 batches (11 × 2,000 + 1,409): 23,459 of 23,459 accounts now include Des-Case, 0 failures.
- After every batch, all 303 snapshotted fields were compared: no field other than Account Brand changed, and no account outside the batch was modified.
- Since the start: no new cases, tasks, leads or City records, no failed Apex jobs, no contacts modified, and no Salesforce error emails.
