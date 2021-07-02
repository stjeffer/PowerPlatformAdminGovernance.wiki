# Managing overshared apps

## Introduction

Oversharing, or limiting the number of users an app is shared with, is a method of enforcing Power Platform governance in an environment where organizations wish to restrict the impact an app may have on an organization.  This is most commonly implemented in 'personal productivity' or the 'default' environment where traditional approaches include restrictions on the number of permitted connectors, and limiting the number of people that have access to an app.

This flow is an example of a proactive approach to identifying and managing (through process) apps that exceed a value set by the organization.  In this example, the limit is set to 20 users.  Where detected, the flow sends an adaptive card to the app owner to notify them of the breach in governance policy and provides two options:

* Reduce the number of users the app is shared with.
* Move the app to a managed environment, or a more appropriate environment.  


Many customers already have processes in place to manage what happens when a user leaves an organization.  Through conversations with customers, many implement processes that rely heavily on Email.  This example flow demonstrates an alternative approach, using adaptive cards in Microsoft Teams chat.

### Why adaptive cards?

The compliance for Email driven approaches sometimes is very low, resulting in follow-up or reminder emails being sent periodically, until the app maker complies.

### How does this flow work?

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

<img src="https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/img/Introducing%20-%20orphaned%20app%20management%20screenshot.jpg" width="500" height="auto"></img>
-----

### Adaptive cards in Microsoft Teams chat

Adaptive cards present exciting new opportunities to update processes such as managing orphaned apps. Customers that have deployed this sample have seen an improvement in compliance. Users can be more receptive to a message in Microsoft Teams chat, where the required information is just a few clicks, as opposed to mail > form/ app based approaches.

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

