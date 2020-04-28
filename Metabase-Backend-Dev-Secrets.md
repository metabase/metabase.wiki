# IMPORTANT NOTE

This page is a bit out-of-date (04/25/2020) and there are even easier ways to do these things. We need to update this page. Ask @camsaul or @sbelak for updated secret tips in the meantime. 

## Setting up the app DB.

If you see a message like this:

```
DB is not set up. Make sure to call set-default-db-connection! or bind *db-connection*
```

You just need to set up the app DB.

```clj
(metabase.db/setup-db!)
```

## Starting a server from the REPL

```clj
(require 'metabase.core 
         'metabase.server 
         'metabase.db 
         'metabase.handler 
         'metabase.plugins)
(metabase.server/start-web-server! #'metabase.handler/app)
(metabase.db/setup-db!)
(metabase.plugins/load-plugins!)
(metabase.core.initialization-status/set-complete!)
```

## Starting a server with nREPL and code reloading
Add the `:nrepl` entry below to the Ring config in `project.clj`, and run `lein ring server`:

```clj
     :ring
     {:handler      metabase.handler/app
      :init         metabase.core/init!
      :async?       true
      :destroy      metabase.core/destroy
      :nrepl        {:start? true, :port 9998}
      :reload-paths ["src"]}
```

`:port` is optional and, if not specified, a random open port will be used. [[1]](https://github.com/weavejester/lein-ring#web-server-options)

## The `test-data` Database

The `test-data` Database is used for most of our tests and its definition lives in [`test-data.edn`](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/dataset_definitions/test-data.edn). When running tests, the driver "test extensions" will automatically create this database, load the appropriate data, and sync it, as needed. You can get this Database by calling `(data/db)` or get its ID, or the ID of one of its Tables or Fields, by calling `(data/id)`, `(data/id :table-name)`, or `(data/id :table-name :field-name)`, respectively. You will see these calls throughout the tests.

## Running queries against the test DB

The definition of MBQL lives in [`metabase.mbql.schema`](https://github.com/metabase/metabase/blob/master/src/metabase/mbql/schema.clj]). To make it easier to run MBQL queries, you can use the `data/mbql-query` macro, which will replace symbols like `$field-name` with the appropriate calls to `data/id` to get the ID of the Field in question. You can `macroexpand-1` the `mbql-query` macro to see the exact MBQL query it generates.

```clj
(require '[metabase.query-processor :as qp]
         '[metabase.test.data :as data])

(qp/process-query
 (data/mbql-query venues
   {:aggregation [[:count]]
    :breakout    [$price]}))
```

## Running queries with a different driver

The current driver is a keyword bound to `metabase.driver/*driver*`; macros like `data/mbql-query` will look at this and generate queries with the appropriate database. Use `driver/with-driver` to rebind the dynamic var.

```clj
(require '[metabase.query-processor :as qp]
         '[metabase.test.data :as data]
         '[metabase.driver :as driver])

(driver/with-driver :postgres
  (qp/process-query
   (data/mbql-query venues
     {:aggregation [[:count]]
      :breakout    [$price]})))
```

## Running queries with a different dataset

The `test-data` dataset is sufficient for many purposes, but sometimes you need to test against different data. You can easily switch out the dataset used internally by `data/id`, `data/db`, `data/mbql-query`, and the like by using the `data/dataset` macro:

```clj
(require '[metabase.test.data :as data])

(data/dataset sad-toucan-incidents
  (data/mbql-query incidents
    {:breakout [$timestamp]}))
```

`data/dataset` will rebind functions used internally by `data/id` and `data/db`, causing them to create a database and load the data from that dataset for the current driver on-demand the first time one of them is called (whether directly or via something like `data/mbql-query`). The second arg to the macro, the dataset to load, can be one of the following:

  *  A symbol...
     *  ...naming a dataset definition in either the current namespace, or in `metabase.test.data.dataset-definitions`. 

        ```clj
        (data/dataset sad-toucan-incidents ...)
        ```

     *  ...qualified by a namespace, naming a dataset definition in that namespace.

        ```clj
        (data/dataset my-namespace/my-dataset-def ...)
        ```

     *  ...naming a local binding.

        ```clj
        (let [my-dataset-def (get-dataset-definition)]
          (data/dataset my-dataset-def ...)
        ```

  *  An inline dataset definition:

     ```clj
     (data/dataset (get-dataset-definition) ...)
     ```

Most of the datasets you'll see in use in the tests are defined externally in EDN files in the [`dataset_definitions` directory](https://github.com/metabase/metabase/tree/master/test/metabase/test/data/dataset_definitions), or defined as a top-level form the same namespace as the test. It's worth going thru the existing definitions to see if there's already something that will work for the test you want -- with some databases, loading a new dataset can be very slow! See [`metabase.test.data.dataset-definitions`](https://github.com/metabase/metabase/tree/master/test/metabase/test/data) for predefined dataset definitions shared throughout the test codebase, or the [`metabase.test.data.interface` namespace](https://github.com/metabase/metabase/blob/master/test/metabase/test/data/interface.clj) for the schema and functions you can use to create a new dataset.

## Debugging QP Queries

This will print the query out each time QP middleware changes it.

```clj
(require '[metabase.query-processor :as qp]
         '[metabase.test.data :as data]
         '[metabase.driver :as driver])

(binding [qp/*debug* true]
  (driver/with-driver :postgres
    (qp/process-query
     (data/mbql-query venues
       {:aggregation [[:count]]
        :breakout    [$fields]}))))
```