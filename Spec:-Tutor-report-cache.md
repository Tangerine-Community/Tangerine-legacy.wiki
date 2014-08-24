# component name: SpudGun

This document should contain an always current document containing the intent, requirements, specifications, and relevant materials related to its operation.

# intent

To make data more accessible so reporting features will function without delay and users can see broad summaries of the collected data.

# context

They worked fine on smaller scales but we should assume hundreds of thousands of documents and be very conservative with what we load in memory.

# Requirements

1. Save time when communicating with CouchDB.

# Specifications

1. requests are to be made through a wrapper class SpudGun
2. requests specify a view and keys
  * each request is indexed with three primary keys
    1. the url of the view without the hostname.
    2. a hash of the map/reduce function of the view.
    3. the key being requested from the view.
3. SpudGun ensures all responses needed are cached
  * If not, new requests to couch are made and those responses are cached.
  * When they are, return them from the database.
4. All calls to SpudGun are to implement an iterator pattern with `hasNext`, `getNext` methods. 

# gotchas

* Some keys to views will have multiple rows returned. Handle them as arrays in the response.
* Remove the `{ total_rows:"", offset:"", rows:[] }`