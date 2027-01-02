# Working notes for Claude

## Saving work
- Save every deliverable (reports, spreadsheets, PDFs, Word files, drafts, question logs) in `docs/`, then commit and push it right away to the session's working branch. Don't ask first.
- Use short, descriptive commit messages.
- Never commit secrets, credentials, raw Sugar exports, or scratch files.

## Bijur Sugar → Salesforce migration
- Keep `docs/Bijur_Migration_Questions.md` up to date: add each new question when it comes up, and update its status as it's answered.

## Salesforce flows
- User-facing error text (fault screens, messages users see) never names people. Say "your system administrators" instead, e.g. "Your system administrators have been notified."
- Fault emails still go to nicholas.vastano@gmail.com and franziska.martin@descase.com; only the wording users see is generic.

## Planning
- Nick's capacity for this client is about 10 hours a week (2 hours a night, 5 nights a week). Base timelines on that, not full-time days.

## Salesforce orgs
- `descase` is production. `descase-sandbox` is the nvastano Developer sandbox (refreshed Dec 27, 2026). Test data loaded Dec 27: all 41 territories and 5,804 territory areas copied from production, plus 973 test accounts (every production account the Bijur matching found, their parents, and 300 recent US/Canada accounts). Production record IDs differ from sandbox IDs, so test load files need remapping. The scheduled flow Factors_Account_Daily_Cleanup is deactivated in the sandbox only (Dec 28); it deletes accounts created by Nick's user that have no related records. It is untouched in production.
- Build and test changes in `descase-sandbox` first, then promote to production. Production deploys still need an explicit OK.

## Before any production data load
- Confirm the Sugar ID exclusion is live in production on both Factors flows (Factors_Account_Daily_Cleanup and CON_Create_Factors_Lead_Delete_Account_Contact). Without it, contacts loaded as Nick's user become leads and are deleted, and new accounts with no related records are deleted at 03:00 UTC. See question #26.

## Nick's preferences
- When something should repeat or run on its own, build it in Zapier.
- Nick has Zapier connections for Salesforce and Microsoft Excel, but Claude's Zapier access should be Clockify only (Dec 31). Don't enable other Zapier apps here unless Nick asks; Salesforce work goes through the sf CLI.
- Time tracking: Clockify, workspace "Nick Vastano - CRM Freelancer". The only client tracked now is fh group (Des-Case), project "Salesforce Administration" (ID 6406b1c85c51f4011a551a1a, billable, $90/h). Other projects share that name, so always use this ID. Nick bills fh group every 2 weeks. Invoice reminders (invoicing Andy) and the Clockify vs Productive time comparison already run in Claude Duet, so don't set up a duplicate here.

## Timers for Des-Case work
- When Nick asks about Des-Case work, prompt him to start timers in both Clockify and Productive, unless one is already running. Only start them on his yes; stop both when he says he's done.
- Clockify: project "Salesforce Administration" (ID 6406b1c85c51f4011a551a1a), billable, description = what he's working on.
- Productive: service "IT: System Administration" (ID 3859796) in DC: Salesforce Management, on the Productive task that matches the work (e.g. #51 users, the Account fields subtask 22443705, #34 discussion with Fran). Ask which task if it isn't clear.
- When a Productive timer is running on a ticket, set that ticket's status to "In-progress" (workflow status ID 67600). Other statuses in DC: Salesforce Management: "Timeline build out" 67602, "Waiting - Client Feedback" 67606, "Complete" 67601.
- Never mark a Productive ticket Complete until Fran has reviewed the work; Nick decides when.
