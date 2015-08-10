Examples of everything the QP should be able to handle.

Either a *native* query:
```clojure
{:type     "native"
 :native   {:query "SELECT COUNT(*) FROM main_guide;"}
 :database database_id}
```

Or a *structured* one (discussed in more details below):
```clojure
{:type "query"
 :query { clauses ... }
 :database database_id}
```

## Field IDs

A `field-id`, as used in the clause definitions below, is one of the following:

#### Integer Field ID

The ID of a `Field` belonging to the source `Table`.

```clojure
100
```

#### Foreign Key Form

A form which represents a `Field` belonging to some "external" `Table` (i.e., not the source `Table`).

```clojure
["fk->" fk-field-id dest-field-id]
```
*  The ID of an FK `Field` belonging to the source `Table`, pointing to some external `Table`, that we should use 
   for joining to it
*  The ID of a `Field` belonging to that external `Table`

e.g. suppose we have the following Tables:
* Table 1 - `messages`
   * Field 100 - `id` (pk)
   * Field 101 - `from_user_id` (FK to users.id)
   * Field 102 - `to_user_id` (FK to users.id)
* Table 2 - `users`
   * Field 200 - `id` (pk)
   * Field 201 - `name`

We could write a query like this:
```clojure
;; join users on messages.from_user_id = users.id; order by users.name
{...
 :query {:source_table 1
         :order_by [[["fk->" 101 201] "ascending"]]}}
```

#### Aggregate Field Back-Reference (`order_by` Only)

In an `order_by` clause, you can refer back to an `aggregation` clause:

```clojure
["aggregation" 0] ; order by the first aggregate Field
```

See the `order_by` clause for more details.

## Clauses

### aggregation
```clojure
["rows"]
["count"]
["avg" field-id]
["count" field-id]
["distinct" field-id]
["stddev" field-id]
["sum" field-id]
["cum_sum" field-id]
```
 
### breakout
```clojure
[& field-ids]
```

### fields
```clojure
[& field-ids]
```

### filter
```clojure
["AND" & subclauses]
["OR" & subclauses]
[subclause]

;; subclauses:
["INSIDE" lat-field-id lon-field-id lat-max lon-min lat-min lon-max]
["NOT_NULL" field-id]
["IS_NULL" field-id]
["BETWEEN" field-id min max]
["STARTS_WITH" field-id substring]
["ENDS_WITH" field-id substring]
["CONTAINS" field-id substring]
["=" field-id value & more-values...]  ; multiple values for != and = treated as OR
["!=" field-id value & more-values...] ; they are not yet implemented but coming soon <3
["<" field-id value]
[">" field-id value]
["<=" field-id value]
[">=" field-id value]
```

### limit
```clojure
10 
```

### order_by
```clojure
[& subclauses]

;; subclauses look like:
[field-id "ascending"]
[field-id "descending"]

;; or:
[["aggregation" aggregation-index] "ascending"]
[["aggregation" aggregation-index] "descending"]
```

`["aggregation" aggregation-index]` means that we should order the results by the field from the corresponding `aggregation` clause. Currently, the QL only supports a single aggregation clause, so this should always be `["aggregation" 0]` for the time being. Down the road, `["aggregation" 1]` can be used to refer to the second aggregation clause, and so forth.

e.g.
```clojure
{:aggregation ["distinct" some-field-id]
 :breakout    [another-field-id]
 :order_by    [[["aggregation" 0] "descending"]]}
```
means we should order by the distinct count of `some-field-id` (instead of ordering by the values of `another-field-id`, as we'd normally do in a breakout).

Note ordering by an aggregate field only makes sense if we have a valid breakout.


### page
```clojure
{:page 1
 :items 20}
```

### source_table 
```clojure
table_id
```