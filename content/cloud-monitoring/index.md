# Cloud Monitoring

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
## 2026-12-04

### Feature

Cloud Monitoring automatically synchronizes a management project's metrics scope
with its member projects, provided quota is available.
This feature is in [Preview](https://docs.cloud.google.com/products#product-launch-stages).
For more information, see
[Metrics scopes for management projects](https://docs.cloud.google.com/monitoring/settings/metrics-scope-for-management-projects).

---
## 2026-11-17

### Change

Ops Agent version 2.72.0 changed the processing of all supported logging
pipelines from the Logging Agent service to the Metric Agent service.
When you upgrade from an earlier version of the Ops Agent to version 2.72.0
or later, you will see duplicated logs for a period, because each service
maintains its own record of the logs it has processed. This is expected.
If the duplicated logs are causing problems, then you can temporarily
reconfigure the agent to continue using the Logging Agent service.
For more information, see
[Upgraded logging pipelines](https://docs.cloud.google.com/monitoring/agent/ops-agent/troubleshoot-run-ingest#upgraded-logging).

---
## 2026-11-12

### Feature

Creating SQL-based alerting policies to monitor your Observability Analytics
query results in Cloud Monitoring is
[generally available (GA)](https://docs.cloud.google.com/products#product-launch-stages). You can create
SQL-based alerting policies by using the Google Cloud console or the
Cloud Monitoring API.

For more information, see
[Cloud Logging: Monitor your SQL query results with an alerting
policy](https://docs.cloud.google.com/logging/docs/analyze/sql-in-alerting) and
[Cloud Trace: Monitor your SQL query results with an alerting
policy](https://docs.cloud.google.com/trace/docs/sql-in-alerting).

---
## 2026-11-10

### Feature

VM Extension Manager extension policies for the Ops Agent
are now available at the folder and organization levels in
[Preview](https://docs.cloud.google.com/products#product-launch-stages).
Extension policies provide zonal and global Ops Agent installation,
version upgrades, and configuration management. For more information, see
[VM Extension Manager policies for the
Ops Agent](https://docs.cloud.google.com/monitoring/agent/ops-agent/agent-vmem-policies).

In addition, new read-only APIs are available in
[Preview](https://docs.cloud.google.com/products#product-launch-stages) for querying the details and
status of installed VM extensions. For more information, see
[View extension details and status](https://docs.cloud.google.com/monitoring/agent/ops-agent/view-agent-vmem-extension-state).

---
## 2026-10-23

### Fixed

Ops Agent version 2.73.0 includes patches for a Go vulnerability involving
system root certificates,
[CVE-2026-111943](https://www.cve.org/CVERecord?id=CVE-2026-111943). For more
information, see [Ops Agent 2.73.0 notes](https://github.com/GoogleCloudPlatform/ops-agent/releases/tag/2.73.0).

---
## 2026-10-06

### Feature

Bulk registration of discovered services and workloads to an App Hub
application is [generally available (GA)](https://docs.cloud.google.com/products#product-launch-stages).
For more information, see
[Register one or more discovered services or workloads](https://docs.cloud.google.com/monitoring/docs/application-monitoring#register).

---
## 2026-09-30

### Announcement

The [application topology graph](https://docs.cloud.google.com/stackdriver/docs/observability/application-topology)
is now [generally available (GA)](https://docs.cloud.google.com/products#product-launch-stages). This graph
helps you to understand relationships between applications, services, and
workloads, and shows you traffic flow and incidents in the context of your
applications.

---
## 2026-09-28

### Deprecated

The legacy Monitoring agent has officially reached its end of support. All
standard maintenance and regular bug fixes for the agent have ceased. We
recommend migrating to one of the [supported
alternatives](https://docs.cloud.google.com/monitoring/agent/index). For more information about this
deprecation, see [Legacy Monitoring and Logging agent end of
support](https://docs.cloud.google.com/stackdriver/docs/deprecations/legacy-agents).

---
## 2026-09-14

### Feature

Starting with version 2.71.0, you can use an Ops Agent configuration option
to export your metrics, logs, and traces by using the OpenTelemetry-based
[Telemetry API](https://docs.cloud.google.com/stackdriver/docs/reference/telemetry/overview) rather than
by using the Cloud Monitoring API, Logging API, or Trace API
For more information, see
[Use the Telemetry API](https://docs.cloud.google.com/monitoring/agent/ops-agent/use-telemetry-api).

---
## 2026-09-09

### Feature

A chart on a dashboard can override the dashboard's time-range setting. This
feature lets you view trends over a long period or metric data with low
sampling rates alongside charts that show only recent data, and is
[Generally Available (GA)](https://cloud.google.com/products#product-launch-stages).

For more information, see the following documents:

* Google Cloud console: [Set a time-range override for a chart or group](https://docs.cloud.google.com/monitoring/charts/chart-view-options#override-dashboard-time-range)
* API: [Dashboard with an `XyChart` widget that sets a time-range override](https://docs.cloud.google.com/monitoring/dashboards/api-examples#dashboard_with_a_time_range)

---
## 2026-09-01

### Feature

You can opt out of alert notifications from an SMS notification channel by
sending a text message to the phone number associated with the notification
channel. For more information, see
[Opt out of SMS notifications](monitoring/alerts/sms-opt-out).

---
## 2026-08-26

### Change

VM Extension Manager extension policies for the Ops Agent are
[Generally Available (GA)](https://docs.cloud.google.com/products#product-launch-stages).
Extension policies provide zonal and project-wide Ops Agent installation,
version upgrades, and configuration management. For more information, see
[Install and manage the Ops Agent by using
VM Extension Manager policies](https://docs.cloud.google.com/monitoring/agent/ops-agent/agent-vmem-policies).

---
## 2026-08-05

### Announcement

The Telemetry API for metric ingestion is
[generally available (GA)](https://docs.cloud.google.com/products#product-launch-stages).
You can ingest OTLP metrics into Cloud Monitoring by using an
OpenTelemetry Collector, an OTLP exporter, and the Telemetry API. For more
information, see
[OTLP metric ingestion overview](https://docs.cloud.google.com/stackdriver/docs/otlp-metrics/overview).

---
## 2026-06-29

### Feature

Alerting policies based on PromQL queries can now operate over more than
25 hours of data. For more information, see
[Query over 2 years of metric data](https://docs.cloud.google.com/monitoring/alerts/using-promql#promql-2years)
and [Limits for alerting](https://docs.cloud.google.com/monitoring/quotas#alerting_uptime_limits).

---
## 2026-06-25

### Feature

Support for applying role-based access controls (RBAC) to
Cloud Monitoring dashboards and alerting policies using Tags is
[generally available](https://docs.cloud.google.com/products#product-launch-stages).

You can use Tags to protect Terraform-managed
Cloud Monitoring resources and configure team-scoped access. For more
information, see
[Use Tags to control access to resources](https://docs.cloud.google.com/monitoring/docs/access-control-with-tags).

---
## 2026-06-22

### Feature

Metrics Explorer can automatically break down a chart into a series of tiles,
with each displaying time-series data for a specific label key. This view helps
you identify spikes, dips, or trends that the aggregation settings might
otherwise hide.

To learn more, see
[Break down a chart by labels](https://docs.cloud.google.com/monitoring/charts/breakdown-chart-by-labels).

---
## 2026-06-12

### Change

All `agent.googleapis.com/processes` metrics are retained for 24 months. For
more information, see [Data retention](https://docs.cloud.google.com/monitoring/quotas#data_retention_policy).

---
## 2026-06-05

### Feature

Custom dashboards can display trace data. You can view individual spans or
aggregated data. This feature is
[public preview](https://docs.cloud.google.com/products#product-launch-stages).
For more information, see the following:

* [Display trace data (Google Cloud console)](https://docs.cloud.google.com/monitoring/dashboards/display-traces-on-dashboards)
* [Dashboard with trace data (API)](https://docs.cloud.google.com/monitoring/dashboards/api-examples#dashboard-with-trace-data)

---
## 2026-06-02

### Feature

Support for **Histogram** widgets on custom dashboards is
[generally available](https://docs.cloud.google.com/products#product-launch-stages). These widgets extract
the most recent value from each time series, group those values into ranges,
and then provide a graphical representation of the result. Unlike tables or
other widgets that display the most recent values, **Histograms** display
information about the relative frequency of ranges of values.

This widget is one of several visualizations that you can use to display the
most recent values. For more information, see the following documents:

* [Configure a histogram (Google Cloud console)](https://docs.cloud.google.com/monitoring/charts#add_histogram)
* [Dashboard with an XyChart configured as a histogram (API)](https://docs.cloud.google.com/monitoring/dashboards/api-examples#dashboard_with_a_histogram_widget)

---
## 2026-06-01

### Feature

The details page for a span can display the call hierarchy of a trace by using a
directed acyclic graph (DAG). If you view an Application Monitoring dashboard
and explore the trace data that it displays, the flyout supports the DAG option.
If you open the **Trace Explorer** page and explore a span, the DAG option is
also available.

For more information, see the following:

* [Application Monitoring: Explore a trace](https://docs.cloud.google.com/monitoring/docs/application-monitoring#explore-trace)
* [Trace Explorer: Explore a trace](https://docs.cloud.google.com/trace/docs/finding-traces#explore)

---
## 2026-05-15

### Feature

Starting with version 2.66.0, the Ops Agent can export your metrics and logs
by using the OpenTelemetry-based
[Telemetry API](https://docs.cloud.google.com/stackdriver/docs/reference/telemetry/overview) rather than
by using the Cloud Monitoring API and Cloud Logging API. During the preview
[Preview](https://docs.cloud.google.com/products#product-launch-stages) period, you can opt-in to using
the Telemetry API. For more information, see
[Use the Telemetry API](https://docs.cloud.google.com/monitoring/agent/ops-agent/use-telemetry-api).

---
## 2026-04-23

### Feature

The [Cloud Monitoring API MCP server](https://docs.cloud.google.com/monitoring/api/ref_v3_mcp/mcp) is
generally available (GA). To learn about using the Monitoring MCP server
to let agents and AI applications interact with your metrics data, see
[Use the Cloud Monitoring remote MCP server](https://docs.cloud.google.com/monitoring/docs/use-monitoring-mcp).

---
## 2026-04-22

### Feature

Application Monitoring in Google Cloud provides both agent observability and
application observability. Your Application Monitoring dashboards display
performance metrics, including the error rates and token usage of your
AI resources. Those metrics can help you understand the health and performance
of your AI resources.

To learn more, see the following:

* [Agent observability](https://docs.cloud.google.com/stackdriver/docs/observability/agent-observability)
* [Application Monitoring overview](https://docs.cloud.google.com/monitoring/docs/about-application-monitoring)
* [Investigate applications, services, and workloads](https://docs.cloud.google.com/stackdriver/docs/observability/application-monitoring)
* [View AI resources](https://docs.cloud.google.com/stackdriver/docs/observability/application-monitoring-ai-resources)

---
## 2026-04-13

### Feature

Application Monitoring can display a single, dynamic topology map showing your
App Hub applications and your registered and discovered services and
workloads. This interactive map identifies services and workloads that have open
incidents. It also displays the error rates and P95 latency between your
services and workloads.

To learn more, see the following:

* [View application topology](https://docs.cloud.google.com/monitoring/docs/application-topology)
* [Application Monitoring overview](https://docs.cloud.google.com/monitoring/docs/about-application-monitoring)
* [View application telemetry](https://docs.cloud.google.com/monitoring/docs/application-monitoring)

---
## 2026-04-03

### Feature

Application Monitoring has added a **Services and Workloads** tab, which
lists your registered and discovered services and workloads. From this tab,
you can do the following:

* Register discovered services and workloads.
* Search for services and workloads by functional type, such as `Agent` or
  `MCP server`.
* Open dashboards that display telemetry. For discovered
  services and workload, Google Cloud Observability uses the
  [Cloud Asset Inventory name](https://docs.cloud.google.com/asset-inventory/docs/asset-names)
  to identify relevant information.

To learn more, see the following:

* [List registered and discovered services and workloads](https://docs.cloud.google.com/monitoring/docs/application-monitoring#list-reg-disc)
* [Application Monitoring overview](https://docs.cloud.google.com/monitoring/docs/about-application-monitoring)
* [View application telemetry](https://docs.cloud.google.com/monitoring/docs/application-monitoring)

---
## 2026-04-02

### Feature

Application Monitoring has added support for the following resources:

* Vertex AI Workbench
* GKE Gateway
* GKE Ingress
* Layer 7 cross-regional Application Load Balancers

Additionally, dashboards for Kubernetes workloads display L4 and L7 traffic
metrics, when both are available. For more information, see
[Application Monitoring supported infrastructure](https://docs.cloud.google.com/monitoring/docs/application-monitoring-services).

---
## 2026-03-30

### Change

For any new project that is created on or after March 30, 2026, if the
project enables the
Cloud Monitoring API,
[Telemetry API](https://docs.cloud.google.com/stackdriver/docs/reference/telemetry/overview).

---
## 2026-03-24

### Feature

The Telemetry API's supports up to 60,000 metric-ingestion requests per minute
per region. The regional quota replaces the global quota. To learn more, see
[Telemetry API quotas and limits for metric ingestion](https://docs.cloud.google.com/monitoring/quotas#telemetry-api-metric-limits).

---
## 2026-03-09

### Feature

You can configure legend templates for PromQL-formatted charts.
To learn more, see
[Configure the name of a legend column](https://docs.cloud.google.com/monitoring/charts/working-with-legends#descr_template).

---
## 2026-03-02

### Feature

The SQL queries issued by **Observability Analytics** can now use a
system-defined variable which resolves to the project ID. If a dashboard
template uses the project ID variable, then you don't need to update
the SQL query after installing the template.

For more information, see the following documents:

* [Google Cloud console: Charts with SQL queries](https://docs.cloud.google.com/monitoring/dashboards/filter-permanent#sql)
* [API: Charts with SQL queries](https://docs.cloud.google.com/monitoring/dashboards/api-dashboard#sql)

---
## 2026-02-06

### Feature

You can now ingest OTLP metrics into Cloud Monitoring by using an
OpenTelemetry Collector, an OTLP exporter, and the Telemetry API. For more
information, see
[OTLP metric ingestion overview](https://docs.cloud.google.com/stackdriver/docs/otlp-metrics/overview).
The Telemetry API for metric ingestion is in [Preview](https://docs.cloud.google.com/products#product-launch-stages).

### Feature

You can use the [Cloud Monitoring API MCP server](https://docs.cloud.google.com/monitoring/api/ref_v3_mcp/mcp)
to let agents and AI applications interact with your time series data.
This feature is in [Preview](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-01-26

### Feature

You can now install and manage the Ops Agent on virtual machines across zones in
your Google Cloud project by using global VM Extension Manager extension
policies. Global and zonal extension policies can keep the installed version
of the agent current, keep a specified version of the agent installed, and
other tasks. For more information, see
[Install and manage the Ops Agent by using
VM Extension Manager policies](https://docs.cloud.google.com/monitoring/agent/ops-agent/agent-vmem-policies).

---
## 2026-01-21

### Feature

Your Application Monitoring dashboards now display the trace spans that are
associated with your registered App Hub applications. The display
includes annotations that let you identify services and workloads. You can also
open the Trace Explorer page from your Application Monitoring dashboards.
To learn more, see the following documents:

* [Application Monitoring overview](https://docs.cloud.google.com/monitoring/docs/about-application-monitoring).
* [View application telemetry](https://docs.cloud.google.com/monitoring/docs/application-monitoring).
* [Find and explore traces](https://docs.cloud.google.com/trace/docs/finding-traces) describes how to
  use the Trace Explorer page to filter and explore your trace data.

---
## 2025-12-16

### Other

On December 15, 2025, it was announced that your Application Monitoring
dashboards will display the trace spans that are associated with your
registered App Hub applications. Those dashboards don't display
trace data. To view your trace data, use the Trace Explorer page.

---
## 2025-12-15

### Feature

Your Application Monitoring dashboards now display the trace spans that are
associated with your registered App Hub applications. The display
includes annotations that let you identify services and workloads. You can also
open the Trace Explorer page from your Application Monitoring dashboards.
To learn more, see the following documents:

* [Application Monitoring overview](https://docs.cloud.google.com/monitoring/docs/about-application-monitoring).
* [View application telemetry](https://docs.cloud.google.com/monitoring/docs/application-monitoring).
* [Find and explore traces](https://docs.cloud.google.com/trace/docs/finding-traces) describes how to
  use the Trace Explorer page to filter and explore your trace data.

---
## 2025-12-11

### Feature

You can now add a widget to a dashboard that lets you manage the settings for
a variable. To learn more, see the following documents:

* [Google Cloud console: Add widget to manage the value of a variable](https://docs.cloud.google.com/monitoring/dashboards/filter-permanent#add-filter-control-widget)
* [API: Dashboard with a FilterControl widget](https://docs.cloud.google.com/monitoring/dashboards/api-examples#dashboard_with_filter_control)

### Feature

The Google Cloud CLI (`gcloud`) commands to manage
Cloud Monitoring alerting policies are now generally available.
For more information, see [`gcloud monitoring
policies`](https://docs.cloud.google.com/sdk/gcloud/reference/monitoring/policies).

---
## 2025-12-08

### Feature

You can now install and manage the Ops Agent on virtual machines in
a specified zone by using VM Extension Manager extension policies.
You can use extension policies to keep the installed version of the agent
current, keep a specified version of the agent installed, and other tasks.
For more information, see [Install and manage the Ops Agent by using
VM Extension Manager policies](https://docs.cloud.google.com/monitoring/agent/ops-agent/agent-vmem-policies).

---
## 2025-11-04

### Feature

You can now view the topology for applications that you register with
App Hub. The topology map provides a graphical view of the
relationships between the services and workloads in your App Hub
application. The topology map also displays alerts and traffic latency,
which can help you understand how
your application is performing and diagnose issues.
This feature is in Public Preview.

To learn more, see the following:

* [View application topology](https://docs.cloud.google.com/monitoring/docs/application-topology)
* [Application Monitoring overview](https://docs.cloud.google.com/monitoring/docs/about-application-monitoring)

---
## 2025-10-23

### Feature

You can now use the Google Cloud CLI and the Cloud Monitoring API to list
incidents and get incident details. This feature is in Public
Preview. For more information, see the following pages:

* [Incidents for metric-based alerting policies](https://docs.cloud.google.com/monitoring/alerts/incidents-events)
* [`gcloud` documentation](https://docs.cloud.google.com/sdk/gcloud/reference/alpha/monitoring/alerts)
* [API documentation](https://docs.cloud.google.com/monitoring/api/ref_v3/rest/v3/projects.alerts)

---
## 2025-10-02

### Feature

Application Monitoring is now
[generally available (GA)](https://cloud.google.com/products#product-launch-stages).
Application Monitoring lets you monitor the resources and infrastructure from
the perspective of an [App Hub](https://docs.cloud.google.com/app-hub/docs/overview) application. The
out-of-the-box dashboards that Application Monitoring creates can help you
understand how your application's resources are performing, and they can help
you diagnose issues.

* [Application Monitoring overview](https://docs.cloud.google.com/monitoring/docs/about-application-monitoring)
  provides a brief overview of this feature.
* [Set up application monitoring](https://docs.cloud.google.com/monitoring/docs/setup-application-monitoring)
  describes how to configure an observability scope so that you have an
  aggregated view of your log, metric, and trace data.
* [View application telemetry](https://docs.cloud.google.com/monitoring/docs/application-monitoring)
  describes the labels attached to your telemetry data and provides guidance
  about how to explore the OOTB dashboards.
* [Supported infrastructure](https://docs.cloud.google.com/monitoring/docs/application-monitoring-services).

---
## 2025-09-15

### Feature

When viewing a chart, you can now open a flyout that displays the chart and
related log entries. To explore your metric and log data in more detail,
you can then use the toolbars and menus in the flyout. To learn more,
see the following:

* [Correlate metric and log data](https://cloud.google.com/monitoring/charts/working-with-charts#correlate-telemetry)
* [Explore application telemetry](https://cloud.google.com/monitoring/docs/application-monitoring#explore-application)

---
## 2025-08-25

### Feature

Your Application Monitoring dashboards will display latency, error rates, and
traffic level for workloads deployed on Google Kubernetes Engine, when you
instrument your application with OpenTelemetry. To learn more, see
[Instrument an application for Application Monitoring](https://cloud.google.com/monitoring/docs/instrument-for-application-monitoring).

---
## 2025-08-21

### Feature

The following infrastructure is now integrated with Application Monitoring,
which is in public preview.

* AlloyDB for PostgreSQL clusters and services
* Bigtable clusters and services
* Dataproc Metastore services
* Cloud Deploy delivery pipelines
* Firestore databases
* Secret Manager secrets

To learn more, see
[Application Monitoring overview](https://cloud.google.com/monitoring/docs/about-application-monitoring)
and
[Supported infrastructure](https://cloud.google.com/monitoring/docs/application-monitoring-services).

---
## 2025-08-05

### Feature

You can now use the [`time_series_billed_for_queries_count`](https://cloud.google.com/monitoring/api/metrics_gcp_i_o#monitoring/billing/time_series_billed_for_queries_count)
metric to estimate charges based on the number of time series that have been
queried. For more information, see [View the number of time series billed
for queries](https://cloud.google.com/stackdriver/estimating-bills#mon-billable-api-reads).

Billing by time series queried isn't enforced until October 2, 2025. For
more information, see [Cloud Monitoring pricing summary](https://cloud.google.com/stackdriver/pricing#monitoring-pricing-summary).

---
## 2025-07-24

### Feature

You can now monitor and understand the costs and utilization of resources in
your Google Cloud project or App Hub application
by using the Cost Explorer. This feature is in Public Preview. For more
information, see [Optimize costs with the Cost Explorer](https://cloud.google.com//stackdriver/docs/costs/optimize-costs).

---
## 2025-07-17

### Feature

Application-specific resource attributes are attached to your trace data when
your App Hub applications use supported Google Cloud resources,
or when you instrument an application with OpenTelemetry and use the
Google Cloud Telemetry endpoint. To learn more, see the following:

* [Application Monitoring overview](https://cloud.google.com/monitoring/docs/about-application-monitoring)
* [View application telemetry](https://cloud.google.com/monitoring/docs/application-monitoring)
* [Find and explore traces](https://cloud.google.com/trace/docs/finding-traces)
* [Telemetry (OTLP) API overview](https://cloud.google.com/stackdriver/docs/reference/telemetry/overview)

---
## 2025-06-02

### Feature

You can now add treemap widgets to your custom dashboards. Treemaps display the
most recent value of aggregated data as a series of nested rectangles, the
color saturation of a rectangle is proportional to the represented value.
For more information, see the following:

* [Display the most recent value as a treemap](https://cloud.google.com/monitoring/charts#dashboard_with_a_treemap_widget)
* [API: Dashboard with a Treemap widget](https://cloud.google.com/monitoring/dashboards/api-examples#dashboard_with_a_treemap_widget)

---
