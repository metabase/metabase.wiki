# Links

| Summary | link | level |
| --- | --- | -- | 
| https://malli.io | Malli Playground | basic |
| https://github.com/metosin/malli | Malli README | basic |
| https://github.com/metosin/malli/blob/master/docs/function-schemas.md | Function Schemas Readme | intermediate |
| https://github.com/metosin/malli/blob/master/docs/tips.md | `Tips` Readme (good stuff in here) | advanced |
| https://github.com/metosin/malli/tree/master/docs | Other Docs | |

---

# Metabase Malli Cheatsheet

## In the app
- mc/validate
- mc/explain
- me/humanize
- mu/defn
  - like s/defn but accepts malli schemas

## dev-time helpers (occasionally used in the app itself)
- umd/describe
- mp/provide
- mg/generate
- mg/sample

```clojure
(ns malli.cheatsheet
  (:require [malli.core :as mc] ;; nocommit
            [malli.error :as me]
            [malli.util :as mut]
            [metabase.util.malli :as mu]
            [metabase.util.malli.describe :as umd] ;; umd/describe
            [malli.provider :as mp]
            [malli.generator :as mg]
            [malli.transform :as mtx]
            [clojure.test.check.generators :as gen]))
```

## Mc/Validate - Mc/Validates a value againsta a given schema.

```clojure

(mc/validate int? 3)
;; => true

(mc/validate int? "3")
;; => false

```
## Mc/Explain - like spec's mc/explain data. Returns nil when validation passes
```clojure

(mc/explain int? 3)
;; => nil

(mc/explain int? "3")
;; => {:schema int?, :value "3", :errors ({:path [], :in [], :schema int?, :value "3"})}

(mc/explain [:map [:x [:map [:y int?]]]] {:x {}})
;; => {:schema [:map [:x [:map [:y int?]]]], :value {:x {}}, :errors ({:path [:x :y], :in [:x :y], :schema [:map [:y int?]], :value nil, :type :malli.core/missing-key})}

```
## Me/Humanize - rewrites the output of mc/explain into something that is usually easier to read
```clojure

(me/humanize (mc/explain [:map [:x [:map [:y int?]]]] {:x {}}))
;; => {:x {:y ["missing required key"]}}

;; malli schemas accept properties:
(mc/validate :string "")
;; => true

(mc/validate [:string {:min 3}] "")
;; => false

(me/humanize (mc/explain [:string {:min 3}] ""))
;; => ["should be at least 3 characters"]

```
malli schemas are extensible:
```clojure
(def special-kw [:and
                 keyword?
                 [:fn {:error/message "kw name must be less than 3 long"}
                  (fn [kw]
                    (> 3 (count (name kw))))]])

(me/humanize (mc/explain special-kw :cd))
;; => nil

(me/humanize (mc/explain special-kw :bar))
;; => ["kw name must be less than 3 long"]


(me/humanize (mc/explain [:map [:record special-kw]] {:record "abc/def"}))
;; => {:record ["should be a keyword"
;;              "kw name must be less than 3 long"
;;              "kw namespace must be less than 3 long"]}

```
## malli schemas can be as strict + detailed as we need:
```clojure

;; (def Address map?)

```
-- vs --
```clojure

;; (def Address
;;   [:map
;;    [:id string?]
;;    [:tags [:set keyword?]]
;;    [:address
;;     [:map
;;      [:street string?]
;;      [:city string?]
;;      [:zip int?]
;;      [:lonlat [:tuple double? double?]]]]])

```
-- vs --
```clojure

(def Address
  [:map
   [:id string?]
   [:tags [:set {:min 1 :max 10} keyword?]]
   [:address
    [:map
     [:street [string? {:min 1}]]
     [:city [string? {:min 1}]]
     [:zip pos-int?]
     [:lonlat
      [:tuple
       [double? {:title "Latitude" :min -180 :max 180}]
       [double? {:title "Longitude" :min -90 :max 90}]]]]]])

(mc/validate Address {})
;; => false

(mc/validate Address {:id "EyMHW13oSVb3dXbA045xk37",
                      :tags #{:a :b},
                      :address {:street "bird rd.",
                                :city "melrose",
                                :zip 11510,
                                :lonlat [-238.79638671875 -0.01470947265625]}})
;; => true

(me/humanize
 (mc/explain Address
             {:id "EyMHW13oSVb3dXbA045xk37",
              :tags #{:a :b},
              :address {:street "bird rd.",
                        :city "melrose",
                        :zip -11510,
                        :lonlat [-238.79638671875 -0.01470947265625]}}))
;; => {:address {:zip ["should be a positive int"]}}

```
## mu/defn - like s/defn for malli, but with better error reporting.

Checks input and output for invalid shapes, and returns high-signal error messages:

### Invalid _input_

```clojure

(mu/defn f :- int? [a :- int? b :- [:map [:x int?]]]
  (+ a (:x b)))

(try (f "1" 2)
     (catch Exception e [(ex-message e) (ex-data e)]))
;; => [":malli.core/invalid-input {:input [:cat int? [:map [:x int?]]], :args [\"1\" 2], :schema [:=> [:cat int? [:map [:x int?]]] int?]}"
;;     {:type :malli.core/invalid-input,
;;      :data {:input [:cat int? [:map [:x int?]]], :args ["1" 2], :schema [:=> [:cat int? [:map [:x int?]]] int?]}
;;      :link "https://malli.io?schema=%5B%3Acat%20int%3F%20%5B%3Amap%20%5B%3Ax%20int%3F%5D%5D%5D%0A&value=%5B%221%22%202%5D%0A"
;;      :humanized [["should be an int"]]}]

```
### Invalid _output_
```clojure
(mu/defn g :- int? [] "3")

(try (g)
     (catch Exception e [(ex-message e) (ex-data e)]))
;; => [":malli.core/invalid-output {:output int?, :value \"3\", :args [], :schema [:=> :cat int?]}"
;;     {:type :malli.core/invalid-output,
;;      :data {:output int?, :value "3", :args [], :schema [:=> :cat int?]},
;;      :link "https://malli.io?schema=int%3F%0A&value=%223%22%0A",
;;      :humanized ["should be an int"]}]

```
# Devtime helpers to get a handle on what a schema _means_:

## Describe - Given a schema, returns a description in english
```clojure
(umd/describe [:maybe [:map {:title "user"} [:id int?]]])
;; => "nullable map(titled: 'user') where {:id -> <integer>}"

(umd/describe [:map
               [:name int?]
               [:docstring string?]
               [:args [:vector symbol?]]])
;; => "map where {:name -> <integer>, :docstring -> <string>, :args -> <vector of symbol>}"

```
## Provide - Given a sequence of shapes, returns a schema that matches them.
```clojure
;; > it's not always super accurate

(mp/provide [{:a 1} {:a 2} {:a 3 :b "tree"}])
;; => [:map [:a int?] [:b {:optional true} string?]]

```
## Generate + Sample - show examples that match a schema.
```clojure
;; generate returns one, and sample returns increasingly complicated examples.

(mg/generate [:vector int?])
;; => [-5023786 -218]

(mg/sample [:vector int?])
;; => ([] [] [-1 0] [0] [2] [-4 -1 -1] [2 1] [0 0] [-1] [205 -19 105 -23 -1 -35 -17 -1])

```
### note: They don't always work:
```clojure

(try (mg/generate [:vector {:min 100000} [:and int? [:= 3]]])
     (catch Throwable e [(ex-message e) (ex-data e)]))
;; => ["Couldn't satisfy such-that predicate after 100 tries."
;;     {:pred #function[malli.impl.util/f--42056--42057/fn--42063],
;;     :gen #clojure.test.check.generators.Generator{:gen #function[clojure.test.check.generators/such-that/fn--81348]},
;;     :max-tries 100}]

;; ### this can be aliveiated:
(mg/generate [:vector [:and {:gen/elements [3 4]}
                       int?
                       [:or [:= 3] [:= 4]] ;; note: this is better written [:enum 3 4], but that will generate properly
                       ]])
;; => [3 4 3]

```
-- or --
```clojure

(require '[clojure.test.check.generators :as gen])

(mg/generate
 [:vector {:title "Vector of only Prime Integers"}
  [:and {:gen/gen (gen/fmap
                   (fn gen-prime [_] (rand-nth [1 2 3 5 ,,,]))
                   gen/nat)}
   int?
   [:fn

    (fn prime? [x] (#{1 2 3 5 ,,,} x))]]])

```
