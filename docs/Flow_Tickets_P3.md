# Descase Flow Fixes: P3 Ticket Write-ups

These are drafts to post in Productive ("DC: Salesforce Management"). Details for every flow are in `Flow_Health_Audit.xlsx`.

P3 covers hardening and cleanup. Nothing here is failing right now, but each item lowers the chance of the next failure, or makes failures visible when they happen.

Ground rules for all tickets:
- Build and test in the sandbox first.
- Deploy only after sign-off.
- Don't deactivate or delete any screen flows for now.

---

## P3-9: Add fault paths and a standard error notification

**Problem:** 105 active flows create, update or delete records but have **no fault path**. When one of these fails:
- the user sees a raw Salesforce error,
- or the flow fails silently in the background.

The only record is Salesforce's generic error email to the admin.

**Evidence:** In the All Flows sheet, the No_Fault_Risk column ranks the flows:
- **High:** screen flows. Users see the raw error.
- **Medium:** record-triggered flows on busy objects (Case, Opportunity, Lead, Account, Quote, Email).
- **Low:** everything else.

**Impact:** Users get confusing errors and lose data they entered. Background failures can go unnoticed.

**Proposed fix:**
1. Build one reusable autolaunched subflow, "Flow Error Handler". It takes the flow name, record ID and fault message.
   - It emails the admin, or a small group.
   - Optionally, it logs the error to a custom object for reporting.
2. Roll it out in batches:
   - Start with the High-tier screen flows. Their fault path shows the user a friendly error screen and calls the handler.
   - Then do the Medium-tier record-triggered flows, one batch per object.
3. Treat each batch as its own sub-ticket, so it can be tested and deployed separately.

**Test:** For each batch, force a failure in the sandbox, for example with a validation rule. Confirm the friendly message appears and the admin notification arrives.

**Rollback:** Reactivate the previous version of each flow in the batch.

---

## P3-10: Replace hardcoded users with queues or Custom Metadata

**Problem:** About 12 flows have specific user IDs written directly into their logic. That covers 9 users, including Tom Fistrovich, Andrew Fritts, Fran, Rebecca and Jarrod. When someone leaves or changes role, these flows break or send work to the wrong person. This is the root cause of P1-1.

**Evidence:** The Flags column in the All Flows sheet lists the hardcoded user, queue and record type IDs for each flow.

**Impact:** Work goes to inactive users, or flows fail with an owner error. Any change of owner needs a flow edit and a deploy.

**Proposed fix:**
- **Ownership** (for example, case owner): use a queue.
- **Notification or approval routing:** a Custom Metadata type such as "Flow Routing" (key → user or queue), so admins can change it without editing the flow.
- Replace the hardcoded IDs in each flow, starting with flows that use users who might leave soon.

**Decisions (TBD):** Which queue or person owns each routing.

**Test:** For each updated flow, run the path that used the hardcoded user and confirm the right queue or person gets the work.

**Rollback:** Reactivate the previous version of each flow.

---

## P3-11: New_Opportunity_v1_2 references an inactive record type

**Problem:** The active version (v23) of New_Opportunity_v1_2 still uses the inactive Subscription Opportunity record type on one path.

**Findings:** No Lightning page, quick action, button or subflow launches this flow. It appears to have been replaced by New_Opportunity_v1_3.

**Decision:** **Leave as-is for now.** We aren't deactivating or deleting screen flows at this stage. Revisit when we review unused screen flows, after checking Apex, LWC and Experience Cloud references.

---

## P3-12: Upgrade API version on two old flows

**Problem:** New_Opportunity_v1_3 and Close_Opportunity_Portion run on API version 49. Newer versions change some flow behavior, for example how null values and record updates are handled. Running far behind adds risk when Salesforce retires old versions.

**Impact:** Small today. The risk grows with each Salesforce release.

**Proposed fix:**
1. Open each flow in the sandbox and save it as a new version on the current API version.
2. Review the warnings Flow Builder shows.
3. Run a regression test.

**Test:**
- New_Opportunity_v1_3: create an opportunity through the flow for each record type and path.
- Close_Opportunity_Portion: run the close path.
- For both, compare the results with production behavior.

**Rollback:** Reactivate the previous version.

---

## P3-13: Delete unused flow drafts and old versions

**Problem:** Leftovers in the org make the flow list harder to manage, and can be activated by mistake.

**Scope:**
- Drafts that are invalid and won't save: Case_Support, QLI_Call_For_Quote_Count_On_Save, QLI_Call_For_Quote_Count_On_Delete.
- Flows with no active version: the territory recalculation pair and EMAILMSG_Update_Inbound_Email_Message.
- Old inactive versions of flows that are still active. Keep the last 2–3 versions of each for rollback.
- **Excluded:** any active screen flow. As decided, we're not deactivating or deleting screen flows for now.

**Proposed fix:**
1. Confirm each item with the team.
2. Export the metadata as a backup in the repo.
3. Delete the items.

**Test:** After deleting, confirm the active flows still run normally and nothing references the deleted items.

**Rollback:** Redeploy from the metadata backup.

---

## P3-14: Email alerts cleanup

**Problem:** Some email alerts used by flows are set up in ways that cause failures or confusion:
- The sender settings are inconsistent.
- Some alerts send only to the record owner, so they fail with no recipients when the owner is inactive. Case 00158837 is an example.
- The services@ CC isn't applied consistently.

**Proposed fix:**
1. Review every email alert that flows call.
2. Standardize the sender, using Current User or an org-wide address, as agreed.
3. Set the services@ CC where the team expects it.
4. Add a backup recipient for alerts that go only to the owner.

**Decisions (TBD):** The standard sender address, and which alerts should copy services@.

**Test:** Trigger each changed alert in the sandbox and confirm the sender, the recipients and the CC.

**Rollback:** Restore the previous alert settings from the metadata backup.
