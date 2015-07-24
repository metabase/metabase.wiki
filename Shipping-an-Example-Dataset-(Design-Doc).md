# Abstract

Metabase should ship with an example dataset so evaluators have a shorter path to interesting functionality and new users can get a better feel for the intended use cases of Metabase.

# Sample User Story

Lucky, employee of fictional company Geographical Tips, Inc. (herein after, "the company"), is evaluating Metabase to see if it's a good fit for the company's analytics needs. She doesn't want to bother Mikey, the busy DevOps engineer, by asking him to set up a data warehouse so she can evaluate Metabase with the company's actual data. If Lucky likes Metabase, she'll do that later. But for now she'd just like to play with a toy dataset and see what Metabase has to offer. But this toy can't be too "Fischer-Price", as they say. It really has to wow her if she's going to go forward with Metabase.

# Expected

Metabase ships with an example dataset meeting the requirements below.

# Actual

Metabase does not yet ship with any example datasets.

# Requirements

*  The example dataset should ship with Metabase -- no additional downloads necessary
   *  This means it should be fairly small
*  This dataset should be able to change over time without breaking queries built with previous versions of it. 
   *  Probably means we should have some notion of "versioning" the dataset
*  The dataset should not be deletable
   *  Each individual user should be able to "hide" the dataset and associated Dashboards and Cards, however
*  The dataset should ship with some example Dashboards and Cards
   *  These should be specific to each User, i.e. if one User edits an example Card it should not affect other Users


# Questions

*  How should we package up the example dataset?
*  How can we script creation of example Cards and Dashboards?
*  How will we make the example datasets "hidable"?

# Possibilities

### Shipping the Dataset

*  Ship a SQL dump, loadable into ______?
   *  Hard to do this in a way that'd work with multiple DBs
   *  Would need to write code to load this SQL dump
*  Ship a EDN file and load data using augmented version of the test data loading code
   *  Makes the test data easier to edit
      *  This is only really useful when we're creating the test data initially, however
   *  Minor changes needed to existing code
   *  Can (theoretically) load test data into H2, Postgres, or Mongo
*  Ship data in some other format (e.g. JSON)
   *  Makes editing the data more convenient for people who don't use Emacs
   *  Would be similar to loading data from EDN files but would require further extensions to data loading code to allow it to handle new format
*  Load dataset into memory (i.e. in-memory H2 DB) every time MB launches
   *  Unnecessarily complicated
*  Proposed Solution: Ship a plain H2 file
   *  Fastest & Simplest solution
   *  Can have some dev script to automatically generate this H2 file from a source EDN (etc.) file

### Example Cards & Dashboards

*  Create one global set of example Cards & Dashboards upon setup
   *  When a user edits one, fork the global version somehow
      *  This sounds complicated  
*  Proposed Solution: Add code to create new private Cards & Dashboards for each User when they are created
   *  Users can edit away without affecting others

### Hiding

*  Add new `hidden` column for Cards & Dashboards. Add new API endpoint to hide/unhide all example Cards & Dashboards for the current user.
   *  Existing API code will need to be adjusted to respect `hidden`.
   *  UI changes will be needed to expose this functionality
   *  Feels somewhat over-engineered
*  No special treatment for example Cards & Dashboards
   *  Users can delete them when they get tired of them
      *  No way to undo this action
   *  Simplest solution
   *  No UI changes needed
*  New column on User `hide_examples`.
   *  API endpoints can check this property and exclude example Cards & Dashboards when applicable
      *  Messy
   *  Requires UI changes
*  Proposed Solution: Add a new API endpoint to delete all example Dashboards & Cards for the current User, and possibly one to re-create them.
   *  No schema changes needed
   *  Recreating example Cards & Dashboards can reuse code used to create them initially
   *  UI changes will still be needed  
   *  If a User changes their example Dashboards/Cards, "hides" (i.e. deletes) them, and "unhides" them (i.e. recreates), their changes will be lost
      *  I don't think this will really be a huge issue in practice
   *  This feels like a good compromised between overly simple and over-engineered

### Blocking Deletion of Sample Data

*  Add new `undeletable` column to Database
   *  The example DB would be the only one where this is `true`
   *  Would work for multiple example datasets
*  Hide the Example Dataset from the Databases List in Admin
   *  Potentially confusing; usefulness of example dataset somewhat diminished as users won't be able to poke around the admin pages
      *  Maybe this is a good thing -- do we want to let admins do things like change dataset special types, etc?
*  Proposed Solution: Treat Example Dataset as a Special Case
   *  Just add a bit of code to check that a Database being deleted isn't the example dataset
   *  Simple

## Versioning
*  Implement some sort of complex versioning system for example datasets
*  Proposed Solution: Give new versions of the dataset different DB filenames
   *  That way, the old data would still be around for users upgrading