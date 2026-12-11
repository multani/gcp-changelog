# Google Cloud VMware Engine

## 2026-11-24

### Announcement

Effective June 30, 2027, Google Cloud VMware Engine transitions to a mandatory
Bring Your Own License (BYOL) model.

This update follows the
[service announcement from October 3, 2025](https://docs.cloud.google.com/vmware-engine/docs/service-announcements#2025-10-03).
If you operate existing on-demand, pay-as-you-go nodes in VMware Engine, then
you must provide a valid customer-managed license key for VMware Cloud
Foundation (VCF) before July 1, 2027. If you have any license-included committed
use discounts (CUDs), then you must provide valid license keys for VCF when each
CUD expires to maintain service continuity. Make sure that your BYOL licenses
cover your usage of VMware Engine.

For more information, see the
[service announcement from November 24, 2026](https://docs.cloud.google.com/vmware-engine/docs/service-announcements#2026-11-24)
and [VCF license management](https://docs.cloud.google.com/vmware-engine/docs/vcf-license-management).

---
## 2026-10-27

### Feature

VMware solution on Google Cloud is [generally available](https://cloud.google.com/products#section-22)
(GA). VMware solution lets you deploy, configure, and manage VMware Cloud
Foundation (VCF) on dedicated bare-metal Compute Engine instances within your
Virtual Private Cloud (VPC) network under a Bring Your Own License (BYOL) model.

Key features include the following:

* Provision dedicated bare-metal ESXi nodes (`z3-highmem-192-highlssd-metal`)
  directly in your project with deletion protection and Local SSD storage for
  vSAN.
* Automate node preparation, Secret Manager credential storage,
  vSwitch and Dynamic NIC networking, Cloud DNS zone and
  record synchronization, vSAN storage initialization, and VCF installer
  appliance deployment by using Terraform and the VMware solution
  toolkit.
* Distribute nodes across isolated availability domains by using spread
  placement policies to align with vSAN fault domains for high availability.
* Connect ESXi nodes and VLAN-tagged Dynamic NICs directly to
  your VPC subnets without requiring private services access peering.

For more information, see
[VMware solution on Google Cloud overview](https://docs.cloud.google.com/vmware-engine/docs/vmware-solution/overview) and
[Compare VMware Engine models](https://docs.cloud.google.com/vmware-engine/docs/vmware-solution/compare-models).

### Feature

VMware solution on Google Cloud is [generally available](https://cloud.google.com/products#section-22)
(GA). VMware solution lets you deploy, configure, and manage VMware Cloud
Foundation (VCF) on dedicated bare-metal Compute Engine instances within your
Virtual Private Cloud (VPC) network under a Bring Your Own License (BYOL) model.

Key features include the following:

* Provision dedicated bare-metal ESXi nodes (`z3-highmem-192-highlssd-metal`)
  directly in your project with deletion protection and Local SSD storage for
  vSAN.
* Automate node preparation, Secret Manager credential storage,
  vSwitch and Dynamic NIC networking, Cloud DNS zone and
  record synchronization, vSAN storage initialization, and VCF installer
  appliance deployment by using Terraform and the VMware solution
  toolkit.
* Distribute nodes across isolated availability domains by using spread
  placement policies to align with vSAN fault domains for high availability.
* Connect ESXi nodes and VLAN-tagged Dynamic NICs directly to
  your VPC subnets without requiring private services access peering.

For more information, see
[VMware solution on Google Cloud overview](https://docs.cloud.google.com/vmware-engine/docs/vmware-solution/overview) and
[Compare VMware Engine models](https://docs.cloud.google.com/vmware-engine/docs/vmware-solution/compare-models).
All future VMware solution release notes can be found on the
[VMware solution on Google Cloud release notes](https://docs.cloud.google.com/vmware-engine/docs/vmware-solution/release-notes)
page.

---
## 2026-10-01

### Feature

**Generally available**: Bring Your Own License (BYOL) license management for
Google Cloud VMware Engine is generally available (GA). BYOL license management lets you
register and manage portable VMware Cloud Foundation (VCF) license keys in the
Google Cloud console across projects associated with your Cloud Billing account.

For more information, see
[License management](https://docs.cloud.google.com/vmware-engine/docs/license-management).

---
## 2026-08-24

### Announcement

**VMware component updates:** The VMware Engine operations team is updating vCenter Server and ESXi to version 8.0 Update 3k to address security vulnerabilities described in Broadcom Security Advisory [VMSA-2026-0006](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/38017). For details about the update and schedule, see the [Latest service announcements](https://docs.cloud.google.com/vmware-engine/docs/service-announcements#2026-08-24).

---
## 2026-08-01

### Feature

**Preview**: Google Cloud VMware Engine capacity allocations are available in preview. A capacity
allocation is a global reservation of physical nodes for your Cloud Billing account.
Your reserved nodes are organized into placement groups (PGs), which represent the specific physical
hardware and location of your reserved capacity.

Google Cloud VMware Engine capacity allocations let you do the following:
\* Use a capacity allocation during private cloud creation by selecting a PG.
\* Use a capacity allocation when adding a cluster.
\* Configure a hybrid private cloud across multiple PGs.

For more information, see [Manage capacity allocations](https://docs.cloud.google.com/vmware-engine/docs/private-clouds/howto-manage-capacity-allocations).

---
## 2026-07-08

### Feature

**Preview**: You can configure disaster recovery for Google Cloud VMware Engine by using JetStream.
Disaster recovery options include the following:

* Set up a Google Cloud VMware Engine private cloud as a recovery site for your on-premises VMware applications.
* Protect workloads on a primary private cloud by using a recovery site in another Google Cloud location or on-premises environment.

For more information, see [Configure disaster recovery using JetStream](https://docs.cloud.google.com/vmware-engine/docs/vmware-ecosystem/howto-disaster-recovery-jetstream).

### Feature

**Generally available**: Google Cloud VMware Engine offers self-service management for
[customer-managed encryption keys (CMEK)](https://docs.cloud.google.com/vmware-engine/docs/vmware-ecosystem/howto-vsan-encryption)
using the Google Cloud console and the VMware Engine API. You can enable CMEK for
your private clouds, using Cloud Key Management Service (Cloud KMS) to manage encryption keys for
vSAN and [vTPM](https://docs.cloud.google.com/vmware-engine/docs/vmware-ecosystem/howto-vtpm). Key features and considerations include:

* You can transition between CMEK and Google-owned and Google-managed encryption keys (GMEK) as
  needed.
* The "Auto-Rekey" feature integrates with Cloud KMS key rotation to perform automated key rotation
  for the key encryption key (KEK), maintaining security without manual intervention or
  service downtime.

**Limitations**: This self-service functionality is unavailable for private clouds
that use CMEK through service tickets.

---
## 2026-07-07

### Feature

Custom organization policy constraints are generally available (GA) for Google Cloud VMware Engine.
You can use custom constraints to enforce security policies and restrict configuration of your VMware Engine resources.

For more information, see [Use custom organization policies](https://docs.cloud.google.com/vmware-engine/docs/custom-constraints).

---
## 2026-06-24

### Announcement

**HCX upgrade to 4.11.4:** The VMware Engine operations team is initiating updates of the HCX Manager Appliance to version 4.11.4. This upgrade resolves an issue with MON-enabled segments. You are responsible for upgrading the HCX On-Prem/Connectors and Service Mesh Appliances. For more details, see the [Latest service announcements](https://docs.cloud.google.com/vmware-engine/docs/service-announcements#2026-06-24).

---
## 2026-06-11

### Announcement

The VMware Engine [`ve2` node type](https://docs.cloud.google.com/vmware-engine/docs/concepts/node-types) is now available in the following
additional region:

* Mexico City (`northamerica-south1`)

---
## 2026-06-01

### Announcement

All 3-year (36-month) post-paid `ve2` [committed use discounts (CUDs)](https://docs.cloud.google.com/vmware-engine/docs/cud) for Google Cloud VMware Engine purchased after May 31, 2026, will terminate on October 15, 2028. 3-year CUD pricing will apply, regardless of the actual term of the CUD. Additionally, 3-year pre-paid CUDs are no longer available; only 1-year pre-paid CUDs are available.

---
## 2026-05-20

### Announcement

All 1-year [committed use discounts (CUDs)](https://docs.cloud.google.com/vmware-engine/docs/cud) for Google Cloud VMware Engine `ve1` SKUs are now End-of-Sale across the europe-west2 (London, UK) region. You can continue to use `ve1` nodes with on-demand pricing. This change doesn't affect existing CUDs. You can also use `ve2` nodes, including `ve2` CUDs.

---
## 2026-05-15

### Announcement

**ve1 hardware End-of-Life (EoL) migration guide:** You can now refer to the public
documentation to [migrate workloads from retiring ve1 hardware](https://docs.cloud.google.com/vmware-engine/docs/howto-migrate-ve1-hardware). First-generation `ve1` bare metal nodes are reaching the end of their useful life on a rolling basis. When your hardware is scheduled for retirement, you receive an EoL notification containing timelines and instructions to migrate your clusters.

---
## 2026-05-11

### Feature

You can now use Privileged Access Manager (PAM) to [delete clusters](https://docs.cloud.google.com/vmware-engine/docs/private-clouds/howto-manage-private-cloud#delete-cluster)
in the private clouds.

---
## 2026-05-05

### Announcement

The VMware Engine [`ve2` node type](https://docs.cloud.google.com/vmware-engine/docs/concepts/node-types) is now available in the following
additional region:

* Eemshaven, Netherlands (`europe-west4-a`)

---
## 2026-04-27

### Feature

**Generally available (GA) with an allowlist:** You can now [migrate VMware management VMs](https://docs.cloud.google.com/vmware-engine/docs/private-clouds/howto-manage-private-cloud#migrate-vms)
from their host cluster to a different cluster within the same private cloud.
This feature is available to select customers through an allowlist. To migrate
management VMs, you must have at least two clusters in your private cloud, and
the destination cluster must be a workload cluster. This operation transitions
the target workload cluster to a management cluster, and the source management
cluster becomes a workload cluster.

---
## 2026-04-09

### Feature

You can now use Privileged Access Manager (PAM) to [delete clusters](https://docs.cloud.google.com/vmware-engine/docs/private-clouds/howto-manage-private-cloud#delete-cluster)
in the private clouds.

---
## 2026-03-10

### Feature

**Public Preview:** You can now [migrate VMware management VMs](https://docs.cloud.google.com/vmware-engine/docs/private-clouds/howto-manage-private-cloud#migrate-vms)
from their host cluster to a different cluster within the same private cloud.
To migrate management VMs, you must have at least two clusters in your private
cloud, and the destination cluster must be a workload cluster. This operation
transitions the target workload cluster to a management cluster, and the source
management cluster becomes a workload cluster.

---
## 2026-03-09

### Announcement

The VMware Engine [`ve2` node type](https://docs.cloud.google.com/vmware-engine/docs/concepts/node-types) is now available in the following
additional region:

* Los Angeles, USA, North America (`us-west2-b`)

---
## 2026-02-20

### Announcement

The VMware Engine [`ve2` node type](https://docs.cloud.google.com/vmware-engine/docs/concepts/node-types) is now available in the following
additional region:

* Paris, France, Europe (`europe-west9-b`)

---
## 2026-02-13

### Announcement

The VMware Engine [`ve2` node type](https://docs.cloud.google.com/vmware-engine/docs/concepts/node-types) is now available in the following
additional region:

* Osaka, Japan, Asia Pacific (`asia-northeast2`)

---
## 2026-01-29

### Announcement

Stretched private clouds capable of hosting both `ve1` and `ve2` node-family
clusters are now available in the following regions:

* Sydney, Australia, Asia Pacific (`australia-southeast1-a`,
  `australia-southeast1-b`)
* Frankfurt, Germany, Europe (`europe-west3-a`, `europe-west3-b`)

While a stretched private cloud can contain mixed node families, each individual
stretched cluster must be comprised of nodes from the same family type.

**Note:** To create a new stretched cluster of a different node family, contact
Cloud Customer Care.

---
## 2026-01-13

### Announcement

Private clouds capable of hosting both `ve1` and `ve2` node-family clusters are
available in the following additional regions:

* London, England, Europe (`europe-west2-a`, `europe-west2-b`)
* São Paulo, Brazil, South America (`southamerica-east1-a`)
* Dallas, Texas, North America (`us-south1-b`)

While a private cloud can contain mixed node families, each individual cluster
must be comprised of nodes from the same family type.

**Note:** To create a new cluster of a different node family, contact
Cloud Customer Care.

---
## 2026-01-06

### Feature

VMware Engine introduces enhancements to simplify using external NFS
datastores. External NFS datastores let you scale storage independently of
compute resources for your VMware workloads. You can use Filestore or
Google Cloud NetApp Volumes as external NFS datastores for ESXi hosts in
Google Cloud VMware Engine. For more information, see [NFS datastores overview](https://docs.cloud.google.com/vmware-engine/docs/vmware-ecosystem/concepts-nfs-datastores-overview).

---
## 2025-12-25

### Announcement

VMware Engine [`ve2` nodes](https://docs.cloud.google.com/vmware-engine/docs/concepts/node-types) are now available in the Milan, Italy (`europe-west8-b`) zone in the Milan, Italy, Europe region (`europe-west8`).

---
## 2025-12-05

### Announcement

VMware Engine now supports private clouds with mixed node families (`ve1` and `ve2`). While a private cloud can contain mixed node families, each cluster within that private cloud must contain nodes of the same type. This feature is available in the following regions and zones:

* Ashburn, North America (`us-east4-a`, `us-east4-b`)
* Iowa, North America (`us-central1-a`)
* Montreal, North America (`northamerica-northeast1-a`)
* Sydney, Australia (`australia-southeast1-a`, `australia-southeast1-b`)
* Frankfurt, Europe (`europe-west3-a`, `europe-west3-b`)
* Santiago, South America (`southamerica-west1-b`)

**Note:** To create a new cluster of a different node family, contact Cloud Customer Care.

---
## 2025-11-26

### Announcement

VMware Engine [`ve2` nodes](https://docs.cloud.google.com/vmware-engine/docs/concepts/node-types) are now available in the Dallas, Texas, North America region (`us-south1-b`).

---
## 2025-11-14

### Announcement

VMware Engine [`ve2` nodes](https://docs.cloud.google.com/vmware-engine/docs/concepts/node-types) are now available in the Tokyo, Japan region (`asia-northeast1-a`).

---
## 2025-11-04

### Announcement

VMware Engine [`ve2` nodes](https://docs.cloud.google.com/vmware-engine/docs/concepts/node-types) are now available in the London, England, Europe (`europe-west2-b`) zone in the London, England, Europe region (`europe-west2`).

---
## 2025-10-31

### Announcement

VMware Engine [`ve1` nodes](https://docs.cloud.google.com/vmware-engine/docs/concepts/node-types) are now available in the Mumbai, India (`asia-south1-b`) zone in the Mumbai region (`asia-south1`).

---
## 2025-10-03

### Announcement

This is to notify you about upcoming changes in licensing model with Google Cloud VMware Engine following [Broadcom's recent announcement](https://blogs.vmware.com/cloud-foundation/2025/08/29/vmware-cloud-foundation-cloud-on-your-terms/) to move to a "bring your own" subscription model for VMware Cloud Foundation (VCF).

You can renew or add additional capacity of VMware Engine nodes with VCF-license included until **October 15, 2025**. After that, Google Cloud will not be able to sell new VMware Engine VCF license-included nodes. You can buy new VMware Engine BYOL nodes and use them with "bring your own" VCF subscriptions (purchased by you from Broadcom) for new capacity after **October 15, 2025**.

For any questions, please reach out to your Google Cloud sales team, who can help review your specific scenarios, discuss the implications of these changes for your organization, and help you manage this transition.

For more details, see the [October 3, 2025](https://docs.cloud.google.com/vmware-engine/docs/service-announcements#2025-10-03) service announcement.

---
## 2025-09-26

### Announcement

VMware Engine `ve2` nodes are now available in the following additional region:

* Doha, Qatar (`me-central1`, `v-zone-a`)

---
## 2025-09-24

### Announcement

All 3-year [Committed Use Discounts (CUDs)](https://cloud.google.com/docs/cuds) for VMware Engine `ve1` SKUs are now End-of-Sale across all regions where the service is available.

The following specific 3-year commitments are impacted by this change:

* 3-year commitment (monthly payments), Fully Licensed Pricing - "postpaid"
* 3-year commitment (upfront payments), Fully Licensed Pricing - "prepay"
* 3-year commitment (monthly payments), Fully Licensed convertible commitment - "postpaid"
* 3-year commitment (upfront payments), Fully Licensed convertible commitment - "prepay"
* 3-year commitment (monthly payments), Portable License Pricing - "postpaid"
* 3-year commitment (upfront payments), Portable License Pricing - "prepay"
* 3-year commitment (monthly payments), Protected License Pricing - "postpaid"
* 3-year commitment (upfront payments), Protected License Pricing - "prepay"

Refer to [VMware Engine node types](https://cloud.google.com/vmware-engine/docs/concepts-node-types) for the regional availability of `ve1` SKUs.

---
## 2025-09-15

### Announcement

VMware Engine `ve2` nodes are now available in the following additional region and zone:

* The Milan, Italy, Europe region (`europe-west8-a`).
* The Melbourne, Australia (`australia-southeast2-b`) zone in the Melbourne, Australia region (`australia-southeast2`).

---
## 2025-09-11

### Feature

You can now use Privileged Access Manager (PAM) to accelerate the deletion of "soft deleted" private clouds. For more information, see the documentation on how to [delete a private cloud](https://cloud.google.com/vmware-engine/docs/private-clouds/howto-delete-private-cloud).

---
## 2025-08-28

### Announcement

VMware Engine `ve2` nodes are now available in the London, England, Europe region (`europe-west2-a`).

---
## 2025-08-14

### Announcement

VMware Engine `v2` nodes are now available in the Santiago, Chile (`southamerica-west1-b`) zone in the Santiago region (`southamerica-west1`) region.

---
## 2025-08-08

### Announcement

VMware Engine `ve2` nodes are now available in the Dammam, KSA (`me-central2`) region.

---
## 2025-07-14

### Announcement

VMware Engine `ve2` nodes are now available in the São Paulo, Brazil (`southamerica-east1-c`) zone in the São Paulo region (`southamerica-east1`).

---
## 2025-07-07

### Feature

When upgrading to Windows Server 2022 or newer images on your GCVE private clouds, you can use a combination of Windows Server BYOL for Windows Server 2019 and earlier images and on-demand licensing for Google-provided Windows Server 2022. For more information, see
[Use a combination of BYOL and on-demand Windows Server licenses from Google](https://cloud.google.com/vmware-engine/docs/vmware-ecosystem/microsoft-licensing#combination-mode).

---
## 2025-07-01

### Feature

VMware Engine single-node private clouds, created after June 4th 2025, will no longer delete after 60 days. All single-node private clouds will have no time limit. Single-node private clouds have limitations to [SLA](https://cloud.google.com/vmware-engine/sla?e=48754805&hl=en), [patching](https://cloud.google.com/vmware-engine/docs/concepts-private-cloud#single-node), and [upgrades](https://cloud.google.com/vmware-engine/docs/concepts-private-cloud#single-node).

---
## 2025-06-11

### Announcement

VMware Engine `ve2` nodes are now available in Toronto, Canada (`northamerica-northeast2`).

---
## 2025-06-09

### Announcement

VMware Engine `ve2` nodes are now available in the following additional region:

* Melbourne, Australia (`australia-southeast2-a`)

---
