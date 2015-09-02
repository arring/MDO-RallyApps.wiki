##Risks and Dependencies Tracking
_[Link To Code](https://raw.githubusercontent.com/arring/MDO-RallyApps/master/dist/Risks%20and%20Deps%20Tracking.html)_

###Prerequisites
- __Workspace Configuration__: A workspace admin needs to first add the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration) and configure all the required fields.
- __Add Custom Fields__:
  - `c_MoSCoW(String)` on the lowest `PortfolioItem`
  - `c_TeamCommits(Text)` on the lowest `PortfolioItem`
  - `c_Dependencies(Text)` on `HierarchicalRequirement`
  - `c_usDbKey(string)` field on `HierarchicalRequirement`
  - `c_usDbValue(text)` field on `HierarchicalRequirement`
- __Share the custom App with the Scrum Group Project Records__: For example, if you have a Train project called "Train A", whose portfolio items live in "Train A Portfolio", you only need to share the app with "Train A" project. Then scope to "Train A" to view this app.
- __Permissions__: You should give all people on scrums that contribute to the portfolio items, editor access to the portfolio item projects. You should also give the Chief Engineers editor access to the portfolio item projects

###Description
This app is used mainly for Release tracking. The risks and dependencies of all teams in a Scrum Group will be visible and editable from this app.
![app image](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/Risks%20and%20Dependencies%20Tracking.PNG)