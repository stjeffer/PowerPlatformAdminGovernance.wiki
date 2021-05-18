# Managing new connector requests

You have your environment architecture and DLP policies completed, but how do you handle requests where makers have valid use cases for connectors, but they don't fit into your pattern?  I'm sure you probably already have processes in place. This example solution demonstrates an alternative approach where we use Power Virtual Agents to gather the information needed to start a request for a new connector.

## How does it work? 

The PVA gathers information from the bot user:

- Name of the connector(s)
- Name of the app
- Environment name
- Business justification

This information is passed to a Power Automate Flow that saves the request information into Dataverse.  It also uses adaptive cards to notify the security team that a new request has been made, and waits for decision from the team.

If the security team approve the request, the request is passed onto the admin team who will implement the decision from the security team, one of two options:

- New environment/ new DLP policy
- Change to existing DLP policy

### How does the app advisor work?

The app advisor is one of a number of examples that are built into a Power Virtual Agent, so essentially the app advisor is just a topic that collects  and Power Automate flow. The overarching PVA

This flow runs with a schedule.  In the example, it is configured to run once per week. You can configure this to run more frequently if needed.  It iterates through all Power Apps in the default (personal productivity) environment and checks if the app owner user account is disabled.  Where this is detected, the line manager account is retrieved, and the adaptive card sent as a message (to the line manager).

The line manager is presented with three options:

* Do nothing - next time the flow runs, the manager will receive a new notification. This is useful, allowing the manager time to decide what to do.
* Delete the app - as expected, this will delete the app from the environment.
* Reassign the app - the manager can provide the email address of a new owner for the app.

_Possible ways to further develop this solution_

You may look to implement this, or similar process in your organization. Some ways that this could be improved, or extended:

* Where manager selects 'delete app' you could add in an input box where the line manager must type the name of the app to confirm.
* Logging and auditing - if you have the CoE starter kit deployed, you could log the deletion or reassignment of the app for auditing purposes.



### Screenshot of the adaptive card

<img src="https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/Introducing%20-%20orphaned%20app%20management%20screenshot.jpg" width="500" height="auto"></img>










-----




### Adaptive cards in Microsoft Teams chat

Adaptive cards present exciting new opportunities to update processes such as managing orphaned apps. Customers that have deployed this sample have seen an improvement in compliance. Users can be more receptive to a message in Microsoft Teams chat, where the required information is just a few clicks, as opposed to mail > form/ app based approaches.

### Sample functionality

The sample shows one way to iterate over the apps in an environment.  The flow is limited to one environment, the _Personal productivity/ default environment_ as many customers dedicate this to all employees, where connector availability is limited, but monitoring is key.  Click on this link to watch the demonstration and configuration [video](https://youtu.be/rk0RePbiCvM) detailing the functionality, along with the actions that you should change to run it successfully in your organization.

### Configuration changes

You will need to change, or consider implementing:

* Environment name (Id) - either add your default environment (personal productivity) Id, or alternatively, if you have an inventory (in Dataverse, or maybe SharePoint) you will need to use this.

* Teams - admin channel.  As explained in the demonstration video, many customers are now using Microsoft Teams to drive their Centre of Excellence (CoE), with a channel representing each function of the CoE.  This example follows this, with a dedicated 'admin' channel for admin team members.
