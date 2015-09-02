##SAFe Custom Field Editor
_[Link To Code](https://raw.githubusercontent.com/arring/MDO-RallyApps/master/dist/SAFe%20Custom%20Field%20Editor.html)_

###Prerequisites
- __Workspace Configuration__: A workspace admin needs to first add the [Workspace Configuration app](https://github.com/arring/MDO-RallyApps/wiki/App:-Workspace-Configuration) and configure all the required fields.
- __Add Custom Fields__:
  - c_MoSCoW on the lowest PortfolioItem (type: String)
  - c_TeamCommits on the lowest PortfolioItem, (type: Text)
  - c_Dependencies on HierarchicalRequirement, (type: Text)
- __Private App__: Workspace Admins must create a non-shared app for this.

###Description
![app image](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/SAFe%20Custom%20Field%20Editor.PNG)

This app is used to manually edit/delete any malformed or incorrect data in the custom fields used in the SAFe apps. It allows the workspace admin to manually edit/delete the raw JSON objects which are obfuscated and stored in the Rally Preferences.