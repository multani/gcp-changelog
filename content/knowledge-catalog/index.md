# Knowledge Catalog

## 2026-12-11

### Feature

Multi-region data lineage search using the
[`searchLineageStreaming`](https://docs.cloud.google.com/knowledge-catalog/docs/reference/data-lineage/rest/v1/projects.locations/searchLineageStreaming)
API is
[generally available](https://cloud.google.com/products#product-launch-stages).
This API lets you traverse multi-level, cross-regional lineage graphs in a
single request and stream results in real time without request timeouts.

For more information, see
[About multi-region lineage search](https://docs.cloud.google.com/knowledge-catalog/docs/multi-region-lineage-overview)
and
[Search multi-region lineage using server-side automation](https://docs.cloud.google.com/knowledge-catalog/docs/search-lineage-streaming-api).

---
## 2026-12-10

### Feature

Data products in Knowledge Catalog now support catalog entries in custom entry
groups (such as custom entries or connector entries like Databricks) as data
assets.

For more information, see
[About data products](https://docs.cloud.google.com/knowledge-catalog/docs/data-products-overview#assets-supported).

---
## 2026-12-09

### Feature

Data Cloud personalization with Knowledge Catalog in Gemini Enterprise is
available in
[Preview](https://cloud.google.com/products#product-launch-stages). The feature
applies when Knowledge Catalog and personalization are turned on for a Gemini
Enterprise app with a supported Data Cloud connector (BigQuery, Cloud SQL,
Spanner, or AlloyDB). The app uses enriched catalog metadata alongside each
user's recent BigQuery query history and catalog activity to prioritize relevant
data assets and personalize query generation.

For more information, see the following resources:

* [About data context in Knowledge Catalog](https://docs.cloud.google.com/knowledge-catalog/docs/about-context)
* [Connect to Knowledge Catalog](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/connect-knowledge-catalog)
* [Configure personalization and memory](https://docs.cloud.google.com/gemini/enterprise/docs/configure-personalization)

### Feature

Google Cloud Data Agent Kit version 1.4.0 adds Open Knowledge Format (OKF) v0.3
support to the `curate-context` skill, along with Spanner, Cloud SQL for
PostgreSQL, and AlloyDB for PostgreSQL support across the `curate-context` and
`discover-assets` skills.

For more information, see
[Curate context sets with Data Agent Kit](https://docs.cloud.google.com/knowledge-catalog/docs/curate-context-sets-data-agent-kit).

---
## 2026-11-30

### Feature

Entry link types and entry links in Knowledge Catalog are generally available
([GA](https://cloud.google.com/products#product-launch-stages)). You can use the
Dataplex API to define custom relationship templates with directionality,
allowed entry types, required aspects, and authorization rules. You can also
create and manage entry links to connect related data and AI assets across your
catalog.

For more information, see
[About entry link types and entry links](https://docs.cloud.google.com/knowledge-catalog/docs/entries-relationship),
[Create and manage entry link types](https://docs.cloud.google.com/knowledge-catalog/docs/manage-entry-link-types),
and [Create and manage entry links](https://docs.cloud.google.com/knowledge-catalog/docs/manage-entry-links).

### Change

Default permissions for Knowledge Catalog roles have been updated to remove the
`dataplex.entries.getData` permission from the `roles/viewer` role. For more
information about the permissions required to manage data aspects, see
[Manage aspects and enrich metadata](https://docs.cloud.google.com/knowledge-catalog/docs/enrich-entries-metadata#required-roles).

---
## 2026-11-27

### Feature

Knowledge Catalog lets you view data products other users shared directly with
you across the organization.

For more information, see
[View data products shared with you](https://docs.cloud.google.com/knowledge-catalog/docs/use-data-products#view-shared-with-me)
and [About data products](https://docs.cloud.google.com/knowledge-catalog/docs/data-products-overview).

---
## 2026-11-24

### Feature

The `curate-context` skill in Google Cloud Data Agent Kit is available in
[Preview](https://cloud.google.com/products#product-launch-stages). In a
supported coding agent, you can create, import, edit, and validate Knowledge
Catalog context sets locally as Open Knowledge Format (OKF v0.2) Markdown
bundles. You can publish those bundles using the `kcmd` CLI and test context
set retrieval using the `discover-assets` skill.

For more information, see
[Curate context sets with Data Agent Kit](https://docs.cloud.google.com/knowledge-catalog/docs/curate-context-sets-data-agent-kit)
and [Context sets overview](https://docs.cloud.google.com/knowledge-catalog/docs/context-sets).

---
## 2026-11-12

### Feature

Data lineage in Knowledge Catalog supports Dataform workflows and BigQuery
pipelines. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages).

From the lineage graph, you can do the following:

* Track table-level data lineage for Dataform and BigQuery pipeline actions.
* View Dataform process and run details.
* Open the underlying Dataform repository or BigQuery pipeline.

For more information, see
[Track data lineage in Knowledge Catalog](https://docs.cloud.google.com/dataform/docs/use-dataplex#data-lineage),
[Track data lineage for BigQuery pipelines](https://docs.cloud.google.com/bigquery/docs/manage-pipelines#data-lineage),
and [About data lineage](https://docs.cloud.google.com/knowledge-catalog/docs/about-data-lineage#other).

---
## 2026-11-09

### Feature

Filtering and highlighting data lineage views in the **Lineage explorer** panel
in Knowledge Catalog is
[generally available](https://cloud.google.com/products#product-launch-stages).
You can filter and highlight table-level and column-level lineage graphs and
list views by project, system, entity name, subtype, column name, direction,
time range, and dependency type, and visualize lineage paths between selected
assets.

For more information, see
[Filter and highlight data lineage views](https://docs.cloud.google.com/knowledge-catalog/docs/lineage-views#lineage-filtered-view)
and [Refine the lineage visualization](https://docs.cloud.google.com/knowledge-catalog/docs/use-lineage#refine-lineage).

---
## 2026-11-03

### Feature

Governance workflows in Knowledge Catalog support batch metadata change
requests.
You can group up to 250 create, update, and delete operations for entries and
entry links into a single change request and curate batch proposals generated by
the enrichment agent before approval.
This feature is [available in preview](https://cloud.google.com/products#product-launch-stages).

For more information, see
[About governance workflows](https://docs.cloud.google.com/knowledge-catalog/docs/about-governance-workflows).

---
## 2026-11-02

### Feature

Knowledge Studio in Knowledge Catalog is available in
[Preview](https://cloud.google.com/products#product-launch-stages). Knowledge
Studio lets you explore data assets and semantic relationships using natural
language and an interactive context graph, run automated enrichment tasks to
generate and curate metadata from schemas, query logs, and enterprise knowledge
signals, and package curated domain knowledge into context sets to ground AI
agents through the Model Context Protocol (MCP) or Knowledge Catalog APIs.

For more information, see
[Knowledge Studio overview](https://docs.cloud.google.com/knowledge-catalog/docs/knowledge-studio),
[Context sets overview](https://docs.cloud.google.com/knowledge-catalog/docs/context-sets), and
[About enrichment tasks](https://docs.cloud.google.com/knowledge-catalog/docs/about-enrichment-tasks).

---
## 2026-10-26

### Feature

Support for Looker (Google Cloud core) in Data lineage is now
[generally available](https://cloud.google.com/products#product-launch-stages).
This support includes lineage views for LookML views and Explores, Looker
dashboards, dashboard elements, Looks, LookML dashboards, and Conversational
Analytics agents. You can control data lineage ingestion at the organization,
folder, and project levels. You can also visualize the end-to-end flow of your
data from BigQuery sources through the Looker semantic layer to downstream
assets.

For more information, see
[Track data lineage with Knowledge Catalog](https://docs.cloud.google.com/looker/docs/looker-core-lineage),
[About data lineage](https://docs.cloud.google.com/knowledge-catalog/docs/about-data-lineage#other), and
[About data lineage ingestion control](https://docs.cloud.google.com/knowledge-catalog/docs/control-lineage-ingestion#supported-service-integrations).

---
## 2026-10-05

### Feature

Data products in Knowledge Catalog now support
[Looker (Google Cloud core)](https://docs.cloud.google.com/looker/docs/looker-core-overview) assets. You can
package, govern, and share Looker (Google Cloud core) dashboards, dashboard
elements, Looks, Explores, and LookML projects, models, and views in a data
product using Google Group mirroring and IAM access controls. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages).

For more information, see
[About data products](https://docs.cloud.google.com/knowledge-catalog/docs/data-products-overview#assets-supported)
and [Create data products](https://docs.cloud.google.com/knowledge-catalog/docs/create-data-products#configure-looker).

---
## 2026-09-24

### Feature

Knowledge Catalog support for importing dbt metadata is now [generally available](https://cloud.google.com/products#product-launch-stages)
and includes the following updates:

* You can import metadata from dbt Cloud job runs using the dbt Cloud interface, the dbt platform CLI, or the dbt Administrative API and webhooks.
* You can generate and import metadata artifacts from dbt Core 2.x and dbt Fusion in addition to dbt Core 1.x.
* You can import entry links (`--include-entry-links` and `--skip-bigquery-link`) to capture dbt lineage and semantic relationships and link materialized dbt nodes to physical BigQuery tables, and search related BigQuery entries using the `lookupEntryLinks` method.
* You can configure dbt metadata import jobs and search or view imported dbt entries using the Google Cloud console, the Google Cloud CLI, or the Dataplex REST API.

For more information, see [Import metadata from dbt Core](https://docs.cloud.google.com/knowledge-catalog/docs/dbt-transfer).

### Feature

Data products now support configuring a default IAM role in an access group. The
default role, once configured, is automatically granted on all packaged and
supported assets in the data product. Data product owners can override the
default role for individual assets. In addition, the assets table in a data
product now shows the permission state of each asset (`Applied`, `Failed`, or
`Unsupported`).

For more information, see [Create data products](https://docs.cloud.google.com/knowledge-catalog/docs/create-data-products)
and [Manage data products](https://docs.cloud.google.com/knowledge-catalog/docs/manage-data-products).

---
## 2026-09-14

### Feature

Metadata for BigQuery Graph is now automatically ingested and
searchable in Knowledge Catalog. This feature is available in
[preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [Knowledge Catalog overview](https://docs.cloud.google.com/knowledge-catalog/docs/introduction#ingestions).

---
## 2026-09-07

### Feature

Data domains in Knowledge Catalog allow you to logically organize the resources within the enterprise to discover and curate your data at scale.
This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [About data domains](https://docs.cloud.google.com/knowledge-catalog/docs/data-domains-overview).

---
## 2026-08-26

### Feature

Knowledge Catalog support for importing metadata from dbt Core and MetricFlow is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

You can use the `gcloud alpha dataplex dbt metadata-jobs` command to extract and
import technical, semantic (MetricFlow), operational, data quality, and lineage
metadata from dbt Core artifacts into Knowledge Catalog.

For more information, see [Import metadata from dbt Core](https://docs.cloud.google.com/knowledge-catalog/docs/dbt-transfer)
and [About metadata connectors](https://docs.cloud.google.com/knowledge-catalog/docs/connectors).

---
## 2026-07-24

### Feature

Governance workflows let you set up automated controls for data product access
management by providing a request-review mechanism.
This feature is available in [preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [About governance workflows](https://docs.cloud.google.com/dataplex/docs/about-governance-workflows).

---
## 2026-07-17

### Feature

Data lineage control at the organization, folder, or project level is [generally available](https://cloud.google.com/products#product-launch-stages) for BigQuery, Managed Service for Apache Spark, and Managed Service for Apache Airflow.

For more information, see [About data lineage ingestion control](https://docs.cloud.google.com/dataplex/docs/control-lineage-ingestion)
and [Configure data lineage ingestion for a service](https://docs.cloud.google.com/dataplex/docs/configure-lineage-ingestion).

---
## 2026-07-09

### Feature

Knowledge Catalog connectors for importing metadata from SQL Server and
PostgreSQL data sources are available in [Preview](https://cloud.google.com/products#product-launch-stages).

Knowledge Catalog connectors automatically extract metadata (technical,
operational, and business) from external data sources and import it into
Knowledge Catalog entry groups. You can schedule metadata import runs on a set
schedule.

For more information, see [About database connectors](https://docs.cloud.google.com/dataplex/docs/connectors)
and [Manage connector jobs](https://docs.cloud.google.com/dataplex/docs/manage-connector-jobs).

---
## 2026-06-23

### Feature

You can control data lineage ingestion for BigQuery and Managed Service for Apache Airflow at the organization, folder, or project level. This feature is available in [preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [Control data ingestion](https://docs.cloud.google.com/dataplex/docs/about-data-lineage#control-lineage-ingestion).

---
## 2026-06-22

### Feature

Knowledge Catalog connectors for importing metadata from Oracle and MySQL data
sources are available in [Preview](https://cloud.google.com/products#product-launch-stages).

Knowledge Catalog connectors automatically extract metadata (technical,
operational, and business) from external data sources and import it into
Knowledge Catalog entry groups. You can schedule metadata import runs on a set
schedule.

For more information, see [About database connectors](https://docs.cloud.google.com/dataplex/docs/connectors)
and [Manage connector jobs](https://docs.cloud.google.com/dataplex/docs/manage-connector-jobs).

---
## 2026-06-11

### Feature

Knowledge Catalog now supports data profile scans for unstructured data
(such as PDFs in Cloud Storage) on existing BigQuery object tables.
This feature uses Vertex AI Gemini models to extract semantic insights,
including entities and relationships, from unstructured content.

**Note:** Data profile scans for unstructured data are currently available in
[Preview](https://cloud.google.com/products#product-launch-stages) using the
Dataplex REST API only. The cloud console and gcloud
workflows are not supported for this feature.

For more information, see [About unstructured data insights](https://docs.cloud.google.com/dataplex/docs/data-insights-unstructured-data)
and [Use data profile for unstructured data](https://docs.cloud.google.com/dataplex/docs/use-data-profile-unstructured-data).

---
## 2026-06-05

### Deprecated

Starting June 1, 2026, the Data Catalog service begins a phased shutdown. From this date onward, you might experience disruptions or a complete lack of access to Data Catalog APIs. Knowledge Catalog (formerly known as Dataplex Catalog) operates without impact.

For more information about migrating from Data Catalog to Knowledge Catalog, see [Transition from Data Catalog to Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/transition-to-dataplex-catalog).

---
## 2026-06-04

### Feature

You can use the [`lookupContext`](https://docs.cloud.google.com/dataplex/docs/reference/rest/v1/projects.locations/lookupContext) method to retrieve a pre-formatted bundle of data asset context optimized for interactive agentic workflows. This LLM-ready context helps to ground your agents in assessing and using data assets.

This feature is available in [preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [Retrieve context for data assets](https://docs.cloud.google.com/dataplex/docs/retrieve-data-context).

---
## 2026-05-29

### Feature

The Data Lineage API includes the [`searchLineageStreaming`](dataplex/docs/reference/data-lineage/rest/v1/projects.locations/searchLineageStreaming?rep_location=global) method that performs a breadth-first search (upstream or downstream) to retrieve lineage links for an asset identified by its Fully Qualified Name (FQN).

For more information, see the Data Lineage API reference for
[REST](https://docs.cloud.google.com/dataplex/docs/reference/data-lineage/rest).

---
## 2026-05-27

### Feature

You can use the data lineage remote MCP server to interact with Knowledge Catalog (formerly Dataplex Universal Catalog) to query data lineage graphs, discover upstream data provenance, and analyze downstream impact.

This feature is available in [preview](https://cloud.google.com/products#product-launch-stages).
For more information, see [Use the data lineage remote MCP server](https://docs.cloud.google.com/dataplex/docs/use-lineage-mcp).

---
## 2026-05-25

### Feature

Data products in Knowledge Catalog is
Generally Available ([GA](https://cloud.google.com/products#product-launch-stages)).
A data product serves as a logical, curated package of data assets and context
designed to solve a specific business problem.

This release includes the following new features:

* **Approval workflows for data product consumption:** Data product consumers
  can browse published data products, submit access requests, and track their
  status. Data product owners can track, approve, or reject access requests
  using the Google Cloud Console or the API. For more information, see
  [Use data products](https://cloud.google.com/dataplex/docs/use-data-products)
  and
  [Manage data products](https://cloud.google.com/dataplex/docs/manage-data-products).
* **Automated documentation and insights:** Data product owners can leverage
  Knowledge Catalog data insights and Gemini to automatically generate sample
  queries, business insights, and documentation templates for data products.
  For more information, see
  [Create data products](https://cloud.google.com/dataplex/docs/create-data-products).
* **Service account support:** Data product owners can configure service
  accounts in access groups, and data product consumers can request access for
  their service accounts. For more information, see
  [Create data products](https://cloud.google.com/dataplex/docs/create-data-products).
* **Remote Model Context Protocol (MCP) server support (Preview)** Data
  applications and AI agents can programmatically interact with data products.
  By deploying the Knowledge Catalog remote MCP server, developers can create
  data products, discover data products, and inspect data product metadata from
  external IDEs and LLM clients. For more information, see
  [Access data products using Model Context Protocol](https://cloud.google.com/dataplex/docs/use-data-products#mcp-server).

---
## 2026-05-15

### Feature

Column-level lineage for Dataproc is generally available ([GA](https://cloud.google.com/products#product-launch-stages)).
This feature enables you to track the flow of data between individual columns
in BigQuery, BigLake external tables, Cloud Storage buckets, and other
resources as reported by Dataproc clusters and Serverless for Apache Spark.
For more information, see [About data lineage](https://docs.cloud.google.com/dataplex/docs/about-data-lineage).

### Feature

The Data Lineage API is now updated with the following changes:

* The `SearchLinks` method accepts multiple source and target entity references as search criteria.
* Added support for column-level lineage information to be passed and returned from the service.
* Process resources now report Dataflow as their origin if it is used to generate lineage.

For more information, see the Data Lineage API reference for
[REST](https://docs.cloud.google.com/dataplex/docs/reference/data-lineage/rest)
and [RPC](https://docs.cloud.google.com/dataplex/docs/reference/data-lineage/rpc).

---
## 2026-04-28

### Announcement

Cloud Composer is now called [Managed Service for Apache Airflow](https://docs.cloud.google.com/composer/docs). The names for associated APIs, client libraries, CLI commands, and Identity and Access Management (IAM) remain unchanged and still
reference Composer.

### Announcement

**Dataproc** and **Google Cloud Serverless for Apache Spark** are now unified
under the [**Managed Service for Apache Spark**](https://docs.cloud.google.com/dataproc/docs)
brand. This change consolidates our managed Spark deployment options into a
single umbrella brand that includes the full breadth of our Spark capabilities.
No existing functionality is being removed as part of this change, and there
is no impact to the Dataproc API, metastore, client library, CLI, or IAM names.

---
## 2026-04-24

### Announcement

BigLake is now called [Google Cloud Lakehouse](https://docs.cloud.google.com/biglake/docs/introduction). BigLake metastore is now called the
[Lakehouse runtime catalog](https://docs.cloud.google.com/biglake/docs/about-blms).
The names for associated APIs, client libraries, CLI commands, and Identity and
Access Management (IAM) remain unchanged and still reference BigLake.

---
## 2026-04-20

### Feature

Knowledge Catalog discovers links between data assets, helping you understand how they connect and the nature of their relationships.
This feature is available in [preview](https://cloud.google.com/products#product-launch-stages).
For more information, see [View data relationships in Knowledge Catalog](https://cloud.google.com/dataplex/docs/data-relationships).

---
## 2026-04-17

### Feature

Data quality now supports rule reusability. You can now define data quality
rules as templates and reuse them across multiple catalog entries to standardize
your data quality processes. You can also use a shared library of
[system rule templates](https://docs.cloud.google.com/dataplex/docs/reuse-data-quality-rules#system-templates)
for common data validation scenarios. For more information, see
[Reuse data quality rules](https://docs.cloud.google.com/dataplex/docs/reuse-data-quality-rules).

### Feature

You can now build and run a Knowledge Catalog discovery agent to get more relevant search results for complex natural language queries.

For more information, see [Build an agent to discover your data](https://cloud.google.com/dataplex/docs/use-discovery-agent).

### Feature

To further refine lineage graphs, Knowledge Catalog lineage views include new
highlight and filter modes. This feature is available in
[preview](https://cloud.google.com/products#product-launch-stages).
For more information, see
[Apply filters and highlighting for a focused view](https://cloud.google.com/dataplex/docs/lineage-views#lineage-filtered-view).

---
## 2026-04-16

### Feature

Data insights for unstructured data transforms dark data or
unstructured files in the form of PDFs in Cloud Storage into structured,
queryable assets. This feature is now available in
[preview](https://cloud.google.com/products#product-launch-stages).

For more information, see [About data insights for unstructured
data](https://docs.cloud.google.com/dataplex/docs/data-insights-unstructured-data).

### Feature

Automated cataloging of Iceberg REST Catalog (IRC) for Google Cloud
Lakehouse runtime catalog is now generally available
([GA](https://cloud.google.com/products#product-launch-stages)). This includes support for
lineage, data profiling, data quality, and data insights.

Federated support for Databricks Unity IRC, AWS Glue Data Catalog IRC, and
Snowflake Horizon IRC is available in
[preview](https://cloud.google.com/products#product-launch-stages).

For more information, see
[About metadata management in Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/catalog-overview#supported-sources).

---
## 2026-04-10

### Announcement

Dataplex Universal Catalog is now called Knowledge Catalog. The API, client
library, CLI, and Identity and Access Management (IAM) names remain unchanged.

### Feature

The lightweight profiling mode for data profile scans is available in
[preview](https://cloud.google.com/products#product-launch-stages).

The lightweight mode provides low-latency profile scans that return results in
seconds, making it ideal for grounding AI agent responses and interactive data
exploration. For more information, see [Profiling modes](https://cloud.google.com/dataplex/docs/data-profiling-overview#profiling_modes).

---
## 2026-04-09

### Feature

You can now specify a custom execution identity for data quality and
data profile scans. By default, scans are executed using the Service
Agent. You can now use a custom service account (Bring Your Own Service Account)
or End-User Credentials (EUC). Using a custom execution identity lets you
enforce the principle of least privilege, use fine-grained BigQuery access
controls, and unify scan processing costs directly under BigQuery.

For more information, see [Configure execution identity for data quality scans](https://cloud.google.com/dataplex/docs/use-auto-data-quality#configure-execution-identity) and [Configure execution identity for data profile scans](https://cloud.google.com/dataplex/docs/use-data-profiling#configure-execution-identity).

---
