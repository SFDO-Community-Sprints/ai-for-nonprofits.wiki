# Headless360 Post-Sprint Summary

Oct 7, 2026 · NateRusch

## Outcome

The August 2026 virtual sprint produced everything needed to demo Salesforce Headless 360 to nonprofits: two Salesforce MCP servers, a sign-in app for Claude, two Claude skills, a six-scenario demo script, seeded test data and a connection video. We also connected Slack to Claude so the same MCP servers can be used there, as an alternative to Slackbot. The skills are built so nonprofit staff can ask Claude for donor bios and quick data answers without opening Salesforce. What is still missing is a written record of results for the six scenarios and a few fixes to the skill text, listed under open items.

## What was built

| Deliverable | What it is | Where it lives |
| --- | --- | --- |
| Salesforce Read MCP | Read-only server: soqlQuery, find, getRelatedRecords, getObjectSchema, getUserInfo, listRecentSobjectRecords | Enabled in Salesforce |
| Salesforce CRUD MCP | Same read tools plus create, update and delete; used to generate test data | Enabled in Salesforce |
| Claude\_MCP External Client App | Lets Claude sign in to Salesforce; scopes mcp\_api and refresh\_token/offline\_access; distribution state Local | Salesforce Setup |
| /donor-bio skill | Part 1 (biographical data) of the donor profile from Clarity (the Agentforce project), with a Do Not Contact check that runs first | Donor Bio Claude Skill doc |
| quick-answers skill | Plain-language counts, breakdowns and contactability questions across any object | Quick Answer Claude Skill doc |
| Demo script | Six /donor-bio scenarios | Test Plan doc |
| Test data | Eight CSV files: contacts, accounts, account-contact relationships, matching gift affiliations, group memberships, household members, gift transactions, activities | Test Data folder |
| Connection video | Connecting Claude Salesforce | Videos folder |
| Project overview | Beginner-friendly explainer of the project | Headless 360 Demystified Project Overview doc |
| Headless FAQ | Basics, skills, setup and troubleshooting questions | [Headless360 FAQ doc](https://github.com/SFDO-Community-Sprints/ai-for-nonprofits/wiki/Headless360-FAQ) |

## Slack and the new Salesforce plug-in

We connected Slack to Claude, and Claude in Slack can use the same Salesforce MCP servers. That makes it an alternative to Slackbot for asking Salesforce questions where the team already talks. It was more rigid than Slackbot, but it could use slash commands to pull our Claude skills.

The new Salesforce Claude plug-in uses the headless CRUD MCP and has 32 skills, mostly for sales tasks. It shows where this approach goes: skills that sit on top of the MCP connectors.

The /donor-bio skill builds on the donor summary from Clarity, the Agentforce project (not part of the headless work), updated to the Nonprofit Cloud data model, with a duplicate check added. When a name matches several records, it lists the candidates and waits for a choice. Once one record is chosen, it runs the Do Not Contact check and then shows the donor summary.

## Testing

The demo script covers the six situations that matter most for /donor-bio: a full record, no name given, a Do Not Contact donor, duplicate names, a sparse record and a matching gift eligible donor. Each has seeded test records, including two David Chens for the duplicate case and a donor with every optional field empty. The script covers /donor-bio only; quick-answers has no scenarios yet. We have screenshots of two runs, shown below: scenario 3 and a sample account created through the CRUD MCP. Results for the other five scenarios are not recorded here.

## What we showed

&#91;image: Claude creating a sample account in Salesforce through the CRUD MCP\]

Creating a sample account through the CRUD MCP. Claude loaded the tools, created the record and listed its fields.

&#91;image: The /donor-bio result for a Do Not Contact donor, run through the Read MCP\]

The /donor-bio skill for Robert Hargreaves, run through the Read MCP. The user said they knew he was flagged Do Not Contact and asked for the bio anyway. Claude showed the warning first, then the bio.

## What we learned

**Connecting Claude to Salesforce**

- The callback URL must be https://claude.ai/api/mcp/auth\_callback. Salesforce's own MCP setup page uses a localhost callback written for a local client such as Cursor, which produces redirect\_uri\_mismatch with Claude.
- Each org needs its own External Client App. A Consumer Key from one org returns invalid\_client\_id in another.
- Save the Policies tab, not just Settings, and allow a few minutes after creating or editing the app.
- Local External Client Apps are not copied when a sandbox is refreshed or cloned, so recreate the app afterward.

**Designing the skills**

- Safety checks come first and use fixed wording: the Do Not Contact warning runs before any donor data appears.
- The skills never guess. They ask when a name is missing or duplicated, and they say so when Salesforce can't be reached.
- No field is silently skipped. Missing data is labelled, and fields the user can't access are stated as unavailable.
- Skills are written for Nonprofit Cloud, not NPSP, so field names for affiliations, gifts, households and matching gifts need confirming in each org.

## Open items

- [ ] Update the skill file to match the working skill: it returns seven fields, including household members and interests, but the skill file lists five.
- [ ] Decide what a Do Not Contact donor should show. The test plan expects the warning and nothing else, but the Robert Hargreaves run showed the warning followed by the full bio when the user asked for it anyway, and the skill text allows both.
- [ ] Check age handling. The Robert Hargreaves run shows age 71, the test data says 69, and his birthdate of 20 November 1955 makes him 70 today.
- [ ] Add matching gift rules to the skill. Scenario 6 expects a callout, the skill file has none, and Jane Smith's test data also has a matching gift row.
- [ ] Record pass or fail for all six scenarios. Screenshots exist for scenario 3 only.
- [ ] Write test scenarios for quick-answers.
- [ ] Confirm the source of truth for gifts and affiliations in each org that uses the skills.

## Future work

Ideas for anyone who wants to pick this up:

- Write more skills that use the connectors. The new Salesforce Claude plug-in has 32 skills, mostly for sales tasks, so nonprofit-focused skills are a natural next step.
- Close the open items above, starting with test scenarios for quick-answers and a recorded run of all six /donor-bio scenarios.
- Try write actions through the CRUD MCP in a sandbox, using specific, tested skills rather than open-ended requests. The FAQ explains the trade-offs between the Read and CRUD servers.
