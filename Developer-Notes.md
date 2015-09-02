### Directory Strucutre
All the apps are in the `src/` folder, and all the generated output files are in the `dist/` folder and the test apps are in the `test/` folder. You can go edit and add apps to the src as long as they follow the conventions of the other apps. Do NOT `npm install` stuff for your apps, instead, if you need devDependencies for your app,
install them in the root directory

### Coding Conventions
- Directories must be `CamelCasedWithALeadingCapitalLetter`
- files must be `words-with-hyphens.html`
- reusable components:
  - go in the `lib/` folder
  - have public methods that do NOT start with an underscore
  - have private methods that do start with an underscore
- apps that should work with any workspace should go in `src/WorkspaceGenericApps/`
  - this means that you cannot make any assumptions about the workspace structure
    - this refers to portfolioItemTypes, ScheduleStates, Horizontals, Trains, etc...
- all apps: 
  - should extend from `Intel.lib.IntelRallyApp` instead of `Rally.app.App`
  - should have all methods NOT start with an underscore

### Branching and Release Pattern
`master` branch has all stable apps in the `dist/` folder. There should be a new `git tag` and release every quarter. __It is imperative that master branch only has apps that do not have bugs__.

When we roll out the new release of intel apps each quarter, we first merge master with all stable development branches and then run `npm run build`. Then we `git tag <next version>` and then update all the READMEs and Wiki pages.

You should branch off of `master` and only merge back with master branch when your app is ready for production and has no bugs. When you merge your branch back with `master`, you need to run `npm run build` before you `git push origin master`, and then update the wiki for your app, following the same pattern for the wiki in the other apps.

### Root-Level Directory Commands
- To install: (must have git, npm, and node in PATH)

		git clone
		npm install -g rally-app-builder sm-rab jshint
		npm install

- To build dist/ files: `npm run build`
- To Test: `npm run test` _(not yet implemented)_
- To Lint: `npm run lint` _(not yet implemented)_

### Developing Locally Notes

There are a few reasons why it is easier to develop some apps in rally using the copy/paste method instead of developing locally:

- `Rally.environment` is not set. You can't do `Rally.env.Environment.getContext()` or get the current user, project, workspace etc.
- CORS, cookies, and iframes: we have no access to Rally's auth cookies when pointed
	at localhost, or using the `file:///` protocol so we use JSONP for the "Posting" to Rally.
	This doesn't work for updating Dependencies, Risks, or other Custom Fields that make
	the GET request URL too long for JSONP. (The POST data gets put in the URL since you 
	cant make a JSONP GET with a request body.
- Hangman Tokens: Rally's server needs to render the `__PROJECT_OID__` and other hangman
	variables you have in your code. 
- `rab run` doesn't work when you have `../../<rest of path>` in your config.json file because it ignores the `../../` -- one way around this is to open `App-Debug.html`
	- _Workaround_: using the `file:///` protocol in your browser, which uses the relative links correctly.
	- _Workaround_: creating a simple express server that serves the files (avoiding the `file:///` protocol)

### Wsapi Notes

- Do not use `ProjectScopeDown` for work items! It sometimes does not work correctly. Its better to first get the Parent Project -> then get the child projects from it (usually by getting all projects and then filtering by ones under the Train Project) -> then create a query with a bunch of `(project.ObjectID = ...)` OR'ed together. 

- You might create an app that loads userStories for a given release. The CORRECT filter for getting userStories under portfolioItems for a given release is: `((Release.Name = "Q113") OR ((Release = null) AND (<lowestPortfolioItemType>.Release.Name = "Q113")))`. This filter will get all stories in Q113 or stories not attached to a release, but their portfolioItem is attached to release Q113

- When fetching the portfolioItem field for UserStories, you must ALWAYS use `<lowestPortfolioItemType>` instead of `PortfolioItem`. This is because the two fields are really quite different:
  - `<lowestPortfolioItemType>`: all nested userStories have this, even leaf stories.
  - `PortfolioItem`: only the direct children of leaf portfolioItems have this field. Leaf stories with parent stories have PortfolioItem:null, which is usually not what we want.

- you have to use `sdk 2.0rc3` instead of `sdk 2.0` because there is a weird issue in the sdk with `fetch:[]` fields and `compress:true` used together in queries. This bug makes some `fetch:[]` fields not return correctly
	
### Lookback API Notes

- When doing Lookback queries for stories, you almost always want just the child stories, so you should add to the find field: `Children: null`. If you have `Release: <releaseOID>` already in the find, you dont need to worry about it, since only leaf stories can be tied to a Release.

**Best Practice:**

* Use as big of `pagesize `as possible (20000 for lookback).
* Use `parallelLoader `instead of built in snapshot stores: it is faster.
* Use `compress:true`, it is always faster.
* Avoid using `$in $and, $or,` `_ProjectHierarchy `and `_ItemHierarchy` in your queries as much as possible, they slow the query down a ton. Instead, it is much faster to get the `Releases `or `Projects `from `WSAPI `beforehand and then send a request for each of them (can be order of magnitude faster). 
	- Also using `_ProjectHierarchy `and `_ItemHierarchy `can end up giving you permission errors, unless you use `removeUnauthorizedSnapshots:true`. But using this method is recommended against anyways. So I can’t think of a good scenario when you would want to use these 2.
	- Think of the queries this way: better to make many simple queries than 1 really complex query.

### Testing Notes
- I tried to mess with selenium, but that was way too much work.
- I tried writing jasmine tests for developing locally but that didn't work for apps that I couldn't develop locally, and it also was way too much work for the benefit.

I eventually settled on writing custom app tests for a few things in the `test/` folder. This seemed to be the best way to test individual components, or interfaces or whatever.

The fastest way to test the actual apps is by creating custom apps that are __Private__, which means you don't share them with any projects. Then you mess around with the app and come up with all use situations and test them manually. I mean, come on, how do you automate testing for a platform that requires authentication and places you apps in IFRAMES, and is super slow? You cant. Manually testing FTW.

### Note on permissions
Many errors occur due to lack of proper permissions to edit projects. You need to be a workspace admin to edit the workspace configuration app. You need to have editor privileges to any project you want to edit. Make sure to communicate these permission requirements in your Wiki page and READMEs for your apps.

### You ready to Develop Rally Apps?
yay!