# Cloud SQL for PostgreSQL

## 2026-11-16

### Feature

When you enable the [Knowledge Catalog (formerly Dataplex Universal Catalog)](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration)
integration on an eligible Cloud SQL for PostgreSQL instance created before
April 18, 2026 where the integration is currently turned off, the instance now
syncs schema and metadata updates to Knowledge Catalog in near real-time instead
of once a day. Instances created on or after April 18, 2026 have near real-time
sync enabled by default.

This feature is available for instances running PostgreSQL version 14.0 or later
on the [new network architecture](https://docs.cloud.google.com/sql/docs/postgres/upgrade-cloud-sql-instance-new-network-architecture#overview).
If Knowledge Catalog integration is already enabled on the instance with
once a day updates, you can [deactivate](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration#deactivate-dataplex-catalog)
and re-enable the integration to switch to near real-time updates.

For more information, see
[Enable the integration of Knowledge Catalog on an existing Cloud SQL instance](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration#enable-dataplex-catalog).

---
## 2026-11-09

### Feature

The [C4D machine series](https://docs.cloud.google.com/sql/docs/postgres/machine-series-overview#c4d) is
available for Cloud SQL for PostgreSQL Enterprise Plus instances in the
following regions:

* `africa-south1` — Johannesburg
* `asia-northeast1` — Tokyo
* `europe-west1` — Belgium
* `europe-west2` — London
* `europe-west3` — Frankfurt
* `europe-west4` — Netherlands
* `europe-west9` — Paris
* `us-east1` — South Carolina
* `us-east4` — Northern Virginia

The C4D machine series provides the following benefits:

* Runs on 5th Generation AMD EPYC processors (Turin) and Google Titanium.
* Uses Hyperdisk Balanced storage with customizable IOPS and throughput.
* Delivers consistent, predictable high performance for demanding workloads.

---
## 2026-11-03

### Change

The rollout of the following Cloud SQL for PostgreSQL minor version and
extension upgrades is complete:

**Minor versions**

* 14.23 is upgraded to 14.24.
* 15.18 is upgraded to 15.19.
* 16.14 is upgraded to 16.15.
* 17.10 is upgraded to 17.11.
* 18.4 is upgraded to 18.6. This version includes a backported fix for
  [PostgreSQL bug #19616](https://git.postgresql.org/gitweb/?p=postgresql.git;h=caa463e3f8d2b9c1441e6a59c50f90b8598439f3)
  that prevents logical decoding from emitting `STREAM_ABORT` messages for
  unstreamed transactions when an aborted transaction with a subtransaction is
  truncated during memory eviction.

**Extensions**

* `hll` (`postgresql-hll`) is upgraded from 2.18 to 2.20.
* `pg_qualstats` is upgraded from 2.1.2 to 2.1.4.
* `pglogical` is upgraded from 2.4.5 (for PostgreSQL 17 and earlier) and 2.4.6
  (for PostgreSQL 18) to 2.4.8.
* `pgTAP` is upgraded from 1.3.0 to 1.3.4.
* `pgtt` is upgraded from 4.0 to 4.6.0 for PostgreSQL 12 and later.
* `PL/Proxy` is upgraded from 2.11.0 to 2.12.0.
* `PostGIS` is upgraded from 3.5.2 (for PostgreSQL 13 through 17) and 3.6.0
  (for PostgreSQL 18) to 3.6.4 for PostgreSQL 13 and later.
* `roaringbitmap` (`pg_roaringbitmap`) is upgraded from 0.5 to 1.2 for
  PostgreSQL 12 and later.

The new maintenance version is
[`[PostgreSQL version].R20261013.02_04`](https://docs.cloud.google.com/sql/docs/postgres/maintenance-changelog).
If you use a maintenance window, then the updates to the minor and extension
versions happen according to the timeframe that you set in the window.
Otherwise, the updates occur within the next few weeks.

For more information about checking your maintenance version, see
[Perform self-service maintenance](https://docs.cloud.google.com/sql/docs/postgres/self-service-maintenance).
To find your maintenance window or to manage maintenance updates, see
[Find and set maintenance windows](https://docs.cloud.google.com/sql/docs/postgres/set-maintenance-window).
For more information about supported extensions, see
[Configure PostgreSQL extensions](https://docs.cloud.google.com/sql/docs/postgres/extensions).

---
## 2026-10-30

### Announcement

Starting November 1, 2026, at 02:00 a.m. local time, unpatched Cloud SQL for PostgreSQL
instances that evaluate certain local Canadian time zones (across Alberta,
British Columbia, Manitoba, and Northwest Territories) will lag by one hour
because the instances still follow the autumn fall back schedule.
Stored timestamp data isn't modified.

**What should I do?**

Before November 1, 2026, do one of the following fixes:

* **Apply self-service maintenance (Recommended):** If your applications rely
  on database functions to calculate, schedule, or display times in these
  Canadian time zones (such as Calgary, Edmonton, Vancouver, or Winnipeg),
  then update your instances to the latest maintenance release using the
  Google Cloud console or the gcloud CLI.

  Updated time zone rules that reflect permanent standard daylight offsets across
  Alberta, British Columbia, Manitoba, and Northwest Territories are supported
  in Cloud SQL for PostgreSQL [maintenance release `*.R20260712.01_44` or later](https://docs.cloud.google.com/sql/docs/postgres/maintenance-changelog).

  For more information, see
  [Perform self-service maintenance](https://docs.cloud.google.com/sql/docs/postgres/self-service-maintenance).
* **Database configuration stopgap:** If your organization can't
  restart instances before November 1, 2026, then you can set your database
  session time zone without downtime to an anchor zone.

  ```
  ALTER DATABASE database_name SET timezone TO 'anchor_zone';
  ```

  Replace the following:

  + `database_name`: the name of your database.
  + `anchor_zone`: the anchor zone to use as the time zone
    for your database. Specify an anchor zone that operates on a permanent
    offset.

    For example, `'America/Regina'` for Alberta and Northwest Territories
    (UTC-6), `'America/Whitehorse'` for British Columbia (UTC-7), or
    `'America/Coral_Harbour'` for Manitoba (UTC-5).

---
## 2026-10-23

### Security

In response to [GCP-2026-071](https://docs.cloud.google.com/support/bulletins#gcp-2026-071), Google is
updating Cloud SQL's managed components. No manual updates to the certificate
store are required for Cloud SQL-managed instances. The fix is shipping in a
new maintenance version that will be applied during
[scheduled maintenance](https://docs.cloud.google.com/sql/docs/postgres/maintenance). You can also apply
the fix by [performing self-service
maintenance](https://docs.cloud.google.com/sql/docs/postgres/self-service-maintenance). An announcement
will be published when the self-service maintenance fix is available.

**What should I do?**

* If you use the Cloud SQL Auth Proxy, then upgrade the Cloud SQL Auth Proxy to
  [2.26.3 or later](https://docs.cloud.google.com/sql/docs/postgres/sql-proxy#install) and the Cloud SQL
  Proxy Operator to
  [1.8.4 or later](https://docs.cloud.google.com/sql/docs/postgres/connect-proxy-operator). If you run the
  standalone proxy binary, then also update the host's certificate authority
  (CA) certificates.
* If you use a Cloud SQL Language Connector, then update the language runtime
  and operating system CA certificates used with the
  [Cloud SQL Language Connector](https://docs.cloud.google.com/sql/docs/postgres/connect-connectors) (for
  example, Go 1.26.10 or 1.27.3 or later, certifi 2026.10.19 or later).
* If you're using the gcloud CLI to install the Cloud SQL Auth Proxy, then
  update the gcloud CLI to [590.0.1](https://docs.cloud.google.com/sdk/gcloud#download_and_install_the).

---
## 2026-10-16

### Change

Cloud SQL for PostgreSQL now supports enabling [Managed Connection Pooling](https://docs.cloud.google.com/sql/docs/postgres/managed-connection-pooling)
on existing [Private Service Connect](https://docs.cloud.google.com/sql/docs/postgres/about-private-service-connect)
instances. Previously, Cloud SQL supported enabling Managed Connection Pooling only
on new instances using Private Service Connect.

For more information, see [Managed Connection Pooling overview](https://docs.cloud.google.com/sql/docs/postgres/managed-connection-pooling)
and [Configure Managed Connection Pooling](https://docs.cloud.google.com/sql/docs/postgres/configure-mcp).

---
## 2026-10-14

### Issue

When you enable the [Knowledge Catalog (formerly Dataplex Universal Catalog)](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration)
integration on a Cloud SQL for PostgreSQL instance created before April 18, 2026,
the integration defaults to once a day instead of near real-time.

Near real-time updates upon Knowledge Catalog enablement aren't yet available for
all existing instances. A new announcement will be published when this feature
becomes available.

---
## 2026-10-13

### Feature

[Private Service Connect](https://docs.cloud.google.com/sql/docs/postgres/about-private-service-connect) is
now the default private IP connectivity option when you create a Cloud SQL for
PostgreSQL instance in a new Google Cloud project. Private Service Connect lets
you connect to your instance from multiple Virtual Private Cloud (VPC) networks
across different groups, projects, or organizations, and supports automatic
endpoint and DNS record provisioning. When you configure private IP for an
instance, you can still choose to use private services access or both
connectivity options.

For more information, see [Private IP configuration options](https://docs.cloud.google.com/sql/docs/postgres/private-ip) and
[Configure Private Service Connect](https://docs.cloud.google.com/sql/docs/postgres/configure-private-service-connect).

---
## 2026-10-09

### Feature

**Note:** Near real-time sync upon Knowledge Catalog (KC) enablement isn't available for existing instances created before April 18, 2026. For more information, see the [release note from October 14, 2026](#October_14_2026).

When you enable [Knowledge Catalog (formerly Dataplex Universal Catalog)](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration)
integration on an eligible Cloud SQL for PostgreSQL instance created before
April 18, 2026 where the integration is currently turned off, the instance now
syncs schema and metadata updates to Knowledge Catalog in near real-time instead
of once a day (instances created on or after April 18, 2026 have near real-time
sync enabled by default).

This feature is available for instances running PostgreSQL version 14.0 or later
on the [new network architecture](https://docs.cloud.google.com/sql/docs/postgres/upgrade-cloud-sql-instance-new-network-architecture#overview).
If Knowledge Catalog integration is already enabled on the instance with
once-a-day updates, you can [deactivate](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration#deactivate-dataplex-catalog)
and re-enable the integration to switch to near real-time updates.

For more information, see
[Enable the integration of Knowledge Catalog on an existing Cloud SQL instance](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration#enable-dataplex-catalog).

---
## 2026-10-06

### Change

Cloud SQL for PostgreSQL now supports up to 129,024 concurrent connections for
Private Service Connect enabled instances created on or after September 30, 2026
with 16 or more vCPUs.

For more information, see [Configure Private Service Connect](https://docs.cloud.google.com/sql/docs/postgres/configure-private-service-connect#limitations).

---
## 2026-09-29

### Change

You can use the pgAudit extension to prevent string literals that might indicate
sensitive information, such as passwords and secrets, from appearing in your log
query results. This release provides minor bug fixes to the previous version.

This pgAudit extension capability is supported on
`[PostgreSQL version].R20260712.01_RC31` or later.

For more information, see [Audit for PostgreSQL using pgAudit](https://docs.cloud.google.com/sql/docs/postgres/pg-audit).

---
## 2026-09-28

### Breaking

To improve security, removed the `cloudsql.instances.export` permission
from the following roles:

* Cloud SQL Viewer (`roles/cloudsql.viewer`)
* Basic Reader (`roles/reader`)
* Basic Viewer (Legacy) (`roles/viewer`)

To retain export capabilities, assign the Cloud SQL Editor
(`roles/cloudsql.editor`) role or update custom roles to include the
`cloudsql.instances.export` permission.

For more information, see [Cloud SQL roles](https://docs.cloud.google.com/sql/docs/postgres/iam-roles).

---
## 2026-09-21

### Feature

The [C4 machine series](https://docs.cloud.google.com/sql/docs/postgres/machine-series-overview.md#c4)
is available for Cloud SQL for PostgreSQL Enterprise Plus instances in the
following regions:

* `asia-east2` — Hong Kong
* `asia-southeast2` — Jakarta, Indonesia
* `europe-west3` — Frankfurt, Germany
* `europe-west4` — Eemshaven, Netherlands
* `europe-west8` — Milan, Italy
* `us-east5` — Columbus, Ohio, USA
* `us-south1` — Dallas, Texas, USA
* `us-west4` — Las Vegas, Nevada, USA

The C4 machine series provides the following benefits:

* Supports fifth and sixth generation Intel Xeon Scalable processors.
* Offers a price-performance balance that makes it suitable for
  high-demand workloads.

---
## 2026-09-17

### Change

Cloud SQL for PostgreSQL now automatically enables point-in-time recovery
(PITR) in a separate, asynchronous operation after disaster recovery (DR)
switchover and replica failover operations complete. Because PITR enablement no
longer blocks switchover and replica failover, these operations complete faster,
helping you reduce your recovery time.

For more information, see [Use advanced disaster recovery (DR)](https://docs.cloud.google.com/sql/docs/postgres/use-advanced-disaster-recovery).

---
## 2026-09-14

### Feature

You can use the
[`pg_textsearch`](https://github.com/timescale/pg_textsearch)
extension in Cloud SQL for PostgreSQL to perform full-text search using the
industry-standard
[BM25 (Best Matching 25)](https://en.wikipedia.org/wiki/Okapi_BM25) scoring
algorithm for highly accurate relevance scoring.

This extension requires PostgreSQL 17 or later and is supported on PostgreSQL
release `R20260712.01_06` or later.

For more information, see [Full-text search using pg\_textsearch](https://docs.cloud.google.com/sql/docs/postgres/pg-textsearch).

---
## 2026-09-10

### Breaking

Appending `sqlcommenter` tags using the `sql_commenter_enabled` parameter when
executing SQL queries on a Cloud SQL remote MCP server is temporarily disabled.

For more information, see [sqlcommenter tags](https://docs.cloud.google.com/sql/docs/postgres/use-cloudsql-mcp#sqlcommenter).

---
## 2026-09-08

### Feature

[Regional endpoints (REP)](https://docs.cloud.google.com/sql/docs/postgres/admin-api/rep)
are now generally available
([GA](https://cloud.google.com/products#product-launch-stages))
for the Cloud SQL for PostgreSQL Admin API.

Regional endpoints let you interact with Cloud SQL for PostgreSQL instances
using regionalized URLs (such as
`sqladmin.{region}.rep.googleapis.com`)
rather than through a single global endpoint.

Regional endpoints provide regional frontend and load balancing infrastructure
that improves data residency by keeping network traffic within the same
region as the instance. This reduces the instance's dependency on global
frontend infrastructure.

Regional endpoints have strong regional isolation, so the failure of a load
balancer or frontend in one region doesn't affect any other
region. Regional service load balancers have a separate, regionally
isolated control plane.

Regional endpoints are designed to meet stringent data residency and
sovereignty standards, such as ITAR and Assured Workloads Regions, ensuring
data in transit remains within the committed region.

Certificate management and TLS termination occurs within each region, on the
regional load balancer, so data remains encrypted until it reaches its
destination region and stays within that region while being processed there.

---
## 2026-09-04

### Feature

The [C4 machine series](https://docs.cloud.google.com/sql/docs/postgres/machine-series-overview.md#c4)
is now available for Cloud SQL for PostgreSQL Enterprise Plus instances in the
following regions:

* `africa-south1` — Johannesburg
* `asia-northeast3` — Seoul
* `asia-south2` — Delhi
* `europe-west6` — Zürich
* `southamerica-west1` — Santiago
* `us-west3` — Salt Lake City

The C4 machine series provides the following benefits:

* Supports fifth and sixth generation Intel Xeon Scalable processors.
* Offers a price-performance balance that makes it suitable for
  high-demand workloads.

### Feature

Cloud SQL supports in-place upgrades and downgrades to your instance's
infrastructure. You can change all of the following in place:

* The edition that your Cloud SQL instance uses.
* The machine type.
* The storage type.
* The database version.

Making in-place changes is the most direct and least error-prone way to
reconfigure an instance.

For more information about in-place upgrades and downgrades, see
[Upgrade in place](https://docs.cloud.google.com/sql/docs/postgres/upgrade-in-place).

---
## 2026-09-02

### Feature

Cloud SQL supports Workforce Identity Federation authentication. This lets you
authenticate to your Cloud SQL instance using identities from an external
identity provider such as Microsoft Active Directory or Okta. For more
information, see [Workforce Identity Federation
authentication](https://docs.cloud.google.com/sql/docs/postgres/workforce-authentication).

---
## 2026-08-31

### Feature

You can use the pgAudit extension to prevent string literals that might indicate
sensitive information, such as passwords and secrets, from appearing in your log
query results.

This pgAudit extension capability is supported on
`[PostgreSQL version].R20260712.01_06` or later.

For more information, see [Audit for PostgreSQL using pgAudit](https://docs.cloud.google.com/sql/docs/postgres/pg-audit).

---
## 2026-08-27

### Change

The rollout of the following extension upgrades is complete:

* `pg_partman` is upgraded from 5.2.4 to 5.4.3.
* `pgfincore` is upgraded from 1.3.1 to 1.4.
* `pgvector` is upgraded from 0.8.1 to 0.8.5.

For more information, see [Configure PostgreSQL extensions](https://docs.cloud.google.com/sql/docs/postgres/extensions).

### Feature

Cloud SQL now makes it easier to configure [Private Service Connect](https://docs.cloud.google.com/sql/docs/postgres/about-private-service-connect) for your
Cloud SQL instance. When you create an
instance that's enabled with
Private Service Connect, you can choose to automatically create
the service connection policy and endpoint in the VPC network
that you want to use with Private Service Connect.

For more information, see [Configure Private Service Connect](https://docs.cloud.google.com/sql/docs/postgres/configure-private-service-connect).

---
## 2026-08-25

### Feature

Use assessments ([Preview](https://cloud.google.com/products/#product-launch-stages))
in [Database Center](https://docs.cloud.google.com/database-center/docs/overview) to assess and test the
performance impact of database recommendations before you apply them to your
production database fleet.

The assessments workflow performs these operations:

* Clones your database instance.
* Runs benchmarking simulation tests on the clone.
* Compares the baseline performance of the clone against the performance after
  you apply the recommended configuration changes.

For more information, see [Assessments in Database Center](https://docs.cloud.google.com/sql/docs/postgres/assessments-overview).

---
## 2026-08-11

### Feature

The Cloud SQL remote MCP server now supports specialized endpoint URLs (toolsets) for `/readonly`, `/instance_manage`, and `/query_execution`. Specialized toolset URLs let you restrict the set of exposed MCP tools based on your security and workflow requirements.

For more information, see [Available toolsets](https://docs.cloud.google.com/sql/docs/postgres/use-cloudsql-mcp#available-toolsets).

### Feature

You can now use the `create_instance` tool in the Cloud SQL remote MCP server to provision free trial instances for testing and development by setting the `free_trial` parameter to `true`.

For more information, see [Create a free trial instance](https://docs.cloud.google.com/sql/docs/postgres/use-cloudsql-mcp#create-free-trial).

### Feature

When executing SQL queries using the `execute_sql` or `execute_sql_readonly` tool, setting the `sql_commenter_enabled` parameter to `true` automatically appends sqlcommenter tags (`mcp.tool`, `mcp.server`, `user.identity`, `mcp.client`) to SQL statements for enhanced database observability.

For more information, see [sqlcommenter tags](https://docs.cloud.google.com/sql/docs/postgres/use-cloudsql-mcp#sqlcommenter).

---
## 2026-08-07

### Change

Newly created instances configured with [high availability (HA)](https://docs.cloud.google.com/sql/docs/postgres/high-availability)
now have [Knowledge Catalog (formerly Dataplex Universal Catalog)](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration)
enabled by default.

Cloud SQL for PostgreSQL instances running on PostgreSQL version 14.0 or later
send updates and metadata to Knowledge Catalog in near real-time.

You can either verify enablement or [disable the feature](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration#deactivate-dataplex-catalog)
using the Google Cloud console.

For more information, see [Near real-time](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration#near-real-time).

---
## 2026-08-06

### Feature

The Cloud SQL remote MCP server now supports specialized endpoint URLs (toolsets) for `/readonly`, `/instance_manage`, and `/query_execution`. Specialized toolset URLs let you restrict the set of exposed MCP tools based on your security and workflow requirements.

For more information, see [Available toolsets](https://docs.cloud.google.com/sql/docs/postgres/use-cloudsql-mcp#available-toolsets).

### Feature

When executing SQL queries using the `execute_sql` or `execute_sql_readonly` tool, the Cloud SQL remote MCP server now automatically appends SqlCommenter tags (`mcp.tool`, `mcp.server`, `user.identity`, `mcp.client`) to SQL statements for enhanced database observability.

For more information, see [SqlCommenter tags](https://docs.cloud.google.com/sql/docs/postgres/use-cloudsql-mcp#sqlcommenter).

### Feature

You can now use the `create_instance` tool in the Cloud SQL remote MCP server to provision free trial instances for testing and development by setting the `free_trial` parameter to `true`.

For more information, see [Create a free trial instance](https://docs.cloud.google.com/sql/docs/postgres/use-cloudsql-mcp#create-free-trial).

---
## 2026-08-04

### Feature

[DNS automation](https://docs.cloud.google.com/sql/docs/postgres/configure-dns#dns-auto)
is now generally available ([GA](https://cloud.google.com/products#product-launch-stages))
on Cloud SQL instances where Private Service Connect is enabled.

You can use DNS automation to provision and manage per-instance DNS records
automatically. On Enterprise Plus edition instances where DNS automation is
enabled, you can also enable a global write endpoint DNS that automatically
resolves to your current primary instance.

---
## 2026-08-03

### Change

You can change the backup plan for your
[Cloud SQL enhanced backups](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/manage-enhanced-backups)
without first removing the existing plan.
For more information, see
[Change your instance's associated backup plan](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/manage-enhanced-backups#change-plan).

---
## 2026-07-31

### Change

Starting on August 1, 2026, when you create or clone a Cloud SQL instance
enabled with Private Service Connect, or when you enable Private Service Connect
for an existing instance, then [connection reconciliation](https://docs.cloud.google.com/vpc/docs/about-controlling-access-published-services#connection-reconciliation)
behavior is enabled by default and can't be disabled.

When you remove a project from the list of allowed projects, all existing
Private Service Connect connections from the removed project are immediately
closed (reconciled). This means that applications using Private Service
Connect endpoints in those removed projects can't continue to connect to the
Cloud SQL instance using those endpoints.

For more information, see [Allowed Private Service Connect projects](https://docs.cloud.google.com/sql/docs/postgres/about-private-service-connect#allowed-psc-projects).

---
## 2026-07-29

### Feature

Cloud SQL for PostgreSQL now supports significantly faster re-encryption of
instances and replicas protected by customer-managed encryption keys (CMEKs),
and re-encryption now completes with zero downtime. The steps to re-encrypt your
instances and replicas are unchanged, but the operation now re-encrypts the
underlying disks in-place, without creating re-encryption backups.

For more information, see [Re-encrypt an existing CMEK-enabled instance or
replica](https://docs.cloud.google.com/sql/docs/postgres/configure-cmek#reencrypt).

---
## 2026-07-24

### Feature

Cloud SQL for PostgreSQL now supports logical replication using failover slot which you can use with advanced disaster recovery (DR) switchover and replica failover operations to ensure business continuity.

For more information, see [Advanced disaster recovery (DR) with logical failover slot](https://docs.cloud.google.com/sql/docs/postgres/advanced-dr-logical-failover-slot).

---
## 2026-07-20

### Feature

Cloud SQL for PostgreSQL now supports authentication via Secret Manager when executing SQL statements using the Data API (`executeSql`). You can store your database password in a regional secret in Secret Manager and pass the secret version resource name in your API request.

For more information, see [Execute SQL statements on a Cloud SQL instance](https://docs.cloud.google.com/sql/docs/postgres/executesql-instance#configure-db-user).

---
## 2026-06-24

### Change

Cloud SQL now supports Private Service Connect outbound connectivity on the
following additional types of instances:

* Read replica instances.
* Instances that use advanced disaster recovery features such as switchover and
  failover operations.

For more information about Private Service Connect outbound connectivity see
[About Private Service Connect](https://docs.cloud.google.com/sql/docs/postgres/about-private-service-connect#psc-outbound).

---
## 2026-06-22

### Feature

Customer-managed encryption key (CMEK) support for Cloud SQL enhanced backups is
generally available. You can protect your CMEK-enabled Cloud SQL instances
using Google Cloud Backup and DR Service.

For more information, see [Choose your backup
option](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/backup-options).

---
## 2026-06-18

### Feature

Cloud SQL is integrated with [Google AI Studio](https://ai.google.dev/aistudio)
to help you build full-stack applications that use a
[Cloud SQL for PostgreSQL developer edition](https://docs.cloud.google.com/sql/docs/postgres/ai-assisted-coding-and-cloud-sql#cloud-sql-configuration-in-starter-tier)
instance as the database. You can enter natural language
prompts in the Google AI Studio to build applications backed by Cloud SQL and
add features such as authentication, search, and persistent data storage.

For more information, see
[Build vibe-coded applications using Google AI Studio and Cloud SQL](https://docs.cloud.google.com/sql/docs/postgres/ai-assisted-coding-and-cloud-sql).

This feature is generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

### Feature

The rollout of the following Cloud SQL for PostgreSQL
minor version and extension upgrades is complete:

**Minor versions**

* 14.22 is upgraded to 14.23.
* 15.17 is upgraded to 15.18.
* 16.13 is upgraded to 16.14.
* 17.9 is upgraded to 17.10.
* 18.3 is upgraded to 18.4.

The new maintenance version is [`[PostgreSQL version].R20260319.07_04`](https://docs.cloud.google.com/sql/docs/postgres/maintenance-changelog).
To apply the new maintenance version, see
[Perform self-service maintenance](https://docs.cloud.google.com/sql/docs/postgres/self-service-maintenance).

---
## 2026-06-16

### Feature

QueryData adds support for parameterized secure views (PSVs) to help secure
applications that use natural language queries. For more information, see [Secure
and control access to application data](https://docs.cloud.google.com/sql/docs/postgres/secure-app-data-parameterized-secure-views-qd).

This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-06-12

### Feature

You can now create and query [parameterized secure views](https://docs.cloud.google.com/sql/docs/postgres/parameterized-secure-views)
in Cloud SQL for PostgreSQL.

Parameterized secure views let you use PostgreSQL views with more granular
access control over your data. While you can issue a `GRANT` statement to control
whether a user can query a PostgreSQL view, a `GRANT` statement doesn't let you
control the data that the view returns based on the user who is making the
query.

To gain this level of control, use parameterized secure views. You can
define parameters such as a user ID or region within the view. When your
application queries the view, a user can provide values for these parameters,
which customizes the query results. Using parameterized secure views lets you
enforce "least privilege" access to help ensure that your users interact only
with the data that is relevant and authorized to them.

This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-05-12

### Change

The command for upgrading Cloud SQL instances to the new network architecture
has been re-enabled.

For more information, see [Upgrade an instance to the new network architecture](https://docs.cloud.google.com/sql/docs/postgres/upgrade-cloud-sql-instance-new-network-architecture).

---
## 2026-05-11

### Feature

Cloud SQL for PostgreSQL now supports regional endpoints for the Cloud SQL Admin API.
This feature lets you direct your API calls to a region-specific endpoint.
Using a regional endpoint enhances data locality and helps meet strict
compliance expectations. For more information, see
[Cloud SQL regional endpoints](https://docs.cloud.google.com/sql/docs/postgres/admin-api/rep).

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-30

### Fixed

Cloud SQL has made the following enhancements to expand the list of eligible
Cloud SQL Enterprise Plus edition instances that support planned operations with
[near-zero downtime](https://docs.cloud.google.com/sql/docs/postgres/availability#near-zero-downtime).

* Instances with [connector enforcement enabled](https://docs.cloud.google.com/sql/docs/postgres/connect-connectors#enforce)
  are eligible for planned operations with near-zero downtime.
* Instances that use [private services access](https://docs.cloud.google.com/sql/docs/postgres/configure-private-services-access)
  with a non-RFC 1918 IP address are eligible for planned operations with near-zero downtime.

---
## 2026-04-23

### Feature

The `cloudsql_session_read_only` session parameter provides a robust,
non-circumventable mechanism in Cloud SQL for PostgreSQL for preventing data
modification during a session. You can use this flag to either make a session
temporarily read-only, or make a session permanently, irreversibly
read-only.

For more information, see
[Create a read-only session in Cloud SQL for PostgreSQL](https://docs.cloud.google.com/sql/docs/postgres/read-only-sessions).

### Fixed

Removed a [query insights](https://docs.cloud.google.com/sql/docs/postgres/using-query-insights) limitation
for Cloud SQL Enterprise Plus edition and Cloud SQL Enterprise edition instances
that use PostgreSQL 18.

Instances using PostgreSQL maintenance version `20260319.00_RC02` or any
later version now store application tags when using query insights even if
a query has comment tags before the start of a SQL statement.

---
## 2026-04-22

### Feature

[Database Migration Service quick-start migrations](https://docs.cloud.google.com/sql/docs/postgres/quick-start-migrations-guide)
are now integrated into Cloud SQL for PostgreSQL to provide a lightweight, continuous migration
flow. This feature automates setup for sources with private IPs in a VPC network,
including Cloud SQL for PostgreSQL instances and self-managed databases on Compute Engine.

For more information, see
[Quick-start migrations overview](https://docs.cloud.google.com/database-migration/docs/about-quick-start-migrations)
in the Database Migration Service documentation.
This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-04-20

### Feature

You can use the [Database Insights remote MCP server](https://docs.cloud.google.com/sql/docs/postgres/reference/mcp/databaseinsights/mcp)
to analyze Cloud SQL for PostgreSQL's performance and system metrics. This
feature is in [GA](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-18

### Feature

Newly created Cloud SQL instances are integrating with Knowledge Catalog
(formerly Dataplex Universal Catalog) for data discovery. Instances on
PostgreSQL version 14.0 or later will have updates sent to Knowledge Catalog in
near real-time. As part of this automatic enablement, we will send metadata to
Knowledge Catalog. You can verify if your instance is enabled for integration
with Knowledge Catalog by looking at the configuration pane in the Knowledge
Catalog console. If you don't want your instance to be integrated with Knowledge
Catalog, you can [turn off this
feature](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration#deactivate-dataplex-catalog).

For more information, see [Near
real-time](https://docs.cloud.google.com/sql/docs/postgres/dataplex-catalog-integration#near-real-time).

---
## 2026-04-16

### Feature

The [Cloud SQL remote MCP server](https://docs.cloud.google.com/sql/docs/postgres/use-cloudsql-mcp)
is generally available ([GA](https://cloud.google.com/products#product-launch-stages)).
The Cloud SQL remote MCP server lets you interact easily with Cloud SQL
instances from LLMs, AI applications, and AI-enabled development platforms.

### Feature

You can use
[DNS automation](https://docs.cloud.google.com/sql/docs/mysql/about-private-service-connect#dns-automation)
on Cloud SQL instances where Private Service Connect is enabled to provision
and manage per-instance DNS records automatically. On Enterprise Plus edition
instances where DNS automation is enabled, you can also enable a global write
endpoint DNS that automatically resolves to your current primary instance.

This feature is in [Preview](https://docs.cloud.google.com/products#product-launch-stages).

---
## 2026-04-14

### Breaking

As of April 10, 2026, you can create, run, and edit
[Gemini Cloud Assist investigations](https://docs.cloud.google.com/cloud-assist/investigations) only
if you have a [Premium Support contract](https://cloud.google.com/support/premium).
You can use Gemini Cloud
Assist investigations to [monitor and troubleshoot your
Cloud SQL instance with AI assistance](https://docs.cloud.google.com/sql/docs/postgres/monitor-troubleshoot-with-ai).

If you ran an investigation prior to April 10, 2026,
then the results of the investigation continue to be
available to you in the Google Cloud console.

---
## 2026-04-06

### Feature

If the storage capacity of a Cloud SQL instance is larger than your application
needs, then you can manually reduce, or shrink, your storage capacity to a smaller
size.

Depending on underlying disk size, storage shrink operations might incur
considerable downtime. If your instance requires limited downtime, rather than
using storage shrink capabilities, we recommend migrating your data to a new,
smaller instance using Database Migration Service.

For more information, see
[About storage shrink](https://docs.cloud.google.com/sql/docs/postgres/about-storage-shrink).

### Feature

The QueryData tool lets you to query the data in your database using conversational language and build data agents. For more information, see [QueryData tool overview](https://docs.cloud.google.com/sql/docs/postgres/data-agent-overview). This feature is available in ([Preview](https://cloud.google.com/products#product-launch-stages)).

The preview release increases the accuracy of SQL generation with value search queries which match values and their context within a database. Value search queries trigger automatically.

---
## 2026-03-30

### Feature

Cloud SQL for PostgreSQL now offers conversational analytics, which lets users query
their operational data using natural language. This feature is powered by the
[Conversational Analytics API](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/overview),
which can help you translate complex human dialog into precise database queries
to provide actionable insights. This feature is in
[Preview](https://docs.cloud.google.com/products#product-launch-stages).
For more information, see [Conversational analytics for Cloud SQL for PostgreSQL overview](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics/sql-postgres).

### Breaking

[Vector assist](https://docs.cloud.google.com/sql/docs/postgres/vector-assist-overview) ([Preview](https://docs.cloud.google.com/products#product-launch-stages))
is temporarily disabled for all Cloud SQL for PostgreSQL instances.

---
## 2026-03-17

### Feature

You can now cancel an in-place major version upgrade operation during the main
upgrade phase, when the upgrade is actually being performed.

For more information, see
[Cancel the major version upgrade](https://docs.cloud.google.com/sql/docs/postgres/upgrade-major-db-version-inplace#cancel-upgrade).

### Feature

[Multi-region backup vaults for Cloud SQL enhanced backups](https://docs.cloud.google.com/backup-disaster-recovery/docs/concepts/backup-vault#multi-regions)
are generally available (GA).

This feature lets you store your backup data in
multi-region storage locations, providing higher availability and protection
against regional outages.

For more information, see [Enhanced backups](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/backup-options#enhanced-backups).

### Feature

Cloud SQL supports cross-project PITR operations for instances protected by
backup and DR ([GA](https://cloud.google.com/products/#product-launch-stages)).

This feature lets you restore a Cloud SQL instance to a project other than the
project where either the source instance or the backup vault is located.

For more information, see [Perform a cross-project PITR](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/pitr#perform_a_cross-project_pitr).

---
## 2026-03-13

### Feature

You can now enable automatic server certificate rotation for your Cloud SQL instance.
This feature is specifically designed for instances utilizing the Certificate
Authority Service (CAS). Automatic server certificate rotation helps you maintain high security standards while removing the operational burden of manual rotation.

For more information about enabling automatic server certificate rotation for
your instance, see [Enable automatic server certificate rotation](https://docs.cloud.google.com/sql/docs/postgres/manage-ssl-instance#automatic-server-certificate-rotation-cas).

---
## 2026-03-09

### Feature

You can now execute SQL statements using the [Cloud SQL Data API](https://docs.cloud.google.com/sql/docs/postgres/executesql-instance) for
administrative queries.

---
## 2026-02-24

### Feature

It now takes less time to create a Cloud SQL instance when point-in-time
recovery (PITR) is enabled, as it is by default in the Google Cloud console.
During instance creation, PITR now initially uses an
[instant snapshot](https://docs.cloud.google.com/compute/docs/disks/instant-snapshots)
instead of a
[standard backup](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/backups#backup-options).
and then later converts the snapshot to a standard backup in the background to support
[restore operations](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/restore#tips-pitr).

---
## 2026-02-23

### Feature

Gemini Cloud Assist investigation capabilities are now supported in
Cloud SQL for PostgreSQL ([Preview](https://cloud.google.com/products/#product-launch-stages)).

For more information, see
[Troubleshoot slow queries with AI assistance](https://docs.cloud.google.com/sql/docs/postgres/troubleshoot-slow-queries).

---
## 2026-02-19

### Feature

Cloud SQL now provides brute-force detection and protection for your Cloud SQL
instances. This helps protect your instances from brute-force access attempts
by identifying the source and mitigating the risk caused by these attempts.
For more information, see
[Use brute-force protection](https://docs.cloud.google.com/sql/docs/postgres/use-brute-force-protection).

---
## 2026-02-18

### Change

After March 17, 2026, when you enable the Cloud SQL Admin API
(`sqladmin.googleapis.com`)`, the Cloud SQL remote MCP server is
enabled automatically.

The Cloud SQL remote MCP server is in [Preview](https://cloud.google.com/products/#product-launch-stages).

### Deprecated

Control of MCP use with organization policies is deprecated.
After March 17, 2026, organization policies that use the
`gcp.managed.allowedMCPServices` constraint won't work,
and you can control MCP use with IAM deny policies.
For more information about controlling MCP use, see
[Control MCP use with IAM](https://docs.cloud.google.com/mcp/control-mcp-use-iam).

---
## 2026-02-17

### Announcement

New best practices are available for securing generative AI agents using
Model Context Protocol (MCP) with Google Cloud databases. This guide covers
key security measures like least privilege, native database controls, and
secure agent design to help you build safer AI applications.
For more information, see [Best practices for securing agent interactions with Model Context Protocol](https://docs.cloud.google.com/sql/docs/postgres/secure-agent-interactions-mcp).

---
## 2026-02-09

### Feature

You can now use the [Cloud SQL remote MCP server](https://docs.cloud.google.com/sql/docs/postgres/use-cloudsql-mcp).
The Cloud SQL remote MCP server lets you interact easily with Cloud SQL
instances from LLMs, AI applications, and AI-enabled development platforms.

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-02-02

### Feature

You can now update the server certificate authority (CA) mode of an existing
Cloud SQL instance. You can update existing instances that use the per-instance
CA option (`GOOGLE_MANAGED_INTERNAL_CA`) to use the shared CA option
(`GOOGLE_MANAGED_CAS_CA`) or the customer-managed CA option (`CUSTOMER_MANAGED_CAS_CA`).

For more information about the different server CA mode options, see
[Certificate authority (CA) hierarchies](https://docs.cloud.google.com/sql/docs/postgres/authorize-ssl#ca-hierarchies).

---
## 2026-01-26

### Feature

You can now assign database roles to built-in database users and IAM database
users when you create or update users. For more information about assigning
roles, see [built-in database authentication](https://docs.cloud.google.com/sql/docs/postgres/create-manage-users#creating)
or [IAM database authentication](https://docs.cloud.google.com/sql/docs/postgres/add-manage-iam-users#add-db-roles).

---
## 2026-01-15

### Feature

Cloud SQL for PostgreSQL now supports fast clone operations within the same zone ([GA](https://cloud.google.com/products#product-launch-stages)).

For more information, see [Clone an instance](https://docs.cloud.google.com/sql/docs/postgres/clone-instance).

---
## 2025-12-17

### Feature

You can build data agents that interact with the data in your
database using conversational language. Use these data agents as tools to
empower your applications. For more information, see [Data agents overview](https://docs.cloud.google.com/sql/docs/postgres/data-agent-overview). This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages), and access to it requires a [sign-up](https://forms.gle/pJByTWfenZAWbaXo7).

---
## 2025-12-16

### Feature

Cloud SQL enhanced backups are now generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

With enhanced backups, backups are managed and stored in a centralized
backup management project that leverages the
[Backup and DR service](https://docs.cloud.google.com/backup-disaster-recovery), and
provides enforced retention, granular scheduling, and longer retention.

Enhanced backups now also support
[point-in-time-recovery (PITR) after instance deletion](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/restore).

For more information about the available options and their limitations, see
[Backup options](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/backup-options).
For more information about enhanced backups pricing, see
[Backup and DR pricing](https://cloud.google.com/backup-disaster-recovery/pricing).

---
## 2025-11-20

### Feature

PostgreSQL version 18 is now
[generally available](https://cloud.google.com/products#product-launch-stages)
for Cloud SQL for PostgreSQL.

You can now use [Database Migration Service](https://docs.cloud.google.com/database-migration/docs)
with Cloud SQL for PostgreSQL when using PostgreSQL version 18.

To upgrade your instance to PostgreSQL 18, see
[Upgrade the database major version in-place](https://docs.cloud.google.com/sql/docs/postgres/upgrade-major-db-version-inplace).

The following extensions are also now available for PostgreSQL 18:

* `pg_hint_plan`
* `pgrouting`
* `anonymizer`
* `pg_wait_sampling`
* `tds_fdw`
* `plpgsql_check`

For more information about these extensions, see
[Configure PostgreSQL extensions](https://docs.cloud.google.com/sql/docs/postgres/extensions).

---
## 2025-11-19

### Feature

The rollout of the following minor version and extension upgrades is complete:

**Minor versions**

* 13.22 is upgraded to 13.23.
* 14.19 is upgraded to 14.20.
* 15.14 is upgraded to 15.15.
* 16.10 is upgraded to 16.11.
* 17.6 is upgraded to 17.7.
* 18 is upgraded to 18.1.

**Extensions**

* `Pgvector` is upgraded from 0.8.0 to 0.8.1.

To use these versions of the extensions and plugins, update your instance to
`[PostgreSQL version].R20251004.01_19`.

If you use a maintenance window, then the updates to the minor, extension, and
plugin versions happen according to the timeframe that you set in the window.
Otherwise, the updates occur within the next few weeks.

For more information on checking your maintenance version, see
[Self-service maintenance](https://docs.cloud.google.com/sql/docs/postgres/self-service-maintenance).
To find your maintenance window or to manage maintenance updates, see
[Find and set maintenance windows](https://docs.cloud.google.com/sql/docs/postgres/set-maintenance-window).

### Feature

Cloud SQL for PostgreSQL now supports Vector assist ([Preview](https://cloud.google.com/products#product-launch-stages)).

Vector assist is a Cloud SQL for PostgreSQL extension that simplifies the
deployment and management of your Cloud SQL vector workloads. It helps you set
up production-ready vector search capabilities, such as embedding generation,
query optimization, and index creation.

For more information about vector assist, how it works, and its limitations,
see [Vector assist overview](https://docs.cloud.google.com/sql/docs/postgres/vector-assist-overview).

---
## 2025-11-17

### Feature

Cloud SQL now offers a free trial instance for both existing and new Google
Cloud customers. A free trial instance lets you test advanced Cloud SQL
capabilities and features for up to 30 days without any financial commitment.

For information about a free trial instance, and its inclusions and conditions,
see [Free trial instance overview](https://cloud.google.com/sql/docs/postgres/free-trial-instance).

---
## 2025-11-14

### Feature

Cloud SQL for PostgreSQL now supports [read pool autoscaling](https://docs.cloud.google.com/sql/docs/postgres/read-pool-autoscaling)
[(GA)](https://cloud.google.com/products#product-launch-stages), which helps you
more easily manage your application's workload needs.

This feature automates read pool scale in and scale out operations based on one
or both of the following conditions:

* Allowed CPU usage of the read pool
* Allowed number of client connections to the read pool

---
## 2025-11-05

### Feature

The rollout of the following extension versions, plugin versions, and
extension support is underway:

**Extensions and plugins**

* `plpgsql_check` is upgraded from 2.8.1 to 2.8.3 for PostgreSQL versions
  14 and later.
* `pg_wait_sampling` is upgraded from 1.1.6 to 1.1.9 for PostgreSQL versions
  13 and later.
* `tds_fdw` is upgraded from 2.0.4 to 2.0.5.

The following extensions are available for PostgreSQL 18:

* `anon`
* `pg_hint_plan`
* `pg_wait_sampling`
* `plpgsql_check`
* `tds_fdw`

To use these versions of the extensions and plugins, update your instance to
`[PostgreSQL version].R20251004.01_14`.

If you use a maintenance window, then the updates to the minor, extension, and
plugin versions happen according to the timeframe that you set in the window.
Otherwise, the updates occur within the next few weeks.

For more information on checking your maintenance version, see
[Self-service maintenance](https://docs.cloud.google.com/sql/docs/postgres/self-service-maintenance). To find
your maintenance window or to manage maintenance updates, see
[Find and set maintenance windows](https://docs.cloud.google.com/sql/docs/postgres/set-maintenance-window).

---
## 2025-10-27

### Feature

The rollout of the following extension versions and plugin versions is underway:

**Extensions and plugins**

* `pg_squeeze` is upgraded from 1.8 to 1.9 for PostgreSQL version
  13 and later.
* `pg_cron` is upgraded from 1.6.4 to 1.6.7 for PostgreSQL version
  10 and later.
* `postgis` is upgraded from 3.5.2 to 3.6.0 for PostgreSQL version
  13 and later.
* `rdkit` is upgraded from 4.6.1 to 4.7.0.

To use these versions of the extensions and plugins, update your instance to
`[PostgreSQL version].R20251004.01_07`.

If you use a maintenance window, then the updates to the minor, extension, and
plugin versions happen according to the timeframe that you set in the window.
Otherwise, the updates occur within the next few weeks.

For more information on checking your maintenance version, see
[Self-service maintenance](https://docs.cloud.google.com/sql/docs/postgres/self-service-maintenance). To find
your maintenance window or to manage maintenance updates, see
[Find and set maintenance windows](https://docs.cloud.google.com/sql/docs/postgres/set-maintenance-window).

---
## 2025-10-23

### Feature

Cloud SQL now proactively detects and works to cancel high memory usage
connections to prevent out-of-memory (OOM) failures. For more information,
see [Cancelled queries due to high memory usage](https://cloud.google.com/sql/docs/postgres/manage-memory-usage-best-practices#cancelled-query).

---
## 2025-10-17

### Feature

Cloud SQL Enterprise edition now supports a new machine series called the N4 machine series. This machine series provides balanced price-to-performance and uses the Hyperdisk Balanced storage. You can create custom machine types for the N4 machine series with up to 80 vCPUs and up to 640 GB memory. The N4 machine series is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

For more information about the N4 machine series and its availability, see [Machine series overview](https://docs.cloud.google.com/sql/docs/postgres/machine-series-overview).

### Feature

The [C4A machine series](https://docs.cloud.google.com/sql/docs/postgres/machine-series-overview#c4a) is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

The C4A machine series is supported for Cloud SQL Enterprise Plus edition instances, and provides optimized price-performance and delivers predictable high performance for high demand Cloud SQL workloads. It uses the Hyperdisk Balanced storage.

For more information about the C4A machine series and its availability, see [Machine series overview](https://docs.cloud.google.com/sql/docs/postgres/machine-series-overview).

---
## 2025-10-06

### Feature

You can now assess the upgrade readiness of your Cloud SQL for PostgreSQL instances before a major version upgrade by running a precheck. This precheck either confirms your instance can be upgraded, or lists issues and their solutions that need to be fixed prior to upgrading. For more information, see [Assess upgrade readiness for your instance](https://docs.cloud.google.com/sql/docs/postgres/upgrade-major-db-version-inplace#precheck).

---
## 2025-10-03

### Feature

Cloud SQL for PostgreSQL now supports PostgreSQL version 18 in [Preview](https://cloud.google.com/products#product-launch-stages).

PostgreSQL 18 is a newly supported version. We strongly recommend that you review the changes in the release and validate the readiness of your instance thoroughly prior to upgrading your instance to this version.

The following information applies to flags and extensions for PostgreSQL 18:

**Flags**

The following new flags are available for PostgreSQL 18 only:

* `autovacuum_vacuum_max_threshold`
* `autovacuum_worker_slots`
* `enable_distinct_reordering`
* `enable_self_join_elimitation`
* `io_max_concurrency`
* `io_method`
* `io_workers`
* `log_lock_failures`
* `max_active_replecation_origins`
* `track_cost_delay_timing`
* `vacuum_max_eager_freeze_failure_rate`
* `vacuum_truncate`

For more information, see [Configure database flags](https://docs.cloud.google.com/sql/docs/postgres/flags).

**Extensions**

The following extensions aren't available for PostgreSQL 18:

* `pgRouting`
* `plpgsql_check`
* `pg_hint_plan`
* `pgrouting`
* `anonymizer`
* `pg_wait_sampling`
* `tds_fdw`

For more information, see [Configure PostgreSQL extensions](https://docs.cloud.google.com/sql/docs/postgres/extensions).

To create a new instance using PostgreSQL 18, see [Create instances](https://docs.cloud.google.com/sql/docs/postgres/create-instance).

---
## 2025-09-29

### Feature

You can now [use Gemini's capabilities to fix errors in a query within Cloud SQL Studio](https://cloud.google.com/sql/docs/postgres/write-sql-gemini#fix-query) ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2025-09-25

### Feature

Cloud SQL Managed Connection Pooling is now generally available ([GA](https://cloud.google.com/products#product-launch-stages)). Managed Connection Pooling lets you scale your workloads by optimizing resource utilization for Cloud SQL instances using pooling. You can now also use [IAM authentication](https://cloud.google.com/sql/docs/postgres/iam-authentication) to secure connections when using Managed Connection Pooling.

For more information, see [Managed Connection Pooling overview](https://cloud.google.com/sql/docs/postgres/managed-connection-pooling).

---
## 2025-09-23

### Feature

You can now provision, manage and query your databases using the dedicated Gemini CLI extension for Cloud SQL for PostgreSQL. The extension provides full lifecycle control of your database—from provisioning instances, to exploring schemas and troubleshooting issues—from your command-line interface.

For more information, see [Use Cloud SQL for PostgreSQL with MCP, Gemini CLI, and other agents](https://cloud.google.com/sql/docs/postgres/pre-built-tools-with-mcp-toolbox).

### Feature

You can now retain point-in-time recovery (PITR) logs for an instance after its deletion for a specified retention period. These logs can be used to restore the deleted instance to a specific point in time. For more information, see [Restore a deleted instance using PITR](https://cloud.google.com/sql/docs/postgres/backup-recovery/restore#deleted-instance).

---
## 2025-09-17

### Feature

The rollout of the following minor version upgrades is complete:

**Minor versions**

* 13.21 is upgraded to 13.22.
* 14.18 is upgraded to 14.19.
* 15.13 is upgraded to 15.14.
* 16.9 is upgraded to 16.10.
* 17.5 is upgraded to 17.6.

Cloud SQL for PostgreSQL adds support for the following extensions:

**Extensions**

* `plpgsql_check 2.8` is available for PostgreSQL version 14 and later.
* `roaringbitmap 0.5` is available for PostgreSQL version 12 and later.

To use these minor versions and the new extensions, update your instance to `[PostgreSQL version].R20250727.00_23`.

If you use a maintenance window, then the updates to the minor, extension, and plugin versions happen according to the timeframe that you set in the window. Otherwise, the updates occur within the next few weeks.

For more information on checking your maintenance version, see [Self-service maintenance](https://cloud.google.com/sql/docs/postgres/self-service-maintenance). To find your maintenance window or to manage maintenance updates, see [Find and set maintenance windows](https://cloud.google.com/sql/docs/postgres/set-maintenance-window).

---
## 2025-09-12

### Feature

If a specific active query is blocked or running much longer than expected, it can block other dependent queries. Cloud SQL for PostgreSQL offers an optional feature that lets you terminate specific long-running or blocked active queries.

For more information, see [Blocked active queries (Preview)](https://cloud.google.com/sql/docs/postgres/monitor-active-queries#blocked-active-queries).

---
## 2025-09-09

### Feature

The rollout of the following extension versions is complete:

**Extensions and plugins**

* `pg_ivm` is upgraded from 1.9 to 1.11.
* `pg_background` is upgraded from 1.2 to 1.3.
* `google_ml_integration` is upgraded from 1.4.2 to 1.4.3.

To use these versions of the extensions, update your instance to [`PostgreSQL version].R20250727.00_14`.
If you use a maintenance window, then the updates to the minor, extension, and plugin versions happen according to the timeframe that you set in the window. Otherwise, the updates occur within the next few weeks.

For more information on checking your maintenance version, see [Self-service maintenance](https://cloud.google.com/sql/docs/postgres/self-service-maintenance). To find your maintenance window or to manage maintenance updates, see [Find and set maintenance windows](https://cloud.google.com/sql/docs/postgres/set-maintenance-window).

---
## 2025-09-08

### Feature

Cloud SQL read pools are now generally available and provide operational simplicity and scaling for your read workloads.

Read pools provide a single endpoint in front of up to 20 read pool nodes and automatically load balance traffic.

You can scale your read pool in several ways:

* **Scale in or out**: scale load balancing capacity horizontally by modifying the number of read pool nodes in the read pool. Each read pool supports up to 20 read pool nodes.
* **Scale up or down**: scale load balancing capacity vertically by modifying the machine type associated with a read pool node. Once defined, configuration is uniformly applied across each read pool node in the read pool.

For more information, see
[About read pools](https://cloud.google.com/sql/docs/postgres/about-read-pools).

### Feature

You can have Cloud SQL create a [Private Service Connect](https://cloud.google.com/sql/docs/postgres/about-private-service-connect#psc-endpoint) endpoint automatically. You can use this endpoint to access Cloud SQL instances through a VPC network. For more information, see [Create a Private Service Connect endpoint automatically](https://cloud.google.com/sql/docs/postgres/configure-private-service-connect#create-endpoint-automatically).

This feature is now generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

---
## 2025-09-04

### Changed

The release note on [August 13, 2025](https://cloud.google.com/sql/docs/postgres/release-notes#August_13_2025) regarding Private Service Connect (PSC) outbound connectivity has been updated.

PSC outbound connectivity is required for [homogeneous migrations](https://cloud.google.com/database-migration/docs/homogeneous-migrations) to PSC-enabled Cloud SQL instances using [Database Migration Service](https://cloud.google.com/database-migration/docs). For more information, see [PSC outbound connections](https://cloud.google.com/sql/docs/postgres/about-private-service-connect#psc-outbound).

---
## 2025-09-03

### Feature

You can now enable your instance to take a final backup at instance deletion and define its retention period by setting the final backup [instance setting](https://cloud.google.com/sql/docs/postgres/instance-settings).

You can also create a [custom organization policy](https://cloud.google.com/sql/docs/postgres/org-policy/custom-org-policy) to define final backup instance settings.
For more information, see [Final backup](https://cloud.google.com/sql/docs/postgres/backup-recovery/backups#final-backup).

---
## 2025-08-21

### Feature

You can save and manage SQL queries in Cloud SQL Studio. This feature is in [Preview](https://cloud.google.com/products#product-launch-stages). For more information, see [Saved queries overview](https://cloud.google.com/sql/docs/postgres/saved-queries).

---
## 2025-08-15

### Feature

Now you can use [Private Service Connect backends](https://cloud.google.com/sql/docs/postgres/about-private-service-connect#psc-backend), as an alternative to Private Service Connect endpoints, to access Cloud SQL instances.

### Feature

Now you can create an IPv6 endpoint for Private Service Connect (PSC) connections. For more information, see [Connect to an instance using Private Service Connect](https://cloud.google.com/sql/docs/postgres/configure-private-service-connect#create-psc-endpoint).

### Deprecated

You can no longer set a deny maintenance period for instances that are running a maintenance version older than 12 months. To update your instance, [perform self-service maintenance](https://cloud.google.com/sql/docs/postgres/self-service-maintenance) or wait until the [next maintenance window](https://cloud.google.com/sql/docs/postgres/set-maintenance-window#find-maintenance-api) to update your instance automatically. For more information about maintenance, see [Maintenance updates on Cloud SQL instances](https://cloud.google.com/sql/docs/postgres/maintenance).

---
## 2025-08-13

### Feature

Cloud SQL now supports Private Service Connect (PSC) outbound connectivity. With PSC outbound connectivity, you can attach a PSC interface to your existing Cloud SQL PSC-enabled instances to allow your instances to make outbound connections to your network. This is required for [homogeneous migrations](https://cloud.google.com/database-migration/docs/homogeneous-migrations) to PSC-enabled Cloud SQL instances using [Database Migration Service](https://cloud.google.com/database-migration/docs). For more information, see [PSC outbound connections](https://cloud.google.com/sql/docs/postgres/about-private-service-connect#psc-outbound).

---
## 2025-08-07

### Changed

Cloud SQL for Enterprise Plus edition supports quality enhancements for [AI-assisted troubleshooting](https://cloud.google.com/sql/docs/postgres/observe-troubleshoot-with-ai). With AI-assisted troubleshooting, you can resolve complex database performance issues like [slow queries](https://cloud.google.com/sql/docs/postgres/troubleshoot-slow-queries) and [high load](https://cloud.google.com/sql/docs/postgres/troubleshoot-high-database-load) for your instances in a guided manner. To use AI-assisted troubleshooting, you need [Gemini Cloud Assist](https://cloud.google.com/gemini/docs/cloud-assist/overview) and [query insights](https://cloud.google.com/sql/docs/postgres/using-query-insights#enable-insights) for Enterprise Plus edition.

---
## 2025-08-04

### Issue

PostgreSQL has identified a [bug](https://www.postgresql.org/message-id/flat/680bdaf6-f7d1-4536-b580-05c2760c67c6%40deepbluecap.com) in [PostgreSQL's May 8, 2025 release](https://www.postgresql.org/about/news/postgresql-175-169-1513-1418-and-1321-released-3072/) that is causing logical replication to halt. Cloud SQL for PostgreSQL released `[PostgreSQL version].R20250302.00_19` on [May 22, 2025](https://cloud.google.com/sql/docs/postgres/release-notes#May_22_2025), which is impacted by this bug.

If you use logical replication with your Cloud SQL for PostgreSQL instances, then we recommend that you don't update your instances to this version or any self-service maintenance version released after May 22, 2025, due to this PostgreSQL bug. We also recommend not performing a [major version upgrade](https://cloud.google.com/sql/docs/postgres/upgrade-major-db-version-inplace) on your instances, since it adopts the latest self-service maintenance version.

We expect a fix for this issue in the next automatically-scheduled maintenance. For more information about this bug, see [Logical replication 'invalid memory alloc request size 1585837200' after upgrading to 17.5](https://www.postgresql.org/message-id/flat/680bdaf6-f7d1-4536-b580-05c2760c67c6%40deepbluecap.com).

---
## 2025-07-31

### Feature

Cloud SQL now offers two options of backup services to manage your instance's backups:

* **Enhanced backups** ([Preview](https://cloud.google.com/products?#product-launch-stages)): backups are managed and stored in a centralized backup management project that leverages the [Backup and DR service](https://cloud.google.com/backup-disaster-recovery), and provides enforced retention, granular scheduling, and longer retention.
* **Standard backups** (existing option): backups are created, managed, and stored in the same project as your Cloud SQL instances.

You can choose between these options based on your instance's requirements and needs. Although instances can't use both backup options at the same time, Cloud SQL gives you the ability to switch between these backup options as necessary.

For more information about the available options and their limitations, see [Backup options](https://cloud.google.com/sql/docs/postgres/backup-recovery/backups#backup-options).

---
## 2025-07-02

### Feature

The write endpoint feature for Cloud SQL Enterprise Plus edition instances is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA). This endpoint is a global domain name service (DNS) name and resolves to the IP address of the current primary Cloud SQL instance that's enabled with private services access.

By using a write endpoint, you can avoid having to make application connection changes after performing a switchover or replica failover operation to test or mitigate a region failure.

For more information, see [Connect to an instance using a write endpoint](https://cloud.google.com/sql/docs/postgres/connect-to-instance-using-write-endpoint).

---
## 2025-07-01

### Feature

The write endpoint feature for Cloud SQL Enterprise Plus edition instances is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA). This endpoint is a global domain name service (DNS) name and resolves to the IP address of the current primary Cloud SQL instance that's enabled with private services access.

By using a write endpoint, you can avoid having to make application connection changes after performing a switchover or replica failover operation to test or mitigate a regional failure.

For more information, see [Connect to an instance using a write endpoint](https://cloud.google.com/sql/docs/postgres/connect-to-instance-using-write-endpoint).

---
