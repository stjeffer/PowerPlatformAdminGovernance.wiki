# Introduction

The samples in this repository are designed to help with the following scenarios and processes:

* Complex environment strategies - makers do not understand where to build apps
* Improving compliance to existing governance policies that have low compliance
* Building a community of champions

There are examples demonstrating how to implement proactive governance and administrative processes, and as such come with no support:

* _[Advice/ guidance for maker communities: ‘Which environment should I build my app in?’](https://github.com/stjeffer/PowerPlatformAdminGovernance/wiki/App-advisor)_
* New connector request automation
* _Over-shared app management_ 
* _[New Power App risk assessment](https://github.com/stjeffer/PowerPlatformAdminGovernance/wiki/New-Power-App-risk-assessment)_
* Champions community academy
* Finding help from the Champions community
* _[Reassigning or deleting orphaned apps](https://github.com/stjeffer/PowerPlatformAdminGovernance/wiki/Managing-orphaned-apps)_

_Some_ customers already have existing processes (that rely on email to notify app makers or line managers reading the mail and taking an action).  The uptake is invariably low, often customers need to implement follow up procedures where the maker/ line manager has not fulfilled the action required of them in an acceptable amount of time.

The samples are packaged into solutions.  Below is an overview of the samples and where necessary, how to deploy them:

## Solution: Proactive governance examples

This solution contains several Power Automate flows demonstrating alternative approaches to some of the most common governance and administration processes: 

* _[New Power App risk assessment](https://github.com/stjeffer/PowerPlatformAdminGovernance/wiki/New-Power-App-risk-assessment)_
* Overshared app management
* _[Managing orphaned apps](https://github.com/stjeffer/PowerPlatformAdminGovernance/wiki/Managing-orphaned-apps)_

#### Adaptive cards in Teams

The cloud flows in this solution utilize adaptive cards in Teams chat.  One of the key reasons for this implementation is based on customer feedback, that _users spend a lot of time in Microsoft Teams_. They may be more likely to respond to an IM message, whereas responses to email can be delayed, and the common theme that customers ask for ways to make app makers more compliant makes adaptive cards in Teams chat an exciting area to explore.

Adaptive cards present opportunities to request the information you need from the user directly, offering a simple and rapid means of capturing vital information.  The links above contain more details about the implementation, and where appropriate, links to videos demonstrating the capability and deployment requirements.

## Solution: Champify

Champify is a solution, design to be used as a digital academy.  Ensuring that your champions network have the training and knowledge to support the wider community is key to their success.  The solution contains a canvas app providing an academy like experience, where upon graduation, champions can register the level of support that they can offer (advice in communities, help over email, hands-on assistance).  

The solution contains:

* Champify canvas app
* Dataverse tables
* Power Automate cloud flows
* Excel spreadsheet

Full deployment and setup details can be found here.

