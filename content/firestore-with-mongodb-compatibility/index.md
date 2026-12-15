# Firestore with MongoDB compatibility

## 2026-12-14

### Feature

Firestore Enterprise edition databases can now enable both the Firestore API
and the MongoDB compatibility API. For more information, see
[Update database configuration](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/create-databases#update_database_configuration).

---
## 2026-12-09

### Feature

You can search for and manage your Firestore resources by using
Knowledge Catalog. This feature is generally available
([GA](https://cloud.google.com/products#product-launch-stages)). For more
information, see [View Knowledge Catalog
insights](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/knowledge-catalog).

---
## 2026-12-01

### Feature

[Query insights](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/query-insights) for
Firestore with MongoDB compatibility provides near real-time metrics at
one-minute granularity for intervals within the past six hours to help you monitor
active queries and identify high-latency or unindexed queries.

### Feature

Query insights for Firestore with MongoDB compatibility provides
[index recommendations](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/query-insights#index_recommendations)
that periodically analyze historical query patterns to suggest composite
indexes for improving query performance.

---
## 2026-11-09

### Feature

Firestore with MongoDB compatibility offers conversational analytics, which lets you query
operational data using natural language. This feature is powered by the
[Conversational Analytics API](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/overview).
This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).
For more information, see [Conversational analytics for Firestore with MongoDB compatibility](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics/firestore-mongodb-compatibility).

---
## 2026-10-19

### Feature

[Text search](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/text-query)
and [Geospatial search](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/geo-query)
are generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-10-12

### Feature

Firestore with MongoDB compatibility now supports QueryData, which you can use to build
data agents that interact with the data in your database using conversational
language. For more information, see [QueryData overview](https://docs.cloud.google.com/gemini/data-agents/querydata/firestore-mongodb-compatibility/data-agent-overview).

This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-06-01

### Feature

Support for searching for and managing your Firestore resources
using Knowledge Catalog, which is a platform for
storing, managing, and accessing your metadata. To learn more, see
[View Knowledge Catalog insights](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/knowledge-catalog).

---
## 2026-04-20

### Feature

The maximum document size has been
increased to 16 MiB. To learn more, see [Behavior differences](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/behavior-differences#documents).

### Feature

Support for text and geospatial search. You
can create text indexes, perform text and geospatial search queries using
the `$text` and `$near` operators, handle language settings, and calculate
relevance scores. To learn more, see [Text search](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/text-query)
and [Geospatial search](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/geo-query).

These features are available in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

`$lookup` now supports `let` and `pipeline`.

### Feature

Support for [Change Streams](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/change-streams).
Change streams let applications access real-time changes (inserts, updates, and deletes) made to a
collection or to an entire database.

This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

Support for the `drop()` command to delete entire collections.

This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-04-09

### Feature

You can now use
Gemini Code Assist to get AI-powered assistance in Firestore
to [generate MQL queries using natural language prompts](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/write-mql-gemini).
This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-03-16

### Feature

Support for [managing TTL indexes](https://cloud.google.com/firestore/mongodb-compatibility/docs/ttl#create_ttl_index) in the MongoDB API.

---
## 2026-02-02

### Feature

The Firestore databases page in the Google Cloud console now includes
a status column. Possible statuses include:

* Ready
* Cloning is in progress
* Restoring from backup is in progress
* Deleted
* Failed

For the cloning and restore statuses, the status column updates upon completion.

---
## 2025-11-21

### Feature

Support for Object as document `_id` identifier.

---
