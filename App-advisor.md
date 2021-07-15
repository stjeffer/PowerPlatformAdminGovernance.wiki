# What is the app advisor?

Customers go to great lengths in defining environment frameworks and data loss prevention policies to ensure that apps are built in a location that is safe, correct and protects company data.  Some common implementations or approaches to environment architecture include:

* Development, pre-production, production environments
* Geographically distributed environments (US, UK)
* Organisation/ hierarchical environments (Sales, HR, Finance, Research)
* Risk based/ tiered approach to environments (personal productivity, power user, pro developer, custom)
* Combination of all the above!

## Do your maker community know where to build their apps? 

The app advisor is a Power Virtual Agent that asks a series of weighted questions to the bot user. These advise which environment the maker should develop the app in.

The bot asks questions relating to:

* Audience size
* Data amount
* Frequency of update
* Data exclusivity
* Third party or premium connectors
* Custom connectors

The answers (or options) provided by the bot user help recommend (based on the accumulated weight of answers) an environment, and where applicable, can also start additional processes (an approval process where the users line manager must approve access to an environment is included in this example).  The implementation of the example is based on the tiered risk model for environments (see above).

### How does the app advisor work?

<img src="https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/img/coe-appadvisor.jpg" width="500" height="auto"></img>

The app advisor presents the bot user with a number of options provided by a series of leading questions.  Each option has an associated weight, so for example, a question that asks how many users will the app have is weighted:

Option | Weight
------|------
For myself only | Weight == 0
For a small team | Weight == 1
For my entire department or business function | Weight == 2
For the entire organization | Weight == 3

The options that the bot user selects are stored in variables.  The variables are then passed to Power Automate, where a flow calculates the total score.  The score defines which environment the user should build their environment in.  This does mean that during the deployment, you need to consider your own environment framework and update the flow accordingly.

### Building in process automation

This example also accommodates the scenario where a user has been advised to develop their app in an environment that requires some form of approval.  The idea being to streamline the users experience.  In this example, there is a scenario where the app advisor recommends that the app is developed in the 'Power User' environment (an environment that has approval requirements), the user is asked if they would like to start the approval process.  This is a great example of a concierge style bot that can augment your existing Centre of Excellence, improve existing, or introduce new capabilities.

Below is a screenshot illustrating how you can potentially build in approval processes:

<img src="https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/img/coe-appadvisor-kickoff.jpg" width="500" height="auto"></img>

## Solution component overview

The bot and associated flows have been packaged into a single solution. Below is a description of the various components.

Component | Description | Implementation advice
------|------|------
Get-AppAdvisorRecommendation | This flow is called directly from Power Virtual Agents. It takes the selections that the bot user has made and calculates the total score, based on weighting.  This is then passed back to the bot, where depending on the recommendation, specific topics are called. | You should review the flow logic, and update where appropriate for your environment framework.
New-ExampleEnvironmentAccessRequest | This flow is called from Power Virtual Agents, where the bot user chooses to start an access approval request for an environment. | This process creates a new request in a Dataverse for Teams table (EnvironmentAccessRequest).  This enables you to build your own approval process when a row is added to the table.
App advisor - Example | This is the Power Virtual Agent chat bot. It contains the topics that are required for the app advisor, and the approval request | You should review the connection to the cloud flows (above), and refactor any questions that are required for your organization.
EnvironmentAccessRequest | This table is used in the example to store access request data (for auditing purposes). | Check that the columns contain the appropriate or relevant details for your implementation. 

## Demonstration video

[Please click here](https://youtu.be/qdjDQjlnE2I)

## Solution download

[Please click here](https://github.com/stjeffer/PowerPlatformAdminGovernance/tree/main/src/App%20advisor)