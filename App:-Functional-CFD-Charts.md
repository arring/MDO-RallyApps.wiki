##Functional CFD Charts
_[Link To Code](https://raw.githubusercontent.com/arring/MDO-RallyApps/master/dist/Functional%20CFD%20Charts.html)_

###Prerequisites
- __Workspace Configuration__: A workspace admin needs to first add the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration) and configure all the required fields. You need to enable Horizontal Groupings in the configuration app for this app to work.
- __Share the custom app with all Scrums__: All scrums should have this app shared with them.
- __Permissions__: You should give viewer access to all people in the scrums and the horizontal managers, for all the portfolio projects, the scrum group projects and the scrum projects.

###Description
To use this app, you scope to a scrum, and the app finds the TeamType of the scrum (TeamTypes are defined in the Workspace Configuration App). The app will search the entire workspace for all scrums that share the same TeamType and it will then display all their cumulative-flow data (CFD) for the Release, as well as an aggregate CFD chart.

![Function CFD Charts](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/Functional%20CFD%20charts.PNG)