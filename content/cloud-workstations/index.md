# Cloud Workstations

## 2026-12-09

### Feature

Cloud Workstations supports the **Disable Creation of Public Workstation
Clusters** (`constraints/workstations.managed.disablePublicClusters`) managed
organization policy constraint in
[general availability](https://cloud.google.com/products#product-launch-stages).
When enforced, this constraint prevents the creation of workstation clusters
that use a public gateway. For more information, see
[Configure VPC Service Controls and private clusters](https://docs.cloud.google.com/workstations/docs/configure-vpc-service-controls-private-clusters#create_a_private_cluster)
and
[Organization policy constraints](https://docs.cloud.google.com/organization-policy/reference/org-policy-constraints).

---
## 2026-12-08

### Feature

Automatic failover for
[boost configurations](https://docs.cloud.google.com/workstations/docs/boost-workstation#automatic-failover)
is generally available
([GA](https://cloud.google.com/products#product-launch-stages)) in Cloud
Workstations. When you enable automatic failover, Cloud Workstations
automatically provisions a workstation VM using an eligible boost configuration
if Compute Engine lacks capacity for the default machine type during startup.

---
## 2026-10-27

### Feature

Cloud Workstations supports [configuring direct access ports](https://docs.cloud.google.com/workstations/docs/access-http-servers-running-on-workstations#configure-direct-access-ports)
on workstation clusters in
[Preview](https://cloud.google.com/products#product-launch-stages). Direct
access ports let you connect directly to a workstation port using the standard
`https://WORKSTATION_NAME.CLUSTER_ID.cloudworkstations.dev:PORT`
URL format instead of encoding the port as a prefix in the URL.

To set direct access ports, use the `--direct-access-ports` flag with the
[`gcloud beta workstations clusters create`](https://docs.cloud.google.com/sdk/gcloud/reference/beta/workstations/clusters/create)
and
[`gcloud beta workstations clusters update`](https://docs.cloud.google.com/sdk/gcloud/reference/beta/workstations/clusters/update)
commands—for example, `--direct-access-ports=80,8080`.

---
## 2026-10-20

### Feature

Cloud Workstations supports automatic failover for
[boost configurations](https://docs.cloud.google.com/workstations/docs/boost-workstation#automatic-failover)
in [Preview](https://cloud.google.com/products#product-launch-stages). When you
enable automatic failover, Cloud Workstations automatically provisions a
workstation VM using the boost configuration if Compute Engine lacks capacity
for the default machine type during startup.

---
## 2026-10-05

### Feature

Cloud Workstations supports
[Assured Workloads](https://docs.cloud.google.com/assured-workloads/docs/overview) control packages to help
you meet regulatory, data residency, and data sovereignty requirements.

Specifically, the Cloud Workstations API (`v1`, `v1beta`, and `v1alpha`)
supports the following
[Assured Workloads control packages](https://docs.cloud.google.com/assured-workloads/docs/control-packages):

* [Data Boundary for FedRAMP High](https://docs.cloud.google.com/assured-workloads/docs/control-packages#fedramp-high)
* [Data Boundary for FedRAMP Moderate](https://docs.cloud.google.com/assured-workloads/docs/control-packages#fedramp-moderate)
* [Data Boundary for Impact Level 2 (IL2)](https://docs.cloud.google.com/assured-workloads/docs/control-packages/il2)
* [Data Boundary for Impact Level 4 (IL4)](https://docs.cloud.google.com/assured-workloads/docs/control-packages/il4)
* [Data Boundary for Impact Level 5 (IL5)](https://docs.cloud.google.com/assured-workloads/docs/control-packages/il5)
* [US Data Boundary and Support](https://docs.cloud.google.com/assured-workloads/docs/control-packages/us-data-boundary-support)
  (AW Regional Controls - Premium)
* [EU Data Boundary with Access Justifications](https://docs.cloud.google.com/assured-workloads/docs/control-packages/eu-data-boundary-access-justifications)

For more information about compliance-supported regions for each control package
and API fields that aren't intended for sensitive data, see
[Regulatory support in Cloud Workstations](https://docs.cloud.google.com/workstations/docs/workstations-regulatory-compliance).

---
## 2026-09-24

### Feature

Cloud Workstations is a covered [product](https://cloud.google.com/security/compliance/hipaa#covered-products)
under [Google Cloud HIPAA BAA](https://cloud.google.com/terms/hipaa-baa).

---
## 2026-09-23

### Feature

[Regional endpoints](https://docs.cloud.google.com/vpc/docs/regional-service-endpoints#cloud-workstations)
(`workstations.REGION.rep.googleapis.com`) are generally
available (GA) for Cloud Workstations. Regional endpoints help you meet data
residency requirements by routing and terminating HTTPS connections to the Cloud
Workstations API within a specific region, keeping data in transit within your
chosen regional boundary.

Regional endpoints for Cloud Workstations are available in the
following [regions](https://docs.cloud.google.com/workstations/docs/locations):

* `asia-south1` (Mumbai, India, APAC)
* `europe-west6` (Zurich, Switzerland, Europe)
* `us-central1` (Council Bluffs, Iowa, North America)
* `us-east1` (Moncks Corner, South Carolina, North America)
* `us-east4` (Ashburn, Virginia, North America)
* `us-east5` (Columbus, Ohio, North America)
* `us-west1` (The Dalles, Oregon, North America)
* `us-west4` (Las Vegas, Nevada, North America)

You can also use the Google Cloud CLI `gcloud workstations` command group to
configure regional endpoints. For more information, see
[Regional service endpoints](https://docs.cloud.google.com/vpc/docs/regional-service-endpoints#cloud-workstations)
and the
[Cloud Workstations REST API reference](https://docs.cloud.google.com/workstations/docs/reference/rest).

---
## 2026-09-14

### Feature

Cloud Workstations supports customizing
[provisioned IOPS and throughput](https://docs.cloud.google.com/workstations/docs/reference/rest/v1beta/projects.locations.workstationClusters.workstationConfigs#gcehyperdiskbalancedhighavailability)
for Hyperdisk Balanced High Availability disks. This customization feature
is in Preview.

---
## 2026-08-26

### Feature

Cloud Workstations supports an
[agent-optimized development](https://docs.cloud.google.com/workstations/docs/agent-optimized-development)
experience.

---
## 2026-08-12

### Feature

Cloud Workstations supports
[Compute Engine suspend and resume](https://docs.cloud.google.com/compute/docs/instances/suspend-resume-instance)
in Preview. You can configure workstation VMs to suspend when they reach
their idle timeouts, referred to as auto-sleep in the Google Cloud Console,
rather than shutting down and deleting the VM, by using the
[IdleAction](https://docs.cloud.google.com/workstations/docs/reference/rest/v1beta/projects.locations.workstationClusters.workstationConfigs#idleaction)
workstation configuration setting.

---
## 2026-08-03

### Change

Updated the following
[JetBrains preconfigured base images](https://docs.cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images)
to version 2026.x:

* [CLion 2026.1](https://youtrack.jetbrains.com/articles/CPP-A-230654453/CLion-2026.1)
* [GoLand 2026.2](https://youtrack.jetbrains.com/articles/GO-A-231736055/GoLand-2026.2)
* [IntelliJ Ultimate 2026.1](https://youtrack.jetbrains.com/articles/IDEA-A-2100662608/IntelliJ-IDEA-2026.1-Latest-Builds)
* [PhpStorm 2026.2](https://youtrack.jetbrains.com/articles/WI-A-231736318/PhpStorm-2026.2)
* [WebStorm 2026.1](https://youtrack.jetbrains.com/articles/WEB-A-233538705/WebStorm-2026.1)
* [RubyMine 2026.1](https://youtrack.jetbrains.com/articles/RUBY-A-220365320/RubyMine-2026.1)
* [PyCharm 2026.1](https://youtrack.jetbrains.com/articles/PY-A-233538506/PyCharm-2026.1)
* [Rider 2026.1](https://youtrack.jetbrains.com/issues?q=project:%20Rider%20%7B2026.1%7D)

---
## 2026-07-08

### Announcement

The base VM for your workstation includes the Content-Addressable Storage File
System (CASFS) kernel module, which lets you run the Android Build File System
(ABFS). For more information about the introduction of this module, see the
[Container-Optimized OS Milestone 129 LTS release notes](https://docs.cloud.google.com/container-optimized-os/docs/release-notes/m129#February_20_2026).

### Feature

The [Data Agent Toolkit Extension](https://docs.cloud.google.com/data-cloud-extension) is installed by default in Code OSS for Cloud Workstations.

---
## 2026-06-08

### Feature

The workstation configuration creation page in the Google Cloud console has been optimized to make configuration creation faster and easier. Common machine settings are grouped into selectable machine presets, frequently used settings are consolidated on the **Configuration essentials** landing page, and a pending cluster with default settings is automatically provisioned when no cluster exists in your selected region.

---
## 2026-05-29

### Announcement

The [preconfigured base images](https://docs.cloud.google.com/workstations/docs/preconfigured-base-images)
include [Antigravity CLI](https://antigravity.google/product/antigravity-cli).

### Feature

Cloud Workstations supports configuring custom startup scripts from the Google Cloud Console.
When you create or edit a workstation configuration, you can specify the Cloud Storage path to your startup script under the advanced environment customization options. For more information, see [Run custom startup scripts](https://docs.cloud.google.com/workstations/docs/startup-scripts).

### Announcement

The base VM was upgraded to use [Container-Optimized OS](https://docs.cloud.google.com/container-optimized-os/docs/concepts/features-and-benefits)
[129 LTS](https://docs.cloud.google.com/container-optimized-os/docs/release-notes/m129).

### Feature

The [JetBrains RubyMine preconfigured base image](https://docs.cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images)
uses a custom gem directory (`/usr/local/share/gems/ruby/3.1.0`).

---
## 2026-05-18

### Feature

Cloud Workstations supports resizing workstations' persistent directories.
For more information, see [Resize workstation persistent directories](https://docs.cloud.google.com/workstations/docs/resize-workstation-persistent-directories).

---
## 2026-05-10

### Announcement

The base VM was upgraded to use [Container-Optimized OS](https://docs.cloud.google.com/container-optimized-os/docs/concepts/features-and-benefits)
[125 LTS](https://docs.cloud.google.com/container-optimized-os/docs/release-notes/m125).

---
## 2026-05-08

### Feature

You can configure a workstation authorization URL for workstation clusters.

When you specify an authorization URL, unauthorized HTTP or HTTPS requests received
by workstation VMs in the cluster are redirected to this endpoint. The endpoint
is then responsible for retrieving an access token and redirecting back to the
original hostname with the token.

---
## 2026-05-04

### Feature

The [JetBrains Rider preconfigured base image](https://docs.cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images)
includes .NET 10.0 and drops .NET 6.0.

### Feature

The [JetBrains RubyMine preconfigured base image](https://docs.cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images)
installs Ruby using `ruby-build` instead of RVM (Ruby Version Manager).

---
## 2026-04-27

### Feature

Cloud Workstations UI supports additional machine series and types, including
**A2**, **A3**, **C3**, **C4**, **G4**, **M3**, **N4**, and **Z3**.
You can also select **Confidential C3 standard** machine types. For more
information, see [Available machine types](https://docs.cloud.google.com/workstations/docs/available-machine-types).

The [preconfigured base images](https://docs.cloud.google.com/workstations/docs/preconfigured-base-images)
include a notification when the `running_timeout` for the workstation is
close to being reached.

---
## 2026-04-13

### Feature

The [preconfigured base images](https://docs.cloud.google.com/workstations/docs/preconfigured-base-images)
include a `/google/scripts/keep_alive.sh` script to prevent idle
timeouts when running long-running background tasks.

---
## 2026-04-06

### Feature

You can automatically redirect and restart stopped workstations by configuring
the `workstation_launch_url` Workstation cluster field. To set a custom URL or
use the built-in Google Cloud Console launcher,
[update your cluster](https://docs.cloud.google.com/workstations/docs/create-cluster#workstation-cluster).

---
## 2026-03-06

### Announcement

The [Cloud Workstations base editor](https://docs.cloud.google.com/workstations/docs/preconfigured-ides#cloud-workstations-base-editor)
(Code OSS for Cloud Workstations) has been upgraded to `1.108.2`. The last image that offers the
previous version is tagged `code-oss-1.104.3`.

---
## 2026-02-19

### Feature

You can configure [Hyperdisk Balanced High Availability](https://docs.cloud.google.com/compute/docs/disks/hyperdisks)
for persistent directories directly in the Google Cloud console.
This option is available in the **Disk type** menu when you create or
update workstation configurations for supported machine series.

Additionally, [C3 machine types](https://docs.cloud.google.com/workstations/docs/available-machine-types)
are available for selection in the Google Cloud console. For the
C3 machine series, which only supports Hyperdisk, the console automatically
selects Hyperdisk as the disk type.

---
## 2026-02-18

### Feature

Clicking **Launch** for a workstation in the Google Cloud console opens a page
that automatically starts the workstation and connects to it. You can bookmark
this page to restart and access your workstation. To start a workstation
without connecting, select **Start** in the **Launch** drop-down menu.

---
## 2026-02-06

### Feature

You can provide [custom metadata](https://docs.cloud.google.com/compute/docs/metadata/overview) for a
workstation's host VM.

Use the `--instance-metadata` flag with the
[`gcloud workstations configs create`](https://docs.cloud.google.com/sdk/gcloud/reference/workstations/configs/create)
and [`gcloud workstations configs update`](https://docs.cloud.google.com/sdk/gcloud/reference/workstations/configs/update)
commands. Format the metadata as a comma-separated list of key-value pairs—for
example, `--instance-metadata=key1=value1,key2=value2`.

Note that updating metadata replaces all existing custom metadata for the
workstation instance.

### Feature

Cloud Workstations supports specifying a custom startup script to be executed on
the workstation's host VM during boot.

Provide the custom startup script as a Google Cloud Storage URL, such as
`gs://BUCKET/FILE`, using the `--startup-script-uri` flag with the
[`gcloud workstations configs create`](https://docs.cloud.google.com/sdk/gcloud/reference/workstations/configs/create) and [`gcloud workstations configs update`](https://docs.cloud.google.com/sdk/gcloud/reference/workstations/configs/update)
commands.

---
## 2026-01-31

### Feature

Cloud Workstations supports [Hyperdisk Balanced High Availability](https://docs.cloud.google.com/compute/docs/disks/hyperdisks) (`hyperdisk-balanced-ha`) for persistent directories on configurations using A3, C3, C4, G4, M3, N4, N4D, and Z3 machine series. You can specify the disk type using the `--disk-type` flag with the [`gcloud workstations configs create`](https://docs.cloud.google.com/sdk/gcloud/reference/workstations/configs/create) and [`gcloud workstations configs update`](https://docs.cloud.google.com/sdk/gcloud/reference/workstations/configs/update) commands.

Cloud Workstations supports A3 machine types with Hyperdisk only. For more details, see [Available machine types](https://docs.cloud.google.com/workstations/docs/available-machine-types) and [Available GPUs](https://docs.cloud.google.com/workstations/docs/available-gpus).

---
## 2025-12-05

### Change

Cloud Workstations predefined images include
[Node.js](https://nodejs.org/) 24 (LTS). The previous version, 20.19.6, is no
longer pre-installed. To continue using a previous version, you can
[customize your container images](https://docs.cloud.google.com/workstations/docs/customize-container-images)
to include it or add a version manager like [NVM](https://www.nvmnode.com/).

### Change

Cloud Workstations predefined images include
[Eclipse Temurin](https://adoptium.net/temurin) JDK 21 and 25. JDK 11 is no longer
pre-installed. To continue using JDK 11,
[customize your container images](https://docs.cloud.google.com/workstations/docs/customize-container-images).

---
## 2025-07-07

### Feature

Cloud Workstations is available in the `europe-central2` region (Warsaw). For more information, see [Locations](https://cloud.google.com/workstations/docs/locations).

---
## 2025-06-09

### Feature

The JetBrains [readiness server](https://cloud.google.com/workstations/docs/develop-code-using-local-jetbrains-ides#add_a_server_readiness_check) lets you configure the port it listens on and the timeout when you specify the `JETBRAINS_READY_SERVER_PORT` and `JETBRAINS_READY_SERVER_TIMEOUT` environment variables in your workstation environment. For more information about setting environment variables, see [Customizing your environment](https://cloud.google.com/workstations/docs/create-configuration#customize_environment).

---
## 2025-06-03

### Changed

The [JetBrains CLion preconfigured base image](https://cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images) uses [CLion 2025.1.1](https://youtrack.jetbrains.com/articles/CPP-A-230654398/CLion-2025.1.1-251.25410.104-build-Release-Notes)

### Changed

The [JetBrains GoLand preconfigured base image](https://cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images) uses [GoLand 2025.1.1](https://youtrack.jetbrains.com/articles/GO-A-231735963/GoLand-2025.1.1-251.25410.140-build-Release-Notes)

### Changed

The [JetBrains IntelliJ Ultimate preconfigured base image](https://cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images) uses [IntelliJ-IDEA 2025.1.1](https://youtrack.jetbrains.com/articles/IDEA-A-2100662430/IntelliJ-IDEA-2025.1.1.1-251.25410.129-build-Release-Notes)

### Changed

The [JetBrains PhpStorm preconfigured base image](https://cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images) uses [PhpStorm 2025.1.1](https://youtrack.jetbrains.com/articles/WI-A-231736231/PhpStorm-2025.1.1-251.25410.148-build-Release-Notes)

### Changed

The [JetBrains WebStorm preconfigured base image](https://cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images) uses [WebStorm 2025.1.1](https://youtrack.jetbrains.com/articles/WEB-A-233538594/WebStorm-2025.1.1-251.25410.117-build-Release-Notes)

### Changed

The [JetBrains RubyMine preconfigured base image](https://cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images) uses [RubyMine 2025.1.1](https://youtrack.jetbrains.com/articles/RUBY-A-220365264/RubyMine-2025.1.1-251.25410.120-build-Release-Notes)

### Changed

The [JetBrains PyCharm preconfigured base image](https://cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images) uses [PyCharm 2025.1.1.1](https://youtrack.jetbrains.com/articles/PY-A-233538403/PyCharm-2025.1.1.1-251.25410.159-build-Release-Notes)

### Changed

The [JetBrains Rider preconfigured base image](https://cloud.google.com/workstations/docs/preconfigured-base-images#list_of_preconfigured_base_images) uses [Rider 2025.1.2](https://youtrack.jetbrains.com/issues?q=project:%20Rider%20%7Bavailable%20in%7D:%20%7B2025.1.2%20(251.25410.119)%7D)

---
