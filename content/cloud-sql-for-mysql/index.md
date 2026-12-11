# Cloud SQL for MySQL

## 2026-12-04

### Feature

You can now migrate your external MySQL 8.4 databases into Cloud SQL for MySQL
by using Percona XtraBackup physical files.

For more information, see [Migrate to Cloud SQL from an XtraBackup physical file](https://docs.cloud.google.com/sql/docs/mysql/migrate-xtrabackup-physical-file).

---
## 2026-12-01

### Change

Cloud SQL for MySQL 9.7.2 is upgraded to MySQL 9.7.4. For more information, see
the [MySQL 9.7.4 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/9.7/en/news-9-7-4.html)
and [Cloud SQL database versions](https://docs.cloud.google.com/sql/docs/mysql/db-versions).

### Change

Cloud SQL for MySQL 8.4.11 is upgraded to MySQL 8.4.13. For more information,
see the [MySQL 8.4.13 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-13.html)
and [Cloud SQL database versions](https://docs.cloud.google.com/sql/docs/mysql/db-versions).

---
## 2026-11-17

### Feature

Blue-green deployments for Cloud SQL for MySQL are
[generally available](https://cloud.google.com/products#product-launch-stages).

Blue-green deployments let you update databases—such as performing major
version upgrades from MySQL 8.0 to 8.4 and staging hardware or configuration
modifications in a green staging environment—while minimizing downtime.
You can create and manage blue-green deployments using the Google Cloud console,
the gcloud CLI, the Cloud SQL Admin API, or Terraform.

For more information, see [About blue-green deployments in
Cloud SQL](https://docs.cloud.google.com/sql/docs/mysql/about-blue-green-deployments).

---
## 2026-11-16

### Feature

When you enable the [Knowledge Catalog (formerly Dataplex Universal Catalog)](https://docs.cloud.google.com/sql/docs/mysql/dataplex-catalog-integration)
integration on an eligible Cloud SQL for MySQL instance created before April 18,
2026 where the integration is currently turned off, the instance now syncs schema
and metadata updates to Knowledge Catalog in near real-time instead of once a day.
Instances created on or after April 18, 2026 have near real-time sync enabled by
default.

This feature is available for instances running MySQL version 8.0 or later on the
[new network architecture](https://docs.cloud.google.com/sql/docs/mysql/upgrade-cloud-sql-instance-new-network-architecture#overview).
If Knowledge Catalog integration is already enabled on the instance with
once a day updates, you can [deactivate](https://docs.cloud.google.com/sql/docs/mysql/dataplex-catalog-integration#deactivate-dataplex-catalog)
and re-enable the integration to switch to near real-time updates.

For more information, see
[Enable the integration of Knowledge Catalog on an existing Cloud SQL instance](https://docs.cloud.google.com/sql/docs/mysql/dataplex-catalog-integration#enable-dataplex-catalog).

---
## 2026-11-09

### Feature

The [C4D machine series](https://docs.cloud.google.com/sql/docs/mysql/machine-series-overview#c4d) is
available for Cloud SQL for MySQL Enterprise Plus instances in the following
regions:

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
## 2026-10-30

### Announcement

Starting November 1, 2026, at 02:00 a.m. local time, unpatched Cloud SQL for MySQL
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
  in Cloud SQL for MySQL [maintenance release `*.R20260726.00_36` or later](https://docs.cloud.google.com/sql/docs/mysql/maintenance-changelog).

  For more information, see
  [Perform self-service maintenance](https://docs.cloud.google.com/sql/docs/mysql/self-service-maintenance).
* **Database configuration stopgap:** If your organization can't
  restart instances before November 1, 2026, then you can set the time zone
  for your database session without causing downtime for your instance. Set
  the `default_time_zone` flag for the database session to your target fixed
  numeric offset (for example, `'-06:00'` for Alberta, `'-07:00'` for British
  Columbia, or `'-05:00'` for Manitoba).

  For more information about configuring database flags, see
  [Configure database flags](https://docs.cloud.google.com/sql/docs/mysql/flags).

---
## 2026-10-28

### Feature

[Managed replica indexes](https://docs.cloud.google.com/sql/docs/mysql/replication/read-replica-indexes#managed-replica-indexes)
for Cloud SQL for MySQL are generally available
([GA](https://cloud.google.com/products#product-launch-stages)). This feature
lets you automatically retain and restore secondary indexes on read replica
instances when Cloud SQL re-creates a replica.

Previously, re-creating a read replica deleted custom secondary indexes because
primary backups don't have replica-only index definitions. With managed replica
indexes, Cloud SQL tracks secondary index metadata on the primary instance,
replicates this metadata to read replicas, and automatically rebuilds secondary
indexes after replica re-creation.

Managed replica indexes are supported on instances that are
running Cloud SQL for MySQL 8.0 or later,
Cloud SQL Enterprise edition or Cloud SQL Enterprise Plus edition,
and maintenance version `R20260726.00_05` or later.

For more information, see
[Read replica indexes overview](https://docs.cloud.google.com/sql/docs/mysql/replication/read-replica-indexes)
and
[Create and manage read replica indexes](https://docs.cloud.google.com/sql/docs/mysql/replication/create-manage-read-replica-indexes).

---
## 2026-10-23

### Security

In response to [GCP-2026-071](https://docs.cloud.google.com/support/bulletins#gcp-2026-071), Google is
updating Cloud SQL's managed components. No manual updates to the certificate
store are required for Cloud SQL-managed instances. The fix is shipping in a
new maintenance version that will be applied during
[scheduled maintenance](https://docs.cloud.google.com/sql/docs/mysql/maintenance). You can also apply the
fix by [performing self-service
maintenance](https://docs.cloud.google.com/sql/docs/mysql/self-service-maintenance). An announcement will
be published when the self-service maintenance fix is available.

**What should I do?**

* If you use the Cloud SQL Auth Proxy, then upgrade the Cloud SQL Auth Proxy to
  [2.26.3 or later](https://docs.cloud.google.com/sql/docs/mysql/sql-proxy#install) and the Cloud SQL Proxy
  Operator to [1.8.4 or later](https://docs.cloud.google.com/sql/docs/mysql/connect-proxy-operator). If you
  run the standalone proxy binary, then also update the host's certificate
  authority (CA) certificates.
* If you use a Cloud SQL Language Connector, then update the language runtime
  and operating system CA certificates used with the
  [Cloud SQL Language Connector](https://docs.cloud.google.com/sql/docs/mysql/connect-connectors) (for
  example, Go 1.26.10 or 1.27.3 or later, certifi 2026.10.19 or later).
* If you're using the gcloud CLI to install the Cloud SQL Auth Proxy, then
  update the gcloud CLI to [590.0.1](https://docs.cloud.google.com/sdk/gcloud#download_and_install_the).

---
## 2026-10-14

### Issue

When you enable the [Knowledge Catalog (formerly Dataplex Universal Catalog)](https://docs.cloud.google.com/sql/docs/mysql/dataplex-catalog-integration)
integration on a Cloud SQL for MySQL instance created before April 18, 2026,
the integration defaults to once a day instead of near real-time.

Near real-time updates upon Knowledge Catalog enablement aren't yet available for
all existing instances. A new announcement will be published when this feature
becomes available.

---
## 2026-10-13

### Feature

[Private Service Connect](https://docs.cloud.google.com/sql/docs/mysql/about-private-service-connect) is now
the default private IP connectivity option when you create a Cloud SQL for MySQL
instance in a new Google Cloud project. Private Service Connect lets you connect
to your instance from multiple Virtual Private Cloud (VPC) networks across
different groups, projects, or organizations, and supports automatic endpoint
and DNS record provisioning. When you configure private IP for an instance, you
can still choose to use private services access or both connectivity options.

For more information, see [Private IP configuration options](https://docs.cloud.google.com/sql/docs/mysql/private-ip) and
[Configure Private Service Connect](https://docs.cloud.google.com/sql/docs/mysql/configure-private-service-connect).

---
## 2026-10-10

### Change

MySQL 8.0.46 is now the
[default minor version](https://docs.cloud.google.com/sql/docs/mysql/db-versions#database-version-support)
for Cloud SQL for MySQL 8.0.

For more information about minor version support in Cloud SQL for MySQL,
see [MySQL 8.0](https://docs.cloud.google.com/sql/docs/mysql/db-versions#mysql-8.0).

---
## 2026-10-09

### Feature

**Note:** Near real-time sync upon Knowledge Catalog (KC) enablement isn't available for existing instances created before April 18, 2026. For more information, see the [release note from October 14, 2026](#October_14_2026).

When you enable [Knowledge Catalog (formerly Dataplex Universal Catalog)](https://docs.cloud.google.com/sql/docs/mysql/dataplex-catalog-integration)
integration on an eligible Cloud SQL for MySQL instance created before April 18,
2026 where the integration is currently turned off, the instance now syncs schema
and metadata updates to Knowledge Catalog in near real-time instead of once a day
(instances created on or after April 18, 2026 have near real-time sync enabled by
default).

This feature is available for instances running MySQL version 8.0 or later on the
[new network architecture](https://docs.cloud.google.com/sql/docs/mysql/upgrade-cloud-sql-instance-new-network-architecture#overview).
If Knowledge Catalog integration is already enabled on the instance with
once-a-day updates, you can [deactivate](https://docs.cloud.google.com/sql/docs/mysql/dataplex-catalog-integration#deactivate-dataplex-catalog)
and re-enable the integration to switch to near real-time updates.

For more information, see
[Enable the integration of Knowledge Catalog on an existing Cloud SQL instance](https://docs.cloud.google.com/sql/docs/mysql/dataplex-catalog-integration#enable-dataplex-catalog).

---
## 2026-10-08

### Feature

Cloud SQL for MySQL now supports the
`innodb_cloudsql_managed_buffer_pool_tuneup_pct` database flag.

Managed buffer pool automatically adjusts the InnoDB buffer pool size to reduce
out-of-memory events. When instance memory usage remains at or below 70% for 10
minutes or longer after prior reductions, Cloud SQL increases the buffer pool
size. You can now use the `innodb_cloudsql_managed_buffer_pool_tuneup_pct` flag
to change this 70% threshold to a different percentage. Increase the threshold
to restore the InnoDB buffer pool size when baseline usage exceeds 70%, or
decrease it to preserve additional RAM allocation for memory spikes.

This flag requires the Cloud SQL maintenance version
[*MYSQL\_VERSION*.R20260726.00\_05](https://docs.cloud.google.com/sql/docs/mysql/maintenance-changelog)
or later. For more information, see [Enable managed buffer
pool](https://docs.cloud.google.com/sql/docs/mysql/optimize-high-memory-usage#enable-managed-buffer-pool).

### Feature

Cloud SQL for MySQL supports blue-green deployments
([Preview](https://cloud.google.com/products#product-launch-stages)).

Blue-green deployments let you update databases—such as performing major
version upgrades from MySQL 8.0 to 8.4 and staging hardware or configuration
modifications—while minimizing downtime. During a blue-green deployment,
Cloud SQL creates a separate staging environment (green) that mirrors your
existing production environment (blue) and maintains continuous logical
replication from blue to green. You can test application compatibility and
performance on the green environment without affecting production traffic, and
then trigger a switchover to the green environment with minimal application
downtime.

For more information, see [About blue-green deployments in
Cloud SQL](https://docs.cloud.google.com/sql/docs/mysql/about-blue-green-deployments).

---
## 2026-10-06

### Change

Cloud SQL for MySQL now supports up to 100,000 concurrent connections for
Private Service Connect enabled instances created on or after September 30, 2026
with 16 or more vCPUs.

For more information, see [Configure Private Service Connect](https://docs.cloud.google.com/sql/docs/mysql/configure-private-service-connect#limitations).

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

For more information, see
[Cloud SQL roles](https://docs.cloud.google.com/sql/docs/mysql/iam-roles).

### Change

Cloud SQL for MySQL 9.7.1 is upgraded to MySQL 9.7.2. For more information, see
the [MySQL 9.7.2 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/9.7/en/news-9-7-2.html)
and [Cloud SQL database versions](https://docs.cloud.google.com/sql/docs/mysql/db-versions).

### Change

Cloud SQL for MySQL 8.4.10 is upgraded to MySQL 8.4.11. For more information,
see the [MySQL 8.4.11 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-11.html)
and [Cloud SQL database versions](https://docs.cloud.google.com/sql/docs/mysql/db-versions).

---
## 2026-09-21

### Feature

The [C4 machine series](https://docs.cloud.google.com/sql/docs/mysql/machine-series-overview.md#c4)
is available for Cloud SQL for MySQL Enterprise Plus instances in the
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

Cloud SQL for MySQL now automatically enables point-in-time recovery (PITR) in
a separate, asynchronous operation after disaster recovery (DR) switchover and
replica failover operations complete. Because PITR enablement no longer blocks
switchover and replica failover, these operations complete faster, helping you
reduce your recovery time.

For more information, see [Use advanced disaster recovery (DR)](https://docs.cloud.google.com/sql/docs/mysql/use-advanced-disaster-recovery).

---
## 2026-09-10

### Breaking

Appending `sqlcommenter` tags using the `sql_commenter_enabled` parameter when
executing SQL queries on a Cloud SQL remote MCP server is temporarily disabled.

For more information, see [sqlcommenter tags](https://docs.cloud.google.com/sql/docs/mysql/use-cloudsql-mcp#sqlcommenter).

---
## 2026-09-08

### Feature

[Regional endpoints (REP)](https://docs.cloud.google.com/sql/docs/mysql/admin-api/rep)
are now generally available
([GA](https://cloud.google.com/products#product-launch-stages))
for the Cloud SQL for MySQL Admin API.

Regional endpoints let you interact with Cloud SQL for MySQL instances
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

The [C4 machine series](https://docs.cloud.google.com/sql/docs/mysql/machine-series-overview.md#c4)
is now available for Cloud SQL for MySQL Enterprise Plus instances in the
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
[Upgrade in place](https://docs.cloud.google.com/sql/docs/mysql/upgrade-in-place).

---
## 2026-09-02

### Feature

Cloud SQL supports Workforce Identity Federation authentication. This lets you
authenticate to your Cloud SQL instance using identities from an external
identity provider such as Microsoft Active Directory or Okta. For more
information, see [Workforce Identity Federation
authentication](https://docs.cloud.google.com/sql/docs/mysql/workforce-authentication).

---
## 2026-08-27

### Feature

Cloud SQL now makes it easier to configure [Private Service Connect](https://docs.cloud.google.com/sql/docs/mysql/about-private-service-connect) for your
Cloud SQL instance. When you create an
instance that's enabled with
Private Service Connect, you can choose to automatically create
the service connection policy and endpoint in the VPC network
that you want to use with Private Service Connect.

For more information, see [Configure Private Service Connect](https://docs.cloud.google.com/sql/docs/mysql/configure-private-service-connect).

---
## 2026-08-13

### Feature

[Cloud SQL for MySQL 9.7](https://docs.cloud.google.com/sql/docs/mysql/db-versions) is generally available
([GA](https://cloud.google.com/products#product-launch-stages)).

For more information about the differences between MySQL 9.7 and previous
versions, review the [MySQL 9.7 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/9.7/en/).

By default, if you specify MySQL 9.7 as the version when you create a Cloud SQL
instance (either primary or replica) using the gcloud CLI, the Google Cloud
console, or the REST API, then the Cloud SQL edition is Cloud SQL Enterprise Plus
edition.

This release introduces support for key MySQL 9.7 capabilities, including:

* [**Vector search**](https://docs.cloud.google.com/sql/docs/mysql/vector-search#version-differences): support
  for the community-standard vector storage format
  combined with advanced approximate nearest neighbor (ANN) vector
  indexing in Cloud SQL.
* [**Hypergraph optimizer**](https://blogs.oracle.com/mysql/the-hypergraph-optimizer-is-now-available-in-mysql-9-7-community-edition):
  an alternative join-planning framework designed for
  complex, multi-table queries. You can enable the hypergraph optimizer using an
  [optimizer switch](https://dev.mysql.com/doc/refman/9.7/en/switchable-optimizations.html).
* [**JSON Duality Views**](https://dev.mysql.com/doc/refman/9.7/en/json-duality-views.html):
  a feature that bridges relational SQL and hierarchical
  JSON document models to interact with the same underlying data.
* **Upgrade and migration paths**: support for [in-place major version upgrade](https://docs.cloud.google.com/sql/docs/mysql/upgrade-major-db-version-inplace)
  from Cloud SQL for MySQL 8.4 and
  [migrations from MySQL 8.4 using the Database Migration Service (DMS)](https://docs.cloud.google.com/database-migration/docs/mysql/migration-src-and-dest#cross-version-support).

**Note:** The legacy `mysql_native_password` authentication plugin is no longer
supported starting in Cloud SQL for MySQL 9.7. You must update all clients that
use built-in authentication user accounts to use the `caching_sha2_password` plugin
instead. For more information, see [MySQL authentication](https://docs.cloud.google.com/sql/docs/mysql/features#mysql-authentication).

### Flag updates for MySQL 9.7

Additionally, this release introduces several database flag changes.

| MySQL database flag | Action | Details |
| --- | --- | --- |
| `activate_mandatory_roles` | Added / Supported | Exposes mandatory roles configuration. Default is ON. |
| `innodb_native_foreign_keys` | Added / Supported | Exposes SQL layer foreign key handling configuration. |
| `table_open_cache_triggers` | Added / Supported | Configures trigger cache size limits. |
| `connection_memory_status_limit` | Added / Supported | Sets limit configurations on connection memory. |
| `global_connection_memory_status_limit` | Added / Supported | Sets global limit configurations on connection memory. |
| `performance_schema_max_logger_classes` | Added / Supported | Sets limits for performance schema logger classes. |
| `caching_sha2_password_proxy_users` | Added / Supported | Configures proxy users support for caching SHA-2. |
| `caching_sha2_password_enforce_storage_format` | Added / Supported | Enforces storage format rules for caching SHA-2. |
| `caching_sha2_password_storage_format` | Added / Supported | Sets storage format defaults for caching SHA-2. |
| `innodb_log_file_size` | Removed | Flag not supported in MySQL 9.7 and later. |
| `innodb_log_files_in_group` | Removed | Flag not supported in MySQL 9.7 and later. |
| `innodb_undo_tablespaces` | Removed | Flag not supported in MySQL 9.7 and later. |
| `mysql_native_password_proxy_users` | Removed | Flag not supported in MySQL 9.7 and later. |
| `replica_parallel_type` | Removed | Flag not supported in MySQL 9.7 and later. |
| `slave_parallel_type` | Removed | Flag not supported in MySQL 9.7 and later. |
| `temptable_use_mmap` | Removed | Flag not supported in MySQL 9.7 and later. |

For more information about MySQL database flags, see [Configure database flags](https://docs.cloud.google.com/sql/docs/mysql/flags).

---
## 2026-08-11

### Feature

The Cloud SQL remote MCP server now supports specialized endpoint URLs (toolsets) for `/readonly`, `/instance_manage`, and `/query_execution`. Specialized toolset URLs let you restrict the set of exposed MCP tools based on your security and workflow requirements.

For more information, see [Available toolsets](https://docs.cloud.google.com/sql/docs/mysql/use-cloudsql-mcp#available-toolsets).

### Feature

You can now use the `create_instance` tool in the Cloud SQL remote MCP server to provision free trial instances for testing and development by setting the `free_trial` parameter to `true`.

For more information, see [Create a free trial instance](https://docs.cloud.google.com/sql/docs/mysql/use-cloudsql-mcp#create-free-trial).

### Feature

When executing SQL queries using the `execute_sql` or `execute_sql_readonly` tool, setting the `sql_commenter_enabled` parameter to `true` automatically appends sqlcommenter tags (`mcp.tool`, `mcp.server`, `user.identity`, `mcp.client`) to SQL statements for enhanced database observability.

For more information, see [sqlcommenter tags](https://docs.cloud.google.com/sql/docs/mysql/use-cloudsql-mcp#sqlcommenter).

---
## 2026-08-05

### Feature

Performance capture for Cloud SQL for MySQL is now generally available
([GA](https://cloud.google.com/products#product-launch-stages)).
Performance capture lets you take a point-in-time snapshot of your database and
operating system metrics automatically and route them to Cloud Logging for
root-cause analysis.

With the GA release, you can configure custom thresholds that
[end long-running transactions automatically](https://docs.cloud.google.com/sql/docs/mysql/configure-performance-capture#end-transactions)
before they slow down your database. In addition,
the GA release includes six additional performance capture triggers:

* High CPU utilization
* High memory usage
* High temporary files usage
* History list length
* Semaphore waits
* Transaction lock waits

For more information, see [Cloud SQL performance capture overview](https://docs.cloud.google.com/sql/docs/mysql/performance-capture).

---
## 2026-08-04

### Feature

[DNS automation](https://docs.cloud.google.com/sql/docs/mysql/configure-dns#dns-auto)
is now generally available ([GA](https://cloud.google.com/products#product-launch-stages))
on Cloud SQL instances where Private Service Connect is enabled.

You can use DNS automation to provision and manage per-instance DNS records
automatically. On Enterprise Plus edition instances where DNS automation is
enabled, you can also enable a global write endpoint DNS that automatically
resolves to your current primary instance.

### Feature

Cloud SQL for MySQL supports [resource groups](https://dev.mysql.com/doc/refman/8.0/en/resource-groups.html).
MySQL resource groups let you manage resource allocation for different workloads
on your Cloud SQL for MySQL instance. By using resource groups, you can prevent
less important workloads from consuming excessive CPU or memory resources.

To use MySQL resource groups, you must have maintenance version
[*MYSQL\_VERSION*.R20260320.00\_20](https://docs.cloud.google.com/sql/docs/mysql/maintenance-changelog)
or later installed on your instance.

For more information, see [Manage CPU allocation with MySQL resource groups](https://docs.cloud.google.com/sql/docs/mysql/resource-groups).

---
## 2026-08-03

### Change

You can change the backup plan for your
[Cloud SQL enhanced backups](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/manage-enhanced-backups)
without first removing the existing plan.
For more information, see
[Change your instance's associated backup plan](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/manage-enhanced-backups#change-plan).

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

For more information, see [Allowed Private Service Connect projects](https://docs.cloud.google.com/sql/docs/mysql/about-private-service-connect#allowed-psc-projects).

### Feature

QueryData adds support for parameterized secure views (PSVs) to help secure
applications that use natural language queries. For more information, see [Secure
and control access to application data](https://docs.cloud.google.com/gemini/data-agents/querydata/sql-mysql/secure-app-data-parameterized-secure-views-qd).

This feature is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-07-29

### Feature

Cloud SQL for MySQL now supports significantly faster re-encryption of
instances and replicas protected by customer-managed encryption keys (CMEKs),
and re-encryption now completes with zero downtime. The steps to re-encrypt your
instances and replicas are unchanged, but the operation now re-encrypts the
underlying disks in-place, without creating re-encryption backups.

For more information, see [Re-encrypt an existing CMEK-enabled instance or
replica](https://docs.cloud.google.com/sql/docs/mysql/configure-cmek#reencrypt).

---
## 2026-07-20

### Feature

Cloud SQL for MySQL now supports authentication via Secret Manager when executing SQL statements using the Data API (`executeSql`). You can store your database password in a regional secret in Secret Manager and pass the secret version resource name in your API request.

For more information, see [Execute SQL statements on a Cloud SQL instance](https://docs.cloud.google.com/sql/docs/mysql/executesql-instance#configure-db-user).

---
## 2026-07-16

### Change

Cloud SQL for MySQL 8.4.8 is upgraded to MySQL 8.4.10. For more information, see
the [MySQL 8.4.10 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-10.html)
and [Cloud SQL database versions](https://docs.cloud.google.com/sql/docs/mysql/db-versions).

---
## 2026-07-13

### Feature

You can now create and query parameterized secure views in Cloud SQL for MySQL.
Parameterized secure views let you create MySQL views in your MySQL database
that reference session variables for managing data access. By using a
parameterized secure view, you can create a single view that is flexible enough
to accommodate multiple queries across a predefined range of data without
being required to create multiple static view definitions for different users.

To use parameterized secure views, you're required to have Cloud SQL for
MySQL 8.0.43 or later and
[maintenance version R20260320.00\_20 or later](https://docs.cloud.google.com/sql/docs/mysql/maintenance-changelog)
installed on your instance.

For more information, see [Parameterized secure views in Cloud SQL](https://docs.cloud.google.com/sql/docs/mysql/parameterized-secure-views).
This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-06-29

### Feature

MySQL 8.0.45 is now the [default minor version](https://docs.cloud.google.com/sql/docs/mysql/db-versions#database-version-support) for Cloud SQL for MySQL 8.0.

For more information about minor version support in Cloud SQL for MySQL,
see [MySQL 8.0](https://docs.cloud.google.com/sql/docs/mysql/db-versions#mysql-8.0).

---
## 2026-06-25

### Feature

You can now assess the upgrade readiness of your Cloud SQL for MySQL
instances before a major version upgrade by running a precheck.
This precheck analyzes your instance for version incompatibilities and
lists any issues that need to be fixed prior to your upgrade.
For more information, see
[Assess upgrade readiness for your instance](https://docs.cloud.google.com/sql/docs/mysql/upgrade-major-db-version-inplace#precheck).

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-06-24

### Change

Cloud SQL now supports Private Service Connect outbound connectivity on the
following additional types of instances:

* Read replica instances.
* Instances that use advanced disaster recovery features such as switchover and
  failover operations.

For more information about Private Service Connect outbound connectivity see
[About Private Service Connect](https://docs.cloud.google.com/sql/docs/mysql/about-private-service-connect#psc-outbound).

---
## 2026-06-22

### Feature

Customer-managed encryption key (CMEK) support for Cloud SQL enhanced backups is
generally available. You can protect your CMEK-enabled Cloud SQL instances
using Google Cloud Backup and DR Service.

For more information, see [Choose your backup
option](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/backup-options).

---
## 2026-06-19

### Change

When you [migrate from Percona XtraBackup physical file to Cloud SQL for MySQL](https://docs.cloud.google.com/sql/docs/mysql/migrate-xtrabackup-physical-file),
you can now specify multiple data files in the `innodb_data_file_path`
parameter of your external server configuration. Also, you are no longer
required to use the default name for your data files.

### Change

Cloud SQL for MySQL now supports multiple system tablespace files, allowing
[system tablespace size](https://docs.cloud.google.com/sql/docs/quotas#table_limit) to grow larger than 16TB.

---
## 2026-06-18

### Feature

Cloud SQL for MySQL now supports minor version
[8.0.46](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-46.html).
To upgrade your existing instance to the new minor version, see
[Upgrade the database minor version](https://docs.cloud.google.com/sql/docs/mysql/upgrade-minor-db-version#manual-upgrade).

---
## 2026-06-15

### Feature

You can publish a [Cloud SQL for MySQL conversational analytics agent in Gemini Enterprise](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics/sql-mysql/create-data-agents#publish-agent-gemini-enterprise).
This feature is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-06-08

### Feature

Cloud SQL for MySQL [managed buffer pool](https://docs.cloud.google.com/sql/docs/mysql/optimize-high-memory-usage#enable-managed-buffer-pool)
is now generally available ([GA](https://cloud.google.com/products/#product-launch-stages)).
Managed buffer pool helps you avoid out-of-memory events (OOMs) on your
Cloud SQL instance by reducing `innodb_buffer_pool_size` when memory usage is high.

---
## 2026-05-12

### Change

The command for upgrading Cloud SQL instances to the new network architecture
has been re-enabled.

For more information, see [Upgrade an instance to the new network architecture](https://docs.cloud.google.com/sql/docs/mysql/upgrade-cloud-sql-instance-new-network-architecture).

---
## 2026-05-11

### Feature

Cloud SQL for MySQL now supports regional endpoints for the Cloud SQL Admin API.
This feature lets you direct your API calls to a region-specific endpoint.
Using a regional endpoint enhances data locality and helps meet strict
compliance expectations. For more information, see
[Cloud SQL regional endpoints](https://docs.cloud.google.com/sql/docs/mysql/admin-api/rep).

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-30

### Fixed

Cloud SQL has made the following enhancements to expand the list of eligible
Cloud SQL Enterprise Plus edition instances that support planned operations with
[near-zero downtime](https://docs.cloud.google.com/sql/docs/mysql/availability#near-zero-downtime).

* Instances with [connector enforcement enabled](https://docs.cloud.google.com/sql/docs/mysql/connect-connectors#enforce)
  are eligible for planned operations with near-zero downtime.
* Instances that use [private services access](https://docs.cloud.google.com/sql/docs/mysql/configure-private-services-access)
  with a non-RFC 1918 IP address are eligible for planned operations with near-zero downtime.

---
## 2026-04-20

### Feature

You can use the [Database Insights remote MCP server](https://docs.cloud.google.com/sql/docs/mysql/reference/mcp/databaseinsights/mcp)
to analyze Cloud SQL for MySQL's performance and system metrics. This feature is
in [GA](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-18

### Feature

Newly created Cloud SQL instances are integrating with Knowledge Catalog
(formerly Dataplex Universal Catalog) for data discovery. Instances on MySQL
version 8.0 or later will have updates sent to Knowledge Catalog in near
real-time. As part of this automatic enablement, we will send metadata to
Knowledge Catalog. You can verify if your instance is enabled for integration
with Knowledge Catalog by looking at the configuration pane in the Knowledge
Catalog console. If you don't want your instance to be integrated with Knowledge
Catalog, you can [turn off this
feature](https://docs.cloud.google.com/sql/docs/mysql/dataplex-catalog-integration#deactivate-dataplex-catalog).

For more information, see [Near
real-time](https://docs.cloud.google.com/sql/docs/mysql/dataplex-catalog-integration#near-real-time).

---
## 2026-04-16

### Feature

The [Cloud SQL remote MCP server](https://docs.cloud.google.com/sql/docs/mysql/use-cloudsql-mcp)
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
Cloud SQL instance with AI assistance](https://docs.cloud.google.com/sql/docs/mysql/monitor-troubleshoot-with-ai).

If you ran an investigation prior to April 10, 2026,
then the results of the investigation continue to be
available to you in the Google Cloud console.

---
## 2026-04-06

### Feature

The QueryData tool lets you to query the data in your database using conversational language and build data agents. For more information, see [QueryData tool overview](https://docs.cloud.google.com/sql/docs/mysql/data-agent-overview). This feature is available in ([Preview](https://cloud.google.com/products#product-launch-stages)).

The preview release increases the accuracy of SQL generation with value search queries which match values and their context within a database. Value search queries trigger automatically.

### Feature

If the storage capacity of a Cloud SQL instance is larger than your application
needs, then you can manually reduce, or shrink, your storage capacity to a smaller
size.

Depending on underlying disk size, storage shrink operations might incur
considerable downtime. If your instance requires limited downtime, rather than
using storage shrink capabilities, we recommend migrating your data to a new,
smaller instance using Database Migration Service.

For more information, see
[About storage shrink](https://docs.cloud.google.com/sql/docs/mysql/about-storage-shrink).

---
## 2026-03-31

### Feature

You can now migrate a subset of databases from an external server to a
destination Cloud SQL for MySQL instance.

For more information, see
[Configure Cloud SQL and the external server for replication](https://docs.cloud.google.com/sql/docs/mysql/replication/configure-replication-from-external).

---
## 2026-03-30

### Feature

Cloud SQL for MySQL now offers conversational analytics, which lets users query
their operational data using natural language. This feature is powered by the
[Conversational Analytics API](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/overview),
which can help you translate complex human dialog into precise database queries
to provide actionable insights. This feature is in
[Preview](https://docs.cloud.google.com/products#product-launch-stages).
For more information, see [Conversational analytics for Cloud SQL for MySQL overview](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics/sql-mysql).

---
## 2026-03-26

### Feature

MySQL 8.0.44 is now the [default minor version](https://docs.cloud.google.com/sql/docs/mysql/db-versions#database-version-support) for Cloud SQL for MySQL 8.0.

For more information about minor version support in Cloud SQL for MySQL, see
[MySQL 8.0](https://docs.cloud.google.com/sql/docs/mysql/db-versions#mysql-8.0).

---
## 2026-03-20

### Feature

Cloud SQL for MySQL now supports minor version
[8.0.45](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-45.html).
To upgrade your existing instance to the new minor version, see
[Upgrade the database minor version](https://docs.cloud.google.com/sql/docs/mysql/upgrade-minor-db-version#manual-upgrade).

---
## 2026-03-17

### Feature

[Multi-region backup vaults for Cloud SQL enhanced backups](https://docs.cloud.google.com/backup-disaster-recovery/docs/concepts/backup-vault#multi-regions)
are generally available (GA).

This feature lets you store your backup data in
multi-region storage locations, providing higher availability and protection
against regional outages.

For more information, see [Enhanced backups](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/backup-options#enhanced-backups).

### Feature

Cloud SQL supports cross-project PITR operations for instances protected by
backup and DR ([GA](https://cloud.google.com/products/#product-launch-stages)).

This feature lets you restore a Cloud SQL instance to a project other than the
project where either the source instance or the backup vault is located.

For more information, see [Perform a cross-project PITR](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/pitr#perform_a_cross-project_pitr).

---
## 2026-03-13

### Feature

You can now enable automatic server certificate rotation for your Cloud SQL instance.
This feature is specifically designed for instances utilizing the Certificate
Authority Service (CAS). Automatic server certificate rotation helps you maintain high security standards while removing the operational burden of manual rotation.

For more information about enabling automatic server certificate rotation for
your instance, see [Enable automatic server certificate rotation](https://docs.cloud.google.com/sql/docs/mysql/manage-ssl-instance#automatic-server-certificate-rotation-cas).

---
## 2026-03-09

### Feature

You can now execute SQL statements using the [Cloud SQL Data API](https://docs.cloud.google.com/sql/docs/mysql/executesql-instance) for
administrative queries.

---
## 2026-03-02

### Feature

Cloud SQL for MySQL 8.4.7 is upgraded to MySQL 8.4.8. For more information,
see the [MySQL 8.4.8 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-8.html).

---
## 2026-02-24

### Feature

It now takes less time to create a Cloud SQL instance when point-in-time
recovery (PITR) is enabled, as it is by default in the Google Cloud console.
During instance creation, PITR now initially uses an
[instant snapshot](https://docs.cloud.google.com/compute/docs/disks/instant-snapshots)
instead of a
[standard backup](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/backups#backup-options).
and then later converts the snapshot to a standard backup in the background to support
[restore operations](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/restore#tips-pitr).

---
## 2026-02-23

### Feature

Gemini Cloud Assist investigation capabilities are now supported in
Cloud SQL for MySQL ([Preview](https://cloud.google.com/products/#product-launch-stages)).

For more information, see
[Troubleshoot slow queries with AI assistance](https://docs.cloud.google.com/sql/docs/mysql/troubleshoot-slow-queries).

---
## 2026-02-18

### Change

After March 17, 2026, when you enable the Cloud SQL Admin API
(`sqladmin.googleapis.com`), the Cloud SQL remote MCP server is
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
For more information, see [Best practices for securing agent interactions with Model Context Protocol](https://docs.cloud.google.com/sql/docs/mysql/secure-agent-interactions-mcp).

---
## 2026-02-10

### Feature

[Model endpoint management](https://docs.cloud.google.com/sql/docs/mysql/model-endpoint-overview)
for Cloud SQL for MySQL and the
[integration of Cloud SQL for MySQL with Vertex AI](https://docs.cloud.google.com/sql/docs/mysql/integrate-cloud-sql-with-vertex-ai) are now generally available
([GA](https://cloud.google.com/products#product-launch-stages)).

By integrating your Cloud SQL for MySQL instance with Vertex AI, you can
invoke online predictions and generate vector embeddings from models hosted
in Vertex AI directly from your Cloud SQL instance.

With model endpoint management, you can build generative AI applications by
integrating your databases with models from third-party providers like OpenAI
using your own API keys. Model endpoint management lets you register and
manage model endpoints for your MySQL instance, making your interactions
with a wider range of ML models seamless.

---
## 2026-02-09

### Feature

You can now use the [Cloud SQL remote MCP server](https://docs.cloud.google.com/sql/docs/mysql/use-cloudsql-mcp).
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
[Certificate authority (CA) hierarchies](https://docs.cloud.google.com/sql/docs/mysql/authorize-ssl#ca-hierarchies).

---
## 2026-01-26

### Feature

You can now assign database roles to built-in database users and IAM database
users when you create or update users. For more information about assigning
roles, see [built-in database authentication](https://docs.cloud.google.com/sql/docs/mysql/create-manage-users#creating)
or [IAM database authentication](https://docs.cloud.google.com/sql/docs/mysql/add-manage-iam-users#add-db-roles).

---
## 2026-01-23

### Feature

Cloud SQL for MySQL now supports performance capture to help you diagnose
transient performance issues with your MySQL database. Performance capture
lets you specify configurable thresholds for additional monitoring. If a
threshold is reached, then performance capture takes snapshots of the database
state, including in-flight transactions, InnoDB status, and, in the case of
replication lag, detailed replication status. Performance capture outputs the
snapshots in a log format so you can review the state of the instance when
the problem occurred.

For more information, see [Cloud SQL performance capture overview](https://docs.cloud.google.com/sql/docs/mysql/performance-capture).
Performance capture is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-01-21

### Change

Cloud SQL for MySQL 8.0.43 is now the [default minor version](https://docs.cloud.google.com/sql/docs/mysql/db-versions#database-version-support)
of Cloud SQL for MySQL 8.0.

If you have automatic minor version upgrade enabled for your instance,
then your instance is upgraded to the default minor version automatically during
its regularly scheduled maintenance update.

For more information about automatic minor version upgrade, see
[Upgrade the database minor version of MySQL 8.0](https://docs.cloud.google.com/sql/docs/mysql/upgrade-minor-db-version).

---
## 2026-01-15

### Feature

Cloud SQL for MySQL now supports fast clone operations within the same zone ([GA](https://cloud.google.com/products#product-launch-stages)).

For more information, see [Clone an instance](https://docs.cloud.google.com/sql/docs/mysql/clone-instance).

---
## 2025-12-17

### Feature

You can build data agents that interact with the data in your
database using conversational language. Use these data agents as tools to
empower your applications. For more information, see [Data agents overview](https://docs.cloud.google.com/sql/docs/mysql/data-agent-overview). This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages), and access to it requires a [sign-up](https://forms.gle/pJByTWfenZAWbaXo7).

---
## 2025-12-16

### Feature

Cloud SQL enhanced backups are now generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

With enhanced backups, backups are managed and stored in a centralized
backup management project that leverages the
[Backup and DR service](https://docs.cloud.google.com/backup-disaster-recovery), and
provides enforced retention, granular scheduling, and longer retention.

Enhanced backups now also support
[point-in-time-recovery (PITR) after instance deletion](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/restore).

For more information about the available options and their limitations, see
[Backup options](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/backup-options).
For more information about enhanced backups pricing, see
[Backup and DR pricing](https://cloud.google.com/backup-disaster-recovery/pricing).

---
## 2025-11-21

### Feature

To help prevent out-of-memory (OOM) events, you can enable managed buffer pool
for Cloud SQL for MySQL 8.0 and later instances. When you enable managed buffer
pool, Cloud SQL reduces the value of the
`innodb_buffer_pool_size` configuration and frees up memory when memory usage
is high, and the instance is in danger of an OOM event.
After memory usage stabilizes at a lower value, MySQL increases the
value of `innodb_buffer_pool_size` incrementally to its original value.

To enable managed buffer pool, your Cloud SQL instance must use a
maintenance version of [`[$MYSQL_VERSION].R20251004.01_07`](https://docs.cloud.google.com/sql/docs/mysql/maintenance-changelog/)
or later. You can't enable managed buffer pool for instances that use a
shared core or for instances that are running MySQL 5.6 or MySQL 5.7.

For more information, see [Enable managed buffer pool](https://docs.cloud.google.com/sql/docs/mysql/optimize-high-memory-usage#enable-managed-buffer-pool).
Support for managed buffer pool is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-11-18

### Feature

Cloud SQL for MySQL 8.4.6 is upgraded to MySQL 8.4.7.
For more information, see the [MySQL 8.4.7 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-7.html).

---
## 2025-11-17

### Feature

Cloud SQL now offers a free trial instance for both existing and new Google
Cloud customers. A free trial instance lets you test advanced Cloud SQL
capabilities and features for up to 30 days without any financial commitment.

For information about a free trial instance, and its inclusions and conditions,
see [Free trial instance overview](https://cloud.google.com/sql/docs/mysql/free-trial-instance).

---
## 2025-11-14

### Feature

Cloud SQL for MySQL now supports [read pool autoscaling](https://docs.cloud.google.com/sql/docs/mysql/read-pool-autoscaling)
[(GA)](https://cloud.google.com/products#product-launch-stages), which helps you
more easily manage your application's workload needs.

This feature automates read pool scale in and scale out operations based on one
or both of the following conditions:

* Allowed CPU usage of the read pool
* Allowed number of client connections to the read pool

---
## 2025-11-13

### Feature

Cloud SQL for MySQL now lets you have more control over the number of results
that are returned when you perform an ANN vector search with filters.
You can use iterative filtering when the selective filters of the
`WHERE` clause in your ANN search query produce fewer results
than the number of results specified in your `LIMIT` clause.

To enable iterative filtering for your ANN search query, set the
`cloudsql_vector_iterative_filtering` flag to `ON`.
You can set the flag at a session or global level.

To enable and use iterative filtering for your ANN search query, you must have
[`[MYSQL_$VERSION].R20251004.01_07`](https://docs.cloud.google.com/sql/docs/mysql/maintenance-changelog/)
or later installed on your MySQL instance.

For more information, see [Search approximate nearest neighbors (ANN)](https://docs.cloud.google.com/sql/docs/mysql/search-filter-vector-embeddings#ann).

---
## 2025-11-12

### Feature

Cloud SQL for MySQL now supports minor version
[8.0.44](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-44.html).
To upgrade your existing
instance to the new version, see
[Upgrade the database minor version](https://docs.cloud.google.com/sql/docs/mysql/upgrade-minor-db-version#manual-upgrade).

---
## 2025-11-10

### Feature

Cloud SQL now provides brute-force detection and protection for your Cloud SQL
instances. This helps protect your instances from brute-force access attempts
by identifying the source and mitigating the risk caused by these attempts.
For more information, see
[Use brute-force protection](https://docs.cloud.google.com/sql/docs/mysql/use-brute-force-protection).

---
## 2025-11-04

### Feature

Cloud SQL now supports the
[automatic minor version upgrade](https://docs.cloud.google.com/sql/docs/mysql/upgrade-minor-db-version#auto-upgrade)
for Cloud SQL for MySQL 8.0.35 or later instances.
If your Cloud SQL for MySQL instance is running MySQL 8.0.35 or later, but
you didn't select a specific minor version when you created the instance (`databaseVersion=MYSQL_8_0`),
then your MySQL instance is upgraded automatically to the [**default minor version**](https://docs.cloud.google.com/sql/docs/db-versions#database-version-support)
of Cloud SQL for MySQL 8.0 during its [regular scheduled maintenance update](https://docs.cloud.google.com/sql/docs/mysql/maintenance).

All eligible Cloud SQL for MySQL instances receive the first automatic
minor version upgrade during the rollout of [`MYSQL_8_0_[N].R20251004.01_07`](https://docs.cloud.google.com/sql/docs/mysql/maintenance-changelog/mysql-8-0#mysql_8_0_%5B18,-26,-27,-28,-30,-31,-32,-33,-34,-35,-36,-37,-39,-40,-41,-42,-43%5D.r20251004.01_07).

---
## 2025-10-28

### Feature

Cloud SQL has enhanced the optimized writes feature, which includes
an improved crash recovery algorithm to reduce crash recovery time and utilizes
unused disk I/O throughput adaptively to accelerate buffer pool warm-up.
The optimized writes feature provides a set of write performance improvements
that adjust MySQL configurations dynamically based on workload demand and
underlying infrastructure.

By default these improvements are enabled for all new
Cloud SQL Enterprise Plus edition instances that you create or that you upgrade
to from Cloud SQL Enterprise edition.

For more information about optimized writes, see
[Configure database flags](https://docs.cloud.google.com/sql/docs/mysql/flags#tips-optimized-write).

---
## 2025-10-17

### Feature

Cloud SQL Enterprise edition now supports a new machine series called the N4 machine series. This machine series provides balanced price-to-performance and uses the Hyperdisk Balanced storage. You can create custom machine types for the N4 machine series with up to 80 vCPUs and up to 640 GB memory. The N4 machine series is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

For more information about the N4 machine series and its availability, see [Machine series overview](https://docs.cloud.google.com/sql/docs/mysql/machine-series-overview).

### Feature

The [C4A machine series](https://docs.cloud.google.com/sql/docs/mysql/machine-series-overview#c4a) is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

The C4A machine series is supported for Cloud SQL Enterprise Plus edition instances, and provides optimized price-performance and delivers predictable high performance for high demand Cloud SQL workloads. It uses the Hyperdisk Balanced storage.

For more information about the C4A machine series and its availability, see [Machine series overview](https://docs.cloud.google.com/sql/docs/mysql/machine-series-overview).

---
## 2025-09-29

### Feature

You can now [use Gemini's capabilities to fix errors in a query within Cloud SQL Studio](https://cloud.google.com/sql/docs/mysql/write-sql-gemini#fix-query) ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2025-09-25

### Feature

Cloud SQL for MySQL now supports minor version 8.0.43. To upgrade your existing instance to the new version, see [Upgrade the database minor version](https://cloud.google.com/sql/docs/mysql/upgrade-minor-db-version).

---
## 2025-09-24

### Feature

Cloud SQL for MySQL 8.4.5 is upgraded to MySQL 8.4.6. For more information, see the [MySQL 8.4.6 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-6.html).

---
## 2025-09-23

### Feature

You can now provision, manage and query your databases using the dedicated Gemini CLI extension for Cloud SQL for MySQL. The extension provides full lifecycle control of your database—from provisioning instances, to exploring schemas and troubleshooting issues—from your command-line interface.

For more information, see [Use Cloud SQL for MySQL with MCP, Gemini CLI, and other agents](https://cloud.google.com/sql/docs/mysql/pre-built-tools-with-mcp-toolbox).

### Feature

You can now retain point-in-time recovery (PITR) logs for an instance after its deletion for a specified retention period. These logs can be used to restore the deleted instance to a specific point in time. For more information, see [Restore a deleted instance using PITR](https://cloud.google.com/sql/docs/mysql/backup-recovery/restore#deleted-instance).

---
## 2025-09-08

### Feature

Cloud SQL read pools are now generally available and provide operational simplicity and scaling for your read workloads.

Read pools provide a single endpoint in front of up to 20 read pool nodes and automatically load balance traffic.

You can scale your read pool in several ways:

* **Scale in or out**: scale load balancing capacity horizontally by modifying the number of read pool nodes in the read pool. Each read pool supports up to 20 read pool nodes.
* **Scale up or down**: scale load balancing capacity vertically by modifying the machine type associated with a read pool node. Once defined, configuration is uniformly applied across each read pool node in the read pool.

For more information, see
[About read pools](https://cloud.google.com/sql/docs/mysql/about-read-pools).

### Feature

You can have Cloud SQL create a [Private Service Connect](https://cloud.google.com/sql/docs/mysql/about-private-service-connect#psc-endpoint) endpoint automatically. You can use this endpoint to access Cloud SQL instances through a VPC network. For more information, see [Create a Private Service Connect endpoint automatically](https://cloud.google.com/sql/docs/mysql/configure-private-service-connect#create-endpoint-automatically).

This feature is now generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

---
## 2025-09-04

### Changed

The release note on [August 13, 2025](https://cloud.google.com/sql/docs/mysql/release-notes#August_13_2025) regarding Private Service Connect (PSC) outbound connectivity has been updated.

PSC outbound connectivity is required for [homogeneous migrations](https://cloud.google.com/database-migration/docs/homogeneous-migrations) to PSC-enabled Cloud SQL instances using [Database Migration Service](https://cloud.google.com/database-migration/docs). For more information, see [PSC outbound connections](https://cloud.google.com/sql/docs/mysql/about-private-service-connect#psc-outbound).

---
## 2025-09-03

### Feature

Cloud SQL Managed Connection Pooling is now generally available ([GA](https://cloud.google.com/products#product-launch-stages)). Managed Connection Pooling lets you scale your workloads by optimizing resource utilization for Cloud SQL instances using pooling.

For more information, see [Managed Connection Pooling overview](https://cloud.google.com/sql/docs/mysql/managed-connection-pooling).

### Feature

You can now enable your instance to take a final backup at instance deletion and define its retention period by setting the final backup [instance setting](https://cloud.google.com/sql/docs/mysql/instance-settings).

You can also create a [custom organization policy](https://cloud.google.com/sql/docs/mysql/org-policy/custom-org-policy) to define final backup instance settings.
For more information, see [Final backup](https://cloud.google.com/sql/docs/mysql/backup-recovery/backups#final-backup).

---
## 2025-08-21

### Feature

You can save and manage SQL queries in Cloud SQL Studio. This feature is in [Preview](https://cloud.google.com/products#product-launch-stages). For more information, see [Saved queries overview](https://cloud.google.com/sql/docs/mysql/saved-queries).

---
## 2025-08-15

### Feature

Now you can use [Private Service Connect backends](https://cloud.google.com/sql/docs/mysql/about-private-service-connect#psc-backend), as an alternative to Private Service Connect endpoints, to access Cloud SQL instances.

### Feature

Now you can create an IPv6 endpoint for Private Service Connect (PSC) connections. For more information, see [Connect to an instance using Private Service Connect](https://cloud.google.com/sql/docs/mysql/configure-private-service-connect#create-psc-endpoint).

### Deprecated

You can no longer set a deny maintenance period for instances that are running a maintenance version older than 12 months. To update your instance, [perform self-service maintenance](https://cloud.google.com/sql/docs/mysql/self-service-maintenance) or wait until the [next maintenance window](https://cloud.google.com/sql/docs/mysql/set-maintenance-window#find-maintenance-api) to update your instance automatically. For more information about maintenance, see [Maintenance updates on Cloud SQL instances](https://cloud.google.com/sql/docs/mysql/maintenance).

---
## 2025-08-13

### Feature

Cloud SQL now supports Private Service Connect (PSC) outbound connectivity. With PSC outbound connectivity, you can attach a PSC interface to your existing Cloud SQL PSC-enabled instances to allow your instances to make outbound connections to your network. This is required for [homogeneous migrations](https://cloud.google.com/database-migration/docs/homogeneous-migrations) to PSC-enabled Cloud SQL instances using [Database Migration Service](https://cloud.google.com/database-migration/docs). For more information, see [PSC outbound connections](https://cloud.google.com/sql/docs/mysql/about-private-service-connect#psc-outbound).

---
## 2025-08-07

### Changed

Cloud SQL for Enterprise Plus edition supports quality enhancements for [AI-assisted troubleshooting](https://cloud.google.com/sql/docs/mysql/observe-troubleshoot-with-ai). With AI-assisted troubleshooting, you can resolve complex database performance issues like [slow queries](https://cloud.google.com/sql/docs/mysql/troubleshoot-slow-queries) and [high load](https://cloud.google.com/sql/docs/mysql/troubleshoot-high-database-load) for your instances in a guided manner. To use AI-assisted troubleshooting, you need [Gemini Cloud Assist](https://cloud.google.com/gemini/docs/cloud-assist/overview) and [query insights](https://cloud.google.com/sql/docs/mysql/using-query-insights#enable-insights) for Enterprise Plus edition.

---
## 2025-08-04

### Feature

Cloud SQL for MySQL now supports [model endpoint management](https://cloud.google.com/sql/docs/mysql/model-endpoint-overview) to help you build your generative AI applications. With model endpoint management, you can register and call remote AI model providers or access the Vertex AI integration. This feature is in [Preview](https://cloud.google.com/products#product-launch-stages) and available in Cloud SQL for MySQL version 8.0.36 and later, which includes Cloud SQL for MySQL version 8.4.

To use model endpoint management, update your instance to [`[MySQL version].R20250531.01_14`](https://cloud.google.com/sql/docs/mysql/maintenance-changelog) or later, and make sure that you've enabled the [integration with Vertex AI](https://cloud.google.com/sql/docs/mysql/integrate-cloud-sql-with-vertex-ai) on your instance. You can [perform self-service maintenance](https://cloud.google.com/sql/docs/mysql/self-service-maintenance) or wait until the [next maintenance window](https://cloud.google.com/sql/docs/mysql/set-maintenance-window#find-maintenance-api) to update the maintenance version of your instance automatically.

---
## 2025-07-31

### Feature

Cloud SQL now offers two options of backup services to manage your instance's backups:

* **Enhanced backups** ([Preview](https://cloud.google.com/products?#product-launch-stages)): backups are managed and stored in a centralized backup management project that leverages the [Backup and DR service](https://cloud.google.com/backup-disaster-recovery), and provides enforced retention, granular scheduling, and longer retention.
* **Standard backups** (existing option): backups are created, managed, and stored in the same project as your Cloud SQL instances.

You can choose between these options based on your instance's requirements and needs. Although instances can't use both backup options at the same time, Cloud SQL gives you the ability to switch between these backup options as necessary.

For more information about the available options and their limitations, see [Backup options](https://cloud.google.com/sql/docs/mysql/backup-recovery/backups#backup-options).

---
## 2025-07-02

### Feature

The write endpoint feature for Cloud SQL Enterprise Plus edition instances is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA). This endpoint is a global domain name service (DNS) name and resolves to the IP address of the current primary Cloud SQL instance that's enabled with private services access.

By using a write endpoint, you can avoid having to make application connection changes after performing a switchover or replica failover operation to test or mitigate a region failure.

For more information, see [Connect to an instance using a write endpoint](https://cloud.google.com/sql/docs/mysql/connect-to-instance-using-write-endpoint).

---
## 2025-07-01

### Feature

The write endpoint feature for Cloud SQL Enterprise Plus edition instances is now [generally available](https://cloud.google.com/products#product-launch-stages) (GA). This endpoint is a global domain name service (DNS) name and resolves to the IP address of the current primary Cloud SQL instance that's enabled with private services access.

By using a write endpoint, you can avoid having to make application connection changes after performing a switchover or replica failover operation to test or mitigate a regional failure.

For more information, see [Connect to an instance using a write endpoint](https://cloud.google.com/sql/docs/mysql/connect-to-instance-using-write-endpoint).

---
## 2025-06-17

### Changed

You no longer have to upgrade your instance to MySQL 8.0.37 before you upgrade to Cloud SQL for MySQL 8.4. You can upgrade to Cloud SQL for MySQL 8.4 from any minor version of Cloud SQL for MySQL 8.0. For more information about upgrading the major version of a Cloud SQL instance, see [Upgrade the database major version-place](https://cloud.google.com/sql/docs/mysql/upgrade-major-db-version-inplace).

---
