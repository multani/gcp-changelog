# Cluster Toolkit

## 2026-12-02

### Breaking

Cluster Toolkit v1.110.0 introduces the following breaking changes:

* Migrates default operating system (OS) images to
  [Advanced Compute Images (ACI)](https://docs.cloud.google.com/compute/docs/images/workload/aci-images),
  published in the `advanced-compute-images` project. If you redeploy an
  existing cluster with v1.110.0, then Cluster Toolkit deletes and recreates
  virtual machines (VMs) that use a default image, and you lose all data on
  their boot disks. This migration introduces the following changes:

  + The [`vm-instance`](https://docs.cloud.google.com/cluster-toolkit/docs/modules/vm-instances),
    [`nfs-server`](https://github.com/GoogleCloudPlatform/cluster-toolkit/tree/main/community/modules/file-system/nfs-server),
    [`batch-job-template`](https://docs.cloud.google.com/cluster-toolkit/docs/modules/batch-job-template),
    [`novnc-desktop`](https://github.com/GoogleCloudPlatform/cluster-toolkit/tree/main/community/modules/remote-desktop/novnc-desktop),
    and
    [HTCondor](https://github.com/GoogleCloudPlatform/cluster-toolkit/tree/main/community/modules/scheduler)
    modules default to ACI Rocky Linux 9.
  + The
    [`chrome-remote-desktop` module](https://github.com/GoogleCloudPlatform/cluster-toolkit/tree/main/community/modules/remote-desktop/chrome-remote-desktop)
    defaults to public Ubuntu 24.04 instead of Debian 12.
  + GPU image builds for Slurm on
    [A3 Mega](https://docs.cloud.google.com/cluster-toolkit/docs/deploy/slurm/deploy-a3-mega-cluster),
    [G4](https://github.com/GoogleCloudPlatform/cluster-toolkit/blob/main/examples/ml-slurm-g4.yaml),
    and in the
    [`build-service-images` directory](https://github.com/GoogleCloudPlatform/cluster-toolkit/tree/main/examples/machine-learning/build-service-images)
    use ACI Ubuntu 24.04 with NVIDIA driver 595 and CUDA 13.2.
  + Cluster Toolkit removes four example blueprints; `ml-slurm`,
    `hpc-slurm-ubuntu2204`, `tutorial-starccm-slurm`, and
    `a3mega-slurm-gcsfuse-lssd`. The `a3mega-slurm-gcsfuse-lssd` blueprint has
    been merged into the
    [`a3mega-slurm-blueprint.yaml` file](https://github.com/GoogleCloudPlatform/cluster-toolkit/blob/main/examples/machine-learning/a3-megagpu-8g/a3mega-slurm-blueprint.yaml).
  + Debian 12 and Ubuntu 22.04 are no longer used as default images, except for
    [A3 High](https://docs.cloud.google.com/cluster-toolkit/docs/deploy/slurm/create-a3-high-cluster), which
    uses ACI Ubuntu 22.04.

  For more information, see the
  [ACI migration announcement for v1.110.0 on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/6806).
* Removes the `schedmd-slurm-gcp-v6-nodeset-tpu` module for Cloud TPU v4 and
  earlier (v2 through v4) on Slurm. Before you upgrade to v1.110.0 or later,
  delete any Cloud TPU v4 or earlier VMs that use this module.
* Aligns the `--build-context` flag for Crane to the `WORKDIR` directory.
* Enforces public access prevention on Cloud Storage buckets that Cluster
  Toolkit creates, including in the
  [`cloud-storage-bucket` module](https://docs.cloud.google.com/cluster-toolkit/docs/modules/cloud-storage-bucket).
* Sets the default value of the `release_channel` variable to `REGULAR` in the
  [`gke-cluster` module](https://docs.cloud.google.com/cluster-toolkit/docs/modules/gke-cluster) for Google
  Kubernetes Engine (GKE).
* Routes eligible
  [static compute nodes](https://docs.cloud.google.com/cluster-toolkit/docs/slurm/manage-static-nodes) in
  Slurm to managed instance groups (MIGs) when the `provisioning_engine`
  variable in the
  [`schedmd-slurm-gcp-v6-nodeset` module](https://docs.cloud.google.com/cluster-toolkit/docs/modules/slurm-nodeset)
  is set to `AUTO` (the default). To opt out, set `provisioning_engine` to
  `BULK_INSERT` in the module's `settings` block in your blueprint.

### Feature

Cluster Toolkit v1.110.0 is available. This release adds opt-in support to
export deployments to [Cluster Director](https://docs.cloud.google.com/cluster-director/docs/overview) and
adds support for best-effort provisioning in the
[`gke-node-pool` module](https://docs.cloud.google.com/cluster-toolkit/docs/modules/gke-node-pool).

This release also updates the
[`kubectl-apply` module](https://docs.cloud.google.com/cluster-toolkit/docs/modules/kubectl-apply) to support
custom Helm values for Kueue through the `kueue.helm_values_path` variable and
optional installation of `k8s-aibom`, which is disabled by default. The
[Managed Lustre](https://docs.cloud.google.com/cluster-toolkit/docs/modules/managed-lustre-instance) client
also supports Rocky Linux 9 and Ubuntu 24.04.

This release improves how the
[`gcluster job submit` command](https://docs.cloud.google.com/cluster-toolkit/docs/reference/gcluster-job-submit)
handles `kubeconfig` contexts and prevents telemetry calls from the CLI in
air-gapped environments. You can also dynamically provision Cloud TPU slices on
Kubernetes and push container images to Open Container Initiative (OCI)
registries outside of Artifact Registry. The command lets you submit jobs
without Kueue, use `nfs://` mounts, set the `subPath` field for
PersistentVolumeClaims (PVCs), and request fractional resources with the
`--cpu` and `--memory` flags. Preflight checks validate the head node pool for
[Pathways workloads](https://docs.cloud.google.com/cluster-toolkit/docs/deploy/gke/run-workloads-pathways)
and expose unschedulable Pod events.

This update also emits machine-readable input constraints in JSON and YAML
output from the
[`gcluster explain` command](https://docs.cloud.google.com/cluster-toolkit/docs/reference/gcluster-explain).
Cluster Toolkit also keeps the `ghpc_creator` label stable when you re-render a
deployment. This stability prevents unintended replacement of immutable
resources, such as Slurm instance templates, during the
[`gcluster create -w`](https://docs.cloud.google.com/cluster-toolkit/docs/reference/gcluster-create) and
[`gcluster deploy`](https://docs.cloud.google.com/cluster-toolkit/docs/reference/gcluster-deploy) commands.

For more information, see the [v1.110.0 release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/6800).

---
## 2026-11-16

### Breaking

Cluster Toolkit v1.109.0 disables the `hostNetwork` setting on Cloud TPU
workloads and [Pathways
workloads](https://docs.cloud.google.com/cluster-toolkit/docs/deploy/gke/run-workloads-pathways) when you
pass the `--service-account` flag to the `gcluster job submit` command.

### Feature

Cluster Toolkit v1.109.0 is available. This release introduces browser-based
noVNC desktops for
[Slurm clusters](https://docs.cloud.google.com/cluster-toolkit/docs/quickstarts/slurm-cluster) and adds
blueprint support for [A5X bare metal
instances](https://docs.cloud.google.com/compute/docs/instances/bare-metal-instances#a5x-metal) on Google
Kubernetes Engine (GKE).

This release also adds sidecar containers for the ML Diagnostics collector,
flags for telemetry ports, and the `--pathways-run-sps-workload` flag to the
[`gcluster job submit`
command](https://docs.cloud.google.com/cluster-toolkit/docs/reference/gcluster-job-submit). The
`gcluster job submit` command also automatically discovers
`kubernetes.io/dockerconfigjson` secrets in the target namespace to pull
container images.

This release lets you use custom service accounts with Compute Engine instance
templates in the [`batch-job-template`
module](https://docs.cloud.google.com/cluster-toolkit/docs/modules/batch-job-template), and validates
partition names for Slurm in the `job_submit.lua` script to help prevent command
injection.

For more information, see the [v1.109.0 release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/6696).

---
## 2026-10-13

### Feature

Cluster Toolkit v1.106.0 is available. This release adds support for
flexible managed instance groups on [static compute
nodes](https://docs.cloud.google.com/cluster-toolkit/docs/slurm/manage-static-nodes), multiple network
interfaces (multi-NIC) for Google Cloud Managed Lustre instances, and parallelism
controls for Terraform to accelerate cluster deployment and teardown.

This release also introduces the `cloud-build` community module to build container images
with Cloud Build.

Additionally, this release adds preflight checks for storage profiles when you
[submit jobs](https://docs.cloud.google.com/cluster-toolkit/docs/reference/gcluster-job-submit) and cleans up
gateways when you
[cancel jobs](https://docs.cloud.google.com/cluster-toolkit/docs/reference/gcluster-job-cancel).

This update also scopes the `--main-only` flag in the
[`gcluster job logs` command](https://docs.cloud.google.com/cluster-toolkit/docs/reference/gcluster-job-logs)
to the main Pod and its default container.

For more information, see the
[release announcement on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/6467).

---
## 2026-10-02

### Feature

Cluster Toolkit v1.105.0 is available. This release adds support for
Slurm on Cloud TPU 7x and
optional support for managed instance groups (MIGs) on
static compute nodes that use
A4X machine types.

This release also adds storage profiles and volume attributes for
[Cloud Storage FUSE](https://docs.cloud.google.com/storage/docs/cloud-storage-fuse/overview) in job submissions,
and unifies Google Kubernetes Engine (GKE) blueprints for GPU and
Cloud TPU workloads to support dynamic consumption options.

Additionally, this release adds the `repository_name` variable to override
repository names and fixes the output for the registry URL in the Artifact Registry
module.

This update also introduces the `pre-existing-project` community module and
resolves an HTTP 400 error when Slurm checks the deletion status of virtual
machines (VMs).

For more information, see the
[release announcement on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/6407).

---
## 2026-09-22

### Feature

Cluster Toolkit v1.104.0 is available. This release adds agent skills
to let you debug Kueue workloads on Google Kubernetes Engine (GKE) and migrate from
the Accelerated Processing Kit (XPK).

It also adds optional support for managed instance groups on
[static compute nodes](https://docs.cloud.google.com/cluster-toolkit/docs/slurm/manage-static-nodes) and
[Private Service Connect
interfaces](https://docs.cloud.google.com/vpc/docs/about-private-service-connect-interfaces) on
Slurm nodesets and login nodes.

Additionally, `gcluster` now validates
[placement policies](https://docs.cloud.google.com/compute/docs/instances/placement-policies-overview),
[reservations](https://docs.cloud.google.com/compute/docs/instances/reservations-overview), and queues when
you submit GKE jobs.

This update also runs the Lustre Networking
(LNet) setup script only when Lustre is enabled and prevents LNet errors from
causing deployments to fail. For more information, see the
[release announcement on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/6355).

---
## 2026-09-11

### Security

Google addressed multiple security vulnerabilities in Slurm that affect
Cluster Toolkit. For more information, see the
[security bulletin](https://docs.cloud.google.com/cluster-toolkit/docs/security-bulletins#gcp-2026-062).

---
## 2026-09-07

### Feature

Cluster Toolkit version v1.103.0 is available. This release simplifies
the `gcluster` job configuration workflow, adds dynamic catalog fallback for
system node pools, increases the maximum system node pool limit to 150 nodes,
and replaces deprecated `e2` instances with `n2d` across daily tests and
configurations. This release also upgrades Slurm to version 25.11.8 to address
multiple security vulnerabilities. For more information about the vulnerabilities, see the
[security bulletin](https://docs.cloud.google.com/cluster-toolkit/docs/security-bulletins#gcp-2026-062) and
the [release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/6280).

### Security

Google addressed a security vulnerability (CVE-2026-65107) in the Slurm `sbcast`
tool that affects Cluster Toolkit. For more information, see the
[security bulletin](https://docs.cloud.google.com/cluster-toolkit/docs/security-bulletins#gcp-2026-060).

---
## 2026-08-27

### Feature

Cluster Toolkit version v1.102.0 is available. This release enables
Multi-Tier Checkpointing (MTC) when you create GKE clusters, and
adds support for Flex unified volumes to NetApp Volumes modules. This release
also updates Slurm blueprints to use OS image families, enables Distributed
Resilient Architecture Network (DRANET) in example blueprints for A3 Ultra, A4,
Cloud TPU v7x, and Cloud TPU v6e, and updates the Go toolchain to version 1.26.
In addition, this release consolidates the lifecycle and queue management for
Kueue, validates authorized CIDR ranges in GKE blueprints,
enables `gcluster` job submission with VM boot disk fixes, and lets you disable
Private Google Access for IPv6. For details, see the
[release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/releases/tag/v1.102.0).

---
## 2026-08-20

### Feature

Cluster Toolkit version v1.101.0 is available. This release adds
support for [Persistent Disk](https://docs.cloud.google.com/compute/docs/disks/persistent-disks) storage pools to
the `vm-instance` module,
GKE node pools, and storage. The update also optimizes
dependency management to improve the user experience, and updates Cloud TPU v4
and TPU v5p shorthand mappings to use TensorCore counts. For more information,
see the [release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/6180).

---
## 2026-08-13

### Feature

Cluster Toolkit v1.100.0 is available. This release adds the
`--gke-namespace` flag to enable namespace-aware operations, enables `sauth` by
default in the Slurm module, and removes topology labels from the `nodeLabels` resources in Kueue
`ResourceFlavor` objects. For details, see the [release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/6136).

---
## 2026-08-06

### Feature

Cluster Toolkit v1.99.0 is available. This release adds built-in
Prometheus OpenMetrics telemetry for Slurm version 25.11 and later, promotes toolkit
telemetry to production, and enhances Slurm resilience to capacity constraints
and quota errors. This version also enables Multi-Tier Checkpointing (MTC) at
the job submission stage and adds GKE TPU v4 and v5p examples.
For details, see the [release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/6087).

---
## 2026-07-13

### Feature

Cluster Toolkit v1.97.0 is available. This release integrates cluster
health checks into the toolkit, adds support for collecting static node counts
from blueprints, and enforces strict Google Kubernetes Engine node auto-provisioning (NAP)
accelerator validation. For details, see the [release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5945).

---
## 2026-07-02

### Feature

Cluster Toolkit v1.96.0 is available. This release adds support for G4
Confidential VMs with Blackwell GPUs and customer-managed encryption keys (CMEK)
for storage. This version also introduces warnings for GKE
version vulnerabilities and support for the `--env` flag in the `gcluster job
submit` command to set custom environment variables. For details, see the
[release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5889).

---
## 2026-06-25

### Feature

Cluster Toolkit v1.95.0 is available. This release introduces Slurm
high availability controller support using managed instance groups (MIGs). This
version also implements Google Kubernetes Engine node auto-provisioning (NAP) and unified
compute consumption options for the `gcluster job submit` command. For details,
see the [release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5852).

---
## 2026-06-18

### Feature

Cluster Toolkit v1.94.0 is available. This release provides reservation
subblock support in the `nodeset` module for Slurm. This version also adds
`network_policy` as a variable in the `gke-cluster` module and loosens strict
Terraform version constraints across core and community modules. By moving to a
minimum version requirement, you can use newer versions of Terraform while
maintaining compatibility. For details, see the [release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5804).

---
## 2026-06-11

### Feature

Cluster Toolkit v1.93.0 is available. This release introduces example
blueprints for GKE H4D deployments that use the [flex-start provisioning
model](https://docs.cloud.google.com/compute/docs/instances/about-flex-start-vms), a [compact placement
policy](https://docs.cloud.google.com/compute/docs/instances/placement-policies-overview#about-compact-policies)
and integrated [Google Cloud ML Diagnostics](https://docs.cloud.google.com/tpu/docs/ml-diagnostics/overview).
This version also adds a Slurm high availability controller script and upgrades Slurm
images from Rocky Linux 8 to Rocky Linux 9. For details, see the [Release
announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5770).

---
## 2026-06-04

### Feature

Cluster Toolkit version 1.92.0 is available. This release introduces support for [ML Diagnostics](https://docs.cloud.google.com/tpu/docs/ml-diagnostics/overview) on TPU machine types and [node auto-provisioning](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/node-auto-provisioning) on GKE clusters. The release also adds an optional infrastructure setup for inference gateways and compact placement for Slurm clusters by using the Dynamic Workload Scheduler (DWS) flex-start provisioning model. For details, see the [Release announcement on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5744).

---
## 2026-05-14

### Feature

Cluster Toolkit v1.91.0 is available. This release introduces support
for parallel containers on TPU 7x machines. This version also adds [Telemetry
data collection options](https://docs.cloud.google.com/cluster-toolkit/docs/overview#privacy), which let
Google collect usage statistics. For details, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5665).

---
## 2026-05-06

### Feature

Cluster Toolkit v1.90.0 is available. This release adds an experimental
capability to submit jobs that you can use with the `gcluster job` command. This
version also adds support for regional AI zones in Slurm by using the
`locationPolicy.zones` resource. Additionally, this release updates examples for
GKE TPU, exposes outputs for accelerator topology and slice controllers, and
fixes several Slurm issues. For details, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/pull/5603).

---
## 2026-04-30

### Feature

Cluster Toolkit v1.89.0 is available. This release lets you
configure virtual machines (VMs) dynamically for Slurm and manage secondary
NICs by using the Networking Dynamic Resource Allocation (DRA) driver. This
release also updates the GKE A3 Mega blueprint to align with
integration tests and ensure stability. This version also adds
support to use Fractional G4 GPU instances in Slurm. For details, see the [Release
announcement on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5576).

---
## 2026-04-16

### Feature

Cluster Toolkit version v1.88.0 is available. This release adds dynamic
machine configurations by using the Compute Engine API. This release also
refactors the naming convention for Helm releases within the `kubectl-apply`
module, which helps to improve the predictability and maintainability of
deployed resources. For details, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5506).

---
## 2026-04-13

### Feature

Cluster Toolkit version v1.87.0 is available. This release adds Kueue
support for GKE A4X-Max and introduces support for Customer Managed Encryption
Keys (CMEK) in Google Cloud Managed Lustre. This release also migrates the
`install_asapd_lite` module to Helm and updates the Google Kubernetes Engine A3 High
blueprint. For details, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5469).

---
## 2026-04-02

### Feature

Cluster Toolkit version v1.86.0 is available. This release implements
and configures the Google Container Filesystem (GCFS) to stream images at the
cluster level for Google Kubernetes Engine. This release also migrates the
`kubectl_apply_manifest` module to Helm and upgrades the command-line interface
(DCGMI) for the NVIDIA Data Center GPU Manager (DCGM).

For more information about version v1.86.0, see the [Release
announcement on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5447).

---
## 2026-03-25

### Feature

Cluster Toolkit version v1.85.0 is available. This release updates the
`cloud_dns_config` setting in the `gke-cluster` module to default to `KUBE_DNS`
(CoreDNS). This version also adds Google Cloud Managed Lustre integration for
Google Kubernetes Engine with the A4X Max machine type.

For more information about this release and other minor changes, see the [Release
announcement on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5397).

---
## 2026-03-13

### Feature

Cluster Toolkit version v1.84.0 is available. This release adds disk
type validation in specific zones, updates GKE versioning for GPU
direct configurations, and fixes an issue with NCCL test scripts on A3 High
instances. For details, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5348).

---
## 2026-03-12

### Feature

Cluster Toolkit version v1.84.0 is available. This release adds disk
type validation in specific zones, updates GKE versioning for GPU
direct configurations, and fixes an issue with NCCL test scripts on A3 High
instances. For details, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5348).

---
## 2026-03-11

### Feature

Cluster Toolkit version v1.83.0 is available. This release introduces
early conditional and required validations, adds support for A4X-Max Bare Metal
on GKE and Slurm, and enables Dynamic Workload Scheduler Queued Provisioning
for TPU v6e and 7x. It also includes several module migrations to Helm and pins
Terraform to version 1.12.2. For details, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5312).

---
## 2026-03-05

### Feature

Cluster Toolkit version v1.83.0 is available. This release introduces
early conditional and required validations, adds support for A4X-Max Bare Metal
on GKE and Slurm, and enables Dynamic Workload Scheduler Queued Provisioning
for TPU v6e and 7x. It also includes several module migrations to Helm and pins
Terraform to version 1.12.2. For details, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5312).

---
## 2026-02-12

### Feature

Cluster Toolkit version v1.82.0 is available. This release adds
an A4X JBVM blueprint that is designed to provision and deploy a group of
virtual machines (VMs) for machine learning ning workloads. This release
includes a ZIP archive of binaries to the release that improves the install
process. This release removes Terraform validation for machine types. The API
validation now handles this Terraform validation because custom machine types
are not supported.

For more information about this release, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5233).

---
## 2026-02-05

### Feature

Cluster Toolkit version v1.81.0 is available. This release adds
support for the Dynamic Workload Scheduler (DWS) Flex-start provisioning model on TPU
7x and TPU v6e resources. This release also updates Slurm cluster blueprints to
use the Cloud Storage FUSE profile feature for AI/ML Cloud Storage bucket mounts.

For more information about this release, see the [Release
announcement on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5195).

---
## 2026-01-28

### Feature

Cluster Toolkit version v1.80.0 is available. This release adds
support for IPv6 and the Infrastructure Data-Plane Function (IDPF). This version
makes the H4D blueprint more concise by refactoring the `vpc` and `multivpc`
modules to support more variables. Additionally, this release integrates the
Report and Replace (R&R) API with Slurm, which lets you report faulty nodes for
repair or replacement.

For more information about this release, see the [Release announcement on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5145).

---
## 2026-01-21

### Feature

Cluster Toolkit version v1.79.0 is available. This release enables
Dynamic Workload Scheduler
Flex-start provisioning for G4 instances.

For more information about this release and other minor changes, see the
[Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5125).

---
## 2026-01-14

### Feature

Cluster Toolkit version v1.78.0 is available. This release adds a
deprecation notice for the Parallelstore module. This version also adds support
for gIB versions v1.1.1 and v1.1.0 for the Arm64-based architecture.

For more information about this release and other minor changes, see the [Release
announcement on GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5105).

---
## 2026-01-07

### Feature

Cluster Toolkit version v1.77.0 is available. This release introduces
a robust destroy process to help ensure that you can reliably delete resources from
the Cluster Toolkit. This version also adds an automated Google Cloud
resource cleanup script and integrates a Cloud Build pipeline to let you
remove resources that are no longer required.

For more information
about this release and other minor changes, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5075).

---
## 2025-12-18

### Feature

Cluster Toolkit version v1.76.0 is available. This release introduces
an example NCCL test script for Slurm on GKE and makes the `wait` parameter for
Kueue installation configurable, and adds a `wait` parameter for
Kueue in the
[examples/gke-g4/gke-g4.yaml](https://github.com/GoogleCloudPlatform/cluster-toolkit/blob/main/examples/gke-g4/gke-g4.yaml)
blueprint. For more information about this release, see the [Release
announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/5016).

---
## 2025-12-10

### Feature

Cluster Toolkit version v1.75.0 is available. This release graduates
the `cloud-storage-bucket` module to the core collection of modules and adds
integration tests for TPU v6e and TPU 7x. This version also enables Spot VM
testing for A3 Ultra instances and provides ML dependencies and dual NIC
guidance for G4 machines. For more information about this release, see the
[Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/4975).

---
## 2025-12-04

### Feature

Cluster Toolkit version v1.74.0 is available. This release adds support
for Google Cloud NetApp Volumes and introduces new blueprint files for TPU 7x
instances. This release also adds a `force_conflicts` flag that you can use when
you apply manifests using the `kubectl` command. This release also updates the
`nccl-tcpxo-installer`, `nri-device-injector`, and `nccl-test` values for
`a3-megagpu-8g` machines. For more information about this release, see the
[Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/4934).

---
## 2025-11-19

### Feature

Cluster Toolkit version v1.73.0 is available. This release adds support
for the
[GKE Inference Gateway](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-gke-inference-gateway)
and adds a new blueprint for [A3
High](https://docs.cloud.google.com/compute/docs/accelerator-optimized-machines#a3-vms) machines that
automates the process of building a custom image with a TCPx-patched kernel for
enhanced network performance. This version also includes an initial blueprint
for [G4 machine types](https://docs.cloud.google.com/compute/docs/gpus#rtx-6000-gpus) and parameterized the
gIB NCCL RDMA plugin installer in the `gke-a4x.yaml` blueprint. For more
information about this release, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/4857).

---
## 2025-11-13

### Feature

Cluster Toolkit version v1.72.0 is available. This release adds support
for Google Cloud Managed Lustre as an optional storage solution for the
`gke-tpu-v6-advanced` blueprint. This release also adds four example
blueprints to support the deployment of Sycomp storage. In addition, this release makes
improvements to the `gke-node-pool` module and `a4xhigh-slurm-blueprint.yaml`
blueprint. For more information about this release, see the [Release
announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/4841).

---
## 2025-11-03

### Feature

Cluster Toolkit version v1.71.0 is available. This release includes a
fix for a munge mount on login failure due to slow controller Slurm v6 setup, and
adds Managed Lustre support in the `gke-a4x` blueprint. For more information about
this release, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/4810).

---
## 2025-10-24

### Feature

Cluster Toolkit version v1.70.0 is available. This release adds
automated TPU support and Cloud Storage FUSE mounts in the TPU v6 blueprint and refactors
the H4D blueprint. This version also includes breaking changes, such as removing
support for the `maintenance_interval` field for reservations created by [Technical Account Managers (TAMs)](https://cloud.google.com/tam) and
migrating Jobset from static manifests to a Helm chart. For a complete list of
changes, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/4783).

---
## 2025-10-21

### Feature

Cluster Toolkit version v1.69.0 is available. This release adds
NUMA-aware scheduling in GKE clusters for G4 machines and adds a new module that
provides mount scripts for WEKA filesystems. This version also includes PSA
updates and adds a GKE sample for running the `nvidia-bug-report` shell script. For details, see
the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/4772).

---
## 2025-10-10

### Feature

Cluster Toolkit release version v1.68.0 is available. This release
introduces the option to download the NVIDIA Collective Communications Library
(NCCL) software packages `libnccl2` and `libnccl-dev` for A3U and A4H machine
types, as well as other minor changes. For more information about this release,
see the [Release Announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/4756).

This release supports the generally available, open-source IBM Spectrum Symphony
HostFactory connectors for Google Compute Engine and Google Kubernetes Engine
(GKE), which can be deployed through Cluster Toolkit to extend your on-premises
cluster or run entirely within Google Cloud. For more information, see [Run IBM
Spectrum Symphony
workloads](https://docs.cloud.google.com/compute/docs/instances/ibm-symphony).

---
## 2025-09-19

### Feature

Cluster Toolkit release version v1.67.0 is available. This release
introduces additional support for aarch64-based architecture, as well as other
minor changes. For more information about this release, see the [Release
Announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/4674).

---
## 2025-09-15

### Feature

Cluster Toolkit release version v1.66.0 is available. This release
enables Cloud Storage FUSE for H4D machine types and sets the
default cluster availability to zonal, as well as other minor changes. For more
information about this release, see the [Release Announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/4655).

---
## 2025-08-14

### Feature

Cluster Toolkit version v1.62.0 is available. This release adds new
blueprints for A4X instances and introduces a community scheduler module for
Slinky (Slurm on Kubernetes). For more details, see the [Release announcement on
GitHub](https://github.com/GoogleCloudPlatform/cluster-toolkit/discussions/4514).

---
