# Backup and DR

## 2026-12-07

### Security

These updates are only available in Backup and DR version 11.0.17.520 and later.
To get these updates, upgrade your backup/recovery appliance and Backup and DR
agent to version 11.0.17.520 or later.

The following security updates are available for the backup/recovery appliance:

* Applied security mitigations for Java runtime services on the appliance.
* Hardened authentication handling and input validation on the appliance.
* Enhanced input validation and query safety across backend services on the
  appliance.
* Hardened configuration and data parsing across Java services on the appliance.
* Strengthened network validation, internal service isolation, and file handling
  across management services on the appliance.
* Updated root certificate authority (CA) bundles on the appliance image.

The following security updates are available for the Backup and DR agent:

* Hardened database connectors and scripts for the Backup and DR agent on Linux
  and Windows. This update improves input validation, file handling, and
  credential protection across supported database workloads.
* Applied additional security hardening and stability improvements to components
  of the Backup and DR agent on Linux and Windows.

The following library updates are available for the backup/recovery appliance:

* Upgraded Java application libraries on the appliance, including Eclipse Jetty,
  Apache Tomcat, Jackson, Google Guava, and Bouncy Castle, to remediate
  reported security vulnerabilities.
* Upgraded the Go runtime, gRPC libraries, the Google Cloud CLI, and Ops Agent
  packages across storage and management services on the appliance to address
  reported vulnerabilities.
* Updated the Linux kernel and base operating system packages on the appliance
  to address reported security vulnerabilities.

For upgrade instructions, see
[Update backup/recovery appliances](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/update-appliance)
and
[Upgrade Backup and DR agent](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/manage-agent#upgrade-agent).

### Fixed

These fixes are only available in Backup and DR version 11.0.17.520 and later.
To get these fixes, upgrade your backup/recovery appliance and Backup and DR
agent to version 11.0.17.520 or later.

The following fixes are available for the backup/recovery appliance:

* Fixed log cleanup on the appliance to reliably remove expired log, core, and
  staged diagnostic files from the dumps partition before disk usage reaches the
  80% alert threshold.
* Added batched daily cleanup of orphaned metadata records for virtual disks to
  help prevent database lock timeouts and write-ahead log (WAL) spikes on
  appliances with large backlogs.
* Improved stability and reliability across storage, scheduling, and discovery
  services on the appliance, including handling for expanded volumes.

The following fixes are available for the Backup and DR agent:

* For Oracle, fixed backups of the `spfile` parameter file for remote Real
  Application Clusters (RAC) during Automatic Storage Management (ASM) clone
  operations. This update added support for symlinked Oracle Home and Grid Home
  paths in clone and Pluggable Database (PDB) refresh workflows. The update also
  fixed parsing of process headers on Red Hat Enterprise Linux (RHEL) 7 during
  application mounts.
* For IBM Db2, updated how the agent resolves instance home directories to use
  system directory lookups with the `getent` command. This fix improves
  reliability during backup, post-backup, and cancellation operations for
  accounts managed by Lightweight Directory Access Protocol (LDAP), System
  Security Services Daemon (SSSD), Active Directory, and Network Information
  Service (NIS).
* For MariaDB and MySQL, fixed resolution of symlinked base directories,
  propagation of job identifiers during backup freezes, and discovery of binary
  logs for point-in-time recovery (PITR).
* For SAP MaxDB, fixed parsing of interactive output from the `dbmcli` utility
  and path resolution for the `xinstinfo` command. This update also fixed retry
  handling for no-recovery mounts and for bringing databases online.
* For SAP IQ (formerly Sybase IQ), fixed permissions for temporary job
  directories during Changed Block Tracking (CBT) restores and application-aware
  mounts.
* For SAP ASE (formerly Sybase ASE), fixed pattern matching for striped dump
  filenames and hyphenated database names.

For upgrade instructions, see
[Update backup/recovery appliances](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/update-appliance)
and
[Upgrade Backup and DR agent](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/manage-agent#upgrade-agent).

### Feature

This update is only available in Backup and DR version 11.0.17.520 and later. To
get this update, upgrade your backup/recovery appliance and Backup and DR agent
to version 11.0.17.520 or later.

The Backup and DR agent expands Linux Changed Block Tracking (CBT) support to 88
additional qualified kernels on Red Hat Enterprise Linux (RHEL) 8, RHEL 9,
RHEL 10, and Rocky Linux. These kernel updates cover RHEL 8.8 SAP, RHEL and
Rocky Linux 8.10, RHEL 9.2 SAP, RHEL 9.4 SAP, RHEL 9.6 SAP, RHEL and
Rocky Linux 9.8, and RHEL 10.2. For more information, see
[Backup and DR supported operating systems and kernels](https://docs.cloud.google.com/backup-disaster-recovery/docs/reference/backupdr-supported-os-kernels),
[Update backup/recovery appliances](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/update-appliance),
and
[Upgrade Backup and DR agent](https://docs.cloud.google.com/backup-disaster-recovery/management-console/configuration/manage-agent#upgrade-agent).

---
## 2026-11-17

### Feature

Support for automating resource protection for Compute Engine instances and
disks at scale in Backup and DR is generally available (GA). By using
auto-protection policies and resource labels, you can automatically assign a
backup plan to qualifying resources across projects based on user-defined
labels. For more information, see
[Automate resource protection](https://docs.cloud.google.com/backup-disaster-recovery/docs/protect/automate-protection).

---
## 2026-11-11

### Announcement

Documentation for Backup and DR for the management console uses a
dedicated navigation structure to separate appliance management console
guides from Google Cloud console documentation. For more information, see
[About Backup and DR for the management console](https://docs.cloud.google.com/backup-disaster-recovery/docs/concepts/management-console)
and
[Backup and DR for the management console overview](https://docs.cloud.google.com/backup-disaster-recovery/management-console/concepts/backupdr-for-workloads).

---
## 2026-11-02

### Feature

Support for automating resource protection for Compute Engine instances and
disks at scale in Backup and DR is generally available (GA). By using
auto-protection policies and resource labels, you can automatically assign a
backup plan to qualifying resources across projects based on user-defined
labels. For more information, see
[Automate resource protection](https://docs.cloud.google.com/backup-disaster-recovery/docs/protect/automate-protection).

---
## 2026-10-30

### Feature

**Note:** These fixes and updates are available starting with Backup and DR
release 11.0.17.508. These fixes aren't rolled out to the 11.0.16 release. To
receive these updates, upgrade the backup/recovery appliance to version 11.0.17.

The following feature is available for the Backup and DR agent:

* Expanded Linux Changed Block Tracking (CBT) support across kernel updates for
  Red Hat Enterprise Linux (RHEL) 8, RHEL 9, and RHEL 10 distributions. For more
  information, see
  [Backup and DR supported operating systems and kernels](https://docs.cloud.google.com/backup-disaster-recovery/docs/reference/backupdr-supported-os-kernels).

### Security

**Note:** These fixes and updates are available starting with Backup and DR
release 11.0.17.508. These fixes aren't rolled out to the 11.0.16 release. To
receive these updates, upgrade the backup/recovery appliance to version 11.0.17.

The following security updates are available for the backup/recovery appliance:

* Addressed multiple input sanitization vulnerabilities, including SQL injection
  and OS command injection, across appliance backend services and management
  workflows.
* Strengthened TLS, certificate truststore, and SSH host key validation across
  appliance and cluster communications.
* Remediated authorization and validation vulnerabilities in policy option
  management and host lookup workflows.
* Addressed memory safety and access control vulnerabilities in appliance
  storage management services.

The following security updates are available for the Backup and DR agent:

* Strengthened local device access controls for Linux Changed Block Tracking
  (CBT) components to prevent unprivileged local access.
* Improved temporary file creation, path verification, and file permission
  handling across Linux and Windows Backup and DR agents to mitigate symlink race
  conditions and local privilege escalation vulnerabilities.
* Hardened Oracle and IBM Db2 database integration scripts on protected hosts to
  improve credential and directory permission handling during recovery and
  migration workflows.
* Addressed memory handling vulnerabilities and refined system logging rules in
  Linux Backup and DR agent components.

The following library updates are available for the backup/recovery appliance:

* Upgraded the Java runtime environment and third-party application libraries on
  the appliance to remediate reported security vulnerabilities.
* Updated base operating system and database packages across
  backup/recovery appliance and management server images to mitigate reported
  vulnerabilities.

### Feature

You can now edit existing backup plans for Cloud SQL instances to update
settings such as backup rules and maximum custom on-demand retention periods.
To learn more, see
[Back up Cloud SQL instances to a backup vault](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/sql/csql-backup).

### Fixed

**Note:** The following fixes and updates are available starting with Backup and DR
release 11.0.17.507. These fixes aren't rolled out to the 11.0.16 release. To
receive the following updates, upgrade your backup/recovery appliance to version 11.0.17.

The following issues are resolved for the backup/recovery appliance:

* Application discovery and management API requests can
  time out when multiple discovery operations run concurrently.
* Hostnames containing special characters prevented active
  jobs from being accurately detected during Backup and DR agent upgrade
  pre-checks.
* Excessive informational log messages in
  appliance service logs when replication optimization was turned off.
* Appliance image packaging issue by including required system
  libraries for fresh appliance deployments.

The following issue is resolved for the Backup and DR agent:

* Scheduling conflict where concurrent database log backups and full
  database backups, such as SAP Sybase IQ and SAP MaxDB backups, can interrupt
  an in-progress backup job.

### Deprecated

**Note:** These fixes and updates are available starting with Backup and DR
release 11.0.17.508. These fixes aren't rolled out to the 11.0.16 release. To
receive these updates, upgrade the backup/recovery appliance to version 11.0.17.

The following deprecation applies to the Backup and DR agent:

* Deprecated support for end-of-life and non-Extended Update Support (non-EUS)
  Red Hat Enterprise Linux (RHEL) and SUSE Linux Enterprise Server (SLES)
  releases. For more information, see
  [Backup and DR supported operating systems and kernels](https://docs.cloud.google.com/backup-disaster-recovery/docs/reference/backupdr-supported-os-kernels).

---
## 2026-09-30

### Deprecated

Support for backing up and restoring workloads managed via the legacy appliance management console is deprecated.

Key milestones for this deprecation include the following:

* **End of Support for New Backups**: After September 30, 2027, you will no longer be able to run new backups using the legacy stack.
* **End of Standard Restores**: Support for standard restores, exports, and migrations using the legacy appliance management console continues till March 31, 2028.

For more information, see [Deprecations](https://docs.cloud.google.com/backup-disaster-recovery/docs/deprecations).

---
## 2026-09-26

### Security

**Note:** These fixes and updates are available starting with Backup and DR release 11.0.17.496. These fixes are not rolled out to the 11.0.16 release; we recommend upgrading the backup/recovery appliance to version 11.0.17 to receive these updates.

**Security Bulletin – Appliance:**

* Addressed multiple input sanitization vulnerabilities, including SQL injection and cross-site scripting (XSS), across appliance platform server utilities.
* Remediated an authorization and validation vulnerability in user management workflows.

**Security Bulletin – Host Agent:**

* Strengthened local RPC interface access controls and improved credential isolation between concurrent backup jobs on the Host Agent.
* Hardened database layer against command injection, path traversal, and unauthorized directory permission modifications.
* Remediated local privilege escalation vulnerabilities in Oracle and SAP HANA host agent environment and profile handling.
* Improved temporary file creation and link handling across Windows and Linux Host Agents to mitigate symlink race conditions.
* Addressed buffer overflow vulnerabilities in Linux Host Agent components.

**Libraries Bugs (Appliance):**

* Upgraded third-party runtime and application libraries (including Go and Java packages such as Netty and Jackson Databind) on the appliance management server.
* Updated the Linux kernel and base operating system packages across Backup and DR appliance virtual machine images to mitigate reported vulnerabilities.

### Fixed

**Note:** These fixes and updates are available starting with Backup and DR release 11.0.17.496. These fixes are not rolled out to the 11.0.16 release; we recommend upgrading the backup/recovery appliance to version 11.0.17 to receive these updates.

These issues have been resolved for the Host Agent:

* Resolved an issue where Oracle ASM backups failed with the error "Failed to create ASM staging disk group".
* Resolved an issue causing Oracle RAC database restores to fail with error 6407 due to invalid node names in the nodelist.
* Fixed a PostgreSQL backup failure during snapshot preparation where the database user lacked execute permissions on `pg_backup_start`.
* Corrected an issue where the Oracle mount process was unable to locate the undo catalog configuration file.
* Improved Oracle backup metadata processing to support databases containing a large volume of datafiles.
* Resolved an issue where discovery of SAP Sybase instances failed when multiple instances were configured under different user accounts.
* Fixed an issue causing PostgreSQL database discovery to fail during host agent discovery workflows.
* Resolved an issue that prevented successful discovery of MySQL database applications.

### Change

**Note:** These fixes and updates are available starting with Backup and DR release 11.0.17.496. These fixes are not rolled out to the 11.0.16 release; we recommend upgrading the backup/recovery appliance to version 11.0.17 to receive these updates.

**Non-Breaking Changes (Host Agent):**

* Modernized host agent database integration scripts for IBM Db2, MySQL, MariaDB, SAP Sybase IQ, and MaxDB to standard Bash execution for improved stability and security hardening.

### Feature

**Note:** These fixes and updates are available starting with Backup and DR release 11.0.17.496. These fixes are not rolled out to the 11.0.16 release; we recommend upgrading the backup/recovery appliance to version 11.0.17 to receive these updates.

These features are now available for the Host Agent:

* Added Linux Changed Block Tracking (CBT) support for Red Hat Enterprise Linux (RHEL) 10 OS family kernels.
* Expanded Linux Changed Block Tracking (CBT) support across the latest kernel updates for RHEL 8, RHEL 9, and RHEL 10 distributions.

---
## 2026-09-21

### Announcement

Beginning September 21, 2026, the Backup and DR API
(`backupdr.googleapis.com`) is automatically enabled in a project whenever any
of the following APIs are enabled:

* Compute Engine API (`compute.googleapis.com`)
* Cloud SQL Admin API (`sqladmin.googleapis.com`)
* AlloyDB for PostgreSQL API (`alloydb.googleapis.com`)
* Filestore API (`file.googleapis.com`)

This update provides seamless access to enhanced backup and disaster recovery
options with reduced onboarding friction. To avoid conflicts in environments
where the API was intentionally kept disabled or where strict governance is
required, automatic enablement respects existing controls:

* Resource usage restrictions configured using the
  `constraints/gcp.restrictServiceUsage` organization policy constraint.
* Assured Workloads folders with configured service boundary restrictions.
* Project-level or organization-level opt-out requests submitted before the
  launch date.

---
## 2026-09-16

### Feature

You can now use auto-protection policies and resource labels to automatically protect Compute Engine instances and Persistent Disks at scale in Backup and DR. This feature allows you to automatically assign a backup plan to qualifying resources across projects based on user-defined labels. This feature is in **Preview**. For more information, see [Automate resource protection](https://docs.cloud.google.com/backup-disaster-recovery/docs/protect/automate-protection).

---
## 2026-09-14

### Feature

You can now monitor restore jobs for Filestore instances directly
from the Backup and DR **Jobs** page in the Google Cloud console. When you
trigger a restore on a Filestore instance, Backup and DR
automatically tracks the job progress and status.

For more information, see
[Restore a Filestore instance from a backup vault](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/filestore/filestore-instance-restore)
and
[Monitor backup and restore jobs in Google Cloud console](https://docs.cloud.google.com/backup-disaster-recovery/docs/monitor-reports/monitor-jobs-console).

---
## 2026-09-01

### Feature

Backup vault support for AlloyDB for PostgreSQL instances encrypted with customer-managed encryption keys (CMEK) is generally available (GA), providing immutable and indelible storage with enforced retention. For more information, see [Encrypt AlloyDB for PostgreSQL cluster backups](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/alloydb/alloydb-backup#alloydb-encryption-context).

Announcing the general availability (GA) of cross-region backups for AlloyDB for PostgreSQL clusters. You can now protect AlloyDB for PostgreSQL clusters against regional outages by storing backups in a distinct secondary region of your choice. To learn more, see [Backup vaults for immutable and indelible backups](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/alloydb/alloydb-backup#backup-vaults-for-immutable-and-indel-backups).

---
## 2026-08-24

### Feature

Backup vault support for Filestore instances encrypted with customer-managed encryption keys (CMEK) is now generally available (GA). When you back up Filestore instances to a CMEK-enabled backup vault, the backups are encrypted using the backup vault CMEK key.

For more information, see [Customer-managed encryption keys (CMEK)](https://docs.cloud.google.com/backup-disaster-recovery/docs/concepts/cmek), [Back up Filestore instances to a backup vault](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/filestore/filestore-instance-backup), and [Restore a Filestore instance from a backup vault](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/filestore/filestore-instance-restore).

---
## 2026-08-17

### Announcement

Beginning November 1, 2026, Backup and DR will automatically apply a project-level lien to any project containing a backup vault with backups protected by enforced retention. To secure project liens against unauthorized removal and manage lien deletion securely, you can configure multi-party approval using Privileged Access Manager (PAM).

For more information, see [Protect project liens by using Privileged Access Manager](https://docs.cloud.google.com/backup-disaster-recovery/docs/configuration/project-liens-multi-party-approval) and [Protect projects with liens](https://docs.cloud.google.com/resource-manager/docs/project-liens).

---
## 2026-08-13

### Feature

You can now configure scheduled, application-consistent backups and point-in-time recovery (PITR) workflows for self-managed databases (including IBM Db2, SAP HANA, SAP ASE, SAP IQ, SAP MaxDB, PostgreSQL, MySQL, and MariaDB) running on Compute Engine Linux instances.

This feature uses the bring-your-own-script guest-flush framework to quiesce the database before snapshot creation, ensuring transaction consistency and eliminating data corruption risks. Additionally, you can configure dedicated Persistent Disk backups for database archive logs to enable point-in-time recovery.

For more information, see [Configure application-consistent backups](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/compute/application-consistent-backups-for-self-managed-databases).

---
## 2026-08-03

### Feature

You can now change the backup plan associated with a Cloud SQL instance. This allows you to switch an instance to a different backup plan, provided the new plan uses the same backup vault and is in the same region as the instance. This feature is available through the Google Cloud console and [gcloud CLI](https://docs.cloud.google.com/sdk/gcloud). To learn more, see [Change the associated backup plan for a Cloud SQL instance](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/sql/csql-backup#change-plan).

---
## 2026-07-30

### Feature

You can now configure **selective disk backup** for Compute Engine instances
in a backup plan to exclude specific attached non-boot disks from virtual
machine (VM) backups. You can configure selective disk backup by backing up
only the boot disk (`boot-disk-only`) or by excluding disks that match
specified label key-value pairs (`disk-exclusion-labels`). When you restore a
VM from a selective disk backup, only the protected disks are restored.

Additionally, you can now perform a **selective disk restore** from a
Compute Engine instance backup by selecting the **Individual disk** restore
scope. This allows you to selectively restore an individual protected disk from
an instance backup to create a new Persistent Disk volume without restoring the entire VM instance.

For more information, see [Selective disk backup for Compute Engine instances](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/compute/compute-instance-backup#selective-disk-backup),
[Restore limitations for selective disk backups](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/compute/compute-instance-restore#restore-from-selective-disk-backup), and
[Perform a selective disk restore from a Compute Engine instance backup](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/compute/disk-restore#restore-disk-from-compute-instance-backup).

---
## 2026-07-24

### Feature

You can now use Model Context Protocol (MCP) servers with Backup and DR Service to connect AI assistants and applications—such as the Gemini CLI, ChatGPT, or Claude—with your backup environment. Using either the local or remote MCP server, you can use natural language prompts to perform and automate Backup and DR tasks, such as creating backup plans, triggering on-demand backups, and managing backup vaults. Comprehensive reference documentation is also available with detailed specifications, input and output schemas, and sample invocation commands for all available MCP tools.

For more information, see the following:

* [Use the Backup and DR remote MCP server](https://docs.cloud.google.com/backup-disaster-recovery/docs/integrations/remote-mcp)
* [Backup and DR MCP reference](https://docs.cloud.google.com/backup-disaster-recovery/docs/reference/mcp)

---
## 2026-07-10

### Feature

Cloud SQL enhanced backups now supports custom on-demand backups. You can
now initiate an on-demand backup with a custom retention period. To cap this
retention period, you can specify a maximum retention limit by using the
`max-custom-on-demand-retention-days` field when creating a backup plan.
Additionally, you can now create a backup plan without scheduled backup
rules, provided that the custom on-demand retention period is configured.

For more information, see [On-demand backups](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/sql/csql-backup#on-demand-backups) and [Create a backup plan with no backup rule](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/backup-plan-create#create-backup-plan-with-no-backup-rule).

### Feature

* You can now change the backup plan applied to an existing AlloyDB for PostgreSQL cluster,
  provided that the new backup plan uses the same backup vault and is in the same
  region as the AlloyDB for PostgreSQL cluster. For more information, see
  [Change a backup plan](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/alloydb/alloydb-backup#change-plan).
* You can now take **on-demand backups with custom retention** of your AlloyDB for PostgreSQL cluster
  at any time, independently of your *scheduled backups*. For more information,
  see [Create an on-demand backup](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/alloydb/alloydb-backup#create_an_on-demand_backup).

---
## 2026-06-23

### Feature

You can now configure application-consistent backups for Compute Engine
instances directly through the Google Cloud Console. This enhancement
allows you to enable Guest Flush or VSS options within Backup Plans,
ensuring data integrity for applications running on Linux or Windows
VMs during the backup process. The [Back up Compute Engine instances](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/compute/compute-instance-backup) documentation has been updated with instructions on how to create and modify
backup plans to use this feature.

### Feature

Announcing the general availability (GA) of cross-region backups for
Backup and DR Service. Customers can now protect Compute Engine instances,
Compute Engine disks, and Filestore instances against regional
outages by storing backups in a distinct secondary region of their choice.
This functionality enhances disaster recovery capabilities, provides a
cost-effective way to ensure regional resilience, and helps maintain
strict control over data residency. To learn more, see
[Backup vaults for immutable and indelible backups](https://docs.cloud.google.com/backup-disaster-recovery/docs/concepts/backup-vault#regions).

---
## 2026-06-18

### Feature

Backup vault support for Cloud SQL instances encrypted with customer-managed encryption keys (CMEK) is generally available (GA), providing immutable and indelible storage with enforced retention. For more information, see [Back up Cloud SQL instances to a backup vault](https://docs.cloud.google.com/backup-disaster-recovery/docs/cloud-console/sql/csql-backup).

---
## 2026-05-28

### Feature

You can now view the Google Cloud Backup and DR Service protection summary at
the organization and folder levels. To learn more about protection summary, see
[Find unprotected resources using protection summary](https://docs.cloud.google.com/backup-disaster-recovery/docs/backup-admin/protection-summary).

---
## 2026-05-18

### Feature

You can now use Protection Summary to identify and fix data protection gaps at
both Folder and Org levels.

---
## 2026-05-15

### Feature

Backup and DR Service now supports customer-managed encryption keys (CMEK)
for Cloud SQL enhanced backups. This allows you to protect your
Cloud SQL backups using the same KMS key as the source instance, with
decoupled IAM permissions anchored to the Backup and DR Service service
agent.

---
## 2026-05-14

### Feature

These features are now available:

* Replication Optimization: Introduced a deletion replication optimization for
  AGM-BA to reduce operational blockages and improve platform performance.
* Expanded Linux Support: Qualified Linux CBT support has been added for
  specific kernel versions of RHEL 8
  (ranging from 4.18.0-477.128.1 to 4.18.0-553.117.1) and
  RHEL 9 (ranging from 5.14.0-284.156.1 to 5.14.0-611.47.1),
  including dedicated support for the SAP OS family, notably
  RHEL 9.6 for SAP kernels from 5.14.0-570.64.1 to 5.14.0-570.106.1.

SAP HANA Restore Enhancements: Enhanced restore functionality to support
alternate host restores and optimized subsequent backups to prevent full
backups after an alternate host restore.

### Security

Tomcat Vulnerability Mitigation: Upgraded Apache Tomcat to version 9.0.117 to
address several high-severity vulnerabilities, including CVE-2026-24734,
CVE-2026-34487, and CVE-2026-29146.

### Fixed

These issues have been resolved:

* vCenter Connectivity: Resolved a critical regression where similarities in IP
  prefixes caused the Backup Appliance (BA) to incorrectly identify ESX host
  alternate IPs as potential hostnames for vCenter, leading to server-side
  certificate validation failures.
* SAP HANA Backups: Fixed a hang in the dd command during SAP HANA Backint
  backups by implementing a utility to detect and clean non-printable or binary
  characters from catalog files.
* Resource Cleanup: Improved the reliability of the appliance by ensuring
  loopback devices are properly removed following failed Onvault NFS restore jobs.
* Restore Stability: Addressed intermittent "Image not found" errors (Error 1263)
  during restore operations and implemented an early exit in omdtool to prevent
  gRPC cleanup crashes.
* Backup Management: Corrected an issue where empty vdiskname entries in the
  appvdisk table blocked automated cleanup for PDSnap backups and converted the
  vmtaskcompletiontimeout into a dynamic parameter for better flexibility.
* Reporting and UI: Enhanced reporting by adding pool names to ZFS listings and
  removed legacy agent download links from the index-post.html file.

---
## 2026-04-10

### Feature

Expanded OS Support: Qualified Linux Change Block Tracking (CBT) support for
multiple new RHEL 8 and 9 kernels, including versions 8.8, 8.10, 9.2, 9.4,
and 9.7.

Verbose Process Logging: Added enhanced verbose logging for fingerprint
computation and verification to assist in troubleshooting verification failures.

### Fixed

* HANA Backup and Restore Stability: Resolved HANA backup failures by improving
  the matching logic for alternate IP addresses and addressed restore job failures
  (error 5728) caused by missing configuration files during the database freeze
  phase.
* SAP IQ Log Management: Fixed an issue where SAP IQ log backups would fail
  due to invisible characters in temporary log file paths.
* Cleanup and Expiration Improvements: Resolved recurring cleanup job failures
  (error 1271) by ensuring failed backup images are assigned valid cloud
  credential IDs.
* Log Reliability and Diagnostics: Prevented root filesystem exhaustion by
  rate-limiting excessive UDSAgent logging during custom app activities.
  Additionally, the UDPINFO logging limit was increased to 10KB to prevent the
  truncation of large XML messages, facilitating better debugging.

### Security

Vulnerability Remediation: Addressed over 38 security vulnerabilities
identified in internal and customer scans, including remediations for
Kernel, OpenSSL, rsync, glibc, and OpenJDK packages.

---
## 2026-01-26

### Fixed

Backup/Recovery appliance non-disruptive update:

* Database Restore & Management: Resolved SAP HANA differential restore failures
  and Oracle "Mount and Migrate" disk eligibility issues, while enhancing Db2 log
  purging and HANA /etc/fstab cleanup.
* System Stability: Improved reliability by addressing gpdmgr memory leaks,
  preventing udpengine crashes during OnVault jobs, and enabling size-based log
  rotation.
* API & Infrastructure: Optimized host discovery and API performance, including
  support for duplicate VM names, subnet pagination, and the removal of deprecated
  NFS options.

---
## 2026-01-20

### Feature

Cost reports are now generally available for Backup and DR Service. Use cost reports
to view resource specific Backup & DR Billing costs to gain granular insights
into service spend and take actions to optimize resource allocation.

---
## 2026-01-07

### Announcement

Protection summary is now generally available for Backup and DR Service. Use
Protection summary to identify and fix data protection gaps across your projects.

### Feature

You can now use cost reports to view resource-specific Backup and DR
billing costs to gain granular insights into service spending and to take
actions to optimize resource allocation.

---
## 2025-12-22

### Feature

Enhanced performance for restore and clone of VMware VMs.

Expanded Linux CBT support for new kernels on RHEL 8 and 9.

### Security

Addressed multiple OpenSSH vulnerabilities, including CVE-2025-26465 and CVE-2025-26466.

### Fixed

Resolved issues with DB2 migration scripts and various SAP HANA backup failures, including differential and log backups.

Improved system stability and diagnostics by enhancing logging, adding log rotation, and correcting unit reporting in dashboards.

Corrected the data copy reporting for Persistent Disk (PD) based backups, ensuring it accurately reflects zero data copied.

---
## 2025-12-17

### Feature

Backup Vault: CMEK support for Compute Engine (GA) Backup Vault now supports
data protection for Compute Engine instances and Persistent Disks encrypted with
Customer-Managed Encryption Keys (CMEK). This capability is currently available
via Allow-list General Availability; please contact your Google Cloud sales
representative to request access.

---
## 2025-12-16

### Feature

Cloud SQL enhanced backups are now generally available (GA).
With enhanced backups, backups are managed and stored in a centralized backup
management project that leverages
[Backup and DR service](https://cloud.google.com/backup-disaster-recovery)
to provide enforced retention, granular scheduling, and longer retention.
Enhanced backups now also support
[point-in-time-recovery (PITR) after instance deletion](https://cloud.google.com/sql/docs/mysql/backup-recovery/restore).

For more information about the available options and their limitations, see
[Backup options](https://cloud.google.com/sql/docs/mysql/backup-recovery/backups#backup-options).

For more information about enhanced backups pricing, see [Backup and DR pricing](https://cloud.google.com/backup-disaster-recovery/pricing).

---
## 2025-11-19

### Feature

Added Change Block Tracking (CBT) support for RHEL 8.8 SAP kernels.

### Fixed

* Resolved an issue with SAP HANA datafile validation on scale-out clusters.
* Fixed a bug causing SAP HANA log backups to fail when the log mode is not 'normal'.
* Addressed failures in Db2 dump full backups in some environments.
* Corrected an issue where Db2 restore jobs with the roll-forward option were not applying logs completely.

### Security

Resolved a decryption failure that occurred when accessing KMS keys.

---
## 2025-11-07

### Feature

Announcing the public preview launch of Database Center support for
resources protected with Backup and DR Service. Database Center is an
AI-assisted dashboard that highlights fleet-wide data points.The integration is
designed to provide Database Center users with a single, unified, and
accurate view of the data protection posture for all databases protected by
Backup and DR Service.This capability is available today, at no additional cost,
for all Cloud SQL customers who have protected their databases through
Backup and DR Service enhanced protection.

---
## 2025-10-30

### Feature

A new backup vault setting, **Prevent deletion for duration specified in backup rule**,
is now available. When enabled, this feature locks backups for the exact retention
period defined in the associated backup plan, overriding the vault's local minimum
retention and preventing manual deletion.

### Feature

Announcing the **Public Preview** launch of AlloyDB for PostgreSQL enhanced backups with Backup and DR Service. This enables advanced data protection capabilities offered by Backup and DR Service including backup vault support, granular scheduling through backup plans, and centralized management.

---
## 2025-10-21

### Feature

* Change Block Tracking (CBT) support has been added for latest kernel versions in RHEL 8.10, 9.2, 9.4 and 9.6.
* Improved alerting for long-running jobs by adding application type and name to the alerts.

### Security

The following CVEs have been addressed in this release: CVE-2022-1471, CVE-2025-31651, CVE-2025-31650, CVE-2022-42003, CVE-2025-25193, CVE-2024-6763, CVE-2025-52999, CVE-2025-24970, CVE-2025-49125, CVE-2025-48734, CVE-2024-52317, CVE-2025-48988, CVE-2025-46701

### Fixed

* Resolved a problem with timestamp conversions during recovery range calculations in SAP HANA
* Fixed a bug that prevented the identification of persistent disk names in some SAP HANA environments
* Fixed DB2 restore issue wrt pre-flight checks and instances with a large number of archive logs
* Fixed a logging issue during Postgres upgrades where an incorrect version was displayed after a rollback
* Resolved a restore failure when using a combination of full and incremental backups for SAP ASE
* Fixed a connection leak and an issue with executor service shutdown in the VMware hypervisor integration, improving reliability.

---
## 2025-10-15

### Announcement

Backup and DR Service 11.0.16.253 is now available to update your backup/recovery appliances. Refer to these [instructions](https://docs.cloud.google.com/backup-disaster-recovery/docs/configuration/update-appliance) to update your appliance.

* Guardrails have been defined for each backup/recovery appliance to specify the number of supported job slots, ensuring smooth parallel backup and mount jobs.

Introducing notifications and alerts for the following critical events:

* Processes not running on a backup/recovery appliance
* Expired certificates
* No jobs running on a backup/recovery appliance
* CPU and memory usage exceeding threshold values
* Backup/recovery appliance appliance version out of support
* Backup/recovery appliance updates available

You can subscribe to these events and configure email alerts.

---
## 2025-10-14

### Feature

You can now set up backup vault specific workload quotas for critical resources like data sources, backups, backup plans, and backup plan associations. Until now these quotas were set up only at the project level, not at the workload level.

---
## 2025-08-12

### Announcement

Announcing the General Availability (GA) of Backup Vault support for independent Persistent Disks and Hyperdisks!

This new capability empowers you to protect application data, databases, and file shares stored on individual disks (where a full VM backup is not required) — all within a secure, immutable, logically air-gapped vault designed to withstand malicious deletion and advanced threats like ransomware.

---
## 2025-07-31

### Announcement

Announcing the **Public Preview launch of Cloud SQL enhanced backups** with Backup and DR. This enables advanced data protection capabilities offered by Backup and DR including backup vault support, granular scheduling through backup plans, and centralized management.

---
## 2025-07-11

### Announcement

We're excited to announce the launch of Editable Backup Plans, a new feature designed to give you more flexibility and control over your data protection strategy. You can now modify your existing backup plans directly, eliminating the need to create new plans and reassign them when your requirements change. This makes it easier than ever to adapt to evolving business needs, optimize for cost, and correct configuration errors on the fly.

What's new:

* Directly Edit Key Settings: You can now change the description, schedule, backup window, and retention periods of your existing backup plans. You can also add or remove backup rules as needed.
* Automatic Updates: Once a plan is edited, the changes are automatically applied to all resources protected by that plan for all future backups. There's no need to manually detach and reattach the plan.
* Backward Compatibility: This new capability is available for all backup plans, including those created before this update.

Important Note: While most settings in a backup plan are now editable, the assigned backup vault cannot be changed. To store backups in a different vault, a new backup plan must be created.

---
