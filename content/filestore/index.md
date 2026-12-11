# Filestore

## 2026-11-30

### Change

Filestore enforces server-side validation for snapshot IDs on snapshot creation
requests across all service tiers that support snapshots. Snapshot IDs must use
allowed characters, be 1 to 64 characters long, and stay within the 77-character
combined maximum with the file share name.

For more information about snapshot ID naming requirements, see
[Snapshots overview](https://docs.cloud.google.com/filestore/docs/snapshots) and
[Create a snapshot](https://docs.cloud.google.com/filestore/docs/create-snapshots).

---
## 2026-11-23

### Feature

Small capacity Filestore instances for the zonal service tier are generally
available ([GA](https://cloud.google.com/products#product-launch-stages)).
You can create zonal instances starting at 100 GiB and scale capacity in
1 GiB increments up to 10,239 GiB.

For more information, see
[Small capacity instances](https://docs.cloud.google.com/filestore/docs/service-tiers#small-instances).

---
## 2026-09-16

### Feature

Small capacity Filestore instances for the Regional service tier are [generally available (GA)](https://cloud.google.com/products#product-launch-stages). Small capacity instances start at 100 GiB and scale in 1 GiB increments, providing an option for development, testing, and applications with low traffic or basic storage needs.

For more information, see [Small capacity instances](https://docs.cloud.google.com/filestore/docs/service-tiers#small-instances).

### Feature

Filestore agent volumes provide managed, high-density elastic NFS
storage backed by regional volume pools for stateful AI agent sandboxes,
autonomous agent fleets, and multi-agent developer environments.

The Filestore agent volumes feature is available to all Google Cloud customers for evaluation and non-production use. To request access for your Google Cloud project, submit the Filestore agent volumes [access request form](https://forms.gle/vYPkcFiZVoTjf7Ah7). Production support is offered on an allow list basis under a limited [General Availability (GA)](https://cloud.google.com/products#product-launch-stages) program. To check your eligibility or to request production support, use the access form.

For more information, see
[About Filestore agent volumes](https://docs.cloud.google.com/filestore/docs/agent-volumes-overview).

---
## 2026-06-02

### Feature

You can configure your Filestore instances to use Private Service Connect with NFSv3 or NFSv4.1 file system protocols and IPv4 or IPv6 address families to allow consumers access managed services privately from inside their VPC network. This feature is [generally available](https://cloud.google.com/products#product-launch-stages).

For more information, see [Create a Filestore instance with Private Service Connect](https://docs.cloud.google.com/filestore/docs/configure-psc).

---
## 2026-06-01

### Feature

The [Filestore remote Model Context Protocol (MCP) server](https://docs.cloud.google.com/filestore/docs/use-filestore-mcp) is [generally available (GA)](https://cloud.google.com/products#product-launch-stages).
The Filestore remote MCP server lets you create and manage Filestore instances from LLMs, AI applications, and AI-enabled development platforms.

---
## 2026-04-13

### Feature

You can use [Filestore CSI driver](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/filestore-csi-driver) to dynamically scale custom performance for zonal and regional Filestore instances.

For more information, see [Dynamically scale Filestore performance using VolumeAttributesClass](https://docs.cloud.google.com/filestore/docs/csi-driver#custom-performance).

---
## 2026-04-09

### Feature

Filestore is integrated with [Backup and Disaster Recovery (DR) Service](https://docs.cloud.google.com/backup-disaster-recovery/docs) allowing you to centrally manage your backups with advanced features for data protection.
This feature is [generally available](https://cloud.google.com/products?#product-launch-stages) for Filestore instances.

For more information, see [Backups overview](https://docs.cloud.google.com/filestore/docs/backups).

---
## 2026-01-20

### Feature

Filestore is available in `asia-southeast3` (Bangkok). For more information, see [Filestore regions and zones](https://docs.cloud.google.com/filestore/docs/regions).

---
## 2025-10-20

### Feature

You can now create regional Filestore instances starting at 100 GiB and scale them in 1 GiB units. The small instances feature is available under Restricted GA in `us-central1` and `us-east4` regions.
For more information, see [Small capacity Filestore instances](https://cloud.google.com/filestore/docs/service-tiers#small-instances).

---
## 2025-06-04

### Feature

The [promoteReplica API](https://cloud.google.com/filestore/docs/reference/rest/v1/projects.locations.instances/promoteReplica) is available for promoting replicas to regular instances.
For more information, see [About instance replication](https://cloud.google.com/filestore/docs/instance-replication).

---
## 2025-05-27

### Feature

You can now use the [Filestore CSI driver](https://cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/filestore-csi-driver) to create Filestore instances with the NFSv4.1 protocol from the Google Kubernetes Engine (GKE) cluster. This feature is available for zonal, regional, and enterprise [service tiers](https://cloud.google.com/filestore/docs/service-tiers).

---
