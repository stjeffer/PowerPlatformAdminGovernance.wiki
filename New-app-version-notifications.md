## You've built a tonne of new features into your app, how do you let your user audience know?

This solution is an example, demonstrating novel ways of communicating with a discreet audience. The solution contains two assets, a simple Power Apps canvas app and a Power Automate cloud flow.

The app displays a gallery of all apps that I (the app user) own.  I can select one, and enter update information. 
Example: 

![Screenshot of canvas app](https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/img/App-NewVersionNotifier.jpg)

When I click the button in the canvas app, a flow runs and sends my notification to all users of the app via an adaptive card:

Example:

![Screenshot of an adaptive card containing feature update infomration](https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/img/App-UpdateAdaptiveCard.jpg)

### Link to demo video - [here](https://www.youtube.com/watch?v=RVvyLeT3l2c)

### Link to solution - [here](https://github.com/stjeffer/PowerPlatformAdminGovernance/tree/main/src/NewVersionNotifier)