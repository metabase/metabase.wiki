### NOTE: This guide is written for Metabase 0.31.0 and earlier. A [new driver architecture is being developed for Metabase 1.0](https://github.com/metabase/metabase/pull/9087), and this guide will be updated by the end of December 2018 to reflect these changes. Please contact @camsaul with any questions

Follow this guide and you'll have a driver for [Visual FoxPro '98](https://en.wikipedia.org/wiki/Visual_FoxPro) in no time. :yum:

### The Basics :heart_eyes_cat:

*  Add dependencies needed by your driver to [`project.clj`](https://github.com/metabase/metabase/blob/master/project.clj)
   *  If you plan on submitting a PR for you driver, make sure these dependencies are [aGPL](https://github.com/metabase/metabase/blob/master/LICENSE.txt)-compatible
   *  For drivers that are dependent on a JAR that is *not* distributable under the terms of the aGPL, Metabase provides a workaround in the form of a `plugins/` directory. Metabase automatically adds all JARs in this directory to the classpath *at run time*; take a look at the [Oracle driver](https://github.com/metabase/metabase/blob/master/src/metabase/driver/oracle.clj#L221) and [associated documentation](https://github.com/metabase/metabase/blob/master/docs/administration-guide/databases/oracle.md) to get a sense of how this works and how to implement similar functionality yourself. 

       When developing via `lein ring server`, you should create the `plugins/` folder in the project root, i.e. the same directory `project.clj` is in.

       Please note that including custom JARs inside `plugins/` will not include them in the uberjar when you build it. If you need behavior like this for your own custom builds, consider using a Leiningen plugin like [`lein-localrepo`](https://github.com/kumarshantanu/lein-localrepo). Keep in mind however that drivers requiring local dependencies via `lien-localrepo` aren't something we'd be able to merge into the Metabase itself. See [this GitHub issue](https://github.com/metabase/metabase/issues/3306) for further discussion.

 
*  Each Metabase driver is a [record type](http://clojure.org/datatypes) that implements:
   *  [`getName` from `clojure.lang.Named`](https://github.com/clojure/clojure/blob/master/src/jvm/clojure/lang/Named.java#L18)
   *  The [`IDriver` protocol](https://github.com/metabase/metabase/blob/master/src/metabase/driver.clj#L45).
*  Default implementations for many methods in `IDriver` live in `metabase.driver/IDriverDefaultsMixin`.
*  Drivers are referred to in many contexts by a keyword name such as `:mysql`.
*  Drivers are expected to live in a namespace that matches the form

   ```clojure
   metabase.driver.<driver-name>
   ```

   e.g. `metabase.driver.mysql`.
*  Once you create your driver, you register it with a call to `register-driver!`:

   ```clojure
   (metabase.driver/register-driver! :foxpro98 (FoxPro98Driver.))
   ```

##### A Quick Example :fast_forward:

```clojure
(ns metabase.driver.foxpro98
  "FoxPro '98 driver."
  (:require [metabase.driver :as driver]
            [metabase.util :as u]))

(defrecord FoxPro98Driver []
  clojure.lang.Named
  (getName [_] "FoxPro '98"))

(u/strict-extend FoxPro98Driver
  driver/IDriver
  (merge driver/IDriverDefaultsMixin
          {:can-connect?          (constantly true)
           :describe-database     (fn [_ database]
                                    {:tables #{{:name "table", :schema nil}}})
           :describe-table        (fn [_ _ table]
                                    {:name "table"
                                     :schema nil
                                     :fields #{{:name "field", :base-type :type/Text}}})
           :field-values-lazy-seq (constantly [])
           :details-fields        (constantly [{:name         "meaning-of-life"
                                                :display-name "The Meaning of Life"
                                                :default      "42"}])
           :mbql->native          (fn [_ query] query)
           :execute-query         (fn [_ query]
                                    {:columns [:field]
                                     :rows    [[(:meaning-of-life (:details (:database query)))]]})}))

(driver/register-driver! :foxpro98 (FoxPro98Driver.))
```

That's it. Take a look at the [MongoDB Driver](https://github.com/metabase/metabase/blob/master/src/metabase/driver/mongo.clj)
or [Druid Driver](https://github.com/metabase/metabase/blob/master/src/metabase/driver/druid.clj) for a real-world example. :+1:

### SQL Drivers :car:

Since SQL DBs are *fairly* similar, a "superclass" of sorts exists for SQL drivers that piggybacks off of [JDBC](https://en.wikipedia.org/wiki/Java_Database_Connectivity). Drivers that implement the [`ISQLDriver` protocol](https://github.com/metabase/metabase/blob/master/src/metabase/driver/generic_sql.clj#L23) can use the `IDriverSQLDefaultsMixin`, which provides implementations for most of the methods in `IDriver`.

They say a picture :camera: is a 100 words, so take a look these at real-world :earth_asia: examples, and use those as guides:

*  [BigQuery](https://github.com/metabase/metabase/blob/master/src/metabase/driver/bigquery.clj)
*  [Crate](https://github.com/metabase/metabase/blob/master/src/metabase/driver/crate.clj)
*  [H2](https://github.com/metabase/metabase/blob/master/src/metabase/driver/h2.clj)
*  [MySQL](https://github.com/metabase/metabase/blob/master/src/metabase/driver/mysql.clj)
*  [Oracle](https://github.com/metabase/metabase/blob/master/src/metabase/driver/oracle.clj)
*  [Postgres](https://github.com/metabase/metabase/blob/master/src/metabase/driver/postgres.clj)
*  [Redshift](https://github.com/metabase/metabase/blob/master/src/metabase/driver/redshift.clj)
*  [SQLite](https://github.com/metabase/metabase/blob/master/src/metabase/driver/sqlite.clj)
*  [SQL Server](https://github.com/metabase/metabase/blob/master/src/metabase/driver/sqlserver.clj)

The BigQuery driver is unique in that it doesn't piggyback off of a JDBC driver like the other SQL drivers. It still reuses several generic SQL driver components while providing custom implementations for several others. :scream_cat: 

## *So You Want to Submit A PR* :unamused:

Wow! Who knew that old FoxPro '98 DB was such a treasure-trove of useful data? What if every Metabase user could comb through such untold riches? :moneybag:

Slow down, cowboy. :horse_racing::boot: You need to make sure your driver is well-tested first. :astonished:

### Driver Test Basics :fire:

*  Our tests automatically create and destroy a medley of databases and will test against your driver automatically.
*  Your driver needs to extend the [`IDriverTestExtensions` protocol](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/interface.clj#L90) to define how to create and destroy databases, and add data to them.
*  These extensions should go in a namespace of the form:

   ```clojure
   metabase.test.data.<driver-name>
   ```

   e.g. `metabase.test.data.mysql`.
*  By default, Metabase tests only run against `h2`. Here's how to tell Metabase to test against your driver as well:

   ```bash
   ENGINES=h2,foxpro98 lein test
   ```
  
    Due to some bugs in the test code on my part some Metabase tests will always fail if they're not ran against `h2`, so make sure you include that in the `ENGINES` list for the time being.

*  We run our tests on [CircleCI](https://circleci.com/), which runs them on Ubuntu.
   * If the DB can be installed on Ubuntu, add commands for installing the DB to [circle.yaml](https://github.com/metabase/metabase/blob/master/circle.yml).
   *  For DBs not available on Linux, such as SQL Server, we connect to external instances on services such as [RDS](https://aws.amazon.com/rds/) and pass connection details as environment variables.
   *  If your DB requires such sorcery in order to test it :ghost:, please tell us what steps it's going to take. Even if your FoxPro '98 driver works perfectly and passes all the tests on your [circa-1999 eMachines iMac knockoff](https://en.wikipedia.org/wiki/EOne), we'll have to pass on your PR if *we* can't test it.


If those tests pass, you get a gold star :star2:, and I will seriously consider your pull request.

##### Examples :facepunch:

*  [MongoDB](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/mongo.clj)
*  [Druid](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/druid.clj)
*  **SQL Drivers** As above, a mixin exists that implements most of the methods for you. SQL drivers that implement the [`IGenericSQLTestExtensions` protocol](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/generic_sql.clj#L20) can use the `metabase.test.data.generic-sql/IDriverTestExtensionsMixin`. :microphone:
   *  [BigQuery](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/bigquery.clj)
   *  [Crate](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/crate.clj)
   *  [H2](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/h2.clj)
   *  [MySQL](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/mysql.clj)
   *  [Oracle](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/oracle.clj)
   *  [Postgres](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/postgres.clj)
   *  [Redshift](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/redshift.clj)
   *  [SQLite](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/sqlite.clj)
   *  [SQL Server](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/sqlserver.clj)


### Other Things To Keep In Mind

Metabase has very strict code quality standards for our backend code. Please take the time to familizarize yourself with
our [Style Guide](https://github.com/metabase/metabase/wiki/Metabase-Clojure-Style-Guide) and make sure your code adheres to it before submitting a PR.

Keep in mind that Metabase in distributed under [the aGPL](https://github.com/metabase/metabase/blob/master/LICENSE.txt), and you may be required to publish the source code to any changes you make to it; refer to the text of the aGPL for more details.

### When You Get Stuck :sob:

Feel free to ask me ([Cam Saul](https://github.com/camsaul)) for help writing your driver or getting the tests set up. :speak_no_evil: :sos:

### Other Ways to Help

You don't have to write a Metabase driver yourself to help one get delivered. If you can help us find a good Java/Clojure library as a starting point (JDBC for SQL drivers) and help us figure out how to test against the DB on Circle, you've saved us a few hours of research. :+1:

### Shipping a Driver as a Plugin JAR

If you (or we) don't want to to merge your driver into Metabase proper, you can package the driver namespaces up as a separate JAR. Metabase automatically adds any JARs it finds in `MB_PLUGINS_DIR` to the classpath when it launches. `MB_PLUGINS_DIR` defaults to `plugins/` in the same directory as the Metabase JAR.

