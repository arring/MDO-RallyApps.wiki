##Risk Master Editor
_[Link To Code](https://raw.githubusercontent.com/arring/MDO-RallyApps/master/dist/Risk%20Master%20Editor.html)_

###Prerequisites
- __Workspace Configuration__: A workspace admin needs to first add the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration) and configure all the required fields.
- __Add Custom Fields__: 
  - add `c_usDbKey(string)` field on `HierarchicalRequirement`
  - add `c_usDbValue(text)` field on `HierarchicalRequirement`
- __Private App__: Workspace Admins must create a non-shared app for this.

###Description
This app is used to manually edit/delete the `Risks` stored in the `User Stories` on the storage project specified in the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration). The `Risk` values are obfuscated in the `User Stories`, so this app allows the Workspace admin to view/edit/delete the un-obfuscated JSON values for the `Risks`.
![app image](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/Risk%20Master%20Editor.PNG)
