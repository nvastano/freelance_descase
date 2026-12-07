# Descase Flow Fixes: P2 Ticket Write-ups

These are drafts to post in Productive ("DC: Salesforce Management"). Details for every flow are in `Flow_Health_Audit.xlsx`.

P2 covers recurring or occasional errors. They need fixing, but they don't block a whole process the way the P1 tickets do.

Ground rules for all tickets:
- Build and test in the sandbox first.
- Deploy only after sign-off.
- Don't deactivate or delete any screen flows for now.

---

## P2-5: CASE-Send Email for New Services Request Submitted (covered by P1-1)

**Problem:** This flow emails the case owner when a new Services Request is created. When the owner is the inactive "Technical Support" user, the email has no recipient and fails (case 00158837, Oct 6).

**Status:** The root cause is the owner logic in Opportunity Requests, so **P1-1 fixes this**. No separate build is needed.

**Optional extra:** Add a fallback recipient, such as the services@ address or the queue email, for when the owner can't receive email. Decide this when P1-1 is reviewed.

**Test:** Covered by the P1-1 test steps. Confirm the email arrives for each request type.

---

## P2-6: OPP-Create DC Contact Role: contact title too long

**Problem:** The flow copies the contact's Title (up to 128 characters) into `DC_Contact_Role__c.Contact_Title__c`, which allows only 75. If a contact has a longer title, the step fails with STRING_TOO_LONG and the whole opportunity save fails.

**Evidence:** On Sep 2, Lee Ann Forewright's opportunity save failed 5 times in 4 minutes. The contact was Scott Kliem (003PC00000UubDJYAZ), whose title is 88 characters.

**Impact:** Users can't save opportunities linked to contacts with long titles, and the error message doesn't tell them why.

**Proposed fix:** Pick one:
- (a) In the flow, use a formula, `LEFT({!Contact.Title}, 75)`, when setting the title. This is quick and needs no data model change.
- (b) Widen `Contact_Title__c` to 128 characters so it matches the standard Title field. Check whether reports or integrations depend on the field length first.

Either way, add a fault path on the create step.

**Test:** Save an opportunity with a contact whose title is longer than 75 characters, and one with a short title. Both should save and get a DC Contact Role.

**Rollback:** Reactivate the previous flow version. If the field was widened, it can stay wider.

---

## P2-7: Quote Line Item - Update Child Quote Line Discount: CPU time limit

**Problem:** This record-triggered flow runs once for each quote line. Each run calls the quote recalculation (Apex), which recalculates the **whole quote**. In a bulk edit of many lines, the quote is recalculated once per line, which hits the Apex CPU time limit and rolls back the entire edit.

**Evidence:** On Sep 16, Jacob Wright's bulk discount edit on quote 0Q0PC000006PdSX0A0 failed. Salesforce reported 1 error email covering 15 flow runs.

**Impact:** Bulk discount changes on large quotes fail completely, so users have to edit lines a few at a time.

**Proposed fix:** Recalculate once per quote instead of once per line. Options:
- (a) Move the recalculation to an asynchronous path of the flow, and skip it if the quote has already been queued for recalculation in this transaction.
- (b) Move the logic to an Apex trigger or invocable method that collects the quote IDs first, then recalculates each quote once.

Add a fault path either way.

**Test:**
1. Bulk edit discounts on a quote with 20 or more lines and confirm the edit succeeds.
2. Confirm that child line discounts and quote totals are correct.
3. Confirm that a single-line edit still works.

**Rollback:** Reactivate the previous flow version.

---

## P2-8: Contact Requests: error with a large screenshot upload

**Problem:** The Contact Requests flow sent an error on Aug 27 when a user attached a large screenshot. The error email itself was about 6 MB.

**Evidence:** One error email (Aug 27). The exact failing step hasn't been confirmed yet.

**Impact:** Requests with large attachments may fail, and the user loses what they entered.

**Proposed fix (TBD after investigation):**
1. Find the failing step and the limit that was hit, for example a file size limit or an email size limit.
2. Likely options:
   - set a maximum file size on the upload component, with a clear message to the user
   - or stop embedding the file in the email, and link to it instead
3. Add a fault path.

**Test:** Submit a request with a small file and with one over the limit. The large file should get a clear message, not a raw error.

**Rollback:** Reactivate the previous flow version.
