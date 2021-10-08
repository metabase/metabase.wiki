
New Methods

* [`metabase.driver/database-supports?`](https://github.com/metabase/metabase/blob/v0.41.0/src/metabase/driver.clj#L420) has been added. Previously, the idea that a driver supports some feature was static.  In order to support the notion of supporting different features predicated on some attribute of the runtime database itself (for instance, DB server the version), we have added `database-supports?`.  This method has the same signature as the previous `supports?` method, the `database` is passed as an additional argument.  See [this issue](https://github.com/metabase/metabase/issues/13136) for full context.  The default implementation (provided by us), simply ignores the `database` and defers to calling `supports?`.  Eventually, all invocations of `supports?` made within our code will be removed in favor of invocations to `database-supports?`, at which point we will remove the multimethod.

* [`metabase.driver.sql.query-processor/escape-alias`](https://github.com/metabase/metabase/blob/v0.41.0/src/metabase/driver/sql/query_processor.clj#L184) has been added.  The idea behind this method is to provide drivers a way to "escape" any type of alias String (i.e. the name appearing right after the `AS` keyword in the generated query).  Some databases don't allow certain characters in the alias, even when quoted, so this is to provide a mechanism to escape/translate such characters to make the alias name legal (see [this issue](https://github.com/metabase/metabase/issues/17918) for more context).  The default implementation (provided by us, for `:sql` drivers) simply returns the String unchanged.

* [`metabase.driver/normalize-db-details`](https://github.com/metabase/metabase/blob/v0.41.0/src/metabase/driver.clj#L634) has been added as a way to perform more complex migrations of the `db-details` (i.e. the blob stored in the database containing all the connection information).  It is invoked immediately after fetching the details from the application DB, before opening new connections using those details, or rendering the edit page (if opening a DB).  The default implementation simply returns `db-details` unchanged.

* [`metabase.driver/superseded-by`](https://github.com/metabase/metabase/blob/v0.41.0/src/metabase/driver.clj#L649) has been added as a way to indicate some driver is deprecated by/superseded by a different one.  It can be set by adding an `superseded-by` entry to the YAML file as shown [here](https://github.com/metabase/metabase/blob/v0.41.0/modules/drivers/presto/resources/metabase-plugin.yaml#L30).  To see how this flag affects the UI/UX of the database edit application, try creating a new `Presto` database in `0.41`.

Deprecated Methods

* `metabase.driver/supports?` is newly deprecated, and will be removed in a future release.  See discussion of `database-supports?` above.

* [`metabase.driver.sql.query-processor/field->alias`](https://github.com/metabase/metabase/blob/v0.41.0/src/metabase/driver/sql/query_processor.clj#L198) is newly deprecated, and will be removed in a future release, at which point the new `escape-alias` method (see above) will be called with the field's `:name` as the argument.
