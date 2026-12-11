# Dataflow

## 2026-12-08

### Feature

Dataflow Auto VM Selection now lets you restrict worker VMs to specific
Compute Engine machine families and set their priority order. To choose
the machine families, set the `auto_vm_selection_machine_families`
[service option](https://docs.cloud.google.com/dataflow/docs/reference/service-options).

For more information, see
[Specify machine families](https://docs.cloud.google.com/dataflow/docs/guides/auto-vm-selection#machine-families).

---
## 2026-11-20

### Security

As of November 20, 2026, Dataflow has released a service-side security update
and patched OpenJDK in Apache Beam 2.78.0 worker images for jobs that don't use
the Portable Runner to address
[CVE-2026-114938](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114938).
For affected configurations, pipeline mitigation options, and required actions
for existing streaming jobs and custom containers, see the
[GCP-2026-082 security bulletin](https://docs.cloud.google.com/dataflow/docs/security-bulletins#gcp-2026-082).

---
## 2026-11-19

### Feature

Dataflow Auto VM Selection now supports cross-generation worker pools
for batch jobs ([Preview](https://cloud.google.com/products#product-launch-stages)).

When you enable the `enable_cross_gen_auto_vm`
[service option](https://docs.cloud.google.com/dataflow/docs/reference/service-options), your job prefers
4th-generation worker VMs. If 4th-generation VMs are unavailable at any point
during the job, Dataflow will fall back to 2nd-generation VMs within
the same worker pool.

For more information, see
[Cross-generation Auto VM Selection](https://docs.cloud.google.com/dataflow/docs/guides/auto-vm-selection#cross-generation).

---
## 2026-11-18

### Feature

Dataflow now has a
[remote MCP server](https://docs.cloud.google.com/dataflow/docs/guides/use-dataflow-mcp) (Preview) that is
also integrated into [Data Agent Kit](https://docs.cloud.google.com/data-agent-kit/index).

The remote MCP server has the following tools:

* `get_job`: Returns the metadata of a single Dataflow job.
* `list_jobs`: Returns summary metadata of all Dataflow jobs in the region.
* `list_job_steps`: Returns the steps that make up the graph of a Dataflow job.

For example prompts, see
[example use cases](https://docs.cloud.google.com/dataflow/docs/guides/use-dataflow-mcp#example-use-cases).

---
## 2026-11-17

### Feature

Dataflow supports Apache Beam SDK version 2.78.0 for Java, Python,
and Go ([SDK version support status](https://docs.cloud.google.com/dataflow/docs/support/sdk-version-support-status)).
This version offers new features such as:

* BigQuery API quota and billing project attribution across the Java,
  Python, and Go SDKs
* Managed I/O support for Apache Iceberg `AddFiles` in Java and Python,
  and dynamic multi-table file registration in Java
* Write ramp-up throttling opt-out for Java `FirestoreIO`
* `SplunkIO` write support in Beam YAML, and full source metadata support
  for `DebeziumIO`
* Secret Manager resolution for AWS credentials in Python pipelines

For more information, see the
[Apache Beam SDK release notes](https://github.com/apache/beam/releases/tag/v2.78.0).

### Feature

Eager watermark advancement is generally available (GA) for
[Streaming Engine](https://docs.cloud.google.com/dataflow/docs/streaming-engine) jobs. When you enable eager
watermark advancement, records that arrive behind the current watermark no
longer stall the watermark, so windowed results and event-time timers run on
schedule. Delayed records are still processed concurrently with on-time data.
If your pipeline uses windowed aggregations or stateful processing, configure
allowed lateness to cover expected delays before you enable this feature. For
more information, see
[Eager watermark advancement](https://docs.cloud.google.com/dataflow/docs/guides/eager-watermark-advancement).

---
## 2026-10-29

### Feature

Dataflow has added the following features to tune horizontal
autoscaling for Streaming Engine jobs:

* Latency tiers: You can configure the backlog threshold by choosing a latency
  tier (`low_latency`, `medium_latency`, or `high_latency`), allowing you to
  configure the autoscaler's sensitivity to backlog duration and balance latency
  requirements with resource costs. For more information, see
  [Set the latency tier](https://docs.cloud.google.com/dataflow/docs/guides/tune-horizontal-autoscaling#latency-tier).
* Autoscaling schedules: You can configure recurring autoscaling schedules
  to automatically apply parameter overrides—such as minimum and maximum
  workers, worker utilization hints, or latency tiers—during specific time
  windows. For more information, see
  [Schedule autoscaling changes](https://docs.cloud.google.com/dataflow/docs/guides/tune-horizontal-autoscaling#scheduled-autoscaling).

You can configure these features when you create a job or update them while the
job is running.

---
## 2026-10-21

### Feature

Dataflow now supports streaming high availability for
[Streaming Engine](https://docs.cloud.google.com/dataflow/docs/streaming-engine) jobs
([Preview](https://cloud.google.com/products#product-launch-stages)). When you
enable the `requires_high_availability` service option, Dataflow
replicates backend state across multiple zones in a region to protect your job
from single-zone failures. For more information, see
[Streaming high availability](https://docs.cloud.google.com/dataflow/docs/guides/streaming-high-availability).

---
## 2026-10-15

### Feature

Dataflow Auto VM Selection now supports 4th generation Compute Engine
machine series. When Auto VM Selection is enabled, the service prioritizes
these newer generation VMs for improved performance. If 4th generation VMs
are unavailable at startup, the service automatically falls back to widely
available 2nd generation machine families to ensure that your jobs can
start without unnecessary delays.

For more information, see [Auto VM Selection](https://docs.cloud.google.com/dataflow/docs/guides/auto-vm-selection).

---
## 2026-07-31

### Feature

You can now pause a Dataflow batch job using the `pause_on_failure`
service option. This feature lets you preserve the state of your batch pipeline
job, address external issues, and resume processing without losing completed
work. You can use this option to automatically pause a job on failure, or use
this feature to manually pause a job when you chose to. For more information,
see [Pause a Dataflow job](https://docs.cloud.google.com/dataflow/docs/guides/pause-job).

---
## 2026-06-22

### Feature

You can now use [Hyperdisk Balanced](https://docs.cloud.google.com/compute/docs/disks/hd-types/hyperdisk-balanced)
disks for Dataflow worker VMs. With Hyperdisk Balanced disks, you can provision
IOPS and throughput independently of disk size by using the `diskProvisionedIOPS`
and `diskProvisionedThroughput` pipeline options (Java SDK) or
`disk_provisioned_iops` and `disk_provisioned_throughput_mibps` pipeline options
(Python and Go SDKs). For more information, see
[Disk type](https://docs.cloud.google.com/dataflow/docs/guides/configure-worker-vm#disk-type) and
[Provision IOPS and throughput](https://docs.cloud.google.com/dataflow/docs/guides/configure-worker-vm#provisioned-performance).

---
## 2026-06-16

### Feature

Dataflow now supports NVIDIA RTX Pro 6000 GPUs. You can use this
GPU model to run your Apache Beam pipelines on Dataflow. RTX
Pro 6000 GPUs are recommended for large, medium, and small model inference
workloads. To configure your workers with this GPU model, set the accelerator
type to `nvidia-rtx-pro-6000`. For more information, see [Dataflow
support for GPUs](https://docs.cloud.google.com/dataflow/docs/gpu/gpu-support).

---
## 2026-06-15

### Feature

Dataflow has updated and expanded its pipeline update features for
streaming jobs:

* **Automated stop-and-replace updates**: You can perform automated,
  declarative stop-and-replace updates to streaming jobs.
* **Parallel updates with the same job name**: When you perform automated
  parallel updates, you can use the same job name for the new replacement job.
* **Auto-cancel draining jobs**: When performing parallel or stop-and-replace
  updates, you can configure Dataflow to automatically cancel
  the old job if it does not finish draining after a timeout you specify.
* **Update strategy configuration**: You can explicitly choose between a
  parallel update (`update_strategy_parallel_job_update`) and a standard
  in-place update (`update_strategy_in_place_update`) while keeping all other
  configuration the same.
* **Template upsert functionality**: When launching pipelines from classic
  templates, flex templates, Terraform, or Config Connector, you can use the
  `create_or_update_job` experiment to enable automatic create-or-update
  (upsert) behavior. If an active job with the specified name already exists,
  it is updated. Otherwise, a new job is created.

For more information, see [Automated stop and
replace](https://docs.cloud.google.com/dataflow/docs/guides/upgrade-guide#automated-stop-replace), [Automated
parallel pipeline
updates](https://docs.cloud.google.com/dataflow/docs/guides/upgrade-guide#automated-parallel-updates), and
[Automatic create or update (upsert) for
templates](https://docs.cloud.google.com/dataflow/docs/guides/upgrade-guide#templates-create-or-update).

---
## 2026-04-22

### Feature

Dataflow job builder now supports external Iceberg REST Catalogs as a
source. You can now ingest data from external Apache Iceberg REST catalogs (IRC)
directly into Lakehouse for Apache Iceberg tables using Dataflow's job
builder UI without writing code. For more information, see [Import data from
external Iceberg catalogs to Lakehouse using
Dataflow](https://docs.cloud.google.com/dataflow/docs/guides/iceberg-df-lakehouse-integration).

---
## 2026-04-07

### Feature

When you use `min_ram` or `cpu_count` resource hints for pipeline steps that
don't require accelerators, Auto VM Selection (Instance Flexibility) is enabled
automatically. With Auto VM Selection, workers are provisioned from a curated
list of machine types that meet your RAM and CPU requirements. For more
information, see [Auto VM Selection for worker machine
types](https://docs.cloud.google.com/dataflow/docs/guides/right-fitting#auto_vm_selection).

---
## 2026-02-27

### Feature

Dataflow support for the [C4A machine
series](https://docs.cloud.google.com/compute/docs/general-purpose-machines#c4a_series) of Arm processors is
now generally available. Arm-based VMs are optimized for power efficiency and
can provide improved price-performance for many workloads. For more information,
see [Use Arm VMs on Dataflow](https://docs.cloud.google.com/dataflow/docs/guides/use-arm-vms).

---
## 2026-02-02

### Feature

Dataflow Managed I/O now supports rolling upgrades for streaming jobs. With this
feature, Dataflow upgrades your Managed I/O connectors in running pipelines as
new connector versions become available. For more information, see
[Automatic upgrades](https://docs.cloud.google.com/dataflow/docs/guides/managed-io#upgrades).

---
## 2026-01-20

### Feature

Dataflow is available in the Bangkok (`asia-southeast3`) region. Learn more
about [Google Cloud locations](https://cloud.google.com/about/locations).

---
## 2026-01-13

### Feature

Dataflow now serves a notice for when the Dataflow
[Runner v2](https://docs.cloud.google.com/dataflow/docs/runner-v2) container image of a streaming pipeline
will be upgraded. To use a new image and avoid the scheduled maintenance, launch
a replacement job before the upgrade. For more information, see
[Runner v2 harness update](https://docs.cloud.google.com/dataflow/docs/guides/common-errors#runner_v2_harness_update).

---
## 2025-11-21

### Feature

Dataflow now supports speculative execution for batch pipelines. This feature mitigates the impact of slow-running tasks (*stragglers*) by launching a redundant execution of these tasks. The first task to finish is used, and the other is canceled, which can improve the overall completion time of your pipeline. This feature is generally available. For more information, see [Use speculative execution to avoid stragglers](https://docs.cloud.google.com/dataflow/docs/guides/large-pipeline-best-practices#backup-tasks).

---
## 2025-09-24

### Feature

For jobs that use GPUs, Dataflow now supports the flex-start provisioning model. This flex-start provisioning model can improve your ability to get access to constrained GPU resources for short-duration workloads. This feature is available in Preview and is for batch pipelines only. For more information, see [Configure a provisioning model](https://cloud.google.com/dataflow/docs/gpu/use-gpus#optional_configure_a_provisioning_model).

---
## 2025-09-08

### Feature

Dataflow now supports using [secure tags](https://cloud.google.com/firewall/docs/tags-firewalls-overview) to set firewall rules on worker VMs. For more information, see [Use secure tags with Dataflow](https://cloud.google.com/dataflow/docs/guides/routes-firewall#secure_tags).

---
## 2025-08-27

### Feature

Dataflow supports TPUs, Google's custom-designed AI accelerators that are optimized for large-scale AI/ML workloads. This feature lets you accelerate inference workloads on frameworks like PyTorch, JAX, and TensorFlow. This feature is [generally available](https://cloud.google.com/products#product-launch-stages) with an allowlist. For more information, see [Dataflow support for TPUs](https://cloud.google.com/dataflow/docs/tpu/tpu-support).

### Feature

Dataflow supports [*specifically targeted* reservations](https://cloud.google.com/compute/docs/instances/reservations-overview#consumption-type) for pipelines using accelerators (GPUs or TPUs). This functionality is generally available with an allowlist. For more information, see [Use Compute Engine reservations with Dataflow](https://cloud.google.com/dataflow/docs/guides/compute-engine-reservations.md#reservations-accelerators).

### Changed

Dataflow supports NVIDIA® H100 and NVIDIA® H100 Mega GPU types. For more information, see [Dataflow support for GPUs](https://cloud.google.com/dataflow/docs/gpu/gpu-support).

---
## 2025-08-26

### Fixed

Dataflow [Runner v2](https://cloud.google.com/dataflow/docs/runner-v2) fixes an issue that could cause data discrepancies when using splittable DoFns, particularly when processing large datasets as side inputs. This fix ensures that all data is accurately processed and transmitted within the pipeline. This improvement is available in recent Dataflow service releases, and is automatically enabled when using Dataflow Runner v2.

**Note:** After this fix, pipelines that previously experienced data loss due to this issue might consume more resources (such as CPU, memory, and processing time) because more data is being processed. This increase in resource usage is expected and reflects the correct behavior of the pipeline.

---
## 2025-08-11

### Feature

Dataflow now automatically detects performance bottlenecks in streaming jobs. You can see the cause of the bottleneck in the **Step Info** panel to help with troubleshooting.

For more information, see [Troubleshoot bottlenecks](https://cloud.google.com/dataflow/docs/guides/troubleshoot-bottlenecks).

---
## 2025-06-26

### Feature

Dataflow now supports an automated parallel update workflow for streaming jobs. This feature helps minimize disruption by launching a new replacement job that runs in parallel with the existing job. After a duration of time you specify, the old job is automatically drained.

For more information, see [Run parallel pipelines](https://cloud.google.com/dataflow/docs/guides/upgrade-guide#run-parallel-pipelines).

---
## 2025-06-09

### Feature

Dataflow now supports right fitting for streaming jobs. *Right fitting* lets you specify resource requirements for an entire pipeline or for specific pipeline steps. Previously, right fitting was only supported for batch pipelines. For more information, see [Streaming right fitting](https://cloud.google.com/dataflow/docs/guides/right-fitting#streaming-right-fitting).

---
