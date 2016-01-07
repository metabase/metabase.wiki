###### NOTE

**This reference refers to an out-of-date version of MBQL and is kept solely for historical reference. For the version of MBQL that currently ships with Metabase, please
refer to [MBQL '98](https://github.com/metabase/metabase/wiki/Query-Language-'98).**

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


#### DateFields & DateTimeFields

Fields that represent a specific point in time are often stored in the database as timestamps with second or millisecond resolution. When filtering or grouping by the values of these fields, it is often desirable to generate queries that apply such operations to the values of the field at a lower resolution (commonly referred to as _truncation_ or _casting_). For example, one might wish to see a total count of sales by day or week, or even a more generalized _extraction_ such as month of the year. We'll use the term _bucketing_ to refer to apply either type of operation.

Older versions of the Query Processor always assumed a bucketing of `day`, meaning all date values would always be floored to the nearest day. This was desirable in most cases, as it allowed easy and usually useful aggregation against date columns. For backwards compatibility, if you refer to a `DateField` or `DateTimeField` using just its ID, `day` bucketing will be assumed.

The new `datetime_field` form lets you specify which bucketing to use for a date field:

```clojure
["datetime_field" 100 "as" "default "]        ; apply no bucketing - use native resolution of field
["datetime_field" 100 "as" "minute"]          ; Saturday March 25, 1989 22:30:05
["datetime_field" 100 "as" "minute-of-hour"]  ; 05
["datetime_field" 100 "as" "hour "]           ; Saturday March 25, 1989 22
["datetime_field" 100 "as" "hour-of-day"]     ; 22
["datetime_field" 100 "as" "day"]             ; Saturday March 25, 1989
["datetime_field" 100 "as" "day-of-week"]     ; 7 (days of week are 1 (Sunday) - 7 (Saturday))
["datetime_field" 100 "as" "day-of-month"]    ; 25
["datetime_field" 100 "as" "day-of-year"]     ; 84
["datetime_field" 100 "as" "week "]           ; Sunday March 19, 1989
["datetime_field" 100 "as" "week-of-year"]    ; 12
["datetime_field" 100 "as" "month"]           ; March 1, 1989
["datetime_field" 100 "as" "month-of-year"]   ; 3
["datetime_field" 100 "as" "quarter"]         ; January 1, 1989
["datetime_field" 100 "as" "quarter-of-year"] ; 1
["datetime_field" 100 "as" "year"]            ; 1989
```

#### Aggregate Field Back-Reference (`order_by` Only)

In an `order_by` clause, you can refer back to an `aggregation` clause:

```clojure
["aggregation" 0] ; order by the first aggregate Field
```

See the `order_by` clause for more details.

## Values

A value (as used below in the `filter` clause) is a raw string, boolean, or numerical value. To specify a point in time, you should use an [RFC 3339](https://tools.ietf.org/html/rfc3339) date string, e.g. as `"2015-09-21"` or `"2015-09-20T19:31:36Z"`. RFC 3339 is basically a subset of [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601).

### Relative Datetimes

Values may also be expressed as points relative to the current point in time using the `relative_datetime` form. Use one of these forms anywhere you'd otherwise be able to put a value:

```clojure
["relative_datetime" "current"] ; current point in time

["relative_datetime" -30 "minute"] ; 30 minutes ago
["relative_datetime" 1 "hour"]     ; 1 hour from now
["relative_datetime" 2 "day"]      ; 2 days from now
["relative_datetime" -2 "week"]    ; 2 weeks ago (14 days ago)
["relative_datetime" -1 "month"]   ; 1 month ago
["relative_datetime" 1 "quarter"]  ; 1 quarter ago (3 months ago)
["relative_datetime" 1 "year"]     ; 1 year ago
```

The _bucketing_ applied to these values is inferred from their corresponding `Field`.

## Macros

Starting in version 0.14.0 with the introduction of `Segments` and `Metrics` we added the notion of macros into the QL which are forms which simply get replaced as the first step in query processing and are substituted for combinations of the other non-macro forms.  Macros are used within the other clauses defined below.

#### Segments

```clojure
["SEGMENT" segment-id]
```

#### Metrics

```clojure
["METRIC" metric-id]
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
["METRIC" metric-id] (macro)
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

`AND` and `OR` are compound filter clauses -- you nest other filter clauses inside them. `AND` and `OR` can be nested to any depth.

```clojure
["AND" & filter-clauses]
["OR" & filter-clauses]
["INSIDE" lat-field-id lon-field-id lat-max lon-min lat-min lon-max]
["NOT_NULL" field-id]
["IS_NULL" field-id]
["BETWEEN" field-id min max] ; inclusive
["STARTS_WITH" field-id substring]
["ENDS_WITH" field-id substring]
["CONTAINS" field-id substring]
["<" field-id value]
[">" field-id value]
["<=" field-id value]
[">=" field-id value]
["=" field-id value & more-values...]
["!=" field-id value & more-values...]
["SEGMENT" segment-id] (macro)

;;; TIME_INTERVAL - date fields only
;; n is "current", "last", "next", or an integer
;; unit is "minute", "hour", "day", "week",  "month", "quarter", or "year"
["TIME_INTERVAL" field-id n unit]
```

A `TIME_INTERVAL` clause is translated into an `=` or `BETWEEN` clause:

```
;;; Values of Field 100 during the current month
["TIME_INTERVAL" 100 "current" "month"]
;; is the same as:
["=" ["datetime_field" 100 "as" "month"] ["relative_datetime" "current"]]

;;; Values of Field 100 in the last 30 days (excluding the current day)
;; i.e. values between -31 and -1 days ago
["TIME_INTERVAL 100 -30 "day"]
;; is the same as:
["BETWEEN" ["datetime_field" 100 "as "day"] ["relative_datetime" -31 "day"] ["relative_datetime" -1 "day"]]
```

A `=` clause with multiple values is translated into a compound `OR` clause; in other words, it behaves like a SQL `IN` operator. e.g.

```clojure
["=" field-id v1 v2 v3]
;; is the same as
["OR" ["=" field-id v1]
      ["=" field-id v2]
      ["=" field-id v3]]
```

A `!=` with multiple-values on the other hand is translated into an `AND` clause, like a SQL `NOT IN`.
```clojure
["!=" field-id v1 v2 v3]
;; is the same as
["AND" ["!=" field-id v1]
       ["!=" field-id v2]
       ["!=" field-id v3]]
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
