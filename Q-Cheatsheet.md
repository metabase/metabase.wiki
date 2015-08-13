`metabase.test.util.q` defines a pair of macros that exist to make writing unit tests and doing interactive development more convenient.

*  `Q` expands *and runs* a query written in the DSL
*  `Q` expands a query written in the DSL and returns the expanded query dict

```clojure
;;; ---------------------------------------- SPECIAL TOKENS ----------------------------------------

return some-fn        -> (->> ... some-fn)                        ; return [& args] thread results through args with ->>.
       rows           -> (->> ... :data :rows)                    ; Also understands rows and first-row tokens.
       first-row      -> (->> ... :data :rows first)               
dataset sad-toucans   -> (data/with-temp-db ...)                  ; dataset [name] run against a temp DB from metabase.test.data.dataset-definitions
use postgres          -> (datasets/with-dataset :postgres ...)    ; use [driver] - run against a different driver.

;;; ---------------------------------------- QL CLAUSE TOKENS ----------------------------------------

of cities             -> {:source_table [10]}                     ; of [table]
aggregate count       -> {:aggregation ["count"]}                 ; aggregate [symb field?]
breakout price        -> {:breakout [20]}                         ; breakout [field]
filter and > price 2
           <= price 4 -> {:filter ["AND" [">" 20 2]               ; filter [& args]
                                         ["<=" 20 4]]}
limit 10              -> {:limit 10}                              ; limit [n]
order price-          -> {:order [[20 "DESCENDING"]]}             ; order [& fields]
order ag.0+           -> {:order [["aggregation" 0] "ASCENDING"]} ; Arguments are field symbols suffixed by + or -.
page 1 items 10       -> {:page {:page 1, :items 10}}             ; page [x] items [y]

;;; ---------------------------------------- FIELD SYNTAX ----------------------------------------

field
table.field
ag.0                  -> ["aggregate" 0]                          ; for :order clause
city_id->cities.name  -> ["fk->" city_id cities.name]             ; foreign key
venue...name                                                      ; nested field

;;; ---------------------------------------- RELATIVE DATES SYNTAX ----------------------------------------

relative-days -1   -> ["relative_date" "days" -1]
relative-years -2  -> ["relative_date" "years" -2]
relative-months 1  -> ["relative_date" "months" 1]
```

# Examples

```clojure
(Q aggregate count of checkins
   filter > date "2015-01-01")

(Q aggregate sum id of venues
   breakout price
   order sum-)

(Q return :data of venues
   aggregate avg category_id
   breakout price
   order ag.0+)

(Q dataset sad-toucan-incidents
   return rows count of incidents
   filter and > timestamp "2015-06-01"
              < timestamp "2015-06-03"
   order timestamp+)

(Q dataset tupac-sightings
   return rows of sightings
   aggregate count
   breakout city_id->cities.name
   order ag.0-
   limit 10)

(Q dataset geographical-tips use mongo
   aggregate rows of tips
   filter = venue...name "Kyle's Low-Carb Grill"
   order id
   limit 10)
```
