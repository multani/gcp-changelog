# BigQuery

## 2026-12-14

### Feature

The BigQuery
[**Pipelines & Connections** page](https://docs.cloud.google.com/bigquery/docs/pipeline-connection-page)
is generally available
([GA](https://cloud.google.com/products#product-launch-stages)).
This unified page permanently replaces the separate **Data transfers**,
**Scheduling**, and **Scheduled queries** pages in the navigation menu to
provide a centralized location for managing and monitoring your data
integration assets.

### Feature

You can now [create pipeline property graphs](https://docs.cloud.google.com/bigquery/docs/pipeline-property-graphs)
to model relational tables and views as graph nodes and edges.
This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

[Custom constraints](https://docs.cloud.google.com/bigquery/docs/custom-constraints) for BigQuery
routines, models, row access policies, and data policies are
[generally available](https://cloud.google.com/products#product-launch-stages).
Data policy custom constraints are supported only in the v1 API.

---
## 2026-12-10

### Feature

Apache Iceberg V3 tables managed by the Lakehouse runtime catalog support the
built-in `GEOGRAPHY` data type
([Preview](https://cloud.google.com/products#product-launch-stages)).

You can create, insert, query, update, delete, and evolve schemas for Iceberg V3
tables with `GEOGRAPHY` columns with full read and write interoperability across
BigQuery and open source engines like Apache Spark. For more
information, see
[Use the geography data type in Iceberg V3 tables](https://docs.cloud.google.com/lakehouse/docs/use-iceberg-v3-geography-datatype).

### Feature

BigQuery supports reading and writing `GEOGRAPHY` data in
Apache Iceberg V3 tables managed by the Lakehouse runtime catalog
([Preview](https://cloud.google.com/products#product-launch-stages)). You can
use GoogleSQL geography functions, such as `ST_GEOGFROMTEXT`, `ST_DISTANCE`,
and `ST_DWITHIN`, directly on `GEOGRAPHY` columns in these tables. For more
information, see
[Use the geography data type in Iceberg V3 tables](https://docs.cloud.google.com/lakehouse/docs/use-iceberg-v3-geography-datatype).

---
## 2026-12-09

### Feature

You can now use
[stream-to-table joins in continuous queries](https://docs.cloud.google.com/bigquery/docs/continuous-query-stream-to-table-joins)
to analyze data from live event streams against slowly changing dimension tables
without building lookup caches or restarting queries when data changes.

Additionally, you can now use the `UNION ALL` statement in a single continuous
query to combine multiple
[`TUMBLE` aggregation outputs](https://docs.cloud.google.com/bigquery/docs/window-aggregations), even when
the grouping keys or aggregate functions are different.

Both of these features are in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

[Format-preserving encryption (FPE) functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/fpe_functions)
are now available in BigQuery. These functions enable you to encrypt and decrypt
data while preserving its original format, which is particularly useful for
structured data such as credit card numbers, Social Security numbers (SSNs), and
customer IDs. For more information, see [FPE concepts](https://docs.cloud.google.com/bigquery/docs/fpe-concepts).

The FPE functions are
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

[Conditional reservation assignments and assignment
precedence](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#conditional-assignments)
are in [Preview](https://cloud.google.com/products#product-launch-stages). You
can route queries to dedicated or shared reservations by using Common
Expression Language (CEL) conditions on job labels or job IDs, and use numeric
precedence to control which assignment applies when multiple rules match.

### Feature

You can pass `BYTES` values to the
[`BIT_AND`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#bit_and),
[`BIT_OR`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#bit_or), and
[`BIT_XOR`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#bit_xor)
bitwise aggregate functions. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-12-07

### Security

A Path Traversal vulnerability in Git branch handling was discovered and fixed
in BigQuery Studio, Colab Enterprise, and Dataform. For more information, see
the [GCP-2026-092](https://docs.cloud.google.com/bigquery/docs/security-bulletins#gcp-2026-092) security
bulletin.

---
## 2026-12-03

### Feature

The BigQuery Migration Service interactive SQL translator provides
[query optimization suggestions](https://docs.cloud.google.com/bigquery/docs/interactive-sql-translator#optimize-translated-queries)
in the Google Cloud console to help reduce slot consumption and bytes scanned.
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-12-02

### Feature

You can view the data products that a Delta Sharing connection catalog has
published to SAP Business Data Cloud (BDC), and unpublish them, in the Google
Cloud console or with the `gcloud biglake data-product-sharing unpublish`
command. Unpublishing deletes the share in SAP BDC and revokes SAP BDC's access
to the shared Apache Iceberg tables. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

For more information, see [View and unpublish data
products](https://docs.cloud.google.com/lakehouse/docs/publish-data-to-sap-bdc#unpublish).

---
## 2026-12-01

### Feature

You can now use Google Drive objects with
[`ObjectRef` values](https://docs.cloud.google.com/bigquery/docs/work-with-objectref#create-objectref-drive)
and the
[`OBJ.LIST`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objlist),
[`OBJ.MAKE_REF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objmake_ref),
and
[`OBJ.FETCH_METADATA`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objfetch_metadata)
functions to discover and analyze unstructured data that's stored in Google Drive.
You can pass Google Drive `ObjectRef` values directly into BigQuery
[generative AI functions](https://docs.cloud.google.com/bigquery/docs/analyze-multimodal-data#generative_ai_functions)
for multimodal analysis using your Google Account user credentials.

This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages) and requires
allowlisting. To request access for your project, send an email to
[bq-objectref-feedback@google.com](mailto:bq-objectref-feedback@google.com)
with your project ID.

---
## 2026-11-25

### Feature

You can use [cross-cloud connections](https://docs.cloud.google.com/bigquery/docs/cross-cloud-connections) to
query data in AWS, Azure, and Salesforce Data 360 from all BigQuery regions with
more feature availability than standard connections that use BigQuery Omni. This
feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Deprecated

The BigQuery Storage API v1beta1 is deprecated and will be shut down on August 31, 2027.

Key milestone dates:

* **Nov 20, 2026:** Access to the BigQuery Storage API v1beta1 is restricted to projects that recorded active usage between March 1, 2026, and August 31, 2026.
* **August 31, 2027:** The BigQuery Storage API v1beta1 will be fully shut down. After this date, calls to the v1beta1 endpoint will fail with a `NOT_FOUND` error.

**What you need to do:**

To prevent service disruption, migrate your workloads from `v1beta1` to the generally available [BigQuery Storage API v1](https://docs.cloud.google.com/bigquery/docs/reference/storage/rpc/google.cloud.bigquery.storage.v1). The `v1` API is backward-compatible with `v1beta1`.

* **SDKs and connectors:** If you use connectors or client libraries, update them to the latest versions to ensure they default to the `v1` API:
  + [Simba ODBC/JDBC for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers)
  + [Google BigQuery ODBC](https://docs.cloud.google.com/bigquery/docs/odbc-for-bigquery) / [JDBC driver](https://docs.cloud.google.com/bigquery/docs/jdbc-for-bigquery)
  + [Trino BigQuery plugin](https://trino.io/docs/current/connector/bigquery.html)
  + [Apache Beam BigQuery connector](https://beam.apache.org/documentation/io/built-in/google-bigquery/)
  + [Spark BigQuery connector](https://github.com/GoogleCloudDataproc/spark-bigquery-connector)
  + [Scio BigQuery plugin](https://spotify.github.io/scio/io/BigQuery.html)
* **Custom code:** If your applications call the `v1beta1` API directly (for example, using gRPC), update your code to target the `v1` API endpoint (`google.cloud.bigquery.storage.v1`).

For more information, see the [BigQuery Storage API reference](https://docs.cloud.google.com/bigquery/docs/reference/storage).

If you are using `v1beta1` and have concerns with this deprecation schedule, please contact us via a support case.

---
## 2026-11-24

### Feature

The following table-valued functions are now
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA) in the query editor and as part of
[conversational analytics](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#bigquery-ml-support)
to help you analyze your data:

* [`ML.TREND`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-trend):
  identify the directional trajectory of your data.
* [`ML.SEASONALITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-seasonality):
  identify repeating patterns in your data.
* [`ML.DETECT_CHANGE_POINTS`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-detect-change-points):
  identify intervals where structural shifts occur in your data.
* [`ML.CORRELATION`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-correlation):
  identify the statistical correlation between a target column and one or more
  metric columns.

### Feature

The built-in text embedding model `embeddinggemma-300m` in the
[`AI.EMBED`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed)
and
[`AI.SIMILARITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-similarity)
functions is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

BigQuery Migration Service supports translating Databricks SQL and Apache
Spark SQL 3.x and 4.x into GoogleSQL and extracting schema metadata from
Databricks in
[Preview](https://cloud.google.com/products#product-launch-stages).
For more information, see
[Databricks and Apache Spark SQL translation reference](https://docs.cloud.google.com/bigquery/docs/migration/databricks-sql)
and
[Supported SQL dialects](https://docs.cloud.google.com/bigquery/docs/enable-sql-translations#supported_sql_dialects).

---
## 2026-11-23

### Feature

Version 1.1 of the [TabFM](https://docs.cloud.google.com/bigquery/docs/tabfm-model) model is now available
as the default model for the
[`AI.PREDICT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-predict)
and [`AI.EVALUATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-evaluate)
functions.

Version 1.1 expands input limits to 80,000 sampled training rows (up
from 10,000) and 128 feature columns (up from 50). This model reduces latency by
up to 50x—interactive queries return predictions in around 1 second, and you can
score millions of rows in a single BigQuery job. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

The `reservation_override_mode` and `disable_on_demand_billing`
[reservation and billing controls](https://docs.cloud.google.com/bigquery/docs/default-configuration#reservation-controls)
are
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA). You can use these regional options with the
[`ALTER PROJECT SET OPTIONS` and `ALTER ORGANIZATION SET OPTIONS` statements](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#project_set_options_list)
to control whether queries can override assigned reservations to on-demand
billing or require reservation slots.

### Feature

You can now use the built-in
[`embeddinggemma-2` model](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed#choose_a_model)
in the
[`AI.EMBED` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed).
This model supports an 8,192-token context window and is designed for embedding
long text and code at scale directly in BigQuery. The charges for this model are
based on [BigQuery compute pricing](https://docs.cloud.google.com/bigquery/pricing#compute-pricing-models)
and
[model input tokens](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed#billing_and_permissions).
This model is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-11-19

### Feature

You can now [enable agent observability with the Data Engineering Agent](https://docs.cloud.google.com/bigquery/docs/data-engineering-agent-pipelines#monitor-agent)
to monitor the agent's token consumption, request volume, and model latency in
Cloud Monitoring and inspect execution traces and tool calls in Cloud Trace.
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can now create [AI indexes](https://docs.cloud.google.com/bigquery/docs/ai-index-overview) using the
[`CREATE AI INDEX` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_ai_index)
to perform natural language searches across table columns with the
[`AI.SEARCH` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search)
without manually generating embeddings or managing models. To learn how to
create, monitor, and delete AI indexes, see
[Use AI indexes](https://docs.cloud.google.com/bigquery/docs/ai-index). This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can use the
[validation service](https://docs.cloud.google.com/bigquery/docs/migration/migration-validation) in the
BigQuery Migration Service to verify that tables migrated from your source data
warehouse match your target tables in BigQuery across schemas, aggregate
metrics, and row-level data. This feature is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Security

A path traversal vulnerability in workspace directory handling and Git
integration was discovered in Dataform, BigQuery Studio, and Colab Enterprise.
For more information, see the
[GCP-2026-084](https://docs.cloud.google.com/bigquery/docs/security-bulletins#gcp-2026-084)
security bulletin.

---
## 2026-11-18

### Feature

Lakehouse supports BigQuery [row-level security and column-level security with
dynamic data masking](https://docs.cloud.google.com/lakehouse/docs/fine-grained-access-control) on Apache
Iceberg tables in the Lakehouse runtime catalog
([GA](https://cloud.google.com/products#product-launch-stages)). You can
restrict which rows principals can see and mask sensitive column values by
managing these policies with GoogleSQL DDL statements in BigQuery. On catalogs that use
credential vending mode, the Apache Iceberg REST catalog endpoint vends storage
credentials only to principals that have unmasked access to every protected
column and, if the table has row-level access policies, unfiltered row access.

### Feature

You can manage and version control SQL scripts and notebooks with
[BigQuery Studio Git repositories](https://docs.cloud.google.com/bigquery/docs/git-repositories),
which provide a streamlined, folder-based integration with remote Git
repositories. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can query the
[`INFORMATION_SCHEMA.ROW_ACCESS_POLICIES` view](https://docs.cloud.google.com/bigquery/docs/information-schema-row-access-policies)
to retrieve metadata about active
[row-level access policies](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro) and inspect
filter predicates across a dataset or region. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-11-17

### Feature

To reduce LLM token consumption and query latency when processing large
datasets, enable [optimized mode](https://docs.cloud.google.com/bigquery/docs/optimize-ai-functions)
using the following [managed AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#managed_ai_functions):

* [`AI.IF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-if)
* [`AI.CLASSIFY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-classify)

Optimized mode supports the following:

* More types of queries are in scope for optimized mode.
* Optimized mode supports multi-label classification with `AI.CLASSIFY`.
* The **Job information** tab in the **Query results** pane shows information
  about the relative quality of the optimized query results.

This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can now use the BigQuery REST API
([`datasets.insert`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/insert),
[`datasets.patch`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/patch),
[`datasets.update`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/update), and
[`datasets.get`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/datasets/get)) to configure
and monitor [cross-region dataset replication](https://docs.cloud.google.com/bigquery/docs/data-replication)
and to attach or detach failover reservations for
[managed disaster recovery](https://docs.cloud.google.com/bigquery/docs/managed-disaster-recovery). This
feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can now use the `rerank` option in the
[`AI.SEARCH` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search)
to reorder the results of your search by how
well the text in the column to search answers the search query. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can now use the
[`AI.RANK` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-rank)
to reorder the rows of a table by how
well the text in a specified column answers a search query. This function is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-11-16

### Feature

You can create, manage, and query
[Apache Iceberg views](https://docs.cloud.google.com/lakehouse/docs/manage-views) in the Lakehouse runtime
catalog from Iceberg-compatible open source engines such as Apache Spark and
Trino through the Apache Iceberg REST catalog endpoint
([Preview](https://cloud.google.com/products#product-launch-stages)). Iceberg
views are open, non-materialized logical tables defined by SQL that you can use
to build modular SQL pipelines and expose curated projections over Apache
Iceberg tables.

---
## 2026-11-13

### Feature

BigQuery connections to [MySQL](https://docs.cloud.google.com/bigquery/docs/connect-to-mysql),
[Oracle](https://docs.cloud.google.com/bigquery/docs/connect-to-oracle), and
[PostgreSQL](https://docs.cloud.google.com/bigquery/docs/connect-to-postgresql) are now available and can be
used to run [MySQL federated queries](https://docs.cloud.google.com/bigquery/docs/mysql-federated-queries),
[Oracle federated queries](https://docs.cloud.google.com/bigquery/docs/oracle-federated-queries), and
[PostgreSQL federated queries](https://docs.cloud.google.com/bigquery/docs/postgresql-federated-queries).
These features are in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-11-12

### Feature

You can track table-level data lineage in Knowledge Catalog for BigQuery
pipelines. For more information, see
[Track data lineage](https://docs.cloud.google.com/bigquery/docs/manage-pipelines#data-lineage).
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

BigQuery [generative AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#locations)
now support the `gemini-4-hydrogen` model. This model is
[generally available](https://cloud.google.com/products#product-launch-stages).

---
## 2026-11-11

### Feature

The LangGraph and LangChain BigQuery callback handler for
[BigQuery agent analytics](https://docs.cloud.google.com/bigquery/docs/bigquery-agent-analytics)
is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA). This callback handler lets you stream agent execution events from
LangGraph or LangChain agents directly into BigQuery to analyze
and evaluate agent interactions.

### Feature

[Project caps (also known as scheduling policies)](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#scheduling-policies)
let you limit maximum slots and concurrency per project within a BigQuery
reservation. This feature is only supported in the
[BigQuery Enterprise and Enterprise Plus editions](https://docs.cloud.google.com/bigquery/docs/editions-intro)
and is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can specify an optional `principal` property on
[BigQuery reservation assignments](https://docs.cloud.google.com/bigquery/docs/reservations-assignments) to
route queries to specific reservations based on the identity of the user,
service account, or third-party identity executing the job. This feature is only
supported in the
[BigQuery Enterprise and Enterprise Plus editions](https://docs.cloud.google.com/bigquery/docs/editions-intro)
and is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can use the
[`JSON_FLATTEN` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/json_functions#json_flatten)
to extract all non-array values that are either directly in the input `JSON`
value or children of one or more consecutively nested arrays in the input
`JSON` value. This function is
[generally available](https://cloud.google.com/products#product-launch-stages).
(GA).

---
## 2026-11-10

### Feature

You can use [graph measures](https://docs.cloud.google.com/bigquery/docs/graph-measures)
to lock an aggregation to a key in order to perform
complex aggregations without overcounting.
[Measure expressions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-types#measure_type)
can include the following:

* Aggregate function calls
* Expressions within aggregate functions
* Conditional logic within aggregate functions
* Conditional distinct counting
* Scalar operations and expressions outside of aggregate functions
* Combinations of measures wrapped in the `AGG` function

To query measures, you transform
your graph into a flattened table by using the
[`GRAPH_EXPAND` TVF](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-sql-queries#graph_expand),
and then query measures in that table with the
[`AGG` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#agg).
The `GRAPH_EXPAND` function now supports multiple fact tables. To view the
output schema of the `GRAPH_EXPAND` function, use the
[`BQ.SHOW_GRAPH_EXPAND_SCHEMA` system procedure](https://docs.cloud.google.com/bigquery/docs/reference/system-procedures#bqshow_graph_expand_schema).

You can define
[extensions](https://docs.cloud.google.com/bigquery/docs/graph-schema-overview#specify_options)
in the `OPTIONS` clause of the labels and properties in your graphs, which are
string pairs that represent custom metadata for natural language querying.

Measures and graphs are supported in Data Studio through the
[BigQuery connector](https://docs.cloud.google.com/data-studio/connect-to-google-bigquery).
Measures and graphs are also automatically cataloged in Knowledge Catalog, which
makes them searchable by natural language or domain synonyms.

These features are
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

BigQuery [generative AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#locations)
now support the `gemini-4-carbon` model. This model is
[generally available](https://cloud.google.com/products#product-launch-stages).

---
## 2026-11-09

### Feature

To support your FinOps practices, you can now opt in to
[compute cost attribution](https://docs.cloud.google.com/bigquery/docs/reservations-monitoring#reservation_cost_attribution)
in BigQuery editions. This feature attributes billed compute charges directly to
the query projects that use your administration project's reservation capacity.
Allocating costs based on actual commitment and autoscaling slot usage lets you
accurately track project-level costs and manage internal chargebacks. This
feature is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

Query performance troubleshooting and job and system performance comparison in
the BigQuery jobs explorer are [generally available](https://cloud.google.com/products#product-launch-stages)
(GA). For more information, see [Troubleshoot job performance](https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer#get-job-details)
and [Diagnose performance regressions by comparing jobs and systems](https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer#compare-jobs).

### Feature

When you [create](https://docs.cloud.google.com/bigquery/docs/create-pipelines) or
[schedule](https://docs.cloud.google.com/bigquery/docs/schedule-pipelines)
a pipeline, you can specify the maximum number of
concurrently executed pipeline tasks. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can use
[compression functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/compression-functions)
in GoogleSQL to compress or decompress
bytes or string values by using the Zstandard (Zstd) lossless data compression
algorithm. The following functions are supported:

* [`ZSTD_COMPRESS`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/compression-functions#zstd_compress)
* [`ZSTD_DECOMPRESS_TO_BYTES`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/compression-functions#zstd_decompress_to_bytes)
* [`ZSTD_DECOMPRESS_TO_STRING`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/compression-functions#zstd_decompress_to_string)

These functions are in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-11-05

### Change

The BigQuery **Metadata curation** console page has been removed. You can now
use Knowledge Catalog to schedule [Cloud Storage discovery scans](https://docs.cloud.google.com/knowledge-catalog/docs/cloud-storage-discovery),
manage [data profiling](https://docs.cloud.google.com/knowledge-catalog/docs/data-profiling-overview)
and [data quality](https://docs.cloud.google.com/knowledge-catalog/docs/use-auto-data-quality#console),
and perform related data governance tasks.

### Feature

[Conversational analytics in BigQuery](https://docs.cloud.google.com/bigquery/docs/conversational-analytics)
is now available in the `asia-northeast1` (Tokyo) location. For more
information, see [Locations](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#locations).

---
## 2026-11-03

### Feature

You can now use persistent and temporary
[SQL user-defined functions (UDFs)](https://docs.cloud.google.com/bigquery/docs/user-defined-functions#continuous-queries)
in [BigQuery continuous queries](https://docs.cloud.google.com/bigquery/docs/continuous-queries#use-sql-udfs)
to encapsulate and reuse custom real-time transformation logic. Only SQL UDFs
are supported in continuous queries.

### Change

In [BigQuery Studio](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui#studio-overview),
the left pane has been updated with new tab names. The **Classic Explorer** tab
has been renamed to the **Data** tab, and the **Repository** tab has been
renamed to the **Source control** tab. The **Data** tab now includes the
**Add data** button and focuses on data hierarchies. These changes are
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-11-02

### Feature

*Lakehouse* [caching](https://docs.cloud.google.com/lakehouse/docs/about-cross-cloud-data-access#intelligent-caching)
for cross-cloud data access is
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA). Cross-cloud caching is disabled by default. You can opt in to caching on
a Lakehouse federated catalog or a BigQuery cross-cloud connection to
cache remote files in your Google Cloud region. This helps reduce
cross-cloud egress costs and accelerate subsequent queries.

For more information, see [About cross-cloud data
access](https://docs.cloud.google.com/lakehouse/docs/about-cross-cloud-data-access#intelligent-caching) and
[Query remote data](https://docs.cloud.google.com/lakehouse/docs/query-remote-data).

### Feature

You can now
[monitor](https://docs.cloud.google.com/bigquery/docs/create-data-agents#monitor_agents_and_conversations)
the performance, adoption, latency, and costs of your data agents and their
conversations by using Google Cloud Observability in BigQuery. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can use the
[`AI.PARSE_DOCUMENT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-parse-document)
to extract layout elements such as titles, headings, paragraphs, lists, tables,
and images by using the Document AI layout parser to convert unstructured
documents into structured `JSON` data.

This function is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

The [`SECURE_CONTEXT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/security_functions#secure_context)
is now available in [Preview](https://cloud.google.com/products#product-launch-stages).
`SECURE_CONTEXT` returns the value of a request-scoped secure context parameter
provided at query runtime, allowing logical views to dynamically filter and
evaluate data based on context variables such as user attributes, department
IDs, or tenant identifiers.

### Feature

The Data Engineering Agent now
supports [BigQuery AI, ML, and object functions and
statements in generated Dataform SQLX
pipelines and agent instruction files](https://docs.cloud.google.com/bigquery/docs/data-engineering-agent-pipelines#bigquery-ai-ml-support).

This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-10-30

### Feature

You can now retrieve query results
[directly in the Apache Arrow format](https://docs.cloud.google.com/bigquery/docs/running-queries#arrow-format)
for faster retrieval speed and improved serialization efficiency. This feature
is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-10-27

### Feature

The [Data Engineering Agent now integrates with Google
Drive](https://docs.cloud.google.com/gemini/data-agents/data-engineering-agent/agent-overview#google-drive-integration),
letting you provide Google Sheets files, CSV, or JSONL files as input for
your data engineering pipelines.

This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

You can now use [conversational analytics in Connected Sheets](https://docs.cloud.google.com/bigquery/docs/connected-sheets#use-ca-in-connected-sheets)
to ask questions and analyze your BigQuery data using natural
language. The Gemini side panel can help you translate your questions into
optimized SQL queries and execute them, summarize key trends, and
insert live, refreshable database objects directly into your workbook.

This feature is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

The
[`AI.COUNT_TOKENS` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-count-tokens),
which estimates the token count of a text string, is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-10-26

### Feature

Conversation logging for [Conversational analytics in
BigQuery](https://docs.cloud.google.com/bigquery/docs/conversational-analytics) is now
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA). You can log data agent conversations to a BigQuery table in
the agent's project. For more information, see [Conversation logging
overview](https://docs.cloud.google.com/bigquery/docs/conversation-logging-overview) and [Configure
settings](https://docs.cloud.google.com/bigquery/docs/create-data-agents#configure_settings).

### Feature

Python user-defined functions now support
[volume mounts](https://docs.cloud.google.com/bigquery/docs/user-defined-functions-python#volume-mounts),
which let you access dependency files from Cloud Storage directly from your
Python UDF code. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

The
[`REGEXP_EXTRACT_GROUPS` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/string_functions#regexp_extract_groups)
produces substrings that match multiple capturing groups in a regular
expression.

This function is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-10-22

### Feature

The [`AI.TRANSLATE` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-translate)
lets you translate text strings between languages. `AI.TRANSLATE` supports
standard Neural Machine Translation (NMT) workloads and Translation LLM (TLLM)
capabilities.

This function is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-10-21

### Feature

The
[`AI.CHUNK_DOCUMENT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-chunk-document)
is a table-valued function that splits
unstructured documents into semantically coherent text chunks
optimized for vector embeddings and Retrieval-Augmented Generation (RAG)
workflows.

This function is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-10-16

### Feature

[Conversational analytics in BigQuery](https://docs.cloud.google.com/bigquery/docs/conversational-analytics)
is now available in the following locations:

* `northamerica-northeast1` (Montréal)
* `northamerica-northeast2` (Toronto)

For more information, see
[Locations](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#locations).

---
## 2026-10-15

### Feature

You can [copy tables across
regions](https://docs.cloud.google.com/bigquery/docs/managing-tables#copy_tables_across_regions). This
feature is now [generally
available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Feature

You can now use [reusable column aliases](https://docs.cloud.google.com/bigquery/docs/column-aliases) in
GoogleSQL. This feature lets you define an alias for an expression in
the `SELECT` clause of a SQL query and immediately reference that alias within
the same `SELECT` list or in the `WHERE` clause of the same query block.

Reusable column aliases also streamline the migration of workloads from other
data warehouses such as Snowflake and Teradata, by supporting
their syntax.

This feature is [generally available](https://cloud.google.com/products#product-launch-stages),
and is opt-in only. To use reusable column aliases, you must first [enable the
feature](https://docs.cloud.google.com/bigquery/docs/column-aliases#enabling_column_aliases).

### Feature

You can [export a conversational analytics agent's answer](https://docs.cloud.google.com/bigquery/docs/create-conversations/#export-answer),
including text, visualizations, tables, and citations, to a PDF or CSV file.
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-10-14

### Feature

The Apache Hive catalog endpoint in the Lakehouse runtime catalog is now
[generally available](https://cloud.google.com/products#product-launch-stages) (GA).
This integration lets you use the metastore as a serverless, central metadata
layer, enabling seamless data sharing and unified querying across Apache Spark,
Apache Hive, and BigQuery.

For more information, see [About the Hive catalog
endpoint](https://docs.cloud.google.com/lakehouse/docs/about-spark-hive-metastore) and [Set up Spark and Hive
with the Lakehouse runtime
catalog](https://docs.cloud.google.com/lakehouse/docs/use-spark-hive-metastore).

### Feature

Metadata migration from Dataproc Metastore to Lakehouse is now [generally
available](https://cloud.google.com/products#product-launch-stages) (GA). You
can perform a one-time backfill migration or dry run to migrate metadata from a
Dataproc Metastore service to an Apache Iceberg REST catalog endpoint or a Hive
catalog endpoint using the Google Cloud console, the gcloud CLI, or the REST
API.

For more information, see [Migrate metadata from Dataproc Metastore to
Lakehouse](https://docs.cloud.google.com/lakehouse/docs/migrate-dataproc-metastore).

### Feature

Conversational analytics now lets you
[create a conversation](https://docs.cloud.google.com/bigquery/docs/create-conversations#converse_with_a_data_source_using_the_agents_page)
with all of the data sources in multiple projects, or create a conversation
with a [dataset](https://docs.cloud.google.com/bigquery/docs/create-conversations#datasets). These features
are
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can publish a [BigQuery Conversational Analytics agent in Gemini
Enterprise](https://docs.cloud.google.com/bigquery/docs/create-data-agents#publish-agent-gemini-enterprise).
This feature is now [generally
available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Feature

The
[`AI.AGG` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-agg)
now supports the `output_schema` argument, which lets you specify the schema
of the function output as a comma-separated list of fields. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-10-13

### Feature

The
[`AI.AGG` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-agg)
is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA). You can use this function to semantically aggregate unstructured input
data based on natural language instructions.

### Feature

BigQuery [generative AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#locations)
now support the `gemini-4-argon` model. This model is
[generally available](https://cloud.google.com/products#product-launch-stages).

---
## 2026-10-12

### Feature

Incremental data transfers for the BigQuery Data Transfer Service for
[PostgreSQL](https://docs.cloud.google.com/bigquery/docs/postgresql-transfer-intro#full-incremental-transfers)
and
[ServiceNow](https://docs.cloud.google.com/bigquery/docs/servicenow-transfer#full_or_incremental_transfers)
are now
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-10-09

### Feature

The [BigQuery Data Engineering Agent](https://docs.cloud.google.com/gemini/data-agents/data-engineering-agent/agent-overview)
is now available in the `asia-northeast1` (Tokyo) regional endpoint and supports
the gemini-3.5-flash model. For more information, see
[Where Gemini in BigQuery processes your data](https://docs.cloud.google.com/bigquery/docs/gemini-locations#bigquery-data-engineering-agent).

This feature is
[Generally Available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-10-08

### Feature

The following table types now support
[flexible column names](https://docs.cloud.google.com/bigquery/docs/schemas#flexible-column-names) by default:

* [Iceberg external tables](https://docs.cloud.google.com/bigquery/docs/iceberg-external-tables)
  and [Iceberg managed tables](https://docs.cloud.google.com/bigquery/docs/iceberg-tables) in
  BigQuery
* [Apache Iceberg tables managed by the Lakehouse runtime catalog](https://docs.cloud.google.com/lakehouse/docs/manage-tables)

This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

You can use Gemini assistance in the BigQuery Studio SQL editor through an
inline action button when you select text. For more information, see
[Write SQL with Gemini assistance](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini).

This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2026-10-07

### Feature

BigQuery offers [`TimesFM 3.0`](https://research.google/blog/timesfm-3-a-zero-shot-foundation-model-for-multivariate-forecasting/),
a built-in time series forecasting model that implements Google Research's open
source TimesFM model. You can use `TimesFM 3.0` with the following functions:

* Use
  [`AI.FORECAST`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-forecast)
  to perform time series forecasting. In addition to univariate forecasting,
  you can now perform multivariate forecasting that predicts values for
  multiple time series based on historical values and additional covariates.
* Use
  [`AI.EVALUATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-evaluate)
  to perform univariate time series evaluation.
* Use
  [`AI.DETECT_ANOMALIES`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-detect-anomalies)
  to perform univariate time series anomaly detection.

[Conversational analytics in BigQuery](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#bigquery-ml-support)
also supports using `TimesFM 3.0` with these functions.

To try using the `TimesFM 3.0` model for multivariate forecasting with the
`AI.FORECAST` function, see
[Forecast a single time series with a TimesFM multivariate model](https://docs.cloud.google.com/bigquery/docs/timesfm-multivariate-single-time-series-forecasting-tutorial)
and
[Forecast multiple time series with a TimesFM multivariate model](https://docs.cloud.google.com/bigquery/docs/timesfm-multivariate-multi-time-series-forecasting-tutorial).

The `TimesFM 3.0` model is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-10-06

### Feature

[Conversational analytics in BigQuery](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#bigquery-ml-support)
now supports the
[`AI.CAUSAL_EFFECT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-causal-effect)
to quantify the impact of specific interventions on time series data.
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-10-05

### Feature

[Iceberg external tables](https://docs.cloud.google.com/bigquery/docs/iceberg-external-tables) and
[Iceberg managed tables](https://docs.cloud.google.com/bigquery/docs/iceberg-tables) now support
[flexible column names](https://docs.cloud.google.com/bigquery/docs/schemas#flexible-column-names) by default. This
feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

The `gemini-embedding-2` model works well for embedding long strings, including
multilingual and unstructured data. It supports a mix of text, images, audio,
video, and PDF files. You can use this model in the
[`AI.EMBED`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed),
[`AI.SIMILARITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-similarity),
and
[`AI.GENERATE_EMBEDDING`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding)
functions. This model is
[generally available](https://cloud.google.com/products#product-launch-stages).

---
## 2026-10-02

### Feature

The [Rust SDK for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/libraries) is now
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

The [Data Engineering
Agent](https://docs.cloud.google.com/gemini/data-agents/data-engineering-agent/agent-overview) now supports
the `gemini-3.7-flash` model for the `us`, `eu`, and `global` multi-regional
endpoints.

---
## 2026-10-01

### Change

An updated version of the
[Simba JDBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_jdbc_driver)
is now available.

### Feature

[Chatting with graphs](https://docs.cloud.google.com/bigquery/docs/graph-chat) in
[conversational analytics](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#graphs)
is now
[generally available](https://cloud.google.com/products#product-launch-stages).
You can use a combination of multiple graphs, tables, views, and UDFs as data
sources.

### Feature

BigQuery pipelines provides support for automated metadata enrichment
and Knowledge Catalog data quality scorecard integration. In addition, the
Data Engineering Agent can proactively generate semantic metadata for your
pipeline assets. For more information, see
[Metadata enrichment and data quality scorecard integration](https://docs.cloud.google.com/bigquery/docs/manage-pipelines#metadata-scorecard).
These features are
[generally available](https://cloud.google.com/products#product-launch-stages).

---
## 2026-09-30

### Feature

The BigQuery [Security center](https://docs.cloud.google.com/bigquery/docs/security-center-overview) is now
available in the Google Cloud console. You can use the Security center to
analyze your data security profile, create and manage row- and column-level
security policies, and configure and manage data governance and policy tags.
This feature is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

BigQuery jobs explorer layout and filtering improvements, including status
counts in the filter bar, [resource grouping](https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer#group-jobs), and [timeline metric charts](https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer#view-metric-chart),
are [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

You can now use the [`OBJ.LIST` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objlist)
to perform spontaneous discovery and analysis of unstructured data. The
`OBJ.LIST` function returns a table of metadata and `ObjectRef` values for
files stored in Cloud Storage, and does not require you to create a persistent
object table.

This feature is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can now view the
[`UPDATE`, `DELETE`, `MERGE`](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation#dml_steps),
and
[`EXPORT`](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation#export_step)
execution steps in your query plans.

---
## 2026-09-29

### Feature

The
[`AI.KEY_DRIVERS` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-key-drivers)
is now
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA). You can use the `AI.KEY_DRIVERS` function to identify segments of data
that cause statistically significant changes to a summable metric.

### Feature

You can query the [`INFORMATION_SCHEMA.FAILOVER_HISTORY`
view](https://docs.cloud.google.com/bigquery/docs/information-schema-failover-history) to retrieve a near
real-time list of failover events for reservations within an administration
project that use [managed disaster
recovery](https://docs.cloud.google.com/bigquery/docs/managed-disaster-recovery).

This feature is now in
([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-09-28

### Feature

The [BigQuery Data Transfer Service MCP server](https://docs.cloud.google.com/bigquery/docs/reference/datatransfer/mcp)
is now [Generally Available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can now write the output rows produced by
[BigQuery continuous queries](https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction)
directly into [Apache Iceberg managed
tables](https://docs.cloud.google.com/bigquery/docs/biglake-iceberg-tables-in-bigquery). This lets you
continuously process streaming data from BigQuery and write it into your
open-format lakehouse by using an
[`INSERT` DML statement](https://docs.cloud.google.com/bigquery/docs/continuous-queries#write-bigquery).

---
## 2026-09-24

### Feature

In the BigQuery Studio query editor, the **Query results** table now keeps
the row numbers visible on the left as you scroll horizontally. This helps you
maintain context and track data across wide tables.
This feature is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-09-22

### Feature

You can now [publish a BigQuery data agent in
Gemini Enterprise](https://docs.cloud.google.com/bigquery/docs/create-data-agents#publish-agent-gemini-enterprise)
by registering the agent with Agent Registry and importing it using
default Google-managed credentials. When
BigQuery and Gemini Enterprise are in the same
Google Cloud project and configured with a matching
[Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview)
region, you don't need to manually copy the Agent-to-Agent (A2A) JSON card or
configure OAuth client credentials.

These features are in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-09-21

### Feature

The **Query results** pane in the BigQuery Studio query editor lets you
[view a short history of recent runs for a query](https://docs.cloud.google.com/bigquery/docs/managing-jobs#view-job),
including [multi-statement queries](https://docs.cloud.google.com/bigquery/docs/multi-statement-queries#view_multi_statement_query_results),
without having to navigate to the **Job history** tab.
This feature is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

BigQuery [generative AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#locations)
now support the `gemini-3.8-flash` Gemini model.

---
## 2026-09-17

### Feature

You can [add unit tests](https://docs.cloud.google.com/dataform/docs/test-data#unit-tests) to pipelines
to validate your SQL transformation logic against mock datasets. Unit tests for
pipelines are [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2026-09-16

### Feature

You can use the [migration lineage service](https://docs.cloud.google.com/bigquery/docs/migration/migration-lineage) to
visualize the data flow and connections in your source database and
help you plan a BigQuery data warehouse migration. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-09-14

### Change

An updated version of the
[Simba ODBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_odbc_driver)
is now available.

### Feature

Metadata for [BigQuery Graph](https://docs.cloud.google.com/bigquery/docs/graph-overview) is
automatically ingested and searchable in
[Knowledge Catalog](https://docs.cloud.google.com/bigquery/docs/use-knowledge-catalog). This feature is
available in [preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now include a `WHERE` clause inside of an
[aggregate function call](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate-function-calls)
to filter your aggregate function input using a boolean expression.
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-09-10

### Feature

Conversational analytics in BigQuery now supports the [`ML.CORRELATION`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-correlation)
function to calculate statistical correlations between a target column and one
or more metric columns in a table. This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now use the [`ML.METRICS` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-metrics)
to compute evaluation metrics for machine learning
classification or regression tasks on any table or query that contains actual
and predicted values. This function lets you evaluate predictions without
needing to create or reference a stored model. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can use the [`AI.CAUSAL_EFFECT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-causal-effect)
function to quantify the impact of specific interventions on time series data.
This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

[The Data Engineering Agent now integrates with BigQuery Graph](https://docs.cloud.google.com/gemini/data-agents/data-engineering-agent/agent-overview#schema-mapping-with-graph)
to provide additional context between your data source and destination schema,
and improves schema mapping accuracy for your data engineering pipelines.

This feature is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-09-09

### Feature

BigQuery [generative AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#locations)
now support the following Gemini models:

* `gemini-3.5-flash-lite`
* `gemini-3.6-flash`
* `gemini-3.7-flash`

---
## 2026-09-08

### Feature

Conversational analytics now supports predictive modeling questions using the
[`AI.PREDICT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-predict).
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-09-03

### Feature

Conversational analytics now supports questions about
[market basket analysis](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#analytic_task_support).
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-09-02

### Change

An updated version of the
[Simba JDBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_jdbc_driver)
is now available.

---
## 2026-09-01

### Feature

The [Rust SDK for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/libraries) is now in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-08-31

### Feature

You can now [create, store](https://docs.cloud.google.com/bigquery/docs/create-pipelines), and
[manage pipelines](https://docs.cloud.google.com/bigquery/docs/manage-pipelines) in Git folders.
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

BigQuery now supports [TabFM](https://research.google/blog/introducing-tabfm-a-zero-shot-foundation-model-for-tabular-data/),
Google's pre-trained foundation model for tabular data. TabFM enables zero-shot
regression and classification through in-context learning. It delivers
high-accuracy predictions on structured data without requiring model training
or hyperparameter tuning.
You can use TabFM directly through the
[`AI.PREDICT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-predict)
and evaluate model performance by using the
[`AI.EVALUATE` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-evaluate).
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Fixed

Support for [configuring daily token quotas](https://docs.cloud.google.com/bigquery/docs/control-genai-costs)
for BigQuery generative AI functions has been restored.

### Feature

Using [folders](https://docs.cloud.google.com/bigquery/docs/code-asset-folders) to
[create, store, and manage pipelines](https://docs.cloud.google.com/bigquery/docs/create-pipelines) is
[generally available](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now create an
[identity column](https://docs.cloud.google.com/bigquery/docs/identity-columns), sometimes
referred to as an auto-incrementing column, on a table. You can use identity
columns to create and
maintain primary keys on your tables. When you insert a row into a table
that has an identity column, BigQuery generates a unique integer
value for that column. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

[BigQuery Graph](https://docs.cloud.google.com/bigquery/docs/graph-overview)
is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

BigQuery Graph now includes support for the `CALL`
[graph query statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-query-statements),
and the following path inspection
[GQL functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-gql-functions):

* `IS_ACYCLIC`
* `IS_SIMPLE`
* `IS_TRAIL`.

---
## 2026-08-27

### Feature

The [Data Engineering Agent](https://docs.cloud.google.com/bigquery/docs/data-engineering-agent-pipelines)
is now [HIPAA compliant](https://docs.cloud.google.com/bigquery/docs/gemini-security-privacy-compliance).
For more information, see [HIPAA compliance on Google Cloud](https://cloud.google.com/security/compliance/hipaa).

### Announcement

Core graph processing for [BigQuery Graph](https://docs.cloud.google.com/bigquery/docs/graph-overview)
requires an Enterprise or Enterprise Plus edition reservation. Existing
allowlisted users can continue to use Standard edition or on-demand billing
until April 26, 2027, after which these billing models will no longer be
supported for core graph processing.

[Graph measures](https://docs.cloud.google.com/bigquery/docs/graph-measures) will remain available in the
Enterprise and Enterprise Plus editions and for queries run using on-demand
pricing. Measures are not available in Standard edition.

### Feature

You can now train models using XGBoost version 2.1 by using the
`XGBOOST_VERSION` option. BigQuery uses the XGBoost 3.1.0 library to load and
make predictions on XGBoost models. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages).

---
## 2026-08-26

### Security

An Improper Input Validation vulnerability was discovered in the JDBC driver
in BigQuery Data Transfer Service versions prior to May 1, 2026.
An authenticated attacker could use crafted JDBC connection string parameters
to achieve remote code execution in the connector container and escalate
privileges in the tenant project.
For more information, see the
[GCP-2026-056](https://docs.cloud.google.com/bigquery/docs/security-bulletins#gcp-2026-056) security bulletin.

### Feature

You can now
[view real-time logs](https://docs.cloud.google.com/bigquery/docs/user-defined-functions-python#use_logging)
for your Python UDFs in Cloud Logging. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages).

---
## 2026-08-25

### Feature

BigQuery [data governance tags](https://docs.cloud.google.com/bigquery/docs/tags#data-governance-tags) are
supported in Terraform. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-08-24

### Feature

You can now
[monitor](https://docs.cloud.google.com/bigquery/docs/create-data-agents#monitor_agents_and_conversations)
the performance, adoption, latency, and costs of your data agents and their
conversations by using Google Cloud Observability in BigQuery.
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-08-20

### Feature

BigQuery supports the following table-valued functions in the query editor and
as part of
[conversational analytics](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#bigquery-ml-support)
to help you analyze your time series data:

* [`ML.TREND`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-trend):
  identify the directional trajectory of your data.
* [`ML.SEASONALITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-seasonality):
  identify repeating patterns in your data.
* [`ML.DETECT_CHANGE_POINTS`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-detect-change-points):
  identify intervals where structural shifts occur in your data.

These functions are in
[preview](https://cloud.google.com/products#product-launch-stages).

### Deprecated

Starting April 26, 2027, core graph processing for [BigQuery
Graph](https://docs.cloud.google.com/bigquery/docs/graph-overview) will be restricted to the [BigQuery
Enterprise and Enterprise Plus editions](https://docs.cloud.google.com/bigquery/docs/editions-intro).
Consequently, we are deprecating support for Standard edition and on-demand
billing for core graph processing.

[Graph measures](https://docs.cloud.google.com/bigquery/docs/graph-measures) will remain available in the
Enterprise and Enterprise Plus editions and for queries run using on-demand
pricing. Measures are not available in Standard edition.

For additional details and enforcement dates regarding Standard edition and
on-demand billing support, see the [August 27, 2026](#August_27_2026)
release note.

### Feature

The [`run_bq_command` tool](https://docs.cloud.google.com/sdk/use-gcloud-mcp#available-tools)
exposes the `bq` command-line tool within the
Cloud CLI remote MCP server. AI agents can now execute advanced BigQuery
operations, such as job scheduling, job management, and reservation management,
through a managed MCP endpoint.
For more information, see
[Use the Cloud CLI remote MCP server](https://docs.cloud.google.com/sdk/use-gcloud-mcp). This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-08-18

### Feature

The default per-project limit of user-specific
[reservation assignments](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#assignment-logic-and-criteria)
has been increased from 10 to 100.

---
## 2026-08-13

### Feature

BigQuery pipelines now support automated metadata enrichment, allowing you to
define semantic metadata directly in SQLX configurations for synchronization
with Knowledge Catalog. In addition, the Data Engineering Agent proactively
generates this metadata based on your intent or context. For more information,
see
[Metadata enrichment and data quality scorecard integration](https://docs.cloud.google.com/bigquery/docs/manage-pipelines#metadata-scorecard).
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-08-12

### Announcement

Table Explorer behavior has moved to the **Reference** panel. Table Explorer
has been deprecated. For more information, see "Use the Reference panel" in
[Run a query](https://docs.cloud.google.com/bigquery/docs/running-queries#use-reference-panel).

---
## 2026-08-11

### Feature

[Query templates](https://docs.cloud.google.com/bigquery/docs/query-templates)
for data clean rooms are
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA). Query templates allow data clean room owners and publishers to share
predefined queries without exposing the underlying tables and views.

Additionally,
[table parameters](https://docs.cloud.google.com/bigquery/docs/table-functions#table_parameters)
in table-valued functions (TVFs) are
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA). You can use the `ANY TABLE` type as a table parameter to create
generic functions that accept tables of any structure.

---
## 2026-08-10

### Feature

BigQuery now supports the `gemini-3.1-flash-lite` and `gemini-3.5-flash` GA
models, which are available for the `us`, `eu`, and `global` multi-regional
endpoints. You can use these models in all generative AI functions.
For information about how to specify a multi-regional endpoint and
how endpoints are selected, read about
[locations](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#locations)
in the generative AI overview.

---
## 2026-08-03

### Feature

You can now use
[cross-cloud connections](https://docs.cloud.google.com/bigquery/docs/cross-cloud-connections) to query data
in AWS, Azure, and Salesforce Data 360 from all BigQuery regions. These
connections let you use more BigQuery features and are more cost efficient than
standard connections that use BigQuery Omni. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

The JDBC driver for BigQuery now supports
[OpenTelemetry](https://docs.cloud.google.com/bigquery/docs/jdbc-for-bigquery#opentelemetry) for tracing and
logging, which helps you monitor the performance of your database interactions
and troubleshoot issues.
[Automatic exports to Google Cloud Observability](https://docs.cloud.google.com/bigquery/docs/jdbc-for-bigquery#zero-config-gcp-telemetry)
are also available. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Announcement

Support for hybrid search (using the `VECTOR_SEARCH` function to combine a
semantic search with a lexical (keyword) search) has been restored. Using
`HYBRID` mode in the `AI.SEARCH` function has also been restored.

---
## 2026-07-30

### Feature

You can add tables, views, data sources, and data quality tests as tasks to
BigQuery pipelines. For more information, see
[Add a pipeline task](https://docs.cloud.google.com/bigquery/docs/create-pipelines#add_a_pipeline_task).
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages).

### Feature

You can audit when users download query results by using the BigQuery
console. Data Access audit logs for the `tabledata.list` method now include a
[`uiDownloadRequest`](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs/rest/Shared.Types/BigQueryAuditMetadata.html#BigQueryAuditMetadata.TableDataRead.FIELDS.ui_download_request)
field to indicate whether the request was triggered by a UI download.
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-07-29

### Feature

The BigQuery Data Transfer Service now supports [incremental data transfers](https://docs.cloud.google.com/bigquery/docs/klaviyo-transfer-intro#full_or_incremental_transfers)
when transferring data from Klaviyo to BigQuery. This feature is supported in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-07-27

### Feature

You can discover commercial BigQuery sharing listings on Google Cloud Marketplace with the **Marketplace** filter. For more information, see [Subscribe to a Cloud Marketplace-integrated listing](https://docs.cloud.google.com/bigquery/docs/analytics-hub-cloud-marketplace#subscribe).
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

You can use the [`APPENDS` and `CHANGES` change history functions](https://docs.cloud.google.com/bigquery/docs/change-history)
to view the rows that were appended to or changed in a table during a given time
range. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can use the Google-developed
[Open Database Connectivity (ODBC) driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/odbc-for-bigquery)
to connect your applications to BigQuery. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Change

The feature formerly known as the *legacy `tabledata.insertAll` method* is now
called the
[*Storage Write API (REST)*](https://docs.cloud.google.com/bigquery/docs/streaming-data-into-bigquery). The
feature formerly known as the *Storage Write API* is now called the
[*Storage Write API (gRPC)*](https://docs.cloud.google.com/bigquery/docs/write-api).

### Feature

BigQuery dataset insights is
[generally available](https://cloud.google.com/products#product-launch-stages) (GA).

[BigQuery dataset insights](https://docs.cloud.google.com/bigquery/docs/generate-dataset-insights) helps you
discover and visualize relationships between tables and automatically generate
cross-table queries. You can run and publish these insights to
Knowledge Catalog for agentic grounding use cases, or
generate them on demand without publishing for quick, ad hoc dataset exploration.

---
## 2026-07-23

### Change

An updated version of the
[Simba ODBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_odbc_driver)
is now available.

---
## 2026-07-20

### Issue

[*Lakehouse for Apache Iceberg*](https://docs.cloud.google.com/lakehouse/docs/introduction): Data Products with
special characters, such as "/" or "-", are not supported and will not be
available in BigQuery even if shared from SAP BDC to
BigQuery. If you share a Data Product with special characters,
this could cause the refresh to stop and require
re-enrollment. Known SAP systems producing these Data Products include
SAP Business Warehouse (BW) sources and SAP SuccessFactors.

### Feature

[*Lakehouse for Apache Iceberg*](https://docs.cloud.google.com/lakehouse/docs/introduction): Cross-cloud
Lakehouse now supports integration with SAP Business Data Cloud
(BDC) in Preview.

This update includes the following features:

* **Federation from SAP BDC:** Create Delta Sharing catalogs in
  Lakehouse to automatically synchronize shares, schemas, and
  tables from SAP BDC.
* **Querying SAP data:** Query synchronized SAP BDC tables directly from
  BigQuery without data migration.
* **Publishing to SAP BDC:** Publish Apache Iceberg REST catalog (IRC) tables
  or Knowledge Catalog Data Products from
  Lakehouse directly to SAP BDC, allowing SAP users and
  applications to consume Google Cloud data directly as remote tables
  in SAP Datasphere without migrating data.

For more information, see [Set up cross-cloud Lakehouse for SAP
BDC](https://docs.cloud.google.com/lakehouse/docs/set-up-cross-cloud-lakehouse-sap-bdc), [Query SAP BDC
data](https://docs.cloud.google.com/lakehouse/docs/query-sap-data), and [Publish Data Products to SAP BDC](https://docs.cloud.google.com/lakehouse/docs/publish-data-to-sap-bdc).

---
## 2026-07-15

### Feature

BigQuery supports [data governance tags](https://docs.cloud.google.com/bigquery/docs/tags#data-governance-tags),
which let you enforce column-level security and data masking. Data governance
tags are a type of Resource Manager tag that you can attach to sensitive columns
and use in BigQuery data policies to grant conditional access to your users.
This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-07-14

### Feature

[Conversational analytics](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#bigquery-ml-support)
now supports the
[`AI.AGG` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-agg).
This function is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Announcement

As part of
[Gemini in BigQuery](https://docs.cloud.google.com/bigquery/docs/gemini-security-privacy-compliance),
[conversational analytics](https://docs.cloud.google.com/bigquery/docs/conversational-analytics)
now supports [HIPAA](https://cloud.google.com/security/compliance/hipaa)
compliance.

---
## 2026-07-13

### Feature

Table partitioning, multi-statement transactions, and advanced runtime are now
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA) for
[Apache Iceberg managed tables](https://docs.cloud.google.com/bigquery/docs/biglake-iceberg-tables-in-bigquery).

### Feature

*Cross-cloud Lakehouse* now supports Snowflake as a remote
catalog provider (Preview). You can configure federated catalogs to query data
stored in Snowflake directly from Google Cloud using
BigQuery or Apache Spark without migrating data or building
complex ETL pipelines.

For more information, see [Set up cross-cloud Lakehouse for
Snowflake](https://docs.cloud.google.com/lakehouse/docs/set-up-cross-cloud-lakehouse-snowflake).

### Security

A Missing Authorization vulnerability was discovered in repositories in
BigQuery, Dataform, and Colab Enterprise. An authenticated attacker could
potentially escalate permissions and perform cross-tenant repository takeover.
For more information, see the
[GCP-2026-047](https://docs.cloud.google.com/bigquery/docs/security-bulletins#GCP-2026-047) security bulletin.

### Feature

[Project caps (also known as scheduling policies)](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#scheduling-policies)
let you limit maximum slots and concurrency per project within a BigQuery
reservation. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

The BigQuery [**Overview** page](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui#open-overview)
is a hub for discovering tutorials, features, and resources to help you get the
most out of BigQuery. It provides guided paths for users of all skill levels.
This feature is now
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can use the [BigQuery Migration Service MCP server](https://docs.cloud.google.com/bigquery/docs/use-bigquery-migration-mcp)
to perform SQL translation tasks, including translating SQL queries into
GoogleSQL syntax, generating DDL statements from SQL input queries, and getting
explanations of SQL translations.

This feature is
[Generally Available](https://cloud.google.com/products/#product-launch-stages).

### Feature

Incremental data transfers for the
[BigQuery Data Transfer Service for Salesforce](https://docs.cloud.google.com/bigquery/docs/salesforce-transfer)
are now
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can now use the
[`ALTER SEARCH INDEX` DDL statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_search_index_statement)
to
[update the configuration](https://docs.cloud.google.com/bigquery/docs/search-index#update_a_search_index)
of a search index. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-07-09

### Feature

You can use the BigQuery Data Transfer Service to transfer metadata from the
following data sources into Knowledge Catalog:

* [PostgreSQL](https://docs.cloud.google.com/bigquery/docs/postgresql-transfer#transfer_metadata)
* [Microsoft SQL Server](https://docs.cloud.google.com/bigquery/docs/sqlserver-transfer#transfer_metadata)

This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

[The Data Agent Kit extension](https://docs.cloud.google.com/data-cloud-extension) is an extension for agent
coding tools, such as VS Code, Antigravity, and Cursor, that lets
you interact with BigQuery resources directly in your agent environment. You can
use this extension to browse datasets, manage pipelines, run queries, and prompt
your agent to perform other BigQuery tasks directly in your preferred IDE. This
feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

Support for hybrid search (using the `VECTOR_SEARCH` function to combine a
semantic search with a lexical (keyword) search) has been temporarily disabled.
We are working to restore this feature as soon as possible.

---
## 2026-07-08

### Change

An updated version of the
[Simba ODBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_odbc_driver)
is now available.

### Feature

You can now perform
[multi-level aggregation](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate-function-calls#multi_level_aggregation)
in GoogleSQL, which lets you use an aggregate function as an
argument to another aggregate function. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-07-06

### Change

For [data transfers from Facebook Ads](https://docs.cloud.google.com/bigquery/docs/facebook-ads-transfer),
support for the `AdInsightsMMM` report has been temporarily disabled. Existing
data transfers from Facebook Ads that include the `AdInsightsMMM` report will
continue to run, but the transfer won't include data from the `AdInsightsMMM`
report.

This change is due to schema changes in the Facebook Ads API.

For more information, see [July 06, 2026](https://docs.cloud.google.com/bigquery/docs/transfer-changes#Jul06-fb-ads).

---
## 2026-07-01

### Feature

You can now use pre-trained TimesFM models in BigQuery ML
directly from
[Connected Sheets](https://docs.cloud.google.com/bigquery/docs/connected-sheets).
These models let you create
forecasts and detect anomalies in your data by using the
[`AI.FORECAST`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-forecast)
and
[`AI.DETECT_ANOMALIES`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-detect-anomalies)
functions. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-06-30

### Feature

You can specify an optional `principal` property on
[BigQuery reservation assignments](https://docs.cloud.google.com/bigquery/docs/reservations-assignments) to
route queries to specific reservations based on the identity of the user,
service account, or third-party identity executing the job.

### Change

In the Google Cloud console, **Capacity management** has been renamed [**Workload management**](https://docs.cloud.google.com/bigquery/docs/reservations-intro).

---
## 2026-06-29

### Change

Effective *March 9, 2026*, new users are required to have a Cloud Billing
account to use the [BigQuery Migration Service](https://docs.cloud.google.com/bigquery/docs/migration-intro).
This change applies to users starting new projects using BigQuery Migration
Service features, such as SQL translation and migration assessment.

After *May 18, 2026*, all users are required to have a Cloud Billing account to
use the BigQuery Migration Service.

[Pricing for the BigQuery Migration Service](https://docs.cloud.google.com/bigquery/docs/migration-intro#pricing)
remains without charge.

### Feature

You can now grant data preparations and pipelines access to additional
services when running or scheduling them with user credentials
for a Google Account. You can grant [data preparations access to Google Drive](https://docs.cloud.google.com/bigquery/docs/orchestrate-data-preparations),
and [grant pipelines access to Google Drive, Bigtable, and Knowledge Catalog](https://docs.cloud.google.com/bigquery/docs/schedule-pipelines).
Extended access options are available in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-06-25

### Change

An updated version of the
[Simba ODBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_odbc_driver)
is now available.

### Feature

You can now use the [`VECTOR_SEARCH` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/search_functions#vector_search)
to combine a semantic search with a lexical (keyword) search. This is known as a
hybrid search. For tables with autonomous embedding generation enabled, you can
use `HYBRID` mode in the [`AI.SEARCH`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search)
function to simplify your search syntax.

You can also extend a
[vector index](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_vector_index_statement)
to include keyword information to improve the speed of the lexical search
portion of a hybrid search.

This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-06-24

### Feature

BigQuery now supports the `gemini-3.1-flash-lite` and `gemini-3.5-flash` GA
models, which are available for the `us`, `eu`, and `global` multi-regional
endpoints. You can use these models in all generative AI functions.
For information about how to specify a multi-regional endpoint and
how endpoints are selected, read about
[locations](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#locations)
in the generative AI overview.

---
## 2026-06-23

### Feature

You can now configure your BigQuery pipelines to automatically trigger
executions based on updates to specific BigQuery tables. For more information,
see [Trigger-based
scheduling](https://docs.cloud.google.com/bigquery/docs/schedule-pipelines#trigger-based-scheduling). This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

[Conversational analytics](https://docs.cloud.google.com/bigquery/docs/conversational-analytics) in BigQuery
is now [generally available](https://cloud.google.com/products#product-launch-stages)
(GA) and includes the following features:

* You can select whether an agent can only use generally available models, or
  a mix of preview and generally available models.
* You can change the thinking mode of an agent within a conversation.
* Agents can ask clarifying questions about your input prompt.
* Agent responses include context citations, to help you understand the specific
  sources used to generate the answer.
* Parameters are supported in verified queries.
* Agents can use the following AI functions to answer your questions:

  + [`AI.KEY_DRIVERS`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-key-drivers)
  + [`AI.IF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-if)
  + [`AI.SCORE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-score)
  + [`AI.CLASSIFY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-classify)
  + [`AI.SIMILARITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-similarity)
  + [`AI.SEARCH`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search)
* Conversational analytics supports US MREP and EU MREP
  [locations](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#locations) that govern
  the storage of agent and conversation resources, and the location used for
  ML processing.

You can also create a
[conversation with a dataset](https://docs.cloud.google.com/bigquery/docs/create-conversations#datasets).
This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-06-22

### Feature

You can use the BigQuery Data Transfer Service to transfer metadata from the
following data sources into Knowledge Catalog:

* [Oracle](https://docs.cloud.google.com/bigquery/docs/oracle-transfer#transfer_metadata)
* [MySQL](https://docs.cloud.google.com/bigquery/docs/mysql-transfer#transfer_metadata)

This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-06-17

### Feature

You can enable [autonomous embedding
generation](https://docs.cloud.google.com/bigquery/docs/autonomous-embedding-generation) on new or existing
tables that you make with the [`CREATE
TABLE`](https://docs.cloud.google.com/bigquery/docs/autonomous-embedding-generation#create_an_automatically_generated_embedding_column)
or [`ALTER
TABLE`](https://docs.cloud.google.com/bigquery/docs/autonomous-embedding-generation#add_an_automatically_generated_embedding_column_to_an_existing_table)
statements. When you do this, BigQuery maintains a column of embeddings on the
table based on a source column. When you add or modify data in the source
column, BigQuery automatically generates or updates the embedding column for
that data.

This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-06-16

### Announcement

Table Explorer behavior is moving to the **Reference** panel. This transition
will occur in July 2026 or later. For more information, see
[Table Explorer](https://docs.cloud.google.com/bigquery/docs/table-explorer).

---
## 2026-06-15

### Feature

Use Gemini Cloud Assist to analyze your SQL queries and receive
recommendations to [optimize query performance in BigQuery](https://docs.cloud.google.com/bigquery/docs/use-cloud-assist#optimize-query).
This feature is available to customers who use BigQuery editions.
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Issue

Support for configuring daily token quotas for BigQuery generative AI
functions has been temporarily disabled. We are working to restore this
feature as soon as possible.

### Feature

You can resize the width of table columns in BigQuery Studio for
BigQuery listings such as datasets, repositories, job history,
and connections. To resize a column, hover over the column divider and drag it
to your preferred width.

### Feature

You can use Gemini Code Assist directly within the BigQuery **Jobs explorer**,
**Job details**, **Job history**, and **Capacity management** pages to help you
troubleshoot and analyze performance issues. For more information, see
[Troubleshoot job
performance](https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer#get-job-details). This feature
is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-06-12

### Feature

[BigQuery AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview) can use
[`ObjectRef` values](https://docs.cloud.google.com/bigquery/docs/work-with-objectref) directly as input,
without calling the `OBJ.GET_ACCESS_URL` function.
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-06-11

### Feature

You can [monitor performance, analyze capacity, and optimize costs with Gemini Cloud Assist in BigQuery](https://docs.cloud.google.com/bigquery/docs/use-cloud-assist#administer_bigquery).
This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

Support for the
[`AI.KEY_DRIVERS` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-key-drivers)
is restored. You can use the
`AI.KEY_DRIVERS` function to identify segments of data that cause statistically significant changes to a summable metric.

This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-06-10

### Feature

BigQuery continuous queries now support the following aggregation functions:

* [`ARRAY_AGG`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#array_agg)
* [`STRING_AGG`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#string_agg)

Support for these functions is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-06-08

### Feature

You can [analyze data lineage with Gemini Cloud Assist in
BigQuery](https://docs.cloud.google.com/bigquery/docs/use-cloud-assist#analyze-lineage). This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now use Gemini Cloud Assist to
[schedule queries](https://docs.cloud.google.com/bigquery/docs/use-cloud-assist#schedule_a_query). This
feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can use the Google-developed, open source
[Java Database Connectivity (JDBC) driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/jdbc-for-bigquery)
to connect your Java applications to BigQuery. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can use custom constraints with Organization Policy to provide more
granular control over specific fields for some BigQuery sharing
resources. For more information, see
[Manage Sharing data exchanges and listings using custom constraints](https://docs.cloud.google.com/bigquery/docs/analytics-hub-custom-constraints).
This feature is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

[IAM deny policies](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam#deny_access_to_a_resource)
for BigQuery are now [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can manage and limit the costs associated with BigQuery generative AI
functions by configuring [daily token quotas](https://docs.cloud.google.com/bigquery/docs/control-genai-costs).
Token-based cost management for BigQuery generative AI functions is
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2026-06-03

### Feature

[BigQuery fluid scaling](https://docs.cloud.google.com/bigquery/docs/slots#slot-autoscaling), which provides
per-second billing with no minimum duration for autoscaling reservations,
is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-06-02

### Feature

[Remote functions](https://docs.cloud.google.com/bigquery/docs/remote-functions#create_a_remote_function) now
support a custom path in the endpoint URL. You can reuse a single Cloud Run
service for multiple BigQuery remote functions by specifying different path
suffixes on the same endpoint. This feature is [generally
available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2026-06-01

### Change

The Facebook Ads connector for the BigQuery Data Transfer Service now supports
data transfers from the following Facebook Ads reports:

* `AdInsightsMMM`
* `Ads`
* `AdCreatives`
* `AdSets`
* `Campaigns`
* `AdImages`
* `AdLabels`
* `Businesses`
* `CustomAudiences`

---
## 2026-05-27

### Change

An updated version of the
[Simba ODBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_odbc_driver)
is now available.

---
## 2026-05-26

### Feature

The [Data Science Agent](https://docs.cloud.google.com/bigquery/docs/colab-data-science-agent) (DSA) for
Colab Enterprise and BigQuery is now [generally
available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2026-05-20

### Announcement

BigQuery can re-execute instructions (queries) to try to proactively detect performance, correctness, or functional regressions.
These re-executions will have no side effects and will happen with no additional cost or resource consumption.
Data access logs may show `bigquery-adminbot@system.gserviceaccount.com` when BigQuery re-executes an instruction.

### Feature

[Python UDFs](https://docs.cloud.google.com/bigquery/docs/user-defined-functions-python) are now
[Generally Available](https://cloud.google.com/products/#product-launch-stages)
(GA).

You can use Python UDFs to implement a scalar function in Python and use it in a
SQL query. Python UDFs let you install third-party libraries from the
[Python Package Index (PyPI)](https://pypi.org/) and let you access external
services using a [Cloud resource connection](https://docs.cloud.google.com/bigquery/docs/create-cloud-resource-connection).

### Feature

You can now use the
[`AI.AGG` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-agg)
to semantically aggregate unstructured input data based on natural language
instructions. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-05-19

### Feature

You can use the
[`AI.PARSE_DOCUMENT` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-parse-document)
to parse documents such as PDFs. This function uses the Document AI
[layout parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) to extract structured
information, including text chunks and page boundaries. This
feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-05-18

### Feature

You can
[group reservations](https://docs.cloud.google.com/bigquery/docs/reservations-tasks#prioritize_idle_slots_with_reservation_groups)
together to prioritize idle slot sharing within the group. Reservations within a
reservation group share idle slots with each other before making them available
to other reservations in the project, giving you more control over slot
allocation for high-priority workloads. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can now use a [custom organization policy](https://docs.cloud.google.com/bigquery/docs/custom-constraints)
to allow or deny specific operations on workload management resources including
reservations, assignments, capacity commitments, and BI reservations. This
feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can manage and version control SQL scripts and notebooks with
[BigQuery Studio Git repositories](https://docs.cloud.google.com/bigquery/docs/git-repositories),
which provide a streamlined, folder-based integration with remote Git
repositories. This feature is in
[preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-05-15

### Feature

The
[`AI.DETECT_ANOMALIES` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-detect-anomalies)
supports calling the function with a single input table that holds both the
historical and target data. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-05-14

### Issue

Support for the `AI.KEY_DRIVERS` function
[preview](https://cloud.google.com/products/#product-launch-stages)
has been temporarily disabled. We are working to restore this feature as soon as
possible.

---
## 2026-05-12

### Feature

You can now use the
[`AI.COUNT_TOKENS` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-count-tokens)
to estimate the token count of text input that you provide. For some generative
AI functions, you can [view](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#token_usage)
the total number of input, output, thought, and cache tokens for each modality
processed by the query. These features are in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-05-08

### Announcement

Starting August 11, 2026, the billing label for the BigQuery Data Transfer
Service SKU will be updated from `goog-bq-feature-type: DATA_TRANSFER_SERVICE`
(uppercase) to `goog-bq-feature-type: data_transfer_service` (lowercase) to
provide a more unified and complete view of your costs. This update expands the
scope of the label to cover all costs associated with the BigQuery Data Transfer
Service, including data transfer orchestration, data load operations, and data
merge operations.

To ensure uninterrupted cost visibility, update your billing exports,
dashboards, and reporting queries to include both these labels.

---
## 2026-05-06

### Feature

You can configure BigQuery sharing listings for multiple regions, which
allows you to share datasets and linked replicas across global geographies
simultaneously. For more information, see
[Create a listing](https://docs.cloud.google.com/bigquery/docs/analytics-hub-manage-listings#create_a_listing).
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Breaking

Starting June 1, 2026, due to changes in Google Ads data retention policies,
the BigQuery Data Transfer Service connectors for [Google
Ads](https://docs.cloud.google.com/bigquery/docs/transfer-changes#June01-google-ads), [Search Ads
360](https://docs.cloud.google.com/bigquery/docs/transfer-changes#June01-search-ads), and [Google Analytics
4](https://docs.cloud.google.com/bigquery/docs/transfer-changes#June01-ga4) will stop populating
data for backfill runs with dates earlier than 37 months from the current date.

For more information about the changes to the Google Ads data retention
policies, see [New Data Retention Policy for Google Ads starting June 1,
2026](https://ads-developers.googleblog.com/2026/05/new-data-retention-policy-for-google.html).

---
## 2026-04-30

### Breaking

Starting May 7, 2026, new transfer configurations that transfer data from Google Ads using the
BigQuery Data Transfer Service will require [Multi-factor authentication (MFA)
for individual user
authentication](https://ads-developers.googleblog.com/2026/04/multi-factor-authentication-requirement.html).
For more information, see [May 7,
2026](https://docs.cloud.google.com/bigquery/docs/transfer-changes#May7-google-ads).

---
## 2026-04-29

### Breaking

[Strict act-as mode](https://docs.cloud.google.com/dataform/docs/strict-act-as-mode)
is enforced globally for all Dataform repositories, requiring the use of a
custom service account or user credentials for running Dataform workflows,
BigQuery pipelines, notebooks, and data preparations.

### Feature

You can now use the
[`VECTOR_INDEX.STATISTICS` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/vectorindex_functions#vector_indexstatistics) to calculate how much an indexed table's data has drifted between when a
vector index was created and the present. If table data has changed enough
to require a [vector index rebuild](https://docs.cloud.google.com/bigquery/docs/vector-index#rebuild_a_vector_index), you can use the
[`ALTER VECTOR INDEX REBUILD` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_vector_index_rebuild_statement)
to rebuild the vector index without downtime. These features are
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

### Feature

You can now use the `PARTITION BY` clause of the
[`CREATE VECTOR INDEX` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_vector_index_statement)
to [partition TreeAH vector indexes](https://docs.cloud.google.com/bigquery/docs/vector-index#partitions).
Partitioning enables partition pruning and can decrease I/O costs. This feature
is [Generally Available](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-28

### Feature

You can now
[create materialized views over active change data capture (CDC) enabled tables](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro#cdc).
This feature is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-04-23

### Change

An updated version of the
[Simba JDBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_jdbc_driver)
is now available.

---
## 2026-04-22

### Feature

You can now use the [visual graph modeler](https://docs.cloud.google.com/bigquery/docs/graph-modeler) in
BigQuery Studio to define BigQuery graph nodes and edges from your
BigQuery tables and edit graph schema. This
feature is available in [Preview](https://docs.cloud.google.com/products#product-launch-stages).

### Announcement

Dataproc is now called [Managed Service for Apache Spark](https://docs.cloud.google.com/dataproc/docs/concepts/overview). The names for associated API, client
library, CLI, and Identity and Access Management (IAM) resources remain unchanged.

### Announcement

BigLake is now called [Google Cloud Lakehouse](https://docs.cloud.google.com/biglake/docs/introduction).
BigLake metastore is now called the [Lakehouse runtime
catalog](https://docs.cloud.google.com/biglake/docs/about-blms). The names for associated APIs, client
libraries, CLI commands, and Identity and Access Management (IAM) remain
unchanged and still reference BigLake.

### Announcement

Dataplex Universal Catalog is now called [Knowledge
Catalog](https://docs.cloud.google.com/dataplex/docs/introduction). The API, client library, CLI, and
Identity and Access Management (IAM) names remain unchanged. For more
information, see [Knowledge Catalog overview](https://docs.cloud.google.com/dataplex/docs/introduction).

### Announcement

Looker Studio is now called [Data Studio](https://docs.cloud.google.com/data-studio).
The website and endpoint change from `lookerstudio.google.com` to
`datastudio.google.com`. You do not need to update your reports for this change,
as Data Studio automatically redirects to the new domain. However,
if your company uses proxies to restrict access to external sites, your IT
administrator needs to add the new domain to your access control list (ACL).
The names for associated API, client library, CLI, and Identity and Access
Management (IAM) resources remain unchanged. For more information, see [Data Studio returns as new home for Data Cloud
assets](https://cloud.google.com/blog/products/data-analytics/looker-studio-is-data-studio).

### Feature

[BigQuery graphs](https://docs.cloud.google.com/bigquery/docs/graph-overview) now support the following
features:

* You can [query graphs](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#graphs) using
  natural language in Conversational Analytics.
* You can add
  [descriptions and synonyms](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-schema-statements#element_table_property_definition) to the labels and properties in your graphs.
* For some types of graphs you can
  [define measures](https://docs.cloud.google.com/bigquery/docs/graph-measures), which lock an aggregation
  to a key to help you perform complex aggregations without overcounting. To
  query measures, you transform your graph into a flattened table by using the
  [`GRAPH_EXPAND` TVF](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-sql-queries#graph_expand),
  and then query measures in that table with the
  [`AGG` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions#agg).

These features are in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now [use the Data Engineering Agent](https://docs.cloud.google.com/bigquery/docs/data-engineering-agent-pipelines)
to build, modify, and troubleshoot data pipelines in BigQuery. This feature is
[generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Feature

You can now use the `gemini-embedding-2-preview` model in the
[`AI.EMBED`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed),
[`AI.SIMILARITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-similarity),
and
[`AI.GENERATE_EMBEDDING`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding)
functions to generate a single embedding from a combination of input types,
including text, image, audio, video, and PDF files.
This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-04-21

### Feature

You can now [visualize BigQuery graph query results and graph
schemas](https://docs.cloud.google.com/bigquery/docs/graph-visualization#visualization-results) directly in
BigQuery Studio, without the need of a notebook environment. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-20

### Change

Starting July 25, 2026, the [BigQuery Data Transfer Service for Facebook Ads
connector](https://docs.cloud.google.com/bigquery/docs/facebook-ads-transfer) will update the data type
mapping for the `ActionValue` field in the `AdInsightsActions` report from `INT`
to `FLOAT`.

### Feature

The following features have been added to [Python UDFs](https://docs.cloud.google.com/bigquery/docs/user-defined-functions-python)
during [Preview](https://cloud.google.com/products/#product-launch-stages):

* Vectorized UDFs with Apache Arrow. You can now create [vectorized Python
  UDFs](https://docs.cloud.google.com/bigquery/docs/user-defined-functions-python#create-vector-udf-apache)
  using the Apache Arrow `RecordBatch` interface for improved performance.
* Cloud Monitoring integration. Python UDFs now export
  [metrics](https://docs.cloud.google.com/bigquery/docs/user-defined-functions-python#view_python_udf_metrics)
  to Cloud Monitoring, including CPU utilization, memory utilization, and
  maximum concurrent requests per instance.
* Container request concurrency. A new option,
  `container_request_concurrency`, is available for the `CREATE FUNCTION`
  statement. This option controls the maximum number of concurrent requests
  per Python UDF container instance.
* New quotas. Python UDFs are now subject to [new quotas](https://docs.cloud.google.com/bigquery/quotas#udf_limits)
  on image storage bytes (10 GiB per project per region) and mutation rate
  (30 per minute per project per region).
* Cost visibility. Python UDF costs can be seen in the
  `external_service_costs` column in the `INFORMATION_SCHEMA.JOBS` view and in
  the `ExternalServiceCosts` field in the [Job API](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/Job#externalservicecost).

### Feature

You can now [migrate metadata from external data catalogs to BigLake tables for
Apache
Iceberg](https://docs.cloud.google.com/bigquery/docs/migration/external-metastore-lakehouse-migration). This
feature supports external data catalogs such as such as Apache Hive Metastore
and Apache Iceberg REST Catalog. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can use the [BigQuery MCP server](https://docs.cloud.google.com/bigquery/docs/use-bigquery-mcp)
to perform a range of data-related tasks with your AI applications including:

* Examining BigQuery resources.
* Generating accurate and efficient SQL queries.
* Securely executing queries.
* Interpreting query results.

This feature is [Generally Available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can now publish a [BigQuery Conversational Analytics agent in Gemini
Enterprise](https://docs.cloud.google.com/bigquery/docs/create-data-agents#publish-agent-gemini-enterprise).
This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now use the [notebook gallery](https://docs.cloud.google.com/bigquery/docs/notebooks-introduction#notebook_gallery)
in the BigQuery web UI as your central hub for discovering and using prebuilt notebook
templates. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2026-04-17

### Feature

Using
[folders](https://docs.cloud.google.com/bigquery/docs/code-asset-folders)
to organize and control access to single file code assets is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA). In addition, you can perform bulk move and delete operations, refresh
folder contents, and view full breadcrumb paths based on resource permissions.
For more information, see
[Create and manage folders](https://docs.cloud.google.com/bigquery/docs/create-manage-folders).

---
## 2026-04-16

### Feature

[Conversational analytics](https://docs.cloud.google.com/bigquery/docs/conversational-analytics) now supports
querying Lakehouse tables that connect to the Apache Iceberg REST catalog or are
federated to an external catalog. For more information, see [Query BigLake data
with natural language](https://docs.cloud.google.com/biglake/docs/conversational-analytics).

This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now use [Colab Data Apps](https://docs.cloud.google.com/bigquery/docs/colab-data-apps)
to transform your data analyses from Colab notebooks into
polished, interactive applications.

This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now use the
[`AI.KEY_DRIVERS` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-key-drivers)
to identify segments of data that cause statistically significant changes to a
summable metric.

This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-15

### Feature

BigQuery Apache Iceberg external tables now support
[Iceberg version 3](https://iceberg.apache.org/spec/#version-3-extended-types-and-capabilities),
including binary deletion vectors. For more information, see
[Apache Iceberg external tables](https://docs.cloud.google.com/bigquery/docs/iceberg-external-tables).
This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

BigQuery agent analytics is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA) in the Google Agent Developer Kit. [BigQuery agent analytics](https://docs.cloud.google.com/bigquery/docs/bigquery-agent-analytics)
is an open source solution that lets you capture, analyze, and visualize
multimodal agent interaction data at scale.

### Announcement

A known issue has been resolved where a materialized view refresh could expose could expose masked or filtered data from fine grained access control policies in error messages. No further action is needed.

### Feature

You can now use [`EXPORT DATA`
statements](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/export-statements#export_to_alloydb) to [reverse
ETL BigQuery data to AlloyDB](https://docs.cloud.google.com/bigquery/docs/export-to-alloydb). This feature is
in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-13

### Feature

Support for the `AI.AGG` function [preview](https://cloud.google.com/products/#product-launch-stages)
has been temporarily disabled. We are working to restore this feature as soon as
possible.

### Feature

To reduce LLM token consumption and query latency when processing large
datasets, enable [optimized mode](https://docs.cloud.google.com/bigquery/docs/optimize-ai-functions)
using the following [managed AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#managed_ai_functions):

* [`AI.IF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-if)
* [`AI.CLASSIFY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-classify)

This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

The following [managed AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#managed_ai_functions)
use Gemini to help you filter, join, rank, and classify your data:

* [`AI.IF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-if):
  Filter and join text and unstructured data (such as images, PDFs, audio, or
  video) based on a condition described in natural language.
* [`AI.SCORE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-score):
  Rate text and unstructured data (such as images, PDFs, audio, or video) to
  rank your data by quality, similarity, or other criteria.
* [`AI.CLASSIFY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-classify):
  Classify text and unstructured data (such as images, PDFs, audio, or video)
  into user-defined categories.

These functions are [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can use [visualization cells](https://docs.cloud.google.com/bigquery/docs/create-notebooks#cells) to
automatically [generate a visualization](https://docs.cloud.google.com/bigquery/docs/visualize-data-colab)
of any DataFrame in your notebook. You can customize the columns, chart type,
aggregations, colors, labels, and title.

This feature is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-04-10

### Feature

[SQL cells](https://docs.cloud.google.com/colab/docs/sql-cells) in BigQuery notebooks are now
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2026-04-09

### Feature

The BigQuery Data Transfer Service can now
[transfer data from Snowflake to BigQuery](https://docs.cloud.google.com/bigquery/docs/migration/snowflake-transfer).
This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Feature

You can now use stateful operations in [continuous
queries](https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction#supported_stateful_operations),
which let you perform complex analysis by retaining information across multiple
rows or time intervals using `JOIN`s and windowing aggregations. This feature is
in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now use [BigQuery Graph](https://docs.cloud.google.com/bigquery/docs/graph-overview) to model your
data as a graph and perform analysis on a large scale.

* [Create a graph](https://docs.cloud.google.com/bigquery/docs/graph-create) directly from tables that store
  entities and relationships between entities. You don't need to modify your
  existing workflows or replicate your data to use it in graph queries.
* Use
  [Graph Query Language (GQL)](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-intro)
  to find complex, hidden relationships between data points that would be
  challenging to find using SQL.
* [Visualize](https://docs.cloud.google.com/bigquery/docs/graph-visualization) your graph schema and graph
  query results in a notebook.

This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-08

### Feature

The BigQuery Data Transfer Service now supports [incremental data transfers](https://docs.cloud.google.com/bigquery/docs/sqlserver-transfer#full_or_incremental_transfers)
when transferring data from Microsoft SQL Server to BigQuery. This feature is supported in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now use the
[`@@session_id` system variable](https://docs.cloud.google.com/bigquery/docs/reference/system-variables) with
SQL user-defined functions, table functions, and logical views. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-04-07

### Feature

The BigQuery Data Transfer Service now supports incremental data transfers for
the following data source connectors:

* [MySQL](https://docs.cloud.google.com/bigquery/docs/mysql-transfer)
* [Oracle](https://docs.cloud.google.com/bigquery/docs/oracle-transfer)
* [PostgreSQL](https://docs.cloud.google.com/bigquery/docs/postgresql-transfer)
* [ServiceNow](https://docs.cloud.google.com/bigquery/docs/servicenow-transfer)

These features are supported in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now use the built-in text embedding model `embeddinggemma-300m` in the
[`AI.EMBED`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed)
and
[`AI.SIMILARITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-similarity)
functions. This model uses your BigQuery slots to generate embeddings at scale.
This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-06

### Feature

You can now use the
[`AI.AGG` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-agg)
to semantically aggregate unstructured input data based on natural language
instructions. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now use a [custom organization policy](https://docs.cloud.google.com/bigquery/docs/custom-constraints)
to allow or deny specific operations on these BigQuery resources:
tables, data policies, and row access policies. This feature is in [preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-02

### Feature

You can now use the
[`CREATE CONNECTION`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_connection_statement),
[`ALTER CONNECTION SET OPTIONS`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_connection_set_options_statement),
and [`DROP CONNECTION`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#drop_connection_statement)
data definition language (DDL) statements to manage Cloud resource connections
with GoogleSQL. Additionally, you can now use the
[`connection` user type](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-control-language#user_list)
and [`PROJECT` resource type](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-control-language#arguments)
with `GRANT` and `REVOKE` data control language (DCL) statements to manage
connection and project access. These features are
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

The [BigQuery Migration Service supports SQL translations from Snowflake
SQL to GoogleSQL](https://docs.cloud.google.com/bigquery/docs/migration/snowflake-migration-intro).
This feature is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

With this change, the translation service supports a wider variety of
Snowflake SQL and has improved support for several data types.
Among other changes, the translation service maps Snowflake
`INTEGER` and zero-scale `NUMERIC` types up to precision 38 to `INT64` type in
GoogleSQL for improved performance by default.

### Feature

You can set the
[column granularity](https://docs.cloud.google.com/bigquery/docs/search-index#column-granularity) when you
[create a search index](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_search_index_statement),
which stores additional column information in your search index to further
optimize your search query performance. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-03-31

### Feature

BigQuery [`ObjectRef` values](https://docs.cloud.google.com/bigquery/docs/work-with-objectref)
now support the following:

* You can run [`ObjectRef` functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions)
  with either
  [direct access or delegated access](https://docs.cloud.google.com/bigquery/docs/work-with-objectref#authorizer_and_permissions).
* The
  [`OBJ.MAKE_REF` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objmake_ref)
  automatically fetches the latest Cloud Storage metadata and populates this in
  the `ref.details` field.
* The
  [`OBJ.GET_READ_URL` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions#objget_read_url)
  returns a `STRUCT` value with a read URL and status columns and renders image
  results in the Cloud console. Use this function when you don't require a
  write URL.

These features are
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-03-30

### Feature

The following forecasting and anomaly detection functions and updates are
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA):

* The
  [`AI.DETECT_ANOMALIES` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-detect-anomalies)
  supports providing a custom context window that determines how many of the
  most recent data points should be used by the model.
* The
  [`AI.FORECAST` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-forecast)
  supports specifying the latest timestamp value for forecasting.
* The
  [`AI.EVALUATE` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-evaluate)
  supports the following:

  + You can provide a custom context window that determines how many of the most
    recent data points should be used by the model.
  + The function outputs the
    [mean absolute scaled error](https://en.wikipedia.org/wiki/Mean_absolute_scaled_error)
    for the time series.

### Feature

You can now create BigQuery [non-incremental materialized views over Spanner data](https://docs.cloud.google.com/bigquery/docs/materialized-views-create#spanner)
to improve query performance by periodically caching results. This feature is
[generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2026-03-26

### Feature

You can now use
[Cloud resource connections with `EXPORT DATA` statements](https://docs.cloud.google.com/bigquery/docs/export-to-spanner#export_using_a_cloud_resource_connection)
to reverse ETL BigQuery data to Spanner. This
feature is
[generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2026-03-25

### Announcement

The [Gemini for Google Cloud API](https://docs.cloud.google.com/gemini/docs/overview)
(cloudaicompanion.googleapis.com) is now enabled for existing
BigQuery projects in the European jurisdiction.

### Feature

You can now use the [BigQuery Migration Service MCP server](https://docs.cloud.google.com/bigquery/docs/use-bigquery-migration-mcp)
to perform SQL translation tasks, including translating SQL queries into
GoogleSQL syntax, generating DDL statements from SQL input queries, and getting
explanations of SQL translations.

This feature is in
[preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

In BigQuery Data Transfer Service, you can
[monitor resource-level status reporting for Hive managed tables](https://docs.cloud.google.com/bigquery/docs/hdfs-data-lake-transfer#monitor-transfer-status)
to track progress and view granular error details for individual tables.
This feature is in
[preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can use the [BigQuery migration assessment for
Snowflake](https://docs.cloud.google.com/bigquery/docs/migration-assessment) to assess the complexity of
migrating from Snowflake to BigQuery. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-03-24

### Feature

You can now use the [BigQuery Data Transfer Service remote MCP
server](https://docs.cloud.google.com/bigquery/docs/reference/datatransfer/mcp) to enable AI agents to
create, manage, and run data transfers. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-03-23

### Feature

The following functions are now
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA):

* [`AI.EMBED`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed):
  create embeddings from text or image data.
* [`AI.SIMILARITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-similarity):
  compute the semantic similarity between pairs of text, pairs of images, or
  across text and images.

### Feature

You can clean, transform, and enrich data from files in Cloud Storage and Google
Drive in your BigQuery data preparations. For more information, see
[Prepare data with Gemini](https://docs.cloud.google.com/bigquery/docs/data-prep-get-suggestions#open-data-prep-editor).
This feature is [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-03-19

### Feature

You can now use a [custom organization policy](https://docs.cloud.google.com/bigquery/docs/custom-constraints)
to allow or deny specific operations on routines. This feature is in
[preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-03-17

### Feature

In BigQuery ML, you can now
[automatically deploy](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open#automatically_deployed_models)
open models to Vertex AI endpoints. Automatically deployed models offer the
following benefits:

* [Automatic Vertex AI resource management](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open#managed-resources)
* Reserve open model resources by
  [using Compute Engine reservations](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open#reservation-affinity)
* [Automatic or immediate open model undeployment](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open#managed-model-undeployment)
  to save costs

This feature is [generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2026-03-16

### Feature

BigQuery now lets you configure a [global default location](https://docs.cloud.google.com/bigquery/docs/default-configuration#global-settings).
This setting is used if the location isn't set or can't be inferred from the
request. You can set the default location at the organization or project level.

This feature is [generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2026-03-12

### Change

[BigQuery advanced runtime](https://docs.cloud.google.com/bigquery/docs/advanced-runtime) is now enabled as
the default runtime for all projects.

---
## 2026-03-11

### Feature

You can now understand and debug BigQuery query performance with
a
[visual mapping of your SQL query in the query execution graph](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation#query_text_heatmap).
A heatmap highlights the steps that consume more slot-time. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2026-03-09

### Feature

Updates to [conversational analytics](https://docs.cloud.google.com/bigquery/docs/conversational-analytics) include the following improvements:

* ObjectRef support: BigQuery conversational analytics now
  integrates with Google Cloud Storage through [ObjectRef functions](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/objectref_functions).
  This lets you reference and interact with unstructured data such as images and
  PDFs in Cloud Storage buckets in your conversational analysis.
* BQML support: BigQuery conversational analytics now supports [a set of BigQuery ML functions](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#bigquery-ml-support),
  including AI.FORECAST, AI.DETECT\_ANOMALIES, and AI.GENERATE. These functions
  let you perform advanced analytics tasks with simple conversational prompts.
* Chat with BigQuery results: You can now start conversations and chat with
  query results in BigQuery Studio (SQL editor).
* Enhanced support for partitioned tables: BigQuery conversational analytics can
  now use BigQuery table partitioning. The agent can optimize SQL queries by
  using partitioned columns such as date ranges on a date-partitioned table.
  This can improve query performance and reduce costs.
* Labels for agent-generated queries: BigQuery jobs initiated by the
  conversational analytics agent are now labeled in [BigQuery Job History](https://docs.cloud.google.com/bigquery/docs/managing-jobs)
  in the Google Cloud Console. You can identify, filter, and analyze the jobs
  run by the conversational analytics agent by referencing labels similar to
  `{'ca-bq-job': 'true'}`. These labels can help with the following tasks:
  + Monitor and attribute cost.
  + Audit agent activity.
  + Analyze agent-generated query performance.
* Suggest next questions (clickable): When working with BigQuery
  conversational analytics, the agent now suggests questions that are directly
  clickable in the Google Cloud console.

This feature is available in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-03-06

### Feature

You can create a [remote model](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-embedding-maas)
based on the Vertex AI `gemini-embedding-001` model, or a
[remote model](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open)
based on an open embedding model from Vertex Model Garden or Hugging Face that
is deployed to Vertex AI.

You can then use the
[`AI.GENERATE_EMBEDDING` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding)
with these remote models to generate embeddings. You can also use the
[`AI.EMBED` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed)
directly with the `gemini-embedding-001` model endpoint.

These features are
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

### Feature

You can now use the [Pipelines & Connections page](https://docs.cloud.google.com/bigquery/docs/pipeline-connection-page)
to streamline your data integration tasks by using guided,
BigQuery-specific configuration workflows for services like
BigQuery Data Transfer Service, Datastream, and Pub/Sub.

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-03-05

### Change

An updated version of the
[Simba ODBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_odbc_driver)
is now available.

### Feature

You can now use an alternate syntax when you call the
[`VECTOR_SEARCH` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/search_functions#vector_search)
to improve query performance when you search for a single vector. This feature
is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-03-04

### Feature

You can now use [continuous queries to stream BigQuery data to Spanner in real
time](https://docs.cloud.google.com/bigquery/docs/continuous-queries#spanner-example). This feature is
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

### Feature

Monitor dataset replication latency and network egress bytes in Cloud Monitoring
for BigQuery [cross-region replication](https://docs.cloud.google.com/bigquery/docs/data-replication#monitor-replication)
and [managed disaster recovery](https://docs.cloud.google.com/bigquery/docs/managed-disaster-recovery#monitor-replication).
These metrics are [generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2026-02-25

### Change

Effective *June 1, 2026*, BigQuery will limit legacy SQL use. This depends on
whether your organization or project uses it from November 1, 2025, to June 1,
2026. If you don't use legacy SQL during this time, you won't be able to use it
after June 1, 2026. If you do use it, your existing workloads
will keep running, but new ones might not. For more information, see
[Legacy SQL feature availability](https://docs.cloud.google.com/bigquery/docs/legacy-sql-feature-availability).

---
## 2026-02-24

### Feature

You can now [create and review](https://docs.cloud.google.com/bigquery/docs/create-data-agents#create-review-glossary-terms)
custom glossary terms in BigQuery for a conversational
analytics agent and you can review business glossary terms imported from
Dataplex Universal Catalog for an agent. These terms help an agent interpret your
prompts.

This feature is now in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-02-23

### Feature

You can now [undelete a dataset](https://docs.cloud.google.com/bigquery/docs/restore-deleted-datasets) that
is within your time travel window to recover it to the state that it was in when
it was deleted. This feature is [generally
available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2026-02-17

### Feature

You can now run [global queries](https://docs.cloud.google.com/bigquery/docs/global-queries), which let you
reference data stored in more than one region in a single query. This feature is
in [Preview](https://cloud.google.com/products#product-launch-stages).

### Change

After March 17, 2026, when you enable BigQuery, the BigQuery MCP server is
automatically enabled.

### Deprecated

Control of MCP use with organization policies is deprecated. After
March 17, 2026, organization policies that use the
`gcp.managed.allowedMCPServices constraint` won't work, and you can control
MCP use with IAM deny policies. For more information about controlling MCP use,
see [Control MCP use with IAM deny policies](https://docs.cloud.google.com/mcp/control-mcp-use-iam).

---
## 2026-02-12

### Feature

The
[`AI.CLASSIFY` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-classify)
now supports classifying your input into multiple categories. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now provide descriptions for the fields in your custom output schema
when you use the
[`AI.GENERATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate)
and
[`AI.GENERATE_TABLE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-table)
functions.
This feature is [generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

### Feature

You can now use [dataset insights](https://docs.cloud.google.com/bigquery/docs/generate-dataset-insights)
to understand relationships between tables in a dataset by generating
relationship graphs and cross-table queries. You can automatically generate
dataset summaries, infer relationships across tables, and receive suggestions
for analytical questions. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-02-11

### Feature

You can now run pipelines with three distinct execution methods: running all
tasks, running selected tasks, and running tasks with selected tags. For more
information, see
[Run a pipeline](https://docs.cloud.google.com/bigquery/docs/create-pipelines#run-pipeline).
This feature is [generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2026-02-09

### Feature

You can now customize the scope of data documentation scans for BigQuery tables
to generate specific insights. You can choose to generate only SQL queries,
only table and column descriptions, or all insights.

You can also create one-time data scans that execute immediately upon creation,
removing the need for a separate `run` command. These scans support a
Time to Live (TTL) setting to automatically delete the scan resource after
completion.

For more information, see
[Generate insights for a BigQuery table](https://docs.cloud.google.com/bigquery/docs/generate-table-insights#insights-bigquery-table).

---
## 2026-02-04

### Change

Data transfers from the [YouTube Channel](https://docs.cloud.google.com/bigquery/docs/youtube-channel-transfer)
and [YouTube Content Owner](https://docs.cloud.google.com/bigquery/docs/youtube-content-owner-transfer)
data sources now support reach reports. For more information, see
[YouTube Channel report transformation](https://docs.cloud.google.com/bigquery/docs/youtube-channel-transformation)
and [YouTube Content Owner report transformation](https://docs.cloud.google.com/bigquery/docs/youtube-content-owner-transformation).

### Feature

You can now associate [data policies directly on
columns](https://docs.cloud.google.com/bigquery/docs/column-data-masking#data-policies-on-column). This
feature enables direct database administration for controlling access and
applying masking and transformation rules at the column level. This feature is
now [generally
available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2026-02-03

### Announcement

Gemini in BigQuery now processes data in the same jurisdiction (`US` or `EU`) as
your BigQuery datasets, or based upon user-specified location settings. For more
information, see [Where Gemini BigQuery processes your
data](https://docs.cloud.google.com/bigquery/docs/gemini-locations).

---
## 2026-02-02

### Feature

You can now pass [parameterized queries](https://cloud.google.com/bigquery/docs/parameterized-queries)
from the BigQuery query editor in the Google Cloud console.

This feature is [generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2026-01-29

### Feature

BigQuery now supports a `RANDOM_HASH` predefined masking rule. This rule returns
a hash of the column's value using a salted hash algorithm, and it provides
stronger security than the standard `Hash (SHA-256)` rule.

For more information, see [Data masking rules](https://docs.cloud.google.com/bigquery/docs/column-data-masking-intro#masking_options).

### Feature

BigQuery now offers [conversational analytics](https://docs.cloud.google.com/bigquery/docs/conversational-analytics),
which accelerates data analysis by enabling insights through natural language.
Users can view a predefined sample agent, chat with their BigQuery data or
custom agents, and access those agents even outside of BigQuery. They can also
use [supported BigQuery ML functions](https://docs.cloud.google.com/bigquery/docs/conversational-analytics#bigquery-ml-support)
in verified queries and in chat. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now create [BigQuery ML models by using the
Google Cloud console](https://cloud.google.com/bigquery/docs/create-machine-learning-model-console).

This feature is [generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2026-01-28

### Change

The BigQuery change data capture feature has been renamed to
[BigQuery change data capture ingestion](https://docs.cloud.google.com/bigquery/docs/change-data-capture).

### Feature

The BigQuery Data Transfer Service can now
[transfer data from Shopify to BigQuery](https://docs.cloud.google.com/bigquery/docs/shopify-transfer).
This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-01-27

### Feature

The BigQuery Data Transfer Service can now
[transfer data from Mailchimp to BigQuery](https://docs.cloud.google.com/bigquery/docs/mailchimp-transfer).
This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Change

An updated version of the
[Simba JDBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_jdbc_driver)
is now available.

---
## 2026-01-26

### Feature

You can now use Gemini Cloud Assist to
[discover resources](https://docs.cloud.google.com/bigquery/docs/use-cloud-assist#discover_resources)
across your projects. For example, you can ask about a specific table's schema,
or which tables contain demographic information about new users. This feature is
in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-01-23

### Change

You can now optionally specify which model to use by passing an endpoint
argument to the
[`AI.IF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-if),
[`AI.SCORE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-score),
and
[`AI.CLASSIFY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-classify)
functions.

---
## 2026-01-22

### Change

You can now run queries that use the
[`AI.IF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-if),
[`AI.SCORE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-score),
and
[`AI.CLASSIFY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-classify)
functions by using your
[end-user credentials](https://docs.cloud.google.com/bigquery/docs/permissions-for-ai-functions) instead of a
BigQuery connection.

### Fixed

Support for
[table parameters in table-valued functions](https://docs.cloud.google.com/bigquery/docs/table-functions#table_parameters)
is restored.

---
## 2026-01-21

### Feature

You can now use Gemini Cloud Assist to
[get information about your job history](https://docs.cloud.google.com/bigquery/docs/use-cloud-assist#analyze_jobs),
such as why a particular query was slow or which queries were the most
resource-intensive in the past day. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Change

BigQuery is now available in the [Bangkok (`asia-southeast3`) region](https://docs.cloud.google.com/bigquery/docs/locations#regions).

---
## 2026-01-19

### Breaking

[Dataform workflows](https://docs.cloud.google.com/dataform/docs/sql-workflows),
[BigQuery notebooks](https://docs.cloud.google.com/bigquery/docs/orchestrate-notebooks),
[pipelines](https://docs.cloud.google.com/bigquery/docs/schedule-pipelines),
and
[data preparations](https://docs.cloud.google.com/bigquery/docs/orchestrate-data-preparations)
are enforcing strict act-as mode at the project level. To avoid failures and
maintain automatic releases, you must use custom service accounts instead of the
default Dataform service agent across all repositories. You must also grant the
Service Account User role (`roles/iam.serviceAccountUser`) to the default
Dataform service agent and relevant principals. For more information and to
verify act-as permissions, see
[Use strict act-as mode](https://docs.cloud.google.com/dataform/docs/strict-act-as-mode).

---
## 2026-01-07

### Feature

You can now use the Google-developed, open source
[Java Database Connectivity (JDBC) driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/jdbc-for-bigquery)
to connect your Java applications to BigQuery. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-01-06

### Feature

The [`CREATE EXTERNAL TABLE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_external_table_statement)
and [`LOAD DATA`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/load-statements)
statements now support the following options:

* `time_zone`: specify a time zone to use when loading data
* `date_format`, `datetime_format`, `time_format`, and `timestamp_format`: define how date and time values are formatted in your source files
* `null_markers`: define the strings that represent `NULL` values in CSV files.
* `source_column_match`: specify how loaded columns are matched to the schema. You can match columns by position or by name.

These features are [generally
available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-12-22

### Feature

The BigQuery Data Transfer Service can now [transfer data from PostgreSQL to
BigQuery](https://docs.cloud.google.com/bigquery/docs/postgresql-transfer). This feature is [generally
available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-12-19

### Feature

The BigQuery Data Transfer Service can now [transfer data from Microsoft SQL
Server to BigQuery](https://docs.cloud.google.com/bigquery/docs/sqlserver-transfer). This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

The BigQuery Data Transfer Service can now [transfer data from MySQL to
BigQuery](https://docs.cloud.google.com/bigquery/docs/mysql-transfer). This feature is [generally
available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-12-18

### Feature

You can now use the BigQuery Data Transfer Service [to transfer data from blob
storage sources](https://docs.cloud.google.com/bigquery/docs/iceberg-ingestion), such as Amazon Simple
Storage Service (Amazon S3), Azure Blob Storage, and Cloud Storage, into BigLake
Iceberg tables in BigQuery. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

The BigQuery Data Transfer Service can now transfer data from the following data
sources to BigQuery:

* [Klaviyo](https://docs.cloud.google.com/bigquery/docs/klaviyo-transfer)
* [HubSpot](https://docs.cloud.google.com/bigquery/docs/hubspot-transfer)

These features are in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-12-16

### Feature

The BigQuery Data Transfer Service can now [transfer data from Oracle to
BigQuery](https://docs.cloud.google.com/bigquery/docs/oracle-transfer). This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-12-10

### Feature

You can now use the [BigQuery remote MCP server](https://docs.cloud.google.com/bigquery/docs/use-bigquery-mcp)
to enable LLM agents to perform a range of data-related tasks.

This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-12-02

### Feature

You can now enable
[autonomous embedding generation](https://docs.cloud.google.com/bigquery/docs/autonomous-embedding-generation)
on tables that you make with the
[`CREATE TABLE` statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_table_statement).
When you do this, BigQuery maintains a column of embeddings on
the table based on a source column. When you add or modify data in the source
column, BigQuery automatically generates or updates the embedding
column for that data.

You can also use the
[`AI.SEARCH`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search)
function, enabling semantic search on tables that have autonomous embedding
generation enabled.

These features are in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Change

An updated version of the
[ODBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_odbc_driver)
is now available.

---
## 2025-12-01

### Feature

Search results in the [Explorer
pane](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui#explorer_pane) in BigQuery Studio now show
results in the current organization. You can use a drop-down menu to switch
between organizations. This feature is [generally
available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-11-26

### Feature

The BigQuery Data Transfer Service now supports [incremental data transfers](https://docs.cloud.google.com/bigquery/docs/salesforce-transfer#full_or_incremental_transfers)
when transferring data from Salesforce to BigQuery. This feature is supported in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-11-25

### Change

An updated version of the
[JDBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#current_jdbc_driver)
is now available.

---
## 2025-11-24

### Feature

You can
[set the default project and dataset for your pipeline](https://docs.cloud.google.com/bigquery/docs/create-pipelines#sqlx-options)
in the **SQLX options** section, which simplifies task configuration by using
these defaults for all tasks. This feature is
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2025-11-20

### Feature

You can now use the BigQuery Agent Analytics plugin within the Agent Development
Kit to export agent interaction data directly into BigQuery. This plugin
captures comprehensive logs of your agent's prompts, tool usage, and responses,
enabling you to analyze and visualize agent performance metrics. The plugin
leverages the BigQuery Storage Write API for efficient high-throughput
streaming. For more information on how to leverage this plugin in your agent,
see the
[Announcing BigQuery Agent Analytics for the Google ADK](https://cloud.google.com/blog/products/data-analytics/introducing-bigquery-agent-analytics/?e=48754805).

---
## 2025-11-19

### Feature

You can now use Gemini in BigQuery to
[fix and explain errors](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#fix_and_explain_sql_errors)
in your SQL queries. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can use the
[`JSON_FLATTEN` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/json_functions#json_flatten)
to extract all non-array values that are either directly in the input `JSON`
value or children of one or more consecutively nested arrays in the input
`JSON` value. This function is available in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-11-18

### Feature

Dataform now lets you automate the creation of
[BigLake tables for Apache Iceberg in BigQuery](https://docs.cloud.google.com/dataform/docs/create-tables#create-iceberg-table).
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

BigQuery ML now supports the following
[generative AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview):

* [`AI.GENERATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate):
  generate free text to accomplish a wide range of tasks, such as
  translation, summarization, and classification, on any unstructured data,
  including images, audio, video, and documents. It can also perform entity
  extraction and generate structured output. This function is
  [generally available](https://cloud.google.com/products/#product-launch-stages)
  (GA).
* [`AI.EMBED`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-embed):
  turn text, image, audio, video, or documents into embeddings. This function
  is in [Preview](https://cloud.google.com/products/#product-launch-stages).
* [`AI.SIMILARITY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-similarity):
  compute the semantic similarity between pairs of text, pairs of images, or
  across text and images. This function is in
  [Preview](https://cloud.google.com/products/#product-launch-stages).
* You can use the
  [`AI.GENERATE_BOOL`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-bool),
  [`AI.GENERATE_DOUBLE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-double),
  and
  [`AI.GENERATE_INT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-int)
  functions to generate scalar values, which are convenient for filtering,
  scoring, and counting purposes.
* Each of these functions supports
  [authentication with end-user credentials (EUC)](https://docs.cloud.google.com/bigquery/docs/permissions-for-ai-functions#run_generative_ai_queries_with_end-user_credentials)
  to set up the necessary Vertex AI permissions.

BigQuery ML now supports the following table-valued generative AI functions:

* [`AI.GENERATE_TABLE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-table):
  generate a table of structured output from unstructured data including
  text, images, audio, and video.
* [`AI.GENERATE_TEXT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-text)
  is the new, preferred version of `ML.GENERATE_TEXT`, which has the same
  functionality but with simplified column output names.
* [`AI.GENERATE_EMBEDDING`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-embedding)
  is the new, preferred version of `ML.GENERATE_EMBEDDING`, which has the same
  functionality but with simplified column output names.
* These functions are all
  [generally available](https://cloud.google.com/products/#product-launch-stages)
  (GA).

### Feature

You can now use [Gemini 3.0](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/3-pro)
when you call generative AI functions in BigQuery,
such as [`AI.GENERATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate).
You must use the full global endpoint argument:

`https://aiplatform.googleapis.com/v1/projects/PROJECT_ID/locations/global/publishers/google/models/gemini-3-pro-preview`.

### Feature

You can now [publish data insights](https://docs.cloud.google.com/bigquery/docs/data-insights#modes),
including query recommendations and
auto-generated table and column descriptions, to the Dataplex Universal Catalog.
This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-11-17

### Feature

In the query execution graph, you can now use the [query text
heatmap](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation#query_text_heatmap) to identify
which query text contributes to stages that consume more slot time, and to see
query plan details for those stages. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can use [folders](https://docs.cloud.google.com/bigquery/docs/code-asset-folders) to organize and control
access to single file code assets, such as notebooks, saved queries, data
canvases, and data preparation files. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now
[share SQL stored procedures in BigQuery sharing listings](https://docs.cloud.google.com/bigquery/docs/analytics-hub-manage-listings#share-stored-procedure-in-listing)
and enable
[role-based authorization for stored procedures](https://docs.cloud.google.com/bigquery/docs/authorized-routines#authorize_routines).
These features are in [preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-11-11

### Feature

The BigQuery [Overview page](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui#open-overview)
is now your hub for discovering tutorials, features, and resources to help you
get the most out of BigQuery. It provides guided paths for users
of all skill levels. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now use the
[interactive SQL translator](https://docs.cloud.google.com/bigquery/docs/interactive-sql-translator), the
[translation API](https://docs.cloud.google.com/bigquery/docs/api-sql-translator), and the
[batch SQL translator](https://docs.cloud.google.com/bigquery/docs/batch-sql-translator) to translate the
following SQL dialects into GoogleSQL:

* Apache Impala SQL
* GoogleSQL (BigQuery)

Impala SQL translation can be used to migrate Cloudera and Apache Hadoop SQL
workloads that use Impala as a query engine.

GoogleSQL (BigQuery) translation can be used to verify and iteratively customize
your translated SQL queries after an initial translation from an external
dialect. For example, you can apply systematic query rewrites using [YAML
configurations](https://docs.cloud.google.com/bigquery/docs/config-yaml-translation#optimize_and_improve_the_performance_of_translated_sql)
to customize and optimize your GoogleSQL queries before deploying it.

These features are in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now use [custom constraints](https://docs.cloud.google.com/bigquery/docs/custom-constraints) with an
Organization Policy to provide more granular control over specific fields for
BigQuery dataset resources. This feature is [generally available](https://docs.cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-11-10

### Feature

You can [aggregate](https://docs.cloud.google.com/bigquery/docs/data-prep-get-suggestions#aggregate)
and [deduplicate](https://docs.cloud.google.com/bigquery/docs/data-prep-get-suggestions#deduplicate)
table data with Gemini assistance in your
[BigQuery data preparations](https://docs.cloud.google.com/bigquery/docs/data-prep-introduction).
These features are [generally available](https://docs.cloud.google.com/products#product-launch-stages) (GA).

### Feature

BigQuery ML now offers the
[`AI.DETECT_ANOMALIES` function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-detect-anomalies).
Use the `AI.DETECT_ANOMALIES` function with a TimesFM model to
[detect anomalies](https://docs.cloud.google.com/bigquery/docs/anomaly-detection-overview)
in time series data, using historical data as a baseline.
This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

BigQuery ML now supports the `TimesFM 2.5`
[time series foundational model](https://docs.cloud.google.com/bigquery/docs/timesfm-model).
You can use the `TimesFM 2.5` model in the
[`AI.FORECAST`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-forecast),
[`AI.EVALUATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-evaluate),
and
[`AI.DETECT_ANOMALIES`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-detect-anomalies)
functions to achieve better forecasting accuracy and lower latency.

### Feature

Partitioning is now available for
[BigLake tables for Apache Iceberg in BigQuery](https://docs.cloud.google.com/bigquery/docs/iceberg-tables#use_partitioning).
This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-11-06

### Announcement

The research paper [ARIMA\_PLUS: Large-scale, Accurate, Automatic and
Interpretable In-Database Time Series Forecasting and Anomaly Detection in
Google BigQuery](https://arxiv.org/abs/2510.24452) is now publicly available.
This paper describes the algorithms behind the
[`ARIMA_PLUS`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-time-series)
and
[`ARIMA_PLUS_XREG`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-multivariate-time-series)
models for time series forecasting and anomaly detection, and demonstrates the
high performance, scalability, explainability, and customizability of the
models.

---
## 2025-11-05

### Feature

You can now generate [data insights](https://docs.cloud.google.com/bigquery/docs/data-insights#rest) when you
create a
[`DataScan`](https://docs.cloud.google.com/dataplex/docs/reference/rest/v1/projects.locations.dataScans)
using the Dataplex API. This feature is
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

### Feature

You can now
[generate table and column descriptions](https://docs.cloud.google.com/bigquery/docs/data-insights#generate-column-table-descriptions)
in all supported Gemini languages when you generate data insights.
This feature is
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

### Announcement

The [BigQuery Data Transfer Service for Google Ads](https://docs.cloud.google.com/bigquery/docs/google-ads-transfer) now supports [Google Ads API v21](https://developers.google.com/google-ads/api/fields/v21/overview).

### Feature

You can use the
[`MATCH_RECOGNIZE` clause](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax#match_recognize_clause)
in your SQL queries to filter and aggregate matches across rows in a table.
This feature is
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2025-11-04

### Feature

You can now use [custom organization policies with the BigQuery migration
service](https://docs.cloud.google.com/bigquery/docs/migration-custom-org-policies) to allow or deny specific
operations during a BigQuery migration to meet your organization's compliance
and security requirements. This includes an option to disable AI suggestions
during a migration. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-10-31

### Feature

We have [increased the row capacity](https://workspaceupdates.googleblog.com/2025/10/powerful-pivot-tables-connected-sheets.html)
for pivot tables backed by BigQuery in [Connected Sheets](https://docs.cloud.google.com/bigquery/docs/connected-sheets)
from 100,000 to 200,000 rows.

---
## 2025-10-30

### Feature

The
[Apache Iceberg REST catalog in BigLake metastore](https://docs.cloud.google.com/biglake/docs/blms-rest-catalog)
is now
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA) with several new features, including BigQuery catalog federation,
credential vending, and catalog management in the Google Cloud console.

---
## 2025-10-29

### Feature

You can now [group
reservations](https://docs.cloud.google.com/bigquery/docs/reservations-tasks#prioritize_idle_slots_with_reservation_groups)
together to prioritize idle slot sharing within the group. Reservations within a
reservation group share idle slots with each other before making them available
to other reservations in the project, giving you more control over slot
allocation for high-priority workloads. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-10-28

### Feature

Subscriber email logging lets you log the principal identifiers of users
who execute jobs and queries against linked datasets. You can enable
logging at the
[listing level](https://cloud.google.com/bigquery/docs/analytics-hub-manage-listings#create_a_listing)
and the
[data exchange level](https://cloud.google.com/bigquery/docs/analytics-hub-manage-exchanges#create-exchange).
The logged data is available in the `job_principal_subject` field of the
[`INFORMATION_SCHEMA.SHARED_DATASET_USAGE` view](https://docs.cloud.google.com/bigquery/docs/information-schema-shared-dataset-usage).
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages).

### Feature

The BigQuery Data Transfer Service can now transfer data from the
following data sources:

* [Facebook Ads](https://docs.cloud.google.com/bigquery/docs/facebook-ads-transfer)
* [Salesforce](https://docs.cloud.google.com/bigquery/docs/salesforce-transfer)
* [Salesforce Marketing Cloud](https://docs.cloud.google.com/bigquery/docs/sfmc-transfer)
* [ServiceNow](https://docs.cloud.google.com/bigquery/docs/servicenow-transfer)

Transfers from these data sources are now [generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2025-10-27

### Feature

You can now [use the Data Engineering Agent](https://docs.cloud.google.com/bigquery/docs/data-engineering-agent-pipelines)
to use Gemini in BigQuery to build and modify data
pipelines to ingest data into BigQuery. This feature is in
[preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

The administrative jobs explorer now includes a [job details
page](https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer#get-job-details) to help you diagnose
and troubleshoot queries. The **Performance** tab compiles query information
including the execution graph, SQL text, execution history, performance
variance, and system load during execution. You can also [compare two
jobs](https://docs.cloud.google.com/bigquery/docs/admin-jobs-explorer#compare-jobs) to identify discrepancies
and potential areas to improve query performance.

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

BigQuery now offers the following
[managed AI functions](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview#managed_ai_functions)
that use Gemini to help you filter, join, rank, and classify your data:

* [`AI.IF`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-if):
  Filter and join text or multimodal data based on a condition described in natural language.
* [`AI.SCORE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-score):
  Rate text or multimodal input to rank your data by quality, similarity, or other criteria.
* [`AI.CLASSIFY`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-classify):
  Classify text into user-defined categories.

These functions are in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now use the Apache Arrow format to
[stream data to BigQuery with the Storage Write API](https://docs.cloud.google.com/bigquery/docs/write-api#arrow-handling).
This feature is
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2025-10-23

### Feature

BigQuery is now offering
[early access](https://cloud.google.com/products/#product-launch-stages)
to conversational analytics. Conversational analytics accelerates data analysis
by enabling quick insights through natural language. Users can chat with their
BigQuery data, create custom agents, and access those agents even outside of
BigQuery. To enroll in conversational analytics early access, fill out the
[request form](https://docs.google.com/forms/d/e/1FAIpQLSe5KhRr81uUce6mKj8YrV1iFezGIydTxOcx8wUTqcBJP3e7vg/viewform).

---
## 2025-10-22

### Feature

You can now use custom constraints with Organization Policy to provide more
granular control over specific fields for some BigQuery sharing
resources. For more information, see
[Manage Sharing data exchanges and listings using custom constraints](https://docs.cloud.google.com/bigquery/docs/analytics-hub-custom-constraints).
This feature is in
[preview](https://cloud.google.com/products#product-launch-stages).

### Issue

Support for
[table parameters in table-value functions (TVFs)](https://docs.cloud.google.com/bigquery/docs/table-functions#table_parameters)
has been temporarily disabled. We are working to restore this feature as soon
as possible.

### Feature

BigQuery ML now offers a built-in
[TimesFM univariate time series forecasting model](https://docs.cloud.google.com/bigquery/docs/timesfm-model)
that implements Google Research's open source TimesFM model. You can use
BigQuery ML's built-in TimesFM model with the following functions:

* Use
  [`AI.FORECAST`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-forecast)
  to perform forecasting. This function now supports a larger context window.
* Use
  [`AI.EVALUATE`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-evaluate)
  to evaluate forecasted data against a reference time series based on
  historical data.

To try using a TimesFM model with the `AI.FORECAST` function, see
[Forecast a time series with a TimesFM univariate model](https://docs.cloud.google.com/bigquery/docs/timesfm-time-series-forecasting-tutorial).

This feature is
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

---
## 2025-10-21

### Feature

BigQuery now supports TransUnion for
[entity resolution](https://docs.cloud.google.com/bigquery/docs/entity-resolution-setup).
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2025-10-20

### Feature

You can now use [visualization cells](https://docs.cloud.google.com/bigquery/docs/create-notebooks#cells) to
automatically
[generate a visualization](https://docs.cloud.google.com/bigquery/docs/visualize-data-colab)
of any DataFrame in your notebook.
You can customize the columns, chart type, aggregations, colors , labels, and
title.

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

In BigQuery ML, you can now fully manage open models as Vertex AI endpoints.
BigQuery-managed open models offer the following benefits:

* [Manage Vertex AI resource by using SQL queries](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open#managed-resources)
* [Automatic or immediate open model undeployment](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open#managed-model-undeployment)
  to save costs
* [Customize model deployment machine types](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open#machine-type)
  or reserve open model resources by
  [using Compute Engine reservations](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open#reservation-affinity)

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-10-16

### Feature

The following features are now [generally available](https://cloud.google.com/products/#product-launch-stages) (GA) in BigQuery Studio:

* To streamline resource discovery and access, the [left Explorer
  pane](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui#explorer_panel) has been reorganized
  into three sections: Explorer, Classic Explorer, and Git repository. You can
  still use the Classic Explorer, which provides the complete resources tree.
* In the Explorer pane, you can use the [search
  feature](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui#explorer_pane) to find BigQuery
  resources in your organization. The results appear in a new tab in the
  details pane. You can use filters to narrow your search.
* You can access job histories by clicking [Job
  history](https://docs.cloud.google.com/bigquery/docs/managing-jobs) in the Explorer pane. A new tab opens
  that displays a list of job histories. BigQuery Studio no longer has a
  bottom pane for job history.
* To reduce tab proliferation, clicking a resource opens it within the same
  tab. To open the resource in a separate tab, press `Ctrl` (or
  `Command` on macOS) and click the resource. To prevent the current
  tab from getting its content replaced, double-click the tab. The name
  changes from italicized to regular font. If you still
  lose your resource, you can click tab\_recent Recent tabs in the
  details pane to find the resource.
* You can use breadcrumbs to navigate through different tabs and
  resources in the details pane.
* In the Home tab, the [What's new section](https://docs.cloud.google.com/bigquery/docs/bigquery-web-ui#welcome_tab)
  contains a list of new capabilities and changes to the BigQuery Studio.
* The notebook action bar is consolidated by default to give you more screen
  space for writing code.

### Feature

You can now access repositories by clicking Repositories in the Explorer pane.
A new tab opens that displays a list of repositories. The Explorer pane no
longer has a bottom pane for repositories. When you open a workspace in a
repository, it opens in the Git repository pane in the left pane. These
features are available in BigQuery Studio in
[preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-10-15

### Feature

You can
[visualize your geospatial query results](https://docs.cloud.google.com/bigquery/docs/geospatial-visualize)
on an interactive map in BigQuery Studio. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can use the `dbt-bigquery` adapter to run Python code that's defined in
BigQuery DataFrames. For more information, see
[Use BigQuery DataFrames in dbt](https://docs.cloud.google.com/bigquery/docs/dataframes-dbt).
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2025-10-14

### Feature

You can now use [SQL cells](https://docs.cloud.google.com/bigquery/docs/create-notebooks#cells) to write,
edit, and run SQL queries on your BigQuery data directly from your
notebooks. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

### Announcement

The BigQuery Data Transfer API (bigquerydatatransfer.googleapis.com) is now
enabled by default for every new Google Cloud project. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can now [embed natural language as comments in existing SQL to refine and
transform your code](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#generate_sql_from_a_comment).
This feature is [preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-10-09

### Feature

You can [allocate idle slots fairly](https://docs.cloud.google.com/bigquery/docs/slots#fairness) across
reservations within a single admin project. This ensures each reservation
receives an approximately equal share of available capacity. This feature is now
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Feature

You can set a [maximum slot
limit](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#predictable) for a
reservation. You can configure the maximum reservation size when creating or
updating a reservation. This feature is now [generally
available](https://cloud.google.com/products#product-launch-stages) (GA).

### Announcement

[Security, privacy, and compliance for Gemini in
BigQuery](https://docs.cloud.google.com/gemini/docs/bigquery/security-privacy-compliance) details how
customer data is protected and processed by Gemini in BigQuery.

### Changed

An updated version of the [ODBC driver for BigQuery](https://docs.cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#odbc_release_3151022) is now available.

---
## 2025-10-08

### Breaking

The [default limit of `QueryUsagePerDay`](https://docs.cloud.google.com/bigquery/quotas#query_jobs) for
on-demand pricing has changed. The default limit of all new projects is now 200
TiB. For existing projects, the default limit has been set based on your
project's usage over the last 30 days. Projects that have [custom cost
controls](https://docs.cloud.google.com/bigquery/docs/custom-quotas) configured or that use
[reservations](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management) aren't affected.
If the new limit might affect your workload, create a [custom cost
control](https://docs.cloud.google.com/bigquery/docs/custom-quotas) based on your workload needs.

### Feature

You can set [labels](https://docs.cloud.google.com/bigquery/docs/labels-intro) on reservations. These labels
can be used to organize your reservations and for billing analysis. This feature
is [generally
available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

You can [specify which reservation a query uses at
runtime](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#flexible), and [set IAM
policies directly on
reservations](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#securable). This
provides more flexibility and fine-grained control over resource management.
This feature is [generally
available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-10-07

### Announcement

As of February 25, 2025, enhancements to the [workload management
autoscaler](https://docs.cloud.google.com/bigquery/docs/slots-autoscaling-intro) that were announced on [July
31, 2024](https://docs.cloud.google.com/bigquery/docs/release-notes#July_31_2024) have rolled out to all users.
These enhancements are [generally
available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-10-06

### Feature

The [`INFORMATION_SCHEMA.SHARED_DATASET_USAGE` view](https://docs.cloud.google.com/bigquery/docs/information-schema-shared-dataset-usage#schema)
now includes the following schema fields to support usage metrics for
external tables and routines:

* `shared_resource_id`: the ID of the queried resource
* `shared_resource_type`: the type of the queried resource
* `referenced_tables`: Contains `project_id`,
  `dataset_id`, `table_id`, and `processed_bytes`
  fields of the base table.

These fields are
[generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

The BigQuery Data Transfer Service can now [transfer reporting data from Google Analytics 4](https://docs.cloud.google.com/bigquery/docs/google-analytics-4-transfer)
into BigQuery. You can also include custom reports from
Google Analytics 4 in your data transfer. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

The BigQuery Data Transfer Service can now transfer data from the
following data sources:

* [PayPal](https://docs.cloud.google.com/bigquery/docs/paypal-transfer)
* [Stripe](https://docs.cloud.google.com/bigquery/docs/stripe-transfer)

Transfers from these data sources are supported in [preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now set the priority of BigQuery jobs initiated by
Dataform workflows to run queries as interactive jobs that start
running as quickly as possible or as batch jobs with lower priority. For more
information, see
[Create a pipeline schedule](https://docs.cloud.google.com/bigquery/docs/schedule-pipelines#create-schedule)
and
[InvocationConfig](https://docs.cloud.google.com/dataform/reference/rest/v1/InvocationConfig).
This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

### Announcement

Starting March 17, 2026, the BigQuery Data Transfer Service will require the
`bigquery.datasets.setIamPolicy` and the `bigquery.datasets.getIamPolicy`
permissions on the target dataset to create or update a transfer configuration.
For more information, see [Changes to dataset-level access controls](https://docs.cloud.google.com/bigquery/docs/dataset-access-control).

---
## 2025-10-02

### Feature

You can now use the [notebook gallery](https://docs.cloud.google.com/bigquery/docs/notebooks-introduction#notebook_gallery)
in the BigQuery web UI as your central hub for discovering and using prebuilt notebook
templates. This feature is in [preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-10-01

### Feature

You can now apply
[SQL query generated in the Gemini Cloud Assist chat](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini#chat)
to the query open in your editor. This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-09-29

### Feature

To simplify access management for your Iceberg tables, you
can use [credential vending mode with the Apache Iceberg REST catalog](https://docs.cloud.google.com/bigquery/docs/blms-rest-catalog) in BigLake metastore. Credential vending removes
the need for catalog users to have direct access to Cloud Storage buckets. This
feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now create BigQuery
[non-incremental materialized views over Spanner data](https://docs.cloud.google.com/bigquery/docs/materialized-views-create#spanner)
to improve query performance by periodically caching results.
This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

BigQuery data preparation supports unnesting arrays, which expands each
array element into its own row for easier analysis. For more information, see
[Unnest arrays](https://docs.cloud.google.com/bigquery/docs/data-prep-get-suggestions#unnest-arrays).
This feature is [generally
available](https://cloud.google.com/products#product-launch-stages) (GA).

### Announcement

[History-based query optimizations](https://docs.cloud.google.com/bigquery/docs/history-based-optimizations)
are now enabled by default. If history-based optimizations have been previously
disabled, you can [re-enable history-based optimizations](https://docs.cloud.google.com/bigquery/docs/history-based-optimizations#enable-history-based-optimization)
for your project or organization.

---
## 2025-09-25

### Feature

The
[`ARRAY_FIRST`](https://cloud.google.com/bigquery/docs/reference/standard-sql/array_functions#array_first),
[`ARRAY_LAST`](https://cloud.google.com/bigquery/docs/reference/standard-sql/array_functions#array_last),
and
[`ARRAY_SLICE`](https://cloud.google.com/bigquery/docs/reference/standard-sql/array_functions#array_slice)
GoogleSQL functions are now
[generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

BigQuery [data
canvas](https://cloud.google.com/bigquery/docs/data-canvas#destination_node) now
supports destination table nodes. Destination table nodes let you persist query
results to a new or existing table. This feature is [generally
available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-09-24

### Feature

BigQuery ML now supports
[visualization of model monitoring metrics](https://cloud.google.com/bigquery/docs/model-monitoring-overview#monitoring_visualization).
This feature lets you use charts and graphs to
[analyze model monitoring function output](https://cloud.google.com/vertex-ai/docs/model-monitoring/run-monitoring-job#analyze_monitoring_job_results).
You can use metric visualization with the
[`ML.VALIDATE_DATA_SKEW`](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-validate-data-skew)
and
[`ML.VALIDATE_DATA_DRIFT`](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-validate-data-drift)
functions. This feature is
[generally available](https://cloud.google.com/products/#product-launch-stages)
(GA).

### Feature

For command-line users, BigQuery is now integrated with the Gemini CLI to provide an agentic CLI experience. Using the dedicated [Gemini CLI extensions for BigQuery](https://cloud.google.com/bigquery/docs/develop-with-gemini-cli), you can search, explore, analyze, and gain insights from your data by asking natural language questions, generating forecasts, and running contribution analysis directly from the command line. This feature is available in beta.

---
## 2025-09-22

### Feature

You can now run federated queries against [PostgreSQL dialect databases in Spanner](https://cloud.google.com/spanner/docs/reference/postgresql/overview) using [BigQuery external datasets](https://cloud.google.com/bigquery/docs/spanner-external-datasets) with GoogleSQL; this includes [cross-region federated queries](https://cloud.google.com/bigquery/docs/spanner-federated-queries#cross_region_queries). This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Libraries

### Python

#### [3.38.0](https://github.com/googleapis/python-bigquery/compare/v3.37.0...v3.38.0) (2025-09-15)

##### Features

* Add additional query stats ([#2270](https://github.com/googleapis/python-bigquery/issues/2270)) ([7b1b718](https://github.com/googleapis/python-bigquery/commit/7b1b718123afd80c0f68212946e4179bcd6db67f))

---
## 2025-09-16

### Feature

You can now [access snapshots of Apache Iceberg external tables](https://cloud.google.com/bigquery/docs/iceberg-external-tables#query_historical_data) that are retained in your Iceberg metadata by using the `FOR SYSTEM_TIME AS OF` clause. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

You can use the [`JSON_KEYS` function](https://cloud.google.com/bigquery/docs/reference/standard-sql/json_functions#json_keys) to extract unique JSON keys from a JSON expression, and you can specify a [mode](https://cloud.google.com/bigquery/docs/reference/standard-sql/json_functions#JSONPath_mode) for some JSON functions that take a JSONPath to allow more flexibility in how the path matches the JSON structure. These features are [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

[SQL code completion](https://cloud.google.com/bigquery/docs/write-sql-gemini) is now available for all BigQuery projects. To learn how to enable and activate Gemini in BigQuery features, see [Set up Gemini in BigQuery](https://cloud.google.com/gemini/docs/bigquery/set-up-gemini). This feature is available in [preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-09-15

### Feature

In the BigQuery Studio, in the Explorer pane, you can now [open saved queries in Connected Sheets](https://cloud.google.com/bigquery/docs/manage-saved-queries#open-saved-queries-in-sheets). This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

You can now enable the [BigQuery advanced runtime](https://cloud.google.com/bigquery/docs/advanced-runtime) to improve query execution time and slot usage. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).
Between September 15, 2025 and early 2026, the BigQuery advanced runtime will become the default runtime for all projects.

### Libraries

### Java

#### [2.55.0](https://github.com/googleapis/java-bigquery/compare/v2.54.2...v2.55.0) (2025-09-12)

##### Features

* **bigquery:** Add custom ExceptionHandler to BigQueryOptions ([#3937](https://github.com/googleapis/java-bigquery/issues/3937)) ([de0914d](https://github.com/googleapis/java-bigquery/commit/de0914ddbccf988294d50faf56a515e58ab3505d))

##### Dependencies

* Update dependency com.google.cloud:google-cloud-bigquerystorage-bom to v3.17.0 ([#3954](https://github.com/googleapis/java-bigquery/issues/3954)) ([e73deed](https://github.com/googleapis/java-bigquery/commit/e73deed9c68a45023d02b40144c304329d6b5829))
* Update dependency com.google.cloud:sdk-platform-java-config to v3.52.1 ([#3952](https://github.com/googleapis/java-bigquery/issues/3952)) ([79b7557](https://github.com/googleapis/java-bigquery/commit/79b7557501d318fd92b90a681036fe6a1aa1bac4))

### Libraries

### Python

#### [3.37.0](https://github.com/googleapis/python-bigquery/compare/v3.36.0...v3.37.0) (2025-09-08)

##### Features

* Updates to fastpath query execution ([#2268](https://github.com/googleapis/python-bigquery/issues/2268)) ([ef2740a](https://github.com/googleapis/python-bigquery/commit/ef2740a158199633b5543a7b6eb19587580792cd))

##### Bug Fixes

* Remove deepcopy while setting properties for \_QueryResults ([#2280](https://github.com/googleapis/python-bigquery/issues/2280)) ([33ea296](https://github.com/googleapis/python-bigquery/commit/33ea29616c06a2e2a106a785d216e784737ae386))

##### Documentation

* Clarify that the presence of `XyzJob.errors` doesn't necessarily mean that the job has not completed or was unsuccessful ([#2278](https://github.com/googleapis/python-bigquery/issues/2278)) ([6e88d7d](https://github.com/googleapis/python-bigquery/commit/6e88d7dbe42ebfc35986da665d656b49ac481db4))
* Clarify the api\_method arg for client.query() ([#2277](https://github.com/googleapis/python-bigquery/issues/2277)) ([8a13c12](https://github.com/googleapis/python-bigquery/commit/8a13c12905ffcb3dbb6086a61df37556f0c2cd31))

---
## 2025-09-11

### Feature

Use the [BigQuery migration assessment for Informatica](https://cloud.google.com/bigquery/docs/migration-assessment) to assess the complexity of migrating data from your Informatica platform to BigQuery. This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

Gemini now recommends natural language prompts for you in the [SQL generation tool](https://cloud.google.com/bigquery/docs/write-sql-gemini#generate_a_sql_query). This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

When you use the [Data Science Agent](https://cloud.google.com/bigquery/docs/colab-data-science-agent) in BigQuery, you can now use the Apache Spark or PySpark keywords in your prompt. The Data Science Agent is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-09-10

### Feature

You can [load files from Cloud Storage in BigQuery data preparations](https://cloud.google.com/bigquery/docs/data-prep-get-suggestions#create-new-from-gcs). This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-09-09

### Feature

The [batch](https://cloud.google.com/bigquery/docs/batch-sql-translator) and [interactive translators](https://cloud.google.com/bigquery/docs/interactive-sql-translator) now caches your metadata, which can improve latency when you run a SQL translation. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Changed

You can now perform [supervised tuning](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model#supervised_tuning) on a BigQuery ML [remote model](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model) based on a Vertex AI `gemini-2.5-pro` or `gemini-2.5-flash-lite` model.

### Feature

You can configure reusable, default Cloud resource connections in a project. [Default connections](https://cloud.google.com/bigquery/docs/default-connections) are [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-09-08

### Feature

You can now add tables and views as tasks to BigQuery pipelines. For more information, see [Add a pipeline task](https://cloud.google.com/bigquery/docs/create-pipelines#add_a_pipeline_task). This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

When you use the [Data Science Agent](https://cloud.google.com/bigquery/docs/colab-data-science-agent) in BigQuery, you can now use the `@` symbol to search for BigQuery tables in your project, and you can use the `+` symbol to search for files to upload. The Data Science Agent is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now include [table parameters](https://cloud.google.com/bigquery/docs/table-functions#table_parameters) when you create a table-valued function (TVF). This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-09-03

### Feature

BigQuery now supports [soft failover](https://cloud.google.com/bigquery/docs/managed-disaster-recovery) with managed disaster recovery. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

You can [flatten records](https://cloud.google.com/bigquery/docs/data-prep-get-suggestions#flatten-records) in [BigQuery data preparation](https://cloud.google.com/bigquery/docs/data-prep-introduction) with a single operation. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

The `INFORMATION_SCHEMA.RESERVATIONS_TIMELINE` view now includes the [`per_second_details` schema field](https://cloud.google.com/bigquery/docs/information-schema-reservation-timeline#schema). This new field provides information regarding reservation capacity and usage on a per-second basis, and also includes details on autoscale utilization. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-09-02

### Feature

You can now create a [remote model based on an open embedding model from Vertex Model Garden or Hugging Face that is deployed to Vertex AI](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-open). Options include E5 Embedding and other leading open embedding generation models. You can then use the [`ML.GENERATE_EMBEDDING` function](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-embedding) with this remote model to generate embeddings.

Try this feature with the [Generate text embeddings by using an open model and the `ML.GENERATE_EMBEDDING` function](https://cloud.google.com/bigquery/docs/generate-text-embedding-tutorial-open-models) tutorial.

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now create a [remote model](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model) based on the Vertex AI `gemini-embedding-001` model. You can then use the [`ML.GENERATE_EMBEDDING` function](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-embedding) with this remote model to generate embeddings. This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now reference BigQuery ML and DataFrames in your [prompts](https://cloud.google.com/bigquery/docs/colab-data-science-agent#sample-prompts) when you use the [Data Science Agent](https://cloud.google.com/bigquery/docs/colab-data-science-agent) in a BigQuery notebook. The Data Science Agent is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

You can now configure listings for multiple regions for shared datasets and linked dataset replicas in BigQuery sharing. For more information, see [Create a listing](https://cloud.google.com/bigquery/docs/analytics-hub-manage-listings#create_a_listing). This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now enable the automatic selection of a processing location in your pipeline configurations. For more information, see [Create pipelines](https://cloud.google.com/bigquery/docs/create-pipelines). This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-09-01

### Libraries

### Go

#### [1.70.0](https://github.com/googleapis/google-cloud-go/compare/bigquery/v1.69.0...bigquery/v1.70.0) (2025-08-28)

##### Features

* **bigquery/reservation:** Add Reservation.max\_slots field to Reservation proto, indicating the total max number of slots this reservation can use up to ([f1de706](https://github.com/googleapis/google-cloud-go/commit/f1de7062db662aa6dfbf1e8cd2f0ac5df678e76d))
* **bigquery/reservation:** Add Reservation.scaling\_mode field and its corresponding enum message ScalingMode. This field should be used together with Reservation.max\_slots ([f1de706](https://github.com/googleapis/google-cloud-go/commit/f1de7062db662aa6dfbf1e8cd2f0ac5df678e76d))
* **bigquery/storage/managedwriter:** Allow overriding proto conversion mapping ([#12579](https://github.com/googleapis/google-cloud-go/issues/12579)) ([ce9d29b](https://github.com/googleapis/google-cloud-go/commit/ce9d29bf2ca22877c64c9eea5b5c6489de141cc5)), refs [#12578](https://github.com/googleapis/google-cloud-go/issues/12578)
* **bigquery:** Add load/extract job completion ratio ([#12471](https://github.com/googleapis/google-cloud-go/issues/12471)) ([3dab483](https://github.com/googleapis/google-cloud-go/commit/3dab483ad579c65ce520d6d9a2f8ad738ad68c9c))
* **bigquery:** Load job and external table opts for custom time format, null markers and source column match ([#12470](https://github.com/googleapis/google-cloud-go/issues/12470)) ([67b0320](https://github.com/googleapis/google-cloud-go/commit/67b0320a54be1ba7bc64eeee47a9afff14faac5f))

### Libraries

### Java

#### [2.54.2](https://github.com/googleapis/java-bigquery/compare/v2.54.1...v2.54.2) (2025-08-26)

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.52.0 ([#3939](https://github.com/googleapis/java-bigquery/issues/3939)) ([794bf83](https://github.com/googleapis/java-bigquery/commit/794bf83e84efc0712638bebde5158777b9c89397))

---
## 2025-08-28

### Feature

For additional layers of security and control, you can now use query templates to predefine and limit the queries that can be run in data clean rooms. For more information, see [Use query templates](https://cloud.google.com/bigquery/docs/query-templates). This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-08-26

### Feature

You can [deduplicate table data](https://cloud.google.com/bigquery/docs/data-prep-get-suggestions#deduplicate) with Gemini assistance in your [BigQuery data preparations](https://cloud.google.com/bigquery/docs/data-prep-introduction). Deduplication is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-08-25

### Feature

You can use the [`ST_REGIONSTATS` geography function](https://cloud.google.com/bigquery/docs/reference/standard-sql/geography_functions#st_regionstats) to combine raster data using Earth Engine with your vector data stored in BigQuery. For more information, see [Work with raster data](https://cloud.google.com/bigquery/docs/raster-data) and try the tutorial that shows you how to [use raster data to analyze global temperature](https://cloud.google.com/bigquery/docs/raster-tutorial-weather). This feature is [generally available](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now use data insights to have Gemini [generate table and column descriptions from table metadata](https://cloud.google.com/bigquery/docs/data-insights). This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Libraries

### Python

#### [3.36.0](https://github.com/googleapis/python-bigquery/compare/v3.35.1...v3.36.0) (2025-08-20)

##### Features

* Add created/started/ended properties to RowIterator. ([#2260](https://github.com/googleapis/python-bigquery/issues/2260)) ([0a95b24](https://github.com/googleapis/python-bigquery/commit/0a95b24192395cc3ccf801aa9bc318999873a2bf))
* Retry query jobs if `jobBackendError` or `jobInternalError` are encountered ([#2256](https://github.com/googleapis/python-bigquery/issues/2256)) ([3deff1d](https://github.com/googleapis/python-bigquery/commit/3deff1d963980800e8b79fa3aaf5b712d4fd5062))

##### Documentation

* Add a TROUBLESHOOTING.md file with tips for logging ([#2262](https://github.com/googleapis/python-bigquery/issues/2262)) ([b684832](https://github.com/googleapis/python-bigquery/commit/b68483227693ea68f6b12eacca2be1803cffb1d1))
* Update README to break infinite redirect loop ([#2254](https://github.com/googleapis/python-bigquery/issues/2254)) ([8f03166](https://github.com/googleapis/python-bigquery/commit/8f031666114a826da2ad965f8ecd4727466cb480))

---
## 2025-08-22

### Feature

Multi-statement transactions are now available for [BigLake Iceberg tables in BigQuery](https://cloud.google.com/bigquery/docs/iceberg-tables#use_multi-statement_transactions). This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-08-21

### Announcement

Starting September 25, 2025, the BigQuery Data Transfer Service for third-party SAAS and database connectors will update to a consumption-based pricing model. With this new pricing model, you will be charged based on the compute resources consumed by your data transfers, measured in slot-hours. For more information, see [Data Transfer Service pricing](https://cloud.google.com/bigquery/pricing#section-5). This pricing update applies to the following third-party connectors when they are [generally available (GA)](https://cloud.google.com/products#product-launch-stages):

* [Facebook Ads](https://cloud.google.com/bigquery/docs/facebook-ads-transfer)
* [MySQL](https://cloud.google.com/bigquery/docs/mysql-transfer)
* [Oracle](https://cloud.google.com/bigquery/docs/oracle-transfer)
* [PostgreSQL](https://cloud.google.com/bigquery/docs/postgresql-transfer)
* [Salesforce](https://cloud.google.com/bigquery/docs/salesforce-transfer)
* [Salesforce Marketing Cloud](https://cloud.google.com/bigquery/docs/sfmc-transfer)
* [ServiceNow](https://cloud.google.com/bigquery/docs/servicenow-transfer)
* Other third-party connectors planned for future releases

---
## 2025-08-18

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Java

### Changes for [google-cloud-bigquery](https://github.com/googleapis/java-bigquery)

#### [2.54.1](https://github.com/googleapis/java-bigquery/compare/v2.54.0...v2.54.1) (2025-08-13)

##### Bug Fixes

* Adapt graalvm config to arrow update ([#3928](https://github.com/googleapis/java-bigquery/issues/3928)) ([ecfabc4](https://github.com/googleapis/java-bigquery/commit/ecfabc4b70922d0e697699ec5508a7328cadacf8))

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.51.0 ([#3924](https://github.com/googleapis/java-bigquery/issues/3924)) ([cb66be5](https://github.com/googleapis/java-bigquery/commit/cb66be596d1bfd0a5aed75f5a0e36d80269c7f6a))

### Feature

In the BigQuery console, you can now use the **Reference** panel to do the following:

* In the query editor, you can use the [Reference panel](https://cloud.google.com/bigquery/docs/running-queries#use-reference-panel) to preview the schema details of tables, snapshots, views, and materialized views, or open these resources in a new tab. You can also use the panel to construct new queries or edit existing queries by inserting query snippets or field names.
* In the notebook editor, you can use the [Reference panel](https://cloud.google.com/bigquery/docs/create-notebooks#create-notebook-console) to preview the schema details of tables, snapshots, views, or materialized views, or open these resources in a new tab.

This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

When you use the Data Science Agent in BigQuery, you can now use the [table selector](https://cloud.google.com/bigquery/docs/colab-data-science-agent#analyze-table) to choose one or more BigQuery tables to analyze. The Data Science Agent is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-08-14

### Feature

You can now [visualize your geospatial query results](https://cloud.google.com/bigquery/docs/geospatial-visualize) on an interactive map in BigQuery studio. This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can use [cross region federated queries](https://cloud.google.com/bigquery/docs/spanner-federated-queries#cross_region_queries) to query Spanner tables from regions other than the source BigQuery region. These cross region queries incur additional [Spanner network egress charges](https://cloud.google.com/spanner/pricing#network). This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-08-13

### Feature

You can aggregate table data with Gemini assistance in your [BigQuery data preparations](https://cloud.google.com/bigquery/docs/data-prep-get-suggestions). Aggregations in data preparations are in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-08-12

### Feature

You can now [save query results to Cloud Storage](https://cloud.google.com/bigquery/docs/export-file#saving-query-results-to-cloud-storage). This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-08-11

### Feature

BigQuery [resource utilization charts](https://cloud.google.com/bigquery/docs/admin-resource-charts#view-resource-utilization) are [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Feature

You can now use [`WITH` expressions](https://cloud.google.com/bigquery/docs/reference/standard-sql/operators#with_expression) in your GoogleSQL queries to create temporary variables. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Feature

You can now use [chained function call syntax](https://cloud.google.com/bigquery/docs/reference/standard-sql/functions-reference#chained-function-calls) in GoogleSQL to make deeply nested function calls easier to read. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Changed

BigQuery data preparations are now represented in the SQLX format and in the pipe query syntax to simplify the CI/CD code review process. For more information, see [Manage data preparations](https://cloud.google.com/bigquery/docs/manage-data-preparations).

---
## 2025-08-06

### Feature

Enabling the advanced runtime now includes [short query optimizations](https://cloud.google.com/bigquery/docs/advanced-runtime#short_query_optimizations). This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-08-04

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Java

### Changes for [google-cloud-bigquery](https://github.com/googleapis/java-bigquery)

#### [2.54.0](https://github.com/googleapis/java-bigquery/compare/v2.53.0...v2.54.0) (2025-07-31)

##### Features

* **bigquery:** Add OpenTelemetry Samples ([#3899](https://github.com/googleapis/java-bigquery/issues/3899)) ([e3d9ed9](https://github.com/googleapis/java-bigquery/commit/e3d9ed92ca5d9b58b5747960d74f895ed8733ebf))
* **bigquery:** Add otel metrics to request headers ([#3900](https://github.com/googleapis/java-bigquery/issues/3900)) ([4071e4c](https://github.com/googleapis/java-bigquery/commit/4071e4cb2547b236183fd4fbb92c73f074cf2fa0))

##### Dependencies

* update dependency com.google.cloud:google-cloud-bigquerystorage-bom to v3.16.1 (#3912) (https://github.com/googleapis/java-bigquery/commit/bb6f6dcb90b1ddf72e630c4dc64737cf2c2ebd2e)
* Update dependency com.google.api.grpc:proto-google-cloud-bigqueryconnection-v1 to v2.70.0 ([#3890](https://github.com/googleapis/java-bigquery/issues/3890)) ([84207e2](https://github.com/googleapis/java-bigquery/commit/84207e297eec75bcb4f1cc1b64423d7c2ddd6c30))
* Update dependency com.google.apis:google-api-services-bigquery to v2-rev20250706-2.0.0 ([#3910](https://github.com/googleapis/java-bigquery/issues/3910)) ([ae5c971](https://github.com/googleapis/java-bigquery/commit/ae5c97146c7076e90c000fd98b797ec8e08a9cd8))
* Update dependency com.google.cloud:sdk-platform-java-config to v3.50.2 ([#3901](https://github.com/googleapis/java-bigquery/issues/3901)) ([8205623](https://github.com/googleapis/java-bigquery/commit/82056237f194a6c99ec4fb3a4315023efdedff1b))
* Update dependency io.opentelemetry:opentelemetry-api to v1.52.0 ([#3902](https://github.com/googleapis/java-bigquery/issues/3902)) ([772407b](https://github.com/googleapis/java-bigquery/commit/772407b12f4da005f79eafc944d4c53f0eec5c27))
* Update dependency io.opentelemetry:opentelemetry-bom to v1.52.0 ([#3903](https://github.com/googleapis/java-bigquery/issues/3903)) ([509a6fc](https://github.com/googleapis/java-bigquery/commit/509a6fc0bb7e7a101bf0d4334a3ff1adde2cab09))
* Update dependency io.opentelemetry:opentelemetry-context to v1.52.0 ([#3904](https://github.com/googleapis/java-bigquery/issues/3904)) ([96c1bae](https://github.com/googleapis/java-bigquery/commit/96c1bae0fcdfdfc2dbb25dcae5007c5d02111a8c))
* Update dependency io.opentelemetry:opentelemetry-exporter-logging to v1.52.0 ([#3905](https://github.com/googleapis/java-bigquery/issues/3905)) ([28ee4c9](https://github.com/googleapis/java-bigquery/commit/28ee4c941b99b1fe3803aefbe7a8ae57100d76cb))

### Feature

You can now use the new [Data Science Agent (DSA)](https://cloud.google.com/bigquery/docs/colab-data-science-agent) for Colab Enterprise and BigQuery to automate exploratory data analysis, perform
machine learning tasks, and deliver insights all within a
Colab Enterprise notebook. This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-07-31

### Feature

You can manage data profile scans and data quality scans across your project by using the **Metadata curation** page in the Google Cloud console. For more information, see [Profile your data](https://cloud.google.com/bigquery/docs/data-profile-scan) and [Scan for data quality issues](https://cloud.google.com/bigquery/docs/data-quality-scan). This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Changed

BigQuery ML has improved throughput by more than 100x for the following
generative AI functions:

* [`ML.GENERATE_TEXT`](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-text)
* [`AI.GENERATE_TABLE`](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-table)
* [`AI.GENERATE`](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate)
* [`AI.GENERATE_BOOL`](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-bool)
* [`AI.GENERATE_DOUBLE`](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-double)
* [`AI.GENERATE_INT`](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-int)

Actual performance varies based on the number of input and output tokens in the
request, but a typical 6-hour job can now process millions of rows. For more
information, see
[Generative AI functions](https://cloud.google.com/bigquery/quotas#generative_ai_functions).

### Changed

BigQuery ML now can automatically detect model quota increases in Vertex AI, and automatically adjusts the quota for any BigQuery ML functions that use those models. You no longer need to email the BigQuery ML team to increase model quota.

### Feature

You can now use [continuous queries](https://cloud.google.com/bigquery/docs/continuous-queries-introduction) to [export BigQuery data to Spanner in real time](https://cloud.google.com/bigquery/docs/export-to-spanner). This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-07-30

### Announcement

The Gemini for Google Cloud API (cloudaicompanion.googleapis.com) is now enabled by default for most BigQuery projects. Exceptions include projects where customers have opted out, and those linked to accounts based in EMEA regions including [BigQuery Europe, Middle East, and Africa regions](https://cloud.google.com/bigquery/docs/locations#supported_locations).

---
## 2025-07-28

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Node.js

### Changes for [@google-cloud/bigquery](https://github.com/googleapis/nodejs-bigquery)

#### [8.1.1](https://github.com/googleapis/nodejs-bigquery/compare/v8.1.0...v8.1.1) (2025-07-23)

##### Bug Fixes

* Remove `is` package as dependency ([#1500](https://github.com/googleapis/nodejs-bigquery/issues/1500)) ([926c9f8](https://github.com/googleapis/nodejs-bigquery/commit/926c9f879521f0c06ab4f96b0b86e426aff3543c))

### Python

### Changes for [google-cloud-bigquery](https://github.com/googleapis/python-bigquery)

#### [3.35.1](https://github.com/googleapis/python-bigquery/compare/v3.35.0...v3.35.1) (2025-07-21)

##### Documentation

* Specify the inherited-members directive for job classes ([#2244](https://github.com/googleapis/python-bigquery/issues/2244)) ([d207f65](https://github.com/googleapis/python-bigquery/commit/d207f6539b7a4c248a5de5719d7f384abbe20abe))

### Feature

You can now associate [data policies directly on columns](https://cloud.google.com/bigquery/docs/column-data-masking#data-policies-on-column). This feature enables direct database administration for controlling access and applying masking and transformation rules at the column level. This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-07-22

### Feature

You can now use the
[`VECTOR_INDEX.STATISTICS` function](https://cloud.google.com/bigquery/docs/reference/standard-sql/vectorindex_functions#vector_indexstatistics) to calculate how much an indexed table's data has drifted between when a
vector index was created and the present. If table data has changed enough
to require a [vector index rebuild](https://cloud.google.com/bigquery/docs/vector-index#rebuild_a_vector_index), you can use the
[`ALTER VECTOR INDEX REBUILD` statement](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_vector_index_rebuild_statement)
to rebuild the vector index. This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

[Access Transparency](https://cloud.google.com/assured-workloads/access-transparency/docs/supported-services) supports [BigQuery data preparation](https://cloud.google.com/bigquery/docs/data-prep-introduction) in the [GA](https://cloud.google.com/products#product-launch-stages) stage.

### Feature

The [`CREATE EXTERNAL TABLE`](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_external_table_statement) and [`LOAD DATA`](https://cloud.google.com/bigquery/docs/reference/standard-sql/load-statements) statements now support the following options in [Preview](https://cloud.google.com/products#product-launch-stages):

* `null_markers`: define the strings that represent `NULL` values in CSV files.
* `source_column_match`: specify how loaded columns are matched to the schema. You can match columns by position or by name.

### Feature

You can now use the [`MATCH_RECOGNIZE` clause](https://cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax#match_recognize_clause) in your SQL queries to filter and aggregate matches across rows in a table. This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-07-21

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Java

### Changes for [google-cloud-bigquery](https://github.com/googleapis/java-bigquery)

#### [2.53.0](https://github.com/googleapis/java-bigquery/compare/v2.52.0...v2.53.0) (2025-07-14)

##### Features

* **bigquery:** Add OpenTelemetry support to BigQuery rpcs ([#3860](https://github.com/googleapis/java-bigquery/issues/3860)) ([e2d23c1](https://github.com/googleapis/java-bigquery/commit/e2d23c1b15f2c48a4113f82b920f5c29c4b5dfea))
* **bigquery:** Add support for custom timezones and timestamps ([#3859](https://github.com/googleapis/java-bigquery/issues/3859)) ([e5467c9](https://github.com/googleapis/java-bigquery/commit/e5467c917c63ac066edcbcd902cc2093a39971a3))
* Next release from main branch is 2.53.0 ([#3879](https://github.com/googleapis/java-bigquery/issues/3879)) ([c47a062](https://github.com/googleapis/java-bigquery/commit/c47a062136fea4de91190cafb1f11bac6abbbe3a))

##### Bug Fixes

* Load jobs preserve ascii control characters configuration ([#3876](https://github.com/googleapis/java-bigquery/issues/3876)) ([5cfdf85](https://github.com/googleapis/java-bigquery/commit/5cfdf855fa0cf206660fd89743cbaabf3afa75a3))

##### Dependencies

* Update dependency com.google.api.grpc:proto-google-cloud-bigqueryconnection-v1 to v2.69.0 ([#3870](https://github.com/googleapis/java-bigquery/issues/3870)) ([a7f1007](https://github.com/googleapis/java-bigquery/commit/a7f1007b5242da2c0adebbb309a908d7d4db5974))
* Update dependency com.google.apis:google-api-services-bigquery to v2-rev20250615-2.0.0 ([#3872](https://github.com/googleapis/java-bigquery/issues/3872)) ([f081589](https://github.com/googleapis/java-bigquery/commit/f08158955b7fec3c2ced6332b6e4d76cc13f2e90))
* Update dependency com.google.cloud:sdk-platform-java-config to v3.50.1 ([#3878](https://github.com/googleapis/java-bigquery/issues/3878)) ([0e971b8](https://github.com/googleapis/java-bigquery/commit/0e971b8ace013caa31b8a02a21038e94bebae2a5))

##### Documentation

* Update maven format command ([#3877](https://github.com/googleapis/java-bigquery/issues/3877)) ([d2918da](https://github.com/googleapis/java-bigquery/commit/d2918da844cd20ca1602c6fcf9fa1df685f261fc))

### Python

### Changes for [google-cloud-bigquery](https://github.com/googleapis/python-bigquery)

#### [3.35.0](https://github.com/googleapis/python-bigquery/compare/v3.34.0...v3.35.0) (2025-07-15)

##### Features

* Add null\_markers property to LoadJobConfig and CSVOptions ([#2239](https://github.com/googleapis/python-bigquery/issues/2239)) ([289446d](https://github.com/googleapis/python-bigquery/commit/289446dd8c356d11a0b63b8e6275629b1ae5dc08))
* Add total slot ms to RowIterator ([#2233](https://github.com/googleapis/python-bigquery/issues/2233)) ([d44bf02](https://github.com/googleapis/python-bigquery/commit/d44bf0231e6e96369e4e03667a3f96618fb664e2))
* Add UpdateMode to update\_dataset ([#2204](https://github.com/googleapis/python-bigquery/issues/2204)) ([eb9c2af](https://github.com/googleapis/python-bigquery/commit/eb9c2aff242c5107f968bbd8b6a9d30cecc877f6))
* Adds dataset\_view parameter to get\_dataset method ([#2198](https://github.com/googleapis/python-bigquery/issues/2198)) ([28a5750](https://github.com/googleapis/python-bigquery/commit/28a5750d455f0381548df6f9b1f7661823837d81))
* Adds date\_format to load job and external config ([#2231](https://github.com/googleapis/python-bigquery/issues/2231)) ([7d31828](https://github.com/googleapis/python-bigquery/commit/7d3182802deccfceb0646b87fc8d12275d0a569b))
* Adds datetime\_format as an option ([#2236](https://github.com/googleapis/python-bigquery/issues/2236)) ([54d3dc6](https://github.com/googleapis/python-bigquery/commit/54d3dc66244d50a031e3c80d43d372d2743ecbc3))
* Adds source\_column\_match and associated tests ([#2227](https://github.com/googleapis/python-bigquery/issues/2227)) ([6d5d236](https://github.com/googleapis/python-bigquery/commit/6d5d23685cd457d85955356705c1101e9ec3cdcd))
* Adds time\_format and timestamp\_format and associated tests ([#2238](https://github.com/googleapis/python-bigquery/issues/2238)) ([371ad29](https://github.com/googleapis/python-bigquery/commit/371ad292df537278767dba71d81822ed57dd8e7d))
* Adds time\_zone to external config and load job ([#2229](https://github.com/googleapis/python-bigquery/issues/2229)) ([b2300d0](https://github.com/googleapis/python-bigquery/commit/b2300d032843512b7e4a5703377632fe60ef3f8d))

##### Bug Fixes

* Adds magics.context.project to eliminate issues with unit tests … ([#2228](https://github.com/googleapis/python-bigquery/issues/2228)) ([27ff3a8](https://github.com/googleapis/python-bigquery/commit/27ff3a89a5f97305fa3ff673aa9183baa7df200f))
* Fix rows returned when both start\_index and page\_size are provided ([#2181](https://github.com/googleapis/python-bigquery/issues/2181)) ([45643a2](https://github.com/googleapis/python-bigquery/commit/45643a2e20ce5d503118522dd195aeca00dec3bc))
* Make AccessEntry equality consistent with from\_api\_repr ([#2218](https://github.com/googleapis/python-bigquery/issues/2218)) ([4941de4](https://github.com/googleapis/python-bigquery/commit/4941de441cb32cabeb55ec0320f305fb62551155))
* Update type hints for various BigQuery files ([#2206](https://github.com/googleapis/python-bigquery/issues/2206)) ([b863291](https://github.com/googleapis/python-bigquery/commit/b86329188ba35e61871db82ae1d95d2a576eed1b))

##### Documentation

* Improve clarity of "Output Only" fields in Dataset class ([#2201](https://github.com/googleapis/python-bigquery/issues/2201)) ([bd5aba8](https://github.com/googleapis/python-bigquery/commit/bd5aba8ba40c2f35fb672a68eed11d6baedb304f))

### Feature

You can now use the [`DISTINCT` pipe operator](https://cloud.google.com/bigquery/docs/reference/standard-sql/pipe-syntax#distinct_pipe_operator) to select distinct rows from a table in your pipe syntax queries. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-07-17

### Feature

You can now use the [`WITH` pipe operator](https://cloud.google.com/bigquery/docs/reference/standard-sql/pipe-syntax#with_pipe_operator) to define common table expressions in your pipe syntax queries. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Feature

You can now use [named windows](https://cloud.google.com/bigquery/docs/reference/standard-sql/pipe-syntax#select_pipe_operator) in your pipe syntax queries. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-07-16

### Feature

You can now add comments to [notebooks](https://cloud.google.com/bigquery/docs/create-notebooks#create-notebook-console), [data canvases](https://cloud.google.com/bigquery/docs/data-canvas#work-with-data-canvas), [data preparation files](https://cloud.google.com/bigquery/docs/data-prep-get-suggestions#open-data-prep-editor), or [saved queries](https://cloud.google.com/bigquery/docs/work-with-saved-queries#create_saved_queries). You can also reply to existing comments or get a link to them. This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now create [BigQuery ML models by using the
Google Cloud console user interface](https://cloud.google.com/bigquery/docs/create-machine-learning-model-console). This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-07-15

### Feature

You can now [commercialize your BigQuery sharing listings on Google Cloud Marketplace](https://cloud.google.com/bigquery/docs/analytics-hub-cloud-marketplace). This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

You can flatten [JSON columns](https://cloud.google.com/bigquery/docs/data-prep-get-suggestions#flatten-json) in BigQuery data preparation with a single operation. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-07-08

### Announcement

Starting August 1, 2025, GoogleSQL will become the default dialect for queries run from the command line interface (CLI) or API. To use LegacySQL, you will need to explicitly specify it in your requests or [set the configuration setting](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_project_set_options_statement) `default_sql_dialect_option` to `'default_legacy_sql'` at the project or organization level.

---
## 2025-07-07

### Feature

You can now use your Google Account user credentials to authorize the execution of a data preparation in development. For more information, see
[Manually run a data preparation in development](https://cloud.google.com/bigquery/docs/orchestrate-data-preparations#run-undeployed-manually). This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-07-01

### Feature

You can now [update a Cloud KMS encryption key](https://cloud.google.com/bigquery/docs/customer-managed-encryption#key_rotation) by updating the table with the same key. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

You can use the [`@@location` system variable](https://cloud.google.com/bigquery/docs/reference/system-variables) to set the location in which to run a query. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

BigQuery now supports the following Apache Hadoop migration features in [Preview](https://cloud.google.com/products#product-launch-stages):

* [Use the `dwh-migration-dumper` tool to migrate the metadata](https://cloud.google.com/bigquery/docs/hadoop-metadata) necessary for a Hadoop permissions and data migration.
* [Migrate permissions from Apache Hadoop, Apache Hive, and Ranger HDFS](https://cloud.google.com/bigquery/docs/hadoop-permissions-migration) to BigQuery.
* [Migrate tables from a HDFS data lake](https://cloud.google.com/bigquery/docs/hdfs-data-lake-transfer) to Google Cloud.

---
## 2025-06-30

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Java

### Changes for [google-cloud-bigquery](https://github.com/googleapis/java-bigquery)

#### [2.52.0](https://github.com/googleapis/java-bigquery/compare/v2.51.0...v2.52.0) (2025-06-25)

##### Features

* **bigquery:** Integrate Otel in client lib ([#3747](https://github.com/googleapis/java-bigquery/issues/3747)) ([6e3e07a](https://github.com/googleapis/java-bigquery/commit/6e3e07a22b8397e1e9d5b567589e44abc55961f2))
* **bigquery:** Integrate Otel into retries, jobs, and more ([#3842](https://github.com/googleapis/java-bigquery/issues/3842)) ([4b28c47](https://github.com/googleapis/java-bigquery/commit/4b28c479c1bc22326c8d2501354fb86ec2ce1744))

##### Bug Fixes

* **bigquery:** Add MY\_VIEW\_DATASET\_NAME*TEST* to resource clean up sample ([#3838](https://github.com/googleapis/java-bigquery/issues/3838)) ([b1962a7](https://github.com/googleapis/java-bigquery/commit/b1962a7f0084ee4c3e248266b50406cf575cd657))

##### Dependencies

* Remove version declaration of open-telemetry-bom ([#3855](https://github.com/googleapis/java-bigquery/issues/3855)) ([6f9f77d](https://github.com/googleapis/java-bigquery/commit/6f9f77d47596b00b7317c8a0d4a10c3d849ad57b))
* Update dependency com.google.api.grpc:proto-google-cloud-bigqueryconnection-v1 to v2.66.0 ([#3835](https://github.com/googleapis/java-bigquery/issues/3835)) ([69be5e7](https://github.com/googleapis/java-bigquery/commit/69be5e7345fb8ca69d633d9dc99cf6c15fa5227b))
* Update dependency com.google.api.grpc:proto-google-cloud-bigqueryconnection-v1 to v2.68.0 ([#3858](https://github.com/googleapis/java-bigquery/issues/3858)) ([d4ca353](https://github.com/googleapis/java-bigquery/commit/d4ca3535f54f3282aec133337103bbfa2c9a3653))
* Update dependency com.google.cloud:sdk-platform-java-config to v3.49.2 ([#3853](https://github.com/googleapis/java-bigquery/issues/3853)) ([cf864df](https://github.com/googleapis/java-bigquery/commit/cf864df739bbb820e99999b7c1592a3635fea4ec))
* Update dependency com.google.cloud:sdk-platform-java-config to v3.50.0 ([#3861](https://github.com/googleapis/java-bigquery/issues/3861)) ([eb26dee](https://github.com/googleapis/java-bigquery/commit/eb26deee37119389aee3962eea5ad67d63f26c70))
* Update dependency io.opentelemetry:opentelemetry-bom to v1.51.0 ([#3840](https://github.com/googleapis/java-bigquery/issues/3840)) ([51321c2](https://github.com/googleapis/java-bigquery/commit/51321c22778fd41134cc0cdfc70bdc47f05883f1))
* Update ossf/scorecard-action action to v2.4.2 ([#3810](https://github.com/googleapis/java-bigquery/issues/3810)) ([414f61d](https://github.com/googleapis/java-bigquery/commit/414f61d7efcfa568c1446bd41945d7a8e2450649))

### Feature

You can now [create and manage scheduled notebooks](https://cloud.google.com/bigquery/docs/orchestrate-notebooks) using the **Schedule details** pane in BigQuery Studio. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-06-26

### Feature

You can now use the
use the `PARTITION BY` clause of the
[`CREATE VECTOR INDEX` statement](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_vector_index_statement) to [partition TreeAH vector indexes](https://cloud.google.com/bigquery/docs/vector-index#partitions). Partitioning enables partition pruning and can decrease I/O costs. This feature is in [preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

[BigQuery search indexes](https://cloud.google.com/bigquery/docs/search-intro) provide free index management until your organization reaches the [limit](https://cloud.google.com/bigquery/quotas#index_limits) in a given region. You can now use the [`INFORMATION_SCHEMA.SEARCH_INDEXES_BY_ORGANIZATION` view](https://cloud.google.com/bigquery/docs/information-schema-indexes-by-organization) to understand your current consumption towards that limit, broken down by projects and tables. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-06-23

### Feature

You can now use the [Apache Iceberg REST catalog in BigLake metastore](https://cloud.google.com/bigquery/docs/blms-rest-catalog) to create interoperability between your query engines by allowing your open source engines to access Iceberg data in Cloud Storage. This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

Colab Enterprise notebooks in BigQuery let you do the following in [Preview](https://cloud.google.com/products/#product-launch-stages):

* [Explain code with Gemini assistance](https://cloud.google.com/bigquery/docs/write-sql-gemini#explain_python_code)
* [Fix and explain errors with Gemini assistance](https://cloud.google.com/bigquery/docs/write-sql-gemini#fix_and_explain_python_errors)

---
## 2025-06-18

### Feature

You can now [publish the results of a data quality scan as Dataplex Universal Catalog metadata](https://cloud.google.com/bigquery/docs/data-quality-scan). Previously, data quality scan results were published only to the Google Cloud console. The latest results are saved to the entry that represents the source table. You can view the results in the Google Cloud console. If you want to enable catalog publishing for an existing data quality scan, you must edit the scan and re-enable the publishing option. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

You can now use data insights to have Gemini [generate table and column descriptions from table metadata](https://cloud.google.com/bigquery/docs/data-insights). This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-06-16

### Feature

In BigQuery ML, you can now forecast multiple time series at once by using the [`TIME_SERIES_ID_COL` option](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-multivariate-time-series#time_series_id_col) that is available in `ARIMA_PLUS_XREG` multivariate time series models. Try this feature with the [Forecast multiple time series with a multivariate model](https://cloud.google.com/bigquery/docs/arima-plus-xreg-multiple-time-series-forecasting-tutorial) tutorial. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Feature

You can now manage [IAM tags](https://cloud.google.com/bigquery/docs/tags) on BigQuery datasets and tables using SQL. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

### Feature

The BigQuery migration assessment is now available for workflows that use [Cloudera and Apache Hadoop](https://cloud.google.com/bigquery/docs/migration-assessment#hadoop-cloudera). This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

The [Merchant Center best sellers report](https://cloud.google.com/bigquery/docs/merchant-center-best-sellers-schema) supports multi-client accounts (MCAs). If you have an MCA, you can use the `aggregator_id` to query the tables. The `BestSellersEntityProductMapping` table maps the best-selling entities to the products in the sub-accounts' inventory. This provides a consolidated view of best-selling products, which you can then join with product data for more detailed insights. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

BigQuery now offers the following Gemini-enhanced SQL translation features:

* Create [Gemini-based configuration YAML files](https://cloud.google.com/bigquery/docs/config-yaml-translation#ai_yaml_guidelines) to generate AI suggestions for batch or interactive SQL translations. This feature is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA).
* After making a batch SQL translation, review your translation output, including Gemini-based suggestions, using the [code tab](https://cloud.google.com/bigquery/docs/batch-sql-translator#code-tab) and [configuration tab](https://cloud.google.com/bigquery/docs/batch-sql-translator#configuration_tab). This feature is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA).
* When making an interactive SQL translation, [create and apply Gemini-enhanced translation rules](https://cloud.google.com/bigquery/docs/interactive-sql-translator#create-apply-rules) to customize your SQL inputs. This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-06-12

### Feature

Dark theme is now available for BigQuery in [Preview](https://cloud.google.com/products#product-launch-stages). To enable the dark theme, in the Google Cloud console, click **Settings and utilities > Preferences**. In the navigation menu, click **Appearance**, and then select your color theme and click **Save**.

---
## 2025-06-11

### Feature

The following GoogleSQL functions are now available in [preview](https://cloud.google.com/products#product-launch-stages):

* The [`ARRAY_FIRST` function](https://cloud.google.com/bigquery/docs/reference/standard-sql/array_functions#array_first) returns the first element of the input array.
* The [`ARRAY_LAST` function](https://cloud.google.com/bigquery/docs/reference/standard-sql/array_functions#array_last) returns the last element of the input array.
* The [`ARRAY_SLICE` function](https://cloud.google.com/bigquery/docs/reference/standard-sql/array_functions#array_slice) returns an array that contains consecutive elements from the input array.

---
## 2025-06-10

### Changed

An updated version of the [ODBC driver for BigQuery](https://cloud.google.com/bigquery/docs/reference/odbc-jdbc-drivers#odbc_release_3121009) is now available.

### Feature

For [supported Gemini models](https://cloud.google.com/vertex-ai/generative-ai/docs/provisioned-throughput/supported-models), you can now use [Vertex AI Provisioned Throughput](https://cloud.google.com/vertex-ai/generative-ai/docs/provisioned-throughput/overview) with the [`ML.GENERATE_TEXT`](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-text#provisioned-throughput)and [`AI.GENERATE`](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate#provisioned-throughput) functions to provide consistent high throughput for requests.

This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-06-09

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Java

### Changes for [google-cloud-bigquery](https://github.com/googleapis/java-bigquery)

#### [2.51.0](https://github.com/googleapis/java-bigquery/compare/v2.50.1...v2.51.0) (2025-06-06)

##### Features

* **bigquery:** Job creation mode GA ([#3804](https://github.com/googleapis/java-bigquery/issues/3804)) ([a21cde8](https://github.com/googleapis/java-bigquery/commit/a21cde8994e93337326cc4a2deb4bafd1596b77f))
* **bigquery:** Support Fine Grained ACLs for Datasets ([#3803](https://github.com/googleapis/java-bigquery/issues/3803)) ([bebf1c6](https://github.com/googleapis/java-bigquery/commit/bebf1c610e6d050c49fc05f30d3fa0247b7dfdcb))

##### Dependencies

* Rollback netty.version to v4.1.119.Final ([#3827](https://github.com/googleapis/java-bigquery/issues/3827)) ([94c71a0](https://github.com/googleapis/java-bigquery/commit/94c71a090eab745c81dd9530bcdd3c8c1e734788))
* Update dependency com.google.api.grpc:proto-google-cloud-bigqueryconnection-v1 to v2.65.0 ([#3787](https://github.com/googleapis/java-bigquery/issues/3787)) ([0574ecc](https://github.com/googleapis/java-bigquery/commit/0574eccec2975738804be7d0ccb4c973459c82c9))
* Update dependency com.google.apis:google-api-services-bigquery to v2-rev20250511-2.0.0 ([#3794](https://github.com/googleapis/java-bigquery/issues/3794)) ([d3bf724](https://github.com/googleapis/java-bigquery/commit/d3bf724feef91469b44e1e5068738604d2b3cead))
* Update dependency com.google.cloud:sdk-platform-java-config to v3.49.0 ([#3811](https://github.com/googleapis/java-bigquery/issues/3811)) ([2c5ede4](https://github.com/googleapis/java-bigquery/commit/2c5ede4b115cf7cdd078d54d29ce93636c1cedf5))

### Feature

You can reference [Iceberg external tables in materialized views](https://cloud.google.com/bigquery/docs/materialized-views-create#iceberg) instead of migrating that data to BigQuery-managed storage. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-06-04

### Changed

The organization-level [configuration settings](https://cloud.google.com/bigquery/docs/default-configuration) for `default_sql_dialect_option` and `query_runtime` are unsupported.

---
## 2025-06-03

### Feature

You can now use the [BigQuery advanced runtime](https://cloud.google.com/bigquery/docs/advanced-runtime) to improve query execution time and slot usage. This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

BigQuery tables for Apache Iceberg have been renamed [BigLake tables for Apache Iceberg in BigQuery](https://cloud.google.com/bigquery/docs/iceberg-tables). This feature is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

BigQuery metastore has been renamed [BigLake metastore](https://cloud.google.com/bigquery/docs/about-blms) and is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA). The feature formerly known as BigLake metastore has been renamed BigLake metastore (classic).

---
## 2025-06-02

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Node.js

### Changes for [@google-cloud/bigquery](https://github.com/googleapis/nodejs-bigquery)

#### [8.1.0](https://github.com/googleapis/nodejs-bigquery/compare/v8.0.0...v8.1.0) (2025-05-29)

##### Features

* Job creation mode GA ([#1480](https://github.com/googleapis/nodejs-bigquery/issues/1480)) ([b51359a](https://github.com/googleapis/nodejs-bigquery/commit/b51359a61d93a5d9cff729221f457a50a5c7a52f))
* Support per-job reservation assignment ([#1477](https://github.com/googleapis/nodejs-bigquery/issues/1477)) ([8151e72](https://github.com/googleapis/nodejs-bigquery/commit/8151e72bb1e149f6f36f7acdba25629d208b1074))

### Go

### Changes for [bigquery/storage/apiv1beta1](https://github.com/googleapis/google-cloud-go/tree/main/bigquery/storage/apiv1beta1)

#### [1.69.0](https://github.com/googleapis/google-cloud-go/compare/bigquery/v1.68.0...bigquery/v1.69.0) (2025-05-27)

##### Features

* **bigquery/analyticshub:** Add support for Analytics Hub & Marketplace Integration ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery/analyticshub:** Adding allow\_only\_metadata\_sharing to Listing resource ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery/analyticshub:** Adding CommercialInfo message to the Listing and Subscription resources ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery/analyticshub:** Adding delete\_commercial and revoke\_commercial to DeleteListingRequest and RevokeSubscriptionRequest ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery/analyticshub:** Adding DestinationDataset to the Subscription resource ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery/analyticshub:** Adding routine field to the SharedResource message ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery:** Add support for dataset view and update modes ([#12290](https://github.com/googleapis/google-cloud-go/issues/12290)) ([7c1f961](https://github.com/googleapis/google-cloud-go/commit/7c1f9616b7ea95436582eb3c40c94e6bd9b48610))
* **bigquery:** Job creation mode GA ([#12225](https://github.com/googleapis/google-cloud-go/issues/12225)) ([1d8990d](https://github.com/googleapis/google-cloud-go/commit/1d8990dbf2563a5fbc96769ac9c6ea4ed06b239e))

### Python

### Changes for [google-cloud-bigquery](https://github.com/googleapis/python-bigquery)

#### [3.34.0](https://github.com/googleapis/python-bigquery/compare/v3.33.0...v3.34.0) (2025-05-27)

##### Features

* Job creation mode GA ([#2190](https://github.com/googleapis/python-bigquery/issues/2190)) ([64cd39f](https://github.com/googleapis/python-bigquery/commit/64cd39fb395c4a03ef6d2ec8261e1709477b2186))

##### Bug Fixes

* **deps:** Update all dependencies ([#2184](https://github.com/googleapis/python-bigquery/issues/2184)) ([12490f2](https://github.com/googleapis/python-bigquery/commit/12490f2f03681516465fc34217dcdf57000f6fdd))

##### Documentation

* Update query.py ([#2192](https://github.com/googleapis/python-bigquery/issues/2192)) ([9b5ee78](https://github.com/googleapis/python-bigquery/commit/9b5ee78f046d9ca3f758eeca6244b8485fe35875))
* Use query\_and\_wait in the array parameters sample ([#2202](https://github.com/googleapis/python-bigquery/issues/2202)) ([28a9994](https://github.com/googleapis/python-bigquery/commit/28a9994792ec90a6a4d16835faf2137c09c0fb02))

### Feature

In the navigation menu, you can now go to **Settings** and select **Configuration settings** to [customize the BigQuery Studio experience](https://cloud.google.com/bigquery/docs/bigquery-web-ui#navigation_menu) for users within the selected project or organization. This is achieved by showing or hiding user interface elements. This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

### Feature

BigQuery now supports using [Spanner external datasets](https://cloud.google.com/bigquery/docs/spanner-external-datasets) with [authorized views](https://cloud.google.com/bigquery/docs/authorized-views), [authorized routines](https://cloud.google.com/bigquery/docs/authorized-routines), and [Cloud resource connections](https://cloud.google.com/bigquery/docs/create-cloud-resource-connection). This feature is [generally available](https://cloud.google.com/products?e=48754805&hl=en#product-launch-stages) (GA).

### Feature

The [`CREATE EXTERNAL TABLE`](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_external_table_statement) and [`LOAD DATA`](https://cloud.google.com/bigquery/docs/reference/standard-sql/load-statements) statements now support the following options in [preview](https://cloud.google.com/products/#product-launch-stages):

* `time_zone`: specify a time zone to use when loading data
* `date_format`, `datetime_format`, `time_format`, and `timestamp_format`: define how date and time values are formatted in your source files

### Feature

In the BigQuery console, in the **Welcome** tab, you can now try the [Apache Spark demo notebook](https://cloud.google.com/bigquery/docs/bigquery-web-ui#run_spark_notebook_demo_guide) that walks you through the basics of Spark notebook and showcases [serverless Spark in BigQuery](https://cloud.google.com/bigquery/docs/use-spark). This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-05-29

### Feature

You can now use the `dbt-bigquery` adapter to run Python code that's defined in BigQuery DataFrames. For more information, see [Use BigQuery DataFrames in dbt](https://cloud.google.com/bigquery/docs/dataframes-dbt). This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now use your Google Account user credentials to authorize the creation, scheduling, and running of pipelines as well as the scheduling of notebooks and data preparations. For more information, see [Create a pipeline schedule](https://cloud.google.com/bigquery/docs/schedule-pipelines#create-schedule). This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can now create [event-driven transfers](https://cloud.google.com/bigquery/docs/event-driven-transfer) when transferring data from Cloud Storage to BigQuery. Event-driven transfers can automatically trigger transfer runs when data in your Cloud Storage bucket has been modified or added. This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-05-28

### Feature

You can now create a [serverless Spark session and run PySpark code in a BigQuery notebook](https://cloud.google.com/bigquery/docs/use-spark). This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

Column metadata indexing is now available for both [BigQuery tables](https://cloud.google.com/bigquery/docs/metadata-indexing-managed-tables) and [external tables](https://cloud.google.com/bigquery/docs/metadata-caching-external-tables). This feature is [generally available](https://cloud.google.com/products/#product-launch-stages) (GA).

---
## 2025-05-27

### Feature

You can now [share Pub/Sub streaming data through BigQuery sharing](https://cloud.google.com/bigquery/docs/analytics-hub-stream-sharing) with additional [client libraries](https://cloud.google.com/bigquery/docs/reference/analytics-hub) support and provider usage metrics. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

### Feature

BigQuery offers [optional job creation mode](https://cloud.google.com/bigquery/docs/running-queries#optional-job-creation) to speed up small queries that you use in your dashboards, data exploration, and other workflows. This mode automatically optimizes eligible queries and uses a cache to improve latency. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
