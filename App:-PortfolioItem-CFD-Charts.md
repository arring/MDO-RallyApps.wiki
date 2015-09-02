##PortfolioItem CFD Charts
_[Link To Code](https://raw.githubusercontent.com/arring/MDO-RallyApps/master/dist/PortfolioItem%20CFD%20Charts.html)_

###Prerequisites
- __Workspace Configuration__: A workspace admin needs to first add the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration) and configure all the required fields.
- __Share the custom app with the Scrum Groups__: Any Scrum Group Project defined in the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration) should have access to this app.
- __Permissions__: You should give viewer access to all people in the scrums and the chief engineers, for the portfolio projects and the scrum group projects.

###Description
This app shows the cumulative-flow data (CFD) for the top-level portfolio item, as well as all the bottom level portfolio items under it in the scoped Release. 
![initial layout](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/PortfolioItem%20CFD%20Charts.PNG)

####Drill down for more data
If you click on the top portfolio item's CFD chart, you will get a popup with lots of information about it.
![top portfolioitem popup](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/PortfolioItem%20CFD%20Charts%20-%20Top%20PI%20Popup.PNG)

If you click on any of the bottom portfolio items' charts, you will get a popup that shows the user stories under it for the current release.
![bottom portfolioitem popup](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/PortfolioItem%20CFD%20Charts%20-%20Lowest%20PI%20Popup.PNG)