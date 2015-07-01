# Abstract

MongoDB and other document-oriented databases can and often contain documents with column values that are dictionaries or other abstract data types with key-value lookup semantics. These databases support a variety of operations on these "nested" Fields, such as filtering by them.
 
We would like to let Users use such "nested" Fields when querying where appropriate.

## Sample User Story

Lucky, employee of fictional company Geographical Tips, Inc. (herein after, "the company"), is a heavy Metabase user. The company aggregates data about places and businesses in a Mongo DB affectionately named "Pacer". Collections of places feature said nested columns. A document might look something like this:

```clojure
;; Sample Pacer Document 
{:name    "Tempest"
 :address {:street  "430 Natoma"
           :city    "San Francisco"
           :state   "CA"
           :zip     94105
           :country "US"}}
```

The company is trying to expand its coverage of specific markets such as the Greater New York City Metropolitan Area, and Lucky is tasked with writing a "design doc" that details a proposed plan of action for expanding this coverage. Lucky needed to know about the existing coverage of the region for her report. She turned to Metabase, and tried to find the count of Pacer documents whose city was "New York City". Unfortunately, Metabase did not *yet* support such queries, and she had to spend several days learning how to write Mongo queries by hand.

# Expected 

User can write queries that reference so-called "nested" Fields. The user should be allowed to select from a list of "nested" Field keys when building in Query in the Query Builder for filtering and other purposes.

Note this requirement primary concerts the use of "nested" Fields of a top-level Field. Support for recursively nested Fields is desirable but is of lower priority.

# Actual

User cannot write queries that reference "nested" Fields.

# Requirements

* To exposing the available keys for "nested" Fields in the Query Builder, we'll need to have some internal notion of "nested" Fields in the underlying code.

## Models

* Appropriate augmentations will need to be made to the model layer so that it may express said notion of "nested" Fields.
  * This will almost certainly require a DB migration.

*  It may be desirable to introduce a new Field `base_type`, `:DictionaryField`, to signify that some top-level Field supports "nested" Field access. (Currently, all Mongo dictionary Fields are marked as `:UnknownField`).

## Backend

* The API will need to return "nested" Field information in appropriate endpoints so the frontend can make use of it.

* Not all drivers are expected to support "nested" Fields. A new capability keyword shall be introduced so drivers that *do* support "nested" Fields can declare their support.

* Drivers that support "nested" Fields will need to collect and intern, in some fashion, the possible "nested" Field keys of a Field.
   *  This should be represented by a new optional driver protocol to get said nested Field information; syncing should be largely implemented in a driver-neutral way, like it is for top-level Fields

*  The QP will need to understand and handle nested Fields appropriately.

## QL

* The Query Language may need extensions to its grammar for expressing "nested" Field access, depending on the implementation.

## Frontend

*  The frontend will need to expose available nested Field keys where appropriate in the UI.
   *  Appropriate designs will need to be made & reviewed.
   *  The designs will need to be implemented in code when finished.

*  The admin page may need updates to expose editing the metadata of nested Fields if desired

*  Models & Controllers will need to be updated appropriately.

# Questions

*  What information would we like to keep? 
   *  Do we need just the names of nested Field keys (which is theoretically all we need to generate appropriate native queries)
   *  Should we capture type information so appropriate UI widgets can be shown to the User and appropriate QL transformations can be made by the QP 
      *  i.e., date widgets for `DateFields`
      *  Should we keep special_type information (e.g. `timestamp_milliseconds`)
         *  Should the user be able to markup nested Fields?
      *  Should we attempt to auto-infer the types of nested Fields based on name and values like we do for top-level Fields?

*  How should this information be represented in the model layer?

# Possibilities

Possible UI designs are outside the scope of this document. Here we will focus on possible ways the necessary backend changes can be implemented.

### 1. Introduce a New "SubField" Model Type

Introduce a new model, `SubField`, to represent the nested keys of a referenced `Field`.

### 2. Introduce a New "Nested Keys" Field Column

*  Introduce a new column for Field that contains some (probably JSON-encoded) information containing details about the nested Field keys. 
   *  The nested Field information stored could as little as a string name for each key or a dictionary of                    properties about the Field.
   *  This could also conceivably be a SQL array (e.g., `VARCHAR[]`)
   *  For JSON encoding, this can be an array nested field items or a dictionary of field key -> info about the Field

#### Example `Field` object with `subfields` column
```clojure
{:name      "address"
 :subfields {"street" {:type         :CharField
                       :special_type :name}}}
```
   
#### Problems

We will almost certainly need to know more about nested Fields than just their name. For example, we'll want type information so that we may display appropriate UI widgets.

This means we will inevitably end up storing nested Field information as a JSON object that contains a dictionary for each nested Field whose keys some subset of the columns of `Field`. We will effectively be creating a new anonymous type for nested Fields. Improvements and changes to the Field model itself will not affect nested Field data. Syncing logic such as auto-type inference will likely need to change to work with nested Fields. 

This does mean, however, that nested Fields can contain additional information a top-level Field cannot, although I can't think of any use-cases for this.

This would also mean we need some QL changes to reflect usage of a nested Field key.

### 3. Proposed Solution - Store Nested Fields as Fields

Store nested Field information as Fields. Add a new column to Field, `parent_id`, which is a nullable foreign key to Field. Top-level fields will leave this `nil`; nested Fields will have the ID of their parent Field.

```clojure
{:id        100
 :table_id  1
 :name      "address"
 :parent_id nil}

{:parent_id    100
 :table_id     1
 :name         "street"
 :type         :CharField
 :special_type :name}
```

No changes will need to be made to QL itself. The Query Expander should inline information about "parent" Fields in the fields of the expanded query.

#### Advantages

*  Nested Fields can be treated largely the same as top-level Fields; code (such as syncing logic) will be able to do things like auto-type inference with minimal tweaks. Similarly, UI changes would be minimized (nested Fields can use the same widgets as top-level ones).

*  API changes would probably be minimal since most affected endpoints are set up to return all the `Fields` for a given `Table`, which would include nested Fields automatically

*  No changes would need to be made to the QL - just use the ID of a nested Field instead of a regular Field

*  Likely faster than JSON-encoding nested Field info since there's no serialization / deserialization occuring

*  Improvements to `Field` would affect nested Fields

##### Disadvantages

*  Meaning of a `Field` muddied somewhat