##Risk Swimlanes
_[Link To Code](https://raw.githubusercontent.com/arring/MDO-RallyApps/master/dist/Risk%20Swimlanes.html)_

###Prerequisites
- __Workspace Configuration__: A workspace admin needs to first add the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration) and configure all the required fields.
- __Add Custom Fields__:
  - `c_usDbKey(string)` field on `HierarchicalRequirement`
  - `c_usDbValue(text)` field on `HierarchicalRequirement`
- __Share the custom App with the Scrum Group Project Records__: For example, if you have a Scrum Group project called "Train A", whose portfolio items live in "Train A Portfolio", you only need to share the app with "Train A" project. Then scope to "Train A" to view this app.
- __Permissions__: All people on the scrums as well as the Chief Engineers for the Trains should have editor access to the storage project defined in the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration) and configure all the required fields.

###Description
The Risk Swimlanes is a kanban app that uses cards to represent user stories, similar to Rally's built in Kanban app. You can add Risks, remove Risks, edit Risks, or move Risk cards between columns and swimlanes by dragging them. This app is used mainly in Release tracking, but can be used in Release planning as well.
![swimlanes image](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/Risk%20Swimlanes.PNG)