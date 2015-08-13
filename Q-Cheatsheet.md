`metabase.test.util.q` defines a pair of macros that exist to make writing unit tests and doing interactive development more convenient.

*  `Q` expands *and runs* a query written in the DSL
*  `Q` expands a query written in the DSL and returns the expanded query dict

```clojure
;;; ---------------------------------------- SPECIAL TOKENS ----------------------------------------

return some-fn         (->> ... some-fn)                        ; return [& args] thread results through args with ->>.
       rows            (->> ... :data :rows)                    ; Also understands rows and first-row tokens.
       first-row       (->> ... :data :rows first)               
dataset sad-toucans    (data/with-temp-db ...)                  ; dataset [name] run against a temp DB from metabase.test.data.dataset-definitions
use postgres           (datasets/with-dataset :postgres ...)    ; use [driver] - run against a different driver.

;;; ---------------------------------------- QL CLAUSE TOKENS ----------------------------------------

of cities              {:source_table [10]}                     ; of [table]
aggregate count        {:aggregation ["count"]}                 ; aggregate [symb field?]
breakout price         {:breakout [20]}                         ; breakout [field]
filter and > price 2   {:filter ["AND" [">" 20 2]               ; filter [& args]
           <= price 4                  ["<=" 20 4]]}                         
limit 10               {:limit 10}                              ; limit [n]
order price-           {:order [[20 "DESCENDING"]]}             ; order [& fields]
order ag.0+            {:order [["aggregation" 0] "ASCENDING"]} ; Arguments are field symbols suffixed by + or -.
page 1 items 10        {:page {:page 1, :items 10}}             ; page [x] items [y]

;;; ---------------------------------------- FIELD SYNTAX ----------------------------------------

field
table.field
ag.0                   ["aggregate" 0]                          ; for :order clause
city_id->cities.name   ["fk->" city_id cities.name]             ; foreign key
venue...name                                                    ; nested field

;;; ---------------------------------------- RELATIVE DATES SYNTAX ----------------------------------------

relative-days -1       ["relative_date" "days" -1]
relative-years -2      ["relative_date" "years" -2]
relative-months 1      ["relative_date" "months" 1]
```

# Examples

The following are some examples of `Q` followed by their expansion.

```clojure
(Q return :data of venues
   aggregate avg category_id
   breakout price
   order ag.0+)

(->> (driver/process-query
      {:type     "query"
       :database (data/db-id)
       :query    {:source_table (data/id :venues)
                  :aggregation  ["avg" (data/id :venues :category_id)]
                  :breakout     [(data/id :venues :price)]
                  :order_by     [[["aggregation" 0] "ascending"]]}})
     :data)


(Q dataset sad-toucan-incidents
   return rows count of incidents
   filter and > timestamp "2015-06-01"
              < timestamp "2015-06-03"
   order timestamp+)

(->> (data/with-temp-db [db (data/dataset-loader) dataset-definitions/sad-toucan-incidents]
       (driver/process-query
        {:type     "query"
         :database (:id db)
         :query    {:source_table &incidents:id
                    :filter       ["AND" [">" &incidents.timestamp:id "2015-06-01"]
                                         ["<" &incidents.timestamp:id "2015-06-03"]]
                    :order_by     [[&incidents.timestamp:id "ascending"]]}}))
     rows
     count)


(Q dataset tupac-sightings
   return rows of sightings
   aggregate count
   breakout city_id->cities.name
   order ag.0-
   limit 10)

(->> (data/with-temp-db [db (data/dataset-loader) dataset-definitions/tupac-sightings]
       (driver/process-query
        {:type     "query"
         :database (:id db)
         :query    {:source_table &sightings:id
                    :aggregation  ["count"]
                    :breakout     [["fk->" &sightings.city_id:id &cities.name:id]]
                    :order_by     [[["aggregation" 0] "descending"]]
                    :limit        10}}))
     rows)


(Q dataset geographical-tips use mongo
   aggregate rows of tips
   filter = venue...name "Kyle's Low-Carb Grill"
   order id
   limit 10)

(datasets/with-dataset :mongo
  (data/with-temp-db [db (data/dataset-loader) dataset-definitions/geographical-tips]
    (driver/process-query
     {:type     "query"
      :database (:id db)
      :query    {:aggregation  ["rows"]
                 :source_table &tips:id
                 :filter       ["=" &tips.venue.name:id "Kyle's Low-Carb Grill"]
                 :order_by     [[&tips.id:id "ascending"]]
                 :limit        10}})))
```
