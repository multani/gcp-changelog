# Cloud Database Migration Service

## 2026-12-04

### Feature

You can now use Database Migration Service to migrate your external MySQL 8.4
databases into Cloud SQL for MySQL by using Percona XtraBackup physical files.
For more information, see
[Migrate your databases by using a Percona XtraBackup physical file](https://docs.cloud.google.com/database-migration/docs/mysql/migrate-with-physical-xtrabackup).

---
## 2026-10-28

### Feature

Database Migration Service for homogeneous SQL Server migrations now supports
Distributed Availability Group (DAG) migrations in general availability
([GA](https://cloud.google.com/products#product-launch-stages)).

With DAG migrations, you can use gcloud CLI and Database Migration Service API
to migrate databases from self-managed SQL Server
Enterprise Edition instances directly to Cloud SQL for SQL Server over a private
network connection. DAG migrations don't require exporting backup or transaction
log files to Cloud Storage, and support post-promotion reverse replication for
zero-data-loss failback.

For more information, see
[About Distributed Availability Group (DAG) migrations](https://docs.cloud.google.com/database-migration/docs/sqlserver/dag-migration-overview) and
[Migrate from self-managed SQL Server using Distributed Availability Groups](https://docs.cloud.google.com/database-migration/docs/sqlserver/dag-migration-guide).

---
## 2026-10-26

### Feature

You can now create heterogeneous conversion workspaces by importing database
schema metadata files from a Cloud Storage bucket without requiring direct
network connectivity between Database Migration Service and your source database during
the schema conversion phase. For more information, see the following pages:

* [Create a conversion workspace for Oracle to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/oracle-to-postgresql/create-conversion-workspace#use-cloud-storage)
* [Create a conversion workspace for Oracle to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/oracle-to-alloydb/create-conversion-workspace#use-cloud-storage)
* [Create a conversion workspace for SQL Server to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-csql-pgsql/create-conversion-workspace#use-cloud-storage)
* [Create a conversion workspace for SQL Server to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-alloydb/create-conversion-workspace#use-cloud-storage)

---
## 2026-10-23

### Security

On Saturday, October 17, 2026, Google received a report from a security
researcher regarding the compromise of private keys associated with eight
eMudhra subordinate Certification Authority (CA) certificates, including those
cross-signed by AAA Certificate Services. Consequently, these CA certificates
are no longer trusted and are being revoked.

To continue connecting to a source database after its CA certificate is
updated, upload the new CA certificate to the Database Migration Service source connection
profile:

* Update the connection profile using
  [`gcloud database-migration connection-profiles update`](https://docs.cloud.google.com/sdk/gcloud/reference/database-migration/connection-profiles/update)
  or the
  [`connectionProfiles.patch`](https://docs.cloud.google.com/database-migration/docs/reference/rest/v1/projects.locations.connectionProfiles/patch)
  API method.
* Modify the connection profile in the Google Cloud console:
  + [MySQL connection profiles](https://docs.cloud.google.com/database-migration/docs/mysql/manage-connection-profiles#update_a_connection_profile)
  + [PostgreSQL to Cloud SQL connection profiles](https://docs.cloud.google.com/database-migration/docs/postgres/manage-connection-profiles#update_a_connection_profile)
  + [PostgreSQL to AlloyDB for PostgreSQL connection profiles](https://docs.cloud.google.com/database-migration/docs/postgresql-to-alloydb/manage_connection-profiles#modify_a_connection_profile)
  + [Oracle to Cloud SQL connection profiles](https://docs.cloud.google.com/database-migration/docs/oracle-to-postgresql/manage-connection-profiles#update_a_connection_profile)
  + [Oracle to AlloyDB for PostgreSQL connection profiles](https://docs.cloud.google.com/database-migration/docs/oracle-to-alloydb/manage-connection-profiles#update_a_connection_profile)
  + [SQL Server to Cloud SQL connection profiles](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-csql-pgsql/manage-connection-profiles#update_a_connection_profile)
  + [SQL Server to AlloyDB for PostgreSQL connection profiles](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-alloydb/manage-connection-profiles#update_a_connection_profile)

For more information, see security bulletin
[GCP-2026-071](https://docs.cloud.google.com/support/bulletins#gcp-2026-071).

---
## 2026-08-17

### Announcement

Database Migration Service for MySQL homogeneous migrations now supports MySQL version 9.7.
For more information, see
[Supported source and destination databases](https://docs.cloud.google.com/database-migration/docs/supported-databases).

---
## 2026-08-05

### Feature

You can now manage your Database Migration Service migration jobs directly from the
destination Cloud SQL instance or AlloyDB for PostgreSQL cluster pages in
the Google Cloud console. For more information, see:

* Manage homogeneous migration jobs:
  + [SQL Server to Cloud SQL for SQL Server](https://docs.cloud.google.com/database-migration/docs/sqlserver/manage-migration-jobs)
  + [MySQL to Cloud SQL for MySQL](https://docs.cloud.google.com/database-migration/docs/mysql/migration-job-actions)
  + [PostgreSQL to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/postgres/migration-job-actions)
  + [PostgreSQL to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/postgresql-to-alloydb/migration-job-actions)
* Manage heterogeneous migration jobs:
  + [Oracle to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/oracle-to-postgresql/manage-migration-jobs)
  + [Oracle to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/oracle-to-alloydb/manage-migration-jobs)
  + [SQL Server to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-alloydb/manage-migration-jobs)
  + [SQL Server to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-csql-pgsql/manage-migration-jobs)

---
## 2026-07-02

### Change

MySQL version 9.7 support for MySQL homogeneous migrations is being rolled out
across all regions. A new announcement will be published when MySQL version 9.7
for MySQL homogeneous migrations with Database Migration Service becomes available.

---
## 2026-06-23

### Announcement

**Note:** MySQL version 9.7 version isn't yet available. For more information, see the
[release note from July 2nd, 2026](#July_02_2026).

Database Migration Service for MySQL homogeneous migrations now supports MySQL version 9.7.
For more information, see
[Supported source and destination databases](https://docs.cloud.google.com/database-migration/docs/supported-databases).

---
## 2026-05-22

### Feature

Database Migration Service for homogeneous SQL Server migrations now provides
dedicated support for Cloud SQL for SQL Server sources. This feature is generally
available
([GA](https://cloud.google.com/products#product-launch-stages)).

For Cloud SQL for SQL Server sources, Database Migration Service automatically exports all
required backup files and uploads them to a dedicated Cloud Storage bucket.
For more information, see the
[Migration guide for Cloud SQL for SQL Server sources](https://docs.cloud.google.com/database-migration/docs/sqlserver/csql-sql-server-src-guide) in the Database Migration Service
homogeneous SQL Server documentation.

---
## 2026-05-12

### Feature

Gemini-powered conversion quality assessments for heterogeneous migrations
in Database Migration Service are now generally available
([GA](https://cloud.google.com/products#product-launch-stages)).

For more information, see
[Convert SQL with Gemini in Database Migration Service](https://docs.cloud.google.com/database-migration/docs/convert-sql-with-dms#quality-assessments).

---
## 2026-04-30

### Feature

Database Migration Service for heterogeneous migrations to Cloud SQL for PostgreSQL
and AlloyDB for PostgreSQL now supports PostgreSQL version 18.
For more information, see
[Supported source and destination databases](https://docs.cloud.google.com/database-migration/docs/supported-databases).

---
## 2026-04-22

### Feature

You can now use
[quick-start migrations for homogeneous PostgreSQL migrations](https://docs.cloud.google.com/database-migration/docs/about-quick-start-migrations) to
Cloud SQL for PostgreSQL and AlloyDB for PostgreSQL.

Quick-start migrations are a lightweight continuous migration flow where Database Migration Service
can automatically set up everything you need to migrate sources that have a
private IP assigned in a VPC network, such as self-managed databases
on Compute Engine or Cloud SQL for PostgreSQL instances.
This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-04-07

### Feature

You can use the
[Database Migration Service MCP server](https://docs.cloud.google.com/database-migration/docs/use-database-migration-service-mcp) to enable agents and AI applications to view and
manage running migration jobs. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-04-01

### Feature

You can use the
[Database Migration Service MCP server](https://docs.cloud.google.com/database-migration/docs/use-database-migration-service-mcp) to enable agents and AI applications to view and
manage running migration jobs. This feature is in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-03-30

### Feature

Database Migration Service for homogeneous MySQL migrations now lets you migrate
individual databases from your source. You can select the databases when you
[create a migration job for homogeneous MySQL migrations](https://docs.cloud.google.com/database-migration/docs/mysql/create-migration-job-intro).

---
## 2026-03-18

### Announcement

Database Migration Service for heterogeneous SQL Server migrations now supports
failback migration jobs in
[Preview](https://cloud.google.com/products#product-launch-stages).
Failback migrations let you push CDC updates back to the original SQL Server
source from the destination PostgreSQL database after you complete the standard
migration. This feature keeps your original source database alive and up to date in case
you need to switch your application back to the source SQL Server database.
For more information, see the page relevant for your migration scenario:

* [Failback migration guide for SQL Server to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-csql-pgsql/guide-failback-migration)
* [Failback migration guide for SQL Server to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-alloydb/guide-failback-migration)

---
## 2026-02-27

### Feature

Database Migration Service for heterogeneous migrations now supports
`RENAME-`, `MOVE-`, `CASE_HANDLING`
and `GENERATE_MISSING_PK` directives to provide improved control
over converting Oracle and SQL Server objects to PostgreSQL. For more
information, see the page relevant for your migration scenario:

* [Supported conversion directives for Oracle to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/oracle-to-postgresql/about-conversion-workspaces#conversion-directives-reference)
* [Supported conversion directives for Oracle to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/oracle-to-alloydb/about-conversion-workspaces#conversion-directives-reference)
* [Supported conversion directives for SQL Server to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-csql-pgsql/about-conversion-workspaces#conversion-directives-reference)
* [Supported conversion directives for SQL Server to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-alloydb/about-conversion-workspaces#conversion-directives-reference)

---
## 2025-11-18

### Feature

Database Migration Service now supports the one-time migration type for all
heterogeneous migration scenarios. For more information, see the following pages:

* [Migration data flow for Oracle to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/oracle-to-postgresql/scenario-overview#data-flow-migration-types)
* [Migration data flow for Oracle to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/oracle-to-alloydb/scenario-overview#data-flow-migration-types)
* [Migration data flow for SQL Server to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-csql-pgsql/scenario-overview#data-flow-migration-types)
* [Migration data flow for SQL Server to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-alloydb/scenario-overview#data-flow-migration-types)

### Feature

Database Migration Service for homogeneous PostgreSQL migrations to Cloud SQL for PostgreSQL
now supports PostgreSQL version 18. For more information, see
[Supported source and destination databases](https://docs.cloud.google.com/database-migration/docs/supported-databases).

---
## 2025-11-05

### Feature

Database Migration Service for homogeneous MySQL migrations to Cloud SQL for MySQL
now supports MySQL version 8.0.43. For more information, see
[Supported source and destination databases](https://docs.cloud.google.com/database-migration/docs/supported-databases).

---
## 2025-10-30

### Feature

Database Migration Service now supports Private Service Connect interfaces for
source network connectivity in all heterogeneous migration scenarios.

For more information, see the following pages:

* [Source connectivity methods for Oracle to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/oracle-to-postgresql/networking-methods-source#private-connectivity-psci)
* [Source connectivity methods for Oracle to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/oracle-to-alloydb/networking-methods-source#private-connectivity-psci)
* [Source connectivity methods for SQL Server to Cloud SQL for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-csql-pgsql/networking-methods-source#private-connectivity-psci)
* [Source connectivity methods for SQL Server to AlloyDB for PostgreSQL](https://docs.cloud.google.com/database-migration/docs/sqlserver-to-alloydb/networking-methods-source#private-connectivity-psci)

---
## 2025-09-15

### Announcement

Gemini-powered conversion features for heterogeneous migrations
in Database Migration Service are now generally available
([GA](https://cloud.google.com/products#product-launch-stages)).

For more information, see
[Accelerate code and schema conversion with Gemini](https://cloud.google.com/database-migration/docs/convert-sql-with-dms#gemini-conversion).

---
## 2025-09-05

### Feature

Database Migration Service for heterogeneous Oracle and SQL Server migrations now supports table-level observability features. In addition to metrics aggregated for the whole database, you can now monitor the migration progress individually for each table. For more information, see the monitoring pages for your scenario:

* [Migration job metrics for Oracle to Cloud SQL for PostgreSQL](https://cloud.google.com/database-migration/docs/oracle-to-postgresql/migration-job-metrics)
* [Migration job metrics for Oracle to AlloyDB for PostgreSQL](https://cloud.google.com/database-migration/docs/oracle-to-alloydb/migration-job-metrics)
* [Migration job metrics for SQL Server to Cloud SQL for PostgreSQL](https://cloud.google.com/database-migration/docs/sqlserver-to-csql-pgsql/migration-job-metrics)
* [Migration job metrics for SQL Server to AlloyDB for PostgreSQL](https://cloud.google.com/database-migration/docs/sqlserver-to-alloydb/migration-job-metrics)

---
## 2025-08-18

### Feature

Database Migration Service for homogeneous PostgreSQL migrations to AlloyDB for PostgreSQL now supports PostgreSQL version 17. For more information, see [Supported source and destination databases](https://cloud.google.com/database-migration/docs/supported-databases).

---
## 2025-08-14

### Feature

Database Migration Service now supports Private Service Connect interfaces for network connectivity in homogeneous Cloud SQL for MySQL, Cloud SQL for PostgreSQL, and AlloyDB for PostgreSQL migrations. For more information, see the following pages:

* [Networking methods in homogeneous Cloud SQL for MySQL migrations](https://cloud.google.com/database-migration/docs/mysql/networking-methods)
* [Networking methods in homogeneous Cloud SQL for PostgreSQL migrations](https://cloud.google.com/database-migration/docs/postgres/networking-methods)
* [Networking methods in homogeneous AlloyDB for PostgreSQL migrations](https://cloud.google.com/database-migration/docs/postgresql-to-alloydb/networking-methods)

---
## 2025-06-30

### Announcement

Database Migration Service support for heterogeneous SQL Server to PostgreSQL migrations is now generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

For more information, see:

* [Database Migration Service for SQL Server to Cloud SQL for PostgreSQL](https://cloud.google.com/database-migration/docs/sqlserver-to-csql-pgsql/scenario-overview)
* [Database Migration Service for SQL Server to AlloyDB for PostgreSQL](https://cloud.google.com/database-migration/docs/sqlserver-to-alloydb/scenario-overview)

---
## 2025-06-16

### Feature

Heterogeneous Oracle and SQL Server migrations now provide an improved experience with conversion overview dashboards and streamlined conversion issue grouping. To learn more about Database Migration Service conversion workspaces with Gemini-powered conversion features, see [Convert SQL with Database Migration Service](https://cloud.google.com/database-migration/docs/convert-sql-with-dms#conversion-workspaces) .

---
