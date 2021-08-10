## What is an intelligent app catalogue?

Many customers have an app catalogue. Its a way of surfacing useful company apps and goes some way to preventing siloed development. However, as the number of apps grow, the catalogue becomes less useful as it populates with (sometimes) hundreds of apps. How do users find anything that is useful to them?

This was a problem that a customer raised with me, so I spent a day thinking about different ways of building something that could handle scale, improving the overall user experience and came up with what I am sharing here.

Essentially, I decided to use the data that we have describing an app and AI Builder.  I've used the app description to categorize the app.  I know many of us (me included) don't always complete the description field of an app, but working around what we know we have, I've put together a proof of concept.  The customer that I demonstrated this to is making the description field mandatory to help (they have nearly 600 production apps).

## How it works

The intelligent app catalog uses an AI Builder (Category classification) custom model.  This means, to implement this approach, you also need to create and train a custom Category classification AI Builder model based on your data.  This is well documented, so I've omitted it from this page.

To train your model, I provide a Power Automate Cloud flow, and a Dataverse table:

Component | Description
------|------
Dataverse table - AppDescriptions | This table contains a column (description) that is populated by a cloud flow. 
Power Automate Flow - Get-AppDescriptionsForModelTraining | This flow iterates over each app in an environment, and populates the description column in Dataverse

When you have populated the AppDescriptions table, you can start tagging rows with your categories.  In my example, I used department names so that I could provide useful filtering in the app catalog canvas app


### Note:

If you are unfamiliar with the category classification model (in AI Builder) then I would recommend having a look through the documentation [here](https://docs.microsoft.com/en-us/ai-builder/text-classification-overview), it has a great step-by-step guide for creating and training your own model.  The solution here contains a Dataverse table 