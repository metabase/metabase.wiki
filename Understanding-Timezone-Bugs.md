# Timezones can be painful

This page provides information on the overall "timezone architecture" and common types of bugs we've encountered.

If you're encountering issues a good first step is to read over our [timezone troubleshooting guide](https://metabase.com/docs/latest/troubleshooting-guide/timezones.html). If you can't fix the issue, this document can help provide context to understand potential bugs.

# Timezones in the data

Timestamps can be stored be in databases with or without explicit timezone information. 
Storing timestamps with the timezone identifies both the local time and the instant. Without an explicit timezone, other layers in the stack must use their own timezone settings to infer a zone.

# Timezones all over

Using Metabase brings into contact many (possibly conflicting) timezones. At a high level these are the entities that have may a timezone.

* Server hosting Metabase
* JVM running Metabase
* Metabase's own database timezone
* The reporting timezone configured by an admin (optional and only supported for some databases)
* Databases connected to Metabase
* The user's browser accessing Metabase

Serialization between these components is another possible source of error.

# Why not just use UTC?

It is common advice that all timestamps in software should be stored in UTC.
The claim is that if you do that, you don't need to worry about timezones ever again.
Metabase rejects this idea.

Local time is often useful information. Using exclusively UTC throws local time away,

As an example of why local time is useful, imagine you want to analyze restaurant reservation data. If a reservation was made for `2019-08-19T22:00:00Z` we don't know what meal it was likely for. It could be a 6pm dinner in New York or a 12pm lunch in Honolulu.

# Common classes of bugs



__1. Conflict within the front end__

Two views of the same data disagree. e.g. a bar shows 'July 4' on the axis, but 'July 5' in the tooltip

__2. Front end <-> API disagreement__

The API is returning a correct value to the client, but an incorrect value is rendered.

__3. API is wrong__

The server is producing the wrong value. Here it's especially important to isolate the different timezones that might be affecting the data. There are many misconfiguration issues that look like this type of bug.