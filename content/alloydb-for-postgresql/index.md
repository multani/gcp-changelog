# AlloyDB for PostgreSQL

## 2026-12-14

### Feature

Incremental refresh for Hierarchical Navigable Small World (HNSW) vector indexes
in the AlloyDB for PostgreSQL columnar engine is generally available
([GA](https://cloud.google.com/products#product-launch-stages)) for PostgreSQL
17 and later. During automatic and manual refreshes, the columnar engine updates
cached HNSW indexes incrementally in memory instead of performing a full
rebuild. By updating the index incrementally, the columnar engine avoids
temporarily using twice the index size in memory.

For more information about accelerating HNSW vector search and refreshing column
store data, see
[Accelerate vector search with the columnar engine](https://docs.cloud.google.com/alloydb/docs/ai/accelerate-with-ce)
and
[Maintain freshness of in-memory column store data](https://docs.cloud.google.com/alloydb/docs/columnar-engine/maintain-content-freshness).

---
## 2026-12-10

### Feature

You can estimate the peak memory required to build a Scalable Nearest Neighbors
(ScaNN) index in AlloyDB for PostgreSQL by running the
`google_vector.estimate_scann_min_build_mem()` user-defined function (UDF). The
UDF returns a suggested minimum setting in kilobytes (kB) for the
`maintenance_work_mem` parameter to help prevent out-of-memory (OOM) errors and
index build failures caused by insufficient memory. This feature is available
for PostgreSQL 17 and later with the `google_vector` and `alloydb_scann`
extensions installed in your database.

For more information, see
[Estimate ScaNN index build memory](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index#estimate-scann-index-build-memory).

### Feature

Deferred ScaNN vector index creation on empty tables or tables with
insufficient rows is
[generally available (GA)](https://cloud.google.com/products#product-launch-stages)
and enabled by default. The `scann.enable_index_with_insufficient_data` flag
defaults to `on`.

For more information, see
[Create a deferred index](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index#deferred-index-creation-for-empty-tables-insufficient-rows).

### Feature

Stable recall in AlloyDB is available in
[Preview](https://cloud.google.com/products#product-launch-stages) for
PostgreSQL 17 and later. The feature supports Scalable Nearest Neighbors
(ScaNN) `AUTO` mode vector indexes and `MANUAL` mode indexes that use the `SQ8`
or `FLAT` quantizer. Stable recall uses embedded machine learning models to stop
scans early at the target recall threshold without manual tuning.

For more information, see
[Maintain stable vector search
recall](https://docs.cloud.google.com/alloydb/docs/ai/maintain-stable-vector-recall).

---
## 2026-12-08

### Feature

[Private Service Connect](https://docs.cloud.google.com/alloydb/docs/about-private-service-connect) is
now the default private IP connectivity option when you create an
AlloyDB for PostgreSQL cluster in the Google Cloud console in a new Google Cloud project.
Private Service Connect lets you connect to your instance from multiple
Virtual Private Cloud (VPC) networks across different groups, projects, or
organizations, and it supports automatic endpoint and DNS record provisioning.

For more information, see [Private IP overview](https://docs.cloud.google.com/alloydb/docs/private-ip) and
[Connect to an instance using Private Service Connect](https://docs.cloud.google.com/alloydb/docs/configure-private-service-connect).

---
## 2026-11-09

### Feature

The following AlloyDB AI features and improvements are generally
available ([GA](https://cloud.google.com/products#product-launch-stages)):

* Smart batching for AI functions: AI function acceleration is generally
  available for `ai.if`, `ai.rank`, `ai.analyze_sentiment`, `ai.summarize`,
  `ai.extract`, `ai.classify`, and `ai.generate` on AlloyDB
  clusters running PostgreSQL 17 and later. Smart batching automatically
  batches and offloads eligible AI operations for asynchronous evaluation.
  It improves query execution speed without requiring you to rewrite queries
  into complex array structures. In PostgreSQL 18 and later, this feature
  is enabled by default. For more information, see
  [Accelerate performance for queries with AI functions](https://docs.cloud.google.com/alloydb/docs/ai/accelerate-ai-queries).
* Sentiment analysis: the `ai.analyze_sentiment` function is generally
  available on AlloyDB clusters running PostgreSQL 17 and
  later. This built-in function classifies the sentiment of text as positive,
  negative, or neutral directly within SQL queries in real time. For
  more information, see
  [Analyze text sentiment](https://docs.cloud.google.com/alloydb/docs/ai/analyze-sentiment).

---
## 2026-11-04

### Feature

Direct Iceberg access in AlloyDB for PostgreSQL is available for PostgreSQL 18
and later ([in Preview](https://cloud.google.com/products#product-launch-stages)).
This feature lets you query Apache Iceberg tables in Cloud Storage or Lakehouse
runtime catalog and accelerate analytical queries using the AlloyDB columnar
engine.

For more information, see
[Access Iceberg data from
AlloyDB](https://docs.cloud.google.com/alloydb/docs/access-iceberg-data-from-alloydb).

### Feature

Syncing data from BigQuery into AlloyDB is generally available
([GA](https://cloud.google.com/products#product-launch-stages)). This feature
lets you copy or mirror analytical tables from BigQuery into AlloyDB for
low-latency operational access using the `alloydb_sync` extension.

For more information, see
[Sync BigQuery data to AlloyDB](https://docs.cloud.google.com/alloydb/docs/sync-bigquery-data-to-alloydb).

### Feature

AlloyDB Express is available in
[Preview](https://cloud.google.com/products#product-launch-stages) for
PostgreSQL 18. Optimized for rapid prototyping and for workflows that use AI
coding agents, this configuration provides the following features:

* Fast provisioning
* Scale-to-zero compute when idle
* A monthly free tier for the first 12 months of usage
* One-click upgrades to AlloyDB for PostgreSQL

For more information, see
[AlloyDB Express overview](https://docs.cloud.google.com/alloydb/docs/express-overview).

---
## 2026-11-03

### Change

AlloyDB for PostgreSQL now defaults to [PostgreSQL major version 18](https://docs.cloud.google.com/alloydb/docs/db-version-policies#support-table)
for new clusters.

---
## 2026-11-02

### Feature

You can now tune SQL queries using AI. Available starting with version 1.6.2 of
the `google_ml_integration` extension, the `ai.tune_sql` function uses an LLM
along with query execution plans, schemas, and runtime stats to recommend query
optimizations. The function identifies performance bottlenecks and provides
recommendations for query rewrites, indexes, statistics collection, Grand
Unified Configuration (GUC) flags, and table analyze and vacuum operations.
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

For more information, see
[Tune SQL queries using AI](https://docs.cloud.google.com/alloydb/docs/tune-sql-queries-ai) and
[Database advisor flags](https://docs.cloud.google.com/alloydb/docs/reference/database-advisor-flags).

---
## 2026-10-30

### Fixed

For AlloyDB clusters compatible with PostgreSQL 18 or later,
an instance restart is no longer required when you enable or edit
[Advanced Query Insights](https://docs.cloud.google.com/alloydb/docs/using-advanced-query-insights) settings,
including changing the query length or enabling active query analysis. For
clusters compatible with PostgreSQL 17 or earlier, saving changes still requires
an instance restart.

For more information, see
[Use Advanced Query Insights](https://docs.cloud.google.com/alloydb/docs/using-advanced-query-insights) and
[Monitor active queries](https://docs.cloud.google.com/alloydb/docs/monitor-active-queries).

---
## 2026-10-29

### Feature

AlloyDB AI adds pre-registered support for the following Gemini models in version
1.6.5 and later of the `google_ml_integration` extension:

* `gemini-3.1-flash-lite`
* `gemini-3.5-flash`
* `gemini-3.5-flash-lite`
* `gemini-3.6-flash`
* `gemini-3.7-flash`
* `gemini-3.8-flash`
* `gemini-4-argon`

Version 1.6.5 of the `google_ml_integration` extension sets `gemini-3.5-flash-lite` as the default Gemini model and removes the `gemini-2.0-flash`, `gemini-2.0-flash-lite`, `gemini-2.5-flash`, `gemini-2.5-flash-lite`, and `gemini-2.5-pro` models from the list of pre-registered models.

Additionally, AlloyDB AI adds pre-registered support for the `semantic-ranker-512` reranking model.

For more information, see
[Pre-registered Agent Platform models](https://docs.cloud.google.com/alloydb/docs/reference/supported-ai-models#pre-registered-models).

---
## 2026-10-28

### Announcement

The following AlloyDB AI and vector search features and improvements are
generally available
([GA](https://cloud.google.com/products#product-launch-stages)):

* The `alloydb_scann` extension supports four-level tree (4LT) ScaNN vector
  indexes on PostgreSQL 17 and later, providing support for tables with up to
  10 billion vector rows. For more information, see
  [Four-level ScaNN tree indexes](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index#create-scann-index-manual).
* 4LT ScaNN vector indexes support automatic index maintenance. For more
  information, see [Create a ScaNN index](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index)
  and
  [Maintain vector indexes automatically](https://docs.cloud.google.com/alloydb/docs/ai/maintain-vector-indexes#maintain-index-automatically).
* You can enable streaming functionality for ScaNN vector indexes by setting
  the `scann.satisfy_limit` parameter to `relaxed_order`. When enabled, the
  vector scan continues searching through additional leaf partitions until it
  finds enough results to satisfy the `LIMIT` clause of your query, improving
  recall on filtered searches. Additionally, you can enable this feature for
  parallel process scans by setting the `scann.enable_parallel_satisfy_limit`
  database flag to `on`. For more information, see
  [ScaNN index reference](https://docs.cloud.google.com/alloydb/docs/reference/ai/scann-index-reference#scann-satisfy-limit)
  and
  [Best practices for tuning ScaNN indexes](https://docs.cloud.google.com/alloydb/docs/ai/best-practices-tuning-scann#improve-recall-for-filtered-searches).
* Vector assist simplifies the deployment and management of your AlloyDB
  vector workloads by helping you set up production-ready vector search
  capabilities, including embedding generation, query optimization, and index
  creation for vector types such as Hierarchical Navigable Small World (HNSW).
  For more information, see
  [Vector assist overview](https://docs.cloud.google.com/alloydb/docs/ai/vector-assist-overview).
* For AlloyDB for PostgreSQL instances running PostgreSQL 17 and later, the
  maximum supported value for `num_leaves` when building ScaNN vector indexes
  is increased from 30,000,000 to 104,857,600. For more information, see
  [Create a ScaNN index](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index) and
  [ScaNN index reference](https://docs.cloud.google.com/alloydb/docs/reference/ai/scann-index-reference).
* You can use the
  [`external_search_fdw`](https://docs.cloud.google.com/alloydb/docs/reference/extensions#external_search_fdw)
  extension to connect to external search clusters and query their data
  directly from your database using the following search sources:

  + [Elasticsearch](https://docs.cloud.google.com/alloydb/docs/elastic-search)
  + [Solr](https://docs.cloud.google.com/alloydb/docs/solr-search)
  + [OpenSearch](https://docs.cloud.google.com/alloydb/docs/opensearch)
* AlloyDB supports the `rum` extension for high-performance full-text search
  operations on PostgreSQL 17 and earlier. The `rum` extension extends
  standard GIN indexes by storing positional information directly in the
  index, letting you perform faster phrase searches and relevance ranking
  without accessing the table data. For more information, see
  [Create and manage a RUM index](https://docs.cloud.google.com/alloydb/docs/ai/create-rum-index).

### Fixed

AlloyDB provides more accurate memory usage estimation and prevents
out-of-memory (OOM) errors when you build a ScaNN
[four-level tree index](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index#create-scann-index-manual).
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages). This update
improves the stability of index builds by enforcing memory limits and
improving memory estimation under constrained conditions.

### Feature

Identity and Access Management (IAM) group authentication is generally available
([GA](https://cloud.google.com/products#product-launch-stages)) for new and
existing AlloyDB clusters running PostgreSQL 15 and later. With
IAM group authentication, you can manage database roles and
privileges at the group level across primary instances and read pool instances,
including first-time sign-ins directly to read pool instances. You can also
preserve individual and IAM group user configurations when you
migrate from a Cloud SQL for PostgreSQL backup.

For more information, see
[IAM database authentication
overview](https://docs.cloud.google.com/alloydb/docs/database-users/iam-authentication) and
[Manage IAM
authentication](https://docs.cloud.google.com/alloydb/docs/database-users/manage-iam-auth).

### Security

In response to [GCP-2026-071](https://docs.cloud.google.com/support/bulletins#gcp-2026-071), Google is
updating AlloyDB managed components. The fix to the certificate store is shipped
in a new maintenance version that AlloyDB applies during
[scheduled maintenance](https://docs.cloud.google.com/alloydb/docs/maintenance#timing), so you don't need to
manually update AlloyDB managed instances. You can also apply the fix by
[performing self-service maintenance](https://docs.cloud.google.com/alloydb/docs/self-service-maintenance).

Depending on how you connect to AlloyDB, take the following actions:

* If you use the AlloyDB Auth Proxy, then upgrade it to
  [v1.17.2 or later](https://docs.cloud.google.com/alloydb/docs/auth-proxy/connect#install). If you run the
  standalone proxy binary, then also update the host's certificate authority
  (CA) certificates.
* If you use the
  [AlloyDB Language Connectors](https://docs.cloud.google.com/alloydb/docs/connect-language-connectors), then
  update the language runtime and operating system CA certificates (for example,
  Go 1.26.10 or 1.27.3 or later).

---
## 2026-10-27

### Announcement

The following AlloyDB AI functions and improvements are available in
[Preview](https://cloud.google.com/products#product-launch-stages):

* The `ai.extract` function lets you extract structured data from
  unstructured text directly within your database queries without needing
  external extraction pipelines. For more information, see
  [Extract structured data](https://docs.cloud.google.com/alloydb/docs/ai/extract-structured-data).
* The `ai.classify` function lets you categorize unstructured text into
  predefined labels directly within your database queries. For more
  information, see [Classify text](https://docs.cloud.google.com/alloydb/docs/ai/classify-text).
* Parameter names and signatures for AI query engine functions
  (`ai.analyze_sentiment`, `ai.summarize`, and `ai.agg_summarize`) are
  updated. For more information, see
  [Model endpoint reference](https://docs.cloud.google.com/alloydb/docs/reference/model-endpoint).

  + The `prompt` and `prompts` parameters are renamed to `input` and
    `inputs` in scalar and batch functions respectively.
  + An optional `additional_instructions` parameter is added to
    `ai.summarize` and `ai.agg_summarize` to provide custom instructions to
    guide summary formatting, length, and tone.
  + In cursor-based versions of `ai.analyze_sentiment` and `ai.summarize`,
    the `prompt` parameter is removed.
  + `ai.agg_summarize` supports multiple positional signatures, including
    passing optional additional instructions and specifying model IDs.

---
## 2026-10-19

### Feature

Lakehouse federation in AlloyDB is generally available
([GA](https://cloud.google.com/products#product-launch-stages)). This feature
lets you query live data in BigQuery directly from AlloyDB using the
`bigquery_fdw` extension without moving or duplicating the data.

For more information, see
[Access to real-time data in BigQuery overview](https://docs.cloud.google.com/alloydb/docs/access-real-time-data-overview)
and
[Configure access to real-time data in BigQuery](https://docs.cloud.google.com/alloydb/docs/configure-access-real-time-data).

---
## 2026-09-21

### Feature

You can now use the AlloyDB Columnar Engine as a read-optimized, in-memory
cache for HNSW vector indexes. This feature is generally available
([GA](https://cloud.google.com/products#product-launch-stages)). It accelerates vector search
performance and increases queries per second (QPS) for vector workloads.

For more information, see
[Accelerate queries with the Columnar Engine](https://docs.cloud.google.com/alloydb/docs/ai/accelerate-with-ce).

---
## 2026-09-11

### Feature

You can now monitor the status, throughput, and backlog of the audit logging
pipeline for your AlloyDB for PostgreSQL instances and nodes using
Cloud Monitoring.

For more information, see
[Monitor audit log pipeline status](https://docs.cloud.google.com/alloydb/docs/pgaudit/view-audit-log#monitor-audit-log-pipeline-status).

---
## 2026-09-02

### Feature

AlloyDB real-time data access to BigQuery (in [Preview](https://cloud.google.com/products#product-launch-stages)) now offers limit pushdown and runtime projects:

* Limit pushdown: when you query foreign tables, some `LIMIT` and `OFFSET` clauses are automatically pushed down to BigQuery, reducing network transfer and improving query response times. For more information, see [Access to real-time data in BigQuery overview](https://docs.cloud.google.com/alloydb/docs/access-real-time-data-overview).
* Runtime projects: you can specify an optional runtime project at either the foreign server or foreign table level to execute queries and manage compute costs independently of the project that stores your data. For more information, see [Configure access to real-time data in BigQuery](https://docs.cloud.google.com/alloydb/docs/configure-access-real-time-data).

Consider using least-privilege security controls to restrict foreign server usage.
For more information, see [Secure BigQuery data access using the foreign data wrapper](https://docs.cloud.google.com/alloydb/docs/security-best-practices#secure-bq-fdw).

---
## 2026-08-21

### Fixed

AlloyDB now provides more accurate memory usage estimation, and it prevents out-of-memory (OOM) errors when you build a ScaNN [four-level tree index](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index#create-scann-index-manual). This feature is in [Preview](https://cloud.google.com/products#product-launch-stages). This update improves the stability of index builds by enforcing memory limits and improving memory estimation under constrained conditions.

For more information, see [Create a ScaNN index](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index#create-scann-index-manual).

---
## 2026-08-17

### Feature

You can now use the
[Model Context Protocol (MCP) Toolbox for Databases](https://docs.cloud.google.com/alloydb/docs/connect-ide-using-mcp-toolbox#access-advanced-query-insights)
to access AlloyDB observability features and advanced query insights directly in
your IDE.

---
## 2026-08-07

### Feature

You can now sync tables from BigQuery into your AlloyDB instance, either as a
one-time operation or on a periodic schedule. This feature (in [Preview](https://cloud.google.com/products#product-launch-stages))
lets you enable operational analytics that benefit from low-latency,
transactional access to your data lake.

For more information, see [Sync BigQuery data to AlloyDB](https://docs.cloud.google.com/alloydb/docs/sync-bigquery-data-to-alloydb).

### Feature

AlloyDB integration with BigQuery lets you connect your operational and
analytical data through real-time data access (lakehouse federation), periodic
data synchronization, and one-time table syncs. These features are in [Preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [Choose how to access BigQuery data from AlloyDB](https://docs.cloud.google.com/alloydb/docs/choose-access-bigquery-data-from-alloydb).

---
## 2026-08-04

### Feature

AlloyDB now supports Best Matching 25 (BM25) indexes for full-text search in
[Preview](https://cloud.google.com/products#product-launch-stages).
You can use the `pg_textsearch` extension to create BM25 indexes and optimize
probabilistic ranking of full-text search. This feature is supported on AlloyDB
instances running PostgreSQL 17 or 18.

For more information, see [Create and manage a BM25 index](https://docs.cloud.google.com/alloydb/docs/ai/create-bm25-index).

---
## 2026-07-28

### Feature

**Note:** IAM group authentication is available in [Preview](https://cloud.google.com/products#product-launch-stages)
for new AlloyDB clusters. To enable this feature on an existing cluster,
contact your Google Cloud account team.

IAM group authentication for AlloyDB is available in [Preview](https://cloud.google.com/products#product-launch-stages) for new clusters running PostgreSQL 15 and later. This feature simplifies database user management by allowing access management at the group level, where group members inherit database roles and permissions. To use this feature, enable the `alloydb.iam_authentication` and `alloydb.iam_group_authentication` database flags.

For more information, see [IAM group authentication](https://docs.cloud.google.com/alloydb/docs/database-users/iam-authentication#group-auth) and [Manage IAM authentication](https://docs.cloud.google.com/alloydb/docs/database-users/manage-iam-auth#group).

---
## 2026-07-27

### Feature

AlloyDB write endpoints are now available in
[Preview](https://cloud.google.com/products#product-launch-stages).
Write endpoints simplify database connection management by providing a stable
domain name service (DNS) name for your applications, decoupling them from
instance IP addresses. During disaster recovery switchovers or failovers,
AlloyDB automatically updates the endpoint to point to the new primary instance.

For more information, see
[Manage database connections with write endpoints](https://docs.cloud.google.com/alloydb/docs/manage-write-endpoints).

### Feature

AlloyDB now supports cross-region failover in
[Preview](https://cloud.google.com/products#product-launch-stages). You can
optionally enable cross-region failover to automate the recreation of the
original primary when a secondary cluster is promoted while maintaining your
replication topology without requiring manual cluster deletion or re-creation.
Cross-region failover is supported only for topologies with a single primary
cluster and a single secondary cluster.

For more information, see [About cross-region
replication](https://docs.cloud.google.com/alloydb/docs/cross-region-replication/about-cross-region-replication)
and [Work with cross-region
replication](https://docs.cloud.google.com/alloydb/docs/cross-region-replication/work-with-cross-region-replication).

### Feature

External search with AlloyDB now supports [OpenSearch](https://docs.cloud.google.com/alloydb/docs/opensearch) in [Preview](https://cloud.google.com/products#product-launch-stages).
You can use the [`external_search_fdw`](https://docs.cloud.google.com/alloydb/docs/reference/extensions#external_search_fdw) extension to connect to an OpenSearch cluster and query its data directly from your database.

---
## 2026-07-23

### Feature

Transparent query forwarding is now available in
[Preview](https://cloud.google.com/products#product-launch-stages) for clusters compatible with PostgreSQL 17 and 18. With this
feature, the primary node in a cluster intercepts read-only queries and
selectively forwards them to read pool instances while maintaining
read-your-writes consistency.

For more information, see [Optimize resources and isolate read queries with transparent query forwarding](https://docs.cloud.google.com/alloydb/docs/transparent-query-forwarding).

---
## 2026-07-08

### Feature

External search with AlloyDB now supports Apache [Solr](https://docs.cloud.google.com/alloydb/docs/solr-search) in [Preview](https://cloud.google.com/products#product-launch-stages).
You can use the [`external_search_fdw`](https://docs.cloud.google.com/alloydb/docs/reference/extensions#external_search_fdw) extension to connect to a Solr cluster and query its data directly from your database.

---
## 2026-06-16

### Feature

AlloyDB integration with Knowledge Catalog is now generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

This integration provides a unified metadata view to simplify data governance and analysis. It includes near real-time synchronization and expanded metadata details, like primary and foreign keys.

For more information, see [Integrate AlloyDB with Knowledge Catalog](https://docs.cloud.google.com/alloydb/docs/knowledge-catalog-integration).

---
## 2026-06-15

### Feature

The Database Insights remote Model Context Protocol (MCP) server now supports
the following advanced query insights tools for AlloyDB for PostgreSQL:

* `get_advanced_aggregated_query_stats`
* `get_advanced_aggregated_wait_event_stats`
* `get_advanced_time_series_query_stats`
* `get_advanced_time_series_wait_event_stats`
* `get_index_recommendations`

For more information, see [Database Insights remote MCP server](https://docs.cloud.google.com/alloydb/docs/reference/mcp/databaseinsights/mcp/index).

### Feature

You can publish an [AlloyDB for PostgreSQL conversational analytics agent in
Gemini Enterprise](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics/alloydb/create-data-agents#publish-agent-gemini-enterprise).
This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-06-02

### Feature

You can now configure a cooldown period to determine when autoscaling occurs
for your read pool instances. For more information, see
[Scale an instance](https://docs.cloud.google.com/alloydb/docs/instance-read-pool-scale#autoscale-read-pool).

---
## 2026-05-21

### Fixed

ChatGPT users are now able to list and use the AlloyDB toolset provided by the
AlloyDB remote MCP server.

---
## 2026-05-11

### Announcement

AlloyDB now offers extended support for clusters running major PostgreSQL versions that have reached their end-of-life (EOL) as defined by the PostgreSQL community. Extended support provides an additional three years of support after the end of regular support, giving you more time to plan and perform major version upgrades. For more information, see [Extended support for AlloyDB for PostgreSQL](https://docs.cloud.google.com/alloydb/docs/extended-support).

---
## 2026-04-28

### Change

When the initial user or password is unspecified during cluster creation, a locked [`postgres` role](https://docs.cloud.google.com/alloydb/docs/database-users/overview#postgres-user) with `null` password is created.

---
## 2026-04-22

### Feature

[Database Migration Service quick-start migrations](https://docs.cloud.google.com/alloydb/docs/quick-start-migrations-guide)
(in [Preview](https://cloud.google.com/products#product-launch-stages))
are now integrated into AlloyDB to provide a lightweight, continuous migration
flow. This feature automates setup for sources with private IPs in a VPC network,
including Cloud SQL for PostgreSQL and self-managed databases on Compute Engine.

For more information, see
[Quick-start migrations overview](https://docs.cloud.google.com/database-migration/docs/about-quick-start-migrations)
in the Database Migration Service documentation.

---
## 2026-04-21

### Feature

The integration between AlloyDB for PostgreSQL and Knowledge Catalog (in [Preview](https://cloud.google.com/products#product-launch-stages)) is now enabled by default for all new AlloyDB clusters.

This integration provides a unified view of your metadata to simplify data governance and analysis. Recent enhancements feature near real-time synchronization, with updates reflecting in Knowledge Catalog within minutes, as well as expanded metadata details that now include Primary Keys and Foreign Keys.

For more information, see [Integrate AlloyDB for PostgreSQL with Knowledge Catalog](https://docs.cloud.google.com/alloydb/docs/knowledge-catalog-integration).

### Feature

You can now use the AlloyDB columnar engine to act as a read-optimized,
in-memory cache for HNSW indexes. This
increases the number of queries per second (QPS) that your database can handle
for vector search workloads. This feature is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [Accelerate vector search with the
columnar engine](https://docs.cloud.google.com/alloydb/docs/ai/accelerate-with-ce).

---
## 2026-04-20

### Feature

You can now use the [Database Insights remote MCP server](https://docs.cloud.google.com/alloydb/docs/reference/mcp/databaseinsights/mcp/index) to analyze AlloyDB's performance and system metrics. This feature is in [GA](https://cloud.google.com/products#product-launch-stages).

### Feature

The AlloyDB remote MCP server—available through the global endpoint—is now generally
available ([GA](https://cloud.google.com/products#product-launch-stages))
and includes support for the following:

* Read-only execute SQL.
* Tools to help you update your instance, export and import data, create a
  backup, and restore your cluster.
* Public IP.
* Private Service Connect endpoint automation.

For more information, see [Use the AlloyDB remote MCP server](https://docs.cloud.google.com/alloydb/docs/ai/use-alloydb-mcp).

### Issue

ChatGPT users aren't able to list or use the AlloyDB toolset provided
by the AlloyDB remote MCP server.

---
## 2026-04-17

### Issue

When querying your Elasticsearch data using
[standard SQL queries](https://docs.cloud.google.com/alloydb/docs/elastic-search#sql-query) and specifying an
`OFFSET`, if the `OFFSET` gets pushed down, it gets applied twice. For example,
if your SQL query contains `OFFSET 5`, AlloyDB tries
to push the `OFFSET` down. Then, AlloyDB applies the
`OFFSET` again when the results are returned.

### Feature

External search with AlloyDB now supports Elasticsearch in [Preview](https://cloud.google.com/products#product-launch-stages).

With this update, you can use the `external_search_fdw` extension to connect to Elasticsearch and perform hybrid searches within AlloyDB. This integration allows you to combine the capabilities of AlloyDB with Elasticsearch for advanced search scenarios. For more information, see [Access Elasticsearch data from AlloyDB](https://docs.cloud.google.com/alloydb/docs/elastic-search).

### Announcement

The following AlloyDB AI function capabilities are available in [Preview](https://cloud.google.com/products#product-launch-stages):

* You can now use AI function acceleration and the new `AI Function Apply` node to run faster queries with AI functions. This feature optimizes the execution of SQL queries that use the `ai.if` and `ai.rank` functions in PostgreSQL 17. For more information, see [Accelerate performance for queries with AI functions](https://docs.cloud.google.com/alloydb/docs/ai/accelerate-ai-queries).
* You can now use optimized AI functions to accelerate your AI queries while reducing operational costs. By training a smaller, faster proxy model on a sample
  of your data, AlloyDB can process most AI queries locally and only fall back to a remote LLM when necessary. For more information, see [Accelerate queries using optimized functions](https://docs.cloud.google.com/alloydb/docs/ai/accelerate-queries-optimized-functions).
* You can now use the sentiment analysis and summarization functions. These functions let you process and analyze unstructured data directly in your database:

  + `ai.analyze_sentiment`: classifies the emotional tone of text as positive, negative, or neutral, helping you analyze real-time customer feedback from thousands of raw, unstructured product reviews.
  + `ai.summarize`: condenses lengthy text into its essential information. Use this to extract key decisions and action items from sources like meeting transcripts or technical documentation.
  + `ai.agg_summarize`: an aggregate function that processes multiple rows in a column to generate a single, unified summary for a group. For instance, you can summarize all reviews for a specific seller using a `GROUP BY` clause.

  For more information, see [Evaluate sentiment](https://docs.cloud.google.com/alloydb/docs/ai/evaluate-sentiment) and [Summarize content](https://docs.cloud.google.com/alloydb/docs/ai/summarize-content).

---
## 2026-04-16

### Announcement

The following vector search improvements are now available in
[Preview](https://cloud.google.com/products#product-launch-stages):

* AlloyDB now supports Vector assist. Vector assist is an
  AlloyDB extension that simplifies the deployment and management of your
  AlloyDB vector workloads. It helps you set up production-ready vector search
  capabilities, such as embedding generation, query optimization, and index
  creation for vector types like HNSW. For more information about vector
  assist, how it works, and its limitations, see
  [Vector assist overview](https://docs.cloud.google.com/alloydb/docs/ai/vector-assist-overview).
* You can now defer ScaNN index creation on an empty table or a table with
  insufficient rows until the table has sufficient data. For more information,
  see [Create a ScaNN index](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index#deferred-index-creation-for-empty-tables-insufficient-rows).
* The `alloydb_scann` extension now supports four-level tree indexes,
  providing support for tables with up to 10 billion vector rows. For more
  information, see [Four-level ScaNN tree
  indexes](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index#create-scann-index-manual).

### Feature

Adaptive filtering from inline filtering to pre-filtering is now generally
available ([GA](https://cloud.google.com/products#product-launch-stages)).
With AlloyDB AI, you can use adaptive filtering to optimize filtered
vector searches. This feature enables the query optimizer to use cost-based
analysis to dynamically choose the most efficient filtering strategy—either
inline filtering or pre-filtering—based on real-time data distributions. This
improves filtered vector search performance without requiring manual tuning or
intervention. Note that the feature adaptive filtering from pre-filtering to inline
filtering is still in
[Preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [Understand adaptive filtering in AlloyDB AI](https://docs.cloud.google.com/alloydb/docs/ai/adaptive-filtering).

### Announcement

The `alloydb_scann` extension is updated to include the following
vector search improvements. These features are generally available
([GA](https://cloud.google.com/products#product-launch-stages)):

* By default, new ScaNN vector index builds are automatically tuned.
  Manually-tuned indexes can be converted to automatically-tuned indexes. For
  more information, see [Create a ScaNN
  index](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index).
* You can now automatically maintain your ScaNN vector indexes. AlloyDB
  incrementally manages your index such that when your dataset grows, AlloyDB
  updates centroids and splits large outlier partitions to provide better QPS
  and search results. For more information, see [Maintain indexes
  automatically](https://docs.cloud.google.com/alloydb/docs/ai/maintain-vector-indexes#maintain-index-automatically).

---
## 2026-04-15

### Feature

The AlloyDB for PostgreSQL index advisor is enabled by default. It provides vector
search index recommendations for Scalable Nearest Neighbors (ScaNN) indexes. For
more information, see [Use the index advisor](https://docs.cloud.google.com/alloydb/docs/use-index-advisor).

---
## 2026-04-14

### Breaking

As of April 10, 2026, you can create, run, and edit
[Gemini Cloud Assist investigations](https://docs.cloud.google.com/cloud-assist/investigations)
only if you have a [Premium Support contract](https://cloud.google.com/support/premium).
You can use Gemini Cloud Assist investigations to
[monitor and troubleshoot your AlloyDB for PostgreSQL instance with AI assistance](https://docs.cloud.google.com/alloydb/docs/monitor-troubleshoot-with-ai).

If you ran an investigation prior to April 10, 2026, then the results of the
investigation continue to be available to you in the Google Cloud console.

---
## 2026-04-06

### Feature

The QueryData tool lets you to query the data in your database using
conversational language and build data agents. For more information, see
[QueryData tool
overview](https://docs.cloud.google.com/alloydb/docs/ai/data-agent-overview).
This feature is available in
([Preview](https://cloud.google.com/products#product-launch-stages)).

The preview release increases the accuracy of SQL generation with value search queries which match values and their context within a database. Value search queries trigger automatically. QueryData also adds support for Parameterized secure views (PSVs) to help secure applications that use natural language queries. For more information, see [Secure and control access to application data using parameterized secure views](https://cloud.google.com/alloydb/docs/ai/secure-app-data-parameterized-secure-views).

---
## 2026-04-03

### Feature

The [`gcloud beta alloydb connect`](https://docs.cloud.google.com/sdk/gcloud/reference/beta/alloydb/connect)
command is now available in
[Preview](https://cloud.google.com/products#product-launch-stages). This command
provides a simplified way to connect securely to AlloyDB
instances by using the AlloyDB Auth Proxy and `psql`. For more information,
see [Connect using gcloud CLI](https://docs.cloud.google.com/alloydb/docs/connect-gcloud).

---
## 2026-04-02

### Change

You can now enable [Advanced Query Insights on primary
clusters](https://docs.cloud.google.com/alloydb/docs/cross-region-replication/work-with-cross-region-replication#secondary-cluster-instance)
which have secondary clusters configured. Advanced Query Insights is not supported on secondary
clusters. If you perform a switchover, you must re-enable Advanced Query
Insights on the new primary cluster.

---
## 2026-03-31

### Feature

Hot standby enhances the AlloyDB high availability (HA) architecture to improve
failover times and to ensure consistent performance after failover. AlloyDB
continuously replicates transactions to the standby node to keep caches warm
and to ensure that the node is ready to take over quickly during a failover.
This feature is generally available ([GA](https://cloud.google.com/products#product-launch-stages)) in PostgreSQL 18 and is automatically
enabled for all new instances. For more information, see the
[AlloyDB high availability overview](https://docs.cloud.google.com/alloydb/docs/high-availability).

---
## 2026-03-30

### Feature

AlloyDB now offers conversational analytics, which lets users query their
operational data using natural language. This feature is powered by the
[Conversational Analytics API](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/overview),
which can help you translate complex human dialog into precise database queries
to provide actionable insights. This feature is in
[Preview](https://docs.cloud.google.com/products#product-launch-stages).
For more information, see [Conversational analytics for AlloyDB overview](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics/alloydb).

---
## 2026-03-25

### Feature

Database server compatibility with PostgreSQL version 18 is now generally
available ([GA](https://cloud.google.com/products#product-launch-stages)):

* You can [create AlloyDB clusters](https://docs.cloud.google.com/alloydb/docs/cluster-create#procedure)
  with PostgreSQL 18 compatibility.
* You can [upgrade](https://docs.cloud.google.com/alloydb/docs/upgrade-db-inplace-major-version) existing
  AlloyDB clusters running PostgreSQL major versions 14, 15, 16, or 17 to
  PostgreSQL major version 18 with one click.
* You can use Database Migration Service to
  [migrate databases to AlloyDB](https://docs.cloud.google.com/database-migration/docs/postgresql-to-alloydb/migration-src-and-dest).

### Feature

The following AlloyDB AI features are available in [Preview](https://cloud.google.com/products#product-launch-stages):

* You can now use the `ai.hybrid_search()` function, which fuses results from
  each search type into a single list using the Reciprocal Rank Fusion (RRF)
  algorithm. For more information, see [Run hybrid vector similarity search](https://docs.cloud.google.com/alloydb/docs/ai/run-hybrid-vector-similarity-search).
* AlloyDB supports the `rum` extension for complex full-text search
  operations. The `rum` extension extends standard GIN indexes by storing
  positional information directly in the index. This enables faster phrase
  searches and relevance ranking without needing to access the table data. For
  more information, see [Create and manage a RUM index](https://docs.cloud.google.com/alloydb/docs/ai/create-rum-index).

### Change

When no major version is specified, AlloyDB for PostgreSQL now defaults to
[PostgreSQL major version 17](https://docs.cloud.google.com/alloydb/docs/db-version-policies#support-table)
for new clusters.

---
## 2026-03-20

### Feature

AlloyDB lets you monitor node-level metrics in Google Cloud console
and Metrics Explorer to provide detailed troubleshooting guidance for read
pools and to identify nodes causing performance regressions. For more
information, see [System insights metrics reference](https://docs.cloud.google.com/alloydb/docs/reference/system-insights-metrics).

---
## 2026-03-16

### Feature

AlloyDB now supports the 2 vCPU C4A machine type (`c4a-highmem-2-lssd`),
which is powered by Google Axion, Google's custom Arm-based processor.
This expansion provides a smaller entry point and more flexibility for
scaling your production workloads using Axion-based instances. For more information,
see [Choose an AlloyDB machine type](https://docs.cloud.google.com/alloydb/docs/choose-machine-type).

### Feature

AlloyDB enhanced backups are generally available
([GA](https://cloud.google.com/products#product-launch-stages)).
You can now select the Enhanced tier during cluster creation, manage your
project-level backups with tiered tabs, and delete an enhanced backup. For more
information, see
[Manage enhanced backups](https://docs.cloud.google.com/alloydb/docs/backup/manage-enhanced-backups).

---
## 2026-03-05

### Feature

AlloyDB enhanced backups are generally available
([GA](https://cloud.google.com/products#product-launch-stages)).
You can now select the Enhanced tier during cluster creation, manage your
project-level backups with tiered tabs, and delete an enhanced backup. For more
information, see
[Manage enhanced backups](https://docs.cloud.google.com/alloydb/docs/backup/manage-enhanced-backups).

---
## 2026-03-03

### Feature

The following AlloyDB AI features are now generally available ([GA](https://cloud.google.com/products#product-launch-stages)):

* [Auto vector embeddings](https://docs.cloud.google.com/alloydb/docs/ai/generate-manage-auto-embeddings-for-tables) provide a scalable, automated solution for managing the lifecycle of vector embeddings for large-scale datasets, eliminating the need for manual reindexing or custom scripts. This feature keeps embeddings in sync with transactional data and now supports incremental refresh in `manual` mode, ensuring that embeddings are only generated for new or updated rows. Additionally, you can perform incremental table refreshes or migration up to 130x faster than traditional row-by-row processing using `bulk` mode, improving efficiency for semantic search and Retrieval Augmented Generation (RAG).
* [AI functions](https://docs.cloud.google.com/alloydb/docs/ai/ai-query-engine-landing) integrate LLMs like Gemini to bring 'world knowledge' to your AlloyDB data and incorporate advanced semantic search and ranking capabilities directly into your SQL workflows. This feature includes out-of-the-box functions for filtering (`ai.if`), semantic ranking (`ai.rank`), generation (`ai.generate`), and forecasting (`ai.forecast`).
* Experience higher performance in AlloyDB AI by utilizing array-based AI functions. You can perform batch processing of natural language prompts directly within your SQL queries, significantly improving efficiency for large-scale AI operations. For more information, see [Perform intelligent SQL queries using AI functions](https://docs.cloud.google.com/alloydb/docs/ai/evaluate-semantic-queries-ai-operators).

---
## 2026-02-23

### Feature

Gemini Cloud Assist investigation capabilities are now supported in
AlloyDB ([Preview](https://cloud.google.com/products/#product-launch-stages)).

For more information, see
[Troubleshoot slow queries with AI assistance](https://docs.cloud.google.com/alloydb/docs/troubleshoot/slow-queries-ai).

---
## 2026-02-19

### Feature

AlloyDB now integrates with Database Center to provide prioritized health
monitoring in the Google Cloud console. This integration highlights critical
and high-priority risks, offering one-click navigation to recommended fixes and
system insights for quick resolution. For more information, see
[Monitor the health of your AlloyDB clusters and instances](https://docs.cloud.google.com/alloydb/docs/monitor-health-clusters-instances).

---
## 2026-02-17

### Feature

AlloyDB [performance snapshot and reports](https://docs.cloud.google.com/alloydb/docs/optimize-database-performance-compare-snapshots) now support read pool instance nodes, providing deeper observability into read operations and replica-specific performance issues.

### Feature

You can now use the [AlloyDB remote MCP server](https://docs.cloud.google.com/alloydb/docs/ai/use-alloydb-mcp).
The AlloyDB remote MCP server lets you interact easily with AlloyDB clusters
from LLMs, AI applications, and AI-enabled development platforms.

This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now make AI function calls in bulk rather than row-by-row, which lets you
scale your intelligent workflows faster with new support for array-based
processing. For more information, see
[Perform intelligent SQL queries using AI functions](https://docs.cloud.google.com/alloydb/docs/ai/evaluate-semantic-queries-ai-operators).

This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Announcement

New best practices are available for securing generative AI agents using Model
Context Protocol (MCP) with Google Cloud databases. This guide covers key
security measures like least privilege, native database controls, and secure
agent design to help you build safer AI applications. For more information, see
[Best practices for securing agent interactions with Model Context Protocol](https://docs.cloud.google.com/alloydb/docs/ai/secure-agent-interactions-mcp).

---
## 2026-02-09

### Fixed

We are announcing the release of support for the AlloyDB language connectors and
Auth Proxy with [Auto IAM Authentication](https://docs.cloud.google.com/alloydb/docs/connect-iam#automatic)
and managed connection pooling. This feature and the fix for the issue from
below is available starting with maintenance version 20260107.02\_05. Clusters
with a maintenance window that may not have received this release can use
[self-service maintenance](https://docs.cloud.google.com/alloydb/docs/self-service-maintenance)
to perform a maintenance update.

---
## 2026-02-05

### Feature

[Virtual columns for
expressions](https://cloud.google.com/alloydb/docs/columnar-engine/add-frequent-expressions)
is a feature of the columnar engine in
[Preview](https://cloud.google.com/products#product-launch-stages) that
significantly improves query performance and reduces CPU consumption. It caches
the results of frequently used expressions, which is especially beneficial for
analytical workloads on large datasets. This feature is supported for PostgreSQL
version 16 and higher.

---
## 2026-01-27

### Feature

Database server compatibility with PostgreSQL version 18 is now available for
preview ([Preview](https://cloud.google.com/products#product-launch-stages)).
You can
[create AlloyDB clusters](https://cloud.google.com/alloydb/docs/cluster-create#procedure)
with PostgreSQL 18 compatibility.

---
## 2026-01-21

### Issue

Automatic IAM authentication is unavailable when you use managed connection
pooling with the AlloyDB Auth Proxy and Language Connectors. To sign into your
database without a password, use manual IAM authentication. For more
information, see [Connect using an IAM account](https://docs.cloud.google.com/alloydb/docs/connect-iam)

---
## 2026-01-20

### Feature

You can
[create AlloyDB cluster instances](https://docs.cloud.google.com/alloydb/docs/cluster-create)
in Bangkok, Thailand (`asia-southeast3`). For more information, see
[AlloyDB locations](https://docs.cloud.google.com/alloydb/docs/locations) and
[AlloyDB for PostgreSQL pricing](https://cloud.google.com/alloydb/pricing).

---
## 2026-01-19

### Feature

AlloyDB now supports the Z3 machine series, which are powered by 4th generation Intel x86 processors (Sapphire Rapids) with Titanium SSD. These instances offer machine sizes, with up to 88 vCPU and 704 GiB RAM, that let you run storage-intensive workloads with large working datasets. For more information, see [Choose an AlloyDB machine type](https://docs.cloud.google.com/alloydb/docs/choose-machine-type#z3-standardlssd). This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2026-01-15

### Fixed

Memory usage estimation is more accurate for high-dimensional vector indexes. This
fix prevents out of memory (OOM) errors by enforcing defined memory constraints
throughout the index build process. You might need to increase your
`maintenance_work_mem settings` to align with the real usage estimates.

---
## 2025-12-24

### Change

The extension `vector`, which includes `pgvector` functions and operators, is updated to version 0.8.1.

---
## 2025-12-18

### Feature

Managed connection pooling is now generally available ([GA](https://cloud.google.com/products#product-launch-stages)). This feature optimizes resource usage to improve workload scalability and reliability. It is compatible with the AlloyDB Auth Proxy and Language Connectors. For more information, see [Configure managed connection pooling](https://docs.cloud.google.com/alloydb/docs/configure-managed-connection-pooling).

### Feature

AlloyDB database [performance snapshot reports](https://docs.cloud.google.com/alloydb/docs/optimize-database-performance-compare-snapshots#generate-a-performance-snapshot-report) now include a SQL Report section, which lists the top 50 queries by total elapsed time, read I/O, and standard deviation of elapsed time. This helps you identify and optimize resource-intensive queries.

---
## 2025-12-17

### Feature

You can now use Gemini 3.0 Flash
([Preview](https://cloud.google.com/products#product-launch-stages))
when you call generative AI functions in AlloyDB, such as `AI.GENERATE`. Use the
model name `gemini-3-flash-preview`. For more information, see
[Use Gemini 3.0 models](https://docs.cloud.google.com/alloydb/docs/ai/evaluate-semantic-queries-ai-operators#use-gemini-model-3).

### Feature

You can build data agents that interact with the data in your
database using conversational language. Use these data agents as tools to
empower your applications. For more information, see [Data agents overview](https://docs.cloud.google.com/alloydb/docs/ai/data-agent-overview). This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages), and access to it requires a [sign-up](https://forms.gle/pJByTWfenZAWbaXo7).

---
## 2025-12-11

### Feature

AlloyDB now supports the C4 machine series, which are powered by 6th generation Intel Xeon Granite Rapids processors. These instances offer massive machine sizes, with up to 288 vCPU and 2232 GiB RAM, that let you run extremely demanding workloads. For more information,
see [Choose an AlloyDB machine type](https://docs.cloud.google.com/alloydb/docs/choose-machine-type). This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-12-08

### Feature

You can now use Gemini to [fix query errors in the AlloyDB Studio query editor](https://docs.cloud.google.com/alloydb/docs/write-sql-gemini#fix-error-in-queries). This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-12-05

### Feature

Query plan management ([Preview](https://cloud.google.com/products#product-launch-stages)) ensures query plan stability, and protects your
database performance against the risk of query plan regression due to changes
in the database or the optimizer's behavior. AlloyDB continuously monitors,
captures, and logs potential query execution plans, giving you the granular
control to force the optimizer to choose from approved plans, and prevent
unintended regressions. For more information, see [Manage query plans](https://docs.cloud.google.com/alloydb/docs/query-plan-management).

---
## 2025-11-20

### Feature

AlloyDB now supports horizontal [autoscaling for read pool instances](https://docs.cloud.google.com/alloydb/docs/instance-read-pool-scale#autoscale-read-pool). This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-11-19

### Change

The upper limit of the query plans captured per minute is enhanced to 200. For more information, see [Improve query performance using advanced query insights features for AlloyDB](https://docs.cloud.google.com/alloydb/docs/using-advanced-query-insights#gcloud).

### Feature

You can now [perform self-service maintenance](https://docs.cloud.google.com/alloydb/docs/self-service-maintenance)
if you need to apply the latest AlloyDB updates to your clusters as soon as
possible.
Updating to the latest version can unlock AlloyDB features, apply patches,
and let you set deny periods.

---
## 2025-11-18

### Feature

You can now use Gemini 3.0 when you call generative AI functions in AlloyDB, such as `AI.GENERATE`. For more information, see [Use Gemini 3.0 models](https://docs.cloud.google.com/alloydb/docs/ai/evaluate-semantic-queries-ai-operators#use-gemini-model-3).

---
## 2025-11-13

### Feature

AlloyDB AI native vector search accelerator is now generally available ([GA](https://cloud.google.com/products#product-launch-stages)). It includes the following features and improvements:

* The `google_columnar_engine` extension is updated to automatically recommend data for searches, so you don't need to manually add vector columns to the table. For more information, see [Perform a vector search](https://docs.cloud.google.com/alloydb/docs/ai/perform-vector-search#accelerate-filtered-vector-search).
* The `alloydb_scann` extension is updated with new metrics for vector index creation. You can now use the [pg\_stat\_ann\_index\_creation](https://docs.cloud.google.com/alloydb/docs/ai/tune-indexes?resource=scann#vector-index-metrics) view to see the number of rows present in a table at the time of index creation.

---
## 2025-11-11

### Feature

You can now use Dataplex Universal Catalog to discover, search, and manage your
AlloyDB resources, including clusters, databases, and tables. This integration
(in [Preview](https://cloud.google.com/products#product-launch-stages)) provides
a unified view of your metadata, enabling better data
governance and easier analysis. For more information, see
[Manage your AlloyDB resources using Dataplex Universal Catalog](https://docs.cloud.google.com/alloydb/docs/dataplex-catalog-integration).

### Feature

Improve query performance for partitioned tables and complex queries using
parallel execution for the `SELECT` portion of an `INSERT INTO ... SELECT`
query. For more information,
see [Improve select insert performance with parallel select](https://docs.cloud.google.com/alloydb/docs/improve-select-insert-performance-parallel-select).

---
## 2025-11-10

### Feature

AlloyDB AI introduces [auto embedding generation](https://docs.cloud.google.com/alloydb/docs/ai/generate-manage-auto-embeddings-for-tables) in [Preview](https://cloud.google.com/products#product-launch-stages). You can now generate large-scale embeddings to leverage in semantic search and Retrieval Augmented Generation (RAG) on text content.

### Feature

AlloyDB now supports PostgreSQL 17 for migrating from Cloud SQL for PostgreSQL
to AlloyDB for PostgreSQL using your Cloud SQL for PostgreSQL backup. The size
limit for these operations is now 15TB. For more information, see
[Migrate from Cloud SQL for PostgreSQL to AlloyDB](https://docs.cloud.google.com/alloydb/docs/migrate-cloud-sql-to-alloydb).

---
## 2025-10-31

### Announcement

The `alloydb_scann` extension version `0.1.3` is updated to include the following vector search improvements, which are now Generally Available ([GA](https://cloud.google.com/products#product-launch-stages)):

* The columnar engine now automatically includes vector columns in searches, so you don't need to add them to the table manually.
  For more information, see [Perform a vector search](https://docs.cloud.google.com/alloydb/docs/ai/perform-vector-search#accelerate-filtered-vector-search).
* You can use the `pg_stat_ann_index_creation` view for metrics about the number of rows at index creation. For more information, see [Vector index metrics](https://docs.cloud.google.com/alloydb/docs/ai/tune-indexes?resource=scann#vector-index-metrics).

---
## 2025-10-30

### Feature

AlloyDB offers enhanced backups
([Preview](https://cloud.google.com/products#product-launch-stages))
that integrate a cluster's backup operations with the Google Cloud
[Backup and DR Service](https://cloud.google.com/backup-disaster-recovery/docs/concepts/backup-dr).
This integration provides vaulted backups data with retention lock enforcement,
and it uses the Backup and DR Service control plane for centralized policy
management and advanced scheduling for AlloyDB clusters. For more information,
see [Manage enhanced backups](https://cloud.google.com/alloydb/docs/backup/manage-enhanced-backups).

---
## 2025-10-27

### Feature

AlloyDB supports configuring Authorized Networks for Public IP without any
CIDR-range restrictions. Use custom organization policies to limit the size
and number of Authorized Networks. See [Supported custom constraints and
operations](https://cloud.google.com/alloydb/docs/alloydb-custom-constraints#supported-custom-constraints-operations)
for examples.

---
## 2025-10-23

### Feature

You can now perform [time-series forecasting](https://docs.cloud.google.com/alloydb/docs/ai/perform-time-series-forecasting) in AlloyDB to predict future trends based on your historical data. This feature supports various forecasting models, including TimesFM, and is available in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-10-06

### Feature

AlloyDB supports the `tds_fdw` extension, which provides a foreign data wrapper
for accessing databases—such as Microsoft SQL Server and Sybase—that
use the Tabular Data Stream (TDS) protocol. For more information, see [Supported database extensions](https://cloud.google.com/alloydb/docs/reference/extensions). This feature is
[generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-09-30

### Feature

You can enable [`alloydb.enable_cache_aware_costing`](https://cloud.google.com/alloydb/docs/reference/alloydb-flags#alloydb.enable_cache_aware_costing) to turn on
cache awareness for AlloyDB for PostgreSQL's query planner. This improves index
scan query plans for query performance and reduces IO costs. This feature
is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-09-29

### Announcement

The `alloydb_scann` extension version `0.1.3` is updated to include the following vector search improvements in ([Preview](https://cloud.google.com/products#product-launch-stages)):

* You can now [automatically create ScaNN indexes](https://docs.cloud.google.com/alloydb/docs/ai/create-scann-index) that are optimized for search performance or for a balance between index build times and search performance with the auto index feature.
* AlloyDB AI's [adaptive filtering](https://docs.cloud.google.com/alloydb/docs/ai/adaptive-filtering) for filtered vector searches now dynamically switches between pre-filtering and inline filtering. This enhancement further optimizes query performance by allowing the query optimizer to dynamically choose the most efficient filtering strategy. For more information, see [Activate adaptive filtering in AlloyDB AI](https://docs.cloud.google.com/alloydb/docs/ai/activate-adaptive-filtering).
* AlloyDB AI now [integrates ScaNN indexes with the columnar engine](https://docs.cloud.google.com/alloydb/docs/columnar-engine/configure#configure-index-cache). You can now accelerate your vector similarity search by [loading ScaNN indexes into the columnar engine](https://docs.cloud.google.com/alloydb/docs/columnar-engine/manage-content-manually#manage-index-cache).
* The `alloydb_scann` extension now provides a satisfy limit feature that improves query recall for vector searches. If a search returns fewer results than specified in the `LIMIT` clause, the scan continues until the `LIMIT` is met or a configured upper bound is reached. To enable this feature, set the [`scann.satisfy_limit`](https://docs.cloud.google.com/alloydb/docs/reference/ai/scann-index-reference#scann-satisfy-limit) flag to `relaxed order`. You can also use the [`scann.max_pct_leaves_to_search`](https://docs.cloud.google.com/alloydb/docs/reference/ai/scann-index-reference#scann-max-pct-leaves-to-search) flag to configure the upper bound for the search.
* You can enable vector search index recommendations for Scalable Nearest Neighbors (ScaNN) indexes using the AlloyDB index advisor. For more information, see [Use the AlloyDB index advisor with query insights](https://docs.cloud.google.com/alloydb/docs/use-index-advisor-with-query-insights#enable-extensions) or [View the index advisor's index recommendations](https://docs.cloud.google.com/alloydb/docs/use-index-advisor#view-recommendations).
* You can configure automatic index maintenance using the following flags:

  + [`scann.max_background_workers`](https://docs.cloud.google.com/alloydb/docs/reference/alloydb-flags#scann.max_background_workers) flag to control the number of background workers and increase throughput across multiple indexes.
  + [`scann.maintenance_background_naptime_s`](https://docs.cloud.google.com/alloydb/docs/reference/alloydb-flags#scann.maintenance_background_naptime_s) flag to control the minimum delay between maintenance runs.

---
## 2025-09-24

### Feature

You can [create and manage query plan patches](https://cloud.google.com/alloydb/docs/create-manage-query-plan-patches). Query plan patches let you specify the details of the execution plan of your queries. This feature is [generally available (GA)](https://cloud.google.com/products#product-launch-stages).

---
## 2025-09-23

### Feature

You can now provision, manage, and query your databases using the [dedicated Gemini CLI extensions for AlloyDB](https://cloud.google.com/alloydb/docs/connect-ide-using-mcp-toolbox#connect-alloydb-gemini-cli-extension). The extensions provide full lifecycle control of your database - from provisioning instances to exploring schemas and troubleshooting issues. This feature is available in beta.

---
## 2025-09-22

### Feature

The available memory metric now accurately reflects the memory available to
AlloyDB by taking into consideration usable memory from the OS page cache. This
improvement can lead to a lower value of the metric, which you might notice
when you update your version to PG 17 or later. This feature is generally
available ([GA](https://cloud.google.com/products#product-launch-stages))
and is available for AlloyDB for PostgreSQL version 17 and later. For more information,
see [System insights metrics reference](https://cloud.google.com/alloydb/docs/reference/system-insights-metrics).

### Feature

Database server compatibility with PostgreSQL version 17 is now generally available ([GA](https://cloud.google.com/products#product-launch-stages)). You can [create AlloyDB clusters](https://cloud.google.com/alloydb/docs/cluster-create#procedure) with PostgreSQL 17 compatibility.

---
## 2025-09-11

### Feature

AlloyDB supports
[C4A Arm VMs](https://cloud.google.com/compute/docs/general-purpose-machines#c4a_series)
on Google's custom-built Axion processors. C4A VMs are available as predefined
configurations from 1, 4, 8, 16, 32, 48, 64, and 72 vCPUs, up to 576 GB of DDR5
memory. C4A machines are available in
[limited regions](https://cloud.google.com/alloydb/docs/cluster-create#expandable-1).
For more information, see
[Considerations when using the C4A Axion-based machine series](https://cloud.google.com/alloydb/docs/cluster-create#considerations-c4a).
This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-09-04

### Feature

[Parameterized secure views](https://cloud.google.com/alloydb/docs/parameterized-secure-views-overview) in AlloyDB for PostgreSQL enhance data security and row access control while using SQL, providing a new secure interface for application developers. Access to this [Preview](https://cloud.google.com/products#product-launch-stages) feature no longer requires a signup.

### Feature

[AlloyDB AI natural language](https://cloud.google.com/alloydb/docs/ai/natural-language-overview)
delivers secure and accurate responses for
application end user natural language questions. Natural language offers
fragment-based templates, autogenerated concept types, and SQL summaries.
Access to this [Preview](https://cloud.google.com/products#product-launch-stages)
feature no longer requires a signup.

---
## 2025-09-02

### Feature

You can create [organization policies with custom constraints](https://cloud.google.com/alloydb/docs/org-policy) for AlloyDB backups and clusters, and a custom constraint with any field for an AlloyDB instance. This feature is generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

---
## 2025-08-20

### Feature

You can save and manage your SQL scripts in AlloyDB Studio. This feature is in [Preview](https://cloud.google.com/products#product-launch-stages). For more information, see [Saved queries overview](https://cloud.google.com/alloydb/docs/saved-queries).

---
## 2025-07-29

### Feature

Database server compatibility with PostgreSQL version 17 is now available in
[Preview](https://cloud.google.com/products#product-launch-stages).
You can [create AlloyDB clusters](https://cloud.google.com/alloydb/docs/cluster-create#procedure)
with PostgreSQL 17 compatibility.

---
## 2025-07-23

### Announcement

[AlloyDB Omni](https://cloud.google.com/alloydb/omni/current/docs)
version 16.8.0 is generally available
([GA](https://cloud.google.com/products#product-launch-stages)). Version 16.8.0
includes the following features and changes:

* AlloyDB Omni supports PostgreSQL version
  [16.8](https://www.postgresql.org/docs/release/16.8/).
* AlloyDB Omni supports the
  [`pg_squeeze`](https://cloud.google.com/alloydb/omni/current/docs/reference/extensions) extension
  that addresses table bloat and improves data locality.
* You can set up the columnar engine storage cache on dedicated devices. For
  more information, see
  [Configure the columnar engine in AlloyDB Omni](https://cloud.google.com/alloydb/omni/16.8.0/docs/columnar-engine/configure).
* [Improved I/O acceleration](https://cloud.google.com/alloydb/omni/16.8.0/docs/improve-database-performance-using-io-acceleration)
  due to bug fixes in `libaio`.
* [Active Directory](https://en.wikipedia.org/wiki/Active_Directory) authentication integration is generally available ([GA](https://cloud.google.com/products#product-launch-stages)), providing robust user authentication for your database clusters. For more information, see [Integrate Active Directory with AlloyDB Omni](https://cloud.google.com/alloydb/omni/16.8.0/docs/integrate-active-directory).
* Active Directory group-based authorization is available in [Preview](https://cloud.google.com/products#product-launch-stages), enabling granular permission management based on your Active Directory groups. For more information, see [Integrate Active Directory group support with AlloyDB Omni](https://cloud.google.com/alloydb/omni/16.8.0/docs/integrate-ad-group-support-alloydb-omni).

### Announcement

[AlloyDB Omni](https://cloud.google.com/alloydb/omni/current/docs)
version 15.12.0 is generally available
([GA](https://cloud.google.com/products#product-launch-stages)). Version 15.12.0
includes the following features and changes:

* AlloyDB Omni supports PostgreSQL version
  [15.12](https://www.postgresql.org/docs/release/15.12/).
* AlloyDB Omni supports the
  [`pg_squeeze`](https://cloud.google.com/alloydb/omni/current/docs/reference/extensions) extension
  that addresses table bloat and improves data locality.
* You can set up the columnar engine storage cache on dedicated devices. For
  more information, see
  [Configure the columnar engine in AlloyDB Omni](https://cloud.google.com/alloydb/omni/15.12.0/docs/columnar-engine/configure).

### Announcement

The [AlloyDB Omni Kubernetes operator](https://cloud.google.com/alloydb/omni/current/docs/deploy-kubernetes) version 1.5.0 is generally available ([GA](https://cloud.google.com/products#product-launch-stages)) and includes the following features and bug fixes:

* You can install the operator using the [Operator Lifecycle Manager (OLM)](https://olm.operatorframework.io/) for Kubernetes and OpenShift environments. See "Install the AlloyDB Omni operator" for AlloyDB Omni [15.12.0](https://cloud.google.com/alloydb/omni/15.12.0/docs/deploy-kubernetes#olm) and [16.8.0](https://cloud.google.com/alloydb/omni/16.8.0/docs/deploy-kubernetes#olm) for details.
* Low downtime, minor version upgrades for a database cluster in a high availability setup are available in [Preview](https://cloud.google.com/products#product-launch-stages). For more information, see "Perform a minor database version upgrade for AlloyDB Omni on Kubernetes" in the documentation for AlloyDB Omni [15.12.0](https://cloud.google.com/alloydb/omni/15.12.0/docs/upgrade-kubernetes-database-minor-version) and [16.8.0](https://cloud.google.com/alloydb/omni/16.8.0/docs/upgrade-kubernetes-database-minor-version).
* [Active Directory](https://en.wikipedia.org/wiki/Active_Directory) authentication integration on your Kubernetes-based AlloyDB Omni database cluster is generally available ([GA](https://cloud.google.com/products#product-launch-stages)). For more information, see [Integrate Active Directory with AlloyDB Omni on Kubernetes](https://cloud.google.com/alloydb/omni/16.8.0/docs/integrate-active-directory-kubernetes-operator).
* Active Directory group-based authorization on your Kubernetes-based AlloyDB Omni database cluster is available in [Preview](https://cloud.google.com/products#product-launch-stages). For more information, see [Integrate Active Directory group support on Kubernetes](https://cloud.google.com/alloydb/omni/16.8.0/docs/integrate-ad-group-support-kubernetes-operator).
* You can configure backups to be taken directly from a standby Kubernetes cluster in a high availability (HA) setup to offload backup operations from your primary instance. See "Backup and restore in Kubernetes" for AlloyDB Omni [15.12.0](https://cloud.google.com/alloydb/omni/15.12.0/docs/backup-kubernetes) and [16.8.0](https://cloud.google.com/alloydb/omni/16.8.0/docs/backup-kubernetes) for details.
* The operator fully automatically replicates replication slots for cross-data-center replication to work with primary database clusters that have high availability (HA) enabled. You still need to make sure you have reliable and low latency network connectivity between the primary and secondary data centers, which is crucial for cross-data-center replication to function effectively. For more information, see "Work with cross-data-center replication" for AlloyDB Omni [15.12.0](https://cloud.google.com/alloydb/omni/15.12.0/docs/cross-data-center-replication/work-with-cross-data-center-replication) and [16.8.0](https://cloud.google.com/alloydb/omni/16.8.0/docs/cross-data-center-replication/work-with-cross-data-center-replication).
* AlloyDB Omni Kubernetes images are now built on Red Hat's Universal Base Image (UBI) 9. For more information, see "Install AlloyDB Omni on Kubernetes" for AlloyDB Omni [15.12.0](https://cloud.google.com/alloydb/omni/15.12.0/docs/deploy-kubernetes#base-image) and [16.8.0](https://cloud.google.com/alloydb/omni/16.8.0/docs/deploy-kubernetes#base-image).
* AlloyDB AI requires AlloyDB Omni version 15.5.5 or later.

### Issue

When upgrading your AlloyDB Omni database clusters, be aware of specific upgrade paths and prerequisites depending on your current `controlPlaneAgentsVersion` and environment:

* If your database cluster's `controlPlaneAgentsVersion` is `1.0.0`, you must first upgrade to `1.1.1` before you upgrade to `1.5.0` or higher. You can directly upgrade database clusters with `controlPlaneAgentsVersion` `1.1.0` or later to `1.5.0`.
* If you use an OpenShift database cluster that runs `controlPlaneAgentsVersion` `1.4.1` or earlier, you must run prerequisite steps before updating to `1.5.0`. For more information, see "Update OpenShift database clusters from version `1.4.1` or earlier" for AlloyDB Omni [15.12.0](https://cloud.google.com/alloydb/omni/15.12.0/docs/upgrade-kubernetes-operator-version#update-openshift) and [16.8.0](https://cloud.google.com/alloydb/omni/16.8.0/docs/upgrade-kubernetes-operator-version#update-openshift).

---
## 2025-07-14

### Feature

You can now create an AlloyDB instance with a specific IP address range using the Google Cloud CLI, Terraform, or REST API. You can also override IP address range allocations configured during cluster creation. For more information, see [Create an instance with a specific IP address range](https://cloud.google.com/alloydb/docs/cluster-create#ip-instance). This feature is generally available [GA](https://cloud.google.com/products#product-launch-stages).

---
## 2025-06-17

### Feature

You can use the columnar engine to improve the performance of vector similarity
searches, specifically K-Nearest Neighbor (KNN) searches, when combined with
highly-selective predicate filtering. For more information, see
[Accelerate your filtered vector search](https://cloud.google.com/alloydb/docs/ai/perform-vector-search#accelerate-filtered-vector-search). This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-06-02

### Feature

You can let [AlloyDB automatically create Private Service Connect endpoints](https://cloud.google.com/alloydb/docs/configure-private-service-connect#create_the_endpoint_automatically)
for authorized projects when you create Private Service Connect-enabled
instances, based on your defined service connection policy. This feature is generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

### Feature

You can create AlloyDB clusters with [Private Services Connect](https://cloud.google.com/alloydb/docs/configure-private-service-connect#create_the_endpoint_automatically) through the Google Cloud console.

---
## 2025-05-29

### Feature

You can now
[start, stop, and restart your primary and read pool AlloyDB instances](https://cloud.google.com/alloydb/docs/instance-start-stop-restart)
using the Google Cloud console and the Google Cloud CLI. This feature is
generally available
([GA](https://cloud.google.com/products#product-launch-stages)).

---
## 2025-05-27

### Feature

The [AlloyDB Omni Kubernetes](/alloydb/omni/current/docs/deploy-kubernetes) operator version 1.4.1 is generally available (GA) and includes the following bug fixes:

* Fix for overriding replication related parameters. This fix lets you override the `wal_keep_size` value. For more information, see [Work with cross-data-center replication](/alloydb/omni/current/docs/cross-data-center-replication/work-with-cross-data-center-replication). This fix requires database version 15.7.1 or later.
* 63-character DBCluster names are supported, which lets you define clearer and more descriptive cluster names.
* Various bug fixes are implemented to enhance stability and the user experience.

---
