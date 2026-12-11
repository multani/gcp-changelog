# Cloud SQL for SQL Server

## 2026-11-09

### Feature

Starting November 9, 2026, newly created Cloud SQL for SQL Server instances
send metadata and schema updates to
[Knowledge Catalog (formerly Dataplex Universal Catalog)](https://docs.cloud.google.com/sql/docs/sqlserver/dataplex-catalog-integration)
in [near real-time](https://docs.cloud.google.com/sql/docs/sqlserver/dataplex-catalog-integration#near-real-time).

Integration with Knowledge Catalog is enabled by default for newly created
instances. You can [verify](https://docs.cloud.google.com/sql/docs/sqlserver/dataplex-catalog-integration#verify-dataplex-catalog)
or [update the integration](https://docs.cloud.google.com/sql/docs/sqlserver/dataplex-catalog-integration#deactivate-dataplex-catalog)
at any time.

### Feature

The [C4D machine series](https://docs.cloud.google.com/sql/docs/sqlserver/machine-series-overview#c4d) is
available for Cloud SQL for SQL Server Enterprise Plus instances in the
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
## 2026-11-04

### Feature

Cloud SQL for SQL Server now supports [read pool autoscaling](https://docs.cloud.google.com/sql/docs/sqlserver/read-pool-autoscaling)
([GA](https://cloud.google.com/products#product-launch-stages)),
which helps you more easily manage your application's workload needs.

This feature automates read pool scale in and scale out operations based on one
or both of the following conditions:

* Allowed CPU usage of the read pool
* Allowed number of client connections to the read pool

---
## 2026-10-30

### Announcement

Starting November 1, 2026, at 02:00 a.m. local time, Cloud SQL for SQL Server
instances that evaluate certain local Canadian time zones (across Alberta,
British Columbia, Manitoba, and Northwest Territories) will lag by one hour
because the instances still follow the autumn fall back schedule.
Stored timestamp data isn't modified.

**What should I do?**

For SQL Server, Microsoft has
[published guidance](https://devblogs.microsoft.com/azure-sql/canadas-2026-time-zone-updates-guidance-for-microsoft-sql/),
recommending updating each applicable instance's time zone to the Windows time
zone with the matching fixed offset.

Update each instance's time zone to the Windows time zone with the matching
fixed offset:

| Jurisdiction | Current time zone | Recommended time zone | Fixed offset |
| --- | --- | --- | --- |
| British Columbia | Pacific Standard Time | Yukon Standard Time | UTC-07:00 |
| Alberta / Inuvik, NWT | Mountain Standard Time | Canada Central Standard Time | UTC-06:00 |
| Manitoba | Central Standard Time | Eastern Standard Time (Mexico) | UTC-05:00 |

You can make the change in the Google Cloud console (**Edit instance** > **Flags and parameters** > **Time zone**) or with gcloud:

```
gcloud sql instances patch INSTANCE_NAME \
  --project=PROJECT_ID \
  --time-zone="Yukon Standard Time"
```

---
## 2026-10-23

### Security

In response to [GCP-2026-071](https://docs.cloud.google.com/support/bulletins#gcp-2026-071), Google is
updating Cloud SQL's managed components. No manual updates to the certificate
store are required for Cloud SQL-managed instances. The fix is shipping in a
new maintenance version that will be applied during
[scheduled maintenance](https://docs.cloud.google.com/sql/docs/sqlserver/maintenance). You can also apply
the fix by [performing self-service
maintenance](https://docs.cloud.google.com/sql/docs/sqlserver/self-service-maintenance). An announcement
will be published when the self-service maintenance fix is available.

**What should I do?**

* If you use the Cloud SQL Auth Proxy, then upgrade the Cloud SQL Auth Proxy to
  [2.26.3 or later](https://docs.cloud.google.com/sql/docs/sqlserver/sql-proxy#install) and the Cloud SQL
  Proxy Operator to
  [1.8.4 or later](https://docs.cloud.google.com/sql/docs/sqlserver/connect-proxy-operator). If you run the
  standalone proxy binary, then also update the host's certificate authority
  (CA) certificates.
* If you use a Cloud SQL Language Connector, then update the language runtime
  and operating system CA certificates used with the
  [Cloud SQL Language Connector](https://docs.cloud.google.com/sql/docs/sqlserver/connect-connectors) (for
  example, Go 1.26.10 or 1.27.3 or later, certifi 2026.10.19 or later).
* If you're using the gcloud CLI to install the Cloud SQL Auth Proxy, then
  update the gcloud CLI to [590.0.1](https://docs.cloud.google.com/sdk/gcloud#download_and_install_the).

---
## 2026-10-13

### Feature

[Private Service Connect](https://docs.cloud.google.com/sql/docs/sqlserver/about-private-service-connect) is
now the default private IP connectivity option when you create a Cloud SQL for
SQL Server instance in a new Google Cloud project. Private Service Connect lets
you connect to your instance from multiple Virtual Private Cloud (VPC) networks
across different groups, projects, or organizations, and supports automatic
endpoint and DNS record provisioning. When you configure private IP for an
instance, you can still choose to use private services access or both
connectivity options.

For more information, see [Private IP configuration options](https://docs.cloud.google.com/sql/docs/sqlserver/private-ip) and
[Configure Private Service Connect](https://docs.cloud.google.com/sql/docs/sqlserver/configure-private-service-connect).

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
[Cloud SQL roles](https://docs.cloud.google.com/sql/docs/sqlserver/iam-roles).

---
## 2026-09-21

### Feature

The [C4 machine series](https://docs.cloud.google.com/sql/docs/sqlserver/machine-series-overview.md#c4)
is available for Cloud SQL for SQL Server Enterprise Plus instances in the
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
## 2026-09-14

### Deprecated

Beginning April 12, 2027, you won't be able to create new instances of
Cloud SQL for SQL Server 2017. Starting on October 13, 2027, SQL Server 2017
will reach end of life (EOL) and Microsoft will stop releasing
[security updates](https://learn.microsoft.com/en-us/sql/sql-server/end-of-support/sql-server-end-of-support-overview?view=sql-server-ver17#understand-the-sql-server-lifecycle).
Cloud SQL for SQL Server will stop supporting SQL Server 2017 after this date.

For more information, see
[Database versions and version policies](https://docs.cloud.google.com/sql/docs/sqlserver/db-versions).

---
## 2026-09-08

### Feature

[Regional endpoints (REP)](https://docs.cloud.google.com/sql/docs/sqlserver/admin-api/rep)
are now generally available
([GA](https://cloud.google.com/products#product-launch-stages))
for the Cloud SQL for SQL Server Admin API.

Regional endpoints let you interact with Cloud SQL for SQL Server instances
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

Cloud SQL for SQL Server supports the `sp_help_revlogin` stored procedure in
the `msdb` database. You can enable this stored procedure by configuring the
`cloud sql enable sp_help_revlogin` database flag to export SQL Server logins,
password hashes, and security identifiers (SIDs) when migrating databases or
synchronizing logins.

For more information, see
[Export SQL Server logins](https://docs.cloud.google.com/sql/docs/sqlserver/export-logins) and
[Configure database flags](https://docs.cloud.google.com/sql/docs/sqlserver/flags).

### Feature

Cloud SQL for SQL Server now supports connecting to instances
with write endpoints using the Cloud SQL Auth Proxy or Cloud SQL language
connectors. When you configure the proxy or a language connector with a
write endpoint DNS name, connections are redirected automatically to the new
primary instance during replica failover or switchover.

For more information, see
[Connect to an instance using a write endpoint](https://docs.cloud.google.com/sql/docs/sqlserver/connect-to-instance-using-write-endpoint).

### Feature

The [C4 machine series](https://docs.cloud.google.com/sql/docs/sqlserver/machine-series-overview.md#c4)
is now available for Cloud SQL for SQL Server Enterprise Plus instances in the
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
[Upgrade in place](https://docs.cloud.google.com/sql/docs/sqlserver/upgrade-in-place).

---
## 2026-08-27

### Feature

Cloud SQL now makes it easier to configure [Private Service Connect](https://docs.cloud.google.com/sql/docs/sqlserver/about-private-service-connect) for your
Cloud SQL instance. When you create an
instance that's enabled with
Private Service Connect, you can choose to automatically create
the service connection policy and endpoint in the VPC network
that you want to use with Private Service Connect.

For more information, see [Configure Private Service Connect](https://docs.cloud.google.com/sql/docs/sqlserver/configure-private-service-connect).

---
## 2026-08-11

### Feature

You can now use the `update_user` tool in the Cloud SQL remote MCP server to update passwords for Cloud SQL for SQL Server database users.

For more information, see [Available tools](https://docs.cloud.google.com/sql/docs/sqlserver/use-cloudsql-mcp#available-tools).

### Feature

The Cloud SQL remote MCP server now supports specialized endpoint URLs (toolsets)
for `/readonly` and `/instance_manage`. Specialized toolset URLs let you restrict
the set of exposed MCP tools based on your security and workflow requirements.

For more information, see [Available toolsets](https://docs.cloud.google.com/sql/docs/sqlserver/use-cloudsql-mcp#available-toolsets).

---
## 2026-08-07

### Change

Newly created instances configured with [high availability (HA)](https://docs.cloud.google.com/sql/docs/sqlserver/high-availability)
now have [Knowledge Catalog (formerly Dataplex Universal Catalog)](https://docs.cloud.google.com/sql/docs/sqlserver/dataplex-catalog-integration)
enabled by default.

Cloud SQL for SQL Server instances send updates and metadata to Knowledge Catalog
to help support data discovery.

You can either verify enablement or [disable the feature](https://docs.cloud.google.com/sql/docs/sqlserver/dataplex-catalog-integration#deactivate-dataplex-catalog)
using the Google Cloud console.

For more information, see
[Manage your Cloud SQL resources using Knowledge Catalog](https://docs.cloud.google.com/sql/docs/sqlserver/dataplex-catalog-integration).

---
## 2026-08-04

### Feature

[DNS automation](https://docs.cloud.google.com/sql/docs/sqlserver/configure-dns#dns-auto)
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
[Cloud SQL enhanced backups](https://docs.cloud.google.com/sql/docs/sqlserver/backup-recovery/manage-enhanced-backups)
without first removing the existing plan.
For more information, see
[Change your instance's associated backup plan](https://docs.cloud.google.com/sql/docs/sqlserver/backup-recovery/manage-enhanced-backups#change-plan).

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

For more information, see [Allowed Private Service Connect projects](https://docs.cloud.google.com/sql/docs/sqlserver/about-private-service-connect#allowed-psc-projects).

### Feature

Cloud SQL for SQL Server now supports executing SQL statements using the
[Cloud SQL Data API](https://docs.cloud.google.com/sql/docs/sqlserver/executesql-instance).

---
## 2026-07-29

### Feature

Cloud SQL for SQL Server now supports significantly faster re-encryption of
instances and replicas protected by customer-managed encryption keys (CMEKs),
and re-encryption now completes with zero downtime. The steps to re-encrypt your
instances and replicas are unchanged, but the operation now re-encrypts the
underlying disks in-place, without creating re-encryption backups.

For more information, see [Re-encrypt an existing CMEK-enabled instance or
replica](https://docs.cloud.google.com/sql/docs/sqlserver/configure-cmek#reencrypt).

---
## 2026-06-24

### Change

Cloud SQL now supports Private Service Connect outbound connectivity on the
following additional types of instances:

* Read replica instances.
* Instances that use advanced disaster recovery features such as switchover and
  failover operations.
* Primary instances that have replicas.

For more information about Private Service Connect outbound connectivity see
[About Private Service Connect](https://docs.cloud.google.com/sql/docs/sqlserver/about-private-service-connect#psc-outbound).

---
## 2026-06-22

### Feature

Customer-managed encryption key (CMEK) support for Cloud SQL enhanced backups is
generally available. You can protect your CMEK-enabled Cloud SQL instances
using Google Cloud Backup and DR Service.

For more information, see [Choose your backup
option](https://docs.cloud.google.com/sql/docs/sqlserver/backup-recovery/backup-options).

---
## 2026-05-12

### Change

The command for upgrading Cloud SQL instances to the new network architecture
has been re-enabled.

For more information, see [Upgrade an instance to the new network architecture](https://docs.cloud.google.com/sql/docs/sqlserver/upgrade-cloud-sql-instance-new-network-architecture).

---
## 2026-05-11

### Feature

Cloud SQL for SQL Server now supports regional endpoints for the Cloud SQL Admin API.
This feature lets you direct your API calls to a region-specific endpoint.
Using a regional endpoint enhances data locality and helps meet strict
compliance expectations. For more information, see
[Cloud SQL regional endpoints](https://docs.cloud.google.com/sql/docs/sqlserver/admin-api/rep).

This feature is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-05-04

### Feature

Cloud SQL for SQL Server now supports PolyBase ([GA](https://cloud.google.com/products/#product-launch-stages)).

With PolyBase, your Cloud SQL for SQL Server instance uses Transact-SQL (T-SQL)
commands to directly query data stored in external data sources as if the data
is stored in local tables. You don't need to install separate client connection
software.

For more information, see [About PolyBase](https://docs.cloud.google.com/sql/docs/sqlserver/about-polybase).

---
## 2026-04-30

### Feature

If a specific active query is blocked or running much longer than expected, it
can block other dependent queries. Cloud SQL for SQL Server offers an optional
feature that lets you view and terminate blocking queries.

For more information, see [Blocked active queries](https://docs.cloud.google.com/sql/docs/sqlserver/monitor-active-queries#blocked-active-queries) ([Preview](https://cloud.google.com/products/#product-launch-stages)).

---
## 2026-04-20

### Feature

You can use the [Database Insights remote MCP server](https://docs.cloud.google.com/sql/docs/sqlserver/reference/mcp/databaseinsights/mcp)
to analyze Cloud SQL for SQL Server's performance and system metrics. This
feature is in [GA](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-04-18

### Feature

Newly created Cloud SQL instances are integrating with Knowledge Catalog
(formerly Dataplex Universal Catalog) for data discovery. As part of this
automatic enablement, we will send metadata to Knowledge Catalog. You can verify
if your instance is enabled for integration with Knowledge Catalog by looking at
the configuration pane in the Knowledge Catalog console. If you don't want your
instance to be integrated with Knowledge Catalog, you can [turn off this
feature](https://docs.cloud.google.com/sql/docs/sqlserver/dataplex-catalog-integration#deactivate-dataplex-catalog).

For more information, see [Create a new instance with Knowledge Catalog
integration
enabled](https://docs.cloud.google.com/sql/docs/sqlserver/dataplex-catalog-integration#enable-new).

---
## 2026-04-17

### Feature

You can now integrate Cloud SQL for SQL Server with Vertex AI and third-party models ([Preview](https://docs.cloud.google.com/products#product-launch-stages)).

By integrating your Cloud SQL for SQL Server instance with Vertex AI, you can
generate vector embeddings from models hosted in Vertex AI directly from your
Cloud SQL instance.

Cloud SQL for SQL Server supports model endpoints from the following sources:

* Vertex AI
* Hugging Face
* OpenAI

For more information, see [Integrate Cloud SQL for SQL Server with Vertex AI](https://docs.cloud.google.com/sql/docs/sqlserver/integrate-cloud-sql-with-vertex-ai).

---
## 2026-04-16

### Feature

The [Cloud SQL remote MCP server](https://docs.cloud.google.com/sql/docs/sqlserver/use-cloudsql-mcp)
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
Cloud SQL instance with AI assistance](https://docs.cloud.google.com/sql/docs/sqlserver/monitor-troubleshoot-with-ai).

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
[About storage shrink](https://docs.cloud.google.com/sql/docs/sqlserver/about-storage-shrink).

### Feature

Cloud SQL for SQL Server now supports SQL Server 2025 ([GA](https://cloud.google.com/products/#product-launch-stages)):

* SQL Server 2025 Standard
* SQL Server 2025 Enterprise
* SQL Server 2025 Express

For more information, see [Database versions and version policies](https://docs.cloud.google.com/sql/docs/sqlserver/db-versions)
and [Choose a machine series](https://docs.cloud.google.com/sql/docs/sqlserver/machine-series-overview).

### Feature

[Cloud SQL for SQL Server integration with Microsoft Entra ID](https://docs.cloud.google.com/sql/docs/sqlserver/integration-with-microsoft-entra-id)
([GA](https://cloud.google.com/products/#product-launch-stages))
provides centralized identity and access management (IAM) for your databases
using your existing Microsoft Entra ID tenant.

---
## 2026-04-02

### Feature

Cloud SQL for SQL server read pools are now generally available and provide
operational simplicity and scaling for your read workloads.

Read pools provide a single endpoint in front of up to seven read pool nodes and
automatically load balance traffic.

You can scale your read pool in several ways:

* **Scale in or out**: scale load balancing capacity horizontally by modifying
  the number of read pool nodes in the read pool. Each read pool supports between
  1 and 7 read pool nodes.
* **Scale up or down**: scale load balancing capacity vertically by modifying the
  machine type associated with a read pool node. Once defined, configuration is
  uniformly applied across each read pool node in the read pool.

For more information, see [About read pools](https://docs.cloud.google.com/sql/docs/sqlserver/about-read-pools).

---
## 2026-03-17

### Feature

Cloud SQL supports cross-project PITR operations for instances protected by
backup and DR ([GA](https://cloud.google.com/products/#product-launch-stages)).

This feature lets you restore a Cloud SQL instance to a project other than the
project where either the source instance or the backup vault is located.

For more information, see [Perform a cross-project PITR](https://docs.cloud.google.com/sql/docs/sqlserver/backup-recovery/pitr#perform_a_cross-project_pitr).

### Change

Point-in-time recovery (PITR) default enablement behavior has changed:

* PITR is now enabled by default when you create a
  [Cloud SQL Enterprise edition](https://docs.cloud.google.com/sql/docs/sqlserver/editions-intro)
  instance in the Google Cloud console.
* PITR is enabled by default when you create a [Cloud SQL Enterprise Plus edition](https://docs.cloud.google.com/sql/docs/sqlserver/editions-intro)
  instance, regardless of the method used.

For more information, see [Configure point-in-time recovery (PITR)](https://docs.cloud.google.com/sql/docs/sqlserver/backup-recovery/configure-pitr).

### Feature

[Multi-region backup vaults for Cloud SQL enhanced backups](https://docs.cloud.google.com/backup-disaster-recovery/docs/concepts/backup-vault#multi-regions)
are generally available (GA).

This feature lets you store your backup data in
multi-region storage locations, providing higher availability and protection
against regional outages.

For more information, see [Enhanced backups](https://docs.cloud.google.com/sql/docs/sqlserver/backup-recovery/backup-options#enhanced-backups).

---
## 2026-03-13

### Feature

You can now enable automatic server certificate rotation for your Cloud SQL instance.
This feature is specifically designed for instances utilizing the Certificate
Authority Service (CAS). Automatic server certificate rotation helps you maintain high security standards while removing the operational burden of manual rotation.

For more information about enabling automatic server certificate rotation for
your instance, see [Enable automatic server certificate rotation](https://docs.cloud.google.com/sql/docs/sqlserver/manage-ssl-instance#automatic-server-certificate-rotation-cas).

---
## 2026-02-23

### Feature

Gemini Cloud Assist investigation capabilities are now supported in
Cloud SQL for SQL Server ([Preview](https://cloud.google.com/products/#product-launch-stages)).

For more information, see
[Troubleshoot slow queries with AI assistance](https://docs.cloud.google.com/sql/docs/sqlserver/troubleshoot-slow-queries).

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
For more information, see [Best practices for securing agent interactions with Model Context Protocol](https://docs.cloud.google.com/sql/docs/sqlserver/secure-agent-interactions-mcp).

---
## 2026-02-09

### Feature

You can now use the [Cloud SQL remote MCP server](https://docs.cloud.google.com/sql/docs/sqlserver/use-cloudsql-mcp).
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
[Certificate authority (CA) hierarchies](https://docs.cloud.google.com/sql/docs/sqlserver/authorize-ssl#ca-hierarchies).

---
## 2025-12-16

### Feature

Cloud SQL enhanced backups are now generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

With enhanced backups, backups are managed and stored in a centralized
backup management project that leverages the
[Backup and DR service](https://docs.cloud.google.com/backup-disaster-recovery), and
provides enforced retention, granular scheduling, and longer retention.

Enhanced backups now also support
[point-in-time-recovery (PITR) after instance deletion](https://docs.cloud.google.com/sql/docs/sqlserver/backup-recovery/restore).

For more information about the available options and their limitations, see
[Backup options](https://docs.cloud.google.com/sql/docs/sqlserver/backup-recovery/backup-options).
For more information about enhanced backups pricing, see
[Backup and DR pricing](https://cloud.google.com/backup-disaster-recovery/pricing).

---
## 2025-12-11

### Feature

[Cloud SQL for SQL Server integration with Microsoft Entra ID](https://docs.cloud.google.com/sql/docs/sqlserver/integration-with-microsoft-entra-id)
([Preview](https://cloud.google.com/products#product-launch-stages))
provides centralized identity and access management (IAM) for your databases
using your existing Microsoft Entra ID tenant.

---
## 2025-10-29

### Feature

You can integrate Cloud SQL for SQL Server with customer-managed Active Directory (CMAD).

CMAD provides capabilities such as authentication and authorization. Joining an
instance to a CMAD domain lets you sign in using Windows Authentication with an
AD-based identity.

[Customer-managed Active Directory (CMAD)](https://docs.cloud.google.com/sql/docs/sqlserver/cmad)
is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

---
## 2025-10-17

### Feature

Cloud SQL Enterprise edition now supports a new machine series called the N4 machine series. This machine series provides balanced price-to-performance and uses the Hyperdisk Balanced storage. You can create custom machine types for the N4 machine series with up to 80 vCPUs and up to 640 GB memory. The N4 machine series is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

For more information about the N4 machine series and its availability, see [Machine series overview](https://docs.cloud.google.com/sql/docs/sqlserver/machine-series-overview).

---
## 2025-10-06

### Feature

You can now use [advanced disaster recovery (DR)](https://cloud.google.com/sql/docs/sqlserver/intro-to-cloud-sql-disaster-recovery#advanced-dr) for your Private Service Connect (PSC) enabled Cloud SQL Enterprise Plus edition instances. With advanced DR, you can:

* Designate a cross-region disaster recovery (DR) replica
* Perform a cross-region replica failover for disaster recovery
* Restore your original deployment by using zero-data loss switchover

You can also use switchover to simulate disaster recovery without data loss. For more information, see
[Use advanced disaster recovery (DR)](https://cloud.google.com/sql/docs/sqlserver/use-advanced-disaster-recovery)
. This feature is
[generally available](https://cloud.google.com/products#product-launch-stages)
(GA).

---
## 2025-09-29

### Feature

You can now [use Gemini's capabilities to fix errors in a query within Cloud SQL Studio](https://cloud.google.com/sql/docs/sqlserver/write-sql-gemini#fix-query) ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2025-09-23

### Feature

You can now provision, manage and query your databases using the dedicated Gemini CLI extension for Cloud SQL for SQL Server. The extension provides full lifecycle control of your database—from provisioning instances, to exploring schemas and troubleshooting issues—from your command-line interface.

For more information, see [Use Cloud SQL for SQL Server with MCP, Gemini CLI, and other agents](https://cloud.google.com/sql/docs/sqlserver/pre-built-tools-with-mcp-toolbox).

### Feature

You can now retain point-in-time recovery (PITR) logs for an instance after its deletion for a specified retention period. These logs can be used to restore the deleted instance to a specific point in time. For more information, see [Restore a deleted instance using PITR](https://cloud.google.com/sql/docs/sqlserver/backup-recovery/restore#deleted-instance).

---
## 2025-09-08

### Feature

You can have Cloud SQL create a [Private Service Connect](https://cloud.google.com/sql/docs/sqlserver/about-private-service-connect#psc-endpoint) endpoint automatically. You can use this endpoint to access Cloud SQL instances through a VPC network. For more information, see [Create a Private Service Connect endpoint automatically](https://cloud.google.com/sql/docs/sqlserver/configure-private-service-connect#create-endpoint-automatically).

This feature is now generally available ([GA](https://cloud.google.com/products#product-launch-stages)).

---
## 2025-09-03

### Feature

You can now enable your instance to take a final backup at instance deletion and define its retention period by setting the final backup [instance setting](https://cloud.google.com/sql/docs/sqlserver/instance-settings).

You can also create a [custom organization policy](https://cloud.google.com/sql/docs/sqlserver/org-policy/custom-org-policy) to define final backup instance settings.
For more information, see [Final backup](https://cloud.google.com/sql/docs/sqlserver/backup-recovery/backups#final-backup).

---
## 2025-08-29

### Feature

[`Max degree of parallelism (MAXDOP)`](https://cloud.google.com/sql/docs/sqlserver/flags#max-degree-of-parallelism) is a Microsoft database flag available for use in Cloud SQL for SQL Server. This flag lets you limit the maximum number of threads used when running a single query in a parallel plan.

---
## 2025-08-21

### Feature

You can save and manage SQL queries in Cloud SQL Studio. This feature is in [Preview](https://cloud.google.com/products#product-launch-stages). For more information, see [Saved queries overview](https://cloud.google.com/sql/docs/sqlserver/saved-queries).

---
## 2025-08-15

### Feature

Now you can use [Private Service Connect backends](https://cloud.google.com/sql/docs/sqlserver/about-private-service-connect#psc-backend), as an alternative to Private Service Connect endpoints, to access Cloud SQL instances.

### Feature

Now you can create an IPv6 endpoint for Private Service Connect (PSC) connections. For more information, see [Connect to an instance using Private Service Connect](https://cloud.google.com/sql/docs/sqlserver/configure-private-service-connect#create-psc-endpoint).

### Deprecated

You can no longer set a deny maintenance period for instances that are running a maintenance version older than 12 months. To update your instance, [perform self-service maintenance](https://cloud.google.com/sql/docs/sqlserver/self-service-maintenance) or wait until the [next maintenance window](https://cloud.google.com/sql/docs/sqlserver/set-maintenance-window#find-maintenance-api) to update your instance automatically. For more information about maintenance, see [Maintenance updates on Cloud SQL instances](https://cloud.google.com/sql/docs/sqlserver/maintenance).

---
## 2025-08-13

### Feature

Cloud SQL now supports Private Service Connect (PSC) outbound connectivity. With PSC outbound connectivity, you can attach a PSC interface to your existing Cloud SQL PSC-enabled instances to allow your instances to make outbound connections to your network. For more information, see [PSC outbound connections](https://cloud.google.com/sql/docs/sqlserver/about-private-service-connect#psc-outbound).

---
## 2025-08-07

### Feature

Cloud SQL now offers planned maintenance and machine tier upgrades for your Cloud SQL Enterprise plus instances with near-zero downtime for eligible instances.

For more information, see [Maintenance updates on Cloud SQL instances](https://cloud.google.com/sql/docs/sqlserver/maintenance#nearzero).

---
## 2025-07-31

### Feature

Cloud SQL now offers two options of backup services to manage your instance's backups:

* **Enhanced backups** ([Preview](https://cloud.google.com/products?#product-launch-stages)): backups are managed and stored in a centralized backup management project that leverages the [Backup and DR service](https://cloud.google.com/backup-disaster-recovery), and provides enforced retention, granular scheduling, and longer retention.
* **Standard backups** (existing option): backups are created, managed, and stored in the same project as your Cloud SQL instances.

You can choose between these options based on your instance's requirements and needs. Although instances can't use both backup options at the same time, Cloud SQL gives you the ability to switch between these backup options as necessary.

For more information about the available options and their limitations, see [Backup options](https://cloud.google.com/sql/docs/sqlserver/backup-recovery/backups#backup-options).

---
## 2025-07-08

### Feature

Cloud SQL for SQL Server now offers Active Directory support for write endpoints. For more information, see [Write endpoints across forests](https://cloud.google.com/sql/docs/sqlserver/configure-private-ip#cross-forest-trusts).

---
## 2025-05-28

### Feature

Cloud SQL for SQL Server now offers the maximum server memory recommender.

Database instances running with an allocation of memory that's either too low or too high might experience performance issues.

The `max server memory (mb)` flag limits the amount of memory that Cloud SQL can allocate for its internal pools. You can manually set a value for this flag, or omit the flag and let Cloud SQL manage memory limits for you automatically.

For more information, see [Optimize maximum server memory usage](https://cloud.google.com/sql/docs/sqlserver/recommender-maximum-server-memory).

---
