# Descase Flow Fixes: P1 Ticket Write-ups

These are drafts to post in Productive ("DC: Salesforce Management"). Details for every flow are in `Flow_Health_Audit.xlsx`.

Ground rules for all tickets:
- Build and test in the sandbox first.
- Deploy only after sign-off.
- Don't deactivate or delete any screen flows for now.

---

## P1-1: Opportunity Requests: requests fail or go to an inactive user

**Problem:** The active Opportunity Requests flow (v18) decides who owns each new request case:
- **Training/Consultation:** no owner is set, so every submission fails with "Owner ID cannot be blank".
- **Lube Room:** the case goes to the inactive "Technical Support" user, so nobody sees it.
- The "new Services Request" email is sent to the case owner. For cases owned by that inactive user, the email has no recipient and fails (case 00158837, Oct 6).

**Evidence:** Gavin Blyth's request failed 3 times (Dec 3 00:02 and 01:17 UTC, Dec 4 00:07 UTC). It was for a Get2Gear/Arco Kazakhstan site audit on [opportunity 006PC00000gdsBdYAI](https://descase.lightning.force.com/lightning/r/Opportunity/006PC00000gdsBdYAI/view). No case was ever created and no files were uploaded.

**Impact:**
- Training/Consultation requests can't be submitted at all.
- 4 Lube Room cases are sitting at "New" with an inactive owner (created Jun 3, Jul 6, Jul 14 and Aug 6).

**Proposed fix:**
- Replace the owner logic. Lube Room goes to the Technical Requests queue. Training/Consultation goes to an owner **TBD**.
- Make the queue the default owner for any type not listed, so a new request type can never fail this way again.
- Add a fault path on Create_Case so a failure shows the user a clear message and emails the admin.

**Decisions (TBD):**
- Who owns Training/Consultation requests?
- Should the queue members (Lourens Rhijnsburger and Josh Adkins) receive these?
- Reassign the 5 cases owned by Technical Support?
- Recreate Gavin's request by hand?

**Note:** The old Technical_Requests and Services_Request screen flows also use the inactive user, but nothing launches them. Leave them as they are for now.

**Test (sandbox):**
1. Submit each of the 3 Services types and one Technical request.
2. Confirm each case gets the right owner and the email goes out.
3. Force an error and confirm the fault message appears.

**Rollback:** Reactivate v18.

---

## P1-2: New Account flow: duplicate warning blocks users (#31)

**Problem:** The "Standard" account duplicate rule is set to only warn. Inside the New Account screen flow, though, the warning acts as a hard block, so users can't click Continue. Tencarva Salt Rock is one example.

**Impact:** Users can't create accounts that look like possible duplicates, even legitimate ones such as a new branch of an existing customer.

**Proposed fix:** Pick one of these three:
- (a) An Apex action that saves the account and lets it through despite the duplicate warning.
- (b) Change the duplicate rule's matching conditions.
- (c) Check for duplicates on a screen before saving, so the user can choose an existing account.

In every case, add fault paths so the user sees a clear message rather than a raw error.

**Test:** Create an account that matches an existing one, then one that doesn't. Confirm the duplicate warning still appears when users create accounts the normal way.

**Rollback:** Reactivate the previous flow version.

---

## P1-3: Replies to old emails reopen old closed cases (#36)

**Problem:** When an email arrives, Salesforce matches it to an existing case using the email's reply headers. The reopen flow, EMAILMSG_Re_Open_Closed_Case (v6), then reopens that case no matter how long ago it was closed. Orders sent to orders@ are landing on old cases, for example EMEA case 00158258.

**Evidence:** 31 old cases picked up orders@ emails in 21 days.

**Impact:** Orders sit on stale cases that are often owned by the wrong team, and they can be missed.

**Proposed fix:**
- If the matched case was closed more than 14 days ago, create a new case instead of reopening the old one.
- Route the new case by the To/Cc address.
- Link the new case back to the old one for reference.

**Data cleanup:** A team review of the 31 affected cases. A filed email can't be moved to another case after it arrives, so it would have to be copied or forwarded.

**Test:**
- Reply to a case closed less than 14 days ago: it should reopen.
- Reply to a case closed more than 14 days ago: a new case should be created and routed correctly.

**Rollback:** Reactivate v6.

---

## P1-4: OPP-Create Opportunity Contact Role: fails when an opportunity has no contact

**Problem:** The flow's start condition doesn't check that the opportunity has a primary contact. When there isn't one, the create step fails.

**Evidence:** Error email on Nov 2.

**Impact:** The user's opportunity save fails, or no contact role is created.

**Proposed fix:**
- Add a NOT ISBLANK check on the primary contact to the start condition.
- Add a fault path on the create step.

**Test:** Save an opportunity with a contact and one without. Confirm both save, and that only the first gets a contact role.

**Rollback:** Reactivate the previous version.
