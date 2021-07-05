# Managing overshared apps

## Introduction

Oversharing, or limiting the number of users an app is shared with is a method of enforcing Power Apps governance in an environment where organizations restrict the impact an un-managed app may have on an organization.  This  (method of enforcement) is most commonly implemented in 'personal productivity' or the 'default' environment, where citizen developers can create apps with guardrails in place. Other approaches, such as restrictions on the number of permitted connectors in the environment compliment oversharing management.

This flow is an example of a proactive approach to identifying and managing apps that exceed a value set by the organization.  In this example, the limit is set to 20 users.  Where detected, the flow sends an adaptive card to the app owner to notify them of the breach in governance policy and provides two options:

* Reduce the number of users the app is shared with.
* Move the app to a managed environment, or a more appropriate environment.  

### Why adaptive cards?

The compliance for Email driven processes can be very low, resulting in follow-up or reminder emails being sent periodically, until the app maker complies. Adaptive cards, sent through Teams chat seem to drive higher compliance, so using adaptive cards for critical governance processes is an exciting opportunity.

### How does this flow work?

This flow runs with a schedule.  In the example, it is configured to run once per week. You can configure this to run more frequently if needed.  It iterates through all Power Apps in the default (personal productivity) environment and checks the total number of users an app is shared with.  Where this total exceeds the limit, the adaptive card is sent to the app owner. It calculates the total by checking app metadata (sharedUsersCount and sharedGroupsCount). Where the 'sharedGroupsCount' is greater than zero, the number of members in a group is calculated and accounted for in the total.

The adaptive card presents two example options:

* Reduce the number of users that have access to the app
* Request that the app is moved to a more appropriate environment

_Possible ways to further develop this solution_

You may look to implement this, or similar process in your organization. Some ways that this could be improved, or extended:

* Provide automation for requesting the app to be moved. This could include notifying users of the app?

### Screenshot of the adaptive card

<img src="https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/img/Introducing%20-%20orphaned%20app%20management%20screenshot.jpg" width="500" height="auto"></img>
-----

### Sample functionality

The sample shows one way to iterate over the apps in an environment.  The flow is limited to one environment, the _Personal productivity/ default environment_ as many customers dedicate this to all employees, where connector availability is limited, but monitoring is key.  Click on this link to watch the demonstration and configuration [video](https://youtu.be/rk0RePbiCvM) detailing the functionality, along with the actions that you should change to run it successfully in your organization.

### Configuration changes

You will need to change, or consider implementing:

Action/ object | Change
------|------
Environment name (Id) | Either add your default environment (personal productivity) Id, or alternatively, if you have an inventory (in Dataverse, or maybe SharePoint) you will need to use this.
Teams - admin channel | As explained in the demonstration video, many customers are now using Microsoft Teams to drive their Centre of Excellence (CoE), with a channel representing each function of the CoE.  This example follows this, with a dedicated 'admin' channel for admin team members. You could consider creating your own, or discarding this step.

### Download the flow

The following link can be used to download the .zip file:

[Download here](https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/Manage-OrphanedApps_20210702103842.zip)

