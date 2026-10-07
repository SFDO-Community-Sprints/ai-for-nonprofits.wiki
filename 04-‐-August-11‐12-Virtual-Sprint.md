# Virtual Sprint (August 11 & 12):

## Project Team & Accomplishments

### Project 1: Donor Snapshot Agent (Agentforce Nonprofit/Nonprofit Cloud edition) 
This Salesforce and Slack agent is responsible for generating a summary of a donor record in Salesforce allowing the user to ask for specific details about the donor activity, donor profile, donor interests, or donor network.

[Full vision document](https://commonsaiforn-hcf4818.slack.com/docs/T0A9C989L0J/F0B1XCB8KGB) is stored in the Slack Workspace (login required). 

The team built the Agent, "Clarity", in the new Agentforce Builder and created the subagent for Donor Activity.
the structure of the agent existed of the following:
1. Donor Activity
     * Since Person accounts create both an account record and contact record with the same name, we included as the first instruction to only use Account and Person Account records as the source and not contacts. 
    1. Actions
     * Identify Record By Name - used the standard out of the box action.  Only able to use this because we had added the instruction to the subagent.  Otherwise if you queried by the individual's name it would ask which record the Account or Contact.  **We felt that this would annoy the end user as they may not understand the difference as they only see the individual as a single Person Account record**. 

     * Account Activity Summary - used the Prompt Builder in order to provide a consistent response structure and format.  If we used the standard account summary action, it would provide accurate information, but the structure and format could vary with each response and it was determined that consistency was important for the end user experience. 

2. Donor Biographical Data
    * Instructions used to define the records to query and the order
     1. Person Account
     2. Account-Contact Relationships
     3. Contact-Contact Relationships
     4. Interest Tags

    * Created a special alert at the top of the response for individuals that had been flagged as Do Not Contact. 
    1. Actions
     * Query Records - Standard action
     * Biographical Data Summary - Again used prompt builder to control the structure and format of the response for consistency

Future work would have included the building of the subagents for Gift Summary and Gift details to complete the donor snapshot. It was determined that based on the learnings from the Headless360 and Claude integration, that the better use of time would be to focus on the development of the skills and actions within Claude instead of Agentforce. 

### Project 2: Donor Snapshot Agent (NPSP edition)
Document how to translate the Agentforce Nonprofit version into a NPSP environment. 

Work was done to take the subagents and actions built for the Clarity agent in Nonprofit Cloud edition and map it to the Nonprofit Success Pack version to determine the modifications that would be needed. 

1. Object mapping
  * Replaced Person Account (NPC) with Contact (NPSP)
  * Replaced Account-Contact Relationship (NPC) with Affiliations (NPSP)
  * Replaced Contact-Contact Relationship (NPC) with Relationships (NPSP)
  * No replacement for Interest Tags

2. Subagent and Action changes
  * Activity Summary modified instruction to look just at Contact records not Person Accounts and Accounts
  * explored adding Campaign Member records for event attendance as part of activity summary

As with the NPC version, future work has been halted in an effort to focus on the Claude agent skills.  Detailed field mapping and draft structure can be accessed through the [Google Doc](https://docs.google.com/document/d/1E2NgDfYLbJro90Iktacoy_BfjiMyfwT2Qe2NFY5gBco/edit?usp=sharing) (may require login access). 

### Project 3: [Headless360](https://github.com/SFDO-Community-Sprints/ai-for-nonprofits/wiki/Headless360-Post%E2%80%90Sprint-Summary)
Documentation of what Headless360 is and building of Claude Skills. 

## Contributors:
| Full Name | Team Role | Working Group |
|----------|-----------|---------------|
| Jana Walker | Group Leader | Donor Snapshot (NPC) |
| Katie Loescher | Group Leader | Donor Snapshot (NPC) |
| Arturo Ordoqui | Contributor | Donor Snapshot Agent (NPC) |
| Daniel Gordon | Contributor | Donor Snapshot Agent (NPC) |
| Andrea Garibotto | Contributor | Donor Snapshot Agent (NPC) |
| Henry Erute | Contributor | Donor Snapshot Agent (NPSP) |
| Allison Roscoe | Contributor | Donor Snapshot Agent (NPSP) |
| Akash Mishra | Contributor | Donor Snapshot Agent (NPSP) |
| Bryan Graves | Contributor | Donor Snapshot Agent (NPSP) |
| Beth Hintze | Contributor | Donor Snapshot Agent (NPSP) |
| Blessing Peter | Contributor | Donor Snapshot Agent (NPSP) |
| Claudia Davila | Contributor | Donor Snapshot Agent (NPSP) |
