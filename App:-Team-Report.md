## Team Report
_[Link To Code](https://raw.githubusercontent.com/arring/MDO-RallyApps/master/dist/Team%20Report.html)_

###Prerequisites
- __Workspace Configuration__: A workspace admin needs to first add the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration) and configure all the required fields.
- __Add Custom Fields__:
  - `c_MoSCoW(String)` on the lowest `PortfolioItem`
  - `c_TeamCommits(Text)` on the lowest `PortfolioItem`
  - `c_Dependencies(Text)` on `HierarchicalRequirement`
  - `c_usDbKey(string)` field on `HierarchicalRequirement`
  - `c_usDbValue(text)` field on `HierarchicalRequirement`
- __Share the custom App with the scrums__: Any scrum who will be doing release planning should have this app shared with it.
- __Permissions__: You should give all people on scrums editor access to the projects in the Scrum Groups' portfolios that they contribute to, the storage project defined in the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration), and to any teams they will have dependencies on. The safe route typically is to give everyone in a Scrum Group editor access to all other scrums in that particular Scrum Group.

###Description
Scrums will use this app during Release planning as well as for Release tracking. There are many things going on in this app:
- __Team Commits__: Commitment level to portfolio items for the release
- __Risks__: Log any risks and info about them for the release
- __Dependencies__: log any dependencies on other teams for this release
- __Planned Velocity__: log planned velocity for each sprint in the release
- __Data Integrity Indicator__: make sure user stories were correctly created

####Top Half of app
This screenshot shows the TeamCommits, Velocity, Data Integrity Indicator, and Risks
![Top Grids](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/Team%20Report%201.PNG)

###Bottom Half of app
This screenshot shows the two Dependency grids. This bottom grid are the dependencies other teams fill out for the currently scoped team.
![Bottom Grids](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/Team%20Report%202.PNG)