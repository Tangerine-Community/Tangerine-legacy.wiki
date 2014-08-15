#### A guide to understanding how the program works

----

This is a quick guide meant for developers to give an overview of the structure of Tangerine. 

## Basic stack

At it's core, Tangerine is a [CouchApp](http://couchapp.org/). Meaning that we use [CouchDB](http://couchdb.apache.org/) to 1) serve our JavaScript files and 2) save the data we generate.

We use [CoffeeScript](http://coffeescript.org/) because it's simplifies our development. We compile .coffee files to .js files with the help of a Ruby Gem called [listen](http://github.com/guard/listen), which basically runs a ruby script (e.g. `coffee -bc #{match}`, `couchapp push` ) whenever a *.coffee file is changed. We do some other fancy stuff there too but that's the gist of it. We also use `less` to make CSS.

That's it. Each branch should have an up to date `README.markdown` file with more detailed info.

## Android-ing

[Android-Couchbase-Callback](https://github.com/couchbaselabs/Android-Couchbase-Callback) is a combination of [Apache Cordova](http://incubator.apache.org/cordova/) and [CouchBase](http://www.couchbase.com/)(a CouchDB server). Android-Couchbase-Callback (ACC), takes all the complexity out of turning a CouchApp into an Android APK. Although we primarily use Android devices (Kindles), Cordova was meant to be used with most major mobile platforms, making the job of adapting to iOS or even Blackberry a much easier process.

## The Application

[Backbone.js](http://backbonejs.org/) provides a lightweight framework for handling models, collections, views, hash routes (#do/something/1122), and UI events. [Backbone-couchdb](http://janmonschke.com/projects/backbone-couchdb.html) allows us to persist data to CouchDB.

### Structure

It's all about collecting data. User makes an `Assessment`, adds `Subtests` and runs the assessment on mobile devices to create `Results` that get synced to a central location and exported to CSV. 

Subtests come in flavors called `Prototypes` (grids, surveys, location, etc).

### More

Stay tuned.