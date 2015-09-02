###Data Integrity Dashboard
_[Link To Code](https://raw.githubusercontent.com/arring/MDO-RallyApps/master/dist/Data%20Integrity%20Dashboard.html)_

###Prerequisites
- __Workspace Configuration__: A workspace admin needs to first add the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration) and configure all the required fields. Otherwise it wont work for Train or Horizontal scoping, just scrum scoping.
- __Share the custom App with all projects__: this app will work with all projects, regardless of where it is in the project hierarchy.
- __Permissions__: no unusual permissions should be needed for this app, since people will be mostly fixing data integrity issues with userStories in their own scrums.
This app is used to make sure the work items in Rally do not have issues with them, so everyone has a more accurate picture of the state of their work. The app allows you to scope to a Scrum, ScrumGroup (Train), or Horizontal, and view data integrity issues for each scoping. 
- __Set Vertical/Horizontal mode__: There is an app setting that allows you to go into `Horizontal Mode` or `Vertical Mode`. Typically, you will want to create two different custom apps if you want to have both modes available.

####DI Dashboard in Vertical Mode
This mode shows Train data integrity issues or scrum data integrity issues, depending on what project you scope to. The Pie chart and Heatmap show you the breakdown of issues. The integrity indicator in the top right corner will show you the % correct of user stories for the release.
![DI Dashboard Vertical Mode](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/ART%20DI%20Dashboard.PNG)

####DI Dashboard in Vertical Mode With a tooltip on the Heatmap
Clicking on a cell on the heatmap will allow you to get more detailed information about the data integrity issues.
![DI Dashboard Heatmap Tooltip](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/ART%20DI%20Dashboard%20-%20With%20Tooltip.PNG)

####DI Dashboard in Horizontal Mode
This mode shows Horizontal integrity issues or scrum data integrity issues, depending on what project you scope to. The charts and grids show the same stuff as in Vertical mode, but instead of aggregating scrums in a Train, it aggregates scrums in the Horizontal.
![DI Dashboard Horizontal Mode](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/Horizontal%20DI%20Dashboard.PNG)

####DI Dashboard in Horizontal Mode With a TeamType filter applied to the Charts and Grids
You can apply filters to the Train or Horizontal you are scoped to using comboboxes, such as in this snapshot, where a specific TeamType is filtered for the Horizontal.
![DI Dashboard Horizontal Mode With Filter](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/Horizontal%20DI%20Dashboard%20-%20TeamType%20Filter.PNG)