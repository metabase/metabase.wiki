Examples of everything the QP should be able to handle.

Either a *native* query:
```clojure
{:type     "native"
 :native   {:query "SELECT COUNT(*) FORM main_guide;"}
 :database database_id}
```

Or a *structured* one (discussed in more details below):
```clojure
{:type "query"
 :query { clauses ... }
 :database database_id}
```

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
[]    ; empty clause
[nil] ; empty clause
[& field-ids]
```

### fields
```clojure
[& field-ids]
```

### filter
```clojure
nil       ; empty clause
[nil nil] ; empty clause
[]        ; empty clause
["AND" & subclauses]
["OR" & subclauses]
[subclause]

;; subclauses:
["INSIDE" lat-field-id lon-field-id lat-max lon-min lat-min lon-max]
["NOT_NULL" field-id]
["IS_NULL" field-id]
["BETWEEN" field-id min max]
["=" field-id value]
["!=" field-id value]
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
["$$aggregation" "ascending"]
["$$aggregation" "descending"]
```

`$$aggregation` means that we should order the results by the field from the `aggregation` clause.

e.g.
```clojure
{:aggregation ["distinct" some-field-id]
 :breakout    [another-field-id]
 :order_by    [["$$aggregation" "descending"]]}
```
means we should order by the distinct count of `some-field-id` (instead of ordering by the values of `another-field-id`, as we'd normally do in a breakout).

Note ordering by an aggregate field really only makes sense if we're also doing a breakout.



### page
```clojure
{:page 1
 :items 20}
```

### source_table 
```clojure
table_id
```