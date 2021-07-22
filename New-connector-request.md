# Managing new connector requests

You have an environment architecture and DLP policies defined but, how do you handle exceptions where makers have valid use cases for connectors that don't fit into your pattern?  Maybe you already have processes in place. This example demonstrates an alternative approach where we use Power Virtual Agents to gather the information needed to start a request for a new connector. Please note, this example is a Dataverse for Teams solution.

## How does it work? 

The PVA gathers information from the bot user:

- Name of the connector(s)
- Name of the app
- Environment name
- Business justification

This information is passed to a Power Automate Flow that saves the request information into a Dataverse for Teams table.  It also uses adaptive cards to notify the security team that a new request has been made, and waits for decision from the team.

If the security team approve the request, the request is passed onto the admin team who will implement the decision from the security team, one of two options:

- New environment/ new DLP policy
- Change to existing DLP policy

_Possible ways to further develop this solution_

You may look to implement this, or similar process in your organization. Some ways that this could be improved, or extended:

* Implement your own organizations approval or rejection process
* Automate environment provisioning

### Screenshot of the adaptive card

<img src="https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/Introducing%20-%20orphaned%20app%20management%20screenshot.jpg" width="500" height="auto"></img>

### Configuration changes

You will need to change, or consider implementing:

* New-ConnectorRequest flow - you will need to update the adaptive cards (Teams) actions. 
* Teams - admin channel.  As explained in the demonstration video, many customers are now using Microsoft Teams to drive their Centre of Excellence (CoE), with a channel representing each function of the CoE.  This example follows this, with a dedicated 'admin' channel for admin team members and a security channel for security folk.
