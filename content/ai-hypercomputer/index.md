# AI Hypercomputer

## 2026-11-09

### Feature

**Generally available**:
[Pathways on Cloud](https://docs.cloud.google.com/ai-hypercomputer/docs/workloads/pathways-on-cloud/pathways-intro)
is now generally available on Google Kubernetes Engine (GKE). Major features include
the following:

* **Single-controller execution model**: Coordinate multi-slice and multi-host
  Cloud TPU workloads from a single Python client process. Pathways uses
  asynchronous dispatch and centralized scheduling to support both Single
  Program, Multiple Data (SPMD) and Multiple Program, Multiple Data (MPMD)
  workloads. For example, training and reinforcement learning (RL) loops.
* **Resilient and elastic training**: Keep training jobs running across hardware
  interruptions with
  [resilient training](https://docs.cloud.google.com/ai-hypercomputer/docs/workloads/pathways-on-cloud/resilient-training),
  including the following capabilities:
  + **[Elastic training](https://docs.cloud.google.com/ai-hypercomputer/docs/workloads/pathways-on-cloud/resilient-training#elastic-training)**:
    Dynamically scale down to healthy Cloud TPU slices during unplanned
    hardware failures and scale back up when replacement slices rejoin without
    restarting the entire job.
  + **Suspend-resume**: Automatically save and restore high-bandwidth memory
    (HBM) state to Cloud Storage during planned GKE preemption
    events.
  + **Hot-swapping**: Remap interrupted workloads onto standby or lower-priority
    Cloud TPU slices.
* **[Colocated Python sidecar containers](https://docs.cloud.google.com/ai-hypercomputer/docs/workloads/pathways-on-cloud/porting-jax-workloads#colocated-python)**:
  Run custom Python code directly on Cloud TPU host VMs alongside
  Pathways workers. For example, multi-host data loading with
  [Grain](https://github.com/google/grain) or `RemoteIterator`, and distributed
  asynchronous checkpointing with [Orbax](https://github.com/google/orbax).
* **Interactive mode and Shared Pathways Service**: Run, inspect, and debug JAX
  workloads interactively from a notebook or terminal using
  [interactive mode](https://docs.cloud.google.com/ai-hypercomputer/docs/workloads/pathways-on-cloud/pathways-interactive-mode),
  or share a long-running pool of Cloud TPU slices on demand across
  multiple users and jobs with the
  [Shared Pathways Service](https://github.com/AI-Hypercomputer/pathways-utils/tree/main/pathwaysutils/experimental/shared_pathways_service).
* **Cluster Director, Cluster Toolkit, and GKE integration**:
  Launch JAX workloads on the Pathways runtime using
  [Cluster Director](https://docs.cloud.google.com/cluster-director/docs/overview) or
  [Cluster Toolkit](https://docs.cloud.google.com/cluster-toolkit/docs/deploy/gke/run-workloads-pathways)
  (`gcluster` with `--pathways` and `--pathways-headless`), or by deploying
  Kubernetes JobSet manifests on GKE.
* **`pathwaysutils` utility package**: Use the
  [`pathwaysutils`](https://github.com/AI-Hypercomputer/pathways-utils) Python
  package for advanced features such as the Shared Pathways Service,
  [elasticity](https://docs.cloud.google.com/ai-hypercomputer/docs/workloads/pathways-on-cloud/resilient-training#elastic-training),
  and
  [`experimental.reshard`](https://github.com/AI-Hypercomputer/pathways-utils/blob/main/pathwaysutils/experimental/reshard.py)
  for device-side data transfers across hosts over Inter-Chip Interconnect (ICI)
  or Data Center Network (DCN).
* **Standard `libtpu.so` layering and custom `libtpu.so` support**: Pathways is
  layered over the standard `libtpu.so` shared library and provides a way to
  dynamically link in a user-provided `libtpu.so` at runtime using
  [`PathwaysJobSet.with_custom_libtpu`](https://github.com/AI-Hypercomputer/pathways-utils/tree/main/pathwaysutils/experimental/gke)
  in `pathwaysutils`.
* **Single-process profiling, observability, and compilation cache**: Capture
  end-to-end JAX profiler traces across the client, proxy, resource manager, and
  Cloud TPU hosts from a single process. Reuse compiled XLA modules
  with a persistent compilation cache on Cloud Storage, and view
  Pathways control and data plane metrics in Cloud Monitoring.
* **Agentic workload debugging**: Troubleshoot failed, crashing, or stalled
  Pathways workloads on GKE using the
  [`pathways-workload` agent skill](https://github.com/google/skills/tree/main/skills/cloud/pathways-workload).
  With this skill, AI agents can inspect Cloud Logging container logs, node
  kernel logs, and GKE events to help identify root causes and
  fixes.
* **Supported Cloud TPU versions, JAX versions, and container images**:
  Supports TPU7x (Ironwood), TPU v6e (Trillium), TPU v5p, and TPU v5e for JAX
  versions 0.12.0.1, 0.12.0, 0.11.2, 0.11.1, 0.11.0, 0.10.2, and 0.10.1, with
  container images published in Artifact Registry:
  + **Image locations**:
    - **Pathways resource manager and worker**:
      `us-docker.pkg.dev/cloud-tpu-v2-images/cloud-pathways/server:TAG`
    - **IFRT proxy server**:
      `us-docker.pkg.dev/cloud-tpu-v2-images/cloud-pathways/proxy_server:TAG`
    - **Colocated Python sidecar**:
      `us-docker.pkg.dev/cloud-tpu-v2-images/cloud-pathways/colocated_python_sidecar:TAG`
  + **Image tags**: Replace `TAG` with one of the
    following tags, which are created automatically when a Pathways build
    passes qualification tests and is promoted to production:
    - `YYYYMMDD-jax_JAX_VERSION`:
      Pinned tag created by combining the UTC promotion date
      (`YYYYMMDD`) with `-jax_` and the verified
      JAX version (`JAX_VERSION`) after
      per-version qualification tests pass. For example,
      `20261108-jax_0.12.0.1`.
    - `jax-JAX_VERSION`: Rolling tag updated
      after per-version qualification tests pass to point to the most recent
      verified image for that JAX release. For example, `jax-0.12.0.1` or
      `jax-0.12.0`.
    - `latest`: Rolling tag updated when a build passes qualification tests
      against the most recent supported JAX release.

For more information, see
[Introduction to Pathways on Cloud](https://docs.cloud.google.com/ai-hypercomputer/docs/workloads/pathways-on-cloud/pathways-intro).

---
## 2026-10-06

### Feature

**Generally available**: When you reserve compute resources for creating GPU
instances through your account team, you can include a Hyperdisk
pool in the same request or in a subsequent request. This option helps ensure
that your artificial intelligence (AI) and machine learning (ML) workloads have
the storage resources that they require close to your GPU instances. For more
information, see
[Reserve capacity through your account team](https://docs.cloud.google.com/ai-hypercomputer/docs/reserve-capacity).

---
## 2026-09-07

### Security

Google addressed a security vulnerability (CVE-2026-65107) that affects Slurm
clusters. Based on the Google Cloud product that you used to create your Slurm
cluster, see one of the following to mitigate the vulnerability:

* [Security bulletin for Cluster Director](https://docs.cloud.google.com/cluster-director/docs/security-bulletins#gcp-2026-060)
* [Security bulletin for Cluster Toolkit](https://docs.cloud.google.com/cluster-toolkit/docs/security-bulletins#gcp-2026-060)

---
## 2026-08-21

### Change

AI Hypercomputer has expanded to cover all GPU machine series. Specifically,
the documentation for AI Hypercomputer has been significantly updated as
follows:

* Documentation has been added for the A3 Edge, A2, G4, G2, N1+T4, and N1+V100 GPU machine series.
* Pages are labeled based on whether they are relevant to the newly documented
  machine series for
  [general GPU](https://docs.cloud.google.com/ai-hypercomputer/docs/evaluate-general-gpus),
  the pre-existing machine series for
  [clustered GPU](https://docs.cloud.google.com/ai-hypercomputer/docs/evaluate-clustered-gpus),
  or both.

To learn more about the differences between
general GPUs and
clustered GPUs, see
[Choose your accelerator infrastructure](https://docs.cloud.google.com/ai-hypercomputer/docs/choose-infrastructure).
To view workload recommendations, see [Choose between general GPUs and clustered GPUs](https://docs.cloud.google.com/ai-hypercomputer/docs/choose-strategy).

---
## 2026-06-23

### Feature

**Preview**: You can use Gemini in the Google Cloud console as
an AI-powered interface to evaluate hardware options, estimate deployment costs,
and view recommended configurations for your clusters. Prompting
Gemini helps you reach an optimal configuration for your cluster
before you create or modify the cluster. For more information, see
[Design and optimize your cluster with Gemini](https://docs.cloud.google.com/ai-hypercomputer/docs/design-with-gemini).

---
## 2026-06-22

### Feature

**Preview**: RoCE VPC networks for VM instances support assigning alias IP
ranges to `MRDMA` vNICs. For more information about these features, see the
following:

* [RDMA network profiles](https://docs.cloud.google.com/vpc/docs/rdma-network-profiles)
* [Alias IP ranges](https://docs.cloud.google.com/vpc/docs/alias-ip)

---
## 2026-06-15

### Feature

**Preview**: Before you create Spot VMs, you can view the real-time
availability, estimated uptime, historical preemption rate, and pricing for a
specific machine type and location. This information helps you maximize the
chances of successfully creating Spot VMs and choose the
configuration that best fits your workload needs and budget. For more
information, see [Use Spot](https://docs.cloud.google.com/ai-hypercomputer/docs/consumption-models#spot).

---
## 2026-04-16

### Feature

**Generally available**: The AI Hypercomputer documentation includes support for
the A3 Mega and A3 High machine types. The addition of A3 Mega and A3 High
expand the available compute options for training and serving large-scale AI
models on Google Kubernetes Engine (GKE) and Compute Engine.

To support this effort, several new pages have been added and existing pages
updated in the AI Hypercomputer documentation where relevant. These updates
provide comprehensive guidance for deploying, managing, and optimizing the A3
Mega and A3 High machine types within the AI Hypercomputer stack.

New documentation pages include the following:

* [Create an AI-optimized instance with A3 High or A3 Mega](https://docs.cloud.google.com/ai-hypercomputer/docs/create/create-vm-a3-high-mega)
* [Create AI-optimized instances in bulk with A3 High or A3 Mega](https://docs.cloud.google.com/ai-hypercomputer/docs/create/create-vms-in-bulk-a3-high-mega)
* [Create GKE Autopilot clusters which use A3 Mega or A3 High](https://docs.cloud.google.com/ai-hypercomputer/docs/create/gke-ai-hypercompute-autopilot-a3-high-mega)
* [Create GKE Standard clusters which use A3 Mega or A3 High](https://docs.cloud.google.com/ai-hypercomputer/docs/create/gke-ai-hypercompute-standard-a3-high-mega)
* [Run NCCL on custom GKE clusters that use A3 Mega and A3 High](https://docs.cloud.google.com/ai-hypercomputer/docs/nccl/test-gke-custom-a3-mega-high)

**Note:** [Cluster management capabilities](https://docs.cloud.google.com/ai-hypercomputer/docs/cluster-capabilities)
aren't supported for A3 Mega or A3 High VMs that you created before October 1,
2025. To check if your A3 Mega or A3 High VMs have cluster management
capabilities, verify that the `deploymentType` field in the reservation that you
used to create the VMs is set to [DENSE](https://docs.cloud.google.com/ai-hypercomputer/docs/view-reserved-capacity#view-reservation).
For more information about using A3 Mega or A3 High VMs in a cluster, contact
your account team.

---
## 2026-03-02

### Feature

**Generally available**: You can apply compact placement policies to standalone
Flex-start VMs. These policies let you colocate your standalone
Flex-start VMs in adjacent blocks or in the same block. Applying
a compact placement policy gives you more control over VM placement and helps
minimize network latency for AI/ML workloads. For more information, see
[Use Flex-start](https://docs.cloud.google.com/ai-hypercomputer/docs/consumption-models#flex-start).

---
## 2025-12-12

### Issue

Workloads on A4 VMs might experience interruptions due to a firmware issue
for NVIDIA B200 GPUs. To help prevent the issue, we recommend resetting the GPUs
on A4 VMs at least once every 60 days. For more information, see the
[known issue](https://docs.cloud.google.com/ai-hypercomputer/docs/troubleshooting/known-issues#a4-firmware).

---
## 2025-12-09

### Feature

**Generally available**: You can enable node health prediction in an
AI-optimized GKE cluster to help the cluster avoid scheduling workloads on nodes
that are likely to degrade within the next five hours. This approach helps
minimize interruptions for critical and interruption-sensitive workloads, such
as large-scale training. For more information, see
[Enable node health prediction in a GKE cluster](https://docs.cloud.google.com/ai-hypercomputer/docs/workloads/enable-node-health-prediction).

---
## 2025-10-21

### Feature

**Generally available**: You can use future reservations in
AI Hypercomputer to request to reserve capacity starting on a specific
date up to one year in the future. For more information, see
[Reserve capacity](https://docs.cloud.google.com/ai-hypercomputer/docs/reserve-capacity).

---
## 2025-09-10

### Feature

**Generally available**: The [accelerator-optimized A4X machine type](https://cloud.google.com/ai-hypercomputer/docs/gpu#a4x), the first GPU VM to run on Arm, is available on AI Hypercomputer. The A4X machine series has the NVIDIA GB200 Grace Blackwell Superchips attached and runs on the NVIDIA GB200 NVL72 platform. Use this machine type to run your large artificial intelligence (AI) models and machine learning (ML) workloads. The A4X machine type is currently available in the `us-central1-a` zone.

### Feature

**Generally available**: You can receive a notification when maintenance for an A4X reservation sub-block is scheduled, starts, or is completed. Additionally, you can now view and trigger maintenance for an A4X reservation sub-block. These features give you more control over maintenance for your A4X reservations, helping you minimize downtimes for your workloads. For more information, see [Manage host events across reservations](https://cloud.google.com/ai-hypercomputer/docs/manage/host-events-reservations).

### Feature

You can receive at least seven days of advance notice for unplanned hardware maintenance for a reservation. This feature helps you more proactively control disruptions to your workloads when unplanned maintenance is scheduled after a host error or faulty host report. For more information, see [Manage hardware emergency maintenance notifications](https://cloud.google.com/ai-hypercomputer/docs/manage/host-events-reservations#emergency-notifications).

### Feature

**Generally available**: You can use the following Cloud Monitoring metrics to monitor your A4X VMs, and help you identify and troubleshoot issues with your GPUs:

* NVLink runtime error
* Uncorrectable DRAM ECC errors
* Uncorrectable DRAM row remapping count
* Uncorrectable DRAM row remapping failed
* Uncorrectable PCIe errors
* Uncorrectable cache ECC errors

For more information, see [Monitor VMs and Slurm clusters](https://cloud.google.com/ai-hypercomputer/docs/monitor).

### Feature

**Generally available**: You can view and manage the topology of your A4X reservations, including sub-blocks. This feature helps you better understand the topology of the VMs in your workload to further minimize network latency, as well as understand the health of your reservation blocks or sub-blocks. For more information, see
[View reserved capacity](https://cloud.google.com/ai-hypercomputer/docs/view-reserved-capacity).

### Feature

**Generally available**: When you reserve capacity for creating VMs, you can specify the reservation operational mode for your reserved capacity. A reservation operational mode defines how your VMs behave after a host error or faulty host report, and it determines your level of visibility and control over the reservation's infrastructure. For more information, see [Reservation operational mode](https://cloud.google.com/ai-hypercomputer/docs/create/review-configurations#reservation-operational-mode).

### Feature

**Generally available**: When you reserve capacity for creating VMs, you can specify a maintenance scheduling type for your reservations. This feature helps you minimize downtimes by letting you specify whether you want to group VMs and have synchronized maintenance scheduling (*grouped*), or loosely couple VMs have independent maintenance scheduling (*independent*). For more information, see [Maintenance scheduling types](https://cloud.google.com/ai-hypercomputer/docs/create/review-configurations#maintenance-scheduling-types).

---
## 2025-07-18

### Feature

**Generally available**: You can troubleshoot workloads with slow performance by using straggler detection metrics and logs.

*Stragglers* are single-point, non-crashing failures that eventually
slow down your entire workload. Large-scale ML workloads are very susceptible to stragglers, and VMs with stragglers are often very difficult to notice and pinpoint without straggler detection.

For more information, see [Monitor VMs and Slurm clusters](https://cloud.google.com/ai-hypercomputer/docs/monitor) and [Troubleshoot slow performance](https://cloud.google.com/ai-hypercomputer/docs/troubleshooting/troubleshoot-slow-performance).

---
## 2025-07-10

### Feature

**Generally available**: You can now manage the [Collective Communication Analyzer (CoMMA)](https://cloud.google.com/ai-hypercomputer/docs/nccl/comma), a library that uses the NVIDIA Collective Communication Library (NCCL) profiler plugin to collect detailed NCCL telemetry for GPU machine types. The collected performance metrics and operational events are used for analyzing and optimizing large-scale AI and ML training workloads.

CoMMA is automatically installed and enabled on A4X, A4 High, and A3 Ultra machine types when using specific images. You can manage this data collection by disabling the plugin, adjusting its data granularity levels, or manually installing it on other GPU machine types. For more information, see [Enable, disable, and configure CoMMA](https://cloud.google.com/ai-hypercomputer/docs/nccl/configure-comma).

---
## 2025-07-07

### Feature

**Preview**: You can use future reservations in calendar mode to obtain resources for up to 90 days. By creating a request in calendar mode, you can reserve up to 80 GPU VMs for a future date and time. Then, you can use that capacity to run the following workloads:

* Model pre-training
* Model fine-tuning
* Simulations
* Inference

For more information, see [Choose a consumption option](https://cloud.google.com/ai-hypercomputer/docs/consumption-models).

---
## 2025-06-11

### Feature

**Generally available**: You can apply a workload policy in a managed instance group (MIG) to specify the type of the workload to run on the MIG. Workload policies help improve the workload performance by optimizing the underlying infrastructure. The supported type, `high-throughput`, is ideal for workloads that require high networking performance. For more information, see [Workload policy for MIGs](https://cloud.google.com/ai-hypercomputer/docs/placement-policy-and-workload-policy#workload-policy).

---
