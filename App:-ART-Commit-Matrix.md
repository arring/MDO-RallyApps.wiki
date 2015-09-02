## ART Commit Matrix
###Use for Release Planning
![Release Planning Mode](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/ART%20Commit%20Matrix.PNG)

During Release planning, this app is used in conjunction with the [Team Report App](https://github.com/arring/MDO-RallyApps/wiki/App:-Team-Report). All the teams will get together and use the Team Report App as part of their Release planning. Something they have to do is disposition their commitment for each of the Portfolio Items in any Trains they contribute to. Teams can disposition themselves as one of:
- Committed
- Not Committed
- N/A
- Undefined

The Columns in the matrix are the Teams that have dispositioned themselves for at least 1 portfolio Item in the scoped Scrum Group, and the rows are the portfolio items for the scoped Scrum Group. The `Normal View` is what should be used during release planning, since this view color codes the cells and headers red if a team is not committed or a portfolioItem does not have work planned in the release.

The Trains' Chief Engineers should disposition the MoSCow of the Portfolio Items on the Left column, and flag any teams that they expect to be committed to particular portfolio Items.

###Use for Release Tracking
![Release Tracking Mode](https://github.com/arring/MDO-RallyApps/blob/wiki-images/Rally%20App%20snapshots/ART%20Commit%20Matrix%202.PNG)

The % Done view allows the Chief Engineer to track the progress of the scrums contributing to their portfolio items, and see if they are on track to get their work done before the end of the release.

The color coding algorithm follows Rally's [Coloring Algorithm](https://help.rallydev.com/track-portfolio-items#coloralg).

###Permissions
You should give all people on scrums that contribute to the portfolio items, editor access to the portfolio item projects. You should also give the Chief Engineers editor access to the portfolio item projects