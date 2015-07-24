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
   *  This feels like a good compromise between overly simple and over-engineered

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


# Part 2 - Allen's Comments

awesome!  nice work.  couple small things ..

for the user story it should be less about setting up a new MB to try it out and more about a new user being added to an existing MB and being introduced to it for the first time.  So if `Rasta` was a smart Toucan and setup MB for the whole company and then invited `Lucky` to use it.  When `Lucky` accepts the invite and opens the app for the first time we want to provide some easy ways to guide the learning experience using a known dataset.  Then once `Lucky` has got the hang of things she can hide the examples and just use the tool normally.

a few other quick questions that popped into my head as I read the doc ..

1.  can we load up an H2 database from a file embedded in our uberjar?  what possible issues could go wrong here?
2.  how do we deal with setting up the metadata?  we’d want this fully filled out when it ships with MB.  upgradable with each version.
3.  when hiding the example data, how are we ensuring the example dataset isn’t a listed Database when the user has hidden examples?
4.  would each MB ship with all versions of the test data?  or just the current version?

so those are a few more things to talk over, but overall I think this is looking really good.  you can jot down some notes on the questions i raised above, but i’m happy with the level of detail in the doc already so i don’t think you need to spend more time on it.

since this affects quite a few things in the app i’d like to get everyone on the team together and do a quick review just to make sure we didn’t forget about something.  i’m thinking we can do this on Monday, get everyone to agree that the approach is solid, and then we are good to go.


# Part 3 - Cam's Response

1.  I'm about 95% sure there should be no problem loading an H2 file from within the uberjar. It will effectively just be another resource like our frontend files. Connections to H2 databases are already read-only anyway and if we were to make the H2 file ourself we could create an account without admin permissions as well

2.  The amount of metadata people have to enter manually is pretty low now since we do so much during Sync. For the few small things we need to do I think we can just do that directly in the code that loads the example data, or put the metadata markup itself in a separate EDN file. This would be basically the same as what we're doing with the test data, such as [Sad Toucan Incidents](https://github.com/metabase/metabase-init/blob/master/test/metabase/test/data/dataset_definitions/sad-toucan-incidents.edn) but without including the rows themselves:

    ```clojure
    [["incidents" [{:field-name   "timestamp"
                    :special-type :timestamp_milliseconds}]
     ...]
    ```

3.  Good question! :sweat: 

    *  We can add a `hide_example_dataset` column to `User` and use it for this case. 
    *  Or we could just do nothing. This only affects admins and IRL people shouldn't be spending too much time on the `Edit Databases` page, so I don't think it would be a huge deal-breaker. At any rate we could always sort the example dataset to the bottom of the list so it's out of the way and its "specialness" is emphasized. Personally I find this option preferable so we're not hiding things from admins -- we won't have "secret" Databases they can't see. If later we find this makes people very sad we always have the option to switch over to the first solution, but the converse isn't true.

4.  So I'm thinking we only need to create a new H2 DB when we release a new "major version" of the example dataset -- when the changes are significant enough to break existing queries. Things like adding new tables or columns wouldn't break existing queries and could constitute a new "minor version" of the example dataset; we could just ship the new augmented DB in place of the old one.

    So there's two ways we can go about this. 

    *  We can copy the H2 DB file over to some permanent location locally upon setup, and then only ship the current version of the dataset in each JAR. 
    *  We can ship each (major) version of the DB in the JAR, and at some point in the future drop support for older major versions of the example dataset, and stop shipping them with the JAR.

    With that said, I think the answer to this question depends on: 

    *  how often we expect to ship new major versions of the example data
    *  how big the physical DB files themselves will be (taking the JAR's ZIP compression into account). 

    If we're shipping new major versions rarely and the compressed DB file is fairly small (< 1 MB), we can go with the second option. We wouldn't have to worry about dealing with non-persistent (e.g. Docker) filesystems since we wouldn't be writing anything to the FS. If the data turns out to be pretty big, or we change it a lot, we'll need to figure out a way to make the first option work. Dealing with non-persistent filesystems will be a challenge we'll have to address.

    I have a feeling the second option will be good enough for our purposes; we can always switch over to the first option if this assumption proves incorrect.