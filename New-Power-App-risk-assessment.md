# New Power App risk assessment

## Introduction

Many organizations need app makers to provide information about their apps to better understand the impact an app might have on the organization if it fails for any reason. By implementing an assessment/ registration process, it enables closer monitoring of the apps that could be classed as presenting a higher risk and possibly even an opportunity to intervene and move an app to an environment that is better suited for its requirements.

Traditional approaches to this use email as a means of requesting more information, sometimes containing a link to app registration forms or Power Apps.  The compliance for these approaches sometimes is very low, resulting in follow-up or reminder emails being sent periodically, until the app maker complies.

## New-PowerAppRiskAssessment
The new Power App risk assessment flow is an example of a proactive process that uses adaptive cards in Teams chat to improve compliance.
This flow runs every **24** hours to detect any new Power App created between the flow runtime and 24 hours previous.  Where detected, it notifies the app creator via an adaptive card, requiring the app creator to assess the risk to the organization should the app develop a fault.  

The adaptive card presents two risk categories:

* Defining the impact to the operations of the organization if the app fails
* Defining the impact to customers if the app fails

If the assessment classifies the app as high-risk to the business, the support team are notified and presented options: 

* To monitor the app.
* To manage the app.

In your organization, high-risk apps may need to be moved from a Personal productivity environment (default environment) to one that is managed by the support function. 

_Possible ways to further develop this solution_

I invite you to think about your current risk assessment process. Having insight into the apps that could have wider impact if they failed, or might need to be fully supported will often result in a more stable and predictable deployment of the Power Platform. Some ways that you could extend this solution:

* Update the adaptive card options
* Develop a process to move the app to a new environment (one that is managed or supported).
* Record the assessment data in a Dataverse table

### Screenshot of the adaptive card

<img src="https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/img/Screenshot-new-app-detection-risk-assessment.png" width="500" height="auto"></img>



-----

### Adaptive cards in Microsoft Teams chat

Adaptive cards present exciting new opportunities to update processes like new Power App risk assessments. Customers that have deployed this sample have seen an improvement in compliance. Users can be more receptive to a message in Microsoft Teams chat, where the required information is just a few clicks, as opposed to mail > form/ app based approaches.

### Sample functionality

The sample shows one way to iterate over the apps in an environment.  The flow is limited to one environment, the _Personal productivity/ default environment_ as many customers dedicate this to all employees, where connector availability is limited, but monitoring is key.  [This link](https://youtu.be/60A0bwuDu1c) takes you to a YouTube video demonstrating the functionality, along with the actions that you should change to run it successfully in your organization.

There are a few actions within the flow that you must update before running it successfully, which are explained in the configuration changes section below.

### Configuration changes

Action/ object | Configuration change
------ | ------
Get Apps as Admin | Update the environment Id.
NotifyAdmins | Select the Team and Channel that you want exceptions to be sent to.
Adaptive cards | You may want to change the options available to the app maker.  Use adaptivecards.io/designer to make changes.
