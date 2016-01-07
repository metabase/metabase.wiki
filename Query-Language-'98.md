## Intro

MBQL '98 represents the a major leap forward in the Metabase Query Language (MBQL). Compared to [MBQL '95](https://github.com/metabase/metabase/wiki/Query-Language-Overview), MBQL '98 is more consistent, significantly more flexible and powerful, and offering better error messages and interactive development tooling.

## Concepts

#### tokens

Tokens in the query language are case-insensitive, lisp-case/snake_case insensitive, and string/keyword insensitive. For example, these two query fragments are understood to be the same thing:

```clojure
{:source_table 100}
```
```clojure
{"SOURCE_TABLE" 100}
```

#### MBQL as a Square-Bracketed Lisp

Most of the forms in MBQL '98 look something like: 

```clojure
[:= [:field-id 100] "COOL"]
```

It may be helpful to think of MBQL as a square-bracketed LISP; indeed, this is how such expressions are internally implemented. The expression above becomes a function call like:

```clojure
(= (field-id 100) "COOL")
```

## MBQL '98 Grammar
#### top-level keys

All of the following keys except `source-table` are **optional**.

*  [`aggregation`](https://github.com/metabase/metabase/wiki/Query-Language-'98#aggregation)
*  [`breakout`](https://github.com/metabase/metabase/wiki/Query-Language-'98#breakout)
*  [`fields`](https://github.com/metabase/metabase/wiki/Query-Language-'98#breakout)
*  [`filter`](https://github.com/metabase/metabase/wiki/Query-Language-'98#filter)
*  [`limit`](https://github.com/metabase/metabase/wiki/Query-Language-'98#limit)
*  [`order-by`](https://github.com/metabase/metabase/wiki/Query-Language-'98#order-by)
*  [`page`](https://github.com/metabase/metabase/wiki/Query-Language-'98#page)
*  [`source-table`](https://github.com/metabase/metabase/wiki/Query-Language-'98#source-table)


ex:

```clojure
{:source-table 10
 :aggregation  [:count]
 :breakout     [[:field-id 100] [:field-id 101]]
 :order-by     [[:asc [:field-id 100]]]}
```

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

##### avg aggregation
##### count aggregation
##### cumulative-sum aggregation
##### distinct aggregation
##### stddev aggregation
##### sum aggregation

#### breakout
#### fields
#### filter
#### limit
#### order-by
#### page
#### source-table