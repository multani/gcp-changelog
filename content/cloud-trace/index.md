# Cloud Trace

## 2026-12-07

### Feature

Google Cloud Observability documentation includes guidance for centralizing
storage, access governance, and cross-project queries for your log, metric,
and trace data.

For more information, see the following guides:

* [Centralized observability best practices](https://docs.cloud.google.com/stackdriver/docs/observability/best-practices-centralized-observability)
* [Centralize log data](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-log-data)
* [Centralize metric data](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-metric-data)
* [Centralize trace data](https://docs.cloud.google.com/stackdriver/docs/observability/centralize-trace-data)

---
## 2026-11-16

### Feature

Cloud Trace supports 200 views per trace scope. Although the configuration
interfaces require that you specify projects, Google Cloud Observability maps a project
to the project's default trace view. This view, named `_AllSpans`, includes
all trace data that the project stores.

For more information, see the following:

* [Create and manage trace scopes](https://docs.cloud.google.com/trace/docs/trace-scope/create-and-manage)
* [Limits on trace scopes](https://docs.cloud.google.com/trace/docs/quotas#scope-limits)

---
## 2026-11-12

### Feature

Creating SQL-based alerting policies to monitor your Observability Analytics
query results in Cloud Monitoring is
[generally available (GA)](https://docs.cloud.google.com/products#product-launch-stages). You can create
SQL-based alerting policies by using the Google Cloud console or the
Cloud Monitoring API.

For more information, see
[Monitor your SQL query results with an alerting policy](https://docs.cloud.google.com/trace/docs/sql-in-alerting).

---
## 2026-09-23

### Feature

The Google Cloud CLI version 586.0.0 includes the following changes:

* Added `create` and `update` methods to the `gcloud observability buckets`
  command group.
* Promoted the `gcloud observability` commands from `BETA` to `GA`.

For more information, see the
[`gcloud observability`](https://docs.cloud.google.com/sdk/gcloud/reference/observability) reference pages.

For example usage, see the guides that describe how to configure and manage
observability buckets:

* [Create observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/create-observability-buckets)
* [Update observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/update-observability-buckets)
* [List buckets and manage datasets](https://docs.cloud.google.com/stackdriver/docs/observability/storage-manage)

---
## 2026-09-22

### Feature

The following remote Google Cloud MCP servers automatically generate a trace span for
`tools/call` operations.

* Identity and Access Management
* Organization Policy Service
* Policy Analyzer
* Security Command Center
* Spanner
* Unified Maintenance

These spans can help you understand the behavior of
your agentic applications. For more information, see
[Investigate MCP calls using Trace](https://docs.cloud.google.com/stackdriver/docs/instrumentation/trace-remote-mcp-server-calls).

### Feature

You can use Terraform to configure resources managed by the Observability API.
For example, you can use Terraform to create and update observability buckets,
create links on datasets, and configure default settings.

For more information, see the following documents:

* [Set defaults for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/set-defaults-for-observability-buckets)
* [Create observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/create-observability-buckets)
* [Update observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/update-observability-buckets)
* [List buckets and manage datasets](https://docs.cloud.google.com/stackdriver/docs/observability/storage-manage)

---
## 2026-09-08

### Feature

The Observability API supports VPC Service Controls. This integration is
[generally available](https://cloud.google.com/products#product-launch-stages).

For more information, see the following:

* [Use VPC Service Controls with Google Cloud Observability](https://docs.cloud.google.com/stackdriver/docs/observability/use-vpc-service-controls)
* [Observability API overview](https://docs.cloud.google.com/stackdriver/docs/reference/api-overview)
* [Supported products: Observability API](https://docs.cloud.google.com/vpc-service-controls/docs/supported-products#table_observability_api)

---
## 2026-08-31

### Breaking

Starting August 31, 2026, you can no longer create or edit
[trace sinks](https://docs.cloud.google.com/trace/docs/trace-export-overview). Trace sinks were deprecated
on February 18, 2026. For more information, see
[Export trace spans with sinks deprecation](https://docs.cloud.google.com/stackdriver/docs/deprecations/export-spans-with-sinks).

For information about how to analyze your trace data using SQL,
see the following documents:

* [Query and analyze traces using Observability Analytics](https://docs.cloud.google.com/trace/docs/analytics)
* [Query a linked BigQuery dataset](https://docs.cloud.google.com/trace/docs/analytics-query-linked-dataset)

---
## 2026-08-27

### Feature

The following remote MCP server automatically generates a trace span for
`tools/call` operations.

* Datastream

These spans can help you understand the behavior of
your agentic applications. For more information, see
[Investigate MCP calls using Trace](https://docs.cloud.google.com/trace/docs/trace-remote-mcp-server-calls).

---
## 2026-08-24

### Feature

You can update the display name, description, and Cloud KMS key
applied to a `_Trace` observability bucket.

For more information, see
[Update observability buckets](https://docs.cloud.google.com/trace/docs/update-observability-buckets).

### Feature

You can manually create the `_Trace` observability bucket before your project
receives trace data. When creating the bucket, you must specify a storage
location. Google Cloud Observability applies the Cloud KMS key defined in your
default settings unless you explicitly specify a different key in your create
request.

For more information, see the following documents:

* [Create observability buckets](https://docs.cloud.google.com/trace/docs/create-observability-buckets)
* [Set defaults for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/set-defaults-for-observability-buckets)

### Feature

The following remote MCP servers automatically generate a trace span for
`tools/call` operations.

* Policy Troubleshooter
* Managed Service for Apache Airflow

These spans can help you understand the behavior of
your agentic applications. For more information, see
[Investigate MCP calls using Trace](https://docs.cloud.google.com/trace/docs/trace-remote-mcp-server-calls).

---
## 2026-08-17

### Feature

The following limits associated with the Cloud Trace API,
`cloudtrace.googleapis.com`, have increased:

* Maximum attributes per span: 1,024
* Maximum attribute value size: 65,532 bytes
* Maximum attribute key size: 512 bytes
* Maximum span name length: 1,024 bytes
* Maximum events per span: 256

The new limits are consistent with those supported by the Telemetry API,
which implements the [OpenTelemetry Protocol (OTLP)](https://opentelemetry.io/docs/specs/otlp).

For more information, see
[Cloud Trace API quotas and limits](https://docs.cloud.google.com/trace/docs/quotas#trace-api-quotas-and-limits).

---
## 2026-08-12

### Feature

The following remote MCP servers automatically generate a trace span for
`tools/call` operations. These spans can help you understand the behavior of
your agentic applications. For more information, see
[Investigate MCP calls using Trace](https://docs.cloud.google.com/stackdriver/docs/instrumentation/trace-remote-mcp-server-calls).

* Cloud Billing
* Personalized Service Health

### Feature

Google Cloud Observability automatically generates trace exemplars for charts on custom
dashboards that display the result of a SQL query when the query runs against
your trace data and satisfies some constraints. The exemplars link the
SQL query result to specific traces. This feature is in
[Preview](https://docs.cloud.google.com/products#product-launch-stages).

For more information, see
[Generate and display trace exemplars](https://docs.cloud.google.com/trace/docs/analytics-chart#show-trace-exemplars).

---
## 2026-06-29

### Feature

Google Cloud Observability has expanded the supported locations for observability buckets,
which store your trace data, to include the following:

* europe-west9

For a list of supported locations, see
[Locations for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/observability-bucket-locations).

---
## 2026-06-18

### Feature

You can collect, view, and analyze multimodal prompts and responses from
your agentic applications that use the LangGraph or Agent Development Kit (ADK)
frameworks. This feature is
[generally available (GA)](https://cloud.google.com/products#product-launch-stages).

* [Instrument generative AI applications](https://docs.cloud.google.com/stackdriver/docs/instrumentation/ai-agent-overview)
* [Collect and view multimodal prompts and responses](https://docs.cloud.google.com/trace/docs/collect-view-multimodal-prompts-responses)

---
## 2026-06-08

### Feature

The Trace API supports regional endpoints. For a list of supported endpoints,
see the REST API reference pages:

* [v1 REST reference](https://docs.cloud.google.com/trace/docs/reference/v1/rest?rep_location=global)
* [v2 REST reference](https://docs.cloud.google.com/trace/docs/reference/v2/rest?rep_location=global)

---
## 2026-06-05

### Feature

Custom dashboards can display trace data. You can view individual spans or
aggregated data. This feature is
[public preview](https://docs.cloud.google.com/products#product-launch-stages).
For more information, see
[Display traces on a custom dashboard](https://docs.cloud.google.com/trace/docs/display-traces-on-dashboards).

---
## 2026-06-04

### Feature

To view the instrumentation scope or the schema associated with a span, open the
**Details** view for the span and select the **Metadata & Links** tab.
For more information, see
[View attributes, log entries, and events](https://docs.cloud.google.com/trace/docs/finding-traces#attributes-events).

---
## 2026-06-02

### Feature

The create-observability bucket flow enforces organization policies with
constraints on resource locations. This flow also enforces policies that require
customer-managed encryption keys (CMEKs) and that restrict the projects that
store those keys. Your trace data is stored in an observability bucket.

For more information, see the following:

* [Set defaults for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/set-defaults-for-observability-buckets)
* [Support for CMEKs](https://docs.cloud.google.com/stackdriver/docs/observability/cmek)

---
## 2026-06-01

### Feature

The details page for a span can display the call hierarchy of a trace using a
directed acyclic graph (DAG). One way to view a span's details is to open the
**Trace Explorer** page and select the span. The DAG view is also available for
some integrations. For example, if you view an Application Monitoring dashboard
and explore the trace data it displays, the flyout supports the DAG option.

For more information, see the following:

* [Trace Explorer: Explore a trace](https://docs.cloud.google.com/trace/docs/finding-traces#explore)
* [Application Monitoring: Explore a trace](https://docs.cloud.google.com/monitoring/docs/application-monitoring#explore-trace)

---
## 2026-05-28

### Announcement

You can view the available regional endpoints for the
Observability API and for the Telemetry API on their REST reference pages.
For more information, see
[API overview](https://docs.cloud.google.com/stackdriver/docs/reference/api-overview).

---
## 2026-05-26

### Announcement

Cloud Trace in Observability Analytics is generally available
([GA](https://cloud.google.com/products#product-launch-stages)).
Observability Analytics lets you query and analyze your trace data by using SQL.
You can chart your query results, save your queries, and join your trace and
log data.

For more information, see the following documents:

* [Query and analyze telemetry with Observability Analytics](https://docs.cloud.google.com/stackdriver/docs/observability/analytics).
* [Chart SQL query results](https://docs.cloud.google.com/stackdriver/docs/observability/analytics-chart)
* [Sample SQL queries](https://docs.cloud.google.com/stackdriver/docs/observability/analytics-samples)
* [Analyze trace data with BigQuery](https://docs.cloud.google.com/trace/docs/analytics-query-linked-dataset).

### Announcement

The Observability API is generally available
([GA](https://cloud.google.com/products#product-launch-stages)).
This API lets you configure the following:

* The default storage location and the default encryption key for your
  trace data.
* The observability scope.
* A linked BigQuery dataset, which lets your use BigQuery
  services to analyze your trace data.

For more information, see the following documents:

* [Set defaults for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/set-defaults-for-observability-buckets)
* [Configure observability scopes for multi-project queries](https://docs.cloud.google.com/stackdriver/docs/observability/scopes)
* [Manage observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/storage-manage)
* [API overview](https://docs.cloud.google.com/stackdriver/docs/reference/api-overview)

### Announcement

Trace scopes are generally available
([GA](https://cloud.google.com/products#product-launch-stages)).
For more information, see
[Create and manage trace scopes](https://docs.cloud.google.com/trace/docs/trace-scope/create-and-manage).

### Feature

The following remote MCP servers automatically generate a trace span for
`tools/call` operations. These spans can help you understand the behavior of
your agentic applications. For more information, see
[Investigate MCP calls using Trace](https://docs.cloud.google.com/stackdriver/docs/instrumentation/trace-remote-mcp-server-calls).

* BigQuery
* Cloud SQL

---
## 2026-05-11

### Feature

Google Cloud Observability has expanded the supported locations for observability buckets,
which store your trace data, to include the following:

* asia-northeast1
* asia-southeast1
* me-west2
* southamerica-east1
* us-west4

For a list of supported locations, see
[Locations for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/observability-bucket-locations).

---
## 2026-05-06

### Feature

The following remote MCP servers automatically generate a trace span for
`tools/call` operations. These spans can help you understand the behavior of
your agentic applications. For more information, see
[Investigate MCP calls using Trace](https://docs.cloud.google.com/stackdriver/docs/instrumentation/trace-remote-mcp-server-calls).

* Agent Search
* AlloyDB for PostgreSQL
* Google Security Operations

---
## 2026-05-01

### Feature

Google Cloud Observability has expanded the supported locations for observability buckets,
which store your trace data, to include the following:

* australia-southeast1
* europe-central2
* europe-north1
* europe-southwest1
* europe-west2
* europe-west10
* europe-west12
* me-central2
* northamerica-northeast1
* us-east4

For a list of supported locations, see
[Locations for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/observability-bucket-locations).

---
## 2026-04-27

### Feature

Cloud Trace is a service covered by the
[Cloud Observability (Monitoring, Logging, Trace) Service Level Agreement (SLA)](https://cloud.google.com/operations/sla).

---
## 2026-04-15

### Feature

Your trace data can be encrypted with a customer-managed encryption key (CMEK).
To enable CMEK, set a default storage location and for that location, set a
default Cloud Key Management Service key.

You can set these defaults for an organization, a folder, or a project.
When set for an organization or folder, the settings apply to
that resource and to its descendants. For more information, see
[Set defaults for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/set-defaults-for-observability-buckets).

### Feature

When you configure a default storage location, you control the location of your
new observability buckets. These buckets store your trace data.

You can set a default storage location for an organization, a folder, or a
project. When set for an organization or folder, the setting applies to that
resource and to its descendants. For more information, see
[Set defaults for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/set-defaults-for-observability-buckets).

---
## 2026-04-10

### Feature

Use Cloud Trace to troubleshoot your MCP server usage, tool failures, and
latency causes. For more information, see
[Investigate MCP calls using Trace](https://docs.cloud.google.com/trace/docs/trace-remote-mcp-server-calls).

---
## 2026-04-08

### Feature

Google Cloud CLI lets you configure trace scopes, manage observability buckets,
and set default observability settings. These features are in Public Preview.
For more information, see the following documents:

* Configure trace scopes by using the Google Cloud console, the Google Cloud CLI,
  Terraform, or the Observability API. For more information, see [Create and
  manage trace scopes](https://docs.cloud.google.com/trace/docs/trace-scope/create-and-manage).
* Manage trace storage by using the Google Cloud CLI or the Observability API.
  For more information, see [Manage trace storage](https://docs.cloud.google.com/trace/docs/storage-manage).
* Configure default settings by using the Google Cloud CLI, Terraform, or the
  Observability API. For more information, see
  [Set defaults for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/set-defaults-for-observability-buckets).

---
## 2026-03-30

### Change

For any new project that is created on or after March 30, 2026, if the
project enables the
Cloud Trace API,
then Google Cloud Observability also enables the
[Telemetry API](https://docs.cloud.google.com/stackdriver/docs/reference/telemetry/overview).

### Feature

You can use the
[Cloud Trace API MCP server](https://docs.cloud.google.com/trace/docs/reference/mcp/mcp)
to let agents and AI applications interact with your trace data.
This feature is in [Preview](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-03-24

### Feature

The Telemetry API supports trace ingestion of up to 2.4GB per minute for the
following regions:

* asia-east1, asia-northeast1, asia-southeast1, and asia-south1
* europe-west1, europe-west2, europe-west3, and europe-west4
* us-central1, us-east4, and us-west1.

For all other regions, the Telemetry API supports trace ingestion of up to
300 MB per minute.

These regional byte-based quotas replace a global quota which limited the
number of requests per minute. To learn more, see
[Telemetry API limits and quotas](https://docs.cloud.google.com/trace/docs/quotas#telemetry-api-limits).

---
## 2026-03-19

### Feature

Google Cloud Observability has expanded the supported locations for observability buckets,
which store your trace data, to include the following:

* africa-south1
* asia-east1
* asia-east2
* asia-northeast2
* asia-northeast3
* asia-south1
* asia-south2
* asia-southeast2
* asia-southeast3
* australia-southeast2
* europe-north2
* europe-west1
* europe-west4
* europe-west6
* europe-west8
* me-central1
* northamerica-northeast2
* northamerica-south1
* southamerica-west1
* us-east5
* us-south1
* us-west2
* us-west3

For a list of supported locations, see
[Locations for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/observability-bucket-locations).

### Feature

You can create alerting policies that monitor the results of your SQL
queries. For more information, see
[Monitor your SQL query results with an alerting policy](https://docs.cloud.google.com/trace/docs/sql-in-alerting).
This feature is in public preview.

---
## 2026-03-09

### Change

You can send trace data to your Google Cloud project by using the Cloud Trace API or
the Telemetry API. These two APIs are enabled individually.

If you send trace data to the Telemetry API endpoint, then Google Cloud Observability
requires that the Cloud Trace API be enabled on your Google Cloud project before
it stores the trace data. If the Cloud Trace API is disabled, then Google Cloud Observability
discards the trace data.

To learn more, see
[APIs that ingest trace data](https://docs.cloud.google.com/trace/docs/overview#supported-apis).

---
## 2026-02-26

### Feature

For organizations, folders, and projects, you can now configure
default settings for observability buckets. Default settings let you
specify the following for new observability buckets:

* A location.
* A Cloud KMS key.

This feature is in public preview. To learn more, see
[Set defaults for observability buckets](https://docs.cloud.google.com/stackdriver/docs/observability/set-defaults-for-observability-buckets).

### Feature

You can now configure observability buckets to be in the following
[locations](https://docs.cloud.google.com/stackdriver/docs/observability/observability-bucket-locations):

* us
* eu
* us-central1
* us-west1

Your trace data is stored in an observability bucket. To learn more, see
[Trace storage overview](https://docs.cloud.google.com/trace/docs/storage-overview).

---
## 2026-02-17

### Deprecated

Starting February 18, 2026,
[trace sinks](https://docs.cloud.google.com/trace/docs/trace-export-overview) are deprecated.
For more information, see
[Export trace spans with sinks deprecation](https://docs.cloud.google.com/stackdriver/docs/deprecations/export-spans-with-sinks).

You can use the Log Analytics page, which provides a SQL query
interface, to query both your trace and log data. To learn more, see the
following documents:

* To migrate to using Log Analytics page from a sink-based
  export of trace data to BigQuery, see
  [Migrate to Log Analytics](https://docs.cloud.google.com/trace/docs/analytics-migrate).
* To query your trace data by using the Log Analytics page, see
  [Query and analyze traces](https://docs.cloud.google.com/trace/docs/analytics).
* To query your trace data by using BigQuery services, see
  [Query a linked BigQuery dataset](https://docs.cloud.google.com/trace/docs/analytics-query-linked-dataset).

---
## 2026-02-02

### Feature

You can now analyze your trace data by using the **Log Analytics**
page in the Google Cloud console. This page supports SQL queries and lets you view
your query results as a table or as a chart. Your SQL queries can also join your
trace and log data. This feature is in Public Preview.

To learn more about analyzing and viewing trace data,
see the following documents:

* [Query and analyze traces](https://docs.cloud.google.com/trace/docs/analytics)
* [Find and explore traces by using the Trace Explorer](https://docs.cloud.google.com/trace/docs/finding-traces)

### Feature

Cloud Trace now stores your trace data in an observability dataset. You can
continue to view your trace data by using the **Trace Explorer** page.
If you create a link on your dataset, then you can use services like
BigQuery to query and analyze your trace data.
To learn more, see the following documents:

* [Trace storage overview](https://docs.cloud.google.com/trace/docs/storage-overview)
* [Manage trace storage](https://docs.cloud.google.com/trace/docs/storage-manage)
* [Query a linked BigQuery dataset](https://docs.cloud.google.com/trace/docs/analytics-query-linked-dataset)

---
## 2026-01-26

### Change

To support correlation between log and trace data, the following changes have
been made:

* The required format for the `LogEntry.trace` field has been relaxed. The
  preferred format for this field is the trace ID. However, you can continue
  to provide the full resource name. For more information, see
  [`LogEntry`](https://docs.cloud.google.com/logging/docs/reference/v2/rest/v2/LogEntry).
* If you open the **Trace Details flyout** page by using options provided in a
  log entry, then the resources listed in the default trace scope are searched
  for the trace data.
* If you open the **Logs Explorer** page by using options on span data, then
  the resources listed in the default log scope are searched for log data.

To learn more about default scopes, see
[Configure observability scopes for multi-project queries](https://docs.cloud.google.com/stackdriver/docs/observability/scopes).

---
## 2026-01-05

### Feature

You can now collect, view, and analyze multimodal prompts and responses from
your agentic applications that use the LangGraph or Agent Development Kit (ADK)
frameworks. This feature is in [Public Preview](https://cloud.google.com/products#product-launch-stages).

To learn more, see the following documents:

* [Collect and view multimodal prompts and responses](https://docs.cloud.google.com/trace/docs/collect-view-multimodal-prompts-responses)
* [Instrument generative AI applications](https://docs.cloud.google.com/stackdriver/docs/instrumentation/ai-agent-overview)

---
## 2025-12-15

### Feature

The Trace Explorer has been updated to include annotations that let you
identify App Hub-registered services and workloads. The link provided
with a service or workload lets you open the corresponding
Application Monitoring dashboard. To learn more, see the following documents:

* [Find and explore traces](https://docs.cloud.google.com/trace/docs/finding-traces) describes how to
  use the Trace Explorer page to filter and explore your trace data.
* [Application Monitoring overview](https://docs.cloud.google.com/monitoring/docs/about-application-monitoring).
* [View application telemetry](https://docs.cloud.google.com/monitoring/docs/application-monitoring)
  describes how to view the telemetry for a registered application.

---
## 2025-11-06

### Feature

You can now collect, view, and analyze prompts and responses from your agentic
applications when they are built with the Agent Development Kit (ADK).
This feature is in Public Preview.

[Collect and view multimodal prompts and responses](https://docs.cloud.google.com/trace/docs/collect-view-multimodal-prompts-responses)
describes how to do the following:

* Configure your project and ADK to collect multimodal data.
* View a conversation and the multimodal data by using the Trace Explorer.
* Find log entries that contain references to multimodal data.
* Query your prompts and responses by using BigQuery.
* Evaluate your prompts and responses by using the Vertex AI SDK for Python.

---
## 2025-08-27

### Feature

You can now create and manage the trace scope programmatically. This feature
is in Public Preview. For more information, see the following documents:

* [Create and manage trace scopes](https://cloud.google.com/trace/docs/trace-scope/create-and-manage)
* [Trace scopes API overview](https://cloud.google.com/stackdriver/docs/reference/observability/api/rest/v1/projects.locations.traceScopes)

---
## 2025-07-17

### Feature

Application-specific resource attributes are attached to your trace data when
your App Hub applications use supported Google Cloud resources,
or when you instrument an application with OpenTelemetry and use the
Google Cloud Telemetry endpoint. You can use the Trace Explorer to filter
by your application, your service, or your workload. To learn more, see the
following:

* [Find and explore traces](https://cloud.google.com/trace/docs/finding-traces)
* [Application Monitoring overview](https://cloud.google.com/monitoring/docs/about-application-monitoring)
* [View application telemetry](https://cloud.google.com/monitoring/docs/application-monitoring)
* [Telemetry (OTLP) API overview](https://cloud.google.com/stackdriver/docs/reference/telemetry/overview)

---
## 2025-06-13

### Changed

The **Analysis reports** page has been removed.
To analyze your trace data, use the **Trace explorer** page.
You can use filters and the time-range selector to view
and analyze historical data.

---
## 2025-05-27

### Feature

Learn how to instrument your generative AI applications by using OpenTelemetry
and the LangGraph framework to collect information about the actions taken by
your AI agent. You can view generative AI events by using the
**Trace Explorer**:

* [Instrument generative AI applications](https://cloud.google.com/stackdriver/docs/instrumentation/ai-agent-overview)
* [Instrument a LangGraph ReAct Agent with OpenTelemetry](https://cloud.google.com/stackdriver/docs/instrumentation/ai-agent-langgraph)
* [View generative AI events](https://cloud.google.com/trace/docs/finding-traces#view_generative_ai_events)

---
