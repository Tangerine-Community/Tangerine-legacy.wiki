From time to time you want to be able to use the Tangerine server offline, either because of poor internet connections or non-existant internet connections. A satellite lets you make edits on assessments and then sync them back to the server. If someone else has also been making edits you are able to resolve the conflicts on the server.

At this time setting up a satellite is a bit of a multi-stepped process. Please bear with us.

  1. Download **Apache CouchDB 1.5.0** [Mac](http://www.apache.org/dyn/closer.cgi?path=/couchdb/binary/mac/1.5.0/Apache-CouchDB-1.5.0.zip
) | [Win](http://www.apache.org/dyn/closer.cgi?path=/couchdb/binary/win/1.5.0/setup-couchdb-1.5.0_R16B02.exe)

  2. Open up the admin tool on your local CouchDB, [Fauxton](http://localhost:5984/_utils/fauxton/)

  3. Go to the replicator and put in the settings we told you to.
 
     **Source** http://YOUR_ADMIN:YOUR_PASS@THE_HOST/group-YOURGROUP

     **Target** /tangerine 

     **Create Target** checked
 
  4. Edit [this document](http://localhost:5984/_utils/fauxton/#database/tangerine/settings)
     Make it say `"context": "satellite",` and `"adminEnsured": false,` 

  5. [Log in](http://localhost:5984/tangerine/_design/ojai/index.html) and enjoy your satellite!


![Tangerine Satellite](http://www.tangerinecentral.org/sites/default/files/Tangering%20Satellite%20Logo_0.jpg)