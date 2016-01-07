MBQL '98 represents the a major leap forward in the Metabase Query Language (MBQL). Compared to [MBQL '95](https://github.com/metabase/metabase/wiki/Query-Language-'95), MBQL '98 is more consistent, significantly more flexible and powerful, and offering better error messages and interactive development tooling.

## Grammar

### Clauses:

*  [`aggregation`](#aggregation) [`aggregation-clause`](#aggregation-clause)
   *  <a name="aggregation-clause" />`aggregation-clause:`
      *  [[`avg`](#avg-aggregation) [`concrete-field`](#rvalues)]
      *  [[`count`](#count-aggregation)]
      *  [[`count`](#count-aggregation) [`concrete-field`](rvalues)]
      *  [[`cumulative-sum`](#cumulative-sum-aggregation) [`concrete-field`](#rvalues)]
      *  [[`distinct`](#distinct-aggregation) [`concrete-field`](#rvalues)]
      *  [[`stddev`](#stddev-aggregation) [`concrete-field`](#rvalues)]
      *  [[`sum`](#sum-aggregation) [`concrete-field`](#rvalues)]
*  [`breakout`](#breakout) `&` [`concrete-fields`](#rvalues)
*  [`fields`](#breakout) `&` [`fields`](#rvalues)
*  [`filter`](#filter) [`filter-clause`](#filter-clause)
   *  <a name="filter-clause" />`filter-clause`:
     *  [[`and`](#and-filter) & [`filter-clause`](#filter-clause)]
     *  [[`or`](#or-filter) & [`filter-clause`](#filter-clause)]
     *  [[`=` [`concrete-field`](#concrete-field) [`concrete-field`](#concrete-field)|[`value`](#value) `&` [`concrete-field`](#concrete-field)|[`value`](#value)]
     *  [[`!=`](#=-filter) [`concrete-field`](#concrete-field) [`concrete-field`](#concrete-field)|[`value`](#value) `&` [`concrete-field`](#concrete-field)|[`value`](#value)]
     *  [[`<` [`concrete-field`](#concrete-field) [`concrete-field`](#concrete-field)|[`orderable-value`](#orderable-value)]
     *  [[`>` [`concrete-field`](#concrete-field) [`concrete-field`](#concrete-field)|[`orderable-value`](#orderable-value)]
     *  [[`<=`](#<=-filter) [`concrete-field`](#concrete-field) [`concrete-field`](#concrete-field)|[`orderable-value`](#orderable-value)]
     *  [[`>=`](#>=-filter) [`concrete-field`](#concrete-field) [`concrete-field`](#concrete-field)|[`orderable-value`](#orderable-value)]
     *  [[`between`](#between-filter)
         [`concrete-field`](#concrete-field)
         *min* [`concrete-field`](#concrete-field)|[`orderable-value`](#orderable-value)
         *max* [`concrete-field`](#concrete-field)|[`orderable-value`](#orderable-value)]
     *  [[`inside`](#inside-filter)
          *lat* [`concrete-field`](#concrete-field)
          *lon* [`concrete-field`](#concrete-field)
          *lat-max* [`concrete-field`](#concrete-field)|[`numeric-literal`](#numeric-literal)
          *lon-min* [`concrete-field`](#concrete-field)|[`numeric-literal`](#numeric-literal)
          *lat-min* [`concrete-field`](#concrete-field)|[`numeric-literal`](#numeric-literal)
          *lon-max* [`concrete-field`](#concrete-field)|[`numeric-literal`](#numeric-literal)]
     *  [[`starts-with`](#starts-with-filter) [`concrete-field`](#concrete-field) [`concrete-field`](#concrete-field)|[`string-literal`](#string-literal)]
     *  [[`contains`](#contains-filter) [`concrete-field`](#concrete-field) [`concrete-field`](#concrete-field)|[`string-literal`](#string-literal)]
     *  [[`ends-with`](#ends-with-filter) [`concrete-field`](#concrete-field) [`concrete-field`](#concrete-field)|[`string-literal`](#string-literal)]
     *  [[`time-interval`](#time-interval-filter) [`concrete-field`](#concrete-field) `:current`|`:last`|`:next`|[`integer-literal`](#integer-literal) `datetime-field-unit`]
*  [`limit`](#limit) [`integer-literal`](#integer-literal)
*  [`order-by`](#order-by)
*  [`page`](#page)
*  [`source-table`](#source-table) [`integer-literal`](#integer-literal)

### Rvalues:

*  <a name="field" />field
   *  aggregate field reference
      *  [`:aggregation` [`integer-literal`](#integer-literal)]
   *  <a name="concrete-field" />concrete field
      *  datetime field
         *  [`:datetime-field` `concrete-field-reference` `datetime-field-unit`]
      *  concrete field reference
         *  field ID
            *  [`:field-id` [`integer-literal`](#integer-literal)]
            *  [`integer-literal`](#integer-literal) *(deprecated)*
         *  foreign field reference
            *  [`:fk->` *fk-field-id* `field-id` *dest-field-id* `field-id`]
*  <a name="value" />value
   *  `nil`
   *  boolean literal
   *  <a name="string-literal" />string literal
   *  <a name="orderable-value" />orderable value
      *  <a name="numeric-literal" />numeric literal
         *  <a name="integer-literal" />integer literal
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

*  [`avg`](#avg-aggregation)
*  [`count`](#count-aggregation)
*  [`cumulative-sum`](#cumulative-sum-aggregation)
*  [`distinct`](#distinct-aggregation)
*  [`stddev`](#stddev-aggregation)
*  [`sum`](#sum-aggregation)

Older versions of MBQL supported an additional aggregation type, `rows`. In MBQL '95, this was made the default behavior, and was ignored by the Query Processor; in MBQL '98, it is considered deprecated, and the QP will issue a warning when it is encountered.

##### avg aggregation
##### count aggregation
##### cumulative-sum aggregation
##### distinct aggregation
##### stddev aggregation
##### sum aggregation

#### breakout

#### fields

Conceptually similar to a SQL `SELECT` statement; specifies which `Fields` the query should return. When specified, `fields` is a sequence of one or more [field reference rvalues](#rvalues):

```clojure
{:fields [[:field-id 100] [:field-id 200]]}
```

#### filter

##### and filter
##### or filter
##### = filter
##### != filter
##### < filter
##### > filter
##### <= filter
##### >= filter
##### between filter
##### inside filter
##### starts-with filter
##### contains filter
##### ends-with filter
##### time-interval filter


#### limit

#### order-by

#### page

#### source-table
