## What is an intelligent app catalogue?

Many customers have an app catalogue. Its a way of surfacing useful company apps and goes some way to preventing siloed development. However, as the number of apps grow, the catalogue becomes less useful as it populates with (sometimes) hundreds of apps. How do users find anything that is useful to them?

This was a problem that a customer raised with me, so I spent a day thinking about different ways of building something that could handle scale, improving the overall user experience and came up with what I am sharing here.

Essentially, I decided to use the data that we have describing an app and AI Builder.  I've used the app description to categorize the app.  I know many of us (me included) don't always complete the description field of an app, but working around what we know we have I've put together a proof of concept.  The customer that I demo'ed this to is making the description field mandatory to help (they have nearly 600 production apps).

Onto the good bit - how it works

Initially, I started to build a Power Automate cloud flow - this iterated through each app, checking the description property and passing this into the category classification (built in) model.  I was impressed, but it was a way off what I wanted.  So, this solution requires a little work up front.  I've provided a flow that iterates over your apps and passes the description field into a Dataverse table