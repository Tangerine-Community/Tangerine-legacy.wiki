_Todo: add screen shots_

From time to time you want to be able to use the Tangerine server offline, either because of poor internet connections or non-existant internet connections. A satellite lets you make edits on assessments and then sync them back to the server. If someone else has also been making edits you are able to resolve the conflicts on the server.

At this time setting up a satellite is a bit of a multi-stepped process. Please bear with us.

  1. Download **Apache CouchDB 1.5.0** [Mac](http://www.apache.org/dyn/closer.cgi?path=/couchdb/binary/mac/1.5.0/Apache-CouchDB-1.5.0.zip
) | [Win](http://www.apache.org/dyn/closer.cgi?path=/couchdb/binary/win/1.5.0/setup-couchdb-1.5.0_R16B02.exe)

  2. Open up the admin tool on your local CouchDB, [Futon](http://localhost:5984/_utils/)

  3. Create an admin user by selecting **Fix this** in the lower right. This is your local admin user for your machine only, not a Tangerine server user.

  4. Go to the replicator and put in the *settings that you have from your Tangerine admin*.
 
     **From** remote database: http://YOUR_ADMIN:YOUR_PASS@THE_HOST/group-YOURGROUP

     **To** local database: ANY_NAME_YOU_LIKE
 
    Wait for it to say it's done under the **Event** section.

  5. Hit **Overview**, go to ANY_NAME_YOU_LIKE and in the **Jump to** field type `settings` and press **enter**.
     Make these two settings say `"context": "satellite",` and `"adminEnsured": false,` 

  6. Log in to http://localhost:5984/ANY_NAME_YOU_LIKE/_design/ojai/index.html) and enjoy your satellite!


![Tangerine Satellite](http://www.tangerinecentral.org/sites/default/files/Tangering%20Satellite%20Logo_0.jpg)

## Troubleshooting

This process doesn't always go smoothly depending on what type of machine you're installing the Satellite. We've found that the following can be good places to check.

1. Make sure you follow all the steps listed here.

2. Try updating your group and replicating the database from the server again. _Contact an admin if you need help._

3. If replication does not seem to be working. Try turning off any security policies or firewalls and trying again. Especially if replication does not start or hangs at 0%. (See [status page](http://localhost:5984/_utils/status.html))

  _note: While CouchDB uses port 5984 for most of its API and user interface, it uses any number of ports during replication._ 

  If your replication hangs it can be useful to see what ports CouchDB is using, if another program is using the same port and sounds suspiciously like a security program, try to disable or kill it and then try replicating again. (e.g Cisco AnyConnect Secure Mobility Solution)