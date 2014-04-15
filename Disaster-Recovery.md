Something has gone wrong. What do you do to recover?

***

# First: take a deep breath

Every group in Tangerine creates a backup group on a designated server when the group is created. These are continuously replicated and never deleted unless very specifically deleted. These backups are in turn backed up every single day up to a week, and less frequently thereafter.

# Figure out what happened

* Check the couchdb logs

# Get the data back

* If documents were changed or deleted, they can sometimes still be retrieved
    * [http://stackoverflow.com/questions/12133523/how-to-revert-changes-in-couchdb/12133557#12133557](http://stackoverflow.com/questions/12133523/how-to-revert-changes-in-couchdb/12133557#12133557)

* If the database is gone, our backups should contain copies and can be restore the database from there.
  * Even in the astronomically rare event that our backups and the weekly backups are all gone, data from active projects should still be on the tablets. The next upload from the tablets will upload all previous data from the tablet as well. But remember, the more data uploaded the longer it will take. 
  * This will not push all of the assessments, subtests and questions. Though they still exist on the tablets as well. If these need to be restored as well, that is possible by switching Tangerine to Satellite mode.

# Fix the problem so that it won't happen again

* Are those backups working? Check every week. Have a script that checks every week.

* Accidentally deleted the database on the server? Find a way to not allow that. Can we restrict this to just one user that you never use? Change your local couchdb build to use a different background color. Maybe a greasemonkey script that changes the background color when you are on the server - so it is obvious where you are.