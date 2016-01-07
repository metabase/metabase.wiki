MBQL '98 represents the a major leap forward in the Metabase Query Language (MBQL). Compared to [MBQL '95](https://github.com/metabase/metabase/wiki/Query-Language-'95), MBQL '98 is more consistent, significantly more flexible and powerful, and offering better error messages and interactive development tooling.

## Grammar

### Clauses:

*  [`aggregation`](https://github.com/metabase/metabase/wiki/Query-Language-'98#aggregation) `aggregation-clause`
   *  `aggregation-clause:`
      *  [[`avg`](https://github.com/metabase/metabase/wiki/Query-Language-'98#avg-aggregation) [`concrete-field`](https://github.com/metabase/metabase/wiki/Query-Language-'98#rvalues)]
      *  [[`count`](https://github.com/metabase/metabase/wiki/Query-Language-'98#count-aggregation)]
      *  [[`count`](https://github.com/metabase/metabase/wiki/Query-Language-'98#count-aggregation) [`concrete-field`](https://github.com/metabase/metabase/wiki/Query-Language-'98#rvalues)]
      *  [[`cumulative-sum`](https://github.com/metabase/metabase/wiki/Query-Language-'98#cumulative-sum-aggregation) [`concrete-field`](https://github.com/metabase/metabase/wiki/Query-Language-'98#rvalues)]
      *  [[`distinct`](https://github.com/metabase/metabase/wiki/Query-Language-'98#distinct-aggregation) [`concrete-field`](https://github.com/metabase/metabase/wiki/Query-Language-'98#rvalues)]
      *  [[`stddev`](https://github.com/metabase/metabase/wiki/Query-Language-'98#stddev-aggregation) [`concrete-field`](https://github.com/metabase/metabase/wiki/Query-Language-'98#rvalues)]
      *  [[`sum`](https://github.com/metabase/metabase/wiki/Query-Language-'98#sum-aggregation) [`concrete-field`](https://github.com/metabase/metabase/wiki/Query-Language-'98#rvalues)]
*  [`breakout`](https://github.com/metabase/metabase/wiki/Query-Language-'98#breakout) `&` [`concrete-fields`](https://github.com/metabase/metabase/wiki/Query-Language-'98#rvalues)
*  [`fields`](https://github.com/metabase/metabase/wiki/Query-Language-'98#breakout) `&` [`fields`](https://github.com/metabase/metabase/wiki/Query-Language-'98#rvalues)
*  [`filter`](https://github.com/metabase/metabase/wiki/Query-Language-'98#filter) `filter-clause`
   *  `filter-clause`:
     *  [`and` & `filter-clause`]
     *  [`or` & `filter-clause`]
     *  [`=` `concrete-field` `concrete-field`|`value` `&` `concrete-field`|`value`]
     *  [`!=` `concrete-field` `concrete-field`|`value` `&` `concrete-field`|`value`]
     *  [`<` `concrete-field` `concrete-field`|`orderable-value`]
     *  [`>` `concrete-field` `concrete-field`|`orderable-value`]
     *  [`<=` `concrete-field` `concrete-field`|`orderable-value`]
     *  [`>=` `concrete-field` `concrete-field`|`orderable-value`]
     *  [`between` `concrete-field` *min* `concrete-field`|`orderable-value` *max* `concrete-field`|`orderable-value`]
     *  [`inside` *lat* `concrete-field` *lon* `concrete-field` *lat-max* `concrete-field`|`numeric-literal` *lon-min* `concrete-field`|`numeric-literal` *lat-min* `concrete-field`|`numeric-literal` *lon-max* `concrete-field`|`numeric-literal`]
     *  [`starts-with` `concrete-field` `concrete-field|string-literal`]
     *  [`contains` `concrete-field` `concrete-field|string-literal`]
     *  [`ends-with` `concrete-field` `concrete-field|string-literal`]
     *  [`time-interval` `concrete-field` `:current`|`:last`|`:next`|`integer-literal` `datetime-field-unit`]
*  [`limit`](https://github.com/metabase/metabase/wiki/Query-Language-'98#limit) `integer-literal`
*  [`order-by`](https://github.com/metabase/metabase/wiki/Query-Language-'98#order-by)
*  [`page`](https://github.com/metabase/metabase/wiki/Query-Language-'98#page)
*  [`source-table`](https://github.com/metabase/metabase/wiki/Query-Language-'98#source-table)

### Rvalues:

*  <a name="field"></a>field
   *  aggregate field reference
      *  [`:aggregation` `integer-literal`]
   *  concrete field
      *  datetime field 
         *  [`datetime-field` `concrete-field-reference` `datetime-field-unit`]
      *  concrete field reference
         *  field ID
            *  [`field-id` `integer-literal`]
            *  `integer-literal` *(deprecated)*
         *  foreign field reference
            *  [`fk->` *fk-field-id* `field-id` *dest-field-id* `field-id`]
*  value
   *  `nil`
   *  boolean literal
   *  string literal
   *  orderable value
      *  numeric literal
         *  integer literal
         *  floating-point literal
      *  datetime literal
         * ISO-8601 datetime string literal
         * `relative-date` form


### Datetime Units

## Conceptual

### Tokens

Tokens in the query language are case-insensitive, lisp-case/snake_case insensitive, and string/keyword insensitive. For example, these two query fragments are understood to be the same thing:

```clojure
{:source_table 100}
```
```clojure
{"SOURCE_TABLE" 100}
```

### MBQL as a Square-Bracketed Lisp

Most of the forms in MBQL '98 look something like: 

```clojure
[:= [:field-id 100] "COOL"]
```

It may be helpful to think of MBQL as a square-bracketed LISP; indeed, this is how such expressions are internally implemented. The expression above becomes a function call like:

```clojure
(= (field-id 100) "COOL")
```

## Rvalues

The parameters to MBQL's square-bracked funcalls are [rvalues](https://msdn.microsoft.com/en-us/library/f90831hc.aspx) in the C++ sense:

> An rvalue is a temporary value that does not persist beyond the expression that uses it.

## Datetime Bucketing

### Datetime Field Units

### Datetime Value Units

## Clauses

#### aggregation

`aggregation` is conceptually similar to a SQL `GROUP BY` statement. When specified, it consists of a single clause, e.g.

```clojure
{:aggregation [:sum [:field-id 100]]}
```

In future iterations of the QL (probably `MBQL '98SE` or `MBQL ME`), *multiple* aggregation clauses will also be allowed, but for now, only a single aggregation can be specified.

The following are valid aggregation types:

*  [`avg`](https://github.com/metabase/metabase/wiki/Query-Language-'98#avg-aggregation)
*  [`count`](https://github.com/metabase/metabase/wiki/Query-Language-'98#count-aggregation)
*  [`cumulative-sum`](https://github.com/metabase/metabase/wiki/Query-Language-'98#cumulative-sum-aggregation)
*  [`distinct`](https://github.com/metabase/metabase/wiki/Query-Language-'98#distinct-aggregation)
*  [`stddev`](https://github.com/metabase/metabase/wiki/Query-Language-'98#stddev-aggregation)
*  [`sum`](https://github.com/metabase/metabase/wiki/Query-Language-'98#sum-aggregation)

Older versions of MBQL supported an additional aggregation type, `rows`. In MBQL '95, this was made the default behavior, and was ignored by the Query Processor; in MBQL '98, it is considered deprecated, and the QP will issue a warning when it is encountered.

##### avg aggregation
##### count aggregation
##### cumulative-sum aggregation
##### distinct aggregation
##### stddev aggregation
##### sum aggregation

#### breakout

#### fields

Conceptually similar to a SQL `SELECT` statement; specifies which `Fields` the query should return. When specified, `fields` is a sequence of one or more [field reference rvalues](https://github.com/metabase/metabase/wiki/Query-Language-'98#rvalues):

```clojure
{:fields [[:field-id 100] [:field-id 200]]}
```

#### filter

#### limit

#### order-by

#### page

#### source-table