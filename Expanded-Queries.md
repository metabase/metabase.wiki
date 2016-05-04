# Expanded Query Forms

When the Metabase backend parses an MBQL query it transforms the query into a format more convenient for driver implementations.

As Metabase is a pre-1.0 product, this internal implementation details are rapidly evolving and subject to change in the future.
At the time of this writing, the expanded forms given are correct, but to have the latest and most accurate results you should
experiment in your REPL with the corresponding functions in [`metabase.query-processor.expand`](https://github.com/metabase/metabase/blob/master/src/metabase/query_processor/expand.clj).
You might also want to look at [`metabase.query-processor.interface`](https://github.com/metabase/metabase/blob/master/src/metabase/query_processor/interface.clj)
to see the actual schemas the expanded query clauses adhere to. Of course, the expanded/resolved forms of queries are logged to the console as well.

###### Notes

*  The examples below are written in Clojure. They behave exactly the same as if the MBQL query was written in JSON;
refer to [MBQL Core Concepts](https://github.com/metabase/metabase/wiki/Query-Language-'98#conceptual) for a more detailed explanation.
*  The format of many expanded clauses is the same; for example, a `:sum` aggregation and `:stddev` aggregation expand to an object with the same keys and values. To keep this document concise
   only a single example of each expanded query class is listed.
*  Several MBQL clauses are simply rewritten as other clauses by the Query Expander; these are detailed in the [MBQL Reference](https://github.com/metabase/metabase/wiki/Query-Language-'98),
   so examples are not included below.

### Field Reference
```clojure
(field-id 10)

->

{:field-id 10, :fk-field-id nil, :datetime-unit nil}
```

###### Note

The example above is referred to as a `FieldPlaceholder`; these placeholders are "resolved" at a later stage in the query execution pipeline and replaced
with a more detailed object. This resolution happens *before* the query reaches an individual driver. Resolved fields look like this:

```clojure
{:description        "This is a unique ID for the product. It is also called the “Invoice number” or “Confirmation number” in customer facing emails and screens."
 :base-type          :BigIntegerField
 :table-id           1
 :special-type       :id
 :field-name         "ID"
 :field-display-name "Id"
 :visibility-type    :normal
 :position           0
 :field-id           10
 :table-name         "ORDERS"
 :schema-name        "PUBLIC"}
```

In the interest of conciseness and clarity the field placeholders are shown in the examples below rather than the fully-resolved fields.

### Datetime Field Reference
```clojure
(datetime-field (field-id 10) :month)

->

{:field-id 10, :fk-field-id nil, :datetime-unit :month}
```

### Foreign Key Field Reference
```clojure
(fk-> 10 20)

->

{:field-id 20, :fk-field-id 10, :datetime-unit nil}
```

###### Note

When *resolved*, foreign key field references will also add information about the joins that need to occur to follow the reference. That information looks like:
```clojure
{:join-tables [{:table-id     table-id
                :table-name   table-name
                :schema       schema
                :pk-field     {:field-id   pk-field-id
                               :field-name pk-field-name}
                :source-field {:field-id   fk-id
                               :field-name source-field-name}}]}
```

### Aggregations w/o Fields

```clojure
(aggregation {} (count))

->

{:aggregation {:aggregation-type :count}}
```

### Aggregations w/ Fields

```clojure
(aggregation {} (count (field-id 100)))

->

{:aggregation {:aggregation-type :count, :field {:field-id 100, :fk-field-id nil, :datetime-unit nil}}}
```

### Aggregate Field Reference
```clojure
(aggregate-field 0)

->

{:index 0}
```

### Breakout
```clojure
(breakout {} (field-id 10) (field-id 20))

->

{:breakout [{:field-id 10, :fk-field-id nil, :datetime-unit nil} {:field-id 20, :fk-field-id nil, :datetime-unit nil}]}
```


### Fields
```clojure
(fields {} (field-id 10) (field-id 20))

->

{:fields [{:field-id 10, :fk-field-id nil, :datetime-unit nil} {:field-id 20, :fk-field-id nil, :datetime-unit nil}]}
```

### Filter
```clojure
(filter {} (= (field-id 10) 20))

->

{:filter {:filter-type :=
          :field       {:field-id 10, :fk-field-id nil, :datetime-unit nil}
          :value       {:field-placeholder {:field-id 10, :fk-field-id nil, :datetime-unit nil}
                        :value 20}}}
```

```clojure
(filter {} (and (> (field-id 10) 20)
                (< (field-id 10) 30)))

->

{:filter {:compound-type :and
          :subclauses    [{:filter-type :>
                           :field       {:field-id 10, :fk-field-id nil, :datetime-unit nil}
                           :value       {:field-placeholder {:field-id 10, :fk-field-id nil, :datetime-unit nil}
                                         :value 20}}
                          {:filter-type :<
                           :field       {:field-id 10, :fk-field-id nil, :datetime-unit nil}
                           :value       {:field-placeholder {:field-id 10, :fk-field-id nil, :datetime-unit nil}
                                         :value 30}}]}}
```

### Limit
```clojure
(limit {} 10)

->

{:limit 10}
```


### Order By
```clojure
(order-by {} (desc (field-id 10)))

->

{:order-by [{:field     {:field-id 10, :fk-field-id nil, :datetime-unit nil}
             :direction :descending}]}
```


### Page
```clojure
(page {} {:page 1, :items 20})

->

{:page {:page 1, :items 20}}
```


### Source Table
```clojure
(source-table {} 20)

->

{:source-table 20}
```

###### Note

When resolved, the source table looks like:

```clojure
{:source-table {:schema "PUBLIC", :name "ORDERS", :id 1}}
```

### Expressions
```clojure
(expressions {} {:my-cool-field (+ 10 20)})

->

{:expressions {:my-cool-field {:operator :+, :args [10.0 20.0]}}}
```

### Expression Reference
```clojure
(expression :my-cool-field)

->
{:expression-name "my-cool-field"}
```
