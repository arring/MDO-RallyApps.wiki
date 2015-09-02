##Portfolio Navigator
_[Link To Hierarchy Code](https://raw.githubusercontent.com/arring/MDO-RallyApps/master/dist/Portfolio%20Hierarchy.html)_, 
_[Link To Chart/Grid Code](https://raw.githubusercontent.com/arring/MDO-RallyApps/master/dist/Portfolio%20Chart%20And%20Grid.html)_

###Prerequisites
- __Workspace Configuration__: A workspace admin needs to first add the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration) and configure all the required fields.
- __Share the custom app with all projects__: any project can view this app, since you can configure the portfolio from within it.
- __Permissions__: You should give a minimum of viewer access to all people in the workspace for all the portfolio projects they have access to.

###Description
This app is actually composed of two apps, as seen in the screenshot below. The left app is a portfolio hierarchy with many configuration options, while the right app is a cumulative-flow data (CFD) chart, and an optional grid. The optional grid will show the items directly under the clicked portfolioItem on the hierarchy app.
![App With only the Chart](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/Portfolio%20Navigator.PNG)

####Toggle the grid visibility
If you show the grid, you can even further filter the data in the CFD chart by de-selecting items in it.
![App With Chart and Grid](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/Portfolio%20Navigator%202.PNG)

If you clicked on a leaf portfolio item, then the items in the grid will be the User Stories under it.
![App Showing User Story Grid](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/Portfolio%20Navigator%203.PNG)