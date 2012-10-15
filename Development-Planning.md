This document is meant to be a discussion about what upgrades are planned for Tangerine and an outline of the planned changes to the application.

# Testing Framework

The ideal is a continuous integration solution that allows for testing in multiple contexts. CucumberJS and Zombie appear to satisfy both of those requirements.

## Continuous integration

Testing should run automatically during development and warn if changes are made that cause tests to fail.

## Multiple contexts

Ideally the same testing framework will test in multiple environments.

  * Multiple browsers (Chrome, Firefox, Safari, IE)
  * On Mobile devices (Kindle, Nexus, Galaxy S III, etc.)

Additionally, the different facets of Tangerine will be tested as well.

  * Enumerator and admin users
  * Server, mobile, class

# Front End

These updates concern the usability and flow of the website as seen by humans.

## Dashboard for clients

Users who are not us frequently ask for the same things, mainly how do I bring in other users to help me and how do I see the results? 

### Groups

The groups section of the dashboard should show a who is currently a member of a group and who has permissions to read and who has permissions to change. If you are an administrator in the group you have the ability to add and delete users from the group.

### Results

#### First layer

Results should be listed by date. Each date should show be total results captured and how many incomplete. 

i.e. [10-Oct 50 Results (5 Incomplete)] _in graphical form_

#### Second layer

Once a date is selected results are grouped by enumerator as well as a count for their collected results.

# Back end

## Security

With a few modifications to the way we use CouchDB, we can offer a respectable measure of security.

### Groups = Databases

If we save everything that is related to a group (assessments and results) into a separate database we can take advantage of CouchDB's `reader` and `admin` privileges, which will give our clients better control over their data.

#### Note
	
	This would also require us to save the Tangerine application files (all javascript) to the database as well. While it's easy, it would be wise to monitor the versions well. One solution might be to allow users to select from previous versions, which we keep located in several databases on iris couch.com.  

### Robbert (sic), the security bot

Robbert will be a middle man to modify our IrisCouch server's sensitive information. The calls will be done from our Drupal site at the beginning of a Tangerine session.

Robbert's duties will include

    * Creating databases
    * Creating groups
    * Creating the first admin user


# Deployment

## Tangerine Satellite

Edits frequently occur in the field where internet connectivity is low. The satellite will be a local laptop deployment of Tangerine in server mode.

### Spawning

By asking the satellite for an APK link, a la Coconut, the Satellite will provide installable APKs based on its own version.