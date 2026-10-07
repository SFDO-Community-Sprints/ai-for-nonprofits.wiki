# Headless360 FAQ

Oct 7, 2026 · @NateRusch

## The basics

**What does "headless" mean in this project?** People work with Salesforce data through Claude (and Slack) instead of the Salesforce screens. A Salesforce-hosted MCP server is the connection between them.

**Who is it for?** Nonprofits that have heard of "Headless Salesforce" but don't know what it means or why it matters. The sprint produced a beginner-friendly explainer and demo, modeled on a similar Agentforce project from the Vancouver sprint.

**What did the sprint produce?** Two Salesforce MCP servers, one External Client App that lets Claude sign in, two Claude skills (/donor-bio and quick-answers), and a Slack connection so Claude in Slack can use the same servers.

**How does this relate to Clarity?** Clarity is the Agentforce side of the work, not the headless side. The /donor-bio skill builds on Clarity's donor summary, updated to the Nonprofit Cloud data model, with a duplicate check added.

## The two Claude skills

**What does /donor-bio do?** It returns Part 1 (biographical data) of a donor profile for Clarity, the Agentforce donor management project. Type /donor-bio and a donor name. It does not cover giving history, wealth screening or engagement history, which are separate parts.

**What fields does /donor-bio return, and in what order?** Seven, always in the same order: name, age and birthdate, address, affiliations, household members, interest tags, and first gift or first contact. The order never changes based on which data is available.

**What happens if I leave the name out?** It asks: "Which donor would you like the bio for?"

**What happens with duplicate names?** It never guesses. It asks for a unique identifier such as an email or phone number, or lists just enough detail on each match for you to pick one. With more than 10 matches it asks narrowing questions first, such as city, affiliation or approximate age.

**What is the Do Not Contact check?** It runs before anything else. If the donor is flagged, the skill shows a warning that no outreach should be made. The test plan expects the warning and nothing else. In one run the user said they already knew the donor was flagged and asked for the bio anyway, and Claude showed the warning followed by the full bio.

**What happens with missing or restricted data?** Every field is always shown. Missing data reads "Not on record" or "None recorded". A field the signed-in user isn't permitted to see is stated as unavailable, never displayed and never skipped silently.

**What else does the bio include?** A closing summary of 2 to 3 sentences. Gift transactions and activities appear only when the user asks for them explicitly.

**What does quick-answers do?** It answers plain-language data questions such as "how many donors do we have" or "how many open cases are in Michigan". It works on any object, not just donors, and always runs a live query instead of answering from memory.

**How does quick-answers work?** It follows four steps:

1. Confirm what is being asked, and ask only when a different reading would change the number.
2. Query Salesforce through the MCP server, using COUNT queries for totals and checking the schema rather than guessing field names.
3. Answer in plain language, leading with the number and stating any assumption made.
4. Offer a chart or breakdown only if the person asks.

**What counts as "contactable"?** The email or phone field is filled in and the person hasn't opted out. If the channel isn't named, the skill asks whether you mean phone, email or either.

**What if Salesforce can't be reached?** The skill says plainly what went wrong and what it needs. It never presents a guess as a real number.

## Setup and connecting Salesforce to Claude

**Which Salesforce MCP servers are enabled?** Two:

- **Salesforce Read MCP** is read-only. Its tools are soqlQuery, find, getRelatedRecords, getObjectSchema, getUserInfo and listRecentSobjectRecords.
- **Salesforce CRUD MCP** has the same read tools plus create, update and delete on records. The sprint used it to generate test data.

**What does the External Client App need?** The app is named Claude\_MCP (master label "Claude MCP") with distribution state Local. Its OAuth scopes are "Access Salesforce hosted MCP servers" (mcp\_api) and "Perform requests at any time" (refresh\_token, offline\_access).

**What callback URL should it use?** https://claude.ai/api/mcp/auth\_callback, entered exactly. Salesforce's own MCP setup page uses a localhost callback written for a local client such as Cursor. That value does not work with Claude.

**How do I connect it in Claude?** Add the Salesforce MCP server as a custom connector in Claude, enter the app's Consumer Key and Consumer Secret, and select Connect.

**Do I repeat this for every org?** Yes. Each org, including each sandbox, needs its own External Client App with its own Consumer Key and Secret. A key copied from one org is unknown to another.

**Is there a recording of the connection?** A video titled Connecting Claude Salesforce is in the sprint's Videos folder.

## Read MCP or CRUD MCP?

**What does the Read MCP do?** It lets Claude look at Salesforce but never change it. Its tools are:

- soqlQuery runs queries, such as counts and filtered lists.
- find searches for records.
- getRelatedRecords follows relationships, for example from a donor to their household.
- getObjectSchema shows which fields exist, which is why quick-answers checks the schema instead of guessing field names.
- getUserInfo says who is signed in.
- listRecentSobjectRecords shows recent records.

**When should I use the Read MCP?** Use it as the default. Both sprint skills, /donor-bio and quick-answers, only read data, so this server covers everything they do. The worst outcome is a wrong answer, never a changed record, which makes it the right choice for staff, for demos on real data and for production. It can't enter or fix data.

**What does the CRUD MCP do?** It has the same read tools plus create, update and delete. The sprint used it to generate the test data.

**When should I use the CRUD MCP?** Use it when you want Claude to do things in Salesforce, such as seeding a demo org, logging an activity from a conversation or cleaning up records. It is what moves a headless setup from answering questions to working inside Salesforce.

**Why hold back on the CRUD MCP?** Three reasons:

- A misread request can change the wrong record. The two David Chens in the test data show how easily that could happen.
- An update overwrites the old value, and unless the field tracks history there is no easy way back. A delete is worse.
- Claude acts as the signed-in user, so it can only change what that user could change. Your permission setup is the safety net.

**Which should I connect?** Connect the Read MCP everywhere. Connect the CRUD MCP only in sandbox or demo orgs, or for a small set of trusted users with a narrow permission set. In a real donor org, avoid broad write access until you have specific, tested actions you want Claude to take.

## Claude in Slack and the Salesforce plug-in

**Can I use this from Slack?** Yes. We connected Slack to Claude, and Claude in Slack can use the same Salesforce MCP servers. It is an alternative to Slackbot for asking Salesforce questions where your team already talks. It was more rigid than Slackbot, but it could use slash commands to pull our Claude skills.

**What is the new Salesforce Claude plug-in?** A plug-in that uses the headless CRUD MCP and has 32 skills, mostly for sales tasks.

**Can I write my own skills?** Yes. Writing more skills that use the connectors is the main piece of future work. The two sprint skills show the pattern: a description that says when the skill triggers, a short step-by-step workflow, and plain-language rules for the answer.

## Testing: the six demo scenarios

The test plan is a demo script of six /donor-bio runs, each backed by seeded test records. The sprint folder holds the plan and the test data but no recorded pass or fail results.

| # | Scenario | Command | Test data in the org | What it should show |
| --- | --- | --- | --- | --- |
| 1 | Happy path | /donor-bio Jane Smith | Jane Elizabeth Smith, born 3 March 1962, three affiliations, spouse and child in the household, first gift 14 June 2009 | The full output in the correct order, then the closing summary |
| 2 | No name given | /donor-bio | A record named Demo NoName exists | The skill asks which donor you want rather than erroring |
| 3 | Do Not Contact | /donor-bio Robert Hargreaves | Do Not Call and both email and SMS opt-outs set to true | The warning block immediately and nothing else |
| 4 | Duplicate records | /donor-bio David Chen | Two David Chens: London, born 10 April 1980, and Manchester, born 25 September 1968 | Enough detail to tell them apart, then a wait for your choice |
| 5 | Sparse record | /donor-bio Maria Kowalski | No birthdate, address, interests or household members | Each missing field labelled "Not on record" |
| 6 | Matching gift eligible | /donor-bio Patricia Osei | Matching gift affiliation with Lloyds Foundation marked eligible; first gift 22 February 2018 | A matching gift callout as its own section |

The test data lives in eight CSV files in the sprint's Test Data folder: contacts, accounts, account-contact relationships, matching gift affiliations, group memberships, household members, gift transactions and activities.

## Troubleshooting and known limits

**I get redirect\_uri\_mismatch when connecting.** The callback URL on the External Client App doesn't match the one Claude sends. Set it to exactly https://claude.ai/api/mcp/auth\_callback, with https, no trailing slash and nothing extra. A second callback line for another tool can sit beside it.

**I get invalid\_client\_id.** Check these in order:

- The Consumer Key came from the same org you are signing in to. Keys are not shared between orgs.
- The app was created or edited a few minutes ago. Give Salesforce a little time, then retry.
- The Policies tab was saved. Permitted Users and the authorization code flow are set there, separately from Settings.
- The sandbox was refreshed or cloned. Local External Client Apps are not copied to a refreshed sandbox, so recreate the app ([Salesforce Help](https://help.salesforce.com/s/articleView?id=xcloud.external_client_apps.htm&language=en_US&type=5)).

**Claude says it has no Salesforce connection.** The connector isn't enabled for that chat, or the sign-in didn't finish. Both skills say so plainly instead of guessing a number.

**The bio shows "Field not yet configured" for age.** Age comes from a custom formula field (Age\_\_c) that each org has to create. It is not a standard Nonprofit Cloud field.

**Will the skills work in my org as written?** Treat the field names as a starting point. They are written for Nonprofit Cloud, not the older NPSP package, and affiliations, matching gifts, household members and interest tags are org-specific. Confirm the actual schema with your Salesforce admin before relying on them.

## Sources

- [Salesforce Help: External Client Apps](https://help.salesforce.com/s/articleView?id=xcloud.external_client_apps.htm&language=en_US&type=5)
- Sprint folder documents: Headless 360 Demystified Project Overview, Headless Coworker Test Plan, Quick Answer Claude Skill, Donor Bio Claude Skill
