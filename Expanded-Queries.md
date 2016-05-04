# Expanded Query Forms

When the Metabase backend parses an MBQL query it transforms the query into a format more convenient for driver implementations.

As Metabase is a pre-1.0 product, this internal implementation details are rapidly evolving and subject to change in the future.
At the time of this writing, the expanded forms given are correct, but to have the latest and most accurate results you should
experiment in your REPL with the corresponding functions in [`metabase.query-processor.expand`](https://github.com/metabase/metabase/blob/master/src/metabase/query_processor/expand.clj)
You might also want to look at [`metabase.query-processor.interface`](https://github.com/metabase/metabase/blob/master/src/metabase/query_processor/interface.clj)
to see the actual schemas the expanded query clauses adhere to.

###### Note

The examples below are written in Clojure. They behave exactly the same as if the MBQL query was written in JSON;
refer to [MBQL Core Concepts](https://github.com/metabase/metabase/wiki/Query-Language-'98#conceptual) for a more detailed explanation.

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
