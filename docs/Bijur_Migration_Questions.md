# Bijur Sugar → Salesforce migration: question log

Questions raised during the Bijur migration, with the current answer and who still needs to weigh in.
Data figures come from the Sugar export dated Nov 18, 2026.

## 1. Which accounts do we import? Is it all of them?

**Asked:** Dec 20, 2026 by Nick
**Status:** Proposed answer; needs Fran to confirm the cut-off

**Answer:** No. Fran's scope (Productive #34, Dec 18) is to import only accounts that **don't already exist in Salesforce**, prioritizing those with **recent activity or open opportunities**.

Proposed rule:
1. Keep a Sugar account if it has **activity in the last 2 years** (order, quote, opportunity, meeting, note or email) **or an open opportunity**.
2. Match what's kept against existing Descase accounts (name + address). Matches are linked or merged into the existing parent/child structure, not imported.
3. Import only the unmatched ones.

By Sugar account type (7,877 accounts in total):

| Sugar account type | Total | Active in last 2 yrs | With open opp | No activity ever | Kept by the rule |
|---|---|---|---|---|---|
| User (end customer) | 5,622 | 986 | 44 | 2,974 | 986 |
| Export Distributor | 1,056 | 331 | 45 | 561 | 331 |
| Catalog House | 511 | 340 | 16 | 13 | 340 |
| OEM | 330 | 173 | 12 | 72 | 173 |
| Supplier | 223 | 0 | 0 | 218 | 0 |
| Reseller | 76 | 16 | 7 | 15 | 16 |
| Partner Distributor | 51 | 14 | 2 | 9 | 14 |
| Service Org. / US Government / House / blank | 8 | 0 | 0 | 0 | 0 |
| **Total** | **7,877** | **1,860** | **126** | **3,862** | **1,860** |

- Every account with an open opportunity also has activity in the last 2 years, so the 2-year rule already covers them.
- **Suppliers** (223) are vendors, not customers. Recommend leaving them out entirely.
- If Fran's ~80% overlap estimate holds, roughly **370 accounts** would actually be created. The rest link to existing Descase accounts.
- Account type has to map to Descase's record types and Type values: User → End User, the distributor types → Distributor, and OEM, Catalog House and National MRO still need a decision.

**Open for Fran:**
- [ ] Is 2 years the right cut-off, or should it be 1 or 3?
- [ ] Confirm Suppliers are excluded.
- [ ] Which Descase record type and Type should OEM, Catalog House and Reseller accounts use?

## Other open questions (from earlier work)

| # | Question | For | Status |
|---|---|---|---|
| 2 | Do the 8 reps who own open opportunities get Salesforce users? **Answered Dec 21 (Fran):** yes for 7: Jon Heath, Ryan McLane, Kevin Kayser, Rob Myers, Dave Shreve, Paul Connop, Ryan Steves, using the new @bdi-timken.com email format (e.g. kliekweg@bdi-timken.com). Salesforce has 9 free Salesforce licenses (65 total, 56 used). Still open: Kevin Liekweg (3 open opps) wasn't on the list; which profile and role the Bijur reps get; confirm each rep's new email. | Fran | Answered (see #16) |
| 3 | Who owns records of departed Sugar users (Gonzo Cabral, John De Maarten, etc.) and the 999 accounts on the Sugar "admin" login? **Dec 21 (Fran):** Justin will not own any accounts. She has asked Bijur for a territory list of the sales reps to assign accounts and opportunities; timing unknown because of holidays. | Fran | Waiting on Bijur territory list |
| 4 | 69 open opportunities are past their expected close date: migrate as-is, update dates, or close them? | Fran | Open |
| 5 | Final list of BDI / Bijur product categories for the brand-dependent product picklist on Opportunity. | Fran / Bijur | Open |
| 6 | Confirm out of scope: Bookings (ERP order lines), quality modules (RMA, CAPA, DMR/MRB), leads, quotes, notes, attachments, closed opportunities. | Fran | Open |
| 7 | Duplicate rules ("Alert" on Account and both Contact rules) would reject API inserts that look like duplicates. **Decided Dec 23:** the import uses the API allow-save setting (rules stay active; offline duplicate check already done), tested on ~5 records first. Separately, #31 New Account flow fix (Option B: "Bypass Duplicate Rule" checkbox, rule skips flow-created records, fault paths on all 8 create steps) deployed Dec 23 (field + rule condition live; flow v12 activated Dec 23). | Nick | Done |
| 9 | Which Salesforce fields need to be created? See `Bijur_Sugar_Field_Inventory.xlsx`: about 12 new fields (Account: Bijur Customer Number, Invoice/Payment, AR Balance, Territory Code; Opportunity: Brand, Product Family, Materials Presented, App Eng. Quote #, Actual Close Date, Annual Potential, Expected Annually; Contact: Portal Application) plus 5 to confirm against existing fields. | Nick / Fran | Proposed (Dec 21) |
| 10 | Confirm which "create" fields Bijur actually wants, esp. ERP snapshots (AR Balance, Invoice/Payment, Territory Code) that go stale. | Fran | Open |
| 11 | Account matching (Dec 21, see `Bijur_Sugar_Account_Matching.xlsx`): of 1,860 in-scope accounts, 393 match an existing Salesforce account at the same site, 306 exist as a company at another location (mostly new child accounts, incl. 92 Motion branches with no Descase branch account), 76 are name-only lookalikes, 1,085 have no match. That's ~21% overlap at site level, well under Fran's 80% estimate. Bijur to review the "check" rows. | Fran / Bijur | Open |
| 12 | Bijur territory structure (Dec 21): Sugar has no territory module or region names. Territories are ERP codes: each rep's user record lists the codes they own (e.g. Ryan Steves 110-200 = Southeast; Rob Myers 390, 510-540 = West), and each account carries one code (94% filled). Regions were inferred from account states. Fran requested the reps' territory list from Bijur on Dec 21. Need from Bijur: the code-to-region/rep table from their ERP, and whether Bijur territories should map onto Descase's Team Region (Team__c) or stay separate. | Fran / Bijur | Open |
| 13 | Questions sent to Fran on Dec 21 in #34, as sent: **User setup** (1) Kevin Liekweg owns 3 open opps but wasn't on her list: give him a user, or reassign? (2) Profile and role for the Bijur reps, e.g. "Sales - NA & LATAM" and where they sit in the role hierarchy. (3) Confirm each rep's new @bdi-timken.com address before users are created (welcome email). **Opportunity fields** (4) Brand picklist: Des-Case / Bijur only with Farval and Delimon as Bijur product families, or keep all four brands? (5) Des-Case product families for the Product Family picklist. (6) Stages: map Sugar's Opening, Needs Analysis, Presentation, Commitment to existing Descase stages, or a separate record type with its own stages? (7) Map Sugar Market to Opportunity Industry instead of a new field? **Accounts** (8) Import only accounts with activity in the last 2 years or an open opp, and leave out Suppliers? Questions 4–7 block the opportunity field build. | Fran | Answered Dec 23 (see #16) |
| 14 | "Sales - NA & LATAM" profile (proposed for Bijur reps) includes Customize Application, Manage Territories and other admin permissions. Decide whether to remove them before adding 7 more users. | Nick / Fran | Open |
| 15 | Priority move (open opps first), sized Dec 22, see `Bijur_Priority_Opps_Duplicate_Check.xlsx`: 322 open opps (none already in SF), 126 accounts (40 already in SF at the same site, 40 company at another location, 5 to check, 41 new), 424 contacts on those accounts (80 likely already in SF, mostly by email; 22 to check; 322 new). 28 contacts are attached directly to open opps. Bijur to review the "check" rows. | Fran / Bijur | Open |
| 16 | **Fran's answers, Dec 23 (#34):** (1) Kevin Liekweg gets no license; his 3 opps go to the territory manager. (2) Same role hierarchy and access as the existing sales team; she prefers a new profile "Sales - TLS NA" (clone of Sales - NA & LATAM). (3) @bdi-timken.com is correct, but only office staff are active; priority is everyone in SF in January, emails can change later. (4) Brands: Des-Case and Bijur Delimon; product categories as product families; Des-Case uses its existing product amount fields, with Lube Rooms split out as its own category. (5) Keep Des-Case stages; map Bijur stages onto them. (6) Use existing market/industry values; add only missing Bijur ones; no new field. (7) Import only accounts with activity in the last 2 years; parent/child matching to existing SF parents is the top priority. Territory list received (state/province to Bijur rep; AK, HI and Mexico have no Bijur rep). | Fran | Answered |
| 17 | Des-Case "product families" are amount fields on Opportunity (Breather, Connected Breather, Flowguard/TC/VAC/Lube Room, VOA, Filtration, OLU/GOLU/BPU, Condition Monitoring, SPL, Mini/Maxi VAC, Varnish Removal, Services), summed by the Total Amount formula, not a picklist. Decide how Bijur families fit: mirror with Bijur amount fields added to Total Amount, or Brand + Product Family picklists. Also: new "Lube Room Amount" field, and relabel Fluid_Amount__c to "Flowguard, TC & VAC Amount" (existing amounts can't be split). | Nick | Open |
| 18 | Opportunity owners vs Fran's territory list: of 322 open opps, 199 already match the territory rep, 65 differ (often HQ or billing addresses in another state), 58 have no usable state or are outside the US/Canada. Proposal: keep the Sugar owner, except reassign Liekweg's 3 by territory (BorgWarner NC: Ryan Steves; AGCO Hesston KS: Ryan McLane; RYASA Mexico: no rep, Fran to decide). Fran to confirm whether the 65 should follow territory. | Nick / Fran | Open |
| 19 | Product setup direction (Dec 23): Nick prefers Brand + dependent Product Family picklists on Opportunity now, moving to Products (line items) later, with no new amount fields. Asking Fran: (a) OK with picklists, one family per opp? (b) Total Amount shows $0 for opps without product amounts or a synced quote; change it to fall back to Amount? | Fran | Asking Fran |
| 20 | Territories (Dec 27): Descase runs its own territory engine (Territory__c + Territory_Area__c by country, state and zip). The Account flow "Account_Territory_Management" runs on create and on billing address change, and sets Owner (to the territory's Sales User), Inside Sales Specialist, Team Region and Territory. So imported accounts would get the Des-Case RSM as owner automatically. Bijur rep boundaries don't line up with Des-Case territories (e.g. NA10-Northeast spans 3 Bijur reps). Proposal: add a Brand on Territory__c, 7 Bijur territories with State/Province areas from Fran's list, a "Bijur Rep" (and Bijur Territory) field on Account filled by the same flow without touching Owner. Open: who owns Bijur-only accounts (Des-Case RSM via the flow, or Bijur rep); does GVBK need the same later? Account and Opportunity sharing is Public Read/Write, so visibility isn't a blocker.  **Decided Dec 27 (Nick):** net-new Bijur accounts are owned by the Bijur rep. Assumed: accounts already in SF keep their Des-Case owner, with the Bijur rep in the new Bijur Rep field. | Nick / Fran | Ownership decided; design to confirm |
| 21 | Sent to Fran Dec 27 with context (`Questions_for_Fran_Dec27.txt`): products as picklists + Total Amount fallback (#19); stage map (Opening→Discovery, Needs Analysis→Diagnose, Presentation→New Project, Commitment→Prototype/Commitment); market map incl. new "Machine Tool" value; keep Sugar opp owners, move Liekweg's 3, RYASA owner?; account ownership (#20); 69 past-due opps (suggest move close date); Sales - TLS NA profile without admin perms, users on current emails; Bijur account fields (keep Customer Number and Payment Terms). Revised estimate 52-72 h remaining in `Bijur_Migration_Work_Plan.docx`. | Fran | Waiting on Fran |
| 22 | Fresh Sugar export before loading (Dec 27): request a new full Sugar backup (same type as Nov 18) through Justin about a week before the pilot load (week of Jan 4), then re-run matching and duplicate checks on it (ticket 7). Final catch-up of changes after that export happens at cutover (ticket 11). | Nick / Justin | Planned |
| 23 | Sandbox first (Dec 27): build all changes and run the full priority test import in a sandbox, then promote to production (ticket 0). Nick is refreshing the nvastano sandbox; it is a Developer sandbox with no records, so the test import can't check matching against existing accounts unless a Partial Copy (e.g. AleysianPC) is used. Territory work also corrected: all three territory flows (Account Territory Management, Account Territory Recalculation, Lead Territory Management) get a Brand filter before any Bijur territory areas are created. | Nick | In progress |
| 24 | Hidden columns in Fran's territory list (Dec 27): the Des-Case RSM/ISS columns differ from Salesforce territories in 6 states. IN, KY, OH: list says Kevin Bilinski, but Salesforce has them in NA10 (Peter Martin), and Kevin owns no territory. AK: list says David Pahl / Morgan Blanchard (NA40 West), but Salesforce has it in NA50 (Cindy Moblo / Amy Watson). HI: list says David Pahl, but Salesforce has no HI area, so HI accounts get no territory. Is the list the new target, so Des-Case territories change too, or is Salesforce right? The list also has a third brand, GVBK (one rep for all US and Canada, not a Salesforce user): is GVBK in scope? Other differences are spelling only. | Fran | Open |
| 8 | Live Sugar API access for a final delta pull (needs an API user without login code). | Nick / Justin | Deferred |
