# Introduction

Part of the role as a Customer Engineer is having customer conversations on topics such as environment architecture, deployment, governance, and administration of the Power Platform.  Over the past several months, patterns have started to form in these conversations that fall into a few categories:

* Deployments lacking environment strategies.
* Stalled deployment due to no governance.
* Improving compliance to existing governance policies

These topics provided an opportunity to put together some example solutions for the most common themes in conversations which are shared and distributed here. Please note these are examples, and as such come with no support:

* Advice/ guidance for maker communities: ‘Which environment should I build my app in?’
* New connector request automation
* _Over-shared app management_ 
* _[New Power App risk assessment](https://github.com/stjeffer/PowerPlatformAdminGovernance/wiki/New-Power-App-risk-assessment)_
* Champions community academy
* Finding help from the Champions community
* _Reassigning orphaned apps_

_Some_ customers have existing processes that rely on email to notify app makers or line managers reading the mail and taking an action.  The uptake is usually low, often customers need to build follow up procedures in instances where the maker/ line manager has not fulfilled the action required of them.

Below is an overview of the samples and where necessary, how to deploy them:

### Solution name: Proactive governance examples

This solution contains several Power Automate flows demonstrating alternative approaches to some of the most common governance and administration processes: 

* New Power App risk assessment
* Overshared app management
* Orphaned app management

### Adaptive cards in Teams

One of the key reasons for implementing adaptive cards in Teams chat is based on customer feedback, that _users spend a lot of time in Microsoft Teams_. They may be more likely to respond to an IM message, whereas responses to email can be delayed, and the common theme that customers ask for ways to make app makers more compliant makes adaptive cards in Teams chat an exciting area to explore.

Adaptive cards present opportunities to request the information you need from the user directly, offering a simple and rapid means of capturing vital information.

# New Power App risk assessment

This flow runs every **24** hours to detect any new Power App created between the flow runtime and 24 hours previous.  When detected, it notifies the app creator via an adaptive card, requiring the app creator to assess the risk to the organization should the app develop a fault.  If the assessment classifies the app as high-risk to the business, the support team are notified and presented options: 

* To monitor the app.
* To manage the app.

In your organization, high-risk apps may need to be moved from a Personal productivity environment (default environment) to one that is managed by the support function. 

_Possible ways to further develop this solution_

I invite you to think about your current risk assessment process. Having insight into the apps that could have wider impact if they failed, or might need to be fully supported will often result in a more stable and predictable deployment of the Power Platform. Some ways that you could extend this solution:

* Update the adaptive card options
* Develop a process to move the app to a new environment (one that is managed or supported).
* Record the assessment data in a Dataverse table

### Screenshot of the adaptive card

<img src="https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/Screenshot-new-app-detection-risk-assessment.png" width="500" height="auto"></img>

# Overshared app management

