**[Back to the Table of Contents](https://github.com/metabase/metabase/wiki/Writing-A-Driver)**

# Does this chapter apply to you?

This chapter really only applies to drivers you intend to submit as a PR. **If you do not intend to submit your driver as a PR, whether it works is not my concern :wink:, and you can feel free to write as many or as few tests as you like.** 

Running the core test suite, as described below, is a good way to check that your driver is doing what's expected, but only works out of the box for drivers that live in the core Metabase repository (as opposed to ones shipped as separate plugins). We'll need to use the `include-all-drivers` Leiningen profile to have access to both the core Metabase project and the driver project's `source-paths` and `test-paths`. 

Of course, you can create a new Leinigen profile that pulls the `test-paths` from the Metabase core project into yours, but explaining how to do this is beyond the scope of this guide. If you are an advanced Clojure user, something like that should be no problem, so have at it; if your eyes glazed over reading that, your best bet is to move your driver into the Metabase repo and test it that way.

# Test Extensions 

Before submitting a PR to add a driver, you'll need to make sure it's tested. Luckily, you don't need to write a huge set of tests yourself -- Metabase defines a huge suite of tests that automatically run against all drivers, and can run against yours as well. To run these tests, Metabase needs to know how to create new databases and load them with test data, and some information about what it can expect from the created database; like the driver itself, you'll need to write a series of method implementations for special *test extension* multimethods.

Test extensions are simply additional multimethods used only by tests; like the core driver multimethods, they dispatch on the driver name as a keyword, e.g.


## Test Extensions Basics

### File Organization

**Test extensions for a driver usually live in a namespace called `metabase.test.data.<driver>`**. If you intend to submit your driver as a PR, you've already organized your files the way you're *required to organize them for drivers submitted as PRs [as described in Chapter 2](https://github.com/metabase/metabase/wiki/Writing-a-Driver:-Packaging-a-Driver-&-Metabase-Plugin-Basics#drivers-shipped-as-part-of-the-core-metabase-repo-but-packaged-as-plugins)*, and your files should look something like:

```clj
metabase/modules/drivers/mongo/project.clj                         ; <- deps go in here
metabase/modules/drivers/mongo/resources/metabase-plugin.yaml      ; <- plugin manifest
metabase/modules/drivers/mongo/src/metabase/driver/mongo.clj       ; <- main driver namespace
```

To that, we'll add:

```clj
metabase/modules/drivers/mongo/test/metabase/test/data/mongo.clj   ; <- test extensions
```

Your method implementations should live there.

### Where are Test Extension Methods defined?

Metabase test extensions live in the [`metabase.test.data.interface`](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/interface.clj) namespace. Like the core driver methods, `:sql` and `:jdbc-sql` implement some of the test extensions themselves, but define additional methods you must implement to use them; see the [`metabase.test.data.sql`](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/sql.clj)
and [`metabase.test.data.sql-jdbc`](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/sql_jdbc.clj) namespaces.

These namespaces are named `metabase.test.data.*` for legacy reasons and may be changed in the future to something that actually includes the term `test-extensions`; in the meantime, please future-proof your code by requiring those namespaces using the following aliases:

```clj
(require '[metabase.test.data.interface :as tx]) ; tx = test extensions
(require '[metabase.test.data.sql :as sql.tx])   ; sql test extensions
(require '[metabase.test.data.sql-jdbc :as sql-jdbc.tx])
```

### Registering Test Extensions

Like the driver itself, you need to register the fact that your driver has test extensions, so Metabase knows it doesn't need to try to load them a second time. 

## Test Extension Utility Functions

`db-test-env-var-or-throw`

## Loading Data

### Database Definitions

### Test Extensions for Loading Data

*  `tx/dbdef->connection-details`
*  `tx/create-db!`

## Other Test Extensions

*  `tx/format-name`


# Test Extensions for SQL Databases

# Test Extensions for SQL Databases that have a JDBC Driver

# Running Tests and Linters

Now that you've written all your tests, running them should be a piece of cake. Simply include all the drivers you'd like to run tests against in the `DRIVERS` environment variable and run `lein test`:

```bash
DRIVERS=mongo lein test
```

You can run tests against multiple drivers by separating names with a comma.

Run the linters as follows:

```bash
lein eastwood && lein docstring-checker && lein bikeshed && ./bin/reflection-linter
```

The linters use the `include-all-drivers` profile to automatically include your driver's source paths.

**Make sure tests are passing for you driver and the linters don't find any problems before submitting a PR.**

# Setting up CI

# Chapter Summary

*  Metabase can automatically test your driver, but you need to add *test extensions* first.
*  You can run tests against a certain driver by using the `DRIVERS` environment variable.
*  Tell CircleCI how to set up a docker image for your database and run tests against it by editing [`.circleci/config.yml`](https://github.com/metabase/metabase/blob/master/.circleci/config.yml)
*  **Make sure all tests and linters are passing and that you've added CI instructions to `.circleci/config.yml` before submitting a PR**.

# Up Next