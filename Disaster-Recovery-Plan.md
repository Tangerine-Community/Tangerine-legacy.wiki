Things have gone wrong. What do you do to recover?

# Figure out what happened

* Check the couchdb logs: [http://tangerine.iriscouch.com/_log?bytes=100000](http://tangerine.iriscouch.com/_log?bytes=100000)

# Get the data back

* Were documents accidentally deleted/changed? See this post for code on how to revert changes: [http://stackoverflow.com/questions/12133523/how-to-revert-changes-in-couchdb/12133557#12133557](http://stackoverflow.com/questions/12133523/how-to-revert-changes-in-couchdb/12133557#12133557)

* Is the database gone? We should have continuous replication of the main database to another server. Restore the database from there.

* No backups? Check with the hosting provider for backups. Still no luck? Data from active projects should still be on the tablets. Couch push the appropriate branch/version from github (look here for clues: https://github.com/Tangerine-Community/Tangerine/commits/master) back to the central server. Saving to the cloud from the tablets will push all of the data from the tablets (expect this to take longer because all data must be sent). This will not push all of the assessments, subtests and questions though - they exist on the tablets but they are not included during a cloud save. One approach to get these back would be to add an upload assessments button to the app. The tablets would then in-app-update and use the upload assessments button to send the assessments back to the central server.

# Fix the problem so that it won't happen again

* Are those backups working? Check every week. Have a script that checks every week.

* Accidentally deleted the database on the server? Find a way to not allow that. Can we restrict this to just one user that you never use? Change your local couchdb build to use a different background color. Maybe a greasemonkey script that changes the background color when you are on the server - so it is obvious where you are.