# NetApp Volumes

## 2026-12-10

### Feature

Google Cloud NetApp Volumes lets you test Active Directory policy connections
for the Flex Unified Default-mode service level in General Availability
([GA](https://cloud.google.com/products#product-launch-stages)). You can use the
Google Cloud console to verify that a policy connects to Active Directory and to
troubleshoot configuration errors. For more information, see
[Test the Active Directory policy connection](https://docs.cloud.google.com/netapp/volumes/docs/configure-and-use/active-directory/test-ad-policy-connection).

---
## 2026-12-03

### Feature

Google Cloud NetApp Volumes supports Flex Unified large capacity pools with 12
endpoints in allow-listed General Availability (GA). These zonal pools provide
higher capacity, throughput, and IOPS than pools with 6 endpoints.

To request allowlist access, contact [sales](https://cloud.google.com/contact).
For more information about limits for Flex Unified large capacity pools, see
[Feature comparison](https://docs.cloud.google.com/netapp/volumes/docs/discover/service-levels#feature-comparison).

---
## 2026-11-24

### Announcement

The Flex File service level for Google Cloud NetApp Volumes is no longer
available in the following regions:

* `asia-east2` (Hong Kong)
* `europe-central2` (Warsaw)
* `europe-west6` (Zurich)
* `europe-west10` (Berlin)
* `northamerica-south1` (Querétaro)
* `us-south1` (Dallas)

Other service levels remain available in `europe-west6` (Standard, Premium, and
Extreme) and `us-south1` (Flex Unified). For more information about available
regions, see
[Supported regions](https://docs.cloud.google.com/netapp/volumes/docs/discover/service-levels#supported_regions).

---
## 2026-11-23

### Announcement

Through December 31, 2026, Google Cloud NetApp Volumes sends email notifications
to the Google group for NetApp Volumes maintenance, in addition to
[Unified Maintenance](https://docs.cloud.google.com/unified-maintenance/docs/overview) alerts.
After December 31, 2026, NetApp Volumes no longer sends email notifications to
the Google group, and Unified Maintenance is the only source of planned
maintenance notifications.

For more information, see
[Monitor and plan for maintenance events](https://docs.cloud.google.com/netapp/volumes/docs/monitor/maintenance-events).

### Feature

Google Cloud NetApp Volumes is integrated with
[Unified Maintenance](https://docs.cloud.google.com/unified-maintenance/docs/overview). This integration
supports the Flex Unified, Flex File, Standard, Premium, and Extreme service
levels.

You can view upcoming and past planned maintenance events for your storage pools
in Cloud Hub, and track event logs and configure automated alerts in Cloud
Logging. For more information, see
[Monitor and plan for maintenance events](https://docs.cloud.google.com/netapp/volumes/docs/monitor/maintenance-events).

---
## 2026-10-30

### Announcement

Google Cloud NetApp Volumes now supports the Flex Unified service level,
including custom performance, in the following regions:

* northamerica-northeast1 (Montréal)
* northamerica-northeast2 (Toronto)

For more information about available regions, see [Supported regions](https://docs.cloud.google.com/netapp/volumes/docs/discover/service-levels#supported_regions).

---
## 2026-10-15

### Announcement

Google Cloud NetApp Volumes now supports the Flex Unified service level,
including custom performance, in the following region:

* europe-west8 (Milan)

For more information about available regions, see [Supported regions](https://docs.cloud.google.com/netapp/volumes/docs/discover/service-levels#supported_regions).

---
## 2026-10-14

### Feature

Google Cloud NetApp Volumes now lets you test Active Directory policy
connections for the Flex Unified service level in [Preview](https://cloud.google.com/products#product-launch-stages).
You can use the Google Cloud console to verify that a policy is properly
connected to the Active Directory service and troubleshoot configuration errors.
For more information, see [Test the Active Directory policy connection](https://docs.cloud.google.com/netapp/volumes/docs/configure-and-use/active-directory/test-ad-policy-connection).

---
## 2026-09-17

### Feature

Organization Policy Service custom constraints are available for Google Cloud
NetApp Volumes. You can use custom constraints to control how NetApp Volumes is
used in your organization. For example, you can restrict storage pool or volume
capacity, or enforce that storage pools are created only with Premium or Extreme
service levels.

For more information, see [Custom organization policy constraints](https://docs.cloud.google.com/netapp/volumes/docs/secure-control-access/custom-constraints).

---
## 2026-09-15

### Announcement

Effective September 15, 2026, you can't create new Flex File storage pools, but
existing pools remain supported. Support for the Flex File service level of
Google Cloud NetApp Volumes ends on June 15, 2027. You must migrate your data
from Flex File to the Flex Unified service level. For more information, see
[Migration to Flex Unified service level](https://docs.cloud.google.com/netapp/volumes/docs/get-started/migration-to-flex-unified).

---
## 2026-09-09

### Announcement

Google Cloud NetApp Volumes now supports the Flex Unified service level in the
following regions:

* asia-east1 (Taiwan)
* australia-southeast2 (Melbourne)
* europe-southwest1 (Madrid)

For more information about available regions, see [Supported regions](https://docs.cloud.google.com/netapp/volumes/docs/discover/service-levels#supported_regions).

---
## 2026-08-31

### Feature

The manual QoS feature is generally available for the Flex Unified service
level. For more information, see [Manual QoS](https://docs.cloud.google.com/netapp/volumes/docs/performance/optimize-performance#manual_qos).

---
## 2026-08-18

### Announcement

Google Cloud NetApp Volumes is now Canada Controlled Goods (CCG) compliant for
the Standard, Premium, and Extreme service levels. For more information, see
[Compliance](https://docs.cloud.google.com/netapp/volumes/docs/compliance).

---
## 2026-08-06

### Feature

The thick clone (thin clone split) feature is generally available (GA) for the
Flex Unified Default-mode service level. For more information, see
[Manage volume clones](https://docs.cloud.google.com/netapp/volumes/docs/configure-and-use/volumes/manage-volume-clones).

---
## 2026-07-02

### Feature

The Flex Unified service level supports the optional feature [Block volume from deletion when clients are connected](https://docs.cloud.google.com/netapp/volumes/docs/configure-and-use/volumes/overview#block-volume-deletion) for both block and file volumes. This option is
required for using NetApp Volumes with Google Cloud VMware Engine (GCVE)
datastores. When this option is enabled, it prevents the deletion of a volume if
the volume is mounted as a GCVE datastore.

### Feature

The Flex Unified Default-mode service level supports the thick clone (thin clone
split) feature in Preview. For more information, see [Manage volume clones](https://docs.cloud.google.com/netapp/volumes/docs/configure-and-use/volumes/manage-volume-clones).

---
## 2026-06-09

### Feature

The backup capabilities for [ONTAP-mode](https://docs.cloud.google.com/netapp/volumes/docs/ontap/overview#about_ontap-mode)
are generally available (GA). For more information, see [About backups](https://docs.cloud.google.com/netapp/volumes/docs/protect-data/about-backups).

### Feature

Google Cloud NetApp Volumes remote Model Context Protocol (MCP) server is
generally available. NetApp Volumes remote MCP server lets you manage storage
pools, volumes, backup vaults, backup policies, backups, and snapshots from
LLMs, AI applications, and AI-enabled development platforms. For more
information, see [Use the NetApp Volumes remote MCP server](https://docs.cloud.google.com/netapp/volumes/docs/deploy-use-cases/mcp/use-netapp-mcp)
and [NetApp Volumes MCP Reference](https://docs.cloud.google.com/netapp/volumes/docs/reference/mcp).

---
## 2026-06-02

### Announcement

Google Cloud NetApp Volumes Flex Unified service level is available with
limited performance in the following region:

* us-east5 (Columbus)

For more information about limited performance regions, see [Supported regions for Flex Unified limited performance](https://docs.cloud.google.com/netapp/volumes/docs/discover/service-levels#supported_regions_for_flex_unified_limited_performance).

---
## 2026-05-18

### Feature

Google Cloud NetApp Volumes Flex Unified service level is available with
limited performance in the following regions:

* asia-northeast1 (Tokyo)
* europe-west2 (London)
* europe-west9 (Paris)
* us-west2 (Los Angeles)
* us-west3 (Salt Lake City)

For more information about limited performance regions, see [Key features](https://docs.cloud.google.com/netapp/volumes/docs/discover/overview#key_features)
and [Supported regions for Flex Unified limited performance](https://docs.cloud.google.com/netapp/volumes/docs/discover/service-levels#supported_regions_for_flex_unified_limited_performance).

### Feature

Google Cloud NetApp Volumes Flex Unified service level is available in the
following region:

* us-south1 (Dallas)

For more information about available regions, see [Supported regions](https://docs.cloud.google.com/netapp/volumes/docs/discover/service-levels#supported_regions).

### Feature

The replication features, such as [external](https://docs.cloud.google.com/netapp/volumes/docs/protect-data/replicate-ontap/overview#about_external_replication),
in-region, cross-region, and cross-project replication, are generally available
(GA) for Flex Unified volumes across all supported protocols. For more
information, see [About volume replication](https://docs.cloud.google.com/netapp/volumes/docs/protect-data/about-volume-replication).

### Feature

ONTAP-mode supports S3 endpoints on NFS and SMB volumes, thick clone splitting,
and advanced or diagnostic privilege levels as generally available (GA)
features. The [backup](https://docs.cloud.google.com/netapp/volumes/docs/protect-data/about-backups)
capabilities are also available in Preview. For more information, see
[ONTAP-mode S3 multiprotocol support](https://docs.cloud.google.com/netapp/volumes/docs/discover/features#ontap-mode_s3_multiprotocol_support)
and [Allowed ONTAP actions](https://docs.cloud.google.com/netapp/volumes/docs/ontap/manage-ontap#allowed_ontap_actions).

---
## 2026-04-17

### Feature

The ONTAP-mode for the Flex Unified pools is generally available (GA). For more
information about this new mode, see [About ONTAP-mode](https://docs.cloud.google.com/netapp/volumes/docs/ontap/overview#about_ontap-mode).

### Feature

Google Cloud NetApp Volumes Flex Unified service level is generally available
(GA) for NFS, SMB, and NVMe/TCP protocols. For more information,
see [Key features](https://docs.cloud.google.com/netapp/volumes/docs/discover/overview#key_features).

### Feature

The large capacity volumes feature, a file-only solution with NFS and SMB
protocols for massive datasets, is generally available (GA) for the Flex Unified
service level. For more information, see [Large capacity volumes](https://docs.cloud.google.com/netapp/volumes/docs/configure-and-use/volumes/overview#large-capacity-volumes).

---
## 2026-03-02

### Feature

Google Cloud NetApp Volumes supports Producer VPC spokes with Network
Connectivity Center, a generally available feature. For more information, see
[Connect additional networks with NCC](https://docs.cloud.google.com/netapp/volumes/docs/get-started/quickstarts/connect-additional-networks#connect-additional-networks-with-ncc).

---
## 2026-02-25

### Feature

Google Cloud NetApp Volumes supports Flex Unified large volumes in Preview, a
file-only solution with NFS and SMB protocols for massive datasets. This option
allows storage pools up to 20 PiB, and delivers up to 22 GiBps throughput and
750,000 IOPS. For more information, see
[Key features](https://docs.cloud.google.com/netapp/volumes/docs/discover/overview#key_features).

### Feature

The Customer Managed Encryption Keys (CMEK) for backup feature is generally
available for Standard, Premium, and Extreme service levels, and in Preview
for the Flex Unified service level. For more information, see
[Backup encryption with CMEK](https://docs.cloud.google.com/netapp/volumes/docs/protect-data/about-backups#backup_encryption_with_cmek).

### Feature

Google Cloud NetApp Volumes supports a new operational mode for Flex Unified
pools in Preview. ONTAP-mode provides direct API access to the underlying ONTAP
cluster, and supports both file and block volumes, and large volume pools. For
more information about managing different features, see
[About ONTAP-mode](https://docs.cloud.google.com/netapp/volumes/docs/ontap/overview#about_ontap-mode).

### Feature

The block storage with iSCSI protocol is generally available for the Flex
Unified service level. For more information, see
[Block storage](https://docs.cloud.google.com/netapp/volumes/docs/discover/features#block_storage).

### Feature

Google Cloud NetApp Volumes supports Flex Unified File service level with both
NFS and SMB protocols in Preview. For more information, see
[Key features](https://docs.cloud.google.com/netapp/volumes/docs/discover/overview#key_features).

---
## 2026-02-06

### Feature

Google Cloud NetApp Volumes supports the all-squash feature for NFS exports.
This option lets you enhance security by mapping all client user IDs to a single
anonymous user ID (`UID=65534`). For more information, see [User ID squashing](https://docs.cloud.google.com/netapp/volumes/docs/connect-clients/connect-nfs-clients#user_id_squashing).

---
## 2025-12-19

### Feature

Google Cloud NetApp Volumes supports Customer Managed Encryption Keys (CMEK) for
backup in allow-listed General Availability (GA). This feature is available for
Standard, Premium, and Extreme service levels. For more information, see
[Backup encryption with CMEK](https://docs.cloud.google.com/netapp/volumes/docs/protect-data/about-backups#backup_encryption_with_cmek).

### Feature

Google Cloud NetApp Volumes supports prepopulation and write-back for FlexCache.
For more information, see [Cache prepopulation](https://docs.cloud.google.com/netapp/volumes/docs/configure-and-use/volumes/cache-ontap-volumes/overview#cache_prepopulation)
and [Write-back](https://docs.cloud.google.com/netapp/volumes/docs/configure-and-use/volumes/cache-ontap-volumes/overview#write-back).

---
## 2025-11-21

### Announcement

Google Cloud NetApp Volumes offers volume replication between the following
region pairs for Standard, Premium, and Extreme service levels:

* `europe-west4` (Netherlands) and `europe-west6` (Zurich)

For more information, see [About volume replication](https://docs.cloud.google.com/netapp/volumes/docs/protect-data/about-volume-replication).

---
## 2025-11-12

### Feature

Google Cloud NetApp Volumes supports the all-squash feature for NFS exports.
This option lets you enhance security by mapping all client user IDs to a single
anonymous user ID (`UID=65534`). For more information, see [User ID
squashing](https://docs.cloud.google.com/netapp/volumes/docs/connect-clients/connect-nfs-clients#user_id_squashing).

---
## 2025-11-06

### Feature

Google Cloud NetApp Volumes supports the block storage feature with iSCSI
protocol in allow-listed General Availability (GA) for the Flex service level of
the **Unified** type. For more information, see
[Block storage](https://docs.cloud.google.com/netapp/volumes/docs/discover/features#block_storage).

---
## 2025-10-01

### Feature

The manual QoS feature is now generally available for Google Cloud NetApp Volumes, supporting the Standard, Premium, and Extreme service levels. For more information, see [Manual QoS](https://docs.cloud.google.com/netapp/volumes/docs/performance/optimize-performance#manual_qos).

---
## 2025-09-26

### Feature

Selective file restore feature is now generally available for Google Cloud NetApp Volumes, supporting the Standard, Premium, and Extreme service levels. For more information, see [Selective file restore](https://docs.cloud.google.com/netapp/volumes/docs/protect-data/about-backups#selective_file_restore).

---
## 2025-09-24

### Feature

Google Cloud NetApp Volumes now supports the FlexCache feature in allow-listed General Availability (GA) for the Premium and Extreme service levels. For more information, see [FlexCache](https://cloud.google.com/netapp/volumes/docs/discover/features#flexcache).

---
## 2025-09-05

### Feature

The auto-tiering feature for the Flex service level is now generally available for custom-performance Flex zonal pools. For more information, see [Manage auto-tiering](https://cloud.google.com/netapp/volumes/docs/configure-and-use/volumes/manage-auto-tiering).

---
## 2025-08-25

### Feature

Google Cloud NetApp Volumes now supports the external replication feature in allow-listed General Availability (GA) for Standard, Premium, and Extreme service levels. This feature uses bi-directional SnapMirror to replicate data between ONTAP-based systems and NetApp Volumes. For more information, see [About external replication](https://cloud.google.com/netapp/volumes/docs/protect-data/replicate-ontap/overview#about_external_replication).

---
## 2025-08-19

### Changed

Large capacity volumes now support a maximum capacity of 3 PiB. For more information, see [Large capacity volumes](https://cloud.google.com/netapp/volumes/docs/configure-and-use/volumes/overview#large-capacity-volumes).

---
## 2025-08-07

### Changed

For the Flex service level, the storage pool and volume now support a maximum capacity of 300 TiB. For more information, see [Service levels](https://cloud.google.com/netapp/volumes/docs/discover/service-levels).

---
## 2025-07-31

### Feature

Google Cloud NetApp Volumes now supports organization policy for Customer Managed Encryption Keys (CMEK). For more information, see [CMEK organization policy](https://cloud.google.com/netapp/volumes/docs/configure-and-use/cmek/cmek-overview#cmek_organization_policy).

---
## 2025-07-29

### Feature

Google Cloud NetApp Volumes is now integrated with NetApp BlueXP Connector. For more information, see [NetApp Volumes integration with BlueXP](https://cloud.google.com/netapp/volumes/docs/discover/features#netapp-volumes-integration-with-bluexp).

---
## 2025-07-25

### Feature

Google Cloud NetApp Volumes now supports cross-project cross-region replication for Standard, Premium, and Extreme service levels. This feature is generally available for allow-listed users. For more information, see [About volume replication](https://cloud.google.com/netapp/volumes/docs/protect-data/about-volume-replication).

### Feature

Google Cloud NetApp Volumes now supports volume backups for large capacity volumes. This feature is now generally available. For more information, see [About backups](https://cloud.google.com/netapp/volumes/docs/protect-data/about-backups).

---
## 2025-07-22

### Feature

Google Cloud NetApp Volumes now supports multi-VPC peering for all service levels. For more information, see [Connect additional networks](https://cloud.google.com/netapp/volumes/docs/get-started/quickstarts/connect-additional-networks).

---
