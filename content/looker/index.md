# Looker

## 2026-12-02

### Announcement

The following breaking changes apply to Looker 26.24 and Looker 26.18 ESR.

### Breaking

On Looker-hosted instances,
[database connections](https://docs.cloud.google.com/looker/docs/connecting-to-your-db) block the
`clientCertificateKeyStoreUrl` parameter for MariaDB-driver dialects (MySQL,
MariaDB, SingleStore, Amazon RDS for MySQL, Amazon Aurora MySQL, and Cloud SQL
for MySQL) and the `sslpasswordcallback` parameter for PostgreSQL-driver
dialects (PostgreSQL, AlloyDB for PostgreSQL, Cloud SQL for PostgreSQL, Amazon
RDS for PostgreSQL, Amazon Aurora PostgreSQL, Microsoft Azure PostgreSQL, and
Greenplum). The PostgreSQL-driver `sslfactory` and `sslhostnameverifier`
parameters and the Amazon Redshift `sslFactory` parameter accept only built-in
driver SSL classes. These restrictions are off by default on customer-hosted
instances.

### Breaking

The Looker API
[`login` endpoint](https://docs.cloud.google.com/looker/docs/reference/looker-api/latest/methods/ApiAuth/login)
requires the `client_id` and `client_secret` parameters in an
`application/x-www-form-urlencoded` request body. Looker ignores credentials
that are passed in the URL query string and returns an HTTP `404 Not Found`
status code. For more information, see
[Looker API troubleshooting](https://docs.cloud.google.com/looker/docs/api-troubleshooting).

### Breaking

When you enable **OAuth** or change the **Mail server**, **Port**,
**OAuth client ID**, or **Token URL** fields in
[custom SMTP settings](https://docs.cloud.google.com/looker/docs/admin-panel-platform-smtp) or through the
[`set_smtp_settings` endpoint](https://docs.cloud.google.com/looker/docs/reference/looker-api/latest/methods/Config/set_smtp_settings),
you must re-enter the **OAuth client secret** value to save or test the
configuration. Switching from **OAuth** to **Basic authentication** deletes
stored OAuth credentials.

### Breaking

For [dashboard tile notes](https://docs.cloud.google.com/looker/docs/editing-user-defined-dashboards) that
appear on hover, Looker strips `style` and `table` HTML elements and `style`,
`class`, and `id` attributes and limits note height to 300 px. Hover notes
include **On icon hover** notes, notes on compact KPI (Single Value) tiles
(150 px or shorter on granular layouts, or 120 px or shorter on
classic layouts), and notes on public Looks. Non-hover tile notes remain
unchanged. For details, see [HTML sanitization](https://docs.cloud.google.com/looker/docs/html-sanitization).

### Breaking

To retrieve generated SQL for a query with the `result_format` parameter set
to `sql`, you must have the model-specific
[`see_sql` permission](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#see_sql) for the
query's model. This requirement applies to embedded Look SQL and to Looker API
endpoints, including
[`run_query`](https://docs.cloud.google.com/looker/docs/reference/looker-api/latest/methods/Query/run_query),
[`run_inline_query`](https://docs.cloud.google.com/looker/docs/reference/looker-api/latest/methods/Query/run_inline_query),
[`run_url_encoded_query`](https://docs.cloud.google.com/looker/docs/reference/looker-api/latest/methods/Query/run_url_encoded_query),
[`create_query_task`](https://docs.cloud.google.com/looker/docs/reference/looker-api/latest/methods/Query/create_query_task),
and
[`query_task_results`](https://docs.cloud.google.com/looker/docs/reference/looker-api/latest/methods/Query/query_task_results).
For [merged queries](https://docs.cloud.google.com/looker/docs/merged-results), you must have the `see_sql`
permission for every source query's model. If you don't have the required
`see_sql` permission, Looker returns an HTTP `404 Not Found` status code.

This issue was added on December 14, 2026.

### Announcement

Starting December 2, 2026, Google Cloud deploys time-sensitive mandatory
maintenance updates for Looker (Google Cloud core) and Looker-hosted Looker
(original) instances, and requires manual upgrades for customer-hosted Looker
(original) instances. Updates to Looker (Google Cloud core) and Looker-hosted
instances occur on an accelerated schedule between December 2, 2026, and
December 16, 2026. Before December 16, 2026, you must manually upgrade
customer-hosted instances. As of December 16, 2026, versions earlier than Looker
26.24, except the Looker 26.18
[Extended Support Release (ESR)](https://docs.cloud.google.com/looker/docs/standard-extended-support-release-program-overview),
are no longer supported. You can refer to [Version release dates](https://docs.cloud.google.com/looker/docs/looker-versions) to view a Looker version mapping table to find relevant release notes for your upgrade.

**Looker (Google Cloud core) and Looker-hosted non-ESR instances**: Google Cloud
automatically upgrades your Looker (Google Cloud core) and Looker-hosted non-ESR
Looker (original) instances to Looker 26.24 between December 2, 2026, and
December 16, 2026. Note the following maintenance details and potential impact:

* Looker performs updates during standard or configured maintenance windows
  for your Looker instances. However, Looker doesn't honor maintenance
  exclusion windows, maintenance deferrals, deny maintenance periods, or
  other version update holds during this mandatory update.
* Instances might experience temporary downtime during the maintenance update
  between December 2, 2026, and December 16, 2026. Upgrades that span
  multiple minor versions might require extended downtime.
* Instances that upgrade from earlier versions might behave differently
  across application features.

To minimize disruption for Looker (Google Cloud core) and Looker-hosted non-ESR
instances, complete the following steps:

1. To identify required changes, review the
   [Looker release notes](https://docs.cloud.google.com/looker/docs/release-notes) for each version between
   your current version and Looker 26.24.
2. After the update, test your critical workflows, focusing on dashboards,
   schedules, embedded content, and database connections.

**Looker-hosted ESR instances**: Google Cloud automatically upgrades your
hosted ESR instances between December 2, 2026, and December 16, 2026. Instances
that run Looker 26.18 ESR or earlier move to Looker 26.18 ESR, and instances
that run a version later than Looker 26.18 ESR move to Looker 26.24. This
mandatory update applies to all hosted ESR instances, including instances with
existing holds or exclusions. Note the following maintenance details and
potential impact:

* Although Looker schedules updates during standard or configured maintenance
  windows when possible, updates might occur outside your preferred
  maintenance window between December 2, 2026, and December 16, 2026. Looker
  doesn't honor maintenance exclusion windows, maintenance deferrals, or
  other version update holds during this mandatory update.
* Instances might experience temporary downtime during the maintenance update.
  Upgrades that span multiple minor versions might require extended downtime.
* Instances that upgrade from earlier versions might behave differently
  across reporting and application integrations.

To minimize disruption for Looker-hosted ESR instances, complete the following
steps:

1. To identify required changes, review the
   [Looker release notes](https://docs.cloud.google.com/looker/docs/release-notes) for each version between
   your current version and Looker 26.18 ESR. If your instance runs a version
   later than Looker 26.18 ESR, review the release notes through Looker 26.24.
2. After the update, test your critical workflows, focusing on dashboards,
   schedules, embedded content, and database connections.

**Customer-hosted instances**: Starting December 2, 2026, updated builds are
available only for Looker 26.24 and Looker 26.18 ESR. Versions other than Looker
26.24 and Looker 26.18 ESR are deprecated as of December 2, 2026, and won't
receive updated builds. Before December 16, 2026, you must manually upgrade your
customer-hosted instances to Looker 26.24 or Looker 26.18 ESR. Note the
following timeline details and potential impact:

* As of December 16, 2026, all versions earlier than Looker 26.24, except
  Looker 26.18 ESR, are no longer supported.
* Instances might experience temporary downtime while you restart them to
  apply the updated build. Downtime duration depends on your current Looker
  version and environment size.
* Upgrading from earlier Looker versions to Looker 26.24 or Looker 26.18 ESR
  might introduce behavioral differences depending on your application and
  usage.

To minimize disruption and upgrade your customer-hosted instances, complete the
following steps:

1. To identify required changes, review the
   [Looker release notes](https://docs.cloud.google.com/looker/docs/release-notes) for each version between
   your current version and your target version (Looker 26.24 or Looker 26.18
   ESR).
2. Starting December 2, 2026, download the Looker 26.24 or Looker 26.18 ESR
   JAR files. This accelerated schedule replaces the earlier December 8, 2026,
   Looker 26.24 download date announced on November 6, 2026. For instructions,
   see
   [Downloading the Looker JAR files](https://docs.cloud.google.com/looker/docs/downloading-looker-jar-files).
3. Before you upgrade production, test the update in a staging or test
   environment. Focus on key dashboards, scheduled jobs, embedded content,
   custom integrations, and database connections.
4. Before December 16, 2026, manually upgrade your production instances. For
   instructions, see
   [Updating a customer-hosted Looker instance](https://docs.cloud.google.com/looker/docs/updating-looker-instance).

If you have questions or need assistance, contact
[Cloud Customer Care](https://cloud.google.com/support-hub) or your account
team. When you contact Customer Care, include a reference to this mandatory
maintenance update, your Looker hostname or project ID, and your current Looker
version.

### Breaking

Queries that substitute a
[user attribute](https://docs.cloud.google.com/looker/docs/admin-panel-users-user-attributes) directly into
the LookML
[`sql_table_name` parameter](https://docs.cloud.google.com/looker/docs/reference/param-view-sql-table-name)
by using [Liquid](https://docs.cloud.google.com/looker/docs/liquid-variable-reference) fail when the
**User Access** setting is **Edit**. Affected queries return the following
error: `Cannot interpolate user-editable user attribute
"ATTRIBUTE_NAME" in sql_table_name.` To resolve this error,
change the **User Access** setting to **View** or **None**, replace direct
substitution with explicit
[Liquid conditionals](https://docs.cloud.google.com/looker/docs/liquid-variable-reference#two_kinds_of_liquid_usage)
(`{% if %}` or `{% case %}`), or use
a LookML [`parameter` field](https://docs.cloud.google.com/looker/docs/reference/param-field-parameter).

### Breaking

When you change the host, port, or TLS settings for
[LDAP authentication](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-ldap), either in
the **Admin** panel or by using the `test_ldap_config_auth`,
`test_ldap_config_user_auth`, or
[`update_ldap_config`](https://docs.cloud.google.com/looker/docs/reference/looker-api/latest/methods/Auth/update_ldap_config)
API endpoints, you must provide the `auth_password` parameter. Omitting the
`auth_password` parameter returns an HTTP `422 Unprocessable Entity` status
code.

---
## 2026-11-23

### Announcement

You can now [compare Conversational Analytics capabilities across multiple platforms](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-comparison) to determine the ideal offering for your use case. This guide compares functional, administrative, and security
capabilities across the Looker UI, the Looker API, and the Conversational Analytics API.

### Feature

[Single-hop, self-service migration](https://docs.cloud.google.com/looker/docs/customer-hosted-export-to-core)
from a customer-hosted Looker instance to Looker (Google Cloud core) is
available in
[Preview](https://cloud.google.com/products#product-launch-stages). You can run
a unified Python script to export and encrypt your data with a Cloud KMS
customer-managed encryption key (CMEK). After you upload the encrypted
deliverables to Cloud Storage, you can import them directly without manual
handoffs or support tickets.

---
## 2026-11-20

### Feature

Compact numbers and basic value formatting are generally available ([GA](https://cloud.google.com/products#product-launch-stages)) in the default Explore interface for instances that use Looker 26.20 and later. You can [abbreviate large values and choose a decimal precision and display format](https://docs.cloud.google.com/looker/docs/custom-formatting#using-custom-formatting-in-the-default-explore-interface) for single value, column, bar, line, scatterplot, area, waterfall, and table charts without writing an Excel-style formatting string.

---
## 2026-11-16

### Feature

[Workforce Identity Federation](https://docs.cloud.google.com/looker/docs/looker-core-workforce-identity) is generally available ([GA](https://cloud.google.com/products#product-launch-stages)) for Looker (Google Cloud core) instances that use public secure, private, or hybrid connections. You can use the Google Cloud console or Google Cloud CLI (`--workforce-auth-enabled` and `--[no-]google-auth-enabled`) to configure Workforce Identity Federation as the primary authentication method when you create or update an instance, with optional secondary Google OAuth.

---
## 2026-11-15

### Announcement

Beginning February 1, 2027, billing will be in effect for usage of Gemini-assisted features that exceeds their instance token allocation. Gemini-assisted features are a set of agentic capabilities that include Conversational Analytics and other generally available features that use Gemini.

For more information about Gemini billing management, see [Manage billing for Gemini-assisted features in Looker](https://docs.cloud.google.com/looker/docs/gemini-looker-billing-overview).
For additional pricing information, see [Looker pricing](https://cloud.google.com/looker/pricing).

---
## 2026-11-13

### Announcement

Beginning November 9, 2026, the following features will be automatically enabled for Looker (original) and Looker (Google Cloud core) instances running Looker 26.22.

### Feature

Looker (original) now supports [Google Group mirroring](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-google#mirroring), which lets administrators automatically assign Looker roles and groups that are based on Google Groups membership. The updated **Google Authentication** admin page also adds [advanced role management](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-google#advanced_role_management) and [programmatic configuration through the Looker API](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-google#configuring_google_authentication_using_the_api).

### Feature

Looker admins can now associate their Looker instance with a Google Cloud project that has a valid billing account. You can specify a Google Cloud project on your instance's [**Gemini in Looker** admin page](https://docs.cloud.google.com/looker/docs/admin-panel-platform-gil#designate-billing-project).

We recommend associating your Looker instance with a Google Cloud project to prepare for future Gemini usage billing, which begins on February 1, 2027. For more information about Gemini billing management, see [Manage billing for Gemini-assisted features in Looker](https://docs.cloud.google.com/looker/docs/gemini-looker-billing-overview).

**Note**: This release note was updated on November 16, 2026.

### Feature

Looker visualizations now support grouping rows or pivot columns that are outside of row or column limits into a consolidated "Other" category. When you use [Limit Displayed Rows](https://docs.cloud.google.com/looker/docs/table-options#limit_displayed_rows) or [Limit Displayed Pivot Columns](https://docs.cloud.google.com/looker/docs/table-options#limit_displayed_pivot_columns), select **Group remaining rows into 'Other'** or **Group remaining pivots into 'Other'** to display the top N rows or pivot columns alongside an aggregated "Other" category. You can also customize the category label and, for some chart types, choose a custom color.

Row grouping is supported on table, bar, column, line, area, scatterplot, pie, and donut multiples visualizations. Pivot grouping is supported on table, bar, column, line, area, and scatterplot visualizations.

### Feature

When you [download Looks, Explores, or dashboard tiles](https://docs.cloud.google.com/looker/docs/downloading#filter_and_query_metadata), you can include filter and query information in the downloaded file. PNG images can include a filter banner, and Excel workbooks can include query metadata and filter sheets. Dashboard editors can set the default Excel metadata option for tile downloads in the [dashboard settings](https://docs.cloud.google.com/looker/docs/editing-user-defined-dashboards#download-add-query-metadata-sheet). When you download a [tabbed dashboard as a PDF](https://docs.cloud.google.com/looker/docs/tabbed-dashboards#download-pdf), you can choose whether all dashboard filters appear at the top of the PDF or each tab's active filters appear under that tab's header.

### Feature

Looker administrators can now opt in to the [official Google BigQuery JDBC driver](https://docs.cloud.google.com/looker/docs/db-config-google-bigquery#official-jdbc-driver) ([Preview](https://cloud.google.com/products#product-launch-stages)) on [BigQuery connections](https://docs.cloud.google.com/looker/docs/db-config-google-bigquery). The new driver is built and supported by Google and will replace the current Looker legacy driver in a future release.

To try the driver, perform the following steps:

1. Open the [**Connections**](https://docs.cloud.google.com/looker/docs/admin-panel-database-connections) admin page by selecting **Admin > Database > Connections**.
2. Click the **Edit** button for a BigQuery connection. (See [Editing connections](https://docs.cloud.google.com/looker/docs/admin-panel-database-connections#editing-connections) for more information.)
3. Turn off the [**Use latest stable driver**](https://docs.cloud.google.com/looker/docs/db-config-google-bigquery#stable_driver) toggle on the connection.
4. From the [**Driver Version**](https://docs.cloud.google.com/looker/docs/connecting-to-your-db#driver-version) drop-down menu, choose one of the **BigQuery Official [Preview]** driver options.
5. Select **Test** to [check the connection](https://docs.cloud.google.com/looker/docs/db-config-google-bigquery#testing_the_connection), and then select **Update Connection**.

Note the following details:

* Existing connections continue to use the current driver unless an administrator opts in.
* You can switch back at any time by choosing the previous [driver version](https://docs.cloud.google.com/looker/docs/connecting-to-your-db#driver-version).

If you encounter an issue during the Preview of Looker support of the official BigQuery driver, report it to [cloud-looker-dialects@google.com](mailto:cloud-looker-dialects@google.com).

### Change

When you [download a dashboard as a PDF](https://docs.cloud.google.com/looker/docs/downloading#downloading_a_dashboard_as_a_pdf) or [set up a PDF dashboard delivery](https://docs.cloud.google.com/looker/docs/scheduling-and-sending-dashboards#expand_tables_to_show_all_rows), selecting **Expand tables to show all rows** makes the **Fit Page to Dashboard** option unavailable and sets **Paper Size** to **A4**, with page breaks enabled by default.

### Feature

The Sankey chart type is now generally available. Sankey charts visualize the flow and distribution of data between categories, stages, or states. Sankey charts are especially useful for analyzing multi-step pathways, such as customer journeys, website navigation flows, or resource allocations across different systems. Learn more about using [Sankey charts](https://docs.cloud.google.com/looker/docs/sankey-options) in Looker.

**Note:** This feature was not released for Looker 26.22, and will be available in a future release. This item was updated on November 16, 2026.

### Breaking

Two-factor authentication (2FA) is now enabled by default for all new and existing Looker (original) instances that use email and password authentication and that didn't opt out during the advance opt-out window. Administrators retain full control to manage or disable 2FA by using the [**Admin > Authentication > Two-Factor** panel](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-two-factor).

---
## 2026-11-11

### Announcement

The latest versions in the Looker (Google Cloud core)
[release channels](https://docs.cloud.google.com/looker/docs/looker-core-release-process#release_channels)
are beginning deployment as follows:

* Latest version in the Rapid channel: **Looker 26.24**
* Latest version in the No Channel channel: **Looker 26.24**

The latest version in the Regular channel is **Looker 26.20**.

**Note:** This item was added on November 12, 2026.

---
## 2026-10-30

### Announcement

On November 1, 2026, several Canadian provinces and territories—Manitoba,
Alberta, British Columbia, and parts of the Northwest Territories—transition to
permanent daylight saving time (DST) or remain on their summer UTC offsets
year-round. On unpatched Looker instances, these changes affect
scheduled content delivery fire times and [table
calculations](https://docs.cloud.google.com/looker/docs/table-calculations) that use `now()` with the
affected Canadian time zones (`America/Winnipeg`, `Canada/Central`,
`America/Rainy_River`, `America/Edmonton`, `Canada/Mountain`,
`America/Vancouver`, `Canada/Pacific`, and `America/Inuvik`). Patched
Looker builds update the scheduler (Ruby) and browser
(JavaScript) time zone data, while server-evaluated `now()` table calculations
on the JVM still use the bundled JDK time zone database (`tzdb 2026b`). To learn
how to upgrade to a patched Looker build or configure an
alternative schedule delivery time zone, see [2026 Canadian time zone
changes](https://docs.cloud.google.com/looker/docs/canada-permanent-dst-2026).

---
## 2026-10-29

### Announcement

Beginning October 26, 2026, the following features will be automatically
enabled for Looker (original) and Looker (Google Cloud core) instances running Looker 26.20.

### Feature

The ability to [generate a summary of an Explore by using Gemini
assistance](https://docs.cloud.google.com/looker/docs/explore-summary-gemini) is now generally available.

### Feature

The [bullet chart](https://docs.cloud.google.com/looker/docs/bullet-options) visualization type is now
generally available. Bullet charts let you evaluate a single primary metric's
performance as one or more bars and mark your goal with a target line. You can
plot both against shaded background ranges that represent performance
thresholds, such as "poor," "satisfactory," and "good." For more information,
see [Bullet chart options](https://docs.cloud.google.com/looker/docs/bullet-options).

### Feature

Looker now includes [network diagnostics](https://docs.cloud.google.com/looker/docs/admin-panel-database-connections#network-diagnostics) to help you troubleshoot database connectivity issues. When a [database connection test](https://docs.cloud.google.com/looker/docs/connecting-to-your-db#troubleshooting) fails, Looker automatically tests DNS resolution and TCP connectivity for the connection's endpoints and appends the results to the error message. To [test network reachability](https://docs.cloud.google.com/looker/docs/admin-panel-database-connections#test-network-reachability) to any hostname and port without creating a connection, Looker administrators can click **Test Reachability** on the **Connections** page.

**Note:** This item was added on October 30, 2026.

### Feature

The **Table Row Grouping** feature and the
[**Grouping** menu options](https://docs.cloud.google.com/looker/docs/table-options#grouping-menu-options)
are now generally available. The **Grouping** menu options let you display and
customize the appearance of table chart data hierarchically in groups.

### Feature

The
[**Visualization Assistant**](https://docs.cloud.google.com/looker/docs/custom-looker-visualization-gemini)
is now generally available.

### Feature

Looker Continuous Integration (CI) now supports hub-and-spoke projects. If your Looker project uses
[local project imports](https://docs.cloud.google.com/looker/docs/importing-projects#importing_local_projects)
to import files from an upstream *hub* project on the same Looker instance,
then you can use CI to automatically test downstream *spoke* projects. Testing
runs whenever a pull request is opened or updated on the hub project. This
capability lets you catch breaking changes in downstream Explores, content, or
data tests before upstream LookML changes are merged. For more information, see
[Creating a Continuous Integration suite](https://docs.cloud.google.com/looker/docs/ci-create-suite#imported-project-trigger).

### Feature

Two new legacy features,
[**Use Legacy Explore and Merge Query Experience**](https://docs.cloud.google.com/looker/docs/legacy-feature-schedule#use_legacy_explore_and_merge_query_experience)
and
[**Use Legacy Explore and Merge Query Experience for Embed**](https://docs.cloud.google.com/looker/docs/legacy-feature-schedule#use_legacy_explore_and_merge_query_experience_for_embed),
are now available for Looker (original) and Looker (Google Cloud core)
instances. These features let administrators configure Explores and merged
queries to open in the classic experience by default across an instance or in
embedded contexts. For more information, see
[Legacy feature schedule](https://docs.cloud.google.com/looker/docs/legacy-feature-schedule).

### Feature

Looker now includes a new [histogram chart](https://docs.cloud.google.com/looker/docs/histogram-options)
visualization option. A histogram chart is a graphical representation of the
data distribution of an attribute. A histogram creates intervals (bins) and
counts how many values fall into each bin.

### Feature

The [KPI (Single Value)](https://docs.cloud.google.com/looker/docs/kpi-single-value-options) chart type is
now generally available. The KPI (Single Value) chart type replaces the Single
Value chart type.

### Feature

The new Looker Explore and merge query experience is now generally available and
is the default interface for
[Explores](https://docs.cloud.google.com/looker/docs/creating-and-editing-explores) and for
[joining data from multiple queries](https://docs.cloud.google.com/looker/docs/merged-results).

### Feature

When you enter values in a string filter on dashboards, Looks, or Explores,
clicking **Done** or clicking outside the input field no longer creates a filter
chip from uncommitted text. To create a filter chip, press Enter, enter a comma
(`,`), or paste values into the input field.

### Feature

The new
[**Dashboard Tile Groups** preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#dashboard-tile-groups)
lets you
[organize related tiles into collapsible containers](https://docs.cloud.google.com/looker/docs/editing-user-defined-dashboards#organizing_tiles_into_groups)
for improved visual organization. You can move, duplicate, or delete multiple
tiles as a single unit on dashboards that use the newspaper layout. This update
also adds LookML support for programmatically managing tile groups.

### Feature

Now available in
[preview](https://cloud.google.com/products#product-launch-stages), the
[**Release Changelog**](https://docs.cloud.google.com/looker/docs/release-changelog) gives Looker users and
administrators real-time visibility into the features, behavioral changes, and
bug fixes that are available for their instance.

### Feature

The [**Legacy features** page](https://docs.cloud.google.com/looker/docs/legacy-feature-schedule) is now
available in the **Admin** panel for Looker (Google Cloud core) instances.
Legacy features that appear on the Looker (Google Cloud core) **Legacy
features** page might differ from those that are available on Looker (original)
instances. For more information, see [Looker (Google Cloud core) admin
settings](https://docs.cloud.google.com/looker/docs/looker-core-admin-looker).

### Announcement

The latest versions in the Looker (Google Cloud core) [release channels](https://docs.cloud.google.com/looker/docs/looker-core-release-process#release_channels) are beginning deployment as follows:

* Latest version in the Rapid channel: **Looker 26.22**
* Latest version in the No Channel channel: **Looker 26.22**

The latest version in the Regular channel remains **Looker 26.18**.

### Breaking

Some elements of the
[Conversational Analytics System Activity dashboard](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#conversational-analytics)
have been renamed. The dashboard layout and capabilities remain the same.

On the **Token usage** tab, the **Conversational Analytics API** value in the
**Feature** column and the **Feature Name** filter has been renamed to **Looker
API**. This value refers to the Conversational Analytics methods for the Looker
API.

This rename might cause a breaking change if you built custom dashboards that
reference the former **Feature** column or **Feature Name** filter value.

### Change

The **Use Legacy Connections Page**
[legacy feature](https://docs.cloud.google.com/looker/docs/legacy-feature-schedule#legacy_connections) and
the legacy database connection workflow have been removed. All database
connections now use the connection workflow that is described in
[Connecting Looker to your database](https://docs.cloud.google.com/looker/docs/connecting-to-your-db).

---
## 2026-10-27

### Feature

The latest version of the Looker-Excel Connector ODBC driver, version 1.0.7, is now available to download. See the [Looker-Excel Connector](https://docs.cloud.google.com/looker/docs/excel-connector#install-driver) documentation page for information.

---
## 2026-10-26

### Feature

[Looker (Google Cloud core) data lineage](https://docs.cloud.google.com/looker/docs/looker-core-lineage) is now generally available (GA). The GA launch adds end-to-end visibility for [LookML dashboards](https://docs.cloud.google.com/looker/docs/building-lookml-dashboards) and [Conversational Analytics agents](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents). Lineage enablement is now managed independently through the Data Lineage API and service-level ingestion controls, which decouples it from Looker's internal Knowledge Catalog metadata settings. For more information, see [About data lineage](https://docs.cloud.google.com/knowledge-catalog/docs/about-data-lineage).

### Feature

The [Looker-managed Model Context Protocol (MCP) server](https://docs.cloud.google.com/looker/docs/mcp) is now generally available (GA), allowing AI agents to securely interact with business data and LookML models without the need for additional middleware. This launch is supported by a new [**Manage OAuth Clients** admin page](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-oauth-clients), which provides a centralized interface for governing identity-based access for AI agents and other external applications. Administrators can now quickly enable pre-configured integrations from the Application Library or register custom OAuth clients with specific redirect URIs and group-based access controls.

---
## 2026-10-22

### Announcement

**Looker 26.22** will roll out to Looker (original) instances on the following schedule:

* Expected Looker (original) deployment start: **Monday, October 26, 2026**
* Expected Looker (original) final deployment and download available: **Monday, November 9, 2026**

The Looker 26.22 rollout for Looker (Google Cloud core) will be announced separately.

Looker 26.22 is expected to include the following changes, features, and fixes.

### Fixed

An issue has been fixed where table column options menus and search boxes appeared behind drill dialogs, which prevented users from interacting with them. This feature now performs as expected.

### Fixed

An issue has been fixed where configuring a LookML model could trigger unnecessary derived table rebuilds. This feature now performs as expected.

### Fixed

An issue has been fixed where the **Show filters** option was displayed on dashboard tiles that failed to load data in view mode. This feature now performs as expected.

### Fixed

An issue has been fixed where drilling into results that were filtered by string dimensions that contained backslashes returned zero rows. This feature now performs as expected.

### Fixed

An issue has been fixed where pivoted queries in SQL Runner could fail to render or re-pivot unexpectedly. This feature now performs as expected.

### Fixed

An issue has been fixed where the **View (Expanded / Full Screen)** option appeared in the tile action menu on embedded dashboards in view mode. This feature now performs as expected.

### Fixed

An issue has been fixed where custom visualization tiles were truncated in dashboard PDF exports when the **Expand tables to show all rows** option was enabled. This feature now performs as expected.

### Fixed

Table row group subtotals are now displayed only for sum and count measures. For other measure types (such as `averages` and `count distinct`) and table calculations, subtotals are now left blank rather than displaying an inaccurate summed value.

### Fixed

The System Activity `query_metrics` Explore now records connection acquisition time (`acquire_connection`) for queries that are canceled while waiting in the connection pool.

### Fixed

Conversational Analytics `DELETE` endpoints now return `HTTP 404 Not Found` instead of `HTTP 204 No Content` when you attempt to delete nonexistent resources.

### Fixed

The System Activity `query_metrics` Explore has been updated to accurately record model initialization time for models that are loaded from cache.

### Fixed

An issue has been fixed where adding a new series to a categorical chart, such as adding a new pivot value, could cause category bars to appear ungrouped. This feature now performs as expected.

### Fixed

An issue has been fixed in the TypeScript and JavaScript SDKs where calling methods that have only optional parameters without passing an empty object could result in compilation or runtime errors. This feature now performs as expected.

---
## 2026-10-21

### Feature

[Automated cataloging and ingestion of Looker (Google Cloud core) metadata with Knowledge Catalog](https://docs.cloud.google.com/looker/docs/looker-core-dataplex) is now generally available (GA). This includes support for additional granular metadata (including dimension/measure definitions, default queries, and relationships) and new asset types: LookML dashboards, LookML dashboard elements, and agents.

The [data lineage integration](https://docs.cloud.google.com/looker/docs/looker-core-lineage) remains in Preview.

---
## 2026-10-20

### Announcement

The latest versions in the Looker (Google Cloud core) [release channels](https://docs.cloud.google.com/looker/docs/looker-core-release-process#release_channels) are beginning deployment as follows:

* Latest version in the Regular channel: **Looker 26.18**

The latest version in the Rapid and No Channel channels remains **Looker 26.20**.

**Note:** This item was added on October 23, 2026.

**Note:** This item was updated on October 29, 2026, to correct the latest version in the Regular channel to Looker 26.18.

---
## 2026-10-15

### Announcement

The latest versions in the Looker (Google Cloud core) [release channels](https://docs.cloud.google.com/looker/docs/looker-core-release-process#release_channels) are beginning deployment as follows:

* Latest version in the Rapid channel: **Looker 26.20**
* Latest version in the No Channel channel: **Looker 26.20**

The latest version in the Regular channel remains **Looker 26.18**.

**Note:** This item was added on October 23, 2026.

### Feature

The [Looker 26.18 features](#October_09_2026) have begun to be enabled for Looker (Google Cloud core) instances.

---
## 2026-10-12

### Feature

Looker (Google Cloud core) now supports [Workforce Identity Federation](https://docs.cloud.google.com/looker/docs/looker-core-workforce-identity) in [preview](https://cloud.google.com/products#product-launch-stages) for instances that use Looker 26.18 and later. Workforce Identity Federation allows users to authenticate by using external identity providers without the need to manage individual Google Accounts. Administrators can select Workforce Identity as the primary authentication method when they create or edit an instance and, optionally, enable secondary Google OAuth for secure backup access.

---
## 2026-10-09

### Announcement

Beginning October 5, 2026, the following features will be automatically enabled for Looker (original) instances running Looker 26.18. Feature enablement for Looker (Google Cloud core) will be announced separately.

### Feature

Looker now includes built-in support for the **Dremio 26.0+ (Arrow Flight SQL)** dialect. The **Dremio 26.0+ (Arrow Flight SQL)** uses the bundled Apache Arrow Flight SQL JDBC driver, so that you don't have to install unpackaged custom JDBC driver JAR files. See the [Dremio](https://docs.cloud.google.com/looker/docs/db-config-dremio) documentation page for more information.

### Feature

The **AI-Assisted Quick Starts** feature, called [**Starter questions**](https://docs.cloud.google.com/looker/docs/gemini-quick-starts) in the new Explore experience, is now generally available.

### Feature

The new [**Diagnose & Repair** tool](https://docs.cloud.google.com/looker/docs/diagnosing-and-repairing-git-projects) evaluates your LookML project repository across eight diagnostic test checks in either your personal development environment or the shared production environment. When issues are found, Looker can automatically perform repairs (such as removing stale lock files, fixing file permissions, or repairing corrupted object indexes) or rebuild damaged repositories while safeguarding uncommitted changes on a dedicated recovery branch.

### Feature

[Looker Continuous Integration (CI)](https://docs.cloud.google.com/looker/docs/continuous-integration) now includes the [Style Validator](https://docs.cloud.google.com/looker/docs/ci-style-validator), which enforces LookML coding standards, naming conventions, and structural best practices across your LookML project. You can run the Style Validator with the default built-in ruleset or customize rule severities, file exclusions, path overrides, and custom rules by adding an `lkmlstyle.yaml` configuration file to your project repository.

### Feature

Now available in [preview](https://cloud.google.com/products#product-launch-stages), [Conversational Analytics agentic workflows](https://docs.cloud.google.com/looker/docs/conversational-analytics-agentic-workflows-overview) support [scheduled agentic workflows](https://docs.cloud.google.com/looker/docs/conversational-analytics-scheduled-agentic-workflows) in addition to [triggered agentic workflows](https://docs.cloud.google.com/looker/docs/conversational-analytics-triggered-agentic-workflows). You can use scheduled agentic workflows to schedule recurring deliveries of AI-generated insights summaries, data tables, visualizations, and PDF reports to email or Slack by using natural language. Recipients can select **Investigate** in a workflow notification to open a private, persistent conversation with the data agent.

Users and admins can manage workflows on the updated [**Manage Workflows** user page](https://docs.cloud.google.com/looker/docs/user-workflows) and [**Manage Workflows** admin page](https://docs.cloud.google.com/looker/docs/admin-panel-alerts-and-schedules-workflows), respectively, and Looker admins can monitor scheduled workflow runs and troubleshoot errors on the new [**Workflow Executions** admin page](https://docs.cloud.google.com/looker/docs/admin-panel-alerts-and-schedules-workflow-executions).

Workflows that were created in versions earlier than Looker 26.14 appear on the **Legacy Workflows** tab and must be recreated.

### Feature

Now available in preview, [Looker **Data Apps**](https://docs.cloud.google.com/looker/docs/data-apps) are freeform canvas dashboards that are built by local AI coding agents, such as Gemini CLI, Claude Code, or Cursor, from natural-language prompts. **Data Apps** give you complete visual layout control (including absolute positioning, overlapping elements, and custom web components) while remaining bound to Looker's governed LookML semantic layer and user permissions.

### Change

In Conversational Analytics, the default [question mode](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data#ca-question-mode) is now **Fast** rather than **Thinking**. **Fast** mode is intended for answering quickly, and it directly maps your query to underlying LookML definitions without generating reasoning steps. You can still select **Thinking** mode from the question mode drop-down menu when asking complex, multi-step analytical questions about [Explores](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data#ca-question-mode) or [dashboards](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents-dashboards#ca-question-mode).

### Change

The [**Modern User Interface** preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#modern_user_interface) toggle now defaults to **ON**.

### Change

The [Modern visualization theme](https://docs.cloud.google.com/looker/docs/modern-ui#modern_visualizations) now supports map charts (static map points and regions), word cloud charts, and donut multiples. While support for donut multiples was previously documented, it is now officially available with this release. These additions expand the range of visualization options that are available with the modern theme.

### Feature

Looker now supports connections to the ClickHouse 26+ dialect. ClickHouse 26+ uses modernized JDBC drivers and introduces support for [symmetric aggregates](https://docs.cloud.google.com/looker/docs/reference/param-explore-symmetric-aggregates). See the [ClickHouse](https://docs.cloud.google.com/looker/docs/db-config-clickhouse) documentation page for more information.

### Feature

Enhanced observability metrics, including user engagement and estimated token usage data on the [**Token usage** tab](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#ca-sa-token-usage) of the [Conversational Analytics System Activity dashboard](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#conversational-analytics), are now generally available ([GA](https://cloud.google.com/products#product-launch-stages)). This launch also adds a **Daily Token Utilization** visualization and supports token usage observability for [Conversational Analytics data agents that are published to Gemini Enterprise](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents#publish-data-agents). (**Note**: This item was added on October 20, 2026.)

---
## 2026-10-08

### Announcement

**Looker 26.20** will roll out to Looker (original) and Looker (Google Cloud core) instances on the following schedule:

* Expected deployment start: **Monday, October 12, 2026**
* Expected final deployment and download available: **Sunday, October 25, 2026**

Looker 26.20 is expected to include the following changes, features, and fixes.

### Breaking

Custom TopoJSON URL validation is updated to improve security. This change is isolated to Google Maps rendering in preview. Existing dashboards and Looks with the [Google Maps Enhancements preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#google-maps-enhancements) enabled that use custom TopoJSON files may be impacted.

### Feature

The **Gemini in Looker** admin page has been restructured to allow Looker admins to selectively enable Conversational Analytics features and capabilities. Enablement for generally available Conversational Analytics features is now organized under the follow settings:

* **Conversational Analytics (Conversations page)**: Enables access to the [**Conversations** page](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data) for data agents with Explores and direct chats with an Explore.
* **Dashboard agents**: Enables [default data agents](https://docs.cloud.google.com/looker/docs/glossary#default-agent) on [user-defined and LookML dashboards](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents-dashboards).
* **Additional options**: Allows Conversational Analytics data agent creators to enable the [**Advanced Analytics** feature](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-advanced-analytics) for all conversations with their data agent. To use Advanced Analytics, you must also enable whichever Conversational Analytics toggle corresponds to the content that you are querying (**Conversational Analytics (Conversations page)** or **Dashboard agents**). If both the **Conversational Analytics (Conversations page)** and **Dashboard agents** toggles are turned off, then **Advanced Analytics** cannot be enabled. If either **Conversational Analytics (Conversations page)** or **Dashboard agents** is enabled, **Advanced Analytics** can be enabled, but it is turned off by default.

The **Conversational Analytics (Conversations page)** and **Dashboard agents** settings inherit the enablement state of the **Conversational Analytics** setting in previous versions of Looker.

Conversational Analytics preview features can still be enabled selectively under the **Enable Trusted Tester Features** setting.

(**Note**: This item was added on October 14, 2026.)

### Feature

Conversational Analytics data agents for both [user-defined dashboards](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents-dashboards) and [LookML dashboards](looker/docs/conversational-analytics-looker-data-agents-lookml-dashboards) are now generally available.

(**Note**: This item was added on October 14, 2026.)

### Feature

You can now apply [themes](https://docs.cloud.google.com/looker/docs/themes-for-internal-dashboards) to Looks in addition to internal dashboards.

### Fixed

An issue has been fixed where duplicating a scheduled plan could fail to retain the custom message value. This feature now performs as expected.

### Fixed

Table visualizations now proportionally scale left-pinned columns during automatic sizing, which prevents unnecessary horizontal scrollbars. This feature now performs as expected.

### Fixed

An issue has been fixed where enabling subtotals on table visualizations did not automatically disable the **Cell Visualizations** option. This feature now performs as expected.

### Fixed

An issue has been fixed where previews for Looker charts in Slack integrations could fail to be displayed. This feature now performs as expected.

### Fixed

An issue has been fixed where editing and saving a dashboard could cause the dashboard to reload indefinitely, forcing users to refresh the page. This feature now performs as expected.

### Fixed

An issue has been fixed where table cell visualizations that included both positive and negative values could display unwanted scrollbars and hide value labels. This feature now performs as expected.

### Fixed

An issue has been fixed where the BigQuery JDBC driver could fail to properly parse certain data types, such as `BYTES`, `STRUCT/RECORD`, and nested `ARRAY` structures. This feature now performs as expected.

### Fixed

An issue has been fixed where linked filters on a dashboard could fail to display autocomplete suggestions even when a parent filter is selected. This feature now performs as expected.

### Fixed

The System Activity `query_metrics` Explore has been updated to ensure that phase timings (such as connection acquisitions, execution runtimes, and optimistic pivot fallback retry loops) are successfully captured for queries that fail or time out. This feature now performs as expected.

### Fixed

The System Activity **Dashboard Diagnostics** dashboard has been updated to fully support statistics, tile run counts, and performance recommendations for LookML dashboards. This feature now performs as expected.

### Fixed

An issue has been fixed where the color palette popover in visualization settings failed to dynamically reposition when it expanded, causing controls to overlap or truncate. This feature now performs as expected.

### Breaking

When you set up a connection, self-service modeling will now be available only if a role that grants `create_self_service_from_table` also selects it through that role's model set.

### Fixed

The opacity for the comparison bar in short KPI visualizations has been reduced to increase legibility.

---
## 2026-09-30

### Feature

Enhanced observability metrics, including user engagement and estimated token usage data on the [**Token usage** tab](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#ca-sa-token-usage) of the [Conversational Analytics System Activity dashboard](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#conversational-analytics), are now generally available ([GA](https://cloud.google.com/products#product-launch-stages)) for Looker (original) instances that are on Looker 26.16 or later. This launch also adds a **Daily Token Utilization** visualization and supports token usage observability for [Conversational Analytics data agents that are published to Gemini Enterprise](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents#publish-data-agents).

(For Looker (Google Cloud core) instances, token usage observability remains in [Preview](https://cloud.google.com/products#product-launch-stages) when the [**Conversational Analytics Agent Token usage**](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#ca-agent-token-usage) preview feature is enabled.)

---
## 2026-09-29

### Announcement

The latest versions in the Looker (Google Cloud core) [release channels](https://docs.cloud.google.com/looker/docs/looker-core-release-process#release_channels) are beginning deployment as follows:

* Latest version in the Rapid channel: **Looker 26.18**
* Latest version in the No Channel channel: **Looker 26.18**

The Regular channel remains on **Looker 26.14**.

---
## 2026-09-24

### Announcement

Beginning September 21, 2026, the following features will be automatically enabled for Looker (original) instances running Looker 26.16.

### Feature

Looker now displays an **Authorize OAuth Connection** dialog when users initiate an OAuth authorization flow for database connections. This dialog notifies users that authorizing the connection allows Looker to access data on their behalf, and that privileged Looker users—such as administrators and developers—may have visibility into their data (for example, when an administrator runs queries by using another user's active OAuth token during a sudo session).

### Feature

Looker now includes a [**Filters on Visualization Tiles** preview feature](https://docs.cloud.google.com/looker/docs/filters-user-defined-dashboards#filters-on-visualization-tiles) that lets dashboard creators place filter controls directly on individual visualization tiles rather than only in the dashboard filter bar.

### Announcement

The latest versions in the Looker (Google Cloud core) [release channels](https://docs.cloud.google.com/looker/docs/looker-core-release-process#release_channels) are beginning deployment as follows:

* Latest version in the Rapid channel: **Looker 26.16**
* Latest version in the Regular channel: **Looker 26.14**
* Latest version in the No Channel channel: **Looker 26.16**

**Update:** Looker 26.16 won't be deployed to Looker (Google Cloud core); instead, Looker 26.18 will begin rolling out to Looker (Google Cloud core) on September 29, 2026. This update was added on September 29, 2026.

### Feature

Looker now includes a long polling concurrency guard. This prevents issues where queries cause long poll requests that oversaturate Looker and cause Looker to freeze. If a query causes a long poll request, Looker will display the error message `Query polling capacity reached. Please try again later.`

---
## 2026-09-17

### Announcement

**Looker 26.18** will roll out to Looker (original) instances on the following schedule:

* Expected deployment start: **Monday, September 21, 2026**
* Expected final deployment and download available: **Sunday, October 4, 2026**

Looker 26.18 is expected to include the following changes, features, and fixes.

### Fixed

An issue has been fixed where custom content theme fonts were improperly applied to the Look edit mode bar. This feature now performs as expected.

### Fixed

An issue has been fixed where downloading a dashboard as a CSV or ZIP file could result in a `500` error if any dashboard elements lacked an explicit title. This feature now performs as expected.

### Fixed

An issue has been fixed where links created using the LookML `link` parameter could return a `500` error if no label was specified. This feature now performs as expected.

### Fixed

An issue has been fixed where dashboard filter token chips didn't display an active highlighted background when a filter value was selected. This feature now performs as expected.

### Fixed

An issue has been fixed where the Git connection test could fail to recognize Git credentials as sufficient if a branch protection rule on the Git provider restricted temporary branches. This feature now performs as expected.

### Fixed

An issue has been fixed where analytic models that referenced cross-database, schema-qualified, or dot-delimited table names failed to compile in BigQuery and Snowflake DDL generation. This feature now performs as expected.

### Fixed

An issue has been fixed where custom tooltips in Single Record visualizations appeared at the bottom of the Explore panel rather than directly beneath the selected row. This feature now performs as expected.

### Fixed

An issue has been fixed where dashboard filter tokens and popover menus could fail to inherit fonts from custom themes. This feature now performs as expected.

### Fixed

An issue has been fixed where dragging series between Y-axes on pivoted Cartesian charts could cause the Explore page to crash or prevent visualization configurations from being saved. This feature now performs as expected.

### Fixed

An issue has been fixed in Explores where you couldn't scroll within the **Chart Config Editor** dialog when editing JSON visualization configurations. This feature now performs as expected.

### Fixed

An issue has been fixed where scheduled PDF deliveries to Cloud Storage could produce corrupted files and unexpectedly replace spaces in filenames with underscores. This feature now performs as expected.

### Fixed

An issue has been fixed where attempting to visualize pivoted query results in SQL Runner resulted in a `TypeError` configuration error. This feature now performs as expected.

### Fixed

API requests that target a LookML project whose files or directories aren't found on the instance now return a `404 Not Found` error instead of a `500 Internal Server Error`.

### Fixed

In Conversational Analytics, the **Open in Explore** button and sidebar exploration links are now hidden or disabled with explanatory tooltips when you lack `explore` permissions for the underlying model.

### Fixed

The embed preload page now supports custom theming using the `theme` URL query parameter.

### Fixed

Donut Multiples visualizations now automatically hide overlapping value labels.

### Fixed

An issue has been fixed in self-service analytics where CSV and Excel uploads to BigQuery and Snowflake could fail or corrupt data when files contained multiline headers, leading numeric characters, UTF-8 BOM markers, or special characters. This feature now performs as expected.

### Fixed

An issue has been fixed where creating a shared branch based on the production branch in a bare repository project could initialize from stale remote commits, causing the Looker IDE to immediately report the branch as being behind production. This feature now performs as expected.

### Fixed

An issue has been fixed where scheduled deliveries intermittently failed with permission errors such as `Cannot send all results` because user permissions were incorrectly cached across scheduled jobs on worker threads. This feature now performs as expected.

---
## 2026-09-10

### Feature

The [Looker extension for VS Code](https://docs.cloud.google.com/looker/docs/getting-started-vscode-extension) is now generally available, enabling local LookML development and [AI-assisted "vibe coding"](https://docs.cloud.google.com/looker/docs/ai-assisted-development-vscode) using the [Model Context Protocol (MCP)](https://docs.cloud.google.com/looker/docs/mcp). This update introduces an interactive onboarding walkthrough, support for populating workspaces from bare repositories, and enhanced synchronization between local Git branches and Looker [Development Mode](https://docs.cloud.google.com/looker/docs/dev-mode-prod-mode#development_mode). Additional improvements include support for OAuth with the Kiro IDE and more secure storage of API client secrets.

---
## 2026-09-09

### Deprecated

The deprecation of the [Looker Mobile (Legacy) application](https://docs.cloud.google.com/looker/docs/mobile-app-legacy) has been postponed to January 31, 2027. Starting on January 31, 2027, support for the Looker Mobile (Legacy) app will be discontinued and the app will be unavailable for download from the App Store or Play Store. Although users will still be able to use the Looker Mobile (Legacy) app if they already have it installed, we recommend that you install the non-legacy [Looker mobile app](https://docs.cloud.google.com/looker/docs/mobile-app-installation).

---
## 2026-09-04

### Announcement

**Looker 26.16** will roll out to Looker (original) instances on the following schedule:

* Expected deployment start: **Tuesday, September 8, 2026**
* Expected final deployment and download available: **Sunday, September 20, 2026**

Looker 26.16 is expected to include the following changes, features, and fixes.

### Fixed

An issue has been fixed where logging in with a Google Cloud Workforce Identity within an embedded iframe could fail as a result of frame restrictions or because the authentication popup closed before session cookies were established. This feature now performs as expected.

### Feature

The [Semantic Search](https://docs.cloud.google.com/looker/docs/finding-content#searching_for_saved_content) feature is now generally available.

### Fixed

An issue has been fixed where switching to a histogram visualization in an Explore could fail or revert unexpectedly. Additionally, stack resolution on pivoted histograms has been improved. This feature now performs as expected.

### Fixed

An issue has been fixed where the alert creation and edit modal displayed `Method` instead of defaulting to `Email` as the notification method. This feature now performs as expected.

### Fixed

An issue has been fixed where embedded dashboards with numerous filters caused horizontal container overflow, prevented filters from wrapping across rows, and resulted in clipped tiles during PDF and PNG exports.

### Fixed

An issue has been fixed where custom themes configured as the instance default were not applied to dashboards in view-only mode or during dashboard navigation. This feature now performs as expected.

### Fixed

An issue has been fixed where LookML dashboard URLs that were opened from the search page contained encoded colons (`%3A%3A`), which prevented filter interactions from updating URL query parameters. This feature now performs as expected.

### Fixed

An issue has been fixed where Single Value visualizations and KPI visualizations would not allow creating a comparison against a non-measure table calculation. This feature now performs as expected.

### Fixed

An issue has been fixed where visualization-level filters could not be edited or deleted because of missing popover menus. This feature now performs as expected.

### Fixed

An issue has been fixed where resizing an Explore that contained a Word Cloud visualization could cause the Explore to crash. This feature now performs as expected.

### Fixed

An issue has been fixed where generating LookML for analytic models without selecting any database tables could cause Looker to create views for all database tables and to drop certain properties because of identifier case sensitivity. This feature now performs as expected.

### Fixed

An issue has been fixed where filter context banners and timezone settings were not preserved when generating PNG downloads from drill menus. This feature now performs as expected.

### Fixed

An issue has been fixed where applying pivots to merge queries could cause visualization errors and blank column headers in the results table. This feature now performs as expected.

### Fixed

An issue has been fixed where standalone tile exports from embedded dashboards with filter context could render off-screen or with clipped visualizations in PDF and PNG formats. This feature now performs as expected.

### Fixed

An issue has been fixed where clearing all text from a dashboard note tile failed to persist upon page refresh. This feature now performs as expected.

### Fixed

The BigQuery High Throughput API has been disabled by default to prevent connection errors for environments without `bigquery.readsessions.create` permissions. Additionally, required JVM flags for JDK 11 environments have been added. This feature now performs as expected.

### Fixed

An issue has been fixed where [updating the data for a self-service Explore](https://docs.cloud.google.com/looker/docs/exploring-self-service#update-data) that was created from a Google Sheets document with [OAuth authentication](https://docs.cloud.google.com/looker/docs/admin-panel-self-service-explore#enabling_oauth_for_uploads) would default to the BigQuery connection's service account credentials instead of using the user's OAuth credentials, which could cause Google Sheets API enablement or permission errors during model refresh. Looker admins now need only to [enable the Google Sheets API](https://docs.cloud.google.com/looker/docs/admin-panel-self-service-explore#enable-apis) in either the Google Cloud project that's associated with the service account or the Google Cloud project that owns the OAuth client ID credentials, depending on which authentication method is used. This feature now performs as expected.

**Note:** This item was added on September 22, 2026.

### Fixed

An issue has been fixed where multi-line prompt text in dashboard chat views caused action buttons (such as the **Thinking** toggle and **Send** button) and vertical scrollbars to be misaligned. This feature now performs as expected.

### Fixed

An issue has been fixed where pinned Looks on boards generated broken URLs that redirected to the home page and failed to dynamically reflect title updates. This feature now performs as expected.

### Fixed

An issue has been fixed where selecting a suggestion could reset the dropdown to a loading spinner. This feature now performs as expected.

### Fixed

An issue has been fixed where collapsible navigation items in the Admin panel and the main navigation pane rendered rectangular focus outlines rather than rounded focus indicators during keyboard navigation. This feature now performs as expected.

### Fixed

An issue has been fixed where typed search strings persisted after you selected an autocomplete suggestion in multi-select filters. This feature now performs as expected.

### Fixed

When you duplicate a user-defined dashboard, associated Looker data agent instructions, configurations, and sources are now preserved on the copied dashboard.

### Fixed

Self-service models have been restricted to only their assigned user database connections, preventing unintended instance-wide database connection access.

### Fixed

Boxplot visualizations now render transparent median dividers and borders properly in inverted and dark theme layouts.

### Fixed

An issue has been fixed where IAM administrators on Looker (Google Cloud core) instances failed authentication when the `auth_requires_role` and strict Group Role Mapping were enabled. This feature now performs as expected.

### Feature

Now available in preview, the [Admin Assistant](https://docs.cloud.google.com/looker/docs/gemini-admin-asst) helps you use natural language to manage Looker roles.

### Breaking

Some elements of the [Conversational Analytics System Activity dashboard](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#conversational-analytics) have been renamed. The dashboard layout and functionality remain the same.

Specifically, the **Feature** column and **Feature Name** filter value on the **Token usage** tab have each been renamed to **Conversation Surface**. The renaming of this element may cause a potential breaking change for users who have built custom dashboards that reference the **Feature** column or the **Feature Name** filter value.

**Note:** This item was added on September 22, 2026.

---
## 2026-09-02

### Deprecated

OpenJDK 11 will no longer be supported as of **January 14, 2027**. Customer-hosted instances must [upgrade to OpenJDK 21](https://docs.cloud.google.com/looker/docs/upgrading-to-openjdk-21-customer-hosted-instance).

---
## 2026-08-31

### Announcement

[Localized data processing](https://docs.cloud.google.com/looker/docs/conversational-analytics-overview#eu-ca-compliance) for European Union (EU)-based customers now applies to all Conversational Analytics data agents, including agents that are associated with Looker Explores, user-defined dashboards, and LookML dashboards. This support means that localized data processing now applies to [all Conversational Analytics in Looker features](https://docs.cloud.google.com/looker/docs/conversational-analytics-overview#key-features).

**Note:** This item was added September 9, 2026.

### Deprecated

The [Looker Mobile (Legacy) application](https://docs.cloud.google.com/looker/docs/mobile-app-legacy) is no longer available for download from the App Store or Play Store and support for the app has been discontinued. Although users will still be able to use the Looker Mobile (Legacy) app if they already have it installed, we recommend that you install the non-legacy [Looker mobile app](https://docs.cloud.google.com/looker/docs/mobile-app-installation).

**Note:** The deprecation of the Looker Mobile (Legacy) application has been postponed to January 31, 2027. This item was updated on September 9, 2026.

---
## 2026-08-28

### Announcement

From August 24 through August 26, 2026, the following features will be automatically enabled for Looker (original) instances running Looker 26.14.

### Feature

The [**Advanced Unused Content Cleanup**](https://docs.cloud.google.com/looker/docs/manage-unused-content) feature is now generally available.

### Feature

Looker Continuous Integration (CI) can be triggered from GitLab CI, Bitbucket Pipelines, and GitHub Actions workflows by using the Looker API and the official Looker Python SDK (`looker-sdk`). For configuration steps and sample scripts, see the [Admin settings - Continuous Integration](https://docs.cloud.google.com/looker/docs/admin-panel-platform-ci#integrations) documentation.

**Note:** This item was added on August 28, 2026 and changed from a non-breaking change to a feature on September 9, 2026.

### Feature

Now available in [preview](https://cloud.google.com/products#product-launch-stages), the [visual modeling canvas](https://docs.cloud.google.com/looker/docs/visual-modeling) lets you connect to BigQuery data sources to build and edit LookML data models using an interactive, drag-and-drop canvas. With the visual modeling canvas, you can visually join tables, define dimensions and measures, preview query results in real time, and publish Explores without writing LookML code.

For more information, see the [Using the visual modeling canvas](https://docs.cloud.google.com/looker/docs/visual-modeling) documentation page.

**Note:** This item was added on September 9, 2026.

### Feature

Conversational Analytics [verified queries](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents#define-verified-queries), also known as *golden queries*, are now generally available. You can also now define verified queries in Looker (Google Cloud core) instances.

### Feature

Now available in preview, model localization is supported for imported projects. By default, Looker uses the locale definitions from the importing project only, if the importing project has locale definitions. However, if you want to merge the locale definitions from an imported project with the locale definitions of the importing project, you can add the import\_locale\_defs: yesstatement to thelocalization\_settings parameter in your importing project's manifest file. See the [Localizing your LookML model](https://docs.cloud.google.com/looker/docs/model-localization#model_localization_and_project_import) documentation page for more information.

**Note:** This item was added on August 31, 2026 and changed from a non-breaking change to a feature on September 9, 2026.

### Feature

You can now configure Continuous Integration to automatically [run CI suites when a dbt Cloud CI job finishes](https://docs.cloud.google.com/looker/docs/ci-create-suite#dbt-trigger). The CI suite run verifies whether changes in your dbt models will cause SQL errors in your Looker Explores before the dbt changes are deployed.

### Feature

Now available in preview, the **New/Edit Roles Enhancement** feature provides a modernized, step-by-step interface for [creating and editing roles](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#creating-editing-roles-enhancement) on the **Roles** page in the **Users** section of the Admin panel.

### Feature

Now available in preview, you can define and chat with [data agents on a LookML dashboard](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents-lookml-dashboards). To use this feature, the **Conversational Analytics** and **Enable Dashboard Agents** settings must be enabled on the **Gemini in Looker** Admin page.

### Feature

Now available in [preview](https://cloud.google.com/products#product-launch-stages), you can define Looker-managed, in-database analytic models directly from existing LookML Explores by using the [`model_source`](https://docs.cloud.google.com/looker/docs/reference/param-view-derived-analytic-model#model_source) subparameter of the [`derived_analytic_model`](https://docs.cloud.google.com/looker/docs/reference/param-view-derived-analytic-model) parameter. Looker automatically translates your Explore topology, joins that are defined with `foreign_key`, dimensions, and measures into in-database analytic models (such as BigQuery Graphs or Snowflake semantic views).

For more information, see the [`derived_analytic_model`](https://docs.cloud.google.com/looker/docs/reference/param-view-derived-analytic-model#lookml-based-derived-analytic-models) parameter reference page.

### Change

The **Google Maps Enhancements** preview feature now includes the following features:

The [**Dual-axis Map** option](https://docs.cloud.google.com/looker/docs/google-map-options#dual-axis_map) now supports points and circles.
You can now specify a [custom map layer](https://docs.cloud.google.com/looker/docs/google-map-options#custom_layer) by providing a URL to a TopoJSON file.

### Change

When the **New Looker Explore** and **Merge Query Experience** preview features are enabled, [editing a merge query tile on a dashboard](https://docs.cloud.google.com/looker/docs/merge-queries-new-explore) now opens the **Join data** page directly within the dashboard edit canvas, rather than opening a new tab.

### Change

The [Conversational Analytics System Activity dashboard **Token usage** tab](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#ca-sa-token-usage) now includes observability information about top users and top conversations by token usage. The tab also now indicates the type of data agent in its observability metrics.

### Change

When connecting Looker to your database, you can specify [additional Java Database Connectivity (JDBC) parameters](https://docs.cloud.google.com/looker/docs/connecting-to-your-db#additional_jdbc_parameters). To maintain security, Looker restricts the allowed values for certain parameters. For the JDBC parameters that have a restricted set of allowed values, the allowed values are listed in the "Supported JDBC parameters" section of the [database configuration instructions](https://docs.cloud.google.com/looker/docs/dialects#database_configuration_instructions) page for your dialect.

### Fixed

Dashboard parameter filters now correctly respect manually restricted option lists when determining default values. This prevents filters from reverting to base LookML defaults that were intentionally hidden from the dashboard's user interface.

### Fixed

Tiles that are on [dashboard tabs](https://docs.cloud.google.com/looker/docs/tabbed-dashboards) will now run only when the dashboard tab that they are saved on is opened.

### Announcement

Looker now supports connections to [MongoSQL](https://docs.cloud.google.com/looker/docs/db-config-mongosql). Although existing connections to the legacy [MongoDB Connector for BI](https://docs.cloud.google.com/looker/docs/db-config-mongodb) are still fully supported, Looker recommends that you update MongoDB Connector for BI connections to use the MongoSQL dialect.

See the MongoDB documentation [Transition from Atlas BI Connector to MongoSQL](https://www.mongodb.com/docs/sql-interface/transition-bic-to-atlas-sql/) and the Looker documentation [Migrating to MongoSQL](https://docs.cloud.google.com/looker/docs/db-config-mongodb#migrating-to-mongosql) for information on migrating from the MongoDB Atlas BI Connector to the newer MongoSQL Interface.

**Note:** One year before the MongoDB Connector for BI is to be deprecated, customers will be sent a service announcement to that effect. The information will also be reflected in product documentation and release notes.

### Feature

The [Looker-managed Model Context Protocol (MCP) server](https://docs.cloud.google.com/looker/docs/mcp) ([Preview](https://cloud.google.com/products#product-launch-stages)) now supports IP allowlists in [Looker (original)](https://docs.cloud.google.com/looker/docs/admin-panel-server-ip-allowlist), in addition to existing IP allowlist support in [Looker (Google Cloud core)](https://docs.cloud.google.com/looker/docs/looker-core-ip-allowlist). For more information, see [Security and governance](https://docs.cloud.google.com/looker/docs/mcp#security-governance) on the Looker-managed MCP server documentation page.

**Note:** This item was added on September 23, 2026.

### Feature

[Looker Continuous Integration](https://docs.cloud.google.com/looker/docs/continuous-integration) is now supported on Looker (Google Cloud core) instances that use [Private Service Connect](https://docs.cloud.google.com/looker/docs/looker-core-networking-options#psc) private or hybrid connections, instances enabled for [customer-managed encryption keys (CMEK)](https://docs.cloud.google.com/looker/docs/looker-core-cmek), and instances within a [Virtual Private Cloud Service Controls perimeter](https://docs.cloud.google.com/looker/docs/looker-core-vpcsc).

**Note:** This item was added on September 22, 2026.

---
## 2026-08-18

### Announcement

The latest versions in the Looker (Google Cloud core) [release channels](https://docs.cloud.google.com/looker/docs/looker-core-release-process#release_channels) are beginning deployment as follows:

* Latest version in the Rapid channel: **Looker 26.14**
* Latest version in the Regular channel: **Looker 26.12**
* Latest version in the No Channel channel: **Looker 26.14**

---
## 2026-08-17

### Announcement

Looker's [Continuous Integration](https://docs.cloud.google.com/looker/docs/continuous-integration) is based on the legacy standalone Spectacles service. Looker will continue to integrate and evolve the Spectacles features into Looker's Continuous Integration, and the legacy standalone Spectacles service itself will be discontinued starting November 30, 2026. Existing Spectacles customers will receive an email with details. If you have any questions or require assistance, please contact us at [spectacles-support@google.com](mailto:spectacles-support@google.com).

---
## 2026-08-06

### Announcement

**Looker 26.14** will roll out to Looker (original) instances on the following schedule:

* Expected deployment start: **Monday, August 10, 2026**
* Expected final deployment and download available: **Sunday, August 23, 2026**

Looker 26.14 is expected to include the following changes, features, and fixes.

### Fixed

An issue has been fixed where dashboard filters of `type: string_filter` could spin indefinitely if no suggestions were configured. This feature now performs as expected.

### Fixed

An issue has been fixed where clicking **edit** for a visualization from a dashboard caused the dashboard tile header to render on top of the Explore, preventing editing. This feature now performs as expected.

### Fixed

An issue has been fixed where LookML drill links and Liquid variables inside table cells could fail to render properly on dashboards and embedded visualizations. This feature now performs as expected.

### Feature

Now generally available, the **Granular Dashboard Sizing** feature allows dashboard editors to change the size and layout of dashboard tiles with more granularity.

When you first open a dashboard to edit it after the **Granular Dashboard Sizing** feature has been enabled, the tiles will be in a different configuration because of the new sizing constraints and layout formats. This behavior is expected. Once you have manually reorganized the tiles and saved the dashboard with the new granular layout, that tile arrangement will persist and won't change unexpectedly.

**Note:** This item was added on August 13, 2026 and updated on August 19, 2026.

### Feature

The **Axis Order** options in the Y tab of the visualization editor now support keyboard inputs.

### Feature

Conversational Analytics data agent editors can now specify whether the agent will
show its thinking or debugging information when generating a response.

### Change

A Conversational Analytics data agent now displays query results in its thinking rather than in its final response.

### Change

The timeout length for Conversational Analytics queries has been increased from two to five minutes. **Note:** This item was updated on August 7, 2026.

### Fixed

An issue has been fixed where large queries on Snowflake connections could fail with an `SSLHandshakeException: No trusted certificate found` error. This feature now performs as expected.

### Fixed

An issue has been fixed where the **Show Region Field in Tooltip** option was hidden for region maps that were configured without LookML map layer metadata. This feature now performs as expected.

### Fixed

An issue has been fixed where the list of Explores in the Conversational Analytics agent's card could be cut off for embed users with longer names. This feature now performs as expected.

### Fixed

An issue has been fixed where users with mixed roles across projects were unable to see and re-authorize OAuth connections for projects where they had viewer-only access. This feature now performs as expected.

### Fixed

An issue has been fixed where a secondary Y-axis could reset its position if a parameter value was updated. This feature now performs as expected.

### Fixed

An issue has been fixed where validating LookML with an empty `value_format` parameter could result in a 500 internal server error. This feature now performs as expected.

### Fixed

An issue has been fixed where modifying table calculations could cause Looker to run a new query rather than pulling results from cache. This feature now performs as expected.

### Fixed

An issue has been fixed where clicking the **Fullscreen** button while using the Conversational Analytics dashboard caused the chat view to disappear. This feature now performs as expected.

### Fixed

An issue has been fixed where scheduled jobs that were owned by users who authenticated by using Workforce Identity (BYOID) could fail with IAM login failures. This feature now performs as expected.

### Fixed

An issue has been fixed where the merged results page could return a `403` error after a period of user inactivity while cookieless embedding was being used. This feature now performs as expected.

### Fixed

An issue has been fixed where some characters were incorrectly displayed as HTML entities. For example,`"` would render as `&quot;`. This feature now performs as expected.

### Fixed

An issue has been fixed where Looker could generate incorrect SQL when creating a Self-service Explore from a spreadsheet. This feature now performs as expected.

### Fixed

An issue has been fixed where the drill modal incorrectly displayed a pivot option for queries that couldn't be pivoted. This feature now performs as expected.

### Fixed

An issue has been fixed where updating the data for a Self-service Explore could fail with a generic error. This feature now performs as expected.

### Fixed

An issue has been fixed where Timeline visualizations could fail to respect admin color collection overrides. This feature now performs as expected.

### Fixed

An issue has been fixed where visualizations were not respecting internal dashboard theme color collections, which caused custom theme color collections to revert to the defaults.

### Fixed

An issue has been fixed where timeout settings in the Extension SDK could be reset to their default value of 120 seconds. This feature now performs as expected.

### Fixed

An issue has been fixed where the items in the **Axis Order** section in the Y panel of the visualization edit panel were inaccessible to screen readers. This feature now performs as expected.

### Fixed

An issue has been fixed where non-admin user OAuth tokens remained valid even after database connection parameters were updated. This feature now performs as expected.

### Fixed

An issue with column numbers has been fixed that could occur when XLSX results for tiles that used pivots were generated. This feature now performs as expected.

### Fixed

An issue has been fixed in the Conversational Analytics interface where chats that used deleted agents or Explores could neither be deleted nor restored. This feature now performs as expected.

### Fixed

An issue has been fixed where searching by label in the field picker would fail to find fields where the `group_label` or `group_item_label` was set to an empty string. This feature now performs as expected.

### Fixed

Looker now displays a more informative error when a Conversational Analytics conversation fails to load as the result of a network failure. This feature now performs as expected.

### Fixed

An issue has been fixed where LookML dashboards could fail to deploy if the project name exceeded 64 characters. This feature now performs as expected.

### Fixed

An issue has been fixed where modifying a self-service model that was created from a blank canvas could return a `Resource already exists` error. This feature now performs as expected.

### Fixed

An issue has been fixed where Waterfall chart visualization configurations could fail to render if the X-axis label rotation was set to an empty, a null, or another undefined value. This feature now performs as expected.

### Fixed

An issue has been fixed where users with Admin via IAM privileges on Looker (Google Cloud core) couldn't enable the Looker Marketplace. This feature now performs as expected.

### Feature

Now generally available, the **Dashboard Tile Limits** feature allows admins to set limits on tiles per dashboard and per tab to optimize performance, which is configured on the [**Content Guardrails**](https://docs.cloud.google.com/looker/docs/admin-panel-performance-center-content-guardrails) page in the **Performance Center** section of the **Admin** panel. **Note:** This item was added on August 13, 2026.

---
## 2026-08-05

### Announcement

From August 3 through August 5, 2026, the following features will be automatically enabled for Looker (Google Cloud core) instances running Looker 26.12.

### Feature

Looker Continuous Integration (CI) now supports email alerts. When you create or edit a CI suite, you can enable the **Enable email alerts** toggle to specify email recipients and select which run statuses will trigger emails (**Failed**, **Error**, **Passed**, or **Cancelled**). For more information, see [Set up alerting](https://docs.cloud.google.com/looker/docs/ci-create-suite#alerting).

### Feature

The [custom calendar](https://docs.cloud.google.com/looker/docs/custom-calendars) feature is now generally available.

### Feature

The [Expression Assistant](https://docs.cloud.google.com/looker/docs/gemini-expression-asst) is now generally available.

### Feature

Localization is now supported for the [`dimension_group`](https://docs.cloud.google.com/looker/docs/reference/param-field-dimension-group) parameter. You can localize the timeframes, intervals, or custom timeframes generated by a dimension group by providing translations in your locale strings files. For more details, see [Localizing dimension groups](https://docs.cloud.google.com/looker/docs/model-localization#localizing_dimension_groups).

### Feature

The [LookML Projects page](https://docs.cloud.google.com/looker/docs/manage-projects) has been updated with a more performant tabbed layout, which features three tabs: **Models and Projects**, **Pending Projects**, and **Marketplace Projects**.

### Feature

Looker admins now have the ability to configure a Looker instance to require [multi-factor authentication (MFA)](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-two-factor) whenever a user tries to [log in by using an email and a password](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-password). This feature is enabled by default.

### Feature

The **Table Visualization Improvements** feature is now generally available.

You can now use the following features for [table visualizations](https://docs.cloud.google.com/looker/docs/table-options):

* [Pagination](https://docs.cloud.google.com/looker/docs/table-options#pagination)
* [Show/Hide Table Headers](https://docs.cloud.google.com/looker/docs/table-options#row_and_header_formatting)
* [Table Borders](https://docs.cloud.google.com/looker/docs/table-options#row_and_header_formatting)
* [Cell Highlighting](https://docs.cloud.google.com/looker/docs/table-options#cell_highlighting)
* [Conditional formatting for string fields](https://docs.cloud.google.com/looker/docs/table-options#enable_conditional_formatting)

### Feature

The [Enhanced search](https://docs.cloud.google.com/looker/docs/finding-content#searching_for_saved_content) feature is now generally available.

### Feature

Now available in preview, the [Admin Assistant](https://docs.cloud.google.com/looker/docs/gemini-admin-asst) helps you use natural language to manage Looker roles.

### Feature

Now available in preview, enhanced observability metrics — including engagement and estimated token usage data — are available for Conversational Analytics on the [Conversational Analytics System Activity dashboard](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#conversational-analytics). To enable this feature, a Looker admin must turn on the **Conversational Analytics Agent Token usage** setting on the [**General** page](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#ca-agent-token-usage) in the **Preview** section of the **Admin** panel.

### Feature

Now available in preview, the new [**Modern User Interface** feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#modern_user_interface) enables [modernized layouts and design](https://docs.cloud.google.com/looker/docs/modern-ui) alongside new configuration settings for visualizations and dashboards. When this preview feature is enabled, users can apply a **Modern** visualization theme that features updated typography and modern, accessible color palettes for improved data legibility. Additionally, a new **Modern** dashboard style provides a high-density, streamlined design that optimizes data viewing and aligns with Google's latest design standards.

### Change

The [Insight Assistant](https://docs.cloud.google.com/looker/docs/gemini-insight-asst) now displays the process the assistant uses to generate the response, showing key details in your data that it used to generate the response, and listing the fields from your Explore that it used.

### Change

When you [chat in Gemini Enterprise with data agents that you create in Looker](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents#chat-agent-ge), agent responses now include charts and visualizations.

### Announcement

[Complimentary Data Studio Pro licenses](https://docs.cloud.google.com/looker/docs/admin-panel-platform-dsp) aren't available for Looker (Google Cloud core) instances that are created after August 1, 2026.

---
## 2026-08-04

### Feature

Now available in preview, enhanced observability metrics — including engagement and estimated token usage data — are available for Conversational Analytics on the [Conversational Analytics System Activity dashboard](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#conversational-analytics). To enable this feature, a Looker admin must turn on the **Conversational Analytics Agent Token usage** setting on the [**General** page](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#ca-agent-token-usage) in the **Preview** section of the **Admin** panel.

### Feature

Now available in preview, Looker admins can review end-user query success rates, rating distributions, and written user feedback in the **Responses & Feedback** tab on the [Conversational Analytics System Activity dashboard](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#conversational-analytics). This data helps administrators improve system performance, support troubleshooting, and refine data agents.

To enable this feature, a Looker admin must turn on the **End User Conversational Analytics (CA) Query Review** setting on the [**General** page](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#ca-user-feedback) in the **Preview** section of the **Admin** panel. The **End User Conversational Analytics (CA) Query Review** admin setting is disabled by default.

Specific user query data is visible only for users who have [consented to share their query data](https://docs.cloud.google.com/looker/docs/user-account#conversational-analytics) in their account settings. The **End User Conversational Analytics (CA) Query Review** user setting is disabled by default.

### Announcement

From August 3 through August 7, 2026, the following features will be automatically enabled for Looker (original) and Looker (Google Cloud core) instances running Looker 26.12.

---
## 2026-08-03

### Feature

A localized processing option for
[Conversational Analytics](https://docs.cloud.google.com/looker/docs/conversational-analytics-overview#eu-ca-compliance)
is now available for European Union (EU) based customers, enabling data
processing within the EU jurisdiction by routing traffic through an EU
multi-regional endpoint.

Note that the EU multi-region endpoint covers data residency strictly within
EU member states and does not include the `europe-west2` (London, UK) or
`europe-west6` (Zurich, Switzerland) regions. Support for the `europe-west12` (Turin, Italy)
region is also unavailable at this time.

---
## 2026-07-30

### Announcement

From July 27 through July 30, 2026, the following features will be automatically enabled for Looker (original) instances running Looker 26.12.

### Feature

Looker admins now have the ability to configure a Looker instance to require [multi-factor authentication (MFA)](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-two-factor) whenever a user tries to [log in by using an email and a password](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-password). This feature is enabled by default.

### Feature

The [custom calendar](https://docs.cloud.google.com/looker/docs/custom-calendars) feature is now generally available.

### Feature

Localization is now supported for the [`dimension_group`](https://docs.cloud.google.com/looker/docs/reference/param-field-dimension-group) parameter. You can localize the timeframes, intervals, or custom timeframes generated by a dimension group by providing translations in your locale strings files. For more details, see [Localizing dimension groups](https://docs.cloud.google.com/looker/docs/model-localization#localizing_dimension_groups).

**Note:** This item was added on August 5, 2026.

### Feature

The [Expression Assistant](https://docs.cloud.google.com/looker/docs/gemini-expression-asst) is now generally available.

### Feature

The [Enhanced search](https://docs.cloud.google.com/looker/docs/finding-content#searching_for_saved_content) feature is now generally available.

### Feature

Looker Continuous Integration (CI) now supports email alerts. When you create or edit a CI suite, you can enable the **Enable email alerts** toggle to specify email recipients and select which run statuses will trigger emails (**Failed**, **Error**, **Passed**, or **Cancelled**). For more information, see [Set up alerting](https://docs.cloud.google.com/looker/docs/ci-create-suite#alerting).

### Feature

The [LookML Projects page](https://docs.cloud.google.com/looker/docs/manage-projects) has been updated with a more performant tabbed layout, which features three tabs: **Models and Projects**, **Pending Projects**, and **Marketplace Projects**.

### Feature

The [**New Looker Explore and Merge Query Experience** preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#new-looker-explore-and-merge-query-experience) is now enabled by default.

**Note:** This release note was added on August 21, 2026.

### Feature

Now available in preview, the new [**Modern User Interface** feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#modern_user_interface) enables [modernized layouts and design](https://docs.cloud.google.com/looker/docs/modern-ui) alongside new configuration settings for visualizations and dashboards. When this preview feature is enabled, users can apply a **Modern** visualization theme that features updated typography and modern, accessible color palettes for improved data legibility. Additionally, a new **Modern** dashboard style provides a high-density, streamlined design that optimizes data viewing and aligns with Google's latest design standards.

### Feature

Now available in preview, [verified queries](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents#define-verified-queries) (also referred to as *golden queries*) are predefined pairs of natural language questions and their exact, corresponding Looker Explore queries that act as verified standards of truth to teach your Explore data agent how to handle complex business requests without guessing.

To enable verified queries, a Looker admin must turn on the **Verified Queries** setting on the **Gemini in Looker** admin page. The **Conversational Analytics** setting must also be enabled for verified queries to be used.

### Change

When you [chat in Gemini Enterprise with data agents that you create in Looker](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents#chat-agent-ge), agent responses now include charts and visualizations.

### Change

The [Insight Assistant](https://docs.cloud.google.com/looker/docs/gemini-insight-asst) now displays the process the assistant uses to generate the response, showing key details in your data that it used to generate the response, and listing the fields from your Explore that it used.

---
## 2026-07-27

### Feature

Now available in preview ([Preview](https://cloud.google.com/products#product-launch-stages)), [verified queries](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents#define-verified-queries) (also referred to as *golden queries*) are predefined pairs of natural language questions and their exact, corresponding Looker Explore queries that act as verified standards of truth to teach your Explore data agent how to handle complex business requests without guessing.

To enable verified queries, a Looker admin must turn on the **Verified Queries** setting on the **Gemini in Looker** admin page. The **Conversational Analytics** setting must also be enabled to use verified queries.

---
## 2026-07-22

### Security

A Cross-Site Scripting (XSS) vulnerability was discovered in Looker. An attacker could craft a malicious URL that, when opened by a Looker administrator, would allow the attacker to execute arbitrary scripts on their behalf and potentially compromise the administrator account.

Both Looker-hosted and self-hosted instances were found to be vulnerable.

This issue has already been mitigated for Looker-hosted instances.

**What should I do?**

For Looker-hosted instances, no action is required.

For self-hosted Looker instances, update your Looker instances as soon as possible. This vulnerability has been patched in all supported versions of Looker for self-hosted instances. The following versions have all been updated to fix this vulnerability:

* Looker 26.8.7 and all later versions
* Looker 26.6.28+
* Looker 26.4.36+
* Looker 26.2.47+
* Looker 26.0.66+
* Looker 25.18.68+
* Looker 25.12.65+
* Looker 25.6.103+

For more information, see [CVE-2026-15810](http://cve.org/CVERecord?id=CVE-2026-15810).

---
## 2026-07-21

### Deprecated

As of July 13, 2026, Looker reports have been deprecated. If you had previously enabled the preview for Looker reports, be aware of the following:

* You will no longer have the option to create new reports.
* You will lose the ability to view or edit reports that were created during the preview period.

Access to the rest of your Looker content in your instance will remain unaffected and you will continue to have access to Looker as a data source from Data Studio and Data Studio Pro.

You can create ad hoc Explores using Looker's **Self-service Explores** feature, which lets you upload CSV, XLS, and XLSX files to Looker and then query and visualize the data in a Looker Explore without needing to configure a LookML model or set up Git version control.

---
## 2026-07-17

### Feature

Starting in Looker 26.8, Looker supports Java OpenJDK version 21. Looker-hosted instances have been upgraded to OpenJDK 21. Customer-hosted instances should [upgrade to OpenJDK 21](https://docs.cloud.google.com/looker/docs/upgrading-to-openjdk-21-customer-hosted-instance).

If you run Looker directly using the `java -jar` command (instead of using the startup script), you must include these three specific settings:

```
--add-opens=java.base/sun.nio.ch=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.nio=ALL-UNNAMED
```

Looker recommends that you transition to new Java updates as they are released. Other versions of Java, Oracle JDK, and OpenJDK aren't supported at this time.

---
## 2026-07-13

### Announcement

The latest versions in the Looker (Google Cloud core) [release channels](https://docs.cloud.google.com/looker/docs/looker-core-release-process#release_channels) are beginning deployment as follows:

* Latest version in the Rapid channel: **Looker 26.12**
* Latest version in the Regular channel: **Looker 26.10**
* Latest version in the No Channel channel: **Looker 26.12**

---
## 2026-07-09

### Announcement

**Looker 26.12** will roll out to Looker (original) instances on the following schedule:

* Expected deployment start: **Sunday, July 12, 2026**
* Expected final deployment and download available: **Sunday, July 26, 2026**

Looker 26.12 is expected to include the following changes, features, and fixes.

### Fixed

An issue has been fixed where accessing a folder that contained scheduled content that was configured for disabled integrations could cause Looker to crash with a `TypeError`. This feature now performs as expected.

### Fixed

An issue has been fixed where users with only the Admin via IAM role on Looker (Google Cloud Core) instances would incorrectly lack access to connections when Advanced Control Governance (ACG) was enabled. This feature now performs as expected.

### Fixed

Layout spacing and column alignment issues have been fixed on the OIDC and SAML authentication Admin pages. These features now perform as expected.

### Fixed

An issue has been fixed where clicking **Reset Styles** in the table visualization formatting panel would unexpectedly reset the table theme, color palette, and custom borders. This feature now performs as expected.

### Fixed

An issue has been fixed where the **Workflows** page was not visible to users with the `create_alerts` permission. This feature now performs as expected.

### Fixed

An issue has been fixed where the comparison value in a KPI visualization could be incorrectly centered when the sparkline was disabled. This feature now performs as expected.

### Feature

The [**KPI Visualization** preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#kpi_visualization) is now enabled by default.

### Feature

The [**Increased Row Limit**](https://docs.cloud.google.com/looker/docs/admin-panel-performance-center-content-guardrails#visualization-limits) feature is now out of labs and generally available.

### Fixed

An issue has been fixed where the LookML validator used a stale cache for local project dependencies when the dependencies were updated in production. This feature now performs as expected.

### Fixed

An issue has been fixed where some custom visualizations could be cut off in PDF exports. This feature now performs as expected.

### Fixed

An issue has been fixed where, if a dashboard tile contained no results, the `row_total` table calculation function could return an error, which would prevent scheduled deliveries. This feature now performs as expected.

### Fixed

An issue has been fixed where the commit hash in the Deploy Manager displayed PENDING during compilation and didn't update upon refresh. This feature now performs as expected.

### Fixed

An issue has been fixed where drilling down on a value for which the custom value format contained the `#` character could cause the page to crash. This feature now performs as expected.

### Fixed

An issue has been fixed where inline button toggle filters on dashboards could be cut off or could overlap with adjacent filters. This feature now performs as expected.

### Fixed

An issue has been fixed where deleting a duplicated dashboard tab would incorrectly delete shared elements from other tabs. This feature now performs as expected.

### Fixed

An issue has been fixed where the column limit could fail to apply to an Explore that used pivots. This feature now performs as expected.

### Fixed

An issue has been fixed where `added_params` metadata in streaming JSON responses could be malformed or missing. This feature now performs as expected.

### Fixed

An issue has been fixed where OAuth connections would incorrectly fail connection tests on the **Self-service Explores** Admin page. This feature now performs as expected.

### Fixed

An issue has been fixed where the **Run** and **Settings** buttons were not correctly being displayed on embedded Explores with the `_theme` URL parameter. This feature now performs as expected.

### Fixed

An issue has been fixed where the Content Validator returned a generic error message instead of returning the specific models that were affected. This feature now performs as expected.

### Fixed

An issue has been fixed where drilling into a value while in Dev mode could return a `500 internal server` error. This feature now performs as expected.

### Fixed

An issue has been fixed where API calls that were made by service account users without a configured last name failed with a `500 internal server` error. This feature now performs as expected.

### Fixed

An issue has been fixed where `view.field` references in Liquid were not correctly rendered if the field name matched a built-in Liquid variable. This feature now performs as expected.

### Fixed

An issue has been fixed where autosizing table columns didn't work as expected in drill menus. This feature now performs as expected.

### Fixed

An issue has been fixed where drill modals could repeatedly render a visualization, which would present as constant flickering in the browser. This feature now performs as expected.

### Fixed

An issue has been fixed where invalid parameters in an embed URL could result in Looker displaying an unnecessarily verbose stack trace instead of a concise error. This feature now performs as expected.

### Fixed

An issue has been fixed where editing a workflow on the **Workflow Management** page could load indefinitely. This feature now performs as expected.

### Fixed

An issue has been fixed where clearing the **Totals Labels** option for the **Totals Color** setting in the color picker resulted in black text in the chart. This feature now performs as expected.

### Fixed

The OAuth interface now prohibits forward slashes in the OAuth Client ID field. Previously, the inclusion of one or more forward slashes would result in a 401 error. This feature now performs as expected.

### Change

Looker CI Run Alert emails now include the Run ID in the subject line to prevent email threading. The email body now includes the Git branch and commit details.

### Feature

Looker (Google Cloud core) now supports [FIPS 140-3 level 1 compliance](https://docs.cloud.google.com/looker/docs/looker-core-fips-mode). Existing FIPS 140-2 compliant instances will be automatically upgraded to the FIPS 140-3 standard when they're upgraded to Looker 26.12.

### Feature

Now available in preview, the [**Table Row Grouping** feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#table-row-grouping) option for table charts lets users display table chart data hierarchically in groups and customize the appearance with new [**Grouping** menu options](https://docs.cloud.google.com/looker/docs/table-options#grouping-menu-options).
This feature is enabled by default.

---
## 2026-07-07

### Feature

When you delete a Looker (Google Cloud core) instance, it is now [moved to the trash](https://docs.cloud.google.com/looker/docs/looker-core-delete#instance-delete) for seven days before being permanently deleted. During this period, you can [restore the instance](https://docs.cloud.google.com/looker/docs/looker-core-delete#restore) to its previous state. After seven days, the instance is permanently deleted from the trash and cannot be recovered.

---
## 2026-07-01

### Announcement

The latest versions in the Looker (Google Cloud core) [release channels](https://docs.cloud.google.com/looker/docs/looker-core-release-process#release_channels) are beginning deployment as follows:

* Latest version in the Rapid channel: **26.10**
* Latest version in the Regular channel: **26.10**
* Latest version in the No Channel channel: **26.10**

### Feature

Looker (Google Cloud core) has introduced [release channels](https://docs.cloud.google.com/looker/docs/looker-core-release-process#release_channels) in preview, allowing users to choose between Rapid, Regular, and "No channel" options to manage the cadence of version updates. The Rapid channel provides early access to new capabilities but is excluded from the Service Level Agreement (SLA), while the Regular channel offers balanced stability with an optional Accelerated Security Patching flag.

---
## 2026-06-22

### Announcement

Starting June 22, 2026, the following features will begin rolling out as part of Looker 26.10.

### Feature

The [Gemini Expression Assistant](https://docs.cloud.google.com/looker/docs/gemini-expression-asst) preview feature has been updated to increase performance.

**Note:** This item was updated on June 26, 2026 to indicate support for Looker (original) only.

### Feature

New in Looker 26.10, Looker project deployments have transitioned from a synchronous to an asynchronous process to improve reliability and efficiency. Deployments now run as background processes. Instead of waiting for a deployment to finish, the system immediately returns a deployment ID, allowing you to continue your work without being blocked. In addition, the Looker IDE's **Deploy** tab is visible for all LookML projects, not just for projects where [advanced deploy mode](https://docs.cloud.google.com/looker/docs/advanced-deploy-mode) is enabled. For projects where advanced deploy mode is disabled, when a LookML developer [deploys to production](https://docs.cloud.google.com/looker/docs/version-control-and-deploying-changes#deploying_to_production), the Looker IDE displays a confirmation that the deployment was submitted. The confirmation dialog has a **Go to Deployment Manager** button, which you can click to open the **Deploy** tab in the IDE and see the status of your recent deployments.

**Note:** This item was added on June 23, 2026.

### Feature

The [**Self-service Explores**](https://docs.cloud.google.com/looker/docs/exploring-self-service) feature has the following updates:

* You can now [upload data from a BigQuery database table to create a self-service Explore](https://docs.cloud.google.com/looker/docs/exploring-self-service#bq-table).
* Previously, on the Looker [**Self-service Explores** Admin page](https://docs.cloud.google.com/looker/docs/admin-panel-self-service-explore), there was a single toggle to enable data uploads on the instance. If the **Data Uploads** toggle was enabled, and your Looker admin also [enabled the APIs to support Google Sheets uploads](https://docs.cloud.google.com/looker/docs/admin-panel-self-service-explore#enable-apis), then data imports from Google Sheets were enabled on the instance. Starting in Looker 26.10, there is a separate toggle for **Google Sheets data import** to allow your Looker admin more granular control over the data uploads on the instance. Your Looker admin can't enable this toggle until after the Looker admin has enabled the the APIs to support Google Sheets uploads.

### Feature

Now available in preview, model localization is supported for imported projects. By default, Looker uses the locale definitions from the importing project only, if the importing project has locale definitions. However, if you want to merge the locale definitions from an imported project with the locale definitions of the importing project, you can add the `import_locale_defs: yes`

**Note:** The release of this preview feature has been temporarily delayed. This release note was updated on July 9, 2026.

### Feature

Dashboard editors can now enable the [**Preserve desktop layout**](https://docs.cloud.google.com/looker/docs/editing-user-defined-dashboards#preserve-dashboard-layout) setting to preserve the layout of a dashboard when users view the dashboard in a smaller browser or on a mobile screen. Users can navigate the dashboard with a zoom slider that enlarges tiles, and they can [switch between desktop and mobile view](https://docs.cloud.google.com/looker/docs/mobile-app-viewing-dashboards#viewing_new_dashboards_in_the_app).

### Feature

When you [publish an in-database analytic model as a stable model on your database](https://docs.cloud.google.com/looker/docs/reference/param-view-derived-analytic-model#publish_as_db_analytic_model), you can now view its stable name in the **Stable Name** field of the [**PDT Details** modal](https://docs.cloud.google.com/looker/docs/admin-panel-database-pdts#pdt_details_modal) on the **Persistent Derived Tables** admin page. You can then use the stable name to query the published analytic model. See the [`derived_analytic_model`](https://docs.cloud.google.com/looker/docs/reference/param-view-derived-analytic-model#pdt_details_modal) parameter page for more information.

**Note:** This item was added on June 26, 2026.

### Feature

[Continuous Integration (CI)](https://docs.cloud.google.com/looker/docs/continuous-integration) suites can now be configured to [automatically run on a recurring schedule](https://docs.cloud.google.com/looker/docs/ci-create-suite#schedule-trigger).

### Feature

The character limit for descriptions on dashboards and Looks has been increased to 2,000 characters, giving content creators the ability to add comprehensive descriptions, operational definitions, and notes to their dashboards and Looks to ensure that viewers fully understand the data context.

This feature is available to any user with standard content editing rights ([Edit content access level](https://docs.cloud.google.com/looker/docs/organizing-spaces#folder_access_levels) or [`save_dashboards`](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#save_dashboards) or [`save_looks`](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#save_looks) permissions).

### Feature

The [Enhanced search](https://docs.cloud.google.com/looker/docs/finding-content#searching_for_saved_content) feature is now generally available.

**Note**: The general availability of **Enhanced Search** preview feature has been temporarily delayed. This release note was updated on July 1, 2026.

### Feature

Looker admins can now programmatically change the owner of dashboards, boards, and agents with the [Looker API](https://docs.cloud.google.com/looker/docs/reference/looker-api/latest) by updating the associated user ID. This simplifies offboarding and content reassignment when users change roles or leave the organization.

When the owner of a dashboard, a board, or an agent is changed, new owners are automatically granted [Manage/Edit access](https://docs.cloud.google.com/looker/docs/organizing-spaces#folder_access_levels) to transferred agents. Any existing [certification badges](https://docs.cloud.google.com/looker/docs/content-certification) on transferred dashboards remain intact.

The API initiator must have [`save_content`](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#save_content) and [`manage_spaces`](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#manage_spaces) access to the folder where the asset resides.

Transferring ownership of dashboards and boards doesn't automatically grant the new owner access to parent folders, models, or underlying Looks.

### Feature

For [self-service Explores](https://docs.cloud.google.com/looker/docs/exploring-self-service), Looker admins can now enable your instance with [Advanced connection governance](https://docs.cloud.google.com/looker/docs/admin-panel-self-service-explore#agc), which means that more than one connection can be used for data uploads. Looker admins can individually test the validity of each connection directly from the **Self-service Explores Admin** page. When a user [uploads data to create a self-service Explore](https://docs.cloud.google.com/looker/docs/exploring-self-service#upload-data), the user can choose from a list of connections that their Looker admin has enabled for data uploads and to which the user has access.

**Note:** This item was added on July 17, 2026.

### Feature

Now available in preview, the [Filters as tiles and tile-level filter context](https://docs.cloud.google.com/looker/docs/filters-user-defined-dashboards#filters_as_tiles) feature lets you convert dashboard filters into draggable tiles on the dashboard canvas. A dashboard editor can then drag and arrange filter tiles on the dashboard canvas in the same way as other dashboard tiles. To enable this feature, a Looker admin must turn on the **Filters as tiles and tile-level filter context** setting on the **Previews** admin page.

In addition, viewers can now check which filters are applied to a specific visualization tile.

### Feature

Now available in preview, the [Google Maps](https://docs.cloud.google.com/looker/docs/google-map-options) enhancements feature adds the following features:

* Fully supported [vector maps](https://docs.cloud.google.com/looker/docs/google-map-options#3d_heatmap) for rendering thousands of data points seamlessly that support tilt, rotation, and dynamic 3D extrusions to elevate visual storytelling at every zoom level.
* [Dual-axis metric comparison](https://docs.cloud.google.com/looker/docs/google-map-options#dual-axis_map) that lets you analyze multiple business metrics simultaneously on a single map interface, using heatmaps and points to uncover spatial correlations without switching views.
* [Contextual and custom overlays](https://docs.cloud.google.com/looker/docs/google-map-options#layers_menu_options) that enhance geographical analysis by layering live traffic, transit, or bicycle routes, with granular styling controls for tailored iconography, colors, and sizing.

### Feature

The [Visualization Assistant](custom-looker-visualization-gemini) is now available in the [new Explore experience](https://docs.cloud.google.com/looker/docs/editing-visualizations-new-explore-experience#using_the_visualization_assistant_in_the_new_explore_experience).

### Feature

Now available in preview, the [**KPI Visualization** feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#kpi_visualization) replaces the **Single Value** chart option with the **KPI (Single Value)** chart option. The new KPI (Single Value) chart option lets users access the following enhanced styling options for single value visualizations:

* Adding secondary visualizations: Users can add a sparkline or bar chart within a visualization to show trends or distributions that are related to the primary KPI.
* Showing enhanced comparisons: Users can specify and compare a primary value against any other measure in an Explore query, using data from the first row, second row, last row, or totals row.
* Accessing improved styling options: Users have more control over the appearance of the visualization, including the background color of the tile and the alignment of the values.
  This feature is disabled by default. [Learn more about the new KPI (Single Value) Visualization](https://docs.cloud.google.com/looker/docs/kpi-single-value-options).

### Change

Looker dashboard agents are now included in the embedded Looker experience. Embed users with the [appropriate permissions](https://docs.cloud.google.com/looker/docs/signed-embedding#permissions) can see dashboard agents on all the embedded dashboards that they have access to.

[Learn more about how to configure an embedded dashboard for embed user visibility](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-embedding).

### Change

The [Granular Dashboard Sizing preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#granular-dashboard-sizing) is now enabled by default.

### Change

Conversational Analytics data agents that are [published to Gemini Enterprise](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents#publish-data-agents) now support visualizations in their conversations. **Note**: This feature is not yet available. This item was updated on July 9, 2026.

### Change

The dashboard summary feature can now be enabled separately from dashboard data agents. This feature is disabled by default. When this feature is enabled, a [dashboard summary](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents-dashboards#dashboard-summaries) is generated automatically at the top of the dashboard data agent conversation. To enable this feature, a Looker admin must turn on the **Enable Dashboard Summary** feature on the **Gemini in Looker** admin page.

**Note**: This feature is not yet available. This item was updated on July 6, 2026.

### Breaking

When you update the Gemini Enterprise instance that is connected to Looker, any [data agents that you published](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents#publish-data-agents) to the previous Gemini Enterprise instance will be unpublished. You can still access these data agents in Looker, but you must re-publish them to the new Gemini Enterprise instance before you can chat with those agents in Gemini Enterprise.

### Feature

Now available in preview, enhanced observability metrics, including engagement and token usage data, are available for Conversational Analytics on the [Conversational Analytics System Activity dashboard](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#conversational-analytics). To enable this feature, a Looker admin must turn on the **Conversational Analytics Observability** setting on the **Previews** admin page.

**Note**: The **Conversational Analytics Observability** preview feature is temporarily unavailable. You can still monitor Conversational Analytics engagement on the Conversational Analytics System Activity dashboard, but metrics on token usage are not available. This item was updated on June 29, 2026.

---
## 2026-06-04

### Announcement

**Looker 26.10** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Sunday, June 7, 2026**
* Expected Looker (original) final deployment and download available: **Sunday, June 21, 2026**
* Expected Looker (Google Cloud core) deployment start: **Sunday, June 7, 2026**
* Expected Looker (Google Cloud core) final deployment: **Sunday, June 21, 2026**

### Fixed

An issue has been fixed where clicking **Save and Schedule** on an Explore could fail to load the **Schedule** dialog in a Looker (Google Cloud core) instance. This feature now performs as expected.

### Fixed

An issue has been fixed where cross filters didn't properly appear in the right-aligned filter bar. This feature now performs as expected.

### Fixed

An issue has been fixed where attempting to download or schedule the **Recent Login Failures** tile on the **User Activity** System Activity dashboard could fail. This feature now performs as expected.

### Fixed

An issue has been fixed where users were unable to scroll dashboards when the filter bar was open. This feature now performs as expected.

### Fixed

An issue has been fixed where dragging a dashboard tile horizontally could cause the tile to expand beyond the browser window. This feature now performs as expected.

### Fixed

An issue has been fixed for filters on [custom calendar](https://docs.cloud.google.com/looker/docs/custom-calendars) fields that was causing a SQL error when the custom calendar `dimension_group` or the custom calendar `reference_date` had a non-timestamp `datatype` specified. This feature now performs as expected.

### Fixed

An issue has been fixed where configuring remote dependencies with custom SSH ports for on-premise Git repositories could fail. This feature now performs as expected.

### Fixed

An issue has been fixed where applying string matching filters (such as `Contains` or `Starts With`) with an empty value could generate incorrect filter SQL. This feature now performs as expected.

### Fixed

An issue has been fixed where the labels that were specified in the **PDT Override Additional JDBC Parameters** field weren't being applied to BigQuery table creation jobs. This feature now performs as expected.

### Fixed

An issue has been fixed where changes to Markdown files weren't saved when you switched between **Edit** and **Preview** mode. This feature now performs as expected.

### Fixed

An issue has been fixed where running queries against derived tables in SQL Runner could cause Looker to return a 500 error. This feature now performs as expected.

### Fixed

An issue has been fixed where the right-aligned filter bar could become wide enough to require a scroll bar if a range slider filter was added. This feature now performs as expected.

### Fixed

An issue has been fixed where right-clicking in a drill-down menu during a cookieless embed session could incorrectly close the menu. This feature now performs as expected.

### Fixed

An issue has been fixed where retrieving all schemas for a Denodo connection could overload the database CPU. This feature now performs as expected.

### Fixed

An issue has been fixed where the **Unsubscribe** link could fail to appear in a scheduled report email. This feature now performs as expected.

### Fixed

An issue has been fixed where the Advanced Vis Config editor would not recognize the `plotOptions.column.borderRadius` option. This feature now performs as expected.

### Fixed

An issue has been fixed where dashboard filters could fail to be updated from inactive to active color highlighting when certain types of date inputs were present. This feature now performs as expected.

### Fixed

An issue has been fixed where visualizations could overflow instead of shrinking when a tile or browser was resized. This feature now performs as expected.

### Fixed

When you edit a visualization, the Advanced Vis Config editor can now override default theme border and padding styles. This feature now performs as expected.

### Fixed

An issue has been fixed where a join wouldn't be added to a query if the join was required by a measure that was excluded from an Explore. This feature now performs as expected.

### Fixed

An issue has been fixed where period-over-period (POP) measures of types `previous` and `difference` that were based on `count` and `sum` measures would incorrectly return null instead of zero when no data was available for the comparison period. This feature now performs as expected.

### Fixed

An issue has been fixed where filter suggestions on dashboard filters could incorrectly retain previous filter values. This feature now performs as expected.

### Fixed

An issue has been fixed where setting a field name or an Explore name in a LookML dashboard as a non-string datatype could cause the LookML validator to return a 500 error. This feature now performs as expected.

### Fixed

An issue has been fixed where the `button group` dashboard filter type could display more than 30 options, cluttering the UI. This feature now performs as expected.

### Fixed

An issue has been fixed where moving a filter by dragging it could also inadvertently highlight text. This feature now performs as expected.

### Fixed

An issue has been fixed where some PDT settings were unavailable when you created a BigQuery connection by using the Quickstart flow in a Looker (Google Cloud core) instance. This feature now performs as expected.

### Feature

[Period-over-period (PoP) measures](https://docs.cloud.google.com/looker/docs/period-over-period) are now supported on connections to Trino databases.

---
## 2026-05-27

### Announcement

The following features will begin rolling out as part of Looker 26.8.

### Feature

The Looker [Continuous Integration (CI)](https://docs.cloud.google.com/looker/docs/continuous-integration) feature is now generally available.

### Feature

Conversational Analytics now supports the ability to run queries when users are in [Development Mode](https://docs.cloud.google.com/looker/docs/dev-mode-prod-mode#development_mode).

### Feature

Now available in preview for BigQuery and Snowflake connections, Looker integrates with in-database analytic models ([BigQuery Graph](https://docs.cloud.google.com/bigquery/docs/graph-overview) and [Snowflake semantic views](https://docs.snowflake.com/en/user-guide/views-semantic/overview)), so that you can keep your semantic definitions consistent across Looker and other BI tools, applications, or workloads that interface with your data warehouse.

See the [In-database analytic models](https://docs.cloud.google.com/looker/docs/analytic-models) documentation page for more information.

**Note:** This item was added on May 28, 2026.

### Feature

Now available in preview, dashboard editors can change the size and layout of dashboard tiles with more granularity. To enable this feature, a Looker admin must turn on the [**Granular Dashboard Sizing**](https://docs.cloud.google.com/looker/docs/admin-panel-general-labs#granular-dashboard-sizing) setting on the **Preview** page in the **Admin** panel.

### Feature

Now available in preview, enhanced observability metrics, including engagement and token usage data, are available for Conversational Analytics on the [Conversational Analytics System Activity dashboard](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#conversational-analytics). To use this feature, a Looker admin must turn on the **Conversational Analytics Observability** setting on the **Preview** admin page. **Note:** Token usage monitoring for Conversational Analytics is not available at this time. This item was updated on June 1, 2026.

### Feature

Now available in preview, you can use natural language to instruct a Conversational Analytics data agent to create a [workflow](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-agentic-workflows) that notifies you when your data has met certain conditions. To use this feature, a Looker admin must turn on the **Agentic Workflows** setting on the **Gemini in Looker** admin page.

### Feature

Now available in preview, the [Looker-managed Model Context Protocol (MCP) server](https://docs.cloud.google.com/looker/docs/mcp) allows AI agents to securely connect to your Looker instance without requiring separate middleware. Looker admins can enable this feature and [manage which AI tools](https://docs.cloud.google.com/looker/docs/admin-panel-platform-mcp#model_context_protocol_mcp_settings) are available to developers from the new **Model Context Protocol (MCP)** page in the **Admin** panel. Usage of the managed MCP server is also tracked within [System Activity Explores](https://docs.cloud.google.com/looker/docs/mcp#system_activity) and [Cloud Audit Logs](https://docs.cloud.google.com/looker/docs/looker-core-audit-logging#sample_queries).

### Feature

Model localization for imported projects will be supported in a future release.

**Note:** This item was updated on May 28, 2026.

### Feature

Now available in preview, you can [publish the Conversational Analytics data agents](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents) that you create in Looker to Gemini Enterprise. All users who have the `save_agents` permission will be granted the `publish_agent_externally` permission. To use this feature, a Looker admin must turn on the **Publish to Gemini Enterprise** setting on the **Gemini in Looker** admin page.

### Feature

Now available in preview, you can create and use Conversational Analytics [data agents on Looker user-defined dashboards](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents-dashboards). Conversational Analytics uses the [Production Mode](https://docs.cloud.google.com/looker/docs/dev-mode-prod-mode#production_mode) of content when it queries Looker dashboards. To use this feature, a Looker admin must turn on the **Enable Dashboard Agents** setting on the **Gemini in Looker** admin page.

### Feature

Looker has introduced the following new feature updates for tabbed dashboards:

* The ability to [add buttons with navigation to tabs](https://docs.cloud.google.com/looker/docs/tabbed-dashboards#add-buttons-with-navigation-to-tabs)
* The ability to [duplicate tabs](https://docs.cloud.google.com/looker/docs/tabbed-dashboards#duplicate-tabs)
* The ability to [select all or deselect all tiles on a dashboard tab for filters](https://docs.cloud.google.com/looker/docs/tabbed-dashboards#apply-filters)
* The ability to [monitor dashboard tab usage with the **Dashboard** System Activity Explore](https://docs.cloud.google.com/looker/docs/tabbed-dashboards#monitor-dashboard-tab-usage-with-system-activity)
* The ability to [schedule or send a single dashboard tab or a specific set of tabs](https://docs.cloud.google.com/looker/docs/tabbed-dashboards#schedule-pdf)
* The ability to [download a single dashboard tab or a specific set of tabs](https://docs.cloud.google.com/looker/docs/tabbed-dashboards#download-pdf)
* The ability to [add a dashboard tab view to a board](https://docs.cloud.google.com/looker/docs/tabbed-dashboards#add-to-board)

### Feature

The [**Self-service Explores**](https://docs.cloud.google.com/looker/docs/exploring-self-service) feature is now supported on Snowflake connections. Your Looker admin can select a Snowflake connection in the [**Default Connection** field](https://docs.cloud.google.com/looker/docs/admin-panel-self-service-explore#enable) of the **Self-service Explores** admin page. On Snowflake connections, you can [upload comma-separated files (CSV) and Excel files (XLS and XLSX)](https://docs.cloud.google.com/looker/docs/exploring-self-service#files-from-computer) to create a self-service Explore.

### Feature

Looker has introduced a security sandboxing enhancement for Git command-line interface (CLI) operations. For Looker projects that are configured with SSH connections, this enhancement restricts which directories and executables can be accessed on the instance when Git worktree commands are executed. Looker projects that use HTTPS connections are not affected.

This sandboxing feature is enabled automatically for Cloud-hosted Looker (original) and Looker (Google Cloud core) instances starting in Looker 26.8.

For [customer-hosted](https://docs.cloud.google.com/looker/docs/glossary#customer-hosted) Looker instances, this security enhancement is available starting in Looker 26.10. To opt in to security sandboxing, you must install the [`proot` package](https://proot-me.github.io/) on your Looker host machine. If `proot` isn't installed, SSH-connected Git operations will still be executed successfully but won't have the sandboxing protection.

**Note:** This item was updated on May 29, 2026.

### Feature

The [Admin > Roles panel](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles) user interface has been updated.

### Feature

Looker admins can no longer create or manage API credentials for individual standard users in Looker (original) instances. Users must now [manage their own keys](https://docs.cloud.google.com/looker/docs/user-account#api-keys) from their **Account** page. Admins can [enable or disable self-service API key management](https://docs.cloud.google.com/looker/docs/admin-panel-users-users#api_keys) for users and continue to manage credentials for API-only service accounts. To improve security, API keys are no longer visible to admins while they are [sudoing](https://docs.cloud.google.com/looker/docs/admin-panel-users-users#impersonating_users) as another user.

---
## 2026-05-08

### Announcement

Dataplex Universal Catalog is now called Knowledge Catalog. The API, client
library, CLI, and Identity and Access Management (IAM) names remain unchanged.
For more information, see [Knowledge Catalog overview](https://docs.cloud.google.com/dataplex/docs/introduction).

---
## 2026-05-07

### Announcement

**Looker 26.8** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Sunday, May 10, 2026**
* Expected Looker (original) final deployment and download available: **Monday, May 25, 2026**
* Expected Looker (Google Cloud core) deployment start: **Monday, May 11, 2026**
* Expected Looker (Google Cloud core) final deployment: **Monday, May 25, 2026**

### Feature

The ability for dashboard editors to [set default row and column limits](https://docs.cloud.google.com/looker/docs/editing-user-defined-dashboards#download-limit) for dashboard tile downloads and for dashboard viewers to choose to edit these values when downloading the tile is now generally available.

### Feature

Now available in preview, you can create and use Conversational Analytics [data agents on dashboards](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents-dashboards). Dashboard agents use the [Production Mode](https://docs.cloud.google.com/looker/docs/dev-mode-prod-mode#production_mode) of content when querying Looker dashboards. **Note**: This feature is not yet available. This release note was updated on May 14, 2026.

### Feature

Now available in preview, you can [publish the Conversational Analytics Explore data agents](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents) that you create in Looker to Gemini Enterprise. All users who have the `save_agents` permission will be granted the `publish_agent_externally` permission. **Note**: This feature is not yet available. This release note was updated on May 14, 2026.

### Feature

The [`approximate`](https://docs.cloud.google.com/looker/docs/reference/param-field-approximate) parameter is now supported on Snowflake connections.

### Change

Conversational Analytics now supports [querying Looker Explores](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data) in [Development Mode](https://docs.cloud.google.com/looker/docs/dev-mode-prod-mode#development_mode).

### Fixed

An issue has been fixed where queries that used [custom calendars](https://docs.cloud.google.com/looker/docs/custom-calendars) with [subtotals](https://docs.cloud.google.com/looker/docs/table-options#subtotals) may have produced incorrect results.
**Note:** This item was updated on May 12, 2026.

### Fixed

An issue has been fixed where Looker could use an aggregate table of incorrect granularity if the SQL of a dimension was defined by using Liquid and if aggregate awareness was enabled. This feature now performs as expected.

### Fixed

An issue has been fixed where users who don't have the `see_user_dashboards` permission could get a 404 error when viewing the Looker home page. This feature now performs as expected.

### Fixed

An issue has been fixed where only admins could use the **Unlock Branch** feature. This feature is now available to LookML developers.

### Fixed

An issue has been fixed where the `sync_lookml_dashboard` API endpoint was not compatible with tabbed dashboards. This feature now performs as expected.

### Fixed

An issue has been fixed where the **Select All** button on dashboards filters could appear even if the filter was not populated. The **Select All** button will only appear when there is non-empty filter input.

### Fixed

The generic error message that Looker produces when BigQuery OAuth connections are being tested has been updated to encourage checking the correct root cause, such as context-aware access restrictions. This feature now performs as expected.

### Fixed

An issue has been fixed where enabling Admin Assistant could have no effect. This feature now performs as expected.

### Fixed

An issue has been fixed where Conversational Analytics could not be used when an IP allowlist was enabled.

### Fixed

An issue has been fixed where appending the string `/edit` to an Explore URL could incorrectly change the Explore UI to the legacy Explore UI. This feature now performs as expected.

### Fixed

The **Page breaks between tabs** option no longer appears on dashboards that don't have any tabs. This feature now performs as expected.

### Fixed

An issue has been fixed where enabling totals on a query with a period-over-period measure could cause Looker to return a 500 error. This feature now performs as expected.

### Fixed

An issue has been fixed where Looker could incorrectly display string filter options for a `time` timeframe instead of datetime filter options. This feature now performs as expected.

### Fixed

An issue has been fixed where LookML projects that contained the string "self-service" were incorrectly hidden in the **Manage LookML Projects** UI. This feature now performs as expected.

### Fixed

An issue has been fixed where navigating dialogs with the Tab key could cause the user to unexpectedly exit the dialog. This feature now performs as expected.

### Fixed

An issue has been fixed where Looker could fail to save Markdown files that were edited in the Looker IDE. This feature now performs as expected.

### Fixed

An issue has been fixed where updating dashboard filters could fail to update linked child filters. This feature now performs as expected. **Note:** This release note was updated on May 18, 2026. This feature is not yet available.

### Fixed

An issue has been fixed where clearing numeric input fields on the **Content Guardrails** admin page caused Looker to input a zero that would be appended to subsequent user input. This feature now performs as expected.

### Fixed

An issue has been fixed where clicking links inside an iframe could result in a 401 or 403 error when cookieless embed was enabled. This feature now performs as expected.

### Fixed

An issue has been fixed where LookML dashboards could fail to appear on the home page. This feature now performs as expected.

### Feature

The [Conversational Analytics Advanced Analytics](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-code-interpreter) feature, formerly known as the Code Interpreter, is now generally available.

---
## 2026-04-20

### Feature

Now available in preview, the [Looker VS Code Extension](https://docs.cloud.google.com/looker/docs/getting-started-vscode-extension) brings LookML development to local desktop IDEs like Visual Studio Code, Claude Code, and Cursor. The extension supports syntax highlighting, autocomplete, real-time file synchronization with your Looker instance, and LookML validation. With the Looker MCP server, it enables [AI-assisted development](https://docs.cloud.google.com/looker/docs/ai-assisted-development-vscode), allowing you to use natural language with agents like Gemini to generate and edit LookML code.

---
## 2026-04-15

### Breaking

Migrate your Teams webhook to "Workflows"

Microsoft is [retiring](https://mc.merill.net/message/MC1181996) the legacy Office 365 Connectors in favor of Power Automate Workflows. Connectors will stop working by the end of April 2026. To ensure that your Looker alerts continue to deliver to Teams, you must replace your current webhook URL with a new "Workflow" URL. For more information, see the [Migrate your Teams webhook to "Workflows"](https://docs.cloud.google.com/looker/docs/best-practices/migrate-teams-webhook-to-workflows) Best Practices notice.

---
## 2026-04-09

### Announcement

Starting with the Looker 26.8 release, which will release in May 2026, the following changes will occur:

* Looker (original) admins will no longer be able to access or manage the API credentials of their standard users.
* Looker (original) admins will be able to manage which users have access to individually owned API credentials.
* Users with access to API credentials will be able to access and manage their own API credentials.

Before your Looker instance is upgraded to the Looker 26.8 release, your admin must follow the steps in the [Migrating users to service accounts](https://docs.cloud.google.com/looker/docs/admin-panel-users-users#migrating) documentation page. This is to ensure admins can either create or migrate service accounts from existing standard users if they require access to users' API credentials.

For more information, see the [Discontinuing the admin capability to create, view, and manage API credentials for a standard user](https://docs.cloud.google.com/looker/docs/best-practices/admin-managed-api-keys-deprecation) deprecation notice.

---
## 2026-04-07

### Feature

The **Table Visualization Improvements** preview feature is now available and is disabled by default.

When this preview feature is enabled, you can use the following features for [table visualizations](https://docs.cloud.google.com/looker/docs/table-options):

* [Pagination](https://docs.cloud.google.com/looker/docs/table-options#pagination)
* [Show/Hide Table Headers](https://docs.cloud.google.com/looker/docs/table-options#row_and_header_formatting)
* [Table Borders](https://docs.cloud.google.com/looker/docs/table-options#row_and_header_formatting)
* [Cell Highlighting](https://docs.cloud.google.com/looker/docs/table-options#cell_highlighting)
* [Conditional formatting for string fields](https://docs.cloud.google.com/looker/docs/table-options#enable_conditional_formatting)
  + Note: When [Cell Highlighting](https://docs.cloud.google.com/looker/docs/table-options#cell_highlighting) is enabled, conditional formatting is not available.

---
## 2026-03-30

### Announcement

Starting March 30, 2026, the following features will begin rolling out.

### Feature

Available in preview for Looker (Google Cloud core), you can now track [end-to-end data lineage](https://docs.cloud.google.com/looker/docs/looker-core-lineage) from BigQuery to Looker content, including views, Explores, dashboards, and Looks, through the Looker and Dataplex lineage integration. This enables impact analysis to see how BigQuery changes affect downstream Looker (Google Cloud core) contents.

### Feature

The [Looker mobile application](https://docs.cloud.google.com/looker/docs/looker-core-mobile-app) now supports sending [alert notifications as push notifications](https://docs.cloud.google.com/looker/docs/mobile-app-alerts) to users who have the Looker mobile application on their mobile device. (This release note was updated on April 9, 2026 to reflect that this update is a feature and to correct a documentation link.)

### Feature

Available in preview, you can [publish the Conversational Analytics data agents](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data-agents) that you create in Looker to Gemini Enterprise.

### Feature

Available in preview, you can chat with [Conversational Analytics data agents](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data) in user-defined dashboards and in LookML dashboards. (Note: This feature is not yet available. This release note was updated on April 29, 2026.)

### Feature

The [**Enhanced Content Cleanup** preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#enhanced-content-cleanup) is now available. When this feature is enabled for your instance, it lets admins and content owners access an enhanced content management experience in Looker. The **Enhanced Content Cleanup** preview feature provides the following capabilities:

* Lets admins and users access a new **Unused content** folder to quickly identify and manage the unused content on a Looker instance.
* Lets admins programmatically schedule content cleanups for individual content or in bulk, and send automatic notifications to content owners.
* Lets content owners opt out of automated scheduled cleanups for specific content.
* Lets admins and users move content to the trash.

This feature is disabled by default. Learn more about [managing unused content with **Enhanced Content Cleanup**](https://docs.cloud.google.com/looker/docs/manage-unused-content).

### Feature

Now generally available, Looker has full support for connections with [AlloyDB for PostgreSQL](https://docs.cloud.google.com/looker/docs/db-config-alloydb). When you [create a connection](https://docs.cloud.google.com/looker/docs/connecting-to-your-db) in Looker, you can now select **Google Cloud AlloyDB for PostgreSQL** from the **Dialect** drop-down menu. This update doesn't affect existing AlloyDB connections that were created using the **PostgreSQL 9.5+** option in the Dialect menu.

### Feature

The [**New Looker Explore and Merge Query Experience** preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#new-looker-explore-and-merge-query-experience) is now available.

When this feature is enabled for your instance, it lets individual users have the option to try the redesigned Looker Explore and Merge Query interfaces. The streamlined interfaces let Looker users find connections and gain insights from their data more quickly. For an AI-assisted experience, enable additional options on the [**Gemini in Looker**](https://docs.cloud.google.com/looker/docs/admin-panel-platform-gil) page in the **Platform** section of the **Admin** panel.

This feature is disabled by default.

[Learn more about the new Explore and Merge Query experience](https://docs.cloud.google.com/looker/docs/new-explore-experience-overview).

### Feature

For [customer-hosted](https://docs.cloud.google.com/looker/docs/glossary#customer-hosted) Looker instances, Looker 26.6 supports MySQL 8.4.X for the Looker backend database. For customer-hosted instances that use MySQL 8.0.X for the Looker backend database, it is recommended that you [update to MySQL 8.4.X](https://docs.cloud.google.com/looker/docs/migrating-looker-backend-db-to-mysql#mysql-84x) as soon as you update your Looker instance to 26.6 or later. **Note:** This item was added on April 6, 2026.

### Feature

Available in preview, Looker (Google Cloud core) now [integrates with Dataplex Universal Catalog](https://docs.cloud.google.com/looker/docs/looker-core-dataplex), providing a unified discovery and management experience for your Looker metadata. This allows you to search for Looker assets like LookML models and dashboards directly within Dataplex, giving you a comprehensive view of your data landscape.

### Feature

When connecting Looker to your database, you can specify [additional Java Database Connectivity (JDBC) parameters](https://docs.cloud.google.com/looker/docs/connecting-to-your-db#additional_jdbc_parameters) that you want Looker to include when it communicates with your database driver. In order to keep your connection secure, Looker now has an allowlist for the additional JDBC parameters that are supported for each database dialect.

* If you try to create or update a connection that uses unsupported JDBC parameters, Looker will display an error message that shows the non-allowed parameters.
* If you have an existing connection that uses unsupported JDBC parameters, Looker will remove the parameters and then connect to your database.

For a list of the supported JDBC parameters for your dialect, see the "Supported JDBC parameters" section of the [database configuration instructions](https://docs.cloud.google.com/looker/docs/dialects#database_configuration_instructions) page for your dialect.

---
## 2026-03-26

### Feature

As part of Looker 26.6, Conversational Analytics now offers [new modes for asking questions](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data#ca-question-mode). Fast mode allows you to get answers more quickly. Thinking mode allows you to ask more complex questions and test your agent's capabilities.

### Feature

As part of Looker 26.6, [Conversational Analytics](https://docs.cloud.google.com/looker/docs/conversational-analytics-overview) will now ask you questions to clarify any ambiguities in your original query.

---
## 2026-03-25

### Announcement

**Looker 26.6** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Sunday, March 22, 2026**
* Expected Looker (original) final deployment and download available: **Sunday, April 5, 2026**
* Expected Looker (Google Cloud core) deployment start: **Monday, March 23, 2026**
* Expected Looker (Google Cloud core) final deployment: **Friday, April 3, 2026**

### Fixed

An issue has been fixed where creating or updating database connections that use OAuth (such as Snowflake or BigQuery) could fail with the error `JDBC Parameter Validation Failed`. This feature now performs as expected.

### Fixed

When no theme is selected, the Theme picker will now display "Default" rather than "None".

### Fixed

An issue has been fixed where dashboard themes were not applying color collections correctly. This feature now performs as expected.

### Fixed

An issue has been fixed where buttons on dashboards that used the extension framework could unnecessarily add `/embed/` to link URLs. This feature now performs as expected.

### Fixed

An issue has been fixed where the font and background color picker was not accessible when you edited visualizations on merge queries. This feature now performs as expected.

### Fixed

An issue has been fixed where opening the **Interaction Details** dialog on the **Historical Analytics Interactions Search** dashboard in a new window could result in a 401 error. This feature now performs as expected.

### Fixed

An issue has been fixed where searching for content could return a 500 error. This feature now performs as expected.

### Fixed

An issue has been fixed where pressing Enter to confirm IME composition when writing a message in Conversational Analytics would prematurely submit the message. This feature now performs as expected.

### Fixed

An issue has been fixed where the LookML Assistant could return a 404 error. This feature now performs as expected.

### Fixed

An issue has been fixed where tabs could be automatically added to existing dashboards. This feature now performs as expected.

### Fixed

An issue has been fixed where visualization tooltips on dashboards could use incorrect background or text colors. This feature now performs as expected.

### Fixed

An issue has been fixed where the **LookML dashboards** folder could fail to display the complete list of LookML dashboards. This feature now performs as expected.

### Breaking

Tabbed dashboards with unsupported layouts will now display a warning message prompting users to [update to a new layout](https://docs.cloud.google.com/looker/docs/best-practices/troubleshooting-unsupported-dashboard-layout).

---
## 2026-03-23

### Announcement

To enhance security, the [Looker language SDKs](https://docs.cloud.google.com/looker/docs/api-sdk) and the Looker API [`/login` endpoint](https://docs.cloud.google.com/looker/docs/reference/looker-api/latest/methods/ApiAuth/login) are being modified. They will exclusively accept passing credentials in the HTTP request body and will no longer support using URL query parameters.

**Release date**: This update is expected to take effect with the Looker 26.18 release in October 2026.

**Potential impact**: Any scripts or applications currently passing credentials in the URL query parameters in the Looker SDK libraries, or directly calling the `/login` API endpoint, will fail after this update.

**Who is affected**: All customers using Looker SDKs, custom scripts, or applications that call the `/login` API endpoint directly.

**Action required**:

We have sent a message to your affected customers. However, to help avoid service disruptions, please recommend that they evaluate their environment and take the following actions before October 2026:

* **Upgrade SDKs:** Upgrade the Looker SDKs to version 26.4 or later as soon as possible.
* **Update custom scripts:** Modify any scripts or applications that rely on passing Looker API credentials in URL query parameters so that they will pass credentials in the HTTP request body.
* **Test the environment:** Validate these changes in an environment that can identify these potential misconfigurations.

---
## 2026-03-20

### Feature

A new version of the Looker mobile app is available for iOS (version 2.2.0) and Android (version 2.0.88). The mobile app now includes the following features and improvements:

* The app supports tabbed dashboards.
* You can open dashboard links directly in the app.
* Load time has been improved.
* Dashboard opening zoom bugs and other issues have been fixed.

---
## 2026-03-17

### Announcement

As part of Looker 26.4, the following features will begin rolling out on March 17, 2026.

### Feature

Looker **Connections Settings** page has a new option, [**Disable Connection**](https://docs.cloud.google.com/looker/docs/connecting-to-your-db#disable_connection), that allows a Looker admin to disable a connection in cases where there are downstream issues with the database, instead of killing queries manually or allowing queries to remain in the query queue. When the connection is disabled, Looker will not send queries to the database and will return an error message to users.

### Feature

The [**Visualization Assistant**](https://docs.cloud.google.com/looker/docs/custom-looker-visualization-gemini), which lets you customize formatting options for Looker visualizations in natural language with Gemini assistance, is now generally available. This assistant can be enabled by turning on the **Gemini in Looker** and **Looker Assistants** settings on the **Gemini in Looker** page in the **Platform** section of the **Admin** panel.

### Feature

The [**Self-service Explores**](https://docs.cloud.google.com/looker/docs/exploring-self-service) feature is now generally available.

In addition, if your Looker admin has [enabled your Looker instance to support OAuth for Google Sheets uploads](https://docs.cloud.google.com/looker/docs/admin-panel-self-service-explore#enabling_oauth_for_uploads), the self-service Explores feature supports [uploading data from Google Sheets using Google Drive navigation](https://docs.cloud.google.com/looker/docs/exploring-self-service#oauth).

### Feature

The [content certification](https://docs.cloud.google.com/looker/docs/content-certification) feature is now generally available. In Looker 26.4, the following support has been added:

* LookML Explores can now be certified.
* Looker admins can now automatically certify all current and future LookML dashboards and LookML Explores.
* When [Enhanced Search](https://docs.cloud.google.com/looker/docs/finding-content#enhanced_search) is enabled, searching for content now includes the ability to sort and filter search results based on certification status.

### Feature

The [Continuous Integration (CI)](https://docs.cloud.google.com/looker/docs/continuous-integration) feature is updated for better integration with the Looker user interface:

* Your Looker instance will be migrated to the new version of Looker CI. The migration will take a few minutes.
* While your instance is migrating, any existing CI suites will not appear on the CI [**Suites**](https://docs.cloud.google.com/looker/docs/ci-create-suite#creating_a_ci_suite) page, and the history on the CI [**Runs**](https://docs.cloud.google.com/looker/docs/ci-view-results) page will be empty. During this time, do not create new suites or initiate manual runs.
* When the migration is complete, the **Suites** and **Runs** pages will be repopulated.
* If you encounter an issue during the migration, please report it using the [Looker Continuous Integration - Preview Issue Tracker form](https://docs.google.com/forms/d/e/1FAIpQLSed30eICYruU45R8WZQH6hIui28xtdDnejfetzpLHQ5PK0ZeA/viewform?usp=dialog).

The updated Looker Continuous Integration feature includes the following:

* Your Looker admin no longer needs to manually add CI users. After your Looker instance is [enabled for CI](https://docs.cloud.google.com/looker/docs/continuous-integration#enable-ci) (or once your instance is updated to the new CI, if your instance was already enabled for CI), Looker automatically creates ten Looker CI users. The Looker CI users are created in the [Looker CI Users user group](https://docs.cloud.google.com/looker/docs/admin-panel-users-groups#ci-users) with the [Looker CI Users role](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#ci-users). A Looker admin can view the Looker CI users from the **Service Accounts** tab of the [**Users**](https://docs.cloud.google.com/looker/docs/admin-panel-users-users) Admin page.
* A new [**GitHub** table](https://docs.cloud.google.com/looker/docs/admin-panel-platform-ci#github-table) on the **Continuous Integration** Admin page lists the GitHub repositories that have been granted access to the Looker CI GitHub application, which enables Looker CI to [be triggered automatically when pull requests are created](https://docs.cloud.google.com/looker/docs/ci-create-suite#triggers).

**Note:** This item was updated on March 27, 2026.

### Feature

The **Dashboard Tile Limits** preview feature is now available, and is disabled by default.

When enabled, the **Dashboard Tile Limits** preview feature lets admins set limits to how many query tiles can be added to each tab in a dashboard. Admins can set these limits in the **Maximum Query Tiles per tab** setting on the **Content guardrails** admin page.

### Feature

The Gemini in Looker assistant that helps you [generate LookML parameters](https://docs.cloud.google.com/looker/docs/write-lookml-gemini) is now available to enable individually from other Gemini in Looker features. This assistant, which continues to be available in preview, suggests LookML parameters that are based on the natural language prompts that you add to your project files. This assistant can be enabled by turning on the **Gemini in Looker** and **LookML Assistant** settings on the **Gemini in Looker** page in the **Platform** section of the **Admin** panel.

### Feature

The [**Increased Row Limit** preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#increased-row-limit) feature is now available, and is disabled by default.

When enabled, the **Increased Row Limit** preview feature lets admins set row limits up to 50,000 rows or datapoints for [map charts](https://docs.cloud.google.com/looker/docs/google-map-options), [scatterplot charts](https://docs.cloud.google.com/looker/docs/scatter-options), and [table charts](https://docs.cloud.google.com/looker/docs/table-options). Admins can set the limits for each visualization type in the [**Visualization limits**](https://docs.cloud.google.com/looker/docs/admin-panel-performance-center-content-guardrails#visualization-limits) setting on the **Content guardrails** admin page.

Table charts, scatterplot charts, and Google Maps charts that have increased row limits are subject to additional limitations when you download, send, or schedule dashboards in PDF format. See [Downloading or delivering dashboards in rendered formats](https://docs.cloud.google.com/looker/docs/best-practices/rendered-format-options-downloading-delivering-dashboards) for more information about scheduling and downloading dashboard PDFs with increased row limits.

**Note:** This item was originally published on March 16, 2026 and was updated on March 17, 2026.

### Feature

Now available in preview, you can use Gemini in Looker to [assist you in writing Looker expressions](https://docs.cloud.google.com/looker/docs/gemini-expression-asst) for [table calculations](https://docs.cloud.google.com/looker/docs/table-calculations) and [custom fields](https://docs.cloud.google.com/looker/docs/custom-fields). This feature can be enabled by turning on the **Expression Assistant** setting on the **Gemini in Looker** page in the **Platform** section of the **Admin** panel.

### Feature

The [**Enhanced Search** preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#enhanced-search) is now available.

When enabled, [Enhanced Search](https://docs.cloud.google.com/looker/docs/finding-content#enhanced_search) helps you find saved content on your instance using Gemini in Looker. Enhanced Search moves beyond keyword matching to interpreting the conceptual meaning of your search queries, letting you search for saved content using business terms or analytical questions (for example, "total customer acquisition cost").

You can filter your search results to limit them to specific content types, folders, content creators, creation dates, modification dates, and the content certification status.

To enable Gemini in Looker assistance with searching content, you must also enable the **Semantic Search** setting on the **Gemini in Looker** page in the **Platform** section of the **Admin** panel.

**Note:** The **Semantic Search** option will begin rolling out on April 6, 2026. This item was updated on April 2, 2026.

### Feature

Now available in preview, Gemini in Looker can automatically [generate Quick Start analyses for Explores](https://docs.cloud.google.com/looker/docs/gemini-quick-starts). This feature can be enabled by turning on the **AI-assisted Quick Starts** setting on the **Gemini in Looker** page in the **Platform** section of the **Admin** panel.

**Note:** This feature is not yet available. This item was modified on March 19, 2026.

### Feature

Available in preview, you can now use custom calendars, such as fiscal or retail calendars, for [dialects that support it](https://docs.cloud.google.com/looker/docs/custom-calendars#supported_dialects_for_custom_calendars). The [custom calendar](https://docs.cloud.google.com/looker/docs/custom-calendars) feature lets your Looker developers create a LookML model of a custom calendar table in your database and then create [custom calendar dimension groups](https://docs.cloud.google.com/looker/docs/reference/param-field-dimension-group#custom_calendar_type) that use the custom calendar. Your end users can then create Explore queries using the custom calendar dimension timeframes.

In addition, your LookML developers can create [period-over-period](https://docs.cloud.google.com/looker/docs/period-over-period) measures based on custom calendar dimension groups.

**Note:** This item was updated on March 19, 2026.

### Feature

Conversational Analytics now offers [new modes for asking questions](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data#ca-question-mode). Fast mode allows you to get answers more quickly. Thinking mode allows you to ask more complex questions and test your agent's capabilities. (Note: Question modes are not yet available. This release note was updated on March 24, 2026.)

---
## 2026-03-16

### Feature

The [**Increased Row Limit** preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#increased-row-limit) feature is now available, and is disabled by default.

When enabled, the **Increased Row Limit** preview feature lets admins set row limits up to 50,000 rows or datapoints for [map charts](https://docs.cloud.google.com/looker/docs/google-map-options), [scatterplot charts](https://docs.cloud.google.com/looker/docs/scatter-options), and [table charts](https://docs.cloud.google.com/looker/docs/table-options). Admins can set the limits for each visualization type in the [**Visualization limits**](https://docs.cloud.google.com/looker/docs/admin-panel-performance-center-content-guardrails#visualization-limits) setting on the **Content guardrails** admin page.

Table charts, scatterplot charts, and Google Maps charts that have increased row limits are subject to additional limitations when you download, send, or schedule dashboards in PDF format. See [Downloading or delivering dashboards in rendered formats](https://docs.cloud.google.com/looker/docs/best-practices/rendered-format-options-downloading-delivering-dashboards) for more information about scheduling and downloading dashboard PDFs with increased row limits.

### Announcement

The following features will roll out over a four-day period starting March 17, 2026.

---
## 2026-03-12

### Feature

Looker (Google Cloud core) instances with public or hybrid connections now support [IP allowlists](https://docs.cloud.google.com/looker/docs/looker-core-ip-allowlist), which enhance security by ensuring that only traffic from specified IP addresses can access your instance. To connect to certain Google Cloud services, like Conversational Analytics or Connected Sheets, you can [select an option](https://docs.cloud.google.com/looker/docs/looker-core-ip-allowlist#allowlist-services) to automatically allowlist the necessary IP ranges for those services. You can configure an IP allowlist for an existing instance by editing it in the Google Cloud console.

This feature will roll out to instances over the next week.

### Change

The [**Granular Dashboard Sizing** preview feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features#granular-dashboard-sizing) is temporarily unavailable for some Looker instances. Any dashboard tiles that were resized during this feature's enablement will revert to Looker's original sizing constraints.

(**Note**: This release note was added on March 16, 2026.)

---
## 2026-03-11

### Feature

Beginning in Looker 26.4, customer-hosted Looker instances will use a new LookML parser with optimized performance. This parser is already in use for Looker-hosted instances. For customer-hosted instances on Looker 26.4, if you want to revert to the legacy parser, contact Looker Support for details on how to disable the new parser. The legacy parser will be fully deprecated in Looker 26.6.

---
## 2026-03-09

### Feature

It is no longer necessary to [manually configure OAuth credentials](https://docs.cloud.google.com/looker/docs/looker-core-create-oauth) when creating a Looker (Google Cloud core) instance that uses only public secure connections and no custom domain. For these instances, Looker (Google Cloud core) now automatically manages OAuth client and secret information, simplifying the setup process. Manual OAuth configuration is still required for instances that use private connections, hybrid connections, or a custom domain.

---
## 2026-03-05

### Fixed

An issue has been fixed where dashboard buttons that open links in a new tab could fail to work properly when cookieless embed was enabled. This feature now performs as expected.

### Fixed

An issue has been fixed where certain tables were being unnecessarily truncated when they were downloaded to PDF. This feature now performs as expected.

### Fixed

An issue has been fixed where the "raw" timeframe of a `dimension_group` could be displayed in a 12-hour format instead of the expected 24-hour format. This feature now performs as expected.

### Fixed

An issue has been fixed where dimension fill could fail to populate values when the row limit is reached. This feature now performs as expected.

### Feature

Full support for connections with [AlloyDB for PostgreSQL](https://docs.cloud.google.com/looker/docs/db-config-alloydb) is available in preview. When you [create a connection](https://docs.cloud.google.com/looker/docs/connecting-to-your-db) in Looker, you can now select **Google Cloud AlloyDB for PostgreSQL** from the Dialect drop-down menu. This update does not affect existing AlloyDB connections that were created using the **PostgreSQL 9.5+** option in the Dialect menu.

**Note:** This item was updated March 9, 2026.

### Feature

Dashboard filter enhancements are now generally available. Dashboard filter enhancements include the following improvements:

* Persistent filter suggestion drop-down: Filter suggestion drop-downs remain open for easier multi-selection for [tag list](https://docs.cloud.google.com/looker/docs/filters-user-defined-dashboards#tag-list) and [advanced filter](https://docs.cloud.google.com/looker/docs/filters-user-defined-dashboards#advanced_filters) type filters.
* Select or deselect all filter values: Lets users select or deselect all values in tag list and advanced filter type filters.
* Limit condition controls for advanced filters: Lets dashboard creators limit the condition options that are available to users for advanced filters.
* Enable [**Include custom filter values**](https://docs.cloud.google.com/looker/docs/presenting-content#adding_dashboards_to_boards_with_custom_filter_values_applied) by default for boards: Admins can choose to enable Include custom filter values for boards by default instance-wide.

### Feature

[Tabbed dashboards](https://docs.cloud.google.com/looker/docs/tabbed-dashboards) are now generally available. Dashboard editors can use tabs to organize dashboard content across multiple tabs within a single dashboard. Adding tabs to dashboards lets you do the following:

* Better organize content: Group related visualizations and tiles into separate tabs.
* Improve data storytelling: Guide viewers through different aspects of your data in a structured way.
* Enhance performance: Load only the tiles on an active tab, potentially speeding up initial dashboard load times.
* Reduce clutter: Consolidate multiple related analyses into a single dashboard.

### Fixed

An issue has been fixed where dashboard table tiles could fail to display the scroll bar and total row. This feature now performs as expected.

### Feature

The **Labs** page in the **Admin** panel has been renamed **Preview Features**. The new page organizes in-progress features into two categories to provide better clarity on their status:

* **Preview features**: These features have a planned path to general availability.
* **Labs features**: These experimental features may be removed from the product at any time, and issues may not be resolved.

Your enablement status for each feature has not changed. For more information, see the [Preview Features](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features) documentation page.

### Fixed

An issue has been fixed where Looker could fail to retain sorts when content from a drill modal was being downloaded. This feature now performs as expected.

### Feature

The Looker API now includes Looker [Conversational Analytics endpoints](https://docs.cloud.google.com/looker/docs/reference/looker-api/latest/methods/ConversationalAnalytics) that you can use with applications that embed Looker to create and manage agents, conversations, and messages.

For tips on using the Conversational Analytics endpoints, see the [Best practices for using the ConversationalAnalytics API endpoints in Looker's API](https://docs.cloud.google.com/looker/docs/best-practices/ca-apis-in-looker-api-best-practices) documentation page.

**Note:** This item was updated March 13, 2026.

### Fixed

An issue has been fixed where selecting the **Expand tables** option during a PDF download or schedule could cause the tables to shrink instead of expand. This feature now performs as expected.

### Fixed

An issue has been fixed where pivoted columns could fail to be sorted correctly when content was being downloaded. This feature now performs as expected.

### Fixed

An issue has been fixed where conditional formatting rules could fail to be saved. This feature now performs as expected.

### Fixed

An issue has been fixed where LookML dashboards could not be created using the `ProjectFile` API endpoint. This feature now performs as expected.

### Feature

Custom tooltips are now generally available and supported for more visualization types. Custom tooltips let you configure tooltips within the [Explore visualization editor](https://docs.cloud.google.com/looker/docs/creating-visualizations#quick_guide) by using a combination of UI settings and an HTML editor that supports Liquid templating. Custom tooltips are supported for most visualization types except the following:

* [Donut multiples charts](https://docs.cloud.google.com/looker/docs/donut-multiples-options)
* [Word cloud charts](https://docs.cloud.google.com/looker/docs/word-cloud-options)
* [Static map (regions) charts](https://docs.cloud.google.com/looker/docs/map-regions-options)
* [Static maps (points) charts](https://docs.cloud.google.com/looker/docs/map-points-options)
* Charts made using the Chart Config Editor (with the exception of [Sankey charts](https://docs.cloud.google.com/looker/docs/sankey))
* Custom visualizations

[Learn more about custom tooltips](https://docs.cloud.google.com/looker/docs/custom-tooltips).

### Fixed

An issue has been fixed where Looker would prevent users from saving changes on the Content Guardrails admin settings page. This feature now performs as expected.

### Fixed

An issue has been fixed where Looker could fail to recognize non-numeric values in conditional formatting rules for single value visualizations. This feature now performs as expected.

### Fixed

An issue has been fixed where entering Japanese characters into advanced filters could add extra characters. This feature now performs as expected.

### Announcement

**Looker 26.4** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Sunday, March 8, 2026**
* Expected Looker (original) final deployment and download available: **Thursday, March 19, 2026**
* Expected Looker (Google Cloud core) deployment start: **Monday, March 16, 2026**
* Expected Looker (Google Cloud core) final deployment: **Monday, March 23, 2026**

### Fixed

An issue has been fixed where dashboards that used ClickHouse connections could fail to load with a `ClassCastException` error. This feature now performs as expected.

### Feature

The [Embed Conversational Analytics](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-embedding) feature is now generally available. In Looker 26.4, the following support has been added:

* Embedding Conversational Analytics is now supported on Looker (Google Cloud core).
* The Looker [embed SDK](https://docs.cloud.google.com/looker/docs/embed-sdk-demo) now supports embedded Conversational Analytics.
* [Embedded themes](https://docs.cloud.google.com/looker/docs/themes-for-embedded-dashboards-and-explores) are now partially supported with embedded Conversational Analytics. All of the [General options](https://docs.cloud.google.com/looker/docs/themes-for-embedded-dashboards-and-explores#general) for themes are supported. All other theme options are not supported.

### Fixed

An issue has been fixed where comma-separated negative filters could be incorrectly interpreted with OR logic in the filter UI. This feature now performs as expected.

### Feature

The **Gemini in Looker** page in the **Admin** panel has been redesigned to allow Looker admins to selectively enable Gemini in Looker features. For more information about how to enable the features that are available for each Looker instance type, see the following documentation:

* Looker (Google Cloud core): [Administer Gemini on your Looker (Google Cloud core) instance](https://docs.cloud.google.com/looker/docs/looker-core-admin-gemini)
* Looker: [Admin settings – Gemini in Looker](https://docs.cloud.google.com/looker/docs/admin-panel-platform-gil)

### Breaking

Project-level local git hooks are no longer supported for security reasons. This change will have no effect on Looker-hosted instances, but it may affect customer-hosted instances depending on your Git setup.

### Feature

The [Preview Features page](https://docs.cloud.google.com/looker/docs/admin-panel-general-preview-features) is now available in the **Admin** panel for Looker (Google Cloud core). This page lets you enable or disable new features that are currently in preview.

The following preview features are now available in Looker (Google Cloud core):

* Access Content Certification
* Granular Dashboard Sizing
* Internal Dashboard Theming
* Tile Download Default Options

Preview features that are categorized as "Labs" on the **Preview Features** page of the **Admin** panel aren't supported in Looker (Google Cloud core).

---
## 2026-03-02

### Feature

You can now [manage backups](https://docs.cloud.google.com/looker/docs/looker-core-backup-restore) for Looker (Google Cloud core) instances in the Google Cloud console. From the new **Backups** tab on the instance details page, you can create manual backups, and you can view, restore, or delete both automatic and manual backups. Previously, these operations were only available through the gcloud command-line tool.

---
## 2026-02-17

### Feature

Now available in preview, the **Self-service Explores** feature supports [uploading data from Google Sheets](https://docs.cloud.google.com/looker/docs/exploring-self-service#from-sheets). To support uploading data from Google Sheets, your Looker admin must [enable the required APIs](https://docs.cloud.google.com/looker/docs/admin-panel-self-service-explore#enable-apis) in the Google Cloud project that houses your BigQuery database.

### Feature

Looker admins can grant the new [`schedule_without_limit` permission](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#schedule_without_limit) to restrict a user's ability to [deliver all data results from a Look or an Explore](https://docs.cloud.google.com/looker/docs/delivering-looks-explores). This permission must be combined with another Looker permission that permits delivering data.

This permission will be automatically granted to any existing roles that already contain a data delivery permission. Looker admins must remove this permission from any users whom they wish to prevent from delivering all results from a Look or an Explore.

**Note:** This item was added on February 19, 2026.

### Feature

Now available in preview, dashboard editors can change the size and layout of dashboard tiles with more granularity. To enable this feature, a Looker admin must turn on the [**Granular Dashboard Sizing** Labs feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-labs#granular-dashboard-sizing).

### Feature

Now available in preview, the [**Embed Conversational Analytics** Labs feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-labs#embed_conversational_analytics) is now available. When enabled, the Embed Conversational Analytics Labs feature lets you [embed Conversational Analytics conversations and agents in an iframe](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-embedding) like other Looker content types.

### Announcement

The following features will roll out over a four-day period starting February 17, 2026.

### Feature

Now available in preview, LookML developers can unlock their Git branch in cases where their Git branch is locked as a result of another Git operation in progress or a previous Git operation failing. When the Git repository is locked, Looker displays the **Unlock Branch** option in the [**Git Actions** panel](https://docs.cloud.google.com/looker/docs/git-command-reference#git_actions_panel) of the Looker IDE. In addition, if a LookML developer tries to commit a change on a locked Git branch, Looker displays a warning in the **Commit** dialog, along with an option to delete the Git lock. See the [Using version control and deploying](https://docs.cloud.google.com/looker/docs/version-control-and-deploying-changes#unlock-branch) documentation page for details.

**Note:** This item was added on February 18, 2026.

### Feature

The [content certification](https://docs.cloud.google.com/looker/docs/content-certification) feature, already available in preview, includes the following updates:

* The [**Settings**](admin-panel-general-settings) page in the **General** section of the **Admin** panel now includes options that let admins enable or disable content certification, set a custom URL for the certification process, and control whether certification is revoked when content is edited.
* LookML dashboards can now be certified.
* Looks and dashboards that are based on uncertified self-service Explores now display the "ungoverned" badge.
* Searching for content now includes the ability to sort content based on its certification status. (**Note**: This capability is not yet available. This item was modified on February 26, 2026.)

### Feature

Now available in preview, the **In-database merge queries** feature is supported for [merging results](https://docs.cloud.google.com/looker/docs/merged-results) of two queries that are on the same BigQuery connection. Previously, the join for merging results was always performed in Looker memory, which limited each query to 5,000 rows that could be calculated in the join. If your Looker admin has enabled the [**In-database merge queries** Looker Labs feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-labs#in-database-merge-queries), the join between two queries that are on the same BigQuery connection is performed in the BigQuery database itself. Performing the join in the database is more performant and allows for unlimited rows that can be joined.

### Feature

Now available in preview, dashboard editors can [set default options for how the download of a dashboard tile includes query results](https://docs.cloud.google.com/looker/docs/editing-user-defined-dashboards#download-limit). They can set the download to include by default all query results or the current result table that is displayed in the visualization, or set a custom number of rows and columns. To enable this feature, a Looker admin must turn on the [**Tile Download Default Options** Labs feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-labs#dashboard-tile-download-limits).

### Feature

Now available in preview, the **Self-service Explores** feature supports updating the data for a self-service Explore. The owner of a self-service Explore can update it with data from the latest version of the file that was used to create the self-service Explore. See the [Creating self-service Explores](https://docs.cloud.google.com/looker/docs/exploring-self-service#update-data) documentation page for more information.

### Feature

The [System Activity **User Activity** dashboard](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#user_activity_dashboard) has been updated to improve authentication troubleshooting. New information includes recent login failures, the authentication method that was used, the error message that was returned, and the time of the attempt.

---
## 2026-02-09

### Fixed

An issue has been fixed where some drill links could fail to work when cookieless embed was enabled. This feature now performs as expected.

### Feature

When you are [delivering content to an SFTP server](https://docs.cloud.google.com/looker/docs/delivering-looks-explores#delivery_options_for_sftp_servers), additional key exchange algorithms and host key algorithms are now supported.

### Change

When you use [Elite System Activity](https://docs.cloud.google.com/looker/docs/elite-system-activity), the `merge_query` table now refreshes every 10 minutes.

### Fixed

An issue has been fixed where the pagination option was not being displayed in the LookML Dashboards folder for some users.
This feature now performs as expected.

### Feature

The user attribute pairing user interface for [SAML](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-saml), [LDAP](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-ldap), and [OpenID Connect](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-openid-connect) authentication has been updated. A new "Manage Pairings" side panel provides a robust interface for adding, removing, and viewing attribute pairings. This new interface also includes filtering and pagination and allows for a single claim to be associated with multiple Looker user attributes.

### Fixed

An issue has been fixed where custom dimensions that were based on numeric fields could be converted to strings, which caused incorrect sorting. This feature now performs as expected.

### Fixed

An issue has been fixed where choosing a non-default color collection and then choosing a custom color in a conditional formatting rule could cause the rule to revert to the default color collection. This feature now performs as expected.

### Feature

The [Customer Engineer Advanced Editor](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#customer_engineer_advanced_editor) default role now includes the `gemini_in_looker`, `chat_with_agent`, `chat_with_explore`, and `save_agents` permissions, which grant access to Gemini features and Conversational Analytics functionality.

### Fixed

An issue has been fixed where a modification to the color palette for the "Along a scale..." conditional formatting feature could fail to be saved. This feature now performs as expected.

### Fixed

An issue has been fixed where non-admin users could not favorite
LookML dashboards. This feature now performs as expected.

### Feature

Looker admins can now [grant essential Google Cloud services](https://docs.cloud.google.com/looker/docs/admin-panel-server-ip-allowlist), such as [Conversational Analytics](https://docs.cloud.google.com/looker/docs/conversational-analytics-overview), access to a Looker instance, even when an IP allowlist is active.

### Fixed

An issue has been fixed where Looker could return a 500 error if a user with one or more single quotes in their name attempted to commit LookML. This feature now performs as expected.

### Feature

Now available in preview, Looker has full support for connections with [AlloyDB for PostgreSQL](https://docs.cloud.google.com/looker/docs/db-config-alloydb). When you [create a connection](https://docs.cloud.google.com/looker/docs/connecting-to-your-db) in Looker, you can now select "Google Cloud AlloyDB for PostgreSQL" from the Dialect drop-down menu. This update does not affect existing AlloyDB connections that were created using the PostgreSQL 9.5+ option in the Dialect menu.

### Fixed

An issue has been fixed where switching a visualization type from Table to Single Value could carry over unwanted conditional formatting. This feature now performs as expected.

### Fixed

An issue has been fixed where conditional formatting no longer appeared on certain dashboard tiles. This feature now performs as expected.

### Change

The Looker Action Hub has been updated to support newer API versions for Google Ads (from v19 to v22) and Facebook Custom Audiences (from v22 to v24).

### Feature

The **Increase SQL Runner Schema and Table Limit** Labs feature is now available in private preview.

**Note:** This item was added on February 20, 2026 and updated on March 2, 2026.

### Fixed

An issue has been fixed where changing the collection in a conditional formatting rule could reset styles for the rule. This feature now performs as expected.

### Fixed

An issue has been fixed where the filter bar would automatically expand on dashboard load when the filter location was set to "Right". This feature now performs as expected.

### Fixed

An issue has been fixed where switching filter types from `Matches (Advanced)` to another filter type could populate that filter with an incorrect filter configuration. This feature now performs as expected.

### Fixed

An issue has been fixed where adding a new field to a conditionally formatted result set could fail to apply the conditional formatting to the new field. This feature now performs as expected.

### Fixed

An issue has been fixed where dashboard tiles with titles that included the % symbol could not be downloaded in the Safari 26.0 browser. This feature now performs as expected.

### Breaking

When you use [Elite System Activity](https://docs.cloud.google.com/looker/docs/elite-system-activity), all System Activity fields of the `longtext` type that have a size greater than 2 MB will be truncated. If a table has only one column with a `longtext` type, that column will be set to a maximum of 1.9 MB in size. If a table has multiple columns of the `longtext` type, the total maximum size across all such columns is 2 MB, and this limit is distributed uniformly among those columns. For example, if a table has `x` `longtext` columns, each column will have a maximum length of 2 MB divided by `x`.

### Announcement

**Looker 26.2** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Monday, February 9, 2026**
* Expected Looker (original) final deployment and download available: **Monday, February 16, 2026**
* Expected Looker (Google Cloud core) deployment start: **Monday, February 9, 2026**
* Expected Looker (Google Cloud core) final deployment: **Friday, February 27, 2026**

### Feature

Looker admins can now enforce a [password expiration policy](https://docs.cloud.google.com/looker/docs/admin-panel-authentication-password#setting_password_expiration), enhancing security for users who authenticate with an email and a password. This new feature lets admins set a password expiration window between 30 and 365 days. Fourteen days before password expiration, a banner will notify the user, and, once their password has expired, the user must reset it at the next login.

---
## 2026-02-06

### Deprecated

The DataRobot [action](https://docs.cloud.google.com/looker/docs/actions-overview) is now deprecated. This action is no longer available in the Looker Action Hub.

---
## 2026-02-02

### Feature

Conversational Analytics now displays its reasoning for how it analyzes queries. After you enter your query, click [**Show reasoning**](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-data#show-reasoning) to see a plain text explanation of the steps that Conversational Analytics took to interpret your query.

---
## 2026-01-28

### Feature

You can now view the public [egress IP addresses](https://docs.cloud.google.com/looker/docs/looker-core-view-console#details_tab) for Looker (Google Cloud core) instances that use Private Service Connect and controlled native egress. These IP addresses may be used when setting up [outbound connections](https://docs.cloud.google.com/looker/docs/looker-core-create-psc#configure-outbound).

---
## 2026-01-26

### Feature

**Available January 29, 2026:** Conversational Analytics includes a **Show reasoning** toggle that provides step-by-step insight into how the agent reaches its answers. This update also includes improvements to overall answer accuracy. See the [Conversational Analytics API](https://docs.cloud.google.com/gemini/docs/conversational-analytics-api/overview) documentation for details.

### Feature

Updates to the [Continuous Integration (CI)](https://docs.cloud.google.com/looker/docs/continuous-integration) feature will be available in February, 2026.

**Note:** This item was added on January 28, 2026 and updated on January 30, 2026.

### Feature

Gemini in Looker can now [generate a summary and an analysis of an Explore](https://docs.cloud.google.com/looker/docs/explore-summary-gemini).

### Feature

Now available in preview, the [**Configuration** tab of the **Projects Settings** page](https://docs.cloud.google.com/looker/docs/git-options#configuration) in the Looker IDE contains a **Delete Developer Copy** button that lets LookML developers delete their local developer copy of the project's Git repository. See the [Using version control and deploying](https://docs.cloud.google.com/looker/docs/version-control-and-deploying-changes#delete-dev-copy) documentation page for details.

### Announcement

**Looker 26.0** includes the following feature updates, which will start rolling out on January 26, 2026:

### Feature

The [**Self-service Explores** admin page](https://docs.cloud.google.com/looker/docs/admin-panel-self-service-explore) now supports a connection test button so that Looker admins can verify that the BigQuery connection is able to support self-service Explores.

### Feature

The [Tabbed Dashboards Labs feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-labs#tabbed-dashboards) is now available. The Tabbed Dashboards Labs feature lets dashboard editors organize dashboard content across multiple tabs within a single dashboard. Adding tabs to dashboards lets you do the following:

* Better organize content: Group related visualizations and tiles into separate tabs.
* Improve data storytelling: Guide viewers through different aspects of your data in a structured way.
* Enhance performance: Load only the tiles on an active tab, potentially speeding up initial dashboard load times.
* Reduce clutter: Consolidate multiple related analyses into a single dashboard.

This feature is only for Looker (original) instances and is enabled by default.

### Feature

The [Dashboard Filter Enhancements Labs feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-labs#dashboard-filter-enhancements) is now available. The Dashboard Filter Enhancements Labs feature includes the following improvements:

* Persistent filter suggestion drop-down: Filter suggestion drop-downs remain open for easier multi-selection for [tag list](https://docs.cloud.google.com/looker/docs/filters-user-defined-dashboards#tag-list) and [advanced filter type](https://docs.cloud.google.com/looker/docs/filters-user-defined-dashboards#advanced_filters) filters.
* Select or deselect all filter values: Lets users select or deselect all values in tag list and advanced filter type filters.
* Limit condition controls for advanced filters: Lets dashboard creators limit the condition options that are available to users for advanced filters.
* Enable [Include custom filter values](https://docs.cloud.google.com/looker/docs/presenting-content#adding_dashboards_to_boards_with_custom_filter_values_applied) by default for boards: Admins can choose to enable Include custom filter values for boards by default instance-wide.

This feature is only for Looker (original) instances and is enabled by default.

### Feature

The [Custom Tooltips Labs feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-labs#custom-tooltips) is now available. The Custom Tooltips Labs feature lets you configure tooltips within the Explore [visualization editor](https://docs.cloud.google.com/looker/docs/creating-visualizations#quick_guide) using a combination of UI settings and an HTML editor that supports Liquid templating.

This feature is only for Looker (original) instances and is enabled by default.

---
## 2026-01-14

### Feature

Looker (Google Cloud core) is now available in the asia-southeast3 (Bangkok) region. For more information, see the [Looker (Google Cloud core) locations](https://docs.cloud.google.com/looker/docs/looker-core-locations#asia-pacific) documentation.

---
## 2026-01-08

### Fixed

An issue has been fixed where Looker would generate inefficient SQL for some Databricks queries that included date manipulation for weekly data. Looker now uses Databricks functions like `date_trunc` when generating SQL.

### Fixed

For the Spanish (`es_ES`) locale, the weekday initials for Sunday and Tuesday in the schedule dashboard dialog have been set to the correct values (`D` and `M`).

### Feature

The JDBC driver for [Apache Spark 3+](https://docs.cloud.google.com/looker/docs/db-config-apache-spark) connections has been updated to version 2.7.6.

### Fixed

An issue has been fixed where applying filters to a Google Map visualization would require a refresh before the filters would take effect. This feature now performs as expected.

### Feature

[Custom mail settings that are configured for SMTP servers](https://docs.cloud.google.com/looker/docs/admin-panel-platform-smtp) now support OAuth 2.0 authentication.

### Fixed

An issue has been fixed where some columns in the Query Concurrency System Activity Explore were displaying null values. This feature now performs as expected.

### Feature

For [creating self-service Explores](https://docs.cloud.google.com/looker/docs/exploring-self-service) from Excel files that contain multiple worksheets, the **Data upload** dialog now lets you specify which Excel worksheet to upload. Previously, the self-service Explore was always based on the first worksheet in the Excel file. **Note:** This item was added on January 15, 2026.

### Fixed

An issue has been fixed where a join wouldn't be added to the query, even if one was required by a measure of type `count_distinct`, `sum_distinct`, or `avg_distinct`.

### Fixed

An issue has been fixed where Looker would prevent users from uploading data if they lacked the `explore` permission. This feature now performs as expected.

### Fixed

An issue has been fixed where testing a connection could fail to return an error message in cases where the user had insufficient permissions or if the connection no longer existed. This feature now performs as expected.

### Feature

The LookML dashboards folder is now paginated, showing 30 dashboards per page.

### Fixed

When you use the Field Picker to clear all fields, the chart type no longer changes to Table (Legacy).

### Fixed

An issue has been fixed where strings with accented characters were not being displayed properly in the Y-Axis of a visualization. This feature now performs as expected.

### Fixed

An issue has been fixed where the Get LookML Model Explore API endpoint could time out without returning results. This feature now performs as expected.

### Fixed

An issue has been fixed where manually resetting column widths from a dashboard grid tile header had no effect. This feature now performs as expected.

### Fixed

An issue has been fixed where long content in tooltips could not be scrolled. This feature now performs as expected.

### Fixed

A retry limit has been added for scheduled jobs. If a scheduled job fails five times in a row, then it's skipped until the next time the schedule is triggered.

### Breaking

HTML characters are now displayed in plaintext in table visualizations to match other visualization types. For example, `&quot;` is no longer rendered as `"`.

### Announcement

**Looker 26.0** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Monday, January 12, 2026**
* Expected Looker (original) final deployment and download available: **Monday, January 19, 2026**
* Expected Looker (Google Cloud core) deployment start: **Monday, January 12, 2026**
* Expected Looker (Google Cloud core) final deployment: **Friday, January 23, 2026**

### Fixed

An issue has been fixed where, after you uploaded data, Looker would not redirect you to the uploaded file. This feature now performs as expected.

### Feature

Looker now supports encrypted files for [key-pair authentication for Snowflake connections](https://docs.cloud.google.com/looker/docs/db-config-snowflake#key-pair).

### Fixed

The **Skip to Main Content** accessibility link for dashboards has been removed for embedded dashboards.

### Feature

When you [view folders on embedded content](https://docs.cloud.google.com/looker/docs/viewing-embedded-items#viewing_folders_on_embedded_looks_explores_and_dashboards), LookML dashboards are now visible. The LookML dashboards folder, however, will not be visible.

### Fixed

An issue has been fixed where a SQL Runner query against a model would fail if the user had not yet opened the model in Development Mode. This feature now performs as expected.

### Fixed

An issue has been fixed where merged queries could disappear if a user edited one of the settings in the Values tab for a field. This feature now performs as expected.

### Fixed

An issue has been identified and fixed in search where the latency in fetching search results spiked, causing search to be slow in returning results. A layer of caching has been added, causing search results to be more performant. **Note:** This item was added on January 13, 2026.

### Fixed

An issue has been fixed where the custom tooltip editor was unable to scroll to edit long tooltip templates. This feature now performs as expected.

### Fixed

An issue has been fixed where tooltip background colors were not being correctly rendered. This feature now performs as expected.

### Fixed

An issue has been fixed where certain fields in dialogs, such as the Format field in the Download dialog, were incorrectly labeled as read-only to screen readers. This feature now performs as expected.

### Fixed

An issue has been fixed where the dialog to select a folder would attempt to load a second page of results without being prompted by the user. This feature now performs as expected.

### Fixed

An issue has been fixed where `value_format` was not respected in table visualizations for numeric values larger than 16 digits. This feature now performs as expected.

### Fixed

An issue has been fixed where selecting the filter option "is before N hours ago" incorrectly displayed "is before N hours" in the filter.

### Fixed

An issue has been fixed where Looker extensions could not access webpack development servers. This feature now performs as expected.

### Fixed

An issue has been fixed where filters with commas were not including all filter conditions on Safari browsers. This feature now performs as expected.

### Fixed

An issue has been fixed where a table visualization could become unresponsive if a fixed column width was specified for multiple columns. This feature now performs as expected.

### Fixed

An issue has been fixed where downloading pivoted queries with table calculations while using an Exasol database could return an error. This feature now performs as expected.

### Fixed

An issue has been fixed where any Liquid usage in a derived table SQL resulted in full suggestions behavior. This feature now performs as expected.

### Fixed

An issue has been fixed where clicking **Status details** in the connection setup page without first selecting a dialect caused the page to crash. This feature now performs as expected.

### Fixed

An issue has been fixed where modifying conditional formatting rules other than the first one incorrectly affected the first rule. This fix has been backported to Looker versions 25.18.41 and 25.20.17.

### Fixed

An issue has been fixed where the **Show More** button wouldn't appear for large lists when a user was managing folder access. This feature now performs as expected.

### Fixed

An issue has been fixed where custom measures with invalid field references could cause queries to fail, even if those measures weren't selected in the query. This feature now performs as expected.

### Fixed

An issue has been fixed where the LookML Validator was not surfacing errors if an invalid field name was referenced in a `suggest_dimension` field. This feature now performs as expected.

### Fixed

An issue has been fixed where very long dashboard names were not properly truncated. This feature now performs as expected.

### Fixed

An issue has been fixed where an empty `sorts:` property in a LookML `explore` file definition could cause Looker to return a 500 error. This feature now performs as expected.

### Breaking

When you use [Elite System Activity](https://docs.cloud.google.com/looker/docs/elite-system-activity), the System Activity field `scheduled_plan.filters_string` is limited to a length of 1.9 MB. Any data beyond the 1.9 MB limit is truncated.

### Fixed

An issue has been fixed where tooltips incorrectly displayed the text `[object Object]`. This feature now performs as expected.

### Fixed

An issue has been fixed where the **Explore from SQL Runner query** feature could return an error if it found Liquid syntax in the query. The feature now exports the query as plaintext.

### Feature

The new LookML parameter [`autogenerate_primary_keys`](https://docs.cloud.google.com/looker/docs/reference/param-explore-autogenerate-primary-keys) parameter is now supported. When a view or Explore is defined with `autogenerate_primary_keys: yes`, Looker generates a temporary, distinct key for a view, allowing symmetric aggregates and one-to-many counts to be calculated correctly without any changes to your underlying database table. The primary key is generated at query runtime; it does not persist across queries. **Note:** This item was added on January 12, 2026.

### Feature

The JDBC driver for [Databricks](https://docs.cloud.google.com/looker/docs/db-config-databricks) connections has been updated to version 3.0.5.

### Fixed

An issue has been fixed where filtered custom measures could fail to load if they referenced a dimension that used the `alias` parameter in their filter. This feature now performs as expected.

### Fixed

An issue has been fixed where the **Show Totals** option in the Plot menu was not correctly hiding totals when a user downloaded results. This feature now performs as expected.

### Feature

The user interface for configuring group mappings for LDAP, SAML, and OpenID Connect has been updated for improved management. The new interface allows administrators to more easily add, edit, remove, and search for group mappings.

### Feature

Looker now supports conditional formatting rules for string types in single value and table visualizations.

### Feature

Looker now supports key-pair authentication in the [PDT overrides for Snowflake connections](https://docs.cloud.google.com/looker/docs/db-config-snowflake#pdt-overrides).

### Fixed

An issue has been fixed where downloaded reports with pivoted tables could contain extra whitespace. This feature now performs as expected.

### Fixed

An issue has been fixed where creating a custom dimension with a single letter name could cause the query to fail. This feature now performs as expected.

### Feature

The [**Tabbed Dashboards** Labs feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-labs#tabbed-dashboards) lets dashboard editors organize dashboard content across multiple tabs within a single dashboard. Adding tabs to dashboards lets you do the following:

* **Better organize content:** Group related visualizations and tiles into separate tabs.
* **Improve data storytelling:** Guide viewers through different aspects of your data in a structured way.
* **Enhance performance:** Load only the tiles on an active tab, potentially speeding up initial dashboard load times.
* **Reduce clutter:** Consolidate multiple related analyses into a single dashboard.

This feature will be available beginning January 26, for Looker (Original) instances, and will be disabled by default.

**Note:** This item was updated on January 20, 2026.

### Feature

Looker admins can now create dedicated [service accounts for API-only access](https://docs.cloud.google.com/looker/docs/admin-panel-users-users#service-account). Additionally, eligible standard user accounts that are being used for API access can be [migrated](https://docs.cloud.google.com/looker/docs/admin-panel-users-users#migrating) to the new service account type from the Users page in the Admin panel.

### Feature

The **Favoriting LookML Dashboards** Labs feature, which enables LookML dashboards to be [marked as favorites](https://docs.cloud.google.com/looker/docs/finding-content#navigating_to_content_in_folders) and displays them on the Looker Favorites tab, is now out of Labs and generally available.

### Feature

The [**Custom Tooltips** Labs feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-labs#custom-tooltips) lets you configure tooltips within the [Explore visualization editor](https://docs.cloud.google.com/looker/docs/creating-visualizations#quick_guide) using a combination of UI settings and an HTML editor that supports Liquid templating.

This feature will be available beginning January 26, for Looker (Original) instances, and will be enabled by default.

**Note:** This item was updated on January 20, 2026.

### Feature

The API endpoint `search_lookml_dashboards` is out of Labs and now generally available.

### Feature

The [**Dashboard Filter Enhancements** Labs feature](https://docs.cloud.google.com/looker/docs/admin-panel-general-labs#dashboard-filter-enhancements) includes the following improvements:

* Persistent filter suggestion drop-down: Filter suggestion drop-downs remain open for easier multi-selection for [tag list](https://docs.cloud.google.com/looker/docs/filters-user-defined-dashboards#tag-list) and [advanced filter](https://docs.cloud.google.com/looker/docs/filters-user-defined-dashboards#advanced_filters) type filters.
* Select or deselect all filter values: Lets users select or deselect all values in tag list and advanced filter type filters.
* Limit condition controls for advanced filters: Lets dashboard creators limit the condition options that are available to users for advanced filters.
* Enable [**Include custom filter values**](https://docs.cloud.google.com/looker/docs/presenting-content#adding_dashboards_to_boards_with_custom_filter_values_applied) by default for boards: Admins can choose to enable **Include custom filter values for boards** by default instance-wide.

This feature will be available beginning January 26, for Looker (Original) instances, and will be enabled by default.

**Note:** This item was updated on January 20, 2026.

### Feature

LookML dashboards can now be [marked as favorites](https://docs.cloud.google.com/looker/docs/finding-content#navigating_to_content_in_folders), allowing the LookML dashboards to appear on the Looker Favorites tab.

### Feature

Looker (Google Cloud core) instances that use Private Service Connect can now connect to Google APIs through [controlled native egress](https://docs.cloud.google.com/looker/docs/looker-core-networking-options#controlled-native-egress).

### Feature

The API endpoint `search_lookml_dashboards` is now generally available.

---
## 2025-12-23

### Feature

Historical data cannot be accessed with the API Usage System Activity Explore for Looker instances that are running Looker 25.16 or later. Looker instances that are running Looker 25.16 or later must use the [API Usage Hourly System Activity Explore](https://docs.cloud.google.com/looker/docs/usage-reports-with-system-activity-explores#api_usage_hourly).

---
## 2025-12-03

### Feature

For Looker instances that are running Looker 25.20 or later, admins can now [test the connection](https://docs.cloud.google.com/looker/docs/admin-panel-platform-actions) between their instance and the Looker Action Hub. This option is available only for the Looker Action Hub. It is not available for [custom action hubs](https://docs.cloud.google.com/looker/docs/action-hub#setting_up_a_local_action_hub_server).

### Feature

Now available in preview, the [**Self-service Explore**](https://docs.cloud.google.com/looker/docs/exploring-self-service) feature lets Looker users upload CSV, XLS, and XLSX files to Looker and then query and visualize the data in a Looker Explore without needing to configure a LookML model or set up Git version control. In addition, [content certification](https://docs.cloud.google.com/looker/docs/content-certification) is supported for self-service Explores.

---
## 2025-12-02

### Feature

Now available in preview, Looker can display a new [**Connected Sheets**](https://docs.cloud.google.com/looker/docs/connected-sheets-quicklink) option in the **Explore actions** menu. The **Connected Sheets** option opens Google Sheets and initiates a connection from Google Sheets to the Looker Explore. You can then build reports, pivot tables, or charts within the newly created Google Sheets using the fields available from the selected Looker Explore. The **Connected Sheets** quick link feature must be configured in the Google Cloud console and on your Looker instance. See the [Connected Sheets quick link](https://docs.cloud.google.com/looker/docs/connected-sheets-quicklink#admin-config) documentation page for details.

---
## 2025-12-01

### Feature

You can now use [Google-managed certificates](https://docs.cloud.google.com/looker/docs/looker-core-custom-domain-google-managed-certs) for Looker (Google Cloud core) instances that use Private Service Connect connections. This feature simplifies custom domain configuration by using a `*.private.looker.app` domain, eliminating the need to manage your own SSL certificates. Instances may need to [migrate](https://docs.cloud.google.com/looker/docs/looker-core-psc-migration) to the updated service attachment URI.

### Feature

You can now use [global access](https://docs.cloud.google.com/looker/docs/looker-core-psc-overview#using_global_access) with Looker (Google Cloud core) instances that use Private Service Connect connections. Instances may need to [migrate](https://docs.cloud.google.com/looker/docs/looker-core-psc-migration) to the updated service attachment URI.

### Feature

The Looker–Tableau BI Connector is now available on [Tableau Exchange](https://exchange.tableau.com/products/1097). This means that for [Tableau Desktop](https://docs.cloud.google.com/looker/docs/tableau-connector#desktop) and [Tableau Server](https://docs.cloud.google.com/looker/docs/tableau-admin#server), you no longer need to manually download and install the Tableau connector (TACO) file. **Note:** This item was added on December 12, 2025.

### Feature

The Looker–Tableau BI Connector is now supported for Tableau Cloud, so that you can use a Looker Explore as a data source in Tableau Cloud. See the [Looker–Tableau BI Connector](https://docs.cloud.google.com/looker/docs/tableau-connector#cloud) documentation page for more information.

To use the Looker–Tableau BI Connector with Tableau Cloud, your admin must configure your Looker instance and your Tableau Cloud instance as described on the [Administering Tableau to Looker connections](https://docs.cloud.google.com/looker/docs/tableau-admin#cloud) documentation page.

---
## 2025-11-26

### Deprecated

The DataRobot [action](https://docs.cloud.google.com/looker/docs/actions-overview) will be deprecated on February 1, 2026. After that date, this action won't be available in the Looker Action Hub.

---
## 2025-11-19

### Feature

Now available in preview, the [**Self-service Explore**](https://docs.cloud.google.com/looker/docs/exploring-self-service) feature lets Looker users upload CSV, XLS, and XLSX files to Looker and then query and visualize the data in a Looker Explore without needing to configure a LookML model or set up Git version control.

---
## 2025-11-17

### Feature

The [content certification](https://docs.cloud.google.com/looker/docs/content-certification) feature, when enabled, lets trusted users certify Looker dashboards and Looks to indicate that the content has gone through a manual review and is certified as reliable and trustworthy. This lets other users identify reliable content and confidently use that data for decision-making. **Note:** This item was updated on November 20, 2025.

---
## 2025-11-12

### Feature

[Conversational Analytics](https://docs.cloud.google.com/looker/docs/conversational-analytics-overview) is now generally available for Looker instances that are on Looker 25.18 or later. Use of Conversational Analytics in your Looker instance is now available without a Looker admin having to enable the **Trusted Testers** settings. Enablement of the **Gemini in Looker** setting is still required. Enablement of the **Trusted Tester Features** setting is still required when using the [Code Interpreter](https://docs.cloud.google.com/looker/docs/conversational-analytics-looker-code-interpreter) with Conversational Analytics in Looker.

For Looker (Google Cloud core) instances, this launch includes support for Conversational Analytics in instances that are within a VPC perimeter.

See the [Looker pricing](https://cloud.google.com/looker/pricing) page for pricing information.

(This release note was updated on November 13, 2025 to add pricing information.)

---
## 2025-11-11

### Feature

You can now schedule a daily, zero-downtime export for Looker (Google Cloud core) instances. For more information, see the [Create a scheduled export job for a Looker (Google Cloud core) instance](https://docs.cloud.google.com/looker/docs/looker-core-scheduled-export) documentation page. This feature is being rolled out and will appear in all instances within a few weeks.

---
## 2025-11-05

### Feature

Looker 25.20 contains the following accessibility improvements:

* The character count for the custom message field of a schedule is now accessible to screen readers.
* The text for errors on custom filters is now accessible to screen readers.
* The list of visualization types in the Visualization section of an Explore is now accessible to screen readers.
* The reload button and corresponding "last refreshed" timestamp on a dashboard are now accessible to screen readers.
* The timezone selector on an Explore is now accessible to screen readers.
* The sort indicators in an Explore are now accessible to screen readers.
* The text formatting options in the Series tab of an Explore are now accessible to screen readers.
* Contrast is improved for elements that are selected when you set up dashboard filters.
* Contrast is improved for fields that are selected when Looker suggests a field name in the table calculations editor.
* Contrast is improved for tabs that are selected on the Schedule Delivery dialog.
* Contrast is improved for radio buttons that are selected on dialogs such as the download dialog.
* Dashboard filter options are no longer incorrectly classified as dialogs.
* The drill links in a single value visualization are now classified as buttons and can be accessed using the keyboard.
* The destination of an alert is now a required field.

### Breaking

Looker now recognizes results from the `YEAR` function as a number and not a date in MySQL 8.4. This change replicates the behavior of MySQL 8.0 and earlier.

To undo this change for a MySQL connection, add the following parameter to the Additional JDBC parameters section: `yearIsDateType=true`

### Feature

The [Max Number of PDT Builder Connections](https://docs.cloud.google.com/looker/docs/connecting-to-your-db#max_number_of_pdt_builder_connections) limit has been increased from 10 to 100.

### Breaking

When you use [Elite System Activity](https://docs.cloud.google.com/looker/docs/elite-system-activity), the System Activity fields `sql_query.sql` and `sql_text.text` are limited to a length of 1.9 MB. Any data beyond the 1.9 MB limit will be truncated. (This release note was updated on November 10, 2025 to specify Elite System Activity.)

### Other

**Looker 25.20** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Thursday, November 6, 2025**
* Expected Looker (original) final deployment and download available: **Thursday, November 13, 2025**
* Expected Looker (Google Cloud core) deployment start: **Thursday, November 6, 2025**
* Expected Looker (Google Cloud core) final deployment: **Tuesday, November 18, 2025**

### Fixed

An issue has been fixed where SQL Runner could return a `NoMethodError` when trying to query a LookML model that doesn't exist in the user's development mode. This feature now performs as expected.

### Fixed

An issue has been fixed where a measure of `type: period_over_period` could be referenced in the `sql` parameter for a measure of `type: number`. Attempting to do so now correctly displays an error in the LookML validator. This feature now performs as expected.

### Fixed

An issue has been fixed where the **Clear field keep filter** button on an Explore could incorrectly become disabled when a user used the field search bar in the field picker. This feature now performs as expected.

### Feature

The Visual Drilling feature is now out of Labs and generally available on the Admin > General Settings page.

### Feature

A new Labs feature, Internal Dashboard Theming, lets users apply predefined themes to a Looker dashboard. These themes, which are distinct from the themes that are used for embedded dashboards, can be managed by users with the `manage_internal_themes` permission.

### Fixed

An issue has been fixed where disabling the Favoriting LookML Dashboards Labs feature prevented users from moving LookML dashboards in folders. This feature now performs as expected.

### Feature

The Visual Drilling feature is now generally available on the Admin > General Settings page.

---
## 2025-10-31

### Feature

Looker (Google Cloud core) instances that use Private Service Connect now offer a simplified method for configuring outbound connections to external domains or the Looker Marketplace. For more information, see the [Configure outbound connections](https://cloud.google.com/looker/docs/looker-core-create-psc#configure-outbound) documentation.

---
## 2025-10-23

### Feature

**Conversational Analytics in Looker**

The following features are available in [Preview](https://cloud.google.com/products#product-launch-stages) for use with [Conversational Analytics in Looker](https://docs.cloud.google.com/looker/docs/conversational-analytics-overview) instances that are running Looker 25.18 or later:

* [Event and event attribute information](https://docs.cloud.google.com/looker/docs/events) is now available in [System Activity Explores](https://docs.cloud.google.com/looker/docs/usage-reports-with-system-activity-explores#system_activity_explores).
* A [Conversational Analytics System Activity dashboard](https://docs.cloud.google.com/looker/docs/system-activity-dashboards#conversational_analytics) is now available to surface usage data for Conversational Analytics features in Looker, including the most popular data agents, the most popular Explores that are used in conversations, and the most active users.

### Feature

Looker now supports [cloning a public Git repository using an `https://` URL](https://docs.cloud.google.com/looker/docs/create-projects#cloning_a_public_git_repository_from_the_new_project_page). Looker does not support cloning Git repositories using `git://` URLs.

---
## 2025-10-21

### Feature

The new [Looker Status Dashboard](https://status.cloud.google.com/looker) provides real-time updates about service availability or disruptions for [Looker-hosted instances](https://cloud.google.com/looker/docs/choosing-hosting-option#looker-hosted-pros-cons). For more information, see the [Monitor Looker status](https://docs.cloud.google.com/looker/docs/status-dashboard-help) documentation page.

---
## 2025-10-10

### Feature

**Conversational Analytics in Looker**

The following features are available in [Preview](https://cloud.google.com/products#product-launch-stages) for use with [Conversational Analytics in Looker](https://docs.cloud.google.com/looker/docs/studio/conversational-analytics-looker) instances that are running Looker 25.18.9 or later:

* New model-specific Looker permissions are available to manage and use the [Conversational Analytics data agents](https://docs.cloud.google.com/looker/docs/studio/conversational-data-agents-looker#before-you-begin) that are created to chat with Looker Explores. You can grant these permissions to users as part of a [custom role](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#create-custom-roles), or use one of two new [default roles](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#default_roles), **Conversational Analytics Agent Manager** and **Conversational Analytics User**, to manage and use agents, respectively.
* You can now select up to five Looker Explores as data sources for a data agent in Looker.
* Users with the `admin_agents` permission can now [share data agents](https://docs.cloud.google.com/looker/docs/studio/conversational-data-agents-looker#share-data-agents) to let other users chat with your agent and its Explores. Starting in Looker 25.18.10, users with either the `save_agents` or the `admin_agents` permission can share data agents with other users.

(This release note was updated on October 10, 2025 to correct the Looker version for this release. This release note was updated on October 23, 2025 to correct the Looker version for data agent sharing permissions.)

---
## 2025-10-08

### Feature

**Conversational Analytics in Looker**

The following features are now available in [Preview](https://cloud.google.com/products#product-launch-stages) for use with [Conversational Analytics in Looker](https://cloud.google.com/looker/docs/studio/conversational-analytics-looker) instances that are running Looker 25.18 or later:

* New model-specific Looker permissions are available to manage and use the [Conversational Analytics data agents](https://cloud.google.com/looker/docs/studio/conversational-data-agents-looker#before-you-begin) that are created to chat with Looker Explores. You can grant these permissions to users as part of a [custom role](https://cloud.google.com/looker/docs/admin-panel-users-roles#create-custom-roles), or use one of two new [default roles](https://cloud.google.com/looker/docs/admin-panel-users-roles#default_roles), **Conversational Analytics Agent Manager** and **Conversational Analytics User**, to manage and use agents, respectively.
* You can now select up to five Looker Explores as data sources for a data agent in Looker.
* You can now [share data agents](https://cloud.google.com/looker/docs/studio/conversational-data-agents-looker#share-data-agents) to let other users chat with your agent and its Explores.

(This release note was updated on October 9, 2025 to correct the Looker version for this release.)

---
## 2025-10-06

### Announcement

**Looker 25.18** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Tuesday, October 7, 2025**
* Expected Looker (original) final deployment and download available: **Thursday, October 16, 2025**
* Expected Looker (Google Cloud core) deployment start: **Tuesday, October 7, 2025**
* Expected Looker (Google Cloud core) final deployment: **Monday, October 20, 2025**

### Feature

You can now set the Auto Resize Value setting on single value visualizations. This setting has no effect if the Smart Single Value Text Size setting is enabled on the Admin > General Settings page.

### Feature

The Athena JDBC driver version has been upgraded from 2.1.5 to 2.2.2. The Athena JDBC driver is used for connections to [Amazon Athena](https://docs.cloud.google.com/looker/docs/db-config-amazon-athena).

### Changed

Conversational Analytics users with the `save_agents` permission can now [share data agents](https://docs.cloud.google.com/looker/docs/studio/conversational-data-agents-looker), which lets other users chat with the data agent and its Explores. (This release note was added on October 9, 2025.)

### Fixed

Looker 25.18 contains the following accessibility improvements:

* You can navigate drill menus by using a keyboard.
* When you select a button toggle with a keyboard, the focus ring uses more contrasting colors.
* You can switch button toggles on or off by using the Enter key.
* When you use a keyboard to select a Look, dashboard, or folder that's inside a folder, a focus ring will appear around the selected item.
* You can now use a keyboard to edit boards.
* You can now use the keyboard to access LookML field definitions in the field picker.
* The Alerts dialog is now compatible with screen readers.
* The Series tab of the visualization editor is now compatible with screen readers.
* Tile notes are now added to ARIA descriptions.
* Actions for pivot columns are now accessible with a keyboard.
* The color contrast has been improved on large text boxes such as the custom filter editor.
* The options in the visualization settings panel now have names that can be read by screen readers.
* The state of expanded dialogs on the Explore page, such as the field picker and visualization settings panel, can now be read by screen readers.

### Fixed

An issue has been fixed where, when dashboard filters were updated, column widths could resize on table visualizations that included pivoted values. This feature now performs as expected.

### Fixed

An issue has been fixed where non-string values that were entered in the expression element of the `dynamic_fields` section of a LookML dashboard could cause the LookML validator to crash. This feature now performs as expected.

### Fixed

An issue has been fixed where subtotal values could display incorrect values after a filter was added or updated. This feature now performs as expected.

### Fixed

An issue has been fixed where, when dashboard filters were updated, table visualizations could get incorrectly cropped to exclude the Total row and scroll bar. This feature now performs as expected.

### Fixed

An issue has been fixed where the Collapse Subtotal toggle wasn't collapsing subtotals on table visualizations. This feature now performs as expected.

### Fixed

An issue has been fixed where the maximum column limit warning could obscure the contents of a visualization. This feature now performs as expected.

### Fixed

An issue has been fixed where users couldn't sort tables that included pivoted values. This feature now performs as expected.

### Fixed

LookML dashboards that aren't deployed to production can no longer be moved into folders other than the LookML Dashboards folder.

### Fixed

LookML project parse errors now include the LookML file path as well as the line number of the error.

### Fixed

An issue has been fixed where Databricks connections that used OAuth could not be saved if the password field was blank. You can now use OAuth without entering a password on the connections page.

### Fixed

An issue has been fixed where users were sometimes unable to add line breaks to table calculations. This feature now performs as expected.

### Fixed

An issue has been fixed where certain countries would not be displayed when a custom TopoJSON file was used. The following country names are now supported:

* Czechia for Czech Republic
* Eswatini for Swaziland
* Brunei Darussalam for Brunei
* North Macedonia for Macedonia
* Timor-Leste for East Timor

### Feature

The Prerender iframes for custom visualizations feature is now generally available on the Admin > Content Guardrails page.

### Feature

The Smart single value text size feature is now generally available on the Admin > General Settings page.

### Feature

The API endpoint `search_lookml_dashboards` is now generally available. This endpoint is similar to the `search_dashboards` endpoint except that it searches LookML dashboards instead of user-defined dashboards.

### Feature

The Data History Playback feature is now generally available on the Admin > Settings page.

### Feature

The Reduce Filter Queries feature is now generally available on the Admin > Settings page.

### Breaking

Looker admins can no longer create or edit individual users' API keys. Instead, from the Admin > Users page, admins can enable users to manage their own API keys. Once a user has API key management enabled, they can create, view, edit, and delete their API keys from their Looker account page. **Note:** This item was changed on October 9, 2025 to specify that it supports Looker (Google Cloud core) only, and it was changed again on October 22, 2025 to indicate that it's a breaking change.

### Feature

The Prerender iframes for custom visualizations feature is now out of Labs and generally available on the Admin > Content Guardrails page.

### Feature

The Smart single value text size feature is now out of Labs and generally available on the Admin > General Settings page.

### Feature

The API endpoint `search_lookml_dashboards` is now out of Labs and generally available. This endpoint is similar to the `search_dashboards` endpoint except that it searches LookML dashboards instead of user-defined dashboards.

### Feature

The Data History Playback Labs feature is is now out of Labs and generally available on the Admin > Settings page.

### Feature

The Reduce Filter Queries Labs feature is now is now out of Labs and generally available on the Admin > Settings page.

---
## 2025-10-02

### Feature

The `sql_preamble` parameter now [supports Liquid statements](https://docs.cloud.google.com/looker/docs/reference/param-explore-sql-preamble#using_liquid_in_sql_preamble). This update is supported on Looker 25.12 and later versions.

---
## 2025-09-30

### Feature

The following features are coming soon for use with Conversational Analytics:

* New model-specific Looker permissions are available to [manage](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#gemini_ca_agent_manager) and [use](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#gemini_ca_agent_user) the [Conversational Analytics data agents](https://docs.cloud.google.com/looker/docs/studio/conversational-data-agents-looker) that are created to chat with Looker Explores. You can grant these to users as part of a custom role, or use one of two new default roles, [Conversational Analytics Agent Manager](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#conversational_analytics_agent_manager) and [Conversational Analytics User](https://docs.cloud.google.com/looker/docs/admin-panel-users-roles#conversational_analytics_user), to manage and use agents, respectively.
* You can now select up to five Looker Explores as data sources for a data agent.
* You can now [share data agents](https://docs.cloud.google.com/looker/docs/studio/conversational-data-agents-looker#share-data-agents) to let other users chat with your agent and its Explores.

**Note:** This release note was published prematurely. It was amended on October 8, 2025 to reflect that these features are coming soon and amended on October 14, 2025 to indicate that the features [have been launched](https://docs.cloud.google.com/looker/docs/release-notes#October_10_2025).

---
## 2025-09-23

### Feature

You can now [connect to your Looker instance with the Gemini CLI](https://cloud.google.com/looker/docs/connect-ide-to-looker-using-mcp-toolbox) using a dedicated [Gemini extension](https://github.com/gemini-cli-extensions/looker). The Gemini extension can run queries, create Looks and dashboards, and retrieve elements of your LookML models.

---
## 2025-09-10

### Announcement

**Looker 25.16** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Monday, September 15, 2025**
* Expected Looker (original) final deployment and download available: **Thursday, September 25, 2025**
* Expected Looker (Google Cloud core) deployment start: **Monday, September 15, 2025**
* Expected Looker (Google Cloud core) final deployment: **Monday, September 29, 2025**

### Breaking

Looker no longer supports connections to Firebolt.

### Feature

Suggest queries now respect the concurrency limit in the connection configuration.

### Feature

The Spanner JDBC Driver has been updated to version 2.32.1. This driver is used for connections to [Google Spanner](https://cloud.google.com/looker/docs/db-config-cloud-spanner).

### Feature

The [Looker-Excel Connector](https://cloud.google.com/looker/docs/excel-connector) is now generally available. When your Looker admin enables the Looker-Excel Connector on the BI Connections admin page, Looker Explores display the Open in Excel option in the Explore gear menu. This option downloads the Explore results to a Windows PC in a format that Microsoft Excel recognizes.

### Feature

The [Looker–Power BI Connector](https://cloud.google.com/looker/docs/powerbi-connector) is now supported for [customer-hosted Looker instances](https://cloud.google.com/looker/docs/customer-hosted-installation-steps) and for Looker (Google Cloud core) instances that use [private connections](https://cloud.google.com/looker/docs/looker-core-networking-options#private_ip_connections). **Note:** This item was added on September 19, 2025.

### Feature

The [Looker–Tableau BI Connector](https://cloud.google.com/looker/docs/tableau-connector) is now supported for [customer-hosted Looker instances](https://cloud.google.com/looker/docs/customer-hosted-installation-steps) and for Looker (Google Cloud core) instances that use [private connections](https://cloud.google.com/looker/docs/looker-core-networking-options#private_ip_connections). **Note:** This item was added on September 19, 2025.

### Fixed

Looker 25.16 contains the following accessibility improvements:

* Improved keyboard navigation for embed folders.
* Added ARIA labels to filter drop-down menu items.
* Added ARIA labels to schedule options.
* Added focus rings to navigation links.
* Improved VoiceOver support for filter navigation.
* Added the ability for users to close modals by using the Esc key. Users will be prevented from closing modals this way if there are unsaved changes in the modal.

### Fixed

When you upload a p12 file to a database connection, Looker now checks that it is a valid file before completing the upload.

### Fixed

An issue has been fixed where adding multiple filters to the same field could cause filter conditions to overwrite each other. This feature now performs as expected.

### Fixed

An issue has been fixed where changing the size of a visualization could cause the visualization to flicker. This feature now performs as expected.

### Fixed

An issue has been fixed where users could enter color codes that were longer than six characters when they were updating custom color collections. This feature now performs as expected.

### Fixed

An issue has been fixed where Explore drill links would not open correctly if cookieless embed was enabled. This feature now performs as expected.

### Fixed

An issue has been fixed where generating a view inside a folder could fail if the folder's name contained special characters. This feature now performs as expected.

### Fixed

An issue has been fixed where generating an embed URL from a LookML dashboard could fail with the following error: `'models' param cannot be converted to an array of String`. This feature now performs as expected.

### Fixed

An issue has been fixed where loading JavaScript files for custom visualizations could take more than one second. This feature now performs as expected.

### Fixed

An issue has been fixed where non-admin users were unable to select a project when they added a connection. This feature now performs as expected.

### Fixed

An issue has been fixed where scheduled deliveries could fail with the following error message: `Async delivery failed due to errors Internal server error. [Google Cloud Storage] undefined`. This feature now performs as expected.

### Fixed

An issue has been fixed where subtotal rows could fail to appear in downloaded result sets. This feature now performs as expected.

### Fixed

An issue has been fixed where the OAuth client secret could not be updated in the Connections page. This feature now performs as expected.

### Fixed

An issue has been fixed where total references and row total references in table calculations could return the following error if there was no data: `Field either does not exist in the current query or is a measure.` This feature now performs as expected.

### Fixed

An issue has been fixed where updating a Spanner connection could fail to save changes. This feature now performs as expected.

### Fixed

An issue has been fixed where users with only the `embed_browse_spaces` permission could be incorrectly classified as Standard users instead of Viewer users. This feature now performs as expected.

### Fixed

An issue has been fixed where using the `matches_filter` function in custom filters could return an error. This feature now performs as expected.

### Fixed

An issue has been fixed where visualizations could render twice when they were first loaded on an Explore or a dashboard. This feature now performs as expected.

### Fixed

The Athena JDBC driver version has been downgraded from 2.2.1 to 2.1.5 to fix an issue with result set streaming. This feature now performs as expected. The Athena JDBC driver is used for connections to [Amazon Athena](https://cloud.google.com/looker/docs/db-config-amazon-athena).

### Fixed

Dashboards that are not configured to run on load no longer show past query results when you revisit the dashboard in the same browser session. You must click the Load button to run the queries again.

### Fixed

An issue has been fixed where the Collapse subtotal toggle on table visualizations was unresponsive. This feature now performs as expected.

### Fixed

An issue has been fixed where updating a customer-hosted instance could fail with the following error message: `Data import is in progress and some features will not be available`. This feature now performs as expected.

### Fixed

An issue has been fixed where SQL Runner could fail to return new results after running a second query. This feature now performs as expected.

### Feature

A new Labs feature, Favoriting LookML Dashboards, enables LookML dashboards to be [marked as favorites](https://cloud.google.com/looker/docs/finding-content#navigating_to_content_in_folders) causing the LookML dashboards to appear on the Looker Favorites tab.

### Feature

The Full Screen Visualizations Labs feature is now generally available. You can turn it on and off on the Admin - General page.

### Fixed

An issue has been fixed where updating the Host URL in the Admin - Settings page could fail to be saved. This feature now performs as expected.

### Fixed

An issue has been fixed where visualization templates could be edited by API users without the need for the `explore` permission.

### Feature

Looker (Google Cloud core) 90-day trial instances are now available.

### Feature

The Full Screen Visualizations feature is now generally available. You can turn it on and off on the Admin - General page.

---
## 2025-08-13

### Announcement

**Looker 25.14** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Monday, August 18, 2025**
* Expected Looker (original) final deployment and download available: **Thursday, August 28, 2025**
* Expected Looker (Google Cloud core) deployment start: **Monday, August 18, 2025**
* Expected Looker (Google Cloud core) final deployment: **Monday, September 1, 2025**

### Feature

For projects that are enabled for the [New LookML Runtime](https://cloud.google.com/looker/docs/reference/param-manifest-new-lookml-runtime), the [`synonyms` parameter](https://cloud.google.com/looker/docs/reference/param-field) is now supported. The `synonyms` parameter lets LookML developers provide additional context about their data that will help [Conversational Analytics](https://cloud.google.com/looker/docs/studio/conversational-analytics) and other features to answer questions more accurately.

### Feature

The [API Usage Hourly System Activity Explore](https://cloud.google.com/looker/docs/usage-reports-with-system-activity-explores#api_usage_hourly) is now available. This Explore provides a detailed, hourly summary of the volume and performance of API calls that are made to your Looker instance.

### Feature

Denodo 9 databases are now supported.

### Feature

The Maria JDBC Driver has been updated to version 3.5.3. This driver is used for connections to [MySQL, MySQL 8.0.12+, MariaDB, SingleStore, SingleStore 7+](https://cloud.google.com/looker/docs/db-config-mysql-mariadb-singlestore), [Amazon Aurora MySQL](https://cloud.google.com/looker/docs/db-config-amazon-aurora-mysql), [Google Cloud SQL](https://cloud.google.com/looker/docs/db-config-google-cloud-sql), and HyperSQL. **NOTE:** This item was updated on September 10, 2025.

### Feature

The Athena driver has been updated to version 2.2.1. This driver is used for connections to [Amazon Athena](https://cloud.google.com/looker/docs/db-config-amazon-athena). **Note**: This change was made in Looker 25.10. This item was updated on August 18, 2025. **NOTE:** This item was updated on September 10, 2025.

### Feature

The Databricks JDBC driver has been upgraded to version 2.7.3. This driver is used for connections to [Databricks](https://cloud.google.com/looker/docs/db-config-databricks).
**Note**: This change was made in Looker 25.10. This item was updated on August 18, 2025 and September 10, 2025.

### Feature

A new JavaScript event, [`dashboard:tile:merge`](https://cloud.google.com/looker/docs/embedded-javascript-events#dashboardtilemerge), has been added.

### Feature

Looker now displays a notice to instance admins if the instance license has been revoked. Admins will have 14 days to correct any problems before the instance will be shut down.

### Feature

The following [Looker events](https://cloud.google.com/looker/docs/events) are now visible in the [System Activity Events Explore](https://cloud.google.com/looker/docs/usage-reports-with-system-activity-explores#event):

* `create_project`
* `delete_project`
* `update_project`
* `create_git_deploy_key`
* `delete_repository_credential`
* `update_repository_credential`

### Feature

A new Customer Engineer Advanced Editor [default role](https://cloud.google.com/looker/docs/admin-panel-users-roles#customer_engineer_advanced_editor) has been added and can be used to [grant support access](https://cloud.google.com/looker/docs/admin-panel-general-support-access) to Google Cloud customer engineers.

### Feature

The [Query Concurrency System Activity Explore](https://cloud.google.com/looker/docs/usage-reports-with-system-activity-explores#query_concurrency) is now available. This Explore can help you identify periods of high load and investigate performance bottlenecks that are related to database connection limits. **Note:** This feature was included in the Looker 25.12 release notes but its launch was delayed.

### Feature

New visualizations have been added to the [Database Performance dashboard](https://cloud.google.com/looker/docs/system-activity-dashboards#database_performance) and the [Instance Performance dashboard](https://cloud.google.com/looker/docs/system-activity-dashboards#instance_performance) in System Activity.

### Feature

The following updates have been made for [Period-over-period (PoP) measures](https://cloud.google.com/looker/docs/period-over-period):

* The PoP measure feature is out of Preview and is now generally available. **Note:** This item was added on August 21, 2025.
* PoP measures are now supported for MySQL 8.0.12+ connections to Looker. **Note:** This item was added on August 18, 2025.
* You can now specify the following types of measures in the PoP measure's [`based_on`](https://cloud.google.com/looker/docs/period-over-period#based_on) parameter: [`list`](https://cloud.google.com/looker/docs/reference/param-measure-types#list), [`median`](https://cloud.google.com/looker/docs/reference/param-measure-types#median), [`median_distinct`](https://cloud.google.com/looker/docs/reference/param-measure-types#median_distinct), [`number`](https://cloud.google.com/looker/docs/reference/param-measure-types#number), [`percentile`](https://cloud.google.com/looker/docs/reference/param-measure-types#percentile), [`percentile_distinct`](https://cloud.google.com/looker/docs/reference/param-measure-types#percentile_distinct). **Note:** This item was added on August 21, 2025.
* For queries with PoP measures and time-based filters, in order to calculate data for the PoP measure Looker now automatically retrieves an extra time period of the coarsest time granularity in the query. (Previously, the user was required to adjust the granularity of time-based filters in order to account for the PoP measure calculations.) **Note:** This item was added on August 21, 2025.
* For queries with PoP measures, if no time-based dimensions are included in the query from the Explore's field picker, Looker can now infer the time period from time-based dimensions in the Explore's filters. (Previously, for queries with PoP measures, the user was required to specify a time-based dimension from the Explore's field picker.) See [Requirements for Explore queries with PoP measures](https://cloud.google.com/looker/docs/period-over-period#explore-requirements) for more information. **Note:** This item was added on August 21, 2025.
* PoP measures are now supported with [Connected Sheets](https://cloud.google.com/looker/docs/connected-sheets). **Note:** This item was added on August 21, 2025.

### Fixed

Looker 25.14 contains the following accessibility improvements:

* ARIA labels have been added to iframes that contain custom visualizations.
* ARIA labels have been added to legends on visualizations.
* ARIA labels have been added to modals.
* ARIA labels have been added to the Looker page header and logo.
* ARIA labels have been added to untitled dashboard tiles.
* Keyboard focus has been improved on modals.
* Text contrast has been increased on banners.
* Dashboard filters stay in focus while users are typing.
* Users can use the Explore from here link in a drill menu by using the keyboard.
* Users can interact with Single Value visualizations by using the keyboard.
* PDF rendering progress messages have been updated to better integrate with screen readers.

### Fixed

The LookML validation spinner now correctly stops if there is an error with the server's validation process.

### Fixed

An issue has been fixed where a route that wasn't intended for embedding was allowed to be embedded. This feature now performs as expected.

### Fixed

An issue has been fixed where "Create view from table" would fail if it was initiated from a LookML subfolder. This feature now performs as expected.

### Fixed

An issue has been fixed where color palettes with Japanese labels could not be added or removed. This feature now performs as expected.

### Fixed

An issue has been fixed where getting LookML for dashboards wouldn't preserve all query filters even if they overlapped with dashboard-level filters. This feature now performs as expected.

### Fixed

An issue has been fixed where `include` statements for empty folders that used single-slash syntax returned an unrecognized project reference error. This feature now performs as expected.

### Fixed

An issue has been fixed where multiple tooltips could be displayed at once. This feature now performs as expected.

### Fixed

An issue has been fixed where project names weren't fully sanitized. This feature now performs as expected.

### Fixed

An issue has been fixed where projects that have not been deployed to production wouldn't appear in a user's list of available projects. This feature now performs as expected.

### Fixed

An issue has been fixed where removing fields from embedded dashboard tiles could become impossible. This feature now performs as expected.

### Fixed

An issue has been fixed where resetting a project's git connection and attempting to use a bare repo would fail. This feature now performs as expected.

### Fixed

An issue has been fixed where sorting a pivoted column in the drill modal could sort all pivoted columns instead of just the selected one. This feature now performs as expected.

### Fixed

An issue has been fixed where special characters such as slashes, ampersands, and question marks were allowed in BigQuery and Spanner connection names. This feature now performs as expected.

### Fixed

An issue has been fixed where the HTTP error codes for moving and copying dashboards and Looks could return 422 when they should return 404. This feature now performs as expected.

### Fixed

An issue has been fixed where the last accessed time for Looks that were saved to a dashboard as Looks wasn't updated when the dashboard was accessed. This feature now performs as expected.

### Fixed

An issue has been fixed where the MoreVert button would not be disabled when no options were available in the menu. This feature now performs as expected.

### Fixed

An issue has been fixed where the new dashboard name wasn't preserved when a LookML dashboard was copied to a folder. This feature now performs as expected.

### Fixed

An issue has been fixed where unfavoriting a dashboard or Look on a board would not persist. This feature now performs as expected.

### Feature

**Note:** This item was removed on August 27, 2025.

---
## 2025-07-25

### Announcement

The [Code Interpreter in Conversational Analytics](https://cloud.google.com/looker/docs/studio/conversational-analytics-code-interpreter) is available in [Preview](https://cloud.google.com/products#product-launch-stages) for Looker (original) and Looker (Google Cloud core) instances. The Code Interpreter translates your natural language questions into Python code and executes that code to provide advanced analysis and visualizations. The Code Interpreter is disabled by default.

* Looker (original) instances must be on Looker 25.8 or later. Looker admins can manage enablement for the Code Interpreter on the [**Gemini in Looker** admin page](https://cloud.google.com/looker/docs/admin-panel-platform-gil#enable-and-disable-gil-original) of the Looker (original) instance.
* Looker (Google Cloud core) instances must be on Looker 25.10 or later. Looker admins can manage enablement for the Code Interpreter on the [**Gemini in Looker** admin page](https://cloud.google.com/looker/docs/looker-core-admin-gemini#enable-ci-core) of the Looker (Google Cloud core) instance.

---
## 2025-07-24

### Announcement

**Looker 25.12** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Monday, July 28, 2025**
* Expected Looker (original) final deployment and download available: **Thursday, August 7, 2025**
* Expected Looker (Google Cloud core) deployment start: **Monday, July 28, 2025**
* Expected Looker (Google Cloud core) final deployment: **Wednesday, July 30, 2025**

### Breaking

Because of security concerns, text tiles no longer support the `form` and `input` Markdown elements.

### Feature

The Oracle JDBC driver has been updated to version 19.25.

### Feature

For faster response time for queries in BigQuery, Looker will execute BigQuery queries by using [`jobCreationMode=JOB_CREATION_OPTIONAL`](https://cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query#jobcreationmode). If BigQuery can return immediate results, it will run the query without creating a job, so the record in the Looker query history will have a BigQuery query ID instead of a BigQuery job ID. See the [Understanding query performance metrics](https://cloud.google.com/looker/docs/query-performance-metrics#bigquery_bi_engine_metrics) documentation page for more information about the BigQuery BI Engine metrics.

### Feature

The [Query Concurrency System Activity Explore](https://cloud.google.com/looker/docs/usage-reports-with-system-activity-explores#query_concurrency) is now available. This Explore can help you identify periods of high load and investigate performance bottlenecks that are related to database connection limits. **Note:** This feature launch was delayed and is now available in Looker 25.14. This item was updated on August 13, 2025.

### Fixed

An issue has been fixed where certain API calls would fail to time out and would instead run indefinitely. **Note:** This item was added August 18, 2025.

### Fixed

Looker 25.12 contains the following accessibility improvements:

* Improved contrast for exit buttons on dialogs
* Improved contrast for checkbox borders

### Fixed

An issue has been fixed where pull requests could display a different user than the pull request's owner. This feature now performs as expected.

### Fixed

An issue has been fixed where the System Activity Query Metrics Explore was not reliably populating with data. This feature now performs as expected.

### Fixed

An issue has been fixed where API users could view a list of users on a Looker instance, even if they didn't have the `see_users` permission. This feature now performs as expected.

### Fixed

An issue has been fixed where the response headers from some API calls were not set by Looker. This feature now performs as expected.

### Fixed

An issue has been fixed where exploring from a dashboard tile while editing a dashboard could result in a permissions error, even if the user had permission to view the Explore. This feature now performs as expected.

### Fixed

An issue has been fixed where the row limit in an Explore could display a blank field when the row limit was set to 5,000. This feature now performs as expected.

### Fixed

An issue has been fixed where some users were unable to create or edit BigQuery OAuth connections. This feature now performs as expected.

### Fixed

An issue has been fixed where SQL Runner would display a blank page if a user changed the visualization type after pivoting on a dimension. This feature now performs as expected.

### Fixed

An issue has been fixed where some queries to the internal database were unoptimized, affecting instance performance. This feature now performs as expected.

### Fixed

An issue has been fixed where a visualization template could fail to be displayed in the list of templates if the name contained certain unicode characters. This feature now performs as expected.

### Fixed

An issue has been fixed where invalid query killing statements could cause unnecessarily verbose log outputs. This feature now performs as expected.

### Fixed

An issue has been fixed where API users without the `explore` permission could access visualization templates. This feature now performs as expected.

### Fixed

An issue has been fixed where Looker could return a 500 error while retrieving dashboard details if the details contained non-UTF-8 characters. This feature now performs as expected.

### Fixed

An issue has been fixed where forecasting didn't work properly on fields that were based on JSON data. This feature now performs as expected.

### Fixed

An issue has been fixed where Looker didn't properly sanitize slash characters in git references that were used for remote dependencies. This feature now performs as expected.

### Fixed

An issue has been fixed where fields could be sorted differently when a visualization was downloaded or scheduled as a PNG. This feature now performs as expected.

### Fixed

An issue has been fixed where the `all_connections` API call could ignore the `fields` parameter. This feature now performs as expected.

### Fixed

An issue has been fixed where a map visualization would display drill links for fields that were hidden from the visualization. This feature now performs as expected.

### Fixed

An issue has been fixed where some System Activity tables were missing the `element_id` field. This feature now performs as expected.

### Fixed

An issue has been fixed where subtotals could be incorrectly formatted in PDF downloads when an HTML parameter was defined on the field and the "Expand tables to show all rows" option was enabled. This feature now performs as expected.

### Fixed

The Looker IDE now checks for subparameters in local and remote dependencies and displays a more informative error if the subparameters are missing. Local dependencies must be defined with a project subparameter, while remote dependencies require both a `url` subparameter and a `ref` subparameter.

### Fixed

An issue has been fixed where editing a merged query in an embedded session would open in a new tab. This feature now performs as expected.

### Fixed

An issue has been fixed where Looker could generate duplicate SQL table references if a PDT referenced a table directly as well as through a join. This feature now performs as expected.

### Fixed

An issue has been fixed where some PDT regeneration events were not tracked in System Activity. This feature now performs as expected.

### Fixed

When an Explore is saved as a new dashboard, Looker will create advanced filter type dashboard filters, rather than drop-down type dashboard filters, for number type parameters.

### Fixed

An issue has been fixed where SAML authentication could fail for a Looker (Google Cloud core) instance. This feature now performs as expected.

### Fixed

An issue has been fixed where the Looker Marketplace toggle was not being displayed in Looker core instances for users who were granted Admin permissions with an IAM role. This feature now performs as expected.

### Fixed

An issue has been fixed where installing multiple drivers for the same database type on a customer-hosted instance could cause Looker to display an error. This feature now performs as expected.

---
## 2025-06-30

### Feature

The Fast Dev Mode Transition feature is out of Labs and is now generally available. The Fast Dev Mode Transition feature improves the performance of [Development Mode](https://cloud.google.com/looker/docs/dev-mode-prod-mode#development_mode) on your instance by loading LookML projects in read-only mode until a developer clicks the [Create Developer Copy](https://cloud.google.com/looker/docs/git-command-reference#create-developer-copy) button for the project. **Note:** This item was added on July 8, 2025.

### Feature

The Fast Dev Mode Transition feature is now available for Looker (Google Cloud core). The Fast Dev Mode Transition feature improves the performance of [Development Mode](https://cloud.google.com/looker/docs/dev-mode-prod-mode#development_mode) on your instance by loading LookML projects in read-only mode until a developer clicks the [Create Developer Copy](https://cloud.google.com/looker/docs/git-command-reference#create-developer-copy) button for the project. **Note:** This item was added on July 8, 2025.

---
## 2025-06-24

### Feature

The following feature is generally available for Looker reports:

* The Looker connector can now connect to a [private IP (private services access) only](https://cloud.google.com/looker/docs/looker-core-networking-options#private_ip_connections) Looker (Google Cloud core) instance or to a [private IP (Private Service Connect)](https://cloud.google.com/looker/docs/looker-core-networking-options#psc) Looker (Google Cloud core) instance [using the Looker instance ID](https://cloud.google.com/looker/docs/looker-core-connect-to-private-ip-lsp-sil).

---
## 2025-06-11

### Announcement

**Looker 25.10** is expected to include the following changes, features, and fixes:

* Expected Looker (original) deployment start: **Tuesday, June 17, 2025**
* Expected Looker (original) final deployment and download available: **Thursday, June 26, 2025**
* Expected Looker (Google Cloud core) deployment start: **Monday, June 16, 2025**
* Expected Looker (Google Cloud core) final deployment: **Monday, June 30, 2025**

### Breaking

The [Embed SDK](https://cloud.google.com/looker/docs/embed-sdk-intro) has been upgraded to release 2.0.0. While the 2.0.0 API is backwards-compatible with Embed SDK 1.8.x, the underlying implementation has changed for some functionality. SDK 1.8.x exported a number of classes. SDK 2.0.0 replaces these classes with interfaces that are marked as deprecated (alternative interfaces are identified). We recommend that applications use the interfaces that have an 'I' prefix (the interfaces that have prefixes are identical to the interfaces that don't have them). Applications that are upgraded to SDK 2.0.0 should continue to work and behave as they did previously. To take advantage of the API improvements, some refactoring will be required. The following major changes are included in Embed SDK 2.0.0:

* Navigating between dashboards, Explores, and Looks no longer requires that an iframe be recreated. Instead, the `loadDashboard`, `loadLook`, `loadExplore`, and `loadUrl` methods can be used to navigate within the Looker iframe.
* `connect` now returns a unified connection rather than a connection that is related only to a dashboard, a Look, or an Explore. The unified connection allows embedding applications to detect a user navigating inside the iframe.
* Support for additional Looker embedded content has been added for Looker reports and query visualizations.

**Note:** This item was added on June 13, 2025.

### Feature

For period-over-period (PoP) measures, a new subparameter, [`value_to_date`](https://cloud.google.com/looker/docs/period-over-period#value_to_date), is available. When a PoP measure is defined with `value_to_date:yes`, Looker will calculate the amount of time in the current timeframe at the time that the query is run and apply that amount of time when it calculates the values for previous periods.

### Feature

The Firebolt JDBC driver has been updated to version 3.5.0.

### Feature

The Hive JDBC driver has been updated to version 4.0.1.

### Feature

The MS SQL JDBC driver has been updated to version 12.10.0.

### Feature

The Teradata JDBC driver has been updated to version 20.00.00.45.

### Feature

The Vertica JDBC driver has been updated to version 24.2.0-1.

### Feature

The new Content Guardrails admin panel lets Looker admins limit both the ability for users to add or execute merged results queries on dashboards and the use of the dashboard auto-refresh option. Limiting merged results queries and dashboard auto-refreshes can reduce the number of queries that are sent to the database and improve dashboard performance. **Note:** This item was added on June 12, 2025.

### Feature

The Looker [Continuous Integration (CI)](https://cloud.google.com/looker/docs/continuous-integration) features let you run tests on your LookML project to deliver more reliable, efficient, and user-friendly data experiences. You can use the CI validators to catch issues with SQL, data test, content, and LookML before they hit production to verify your LookML and prevent query errors for your users. You can also configure the CI validators to run automatically when a pull request is submitted to your LookML repository. **Note:** This item was added on June 23, 2025.

### Fixed

This release contains the following accessibility improvements:

* Increased contrast ratio for graphic elements, including icon bullets
* Improved contrast for download links and unemphasized text to comply with Web Content Accessibility Guidelines (WCAG) Level AA

### Fixed

The Tile Actions kebab menu now includes the name of the dashboard tile in its `aria-label` value.

### Fixed

An issue has been fixed where SDK API calls could return a 500 error if optional headers were not specified. The API calls now work as expected even if optional headers are not included.

### Fixed

An issue has been fixed where the PDT Override Service Account field was not available for connections that use OAuth credentials. This feature now performs as expected.

### Fixed

An issue has been fixed where the Manage Access dialog on a folder could load slowly if the Looker instance has a large number of groups. This feature now performs as expected.

### Fixed

An issue has been fixed where, previously, testing a new OAuth connection before saving would run connection tests on an empty connection. OAuth settings must now be saved before running connection tests. This feature now performs as expected.

### Fixed

The OAuth Tenant ID field will no longer appear in connections for which it is not relevant. The only connection type that supports this field is Trino.

### Fixed

An issue has been fixed where the API calls to run git connection tests would fail unless the user was in dev mode. These calls now work as expected whether the user is in production or development mode.

### Fixed

An issue has been fixed where drill downs wouldn't be displayed for a field if the first field value had null values. This feature now performs as expected.

### Fixed

An issue has been fixed where assigning the user attribute
`looker_internal_email_domain_allowlist` on the SAML config page would return a 500 error. This user attribute is not designed to be assigned at the user level, so the option to assign it has been removed from the SAML config page.

### Fixed

An issue has been fixed where restarting the Looker instance during a folder sync could cause the instance to fail to start.

### Fixed

An issue has been fixed where selecting fields from the Session view in the System Activity User Explore could cause fanout. This feature now performs as expected.

### Fixed

An issue has been fixed where the `count` table calculation function could return incorrect values if its inputs included a list with null values. This feature now performs as expected.

### Fixed

An issue has been fixed where the drill menu did not properly translate some entries when the locale was set to Swedish (sv\_SE). This feature now performs as expected.

### Fixed

An issue has been fixed where drilling on a query with subtotals could display incorrect values. This feature now performs as expected.

### Fixed

An issue has been fixed where filtering on a custom dimension that references a `datetime` type field could return the following error message: `No matching signature`. This feature now performs as expected.

### Fixed

An issue has been fixed where the LookML validator would return a 500 error if a LookML file contained a `sum_distinct` measure for a database that doesn't support `sum_distinct` measures. The LookML validator now returns a more descriptive error message.

### Fixed

An issue has been fixed where entering the value `12:00` in the Time field of an alert schedule dialog would input `00:00` instead.

### Fixed

An issue has been fixed where changes to PDT override settings would not be saved. This feature now performs as expected.

### Fixed

An issue has been fixed where PDTs could fail to rebuild with the following error message: `undefined method trace_id_hex`. This feature now performs as expected.

### Feature

You can now [embed Looker reports](https://cloud.google.com/looker/docs/embed-reports) on Looker (original) instances when Looker reports and the Embed Looker reports Labs features are enabled for your instance. Looker reports are available in preview.

### Fixed

An issue has been fixed where LDAP authentication could fail with the following error message: `no implicit conversion of Hash into String`. This feature now performs as expected.

### Feature

The [Code Interpreter in Conversational Analytics](https://cloud.google.com/looker/docs/studio/conversational-analytics-code-interpreter) is now available in [Preview](https://cloud.google.com/products#product-launch-stages). The Code Interpreter translates your natural language questions into Python code and executes that code to provide advanced analysis and visualizations. The Code Interpreter is disabled by default. Admins of Looker (Google Cloud core) instances can manage enablement for the Code Interpreter on the [Gemini in Looker admin page](https://cloud.google.com/looker/docs/looker-core-admin-gemini#enable-ci-core). **Note:** This item was added on June 23, 2025.

---
## 2025-06-09

### Announcement

Gemini in Looker will be enabled by default for Looker (original) instances that meet at least one of the following criteria:

* The Automated Gemini in Looker enablement and user management setting on the Settings page in the Looker Admin panel was previously enabled.
* The instance is updated to Looker 25.6 or later after June 9, 2025.

Instances that are hosted in the [EMEA region](https://cloud.google.com/looker/docs/looker-original-locations) and those that are enrolled in Looker's [Extended Support Release (ESR) program](https://cloud.google.com/looker/docs/standard-extended-support-release-program-overview) are exempt from automatic enablement.

Looker admins can still manage Gemini in Looker enablement manually on the [Gemini in Looker](https://cloud.google.com/looker/docs/admin-panel-platform-gil) page in the Admin panel.

### Feature

When the [Automated Gemini in Looker enablement and user management](https://cloud.google.com/looker/docs/admin-panel-general-settings#gemini_default_enablement) setting is enabled, the Gemini Default Users group
is created automatically for instances that use an [open system configuration](https://cloud.google.com/looker/docs/access-levels#open_and_closed_systems_of_access_to_folders). The Gemini Default Users group is populated automatically with all existing users and any new users who are added to the instance.

---
