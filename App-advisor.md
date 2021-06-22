# What is the app advisor?

Customers go to great lengths in defining environment frameworks and data loss prevention policies to ensure that apps are built in a location that is safe, correct and protects company data.  Some common implementations or approaches to environment include:

* Development, pre-production, production environments
* Geographically distributed environments (US, UK)
* Organisation/ hierarchical environments (Sales, HR, Finance, Research)
* Risk based/ tiered approach to environments (personal productivity, power user, pro developer, custom)
* Combination of all the above!

## How does your maker community know where to build their app? 

The app advisor is a Power Virtual Agent topic that asks a series of weighted questions to the user.  These help define which environment the maker should develop the app in.
The questions cover audience size, data size and frequency of update, data exclusivity and the connectors required. The recommendation that the app advisor makes is dependent on the total score based on the answers selected by the maker.  It recommends an environment, and where applicable also starts an approval process where the users line manager must approve access to an environment.  The example topic and associated flow are based on the tiered risk model for environments.

### How does the app advisor work?

The app advisor presents the bot user with a number of options provided by a series of leading questions.  Each option has an associated weight, so for example, a question that asks how many users will the app have is weighted:

Option | Weight
------|------
For myself only | Weight == 0
For a small team | Weight == 1
For my entire department or business function | Weight == 2
For the entire organization | Weight == 3

The options that the bot user selects are stored in variables.  The variables are then passed to Power Automate, where a flow calculates the total score.  The score defines which environment the user should build their environment in.  This does mean that during the deployment, you need to consider your own environment framework and update the flow accordingly.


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
