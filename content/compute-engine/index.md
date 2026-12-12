# Compute Engine

## 2026-12-10

### Feature

Compute Engine supports TPU v5e. You can create and manage TPU v5e instances and
multi-host slices by using Compute Engine APIs, including support for
Flex-start, calendar mode reservations, custom OS images, and Hyperdisk ML.

For more information, see
[TPU machines in accelerator-optimized machine family](https://docs.cloud.google.com/compute/docs/tpus/tpu-machines).

### Feature

**Generally available**: The A4 machine series supports Hyperdisk Throughput, offering up
to 10,000 MiB/s of throughput and 40,000 IOPS.

For more information, see
[About Hyperdisk Throughput](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-throughput)
and [A4 machine series](https://docs.cloud.google.com/compute/docs/accelerator-optimized-machines#a4-vms).

---
## 2026-12-02

### Feature

**Preview**: To protect a stateful workload that runs on a single VM against
zonal disruptions, you can create a high availability controller. When a
disruption occurs or when you trigger a failover, the controller moves your VM
to a secondary zone. The controller force-attaches your regional disks in the
secondary zone, starts the VM with the same configuration, and redirects network
traffic to it. For more information, see
[About high availability controllers](https://docs.cloud.google.com/compute/docs/instances/about-ha-controllers).

---
## 2026-11-25

### Feature

**Generally available**: When you create an on-demand reservation by using the
Google Cloud console, you can purchase and attach a hardware resource-based
commitment that matches the numbers and types of the reserved resources. After
the commitment activates, you receive applicable committed use discounts (CUDs)
based on your eligible resource usage. For more information, see
[Purchase a commitment while creating a reservation](https://docs.cloud.google.com/compute/docs/committed-use-discounts/purchase-commitments-with-reservations#purchase-cud-while-creating-reservation).

---
## 2026-11-18

### Feature

**Preview**: C4D bare metal instances support the creation of up to 10 network
interfaces per instance.

**Preview**: Two new C4D bare metal machine types are also available. These
machine types provide 12,000 GiB of Titanium SSD and up to
200 Gbps network bandwidth with per VM Tier\_1 networking performance:

* `c4d-standard-384-lssd-metal`
* `c4d-highmem-384-lssd-metal`

For more information, see [C4D machine series](https://docs.cloud.google.com/compute/docs/general-purpose-machines#c4d_series).

---
## 2026-11-16

### Feature

**Generally available**: You can convert an automatically consumed reservation
into a specifically targeted reservation, or a specifically targeted reservation
into an automatically consumed reservation. This modification is useful when the
consumption needs of your workloads change. For more information, see
[Modify reservations](https://docs.cloud.google.com/compute/docs/instances/reservations-modify).

---
## 2026-11-12

### Feature

**Generally available**: In a managed instance group (MIG) with instance
flexibility, you can override the instance template's disk and minimum CPU
platform properties per instance selection. Overriding these properties lets you
combine machine types that require different disk types, boot images, or CPU
platforms in a single MIG. For more information, see
[About instance flexibility in MIGs](https://docs.cloud.google.com/compute/docs/instance-groups/about-instance-flexibility).

---
## 2026-11-10

### Feature

For your regional managed instance groups (MIGs), you can view planned instance
allocations across zones and machine types, check the number of instances
waiting for capacity, and configure alerts based on this data. Compute Engine
records these details in instance distribution logs in Cloud Logging when you
create a regional MIG or increase its target size. For more information, see
[View instance distribution logs](https://docs.cloud.google.com/compute/docs/instance-groups/view-instance-distribution-logs).

---
## 2026-11-09

### Feature

**Preview**: To enforce VM extension configurations across multiple projects, you
can create and manage global and zonal VM extension policies by using
VM Extension Manager at the Google Cloud organization and folder levels.
In addition, VM Extension Manager provides read-only `get` and
`list` methods that let you view extension policies, supported VM extensions, and the runtime state of installed extensions on each Compute Engine
instance.

For more information, see the following documentation:

* [About VM Extension Manager](https://docs.cloud.google.com/compute/docs/vm-extensions/about-vm-extension-manager#hierarchy-scopes)
* [Install VM extensions by creating extension policies](https://docs.cloud.google.com/compute/docs/vm-extensions/create-extension-policy)
* [Manage VM extensions by using extension policies](https://docs.cloud.google.com/compute/docs/vm-extensions/manage-vm-extensions)
* [View VM extension details and status](https://docs.cloud.google.com/compute/docs/vm-extensions/view-vm-extension-details)

---
## 2026-11-02

### Feature

**Generally available**: You can now create C4 sole-tenant nodes on Intel
Granite Rapids with the following node types:

* `c4-node-288-576`
* `c4-node-288-1080`
* `c4-node-288-1080-lssd`
* `c4-node-288-2232`
* `c4-node-288-2232-lssd`

For more information, see
[Sole-tenancy overview](https://docs.cloud.google.com/compute/docs/nodes/sole-tenant-nodes).

---
## 2026-10-26

### Security

A vulnerability (CVE-2026-85299) about incorrect authorization in
Compute Engine was discovered and has been addressed. For more information,
see the
[GCP-2026-073 security bulletin](https://docs.cloud.google.com/compute/docs/security-bulletins#gcp-2026-073).

---
## 2026-10-22

### Feature

You can view how a managed instance group (MIG) distributes its instances across
zones and machine types, directly from the MIG's **Monitoring** tab in the
Google Cloud console.

For more information, see [Monitor instance distribution in MIGs](https://docs.cloud.google.com/compute/docs/instance-groups/monitor-instance-distribution).

### Feature

**Generally available**:
Resource-based committed use discounts (CUDs) are available for block storage
resources like Google Cloud Hyperdisk Balanced and Google Cloud Hyperdisk Throughput
Exapool capacity. You can purchase 1-year and 3-year block storage commitments
for Hyperdisk Balanced and Hyperdisk Throughput
Exapool capacity and receive discounted rates for the capacity units that you
consume as part of applicable Google Cloud Hyperdisk Exapools. For more
information, see
[Block storage commitments](https://docs.cloud.google.com/compute/docs/instances/signing-up-committed-use-discounts#block_storage_commitments)
and
[Purchase block storage commitments for Exapools](https://docs.cloud.google.com/compute/docs/committed-use-discounts/purchase-block-storage-commitments).

---
## 2026-10-19

### Feature

**Generally available**: To prevent data loss or corruption when you stop or
delete a Compute Engine instance, you can enable graceful shutdown. This
setting gives the guest OS up to six hours to finish running tasks. For more
information, see
[About graceful shutdown](https://docs.cloud.google.com/compute/docs/instances/graceful-shutdown-overview).

---
## 2026-10-15

### Feature

**Preview**: You can create regional disks, including Hyperdisk Balanced High Availability volumes, by
cloning a zonal boot disk.

For more information, see
[Duplicate a disk with clones](https://docs.cloud.google.com/compute/docs/disks/clone-duplicate-disks).

### Change

If you try to create an on-demand reservation or increase the number of
reserved Compute Engine instances in a reservation when the zone has
reached its reservation capacity limit for your requested machine family, then
the request fails with a `RESERVATION_CAPACITY_LIMIT_EXCEEDED` error. For more
information, see
[Reservation capacity limit exceeded](https://docs.cloud.google.com/compute/docs/troubleshooting/troubleshooting-reservation-creation#reservation-capacity-limit-exceeded).

### Feature

**Generally available**: The storage-optimized Z4M machine series is generally
available for Compute Engine. Powered by fifth generation Intel Emerald Rapids
Xeon Scalable processors and Titanium offload processors, Z4M instances
are purpose-built for workloads that require larger storage capacity, such as:

* Parallel file systems to support AI/ML workloads
* I/O intensive workloads such as SQL, NoSQL, and vector databases
* AI/ML training and inference workloads such as checkpointing and distributed
  Key-Value (KV) cache

The Z4M machine series delivers up to 1,536 GB of memory and
168,000 GiB of local Titanium SSD capacity. Z4M also supports up to
400 Gbps of network bandwidth using two physical NICs. Z4M instances use
Titanium and Cloud RDMA to help enable higher levels of
networking performance, isolation, and security.

For more information, see
[Storage-optimized machine family](https://docs.cloud.google.com/compute/docs/storage-optimized-machines#z4m_series).

---
## 2026-10-14

### Feature

**Generally available**: When you reserve capacity by using future reservation
requests, you can specify that Compute Engine delivers your reserved
capacity as specifically targeted reservations. Specifically targeted
reservations help you track and control which Compute Engine instances
consume your reserved capacity. For more information, see
[About future reservation requests](https://docs.cloud.google.com/compute/docs/instances/future-reservations-overview).

### Feature

**Generally available**: You can increase the size of a Google Cloud Hyperdisk
volume that's in multi-writer mode while the volume is attached to multiple
instances. Previously, you had to detach the volume from all instances before
you could resize it.

For more information, see
[Share disks between instances](https://docs.cloud.google.com/compute/docs/disks/sharing-disks-between-vms)
and
[Change the size or provisioned performance of a Hyperdisk volume](https://docs.cloud.google.com/compute/docs/disks/modify-hyperdisks).

---
## 2026-10-13

### Feature

**Generally available**: You can query regional views of global Compute Engine
project and OS image resources by using the regional read-only `projectViews`
and `imageViews` endpoints. Querying regional views isolates your control-plane
read requests to a specific region, helping your workloads stay available during
global API disruptions. For more information, see
[Use regional views for resilient control-plane reads](https://docs.cloud.google.com/compute/docs/architecture/regional-views-global-resources)
and
[Access global resources regionally for high availability](https://docs.cloud.google.com/compute/docs/architecture/access-global-resources-regionally).

---
## 2026-10-12

### Feature

**Generally available**: The network-optimized C4N machine types with
375 GiB to 12,000 GiB of attached Titanium SSD are now generally
available.

For more information, see [C4N machine series](https://docs.cloud.google.com/compute/docs/network-optimized-machines#c4n_series)
and [About Local SSD disks](https://docs.cloud.google.com/compute/docs/disks/local-ssd).

---
## 2026-10-08

### Feature

**Generally available**: You can sync a Compute Engine VM's clock with its
host server's clock by using `chrony` and `ptp_kvm` to achieve accuracy designed
to be within 1 ms. Accurate time synchronization is supported in all standard
public Google Cloud [regions and zones](https://docs.cloud.google.com/compute/docs/regions-zones). For more
information, see
[Configure accurate time for Compute Engine VMs](https://docs.cloud.google.com/compute/docs/instances/time-synchronization/configure-time-sync).

---
## 2026-10-06

### Feature

**Generally available**: When you reserve compute resources for H4D instances
through your account team, you can include a Hyperdisk pool in
the same request or in a subsequent request. This option helps ensure that your
high performance computing (HPC) workloads have the storage resources that they
require close to your compute instances. For more information, see
[Reserve capacity through your account team](https://docs.cloud.google.com/compute/docs/hpc/reserve-capacity-account-team).

---
## 2026-10-05

### Feature

**Generally available**: Z3 machine types that have 8 to 44 vCPUs can use
Hyperdisk Balanced High Availability volumes to synchronously replicate data across two zones.

For more information, see
[About Hyperdisk Balanced High Availability](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-balanced-ha).

### Feature

**Preview**: External IPv6 addresses are now supported for
[Standard Tier](https://docs.cloud.google.com/network-tiers/docs/overview#standard_tier). For more
information,
see [IPv6 subnet ranges](https://docs.cloud.google.com/vpc/docs/subnets#ipv6-ranges).

---
## 2026-10-01

### Feature

**Generally available**: Expanded machine series support for sharing the same
Hyperdisk volume between instances:

* C3 bare metal instances support multi-writer mode for Hyperdisk Balanced volumes.
* C4 instances created after May 1, 2026, support multi-writer mode for Hyperdisk Balanced,
  Hyperdisk Extreme, and Hyperdisk Balanced High Availability volumes.

For more information, see
[Sharing a disk between instances](https://docs.cloud.google.com/compute/docs/disks/sharing-disks-between-vms).

---
## 2026-09-30

### Feature

**Generally available**: You can specify a 120-second preemption notice duration
while creating Spot VMs. Use this feature for workloads on
Spot VMs where you want up to an additional 120 seconds for handling
preemption. If you want to migrate existing Spot VMs workloads, make
sure you update your workload to handle preemption outside of a shutdown script
and test preemption. For more information, see
[Spot VMs](https://docs.cloud.google.com/compute/docs/instances/spot#preemption-notice-duration)
and [Create and use Spot VMs](https://docs.cloud.google.com/compute/docs/instances/create-use-spot).

---
## 2026-09-29

### Announcement

Interface-based versioning (IBV) for the Compute Engine API is now
generally available.
IBV lets you call a specific, date-based API version so you can adopt
API changes on your own schedule.

For more information, see [Compute Engine API
versioning](https://docs.cloud.google.com/compute/docs/api/how-tos/api-versioning-guide).

### Feature

**Generally available**: Compute Engine API version `2026-09-01` is now
generally available. In this version, `aggregatedList` methods return partial
results by default when a scope is unreachable.
The `returnPartialSuccess` query parameter is no longer available in
`aggregatedList` and `list` methods.

For more information, see the [`2026-09-01` REST
reference](https://docs.cloud.google.com/compute/docs/reference/rest/2026-09-01).

### Feature

**Preview**: Compute Engine API version `2026-10-01-preview` is
now available in Preview. In this version, the `quotas` field is no longer
available in responses from the `projects.get`, `regions.get`, and
`regions.list` methods. To view and manage quota information, use the
[Cloud Quotas API](https://docs.cloud.google.com/docs/quotas/overview).

For more information, see the [`2026-10-01-preview` REST
reference](https://docs.cloud.google.com/compute/docs/reference/rest/2026-10-01-preview).

### Feature

**Generally available**: You can create a standard or archive snapshot of a
disk and protect the snapshot with a customer-managed encryption key
(CMEK), even if the source disk isn't protected with a CMEK. If the source disk
is protected with a CMEK, then you can use a different CMEK to encrypt the new
snapshot.

For more information, see [Create a CMEK-encrypted snapshot](https://docs.cloud.google.com/compute/docs/disks/customer-managed-encryption#create_snapshot).

---
## 2026-09-28

### Feature

**Allowlisted GA**: You can expose the host ID of a Compute Engine
instance to verify its physical location in relation to other compute instances
in your Google Cloud organization. Use compute instance proximity in a
zone to optimize latency-sensitive workloads or improve the reliability of your
applications. For more information, see
[View the physical location of a Compute Engine instance](https://docs.cloud.google.com/compute/docs/instances/view-instance-topology).

### Feature

**Generally available**:
The [C4D](https://docs.cloud.google.com/compute/docs/general-purpose-machines#supported_disk_types_for_c4d)
machine series supports Hyperdisk Throughput.

For more information, see
[About Hyperdisk Throughput](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-throughput)
and [Hyperdisk Throughput performance limits](https://docs.cloud.google.com/compute/docs/disks/hyperdisk-perf-limits#hdt-perf).

---
## 2026-09-25

### Feature

**Generally available**: New X5 series with 50% larger memory instances:
Breaking the previous 32TB memory limit of the X4
[memory-optimized machine type](https://docs.cloud.google.com/compute/docs/memory-optimized-machines),
a new X5 series introduces massive 48TB configurations. This empowers the
largest SAP HANA and RISE with SAP customers to easily scale up their
mission-critical databases on a single node.

---
## 2026-09-24

### Feature

**Preview**: To protect standard snapshots from accidental or malicious
deletion, Compute Engine retains deleted snapshots in the *recycle bin* for
three days before permanently erasing the snapshots.

For more information, see
[Retain deleted resources in the recycle bin](https://docs.cloud.google.com/compute/docs/disks/retain-deleted-resources).

---
## 2026-09-22

### Deprecated

As of September 15, 2026, NVIDIA P100 (`nvidia-tesla-p100` and
`nvidia-tesla-p100-vws`) GPUs have reached end of support (EOS) and are shut
down. You can no longer create, launch, or access Compute Engine
instances or other Google Cloud resources that use NVIDIA P100 GPUs.

For information about migrating your workloads to supported GPU alternatives
such as the G2 (NVIDIA L4) or G4 (NVIDIA RTX PRO 6000) machine series, see
[NVIDIA P100 end of support](https://docs.cloud.google.com/compute/docs/eol/p100-eos).

### Deprecated

NVIDIA T4 (`nvidia-tesla-t4` and `nvidia-tesla-t4-vws`) and NVIDIA P4
(`nvidia-tesla-p4` and `nvidia-tesla-p4-vws`) GPUs are deprecated and will reach
end of support (EOS) on August 1, 2027. After August 1, 2027, you won't be able
to create, launch, or access Compute Engine instances or other
Google Cloud resources that run NVIDIA T4 or P4 GPUs. In addition, you can no
longer purchase or renew 3-year committed use discounts (CUDs) for NVIDIA T4 or
P4 GPUs.

To transition your workloads to supported GPU models such as the G2 (NVIDIA L4)
or G4 (NVIDIA RTX PRO 6000) machine series before the EOS date, see
[NVIDIA T4 end of support](https://docs.cloud.google.com/compute/docs/eol/t4-eos) and
[NVIDIA P4 end of support](https://docs.cloud.google.com/compute/docs/eol/p4-eos).

---
## 2026-09-17

### Feature

**Generally available**: The storage-optimized Z4D machine series is generally available for Compute Engine. Powered by AMD EPYC Turin processors and Titanium offload processors, Z4D instances are purpose-built for low core usage and high storage density workloads such as:

* SQL, NoSQL, and vector databases
* Data analytics and data warehouses
* Search
* Parallel file systems for AI/ML

The Z4D machine series delivers up to 3 TB of memory and 42,000 GiB of local Titanium SSD capacity. Z4D also supports up to 400 Gbps of network bandwidth using two physical NICs. Z4D instances are available in predefined `standardlssd` and `highlssd` machine shapes.

For more information, see [Storage-optimized machine family](https://docs.cloud.google.com/compute/docs/storage-optimized-machines#z4d_series).

---
## 2026-09-15

### Feature

**Public preview**: Network-optimized C4N machine type with
375 GiB to 12,000 GiB of attached Titanium SSD are now available
in [Preview](https://cloud.google.com/products#product-launch-stages). You don't
have to request allowlist approval.

For more information, see [C4N machine series](https://docs.cloud.google.com/compute/docs/network-optimized-machines#c4n_series).

---
## 2026-09-14

### Feature

**Preview**: You can create regional disks, including Hyperdisk Balanced High Availability volumes,
from custom and public OS images.

For more information, see
[Create and manage regional disks](https://docs.cloud.google.com/compute/docs/disks/regional-persistent-disk).

---
## 2026-09-11

### Feature

**Preview**: You can view Workload Manager rule findings directly on the Compute
Engine **Overview** page in the Google Cloud console. The **Workload Manager
findings** tile lets you identify configuration risks for your compute instances
and resources against best practices for reliability and security.

For more information, see [View Workload Manager rule findings in Compute Engine](https://docs.cloud.google.com/compute/docs/view-wlm-findings).

---
## 2026-09-08

### Feature

**Generally available**: You can convert a single-project reservation into a
shared reservation, or a shared reservation into a single-project reservation.
Modify the share type for a reservation to share your reserved resources with
other projects in your Google Cloud organization, or to restrict access to only
the reservation's owner project. For more information, see
[Modify the share type for a reservation](https://docs.cloud.google.com/compute/docs/instances/reservations-modify#modify-share-type).

---
## 2026-08-26

### Feature

**Generally available**: Red Hat Enterprise Linux (RHEL) images pre-configured
with Logical Volume Manager (LVM) partitioning are available for
Compute Engine in the Google Cloud console. LVM-enabled images let you
manage volumes flexibly and size partitions dynamically on your boot disk.

For more information, see [Red Hat Enterprise Linux (RHEL)](https://docs.cloud.google.com/compute/docs/images/os-details#red_hat_enterprise_linux_rhel).

### Feature

**Generally available**: Red Hat Enterprise Linux (RHEL) Extended Update
Support (EUS) images are available for Compute Engine in the
Google Cloud console. RHEL EUS images let you lock your VMs to a specific minor
version while receiving critical security updates and bug fixes for up to two
years.

For more information, see [Red Hat Enterprise Linux (RHEL)](https://docs.cloud.google.com/compute/docs/images/os-details#red_hat_enterprise_linux_rhel).

---
## 2026-08-21

### Feature

**Generally available**: The network- and memory-optimized
[M4N machine series](https://docs.cloud.google.com/compute/docs/network-optimized-machines#m4n_series) is
generally available. Powered by 5th generation Intel Xeon Scalable processors
(Emerald Rapids), M4N instances are purpose-built for network and block
storage-intensive workloads such as:

* High-performance vector databases
* Retrieval-augmented generation (RAG) data layers
* Massive in-memory context caching
* Real-time semantic search

The M4N machine series delivers the highest I/O performance available in
Compute Engine, supporting up to 400 Gbps of network bandwidth.
M4N also offers leading block storage performance with Hyperdisk Extreme that scales up to
25 GiB/s of bandwidth and 1M IOPS. M4N instances are available in
predefined machine shapes, ranging in size from 16 to 224 vCPUs and up to
5,952 GB of DDR5 memory.

---
## 2026-08-20

### Feature

**Preview**: Image Builder is available in allowlist-only Preview.
Image Builder is a declarative operating system (OS)
image customization tool that automates the process of building,
customizing, and validating custom OS images within Google Cloud
by using Cloud Build. For more information about Image Builder, see
[About Image Builder](https://docs.cloud.google.com/compute/docs/images/image-builder/overview).

To onboard your project and request access, fill out the
[request form](https://forms.gle/4NncEhwetZDjaPx9A).

---
## 2026-08-19

### Feature

**Preview**: Advanced Compute Images provide high-performance images to support
your artificial intelligence (AI), machine learning (ML), and high-performance
computing (HPC) workloads running on non-GPU instances on Google Cloud.

Advanced Compute Images optimized for CPUs provide a single source of trusted,
performance-tuned OS images that remove the need for manual image building for
specialized workloads. Each image version is pre-installed with the necessary
drivers, network fabrics, and Slurm agents to help you run your workloads.

---
## 2026-08-14

### Feature

**Generally available**: You can use zonal and global extension
policies in VM Extension Manager to
automatically install and manage extensions, such as the Ops Agent, on a fleet of VMs and to ensure consistent extension states across your project.

To improve observability of enforcement states and guest agent activities, you
can [view VM extension logs](https://docs.cloud.google.com/compute/docs/vm-extensions/view-vm-extension-logs)
by using Cloud Logging. These logs help you identify and troubleshoot issues with
VM extensions.

For more information, see [About VM Extension
Manager](https://docs.cloud.google.com/compute/docs/vm-extensions/about-vm-extension-manager).

---
## 2026-08-12

### Feature

**Generally available**: The U4 Ultra Low Latency (ULL) network-optimized
machine family is generally available with allowlist for
[ULL Solution](https://docs.cloud.google.com/ull-solution/participants/configuration-overview) customers.
Designed for financial exchange ecosystems, the U4 machine family provides
industry-specific networking capabilities and ultra-low latency unicast and
multicast communication. All U4 instances leverage Google's
[Titanium IPU](https://cloud.google.com/titanium).

The U4 machine family includes the following machine series:

* **U4P machine series**: Bare metal instances powered by 5th generation Intel
  Xeon Scalable processors (Emerald Rapids), delivering specialized compute for
  exchange operators running core trading systems.
* **U4C machine series**: Bare metal instances powered by 5th generation Intel
  Xeon Scalable processors (Emerald Rapids), designed for exchange participants
  executing latency-sensitive trading strategies.
* **U4S machine series**: Virtual machine (VM) instances powered by 6th
  generation Intel Xeon Scalable processors (Granite Rapids), providing advanced
  flexibility and cost optimization for adjacent workloads and ecosystem
  services requiring close physical proximity to U4P and U4C instances.

For more information, see the
[U4 machine family overview](https://docs.cloud.google.com/ull-solution/participants/u4-machines) in the ULL
Solution documentation.

---
## 2026-08-11

### Feature

**Generally available**: Compute flexible committed use discounts (CUDs) are
available for G2 and G4 GPU accelerator-optimized machine series. The supported
resources include vCPUs, memory, Local SSD disks, and GPUs.

Compute flexible CUDs are spend-based CUDs that apply to eligible Google Cloud
spend across Compute Engine, GKE, and
Cloud Run. For G2 and G4 machine series, compute flexible
commitments provide the flexibility to switch between eligible machine series
and regions depending on your workload needs. For GPUs that belong to these
machine series, compute flexible commitments don't require attached
reservations.

For more information, see
[Compute flexible CUDs](https://docs.cloud.google.com/compute/docs/instances/committed-use-discounts-overview#spend_based).

### Security

A vulnerability (CVE-2026-6726) in the Trusted Computing Group's TPM 2.0
reference implementation code was discovered and is being addressed.
For more information, see the
[GCP-2026-054 security bulletin](https://docs.cloud.google.com/compute/docs/security-bulletins#gcp-2026-054).

---
## 2026-08-03

### Feature

**Changed**: The minimum provisioned throughput for a Hyperdisk ML volume
attached to more than 20 instances is 20 MiB/s per instance, reduced from
100 MiB/s.

For more information, see
[Share a Hyperdisk ML volume between instances](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-ml#hdml-ro).

---
## 2026-07-29

### Feature

**Public preview**: you can create a machine image that includes or excludes
specific non-boot disks attached to a source Compute Engine instance. For more
information, see [Create a machine image from specific disks](https://docs.cloud.google.com/compute/docs/machine-images/create-machine-images#specific-disk-backup).
You can also create a new disk by restoring a specific individual disk from a
machine image without creating a new Compute Engine instance. For more
information, see [Create a disk from a machine image](https://docs.cloud.google.com/compute/docs/machine-images/create-instance-from-machine-image#create-disk-from-machine-image).

---
## 2026-07-28

### Feature

Hyperdisk Balanced volumes on C4D instances have increased maximum throughput
limits for these machine types:

* `c4d-*-96`: 3,125 MiB/s (up from 2,800 MiB/s).
* `c4d-*-192`: 6,250 MiB/s (up from 4,800 MiB/s).
* `c4d-*-384`: 12,500 MiB/s (up from 10,000 MiB/s).

For detailed performance limits, see
[Hyperdisk Balanced performance limits when attached to an instance](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-balanced#perf-limits).

---
## 2026-07-27

### Feature

The maximum IOPS per GiB for Hyperdisk Balanced Storage Pools have increased from
4 IOPS per GiB. The new limits depend on the provisioning type:

* **Standard performance**: 30 IOPS per GiB
* **Advanced performance**: 6 IOPS per GiB

For more information, see [Limits for Hyperdisk Storage Pools](https://docs.cloud.google.com/compute/docs/disks/storage-pools#hdsp-limits).

---
## 2026-07-24

### Feature

You can observe real-time virtual machine (VM) distribution across zones,
machine types, and instance states in your managed instance groups (MIGs) by
using the **GCE MIG Instance Distribution Monitoring** dashboard in
Cloud Monitoring. When your group uses location flexibility across zones,
instance flexibility across machine types, or both, this visibility helps you
monitor capacity allocation and diagnose runtime fallback behavior. For more
information, see
[Monitor instance distribution in MIGs](https://docs.cloud.google.com/compute/docs/instance-groups/monitor-instance-distribution).

---
## 2026-07-21

### Feature

**Generally available**: You can configure a regional managed instance group
(MIG) to allow a VM repair in an alternate zone when the MIG can't repair the VM
in its original zone. Repairing a VM in an alternate zone can help to improve
your application's resiliency and resource obtainability. For more information,
see [Repair a VM in an alternate zone](https://docs.cloud.google.com/compute/docs/instance-groups/repair-vm-in-alternate-zone).

---
## 2026-07-20

### Deprecated

Encrypting disks, snapshots, images, and machine images with customer-supplied
encryption keys (CSEKs) is deprecated and will be disabled on July 20, 2027.

For more information and alternatives to CSEKs for your Compute Engine resources,
see [Deprecation of customer-supplied encryption keys (CSEK) in Compute Engine](https://docs.cloud.google.com/compute/docs/deprecations/csek-deprecation-in-compute-engine).

---
## 2026-07-16

### Feature

Hyperdisk Balanced High Availability volumes on C4 instances have increased performance
limits for several machine types. For example, an instance that uses the
`c4-standard-16` machine type can reach up to 1,600 MiB/s of throughput,
up from 600 MiB/s.

For detailed performance limits, see
[Hyperdisk Balanced High Availability performance limits when attached to an instance](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-balanced-ha#perf-limits).

### Change

**Changed**: The following operations on the boot disk of a Compute Engine instance
that has a service account attached no longer require the `iam.serviceAccounts.actAs`
permission. In the following list, the boot disk of such an instance is
referred to as the *source disk*.

* Creating a standard or archive snapshot of the source disk.
* Cloning the source disk.
* Creating a machine image of the instance.
* Creating a custom image of the source disk.
* Starting asynchronous replication of the source disk to another region.
* Creating a new disk when you create an instance, if the new disk is created
  from an instant snapshot of the source disk.

---
## 2026-07-15

### Feature

**Preview**: The network-optimized C4N machine series offers machine types with
375 GiB to 12,000 GiB of attached Titanium SSD.

To use C4N machine types with attached Local SSD disks, you can
[Request preview access](https://forms.gle/ehRSqssSEavKt1Fh7).

For more information, see [C4N machine series](https://docs.cloud.google.com/compute/docs/network-optimized-machines#c4n_series).

---
## 2026-07-09

### Feature

**Preview**: Advanced Compute Images provide high-performance images to support
your artificial intelligence (AI), machine learning (ML), and high-performance
computing (HPC) workloads on Google Cloud.

Advanced Compute Images provide a single source of trusted, performance-tuned
OS images that remove the need for manual image building for specialized
workloads. Each image version is pre-installed with the necessary drivers,
network fabrics, and Slurm agents to help you run your workloads.

---
## 2026-07-08

### Feature

**Generally available**: The network-optimized C4N machine series is generally
available for Compute Engine and Google Kubernetes Engine (GKE) customers. Powered
by 5th generation Intel Xeon Scalable processors (Emerald Rapids), C4N instances
are purpose-built for network- and block storage-intensive workloads such as:

* Network and security appliances
* High-performance databases
* High-scale data analytics
* Distributed filesystems

The C4N machine series delivers the highest I/O performance available in
Compute Engine, supporting up to 400 Gbps of network bandwidth
and up to 95 million packets per second (Mpps) of sustained packet processing
performance. C4N also offers leading block storage performance with Hyperdisk Extreme that
scales up to 25 GiB/s of bandwidth and 1M IOPS. C4N instances are available
in predefined machine shapes with three different vCPU to memory ratios, ranging
in size from 2 to 192 vCPUs and up to 1,488 GB of DDR5 memory.

For C4N machine types with attached Local SSD disks, you can
[Request preview access](https://forms.gle/ehRSqssSEavKt1Fh7).

For more information, see [C4N machine series](https://docs.cloud.google.com/compute/docs/network-optimized-machines#c4n_series).

---
## 2026-06-26

### Feature

**Generally available**: You can cancel a future reservation request in calendar
mode to prevent Compute Engine from provisioning your requested resources and
incurring unnecessary charges. For more information, see
[Delete a future reservation request in calendar mode](https://docs.cloud.google.com/compute/docs/instances/delete-future-reservations-calendar-mode).

### Feature

**Generally available**: In a managed instance group (MIG), you can use a health
check to monitor your application health without triggering repairs for an
unhealthy VM, if the application fails the health check. You can prevent the MIG
from repairing an unhealthy VM by turning off autohealing. For more information,
see [Turn off repairs in a MIG](https://docs.cloud.google.com/compute/docs/instance-groups/turn-off-vm-repairs-in-mig).

---
## 2026-06-23

### Feature

**Preview**: You can use Gemini in the Google Cloud console as
an AI-powered interface to evaluate hardware options, estimate deployment costs,
and view recommended configurations for your Compute Engine instances.
Prompting Gemini helps you reach an optimal configuration for
your workload before you create or modify a compute instance. For more
information, see
[Design your compute infrastructure with Gemini](https://docs.cloud.google.com/compute/docs/design-with-gemini).

---
## 2026-06-22

### Feature

**Generally available**: You can create instances all at once in a regional
managed instance group (MIG) by using resize requests. For more information, see
[About resize requests in a MIG](https://docs.cloud.google.com/compute/docs/instance-groups/about-resize-requests-mig).

### Feature

**Generally available**: Resource-based committed use discount (CUD)
recommendations are available for GPUs, Local SSD disks, and premium operating
system (OS) licenses.

CUD recommendations provide insight into any additional commitments that you can
purchase to optimize the costs of the resources that you run. You can use these
recommendations and purchase commitments for resource usage that isn't covered
by commitments and is being charged at list prices. Google Cloud analyzes your
compute instance spending trends with and without a commitment and generates
CUD recommendations on a monthly basis.

For more information about how CUD recommendations are generated, what resource
types are supported, and how to use recommendations to purchase commitments, see
[Get recommendations for committed use discounts (CUDs)](https://docs.cloud.google.com/docs/cuds-recommender).

---
## 2026-06-16

### Change

For resource-based committed use discounts (CUDs), the default value of CUD
scope for most Cloud Billing accounts has changed from **Project** to
**Billing account**. If the CUD scope is set to **Billing account**, then
resource-based CUDs from a commitment are shared across all projects in that
account. If the CUD scope is set to **Project**, then resource-based CUDs from a
commitment are available to only the project in which you purchased that
commitment.

Depending on the Cloud Billing account's creation date and the active
commitments in that account, this change applies in the following way:

* **Cloud Billing accounts created on or after June 16, 2026**: The
  CUD scope is **Billing account** (CUD sharing enabled) by default.
* **Cloud Billing accounts created before June 16, 2026**:
  + If the account has **no active resource-based commitments** on
    June 16, 2026, then the CUD scope has changed to **Billing account**
    (CUD sharing enabled).
  + If the account has **any active resource-based commitments** on June 16,
    2026, then the CUD scope remains unchanged and Google Cloud continues
    to use your existing configuration.

For more information, see
[Share resource-based CUDs across projects](https://docs.cloud.google.com/compute/docs/committed-use-discounts/share-resource-cuds-across-projects#cud-scope-configuration).

---
## 2026-06-15

### Feature

**Preview**: Before you create Spot VMs, you can view the following
information for a specific machine type and location:

* **You can view the real-time obtainability and estimated uptime**. This
  information helps you maximize your chances of successfully creating
  Spot VMs, as well as help ensure that your workload starts
  and runs efficiently.
* **You can view historical and current preemption rate and pricing**. This
  information helps you compare and choose the configuration that best fits
  your workload needs and budget.

For more information, see
[View the availability of Spot VMs](https://docs.cloud.google.com/compute/docs/instances/view-vm-availability)
and
[View the preemption rate and pricing for Spot VMs](https://docs.cloud.google.com/compute/docs/instances/view-spot-preemption-price).

---
## 2026-06-11

### Feature

In an autoscaled managed instance group (MIG), you can configure the
stabilization period to manage how quickly the autoscaler deletes instances
after a decrease in the load. This configuration can help optimize costs or
maintain extra capacity based on your workload requirements. For more
information, see
[Configure stabilization period](https://docs.cloud.google.com/compute/docs/autoscaler/managing-autoscalers#configure_stabilization_period).

---
## 2026-06-09

### Security

A vulnerability (CVE-2025-10263) about bypass of translation stages or GPT protections in some Arm core families
was discovered and has been addressed.
For more information, see the
[GCP-2026-036 security bulletin](https://docs.cloud.google.com/compute/docs/security-bulletins#gcp-2026-036).

---
## 2026-06-08

### Feature

**Generally available**:
The [C4D](https://docs.cloud.google.com/compute/docs/general-purpose-machines#supported_disk_types_for_c4d)
machine series supports Hyperdisk Balanced High Availability disks.

For more information, see
[About Hyperdisk Balanced High Availability](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-balanced-ha)
and [Performance limits for machine series](https://docs.cloud.google.com/compute/docs/disks/hyperdisk-perf-limits#hdbha-perf).

---
## 2026-06-03

### Feature

**Generally available**: You can gradually create Flex-start VMs in a
managed instance group (MIG) as capacity becomes available. Unlike resize
requests for MIGs that wait for full capacity before creating VMs, this method
might create only a portion of your requested Flex-start VMs if
capacity is unavailable. The MIG creates the remaining VMs later as capacity
permits. Flex-start VMs run for up to seven days and help you
obtain high-demand resources, such as GPUs, at a discounted price.

For more information, see
[Create a MIG that uses Flex-start VMs](https://docs.cloud.google.com/compute/docs/instance-groups/create-mig-with-flex-start-vms).

---
## 2026-06-01

### Feature

**Generally available**: Compute Engine supports the Google's
custom-developed accelerator Tensor Processing Unit (TPU), providing a converged
experience across AI accelerators on Google Cloud. You can use the
Compute Engine instance API and managed instance group (MIG) API to
create and manage TPU VMs. You can perform standard VM configurations such as
using a custom OS or configure boot disk size. Compute Engine APIs
support the creation and management of TPU slices across all consumption
options, enabling small-scale experimentation and large-scale training and
inference workloads.

For more information, see
[TPU resources in Compute Engine](https://docs.cloud.google.com/compute/docs/tpus/tpu-resources-in-compute-engine).

### Feature

**Generally available**: In a managed instance group (MIG), obtain the requested
number of virtual machine (VM) instances all at once by using bulk mode of the
target size policy. Using bulk mode helps you avoid partial VM provisioning in a
MIG. Bulk mode is particularly beneficial for batch workloads, such as high
performance computing (HPC) or distributed training, that require full capacity
before they can start. For more information, see
[About bulk mode](https://docs.cloud.google.com/compute/docs/instance-groups/about-bulk-mode).

---
## 2026-05-27

### Feature

**Generally available**: Two C4A bare metal machine types are generally
available:

* `c4a-standard-96-metal` with 96 vCPUs and 384 GB of DDR5
  memory
* `c4a-highmem-96-metal` with 96 vCPUs and 768 GB DDR5
  memory

These two machine types support Hyperdisk Balanced, Hyperdisk Extreme, Hyperdisk Throughput, and Hyperdisk ML
volume storage and up to 100 Gbps of network bandwidth.

To learn more about the C4A machine family, read
[General-purpose machines](https://docs.cloud.google.com/compute/docs/general-purpose-machines#n4a_series).
To see where you can create C4A bare metal instances, read
[Bare metal instances](https://docs.cloud.google.com/compute/docs/instances/bare-metal-instances).

---
## 2026-05-12

### Security

A vulnerability in AMD firmware (CVE-2025-61971, CVE-2025-61972, CVE-2024-36315) that could compromise SEV-SNP guests has been addressed.
For more information, see the [GCP-2026-031 security bulletin](https://docs.cloud.google.com/compute/docs/security-bulletins#gcp-2026-031).

### Security

A vulnerability (CVE-2025-54518) about potential corruption within the micro-operation (OP) cache in Zen 2 microarchitecture processors
was discovered and has been addressed.
For more information, see the
[GCP-2026-032 security bulletin](https://docs.cloud.google.com/compute/docs/security-bulletins#gcp-2026-032).

---
## 2026-04-29

### Feature

**Preview**: In an autoscaled managed instance group (MIG), you can monitor
individual autoscaling events and view details to understand the reasons behind
each autoscaling decision. For more information, see
[Monitor autoscaling events](https://docs.cloud.google.com/compute/docs/autoscaler/understanding-autoscaler-decisions#monitor_autoscaling_events).

---
## 2026-04-27

### Feature

**Generally available**: Compute Engine now offers support for AI zones. To
learn more, see [AI zones](https://docs.cloud.google.com/compute/docs/regions-zones/ai-zones).

---
## 2026-04-22

### Feature

**Generally available**: The G4 accelerator-optimized machine series now
supports the creation of virtual machine (VM) instances with less than one GPU
attached (fractional GPUs). When you create VM instances with fractional GPUs,
you can select 1/2, 1/4, or 1/8 of a G4 GPU. Fractional GPUs let you optimize
costs for workloads that don't require the resources of a full GPU.

For more information, see the
[G4 machine series](https://docs.cloud.google.com/compute/docs/accelerator-optimized-machines#g4-series)
overview.

---
## 2026-04-20

### Feature

**Generally available**: You can use the Compute Engine remote
Model Context Protocol (MCP) server to let AI agents
and AI applications manage Compute Engine resources, such as Compute Engine
instances, managed instance groups, disks, and snapshots. For more information, see
[Use the Compute Engine remote MCP server](https://docs.cloud.google.com/compute/docs/use-compute-engine-mcp).

---
## 2026-04-17

### Feature

**Generally available**: You can create a Hyperdisk Balanced High Availability disk
by cloning a zonal Hyperdisk Balanced or Hyperdisk Extreme disk. This lets you
make your zonal workloads highly available by adding a replica of the data in
another zone within the same region.

For more information, see
[Create a regional disk clone from a zonal disk](https://docs.cloud.google.com/compute/docs/disks/clone-duplicate-disks#create-regional-clone).

---
## 2026-04-16

### Feature

**Generally available**: To ensure data consistency when backing up multiple disks,
you can use consistency groups of instant snapshots to back up a group of disks at
the same point in time.

For more information, see
[About instant snapshots](https://docs.cloud.google.com/compute/docs/disks/instant-snapshots).

### Feature

**Preview**: You can specify a 120-second preemption notice duration while
creating Spot VMs. Use this feature for workloads on Spot VMs
where you want up to an additional 120 seconds for handling preemption. If you
want to migrate existing Spot VMs workloads, make sure you update
your workload to handle preemption outside of a shutdown script and test
preemption. For more information, see
[Spot VMs](https://docs.cloud.google.com/compute/docs/instances/spot#preemption-notice-duration)
and [Create and use Spot VMs](https://docs.cloud.google.com/compute/docs/instances/create-use-spot).

### Feature

**Generally available**: You can rotate the customer-managed encryption key
(CMEK) used to encrypt a disk, standard snapshot, or archive snapshot to a new key version without
downtime.

**Generally available**: You can change the CMEK used to encrypt a disk, standard
snapshot, or archive snapshot to a different key without downtime.

For more information, see
[Rotate the CMEK for a disk or standard snapshot](https://docs.cloud.google.com/compute/docs/disks/customer-managed-encryption#rotate_encryption)
and
[Change the CMEK for a disk or standard snapshot](https://docs.cloud.google.com/compute/docs/disks/customer-managed-encryption#change-key).

---
## 2026-04-15

### Announcement

You can view the physical location of your Compute Engine instances in a zone
to understand your cluster topology. This information helps you reduce network
latency between your compute instances. For more information, see
[View Compute Engine instance topology](https://docs.cloud.google.com/compute/docs/instances/view-instance-topology).

### Feature

**Generally available**: You can control the physical location of the
Compute Engine instances in a MIG by using workload policies. Workload
policies help you to, for example, place your compute instances close together
to minimize network latency when running AI or ML workloads. For more
information, see
[About workload policies in MIGs](https://docs.cloud.google.com/compute/docs/instance-groups/about-workload-policies).

---
## 2026-04-14

### Security

A vulnerability (CVE-2025-54510) about AMD SEV-SNP guest memory integrity has been addressed.
For more information, see the [GCP-2026-019 security bulletin](https://docs.cloud.google.com/compute/docs/security-bulletins#gcp-2026-019).

### Security

A vulnerability affecting AMD SEV-SNP Confidential VM instances was discovered
and has been addressed. For more information, see the
[GCP-2026-021 security bulletin](https://docs.cloud.google.com/compute/docs/security-bulletins#gcp-2026-021).

### Feature

**Generally available**: Hyperdisk ML disks are supported by the following machine
series:

* [C3 bare metal](https://docs.cloud.google.com/compute/docs/general-purpose-machines#c3_disks)
* [C4](https://docs.cloud.google.com/compute/docs/general-purpose-machines#supported_disk_types_for_c4),
  including bare metal instances.
* [C4A bare metal instances](https://docs.cloud.google.com/compute/docs/general-purpose-machines#supported_disk_types_for_c4a)
* [N4A](https://docs.cloud.google.com/compute/docs/general-purpose-machines#supported_disk_types_for_n4a)

For more information, see [Hyperdisk ML overview](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-ml).

---
## 2026-04-09

### Feature

**Generally available**: Hyperdisk ML disks are supported by the following machine
series:

* [A3 Ultra](https://docs.cloud.google.com/compute/docs/accelerator-optimized-machines#a3-disks)
* [C4D](https://docs.cloud.google.com/compute/docs/general-purpose-machines#supported_disk_types_for_c4d)
* [N4](https://docs.cloud.google.com/compute/docs/general-purpose-machines#supported_disk_types_for_n4)
* [N4D](https://docs.cloud.google.com/compute/docs/general-purpose-machines#supported_disk_types_for_n4d)

Hyperdisk ML offers the highest throughput of all Google Cloud Hyperdisk types,
up to 2 TiB/s (2,097,152 MiB/s). For more information,
see [Hyperdisk ML overview](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-ml).

---
## 2026-04-02

### Feature

**Preview**: To control the use of the deprecated container startup agent, an option for
deploying containers on Compute Engine instances, you can enforce the
`constraints/compute.managed.disableVmsWithContainerStartupAgent` organization
policy constraint. This constraint prevents the creation of
Compute Engine instances that use the container startup
agent and the `gce-container-declaration` metadata.

You can also enforce this organization policy in dry-run mode to identify
projects that use the deprecated metadata, without blocking resource creation.

For more information, see [Prevent the creation of VMs that use the container
metadata](https://docs.cloud.google.com/compute/docs/containers/prevent-konlet-vms) and [Migrate containers
deployed on VMs during VM creation](https://docs.cloud.google.com/compute/docs/containers/migrate-containers).

---
## 2026-03-31

### Feature

**Generally available**: The maximum throughput for a Hyperdisk ML
disk is increased to 2,097,152 MiB/s from 1,200,000 MiB/s.
Hyperdisk ML provides the highest throughput per disk for machine learning and
for workloads that require high read throughput on immutable datasets.

For more information, see [About Hyperdisk ML](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-ml).

---
## 2026-03-27

### Security

A vulnerability (CVE-2026-23268) about CrackArmor was discovered and has been addressed.
For more information, see the [GCP-2026-015 security bulletin](https://docs.cloud.google.com/compute/docs/security-bulletins#gcp-2026-015).

---
## 2026-03-24

### Feature

**Generally available**: The maximum throughput for a Hyperdisk Balanced High
Availability disk is increased to 2,400 MiB/s from 1,200 MiB/s.
Hyperdisk Balanced High Availability provides high availability block storage for
mission-critical workloads by synchronously replicating data between two zones
within a region.

For more information, see [Hyperdisk Balanced High Availability overview](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-balanced-ha).

---
## 2026-03-23

### Feature

**Preview**: The instance flexibility policy of a managed instance group (MIG)
lets you override the minimum CPU platform and disk definition that is specified
in the MIG's instance template. With these overrides, you can select machine
types that run on different CPU platforms and that have different architectures.

For more information, see [About instance flexibility in MIGs](https://docs.cloud.google.com/compute/docs/instance-groups/about-instance-flexibility#overrides-for-instance-properties).

---
## 2026-03-19

### Breaking

**Changed**: The following operations on the boot disk of a Compute Engine instance
that has a service account attached require the `iam.serviceAccounts.actAs` permission
on the service account. In the following list, the boot disk of such an instance is
referred to as the *source disk*.

* Creating a standard or archive snapshot of the source disk, including application
  consistent snapshots
* Cloning the source disk
* Creating a machine image of the instance
* Creating a custom image of the source disk
* Starting asynchronous replication of the source disk to another region
* Creating a new disk when you create an instance, if the new disk is
  created from an instant snapshot of the source disk

If you have already have the Compute Instance Admin (v1)
(`roles/compute.instanceAdmin.v1`) role and the Service Account User (v1)
(`roles/iam.serviceAccountUser`) role on the project, no action is required.

Otherwise, ask your administrator to grant you the `iam.serviceAccounts.actAs`
permission on the service account. For instructions, see
[Manage access to other resources](https://docs.cloud.google.com/iam/docs/manage-access-other-resources).

---
## 2026-03-11

### Issue

To address high-severity kernel vulnerabilities (including [CVE-2025-21756](https://nvd.nist.gov/vuln/detail/CVE-2025-21756) and [CVE-2025-38052](https://nvd.nist.gov/vuln/detail/CVE-2025-38052)) in Rocky Linux 8 and 9, updates are available for the Compute Engine images maintained by [CIQ](https://ciq.com/products/rocky-linux/). If your VM instances use images dated before September 2025 (version `v20250912`), you must take action to ensure you continue to receive security patches.

**How to determine if your Compute Engine VMs are affected**

You are affected if your VM instance uses a Rocky Linux image from an `-optimized-gcp` or `-optimized-gcp-nvidia` family with a version date older than `v20250912` (for example, `rocky-linux-9-optimized-gcp-v20250807`). To check your VM's source image, see View [VM instance image details](https://docs.cloud.google.com/compute/docs/instances/view-vm-image). You can view details for these image families in [Rocky Linux OS details](https://docs.cloud.google.com/compute/docs/images/os-details#rocky_linux).

**Action required**

* **If your image version is** `v20250912` **or later:** Your VM is already configured to use the newer [SIG/Cloud Next (SCN)](https://docs.ciq.com/scn/) repositories and is receiving security updates. **No action is required.**
* **If your image version is older than** `v20250912`: Your VM is configured to use legacy [SIG/Cloud](https://sig-cloud.rocky.page/) repositories that no longer receive regular kernel updates and won't receive future security patches. While running `sudo dnf update` applies a one-time patch for the vulnerabilities listed, you **must** manually migrate the VM to the SCN repositories to receive ongoing updates by following the [CIQ migration guide](https://docs.ciq.com/scn/#migration-from-sigcloud).

---
## 2026-03-10

### Feature

When you autoscale a managed instance group (MIG), you can monitor the
configured group size and the size recommended by the autoscaler on a chart. For
more information, see
[Monitor group size](https://docs.cloud.google.com/compute/docs/autoscaler/understanding-autoscaler-decisions#monitor_group_size).

---
## 2026-03-05

### Issue

For Red Hat Enterprise Linux (RHEL) operating system, VM Manager provides
vulnerability scanning results based on the latest minor version for each major
version released. If your VM runs an earlier minor version of RHEL, you might get
inaccurate results in the vulnerability reports. For more information about
supported operating systems for vulnerability reports, see [supported operating
systems](https://docs.cloud.google.com/compute/docs/images/os-details#vm-manager).

---
## 2026-03-04

### Feature

**Generally available**: You can use managed constraints with Organization Policy Service
for centralized, programmatic control of your Compute Engine resources.
Managed constraints replace legacy `compute.*` constraints and are identifiable
by the `compute.managed.*` prefix. They also include built-in support for safe
rollout tools like Policy Simulator and dry run mode.

For more information, see
[Organization policies for Compute Engine](https://docs.cloud.google.com/compute/docs/access/organization-policies)
and
[Managed constraints](https://docs.cloud.google.com/compute/docs/access/managed-constraints).

---
## 2026-03-02

### Feature

**Generally available**: You can apply compact placement policies to standalone
Flex-start VMs. These policies let you colocate your standalone
Flex-start VMs as close to each other as possible. Applying a
compact placement policy minimizes network hops and improves the performance of
latency-sensitive workloads. For more information, see
[About compact placement policies](https://docs.cloud.google.com/compute/docs/instances/placement-policies-overview#about-compact-policies)
and
[About Flex-start VMs](https://docs.cloud.google.com/compute/docs/instances/about-flex-start-vms).

---
## 2026-02-23

### Feature

**Generally available**: H4D VMs, designed for high performance computing (HPC)
workloads, are now generally available. Based on 5th generation AMD EPYC Turin
with Cloud RDMA 200 Gbps networking, H4D VMs offer 192 cores (SMT
disabled), up to 1,488 GB of memory, and 3,750 GiB of Local SSD. H4D is
optimized for tightly-coupled applications that scale across multiple nodes.

For more information, see [H4D machine series](https://docs.cloud.google.com/compute/docs/compute-optimized-machines#h4d_series).

---
## 2026-02-18

### Feature

**Generally available**: You can use Hyperdisk Exapools for large-scale
workloads, such as AI and machine learning, that require between 500 TiB and 5
EiB of block storage and more than 100 GiB/s of concurrent performance in a
single zone. With Hyperdisk Exapools, you purchase storage and performance in bulk
and share those resources across as many as 500,000 disks in a single project.

To use Hyperdisk Exapools with your projects, [contact your account team](https://docs.cloud.google.com/tam)
to get access.

To learn more about Hyperdisk Exapools, see
[Hyperdisk Exapools overview](https://docs.cloud.google.com/compute/docs/disks/hyperdisk-exapools).

---
## 2026-02-17

### Deprecated

Control of MCP use with organization policies is deprecated. After March 17, 2026,
organization policies that use the `gcp.managed.allowedMCPServices` constraint
won't work, and you can control MCP use with IAM deny policies.
For more information about controlling MCP use, see [Control MCP use with IAM](https://docs.cloud.google.com/mcp/control-mcp-use-iam).

### Change

After March 17, 2026, when you enable Compute Engine,
the Compute Engine MCP server is automatically enabled.

---
## 2026-02-12

### Feature

**Generally available**: You can use instance flexibility to improve resource
availability when creating VMs in bulk in a region. With instance flexibility,
you specify one or more suitable machine types for your workload.
Compute Engine then provisions VMs from the list of machine types based
on capacity and quota availability.

For more information, see
[About instance flexibility for VMs created in bulk](https://docs.cloud.google.com/compute/docs/instances/multiple/about-instance-flexibility-for-bulk-vms)
and
[Create VMs in bulk with instance flexibility](https://docs.cloud.google.com/compute/docs/instances/multiple/create-in-bulk-with-instance-flexibility).

---
## 2026-02-10

### Feature

**Preview**: You can use consistency groups of instant snapshots to back up a
group of disks at the same point in time, ensuring data consistency across
multiple disks. Consistency groups of instant snapshots offer the following
benefits:

* **Simultaneous backups**: create instant snapshots for all disks in a
  consistency group with a single operation.
* **Bulk restoration**: restore multiple disks at once from a consistency group
  of instant snapshots.

To learn more, see
[About instant snapshots](https://docs.cloud.google.com/compute/docs/disks/instant-snapshots).

---
## 2026-02-09

### Feature

You can autoscale a managed instance group (MIG) that
has instance flexibility configured. Autoscaling lets the MIG create or
delete virtual machine instances based on an increase or decrease in load. For
more information, see
[About instance flexibility](https://docs.cloud.google.com/compute/docs/instance-groups/about-instance-flexibility#instance_flexibility_and_autoscaling).

---
## 2026-02-06

### Change

Expanded coverage for compute flexible committed use discounts (CUDs) is
available to all Cloud Billing accounts. All Cloud Billing accounts have
been automatically migrated to the
[new spend-based CUD model](https://docs.cloud.google.com/docs/cuds-multiprice) and you no longer need to opt
in to benefit from the expanded coverage. For the full list of eligible SKUs
across Compute Engine, GKE, and Cloud Run,
see [SKU Groups - Compute Flexible CUD Eligible SKUs](https://cloud.google.com/skus/sku-groups/compute-flexible-cud-eligible-skus).

To learn more about compute flexible CUDs and how they apply to your usage, see
the [compute flexible CUDs documentation](https://docs.cloud.google.com/compute/docs/instances/committed-use-discounts-overview#spend_based).

---
## 2026-02-05

### Feature

**Generally available**: You can use Hyperdisk ML with the following machine
series and Cloud TPU versions:

* C4A machine series
* A4 machine series
* A4X machine series
* G4 machine series
* TPU v5e
* TPU v5p
* TPU7x

For more information, see [About Hyperdisk ML](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-ml).

---
## 2026-01-26

### Feature

**Generally available**: The N4A machine family is powered by Google's latest
custom-designed Axion processor, built on Arm Neoverse N3 compute core and
powered by Titanium IPU. This machine family has between 1-64 vCPUs with up to
512 GB of memory, and supports Google Cloud Hyperdisk volume storage.
It is available in `standard`, `highmem`, `highcpu`, and custom machine types.
For detailed information, see
[General-purpose machines](https://docs.cloud.google.com/compute/docs/general-purpose-machines#n4a_series).
See [Regions and zones](https://docs.cloud.google.com/compute/docs/regions-zones) to learn where you can
create N4A VMs.

---
## 2026-01-20

### Feature

**Generally available**: You can create N4, C4, M4, and M3 VM instances in
Bangkok, Thailand `asia-southeast3-a,b,c`. To learn more about these
machine types, see
[General-purpose machines](https://docs.cloud.google.com/compute/docs/general-purpose-machines) and
[Memory-optimized machines](https://docs.cloud.google.com/compute/docs/memory-optimized-machines).

---
## 2026-01-07

### Feature

**Generally available**: You can view future resource availability before you
create a future reservation request in calendar mode. This action helps increase
the likelihood that Google Cloud approves your request. For more information,
see
[View resource future availability](https://docs.cloud.google.com/compute/docs/instances/create-future-reservations-calendar-mode#view-availability).

---
## 2025-12-19

### Feature

**Generally available**: The G4 accelerator-optimized machine series supports
the flex-start provisioning model. When you specify the flex-start provisioning
model for your G4 virtual machine (VM) instances, you receive a discount up to
50% for vCPUs, memory, and GPUs. Flex-start is ideal for fault-tolerant or
temporary workloads that can benefit from lower costs by having a flexible start
time. For more information, see
[About Flex-start VMs](https://docs.cloud.google.com/compute/docs/instances/about-flex-start-vms).

### Feature

**Public Preview**: The C4A VM family now offers a `c4a-highmem-96-metal` bare
metal instance. This machine type has 96 vCPUs and 768 GB of DDR5 memory,
[Titanium I/O offload processing](https://cloud.google.com/titanium),
and supports Hyperdisk Balanced, Hyperdisk Extreme, and Hyperdisk ML storage volumes.
This bare metal instance is offered
in select [regions and zones](https://docs.cloud.google.com/compute/docs/bare-metal-instances#regions_zones).
For more information, see
[C4A machine series](https://docs.cloud.google.com/compute/docs/general-purpose-machines#c4a_series).

---
## 2025-12-17

### Feature

**Generally available**: You can create future reservation requests in calendar
mode to reserve GPU, TPU, or H4D resources for your virtual machine (VM)
instances. Use these requests to obtain high-demand resources for creating VMs
that you plan to run for up to 90 days, such as when you want to run model
pre-training, model fine-tuning, or high performance computing (HPC) jobs. For
more information, see
[About future reservation requests in calendar mode](https://docs.cloud.google.com/compute/docs/instances/future-reservations-calendar-mode-overview).

---
## 2025-12-16

### Feature

Sole-tenancy is now supported for the following GPU machine types:

* A2 Ultra, A2 Mega, and A2 High machine types.
  You can provision sole-tenant nodes using the following node types:
  + `a2-ultragpu-node-96-1360-lssd`
  + `a2-megagpu-node-96-1360`
  + `a2-highgpu-node-96-680`
* A3 Mega and A3 High machine types.
  You can provision sole-tenant nodes using the following node types:
  + `a3-megagpu-node-208-1872-lssd`
  + `a3-highgpu-node-208-1872-lssd`

For more information, see [Sole-tenant nodes](https://docs.cloud.google.com/compute/docs/nodes/sole-tenant-nodes).

---
## 2025-12-14

### Feature

Instance flexibility in regional managed instance
groups (MIGs) support the `ANY` target distribution shape. Selecting this shape
lets you maximize resource obtainability and the utilization of unused zonal
reservations. For more information, see
[About instance flexibility in MIGs](https://docs.cloud.google.com/compute/docs/instance-groups/about-instance-flexibility).

---
## 2025-12-12

### Feature

The memory-optimized X4 machine series offers additional bare metal machine
types with 6 TB, 8 TB, and 12 TB of memory. For more information,
see [X4 machine series](https://docs.cloud.google.com/compute/docs/memory-optimized-machines#x4_series).

### Issue

Workloads on A4 VMs might experience interruptions due to a firmware issue
for NVIDIA B200 GPUs. To help prevent the issue, we recommend resetting the GPUs
on A4 VMs at least once every 60 days. For more information, see the
[known issue](https://docs.cloud.google.com/ai-hypercomputer/docs/troubleshooting/known-issues#a4-firmware).

---
## 2025-12-10

### Fixed

If you clone a source disk that's encrypted with a customer-supplied encryption
key or customer-managed encryption key, you must use the same key to encrypt the
clone.

For more information, see [Create a clone of an encrypted source disk](https://docs.cloud.google.com/compute/docs/disks/clone-duplicate-disks#encrypted-source).

### Feature

**Generally available**: The general purpose C4 machine series now supports the
following machine types on Intel's Xeon 6 processor (Granite Rapids):

* `c4-standard-288-lssd-metal`
* `c4-highmem-288-lssd-metal`

To learn more, see the [C4 machine series](https://cloud.google.com/compute/docs/general-purpose-machines#c4_series).

For more information, see
[Machine types that automatically attach Local SSD disks](https://cloud.google.com/compute/docs/disks/local-ssd#lssd_disks_fixed)
and
[Bare metal instances on Compute Engine](https://cloud.google.com/compute/docs/instances/bare-metal-instances).

---
## 2025-12-08

### Feature

**Preview**: VM Extension Manager lets you manage Compute Engine
guest agent extensions on your virtual machines (VMs). You can use VM Extension Manager to install and manage extensions, such as Ops Agent and Agent for SAP, on your
Compute Engine VMs at scale, without connecting to each VM.

Use VM Extension Manager to create policies that install extensions on
your VMs. You can install extensions based on a specific criteria, such as VM labels,
for both existing and new VMs that match the criteria. VM Extension Manager
automates the lifecycle of extensions across
your entire fleet of VMs and monitors their health status while they are running.

For more information, see the following:

* [About VM Extension Manager](https://docs.cloud.google.com/compute/docs/vm-extensions/about-vm-extension-manager)
* [Install VM extensions by creating extension policies](https://docs.cloud.google.com/compute/docs/vm-extensions/create-extension-policy)
* [Manage VM extensions by using extension policies](https://docs.cloud.google.com/compute/docs/vm-extensions/manage-vm-extensions)

---
## 2025-11-26

### Issue

C4 machine type virtual machine (VM) instances running on sole tenant nodes
might encounter unexpected VM terminations due to host errors or VM
creation failures. For more information, see
[known issues](https://docs.cloud.google.com/compute/docs/troubleshooting/known-issues#c4-oom-errors).

---
## 2025-11-24

### Feature

**Public Preview**: You can now access the VM metadata server using IPv6 connectivity
from single-stack IPv6 VM instances. For more information, see
[About VM metadata](https://docs.cloud.google.com/compute/docs/metadata/overview).

---
## 2025-11-19

### Fixed

For the Windows operating system, gVNIC driver version 2.0.15 is
available.

This version fixes the handling for highly fragmented TSO packets. Without this
updated driver version, you might experience intermittent network
connectivity loss on Windows VMs that use any Compute Engine machine types.
The affected versions are 2.0.7 - 2.0.14.

Symptoms include ARP resolution failures and an inability to reach local
subnet IPs, including the metadata server. We recommend upgrading your Windows
instances to this latest version of the driver. To learn about upgrading, read
the [Windows components](https://docs.cloud.google.com/compute/docs/images/guest-environment#windows-components)
section of the Guest environment documentation.

---
## 2025-11-18

### Feature

**Preview**: The general purpose C4 machine series now supports the following
machine types on Intel's Xeon 6 processor (Granite Rapids):

* `c4-standard-288-lssd-metal`
* `c4-highmem-288-lssd-metal`

To learn more, see the [C4 machine series](https://cloud.google.com/compute/docs/general-purpose-machines#c4_series).

For more information, see
[Machine types that automatically attach Local SSD disks](https://cloud.google.com/compute/docs/disks/local-ssd#lssd_disks_fixed)
and
[Bare metal instances on Compute Engine](https://cloud.google.com/compute/docs/instances/bare-metal-instances).

### Feature

You can autoscale a regional managed instance group
(MIG) that has the target distribution shape set to `ANY` or `ANY_SINGLE_ZONE`.
These shapes are particularly beneficial for batch workloads.
For more information about target distribution shapes, see
[Regional MIG target distribution shape](https://docs.cloud.google.com/compute/docs/instance-groups/regional-mig-distribution-shape).

---
## 2025-11-13

### Feature

**Preview**: Future reservation requests in calendar mode support reserving
capacity for `a3-megagpu-8g` and `a3-highgpu-8g` machine types. Use future
reservation requests in calendar mode to obtain resources for running model
pre-training, model fine-tuning, simulation, and inference workloads. For more
information, see
[About future reservation requests in calendar mode](https://docs.cloud.google.com/compute/docs/instances/future-reservations-calendar-mode-overview).

---
## 2025-11-10

### Issue

The Windows guest agent identifies administrator accounts and groups using
string matching. Therefore, credential management features only function
correctly when you use English language names for user accounts and groups,
for example, `Administrators`. If you use non-English language names, credential
management features such as generating or resetting passwords might not function
as expected. For more information about managing Windows user accounts, see
[Manage accounts and credentials on Windows VMs](https://docs.cloud.google.com/compute/docs/instances/windows/generating-credentials) and
[Known issues for Windows VM instances](https://docs.cloud.google.com/compute/docs/troubleshooting/known-issues#windows-non-english-credentials).

### Feature

**Generally available**: Two new features that provide better observability for
Compute Engine reservations and deeper insights into their capacity usage and
costs:

* A new `consumedReservation` field in the VM instance details showing the
  full resource name of the consumed reservation, providing reservation
  consumption status on VMs and better visibility for resource management and
  troubleshooting.
* Two new system labels in the BigQuery billing export for instances
  consuming a reservation and the unused portion of a reservation, providing
  more detailed cost analysis:
  + `compute.googleapis.com/reservation_name`: the short name of the
    Compute Engine reservation.
  + `compute.googleapis.com/reservation_project_id`: the Project ID owning
    the Compute Engine reservation.

For more information, see the following:

* [View consumption history for a given instance](https://docs.cloud.google.com/billing/docs/how-to/bq-examples#view_consumption_for_a_given_instance).
* [Analyze usage distribution per project for a shared reservation](https://docs.cloud.google.com/billing/docs/how-to/bq-examples#analyze_usage_distribution_for_a_given_reservation).
* [List all the instances consuming a reservation](https://docs.cloud.google.com/billing/docs/how-to/bq-examples#list_all_the_instances_consuming_a_reservation).

---
## 2025-11-07

### Feature

**Generally available**: N4D VMs are powered by the fifth generation AMD EPYC
Turin processor and
[Titanium I/O offload processing](https://cloud.google.com/titanium).
N4D machine types have up to 96 vCPUs and up to 768 GB of DDR5 memory,
and a max-boost frequency of 4.1 GHz. They are offered in predefined and
custom machine types and are available in select
[regions and zones](https://docs.cloud.google.com/compute/docs/regions-zones).

N4D VM instances support standard networking with up to 50 Gbps of
networking bandwidth and Hyperdisk storage. For more information, see
[General-purpose machine types](https://docs.cloud.google.com/compute/docs/general-purpose-machines#n4d_series).

---
## 2025-11-06

### Feature

**Preview**: N4A VMs are powered by Google's next-generation Axion processor, which is built on the Arm Neoverse N3 platform. N4A includes machine types with up to 64 vCPUs and 512 GB of DDR5 memory. N4A is available as standard, high-mem, high-cpu, and custom machine types with extended memory and up to 50 Gbps of standard networking. These machine types are available in limited [regions and zones](https://docs.cloud.google.com/compute/docs/regions-zones). For more information, see [N4A machine series](https://docs.cloud.google.com/compute/docs/general-purpose-machines#n4a_series).

To access these VMs, complete [this access request form](https://docs.google.com/forms/d/e/1FAIpQLSddzdVNnkbi5oKB3DURruA28S9MdxdKcvxwuheqojGHCldLRw/viewform), or speak to your account team.

---
## 2025-11-04

### Feature

**Generally available**: You can verify which reservation a VM consumes and
view a list of VMs that consume a reservation. For more information,
see [View reservation consumption](https://docs.cloud.google.com/compute/docs/instances/reservations-view#view_reservation_consumption).

### Feature

**Public preview**: You can configure a regional managed instance group (MIG) to
repair a VM in an alternate zone when the MIG can't repair the VM in its
original zone. Repairing a VM in an alternate zone can improve your
application's resiliency and resource obtainability. For more information, see
[Repair a VM in an alternate zone](https://docs.cloud.google.com/compute/docs/instance-groups/repair-vm-in-alternate-zone).

---
## 2025-11-02

### Feature

If you need to synchronize time with high accuracy and monitor its accuracy for
your Compute Engine instances, you can sync your VM clock with its host
server clock using `chrony` and `ptp_kvm`. This configuration provides accuracy
within 1 ms for supported setups. For more information, see
[Configure accurate time for Compute Engine VMs](https://docs.cloud.google.com/compute/docs/instances/time-synchronization).

---
## 2025-10-31

### Fixed

Version `20251030.02` includes fixes for the plugin-based architecture that is used by guest agent. For more information about the plugin-based architecture, see [Guest agent](https://docs.cloud.google.com/compute/docs/images/guest-agent).

* The Clock Skew module no longer causes time inconsistencies on VMs. The agent no longer attempts to synchronize the hardware clock (`hwclock`) when the VM's Real-time Clock (RTC) isn't set to Coordinated Universal Time 0(UTC). For more information about how the guest agent handles clock synchronization, see [Clock Synchronization](https://docs.cloud.google.com/compute/docs/images/guest-agent-functions#clock-synchronization).
* The `vlan_setup_enabled` option now correctly sets up Dynamic Network Interfaces (NICs). [Dynamic NICs](https://docs.cloud.google.com/vpc/docs/add-dynamic-nics) now initialize reliably.
* The agent now prevents a race condition in network interface and route setup. Previously, routes were temporarily flushed if they were added before a DHCP lease was acquired. The agent now ensures routes persist correctly, preventing a brief period of missing routes. These routes were previously auto-corrected after approximately one minute.

---
## 2025-10-30

### Feature

**Generally available**: Dynamic NICs let you add or remove network interfaces
to or from an instance without restarting or recreating the instance.

You can also use Dynamic NICs when you need more network interfaces. The
maximum number of vNICs for most machine types in Google Cloud is 10; however,
you can configure up to 16 total interfaces by using Dynamic NICs.

For more information, see the following:

* [Multiple network interfaces overview](https://docs.cloud.google.com/vpc/docs/multiple-interfaces-concepts)
* [Create VM instances with multiple network interfaces](https://docs.cloud.google.com/vpc/docs/create-use-multiple-interfaces)
* [Add Dynamic NICs to an instance](https://docs.cloud.google.com/vpc/docs/add-dynamic-nics)

---
## 2025-10-28

### Feature

**Generally available**: You can create managed instance groups (MIGs) that consist
of IPv6-only VM instances.

For more information, see
[Basic scenarios for creating managed instance groups (MIGs)](https://docs.cloud.google.com/compute/docs/instance-groups/creating-groups-of-managed-instances).

---
## 2025-10-21

### Fixed

Version `20251009.01` of the guest agent, announced in the [October 20, 2025 release notes](https://docs.cloud.google.com/compute/docs/images/guest-environment/release-notes#October_20_2025), has been rolled back. This version introduced the plugin-based architecture to Windows but contained a bug in the [WSFC module](https://docs.cloud.google.com/compute/docs/images/guest-agent-functions#windows-failover).
To resolve this issue, guest agent version `20251011.00` is now available for Windows, which excludes the new plugin-based architecture.

### Changed

As part of the consolidation of CIQ's kernel trees, the kernel `dist-tag` that supports the Rocky Linux Optimized and Accelerator images on Compute Engine is changing from `elX_ycld_next` to `elX_y_ciq`. There are no changes to Secure Boot or GPG signing keys.

For example, `6.12.0-55.32.1.el10_0cld_next.2.1` changes to `6.12.0-55.39.1.el10_0_ciq.2.1`, where `ciq` replaces the `cld_next` tag.

This change affects the Rocky Linux 8, 9, and 10 optimized and accelerator images in an upcoming kernel update over the next month. The major version 8 and 9 kernels now include FIPS 140-3 patches as part of CIQ's ongoing FIPS 140-3 validation efforts for Rocky Linux. These patches have no effect if FIPS mode is not enabled. There are no code changes to the major version 10 kernel.

You can find the kernel source tree in the CIQ [kernel-src-tree](https://github.com/ctrliq/kernel-src-tree) GitHub repository.

### Feature

**Generally available**: Future reservations let you reserve capacity for a
specific date up to one year in advance. For more information, see
[About future reservation requests](https://docs.cloud.google.com/ai-hypercomputer/docs/reserve-capacity).

---
## 2025-10-20

### Feature

Version `20251009.01` of the guest agent, which introduces the plugin-based
architecture to Windows, is now available.

For more information about the plugin-based architecture, see
[Guest agent](https://cloud.google.com/compute/docs/images/guest-agent).

### Security

A vulnerability affecting AMD Zen 5 processors (Turin) is being addressed. For more information, see the
[GCP-2025-058 security bulletin](https://docs.cloud.google.com/compute/docs/security-bulletins#gcp-2025-058).

### Feature

**Generally Available**: The G4
[accelerator-optimized machine series](https://docs.cloud.google.com/compute/docs/accelerator-optimized-machines#g4-series)
is designed for graphics-intensive workloads such as NVIDIA Omniverse simulations,
video transcoding, and virtual desktops. The G4 machine series also provides a
cost-effective solution for single-host inference and model tuning.
The G4 machine series is available in the following regions and zones:

* APAC
  + Jurong West, Singapore: `asia-southeast1-b`
* Europe
  + Eemshaven, Netherlands: `europe-west4-a`
* North America
  + Council Bluffs, Iowa: `us-central1-b`
  + Ashburn, Virginia: `us-east4-c`
  + Columbus, Ohio: `us-east5-c`

To get started with G4 machine types, see
[Create a G2 or G4 instance](https://docs.cloud.google.com/compute/docs/gpus/create-gpu-vm-g-series).

---
## 2025-10-18

### Feature

**Generally Available**: You can use the Compute Engine alpha API at the
project level through a self-service process. By enabling the alpha API, you can
use the Google Cloud console, Google Cloud CLI, API, and Terraform to view and manage
preview features. For more information, see [Use the Compute Engine alpha API](https://docs.cloud.google.com/compute/docs/reference/rest/alpha).

---
## 2025-10-17

### Feature

**Generally Available**: You can use the Compute Engine alpha API at the
project level through a self-service process. By enabling the alpha API, you can
use the Google Cloud console, Google Cloud CLI, API, and Terraform to view and manage
preview features. For more information, see [Use the Compute Engine alpha API](https://docs.cloud.google.com/compute/docs/reference/rest/alpha).

---
## 2025-10-16

### Changed

Starting with SUSE Linux Enterprise Server (SLES) 16, including variants for SAP, the default file system for the root partition (`/`) is [Btrfs](https://en.wikipedia.org/wiki/Btrfs), which replaces the previous default of XFS. For more information, see [File systems in SLES](https://documentation.suse.com/sles/15-SP7/html/SLES-all/cha-filesystems.html#sec-filesystems-major-btrfs-suse) in the SUSE documentation.

---
## 2025-10-06

### Changed

The Google Cloud optimized (`-optimized-gcp`) and accelerated
(`optimized-gcp-nvidia-*`) versions of the Rocky Linux images now include the
[CIQ SIG/Cloud Next repository](https://docs.ciq.com/rlc/ciq-sig-cloud-next/).
This repository provides a cloud-optimized kernel. Additionally, the accelerated
images now also include the [CIQ SIG/Cloud Next Nonfree
repository](https://gitlab.com/ctrl-iq-public/sig-cloud-next/next-nonfree),
which provides access to proprietary GPU drivers for the cloud-optimized kernel.

This update is applied to images created on or after September 12, 2025.

For more information about Rocky Linux OS images, see [Rocky
Linux](https://docs.cloud.google.com/compute/docs/images/os-details#rocky_linux) on
the operating system details page.

---
## 2025-10-02

### Feature

Version `20250930.01` of the guest agent, which introduces the plugin-based
architecture to Debian 11, is now available.

For more information about the plugin-based architecture, see
[Guest agent](https://cloud.google.com/compute/docs/images/guest-agent).

---
## 2025-09-30

### Fixed

Version `20250930.01` includes the following fixes for issues found in the
plugin-based architecture. For more information about the plugin-based
architecture, see [Guest agent](https://cloud.google.com/compute/docs/images/guest-agent).

* Fixes an issue where the networking module incorrectly added routes when
  `ip_forwarding` and `target_instance_ips` settings were disabled in `/etc/default/instance_configs.cfg`.
* Prevents unnecessary error logs in the OS Login module caused by attempts to
  read a non-existent file.

---
## 2025-09-26

### Feature

Version `20250926.00` of the guest agent is now available. This guest agent
version introduces the plugin-based architecture to Debian 12.

For more information about the plugin-based architecture, see
[Guest agent](https://cloud.google.com/compute/docs/images/guest-agent).

---
## 2025-09-22

### Feature

**Generally available**: You can create and use Flex-start VMs. Flex-start VMs are virtual machine (VM) instances that can run for up to seven days, and that use the flex-start provisioning model. This model provisions resources from a secure pool of capacity, increasing your chances of obtaining high-demand resources like GPUs. These features make Flex-start VMs suitable for short-duration workloads that can start at any time, such as the following:

* Small model pre-training
* Model fine-tuning
* High performance computing (HPC) simulation
* Batch inference

You can create standalone Flex-start VMs, or add Flex-start VMs all at once to a managed instance group (MIG) by using resize requests. Based on the machine type that your Flex-start VMs use, you get discounts for vCPUs, memory, and any attached GPUs.

For more information, see [About Flex-start VMs](https://cloud.google.com/compute/docs/instances/about-flex-start-vms).

---
## 2025-09-18

### Feature

Version `20250918.01` of the guest agent is now available. This guest agent
version introduces the plugin-based architecture to the following Debian and
Enterprise Linux 10 operating systems:

* Red Hat Enterprise Linux (RHEL) 10
* Rocky Linux 10
* CentOS Stream 10
* Debian 13

For more information about the plugin-based architecture, see
[Guest agent](https://cloud.google.com/compute/docs/images/guest-agent).

### Fixed

Version `20250918.01` includes the following fixes for issues found in
plugin-based architecture. For more information about the plugin-based
architecture, see [Guest agent](https://cloud.google.com/compute/docs/images/guest-agent).

* Corrects an issue in the OS Login module that was incorrectly writing `perm_denied=die`
  [PAM](https://en.wikipedia.org/wiki/Pluggable_Authentication_Module) module
  configuration when two-factor authentication isn't enabled.
* Fixes an issue in the metadata-based SSH module where re-adding a user didn't
  add the user to the sudoers group.

---
## 2025-09-17

### Changed

Compute Engine enforces limits to the total baseline performance that a project's Hyperdisk Balanced and Hyperdisk Balanced High Availability disks that are in the same zone can consume at the same time. The aggregate baseline performance limit is 50 GiB/s of throughput and 500,000 IOPS, and it only applies to baseline performance. For a detailed explanation, see [Concurrent consumption limits for baseline performance](https://cloud.google.com/compute/docs/disks/hyperdisk-performance#baseline_consumption_limits).

---
## 2025-09-15

### Feature

**Generally available**: You can decrease a Compute Engine instance shutdown time by skipping the guest OS shutdown. This action speeds up an instance stop or deletion operation to release resources and quota faster. However, as abrupt guest OS shutdowns may cause data loss or corrupt file system data, we recommend that you skip a guest OS shutdown only when you delete instances, or when you stop instances which boot disks you don't plan to reuse. For more information, see [Decrease Compute Engine instances shutdown time](https://cloud.google.com/compute/docs/instances/decrease-shutdown-time).

---
## 2025-09-12

### Feature

**Preview**: H4D VMs, designed for high performance computing (HPC) workloads, are now in preview. Based on 5th generation AMD EPYC Turin with Cloud RDMA 200 Gbps networking, H4D VMs offer 192 cores (SMT disabled), up to 1,488 GB of memory, and 3,750 GiB of Local SSD. H4D is optimized for tightly-coupled applications that scale across multiple nodes and offers RDMA-enabled 200 Gbps networking.

For more information, see [H4D machine series](https://cloud.google.com/compute/docs/compute-optimized-machines#h4d_series).

---
## 2025-09-10

### Feature

**Generally available**: The [accelerator-optimized A4X machine type](https://cloud.google.com/compute/docs/accelerator-optimized-machines#a4x-vms), the first GPU VM to run on Arm, is available on Compute Engine. The A4X machine series has the NVIDIA GB200 Grace Blackwell Superchips attached and runs on the NVIDIA GB200 NVL72 platform. Use this machine type to run your large artificial intelligence (AI) models, machine learning (ML), and high performance computing (HPC) workloads. The A4X machine type is currently available in the `us-central1-a` zone.

---
## 2025-09-09

### Feature

Version `20250907.00` of the guest agent, which introduces the plugin-based
architecture to Enterprise Linux 8 operating systems, is now available. For more
information about the plugin-based architecture, see [Guest agent](https://cloud.google.com/compute/docs/images/guest-agent).

With this version, the plugin-based guest agent is now also available for the
following operating systems:

* Red Hat Enterprise Linux (RHEL) 8
* Rocky Linux 8
* CentOS Stream 8
* Oracle Linux 8
* AlmaLinux 8

### Fixed

Version `20250907.00` includes the following fixes for issues found in guest
agent version `20250901.00`:

* Corrects an issue in the OS Login module that was incorrectly handling
  optional runtime systemd dependencies and causing an error log.
* Fixes a bug that could cause the metadata SSH key module to enter an infinite
  loop when setting up SSH keys. This occurred if an initial setup attempt failed
  and the metadata server returned the SSH keys in a different order on a
  subsequent retry.

### Changed

Hyperdisk Balanced High Availability disks are available in all regions.
Hyperdisk Balanced High Availability disks synchronously replicate disk data from one zone to another. Cross-zonal replication provides data protection in the unlikely event of a zonal outage. For more information, see [About Hyperdisk Balanced High Availability](https://cloud.google.com/compute/docs/disks/hd-types/hyperdisk-balanced-ha).

### Feature

**Preview:** Eight new organization policy constraints are available to help you
enforce security best practices for Compute Engine virtual machine (VM)
instances.

These [managed constraints](https://cloud.google.com/resource-manager/docs/organization-policy/using-constraints#managed-constraints)
simplify governance for common security scenarios and integrate with safe
rollout tools like
[dry-run](https://cloud.google.com/resource-manager/docs/organization-policy/dry-run-policy)
and
[simulation](https://cloud.google.com/policy-intelligence/docs/test-organization-policies),
letting you test their impact before enforcement.

The new constraints are as follows:

* `compute.managed.disableNestedVirtualization`
* `compute.managed.disableSerialPortAccess`
* `compute.managed.disableSerialPortLogging`
* `compute.managed.disallowGlobalDns`
* `compute.managed.requireOsConfig`
* `compute.managed.requireOsLogin`
* `compute.managed.vmCanIpForward`
* `compute.managed.vmExternalIpAccess`

These constraints can evaluate metadata values at the [VM instance, project, or
zonal level](https://cloud.google.com/compute/docs/metadata/overview#metadata-directories). For more information about these managed constraints, see [Managed
Constraints](https://cloud.google.com/resource-manager/docs/organization-policy/org-policy-constraints#managed-constraints) in the Resource Manager documentation.

---
## 2025-09-04

### Feature

Hyperdisk Balanced High Availability (Hyperdisk Balanced HA) volumes attached to C3 instances have increased performance limits for several C3 machine types. The new limits for the updated machine types are as follows:

* `c3-*-8`: 50,000 IOPS and 800 MiB/s of throughput
* `c3-*-22`: 120,000 IOPS and 1,800 MiB/s of throughput
* `c3-*-44`: 160,000 IOPS and 2,400 MiB/s of throughput
* `c3-*-88`: 160,000 IOPS and 4,800 MiB/s of throughput
* `c3-*-176`: 160,000 IOPS and 10,000 MiB/s of throughput
* `c3-*-192`: 160,000 IOPS and 10,000 MiB/s of throughput

For more information, see [Performance limits when attached to an instance](https://cloud.google.com/compute/docs/disks/hd-types/hyperdisk-balanced-ha#perf-limits).

### Feature

**Generally available**: [Windows OS images](https://cloud.google.com/compute/docs/images/os-details#network-features) have been updated with a new version of the gVNIC driver. Third generation and later compute instances that use these updated Windows OS images support up to [200 Gbps networking bandwidth](https://cloud.google.com/compute/docs/network-bandwidth#summary-table) and [Jumbo frames](https://cloud.google.com/compute/docs/network-bandwidth#jumbo-mtu).

---
## 2025-08-28

### Feature

**Generally available:** [M4 memory-optimized hypermem VMs](https://cloud.google.com/compute/docs/memory-optimized-machines#m4_series) are now generally available. These smaller machine types expand the memory-optimized family to allow for greater flexibility in matching your specific application needs. Hypermem VMs have a GB/vCPU ratio of 15.5:1 and are offered in the following sizes:

* m4-hypermem-16
* m4-hypermem-32
* m4-hypermem-64

See the [Regions and zones](https://cloud.google.com/compute/docs/regions-zones) page to learn where you can create M4 VMs.

---
## 2025-08-26

### Feature

**Generally available**: You can create instances that use only IPv6 IP addresses. For more information, see [Create an IPv6-only instance](https://cloud.google.com/compute/docs/instances/create-ipv6-instance#create-vm-ipv6-only).

---
## 2025-08-20

### Feature

You can use instant snapshots to back up Extreme Persistent Disk volumes. For more information, see [About instant snapshots](https://cloud.google.com/compute/docs/disks/instant-snapshots).

---
## 2025-08-14

### Feature

**Public Preview**: You can now access the Compute Engine alpha API at the project level through a self-service process. By enabling the alpha API, you can use the Google Cloud console, gcloud CLI, API, and Terraform to view and manage Preview features. For more information, see [Use the Compute Engine alpha API](https://cloud.google.com/compute/docs/reference/rest/alpha).

---
## 2025-08-13

### Feature

**Generally available:** License Manager is now generally available. License Manager lets you subscribe, manage, and track your third-party license usage on Google Cloud. As an administrator, you can use License Manager to offer per-user licensing products, like Microsoft Office, to your users with no long-term commitments and no overhead of managing compliance.

For more information, see [About License Manager](https://cloud.google.com/compute/docs/instances/windows/license-manager).

---
## 2025-08-11

### Feature

**Preview**: The
[G4 accelerator-optimized machine series](https://cloud.google.com/compute/docs/accelerator-optimized-machines#g4-series)
is designed for graphics-intensive workloads such as NVIDIA Omniverse
simulations, video transcoding, and virtual desktops. The G4 machine series also
provides a cost-effective solution for single-host inference and model tuning.

Powered by the 5th Generation AMD EPYC Turin CPU platform and featuring
[NVIDIA RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
GPUs, the G4 machine series offer significant performance improvements over the
previous G2 machine series. For available G4
regions and zones, see
[GPU regions and zones](https://cloud.google.com/compute/docs/gpus/gpu-regions-zones#view-using-table).

To get started with G4 machine types, contact your Google account team.

### Feature

You can attach up to 128 instances to the same Hyperdisk ML volume whose size is between 2 TiB and 16 TiB. The previous limit was 30. For more information, see [Share a disk between instances](https://cloud.google.com/compute/docs/disks/sharing-disks-between-vms).

---
## 2025-08-05

### Feature

For Hyperdisk Throughput, the maximum IOPS for a single volume has increased from 600 MiB/s to 2,400 MiB/s. The maximum IOPS for a single volume has increased from 2,400 IOPS to 9,600 IOPS. Hyperdisk Throughput volumes are designed for cost-sensitive workloads, analytics workloads, and workloads that have sequential I/O and large block sizes. For more information, see [About Hyperdisk Throughput](https://cloud.google.com/compute/docs/disks/hd-types/hyperdisk-throughput).

### Feature

**Generally Available**: The storage-optimized Z3 machine series offers a bare metal (`z3-highmem-192-highlssd-metal`) machine type with 192 vCPUs, 1,536 GB of memory, and 72 TiB of Local SSD storage.

Bare metal instances let you create an instance with direct access to the machine's CPU and memory, without a virtualization layer in the middle. Z3 uses [Titanium](https://cloud.google.com/titanium) to deliver more compute and memory resources for your workloads by offloading network and I/O processing from the host hardware. To learn more, see [Z3 machine series](https://cloud.google.com/compute/docs/storage-optimized-machines#z3_series). For information about bare metal instances, including regional availability, see [Bare metal instances on Compute Engine](https://cloud.google.com/compute/docs/instances/bare-metal-instances).

### Deprecated

The Compute Engine feature that deploys containers on VMs during VM creation is deprecated. For more information about the alternative solutions for running containers on VMs and MIGs, see [Compute Engine container startup agent deprecation](https://cloud.google.com/compute/docs/deprecations/container-startup-agent-on-compute).

---
## 2025-07-30

### Feature

**Generally available**: The general purpose C4 machine series now supports the following machine types on Intel's Xeon 6 processor (Granite Rapids):

* C4 VMs with Titanium Local SSD attached using new machine types:
  + `c4-standard-*-lssd`
  + `c4-highmem-*-lssd`
* New bare metal machine types:
  + `c4-standard-288-metal`
  + `c4-highmem-288-metal`
* C4 `standard`, `highmem`, and `highcpu` VMs with 144 and 288 vCPUs

To learn more, see the [C4 machine series](https://cloud.google.com/compute/docs/general-purpose-machines#c4_series).

For more information, about the attached Local SSD disks, see [Machine types that automatically attach Local SSD disks](https://cloud.google.com/compute/docs/disks/local-ssd#lssd_disks_fixed).

---
## 2025-07-25

### Changed

Hyperdisk Extreme is available in all regions and zones.
For more information, see [About Hyperdisk Extreme](https://cloud.google.com/compute/docs/disks/hd-types/hyperdisk-extreme).

### Changed

You can now resize Hyperdisk Balanced volumes twice within a 4-hour window. For more information, see [Capacity changes](https://cloud.google.com/compute/docs/disks/modify-hyperdisks#capacity_changes).

---
## 2025-07-24

### Feature

**Generally available**: The general-purpose C4 machine series now supports Hyperdisk Balanced High Availability. For more information, see [Supported disk types for C4](https://cloud.google.com/compute/docs/general-purpose-machines#supported_disk_types_for_c4).

---
## 2025-07-23

### Changed

When a regional Persistent Disk volume is fully replicated, Compute Engine now refreshes its replica recovery checkpoint every 15 minutes.

Learn more about [Regional Persistent Disk replica recovery checkpoints](https://cloud.google.com/compute/docs/disks/about-regional-persistent-disk#repd-replica-recovery-checkpoint) and [how to use checkpoints to recover a degraded disk](https://cloud.google.com/compute/docs/disks/repd-failover#recover-repd-using-checkpoint).

---
## 2025-07-22

### Feature

**Preview**: Multi-writer support for Hyperdisk Extreme disks. You can give up to 16 instances simultaneous read-write access to the same disk. For more information, see [Share disks between instances](https://cloud.google.com/compute/docs/disks/sharing-disks-between-vms).

---
## 2025-07-21

### Feature

**Generally available**: The general-purpose C4D machine series offers the following bare metal machine types:

* `c4d-standard-384-metal`
* `c4d-highcpu-384-metal`
* `c4d-highmem-384-metal`

This is the first machine series to offer AMD-based bare metal instances. Bare metal instances let you create an instance with direct access to the machine's CPU and memory, without a virtualization layer in the middle. C4D uses [Titanium](https://cloud.google.com/titanium) to deliver more compute and memory resources for your workloads by offloading network and I/O processing from the host hardware. To learn more, see [C4D machine series](https://cloud.google.com/compute/docs/general-purpose-machines#c4d_series). For information about bare metal instances, including regional availability, see [Bare metal instances on Compute Engine](https://cloud.google.com/compute/docs/instances/bare-metal-instances#c4d-metal).

---
## 2025-07-18

### Feature

**Generally available**: You can create instant and standard snapshots from Hyperdisk volumes in multi-writer mode. You can also clone Hyperdisk volumes in multi-writer mode.

For more information, see [Share disks between instances](https://cloud.google.com/compute/docs/disks/sharing-disks-between-vms).

---
## 2025-07-15

### Changed

Compute flexible committed use discounts (CUDs) offer expanded coverage by
supporting the following resources and services:

* Memory-optimized M1, M2, M3, and M4 VMs
* Compute-optimized H3 instances
* Cloud Run services with request-based billing
* Cloud Run Functions

To receive the expanded coverage for flexible CUDs, you must opt in to the new
spend-based CUD model. Cloud Billing accounts that meet specific criteria are
automatically opted into the new model. On January 21, 2026, all remaining
accounts will automatically migrate to the new model. You can opt in before that
date to start receiving the expanded coverage. To learn more about the new model
and the opt-in details, see
[Spend-based CUDs program improvements](https://cloud.google.com/docs/cuds-multiprice).

To learn more about this change and how your flexible CUDs apply after you opt
in, see
[Compute flexible CUDs](https://cloud.google.com/compute/docs/instances/committed-use-discounts-overview#spend_based).

---
## 2025-07-02

### Feature

**Preview**: You can reserve GPU VMs that use A4 and A3 Ultra machine types by using future reservations in calendar mode. This feature lets you reserve up to 80 GPU VMs for up to 90 days to obtain capacity for the following workloads:

* Model pre-training jobs
* Model fine-tuning jobs
* High performance computing (HPC) simulation workloads
* Short-term expected increases in inference workloads

For more information, see [About future reservation requests in calendar mode](https://cloud.google.com/compute/docs/instances/future-reservations-calendar-mode-overview).

### Feature

**Generally available**: You can create Z3 VMs using smaller machine types, ranging in size from 14 to 88 vCPUs. Also, Z3 now offers `-standardlssd` and `-highlssd` predefined machine types. These new machine types have different amounts of Local SSD capacity per vCPU.

When you use Local SSD disks with Z3 VMs, you can receive committed use discounts (CUDs) without needing to [attach reservations to your commitments](https://cloud.google.com/compute/docs/instances/reservations-with-commitments#committed_resources_that_require_attached_reservations).

For more information, see [Storage-optimized machines](https://cloud.google.com/compute/docs/storage-optimized-machines).

### Feature

**Preview**: The general purpose C4 machine series now supports the following machine types on Intel's Xeon 6 processor (Granite Rapids):

* C4 VMs with Titanium Local SSD attached using two new machine types:
  + `c4-standard-*-lssd`
  + `c4-highmem-*-lssd`
* Three new bare metal machine types:
  + `c4-standard-288-metal`
  + `c4-highcpu-288-metal`
  + `c4-highmem-288-metal`
* C4 `standard`, `highmem`, and `highcpu` VMs with 144 and 288 vCPUs

To learn more, see the [C4 machine series](https://cloud.google.com/compute/docs/general-purpose-machines#c4_series).

For more information, about the attached Local SSD disks, see [Machine types that automatically attach Local SSD disks](https://cloud.google.com/compute/docs/disks/local-ssd#lssd_disks_fixed).

---
## 2025-06-30

### Feature

**Generally available**: You can now modify licenses attached to your disks. Previously, licenses on disk resources were immutable. You had to delete and recreate disks, or engage our support team to change licenses.

This feature provides greater flexibility for managing your disk licenses. You can now:

* Append, remove, replace, and view the history of license updates.
* Perform in-place license upgrades, such as [Ubuntu to Ubuntu Pro](https://cloud.google.com/compute/docs/images/premium/ubuntu-pro/upgrade-from-ubuntu), using the `gcloud` CLI and REST.
* [Switch from PAYG to BYOS billing](https://cloud.google.com/compute/docs/licenses/switch-between-payg-and-byos) models.
* Review [license changes and restrictions](https://cloud.google.com/compute/docs/licenses/license-changes-and-restrictions) and [append a RHEL ELS](https://cloud.google.com/compute/docs/images/premium/rhel/append-els-licenses) license to a newer version.

For more information on how to manage licenses, see [Manage licenses](https://cloud.google.com//compute/docs/licenses/manage).

---
## 2025-06-27

### Feature

**Generally available**: You can specify a custom ephemeral external IPv6 address when creating an instance. For more information, see [Create instances that use IPv6 addresses](https://cloud.google.com/compute/docs/instances/create-ipv6-instance).

---
## 2025-06-13

### Feature

**Generally available**: General purpose [C4D machine types](https://cloud.google.com/compute/docs/general-purpose-machines#c4d_series), powered by the fifth generation AMD EPYC processors (Turin) and Google Titanium, are generally available.

C4D is designed to run mission-critical workloads including web app and game servers, AI inference, web serving, video streaming, and data centric applications like analytics, relational, and in-memory databases.

C4D is available in `standard`, `highmem`, and `highcpu` machine types and supports only Google Cloud Hyperdisk storage and Titanium SSD. To learn more about C4D, refer to the [C4D release blog](https://www.google.com/url?q=https://cloud.google.com/blog/products/compute/c4d-vms-unparalleled-performance-for-business-workloads). For details about where you can create C4D instances, see the [Regions and zones](https://cloud.google.com/compute/docs/regions-zones#available) page.

### Feature

**Preview**: Dynamic NICs let you add or remove network interfaces to or from an instance without having to restart or recreate the instance.

You can also use Dynamic NICs when you need more network interfaces. The maximum number of vNICs for most machine types in Google Cloud is 10; however, you can configure up to 16 total interfaces by using Dynamic NICs.

For more information, see the following:

* [Multiple network interfaces overview](https://cloud.google.com/vpc/docs/multiple-interfaces-concepts)
* [Create VM instances with multiple network interfaces](https://cloud.google.com/vpc/docs/create-use-multiple-interfaces)
* [Add Dynamic NICs to an instance](https://cloud.google.com/vpc/docs/add-dynamic-nics)

---
## 2025-06-11

### Feature

**Preview**: The storage-optimized Z3 machine series offers a bare metal (`-metal`) machine type with 192 vCPUs. Bare metal instances let you create an instance with direct access to the machine's CPU and memory, without a virtualization layer in the middle. To learn more, see [Z3 machine series](https://cloud.google.com/compute/docs/storage-optimized-machines#z3_series). For information about bare metal instances, including regional availability, see [Bare metal instances on Compute Engine](https://cloud.google.com/compute/docs/instances/bare-metal-instances).

---
## 2025-06-10

### Security

A vulnerability (CVE-2025-2884) affecting Shielded VMs using virtual Trusted Platform Module (vTPM) was discovered and is being addressed. For more information, see the [GCP-2025-031 security bulletin](https://cloud.google.com/compute/docs/security-bulletins#gcp-2025-031).

---
## 2025-06-06

### Changed

**Generally available**: The [Security Risk Overview dashboard for Compute Engine](https://cloud.google.com/compute/docs/monitor-security-risks-console) is generally available. In addition, it provides a **Top CVE findings** table that lists the most severe CVEs that affect your Compute Engine instances.

---
## 2025-06-04

### Feature

**Preview**: OS Login now supports connections from SSH certificates in addition to SSH keys. For more information, see [Set up OS Login to require SSH certificates for SSH connections](https://cloud.google.com/compute/docs/oslogin/certificates).

---
## 2025-06-03

### Feature

**Preview**: You can enable your project to send HTTP requests to a Compute Engine feature alpha URI. This action lets you test and develop with experimental features in the alpha stage using REST. For more information, see [Use the Compute Engine API in alpha](https://cloud.google.com/compute/docs/reference/rest/alpha).

---
## 2025-06-02

### Feature

**Preview**: The general-purpose C4D machine series offers bare metal (`-metal`) machine types with 384 vCPUs. Bare metal instances let you create an instance with direct access to the machine's CPU and memory, without a virtualization layer in the middle. To learn more, see [C4D machine series](https://cloud.google.com/compute/docs/general-purpose-machines#c4d_series). For information about bare metal instances, including regional availability, see [Bare metal instances on Compute Engine](https://cloud.google.com/compute/docs/instances/bare-metal-instances).

---
