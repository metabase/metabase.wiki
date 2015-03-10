# Overview

We are encountering a lot of situations where users want to ask questions that involve linked data. Examples:
* Top 10 most active users based on records in a reservations table with a user_id. Here we would like to display the name
* Graphing a count of reservations by users who are active
* Accessing rolledup stats in a JSON field
* Event logs would have a structure that ideally can be used at read time without requiring the ingestor to aware of it.

Below a "linked field" refers to a field that is either inside of a JSON blob in a table or that is in a table that a foreign key in the current table references.

# Goals
* Provide the same language primitive to access nested or linked fields regardless of underlying storage
* Allow semistructured data to be used without requiring a processing step that breaks them out into columns

# Expected Limitations
* This primitive will not (yet) tackle arrays within JSON
* This primitive will not explicitly tackle M2M relationships or reverse foreign keys (ala django)
* This primitive will not be aware of nested records (like in BigQuery)
* This primitive will not be aware of fields that have timestamp indexed records (like in HBase or Cassandra)

# Details
## Query Language Extension
The main addition here will be a new operator, ".". This operator takes two arguments, a field that is a ForeignKey or a JSON Blob.

An example query:

    {"aggregation": ["sum", [".", json_field_id, nested_json_field_id]]}

## Client Extension
* Aggregation operator field arguments can be a field that is linked from a field in the current table
* Filter operator field arguments can be a field that is linked from a field in the current table
* Group by fields can be a field that is linked from 

## Metabase Field Model Extension
We would add a parent key (to Field) to the field model which would represent nested fields. If this is not null, it means the field in question is within a json (or bson) field. 


## Analyze DB Extension
For all fields that are marked as a JSON blob, we should introspect each blob (or perhaps a sample) and for each key in the dictionary (and recurse into each nested dictionary), create a Field, with the enclosing JSON blob as the parent.
