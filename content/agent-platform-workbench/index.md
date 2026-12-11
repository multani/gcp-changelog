# Agent Platform Workbench

## 2026-12-03

### Deprecated

**Gemini CLI removed from Agent Platform Workbench images**

The legacy Gemini CLI and its JupyterLab launcher extension have been removed
from new Agent Platform Workbench VM and custom container images. Use the
Antigravity CLI instead on Debian 12 (`workbench-instances-2603`) or later
images. For more information, see [Use the Antigravity
CLI](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/antigravity-cli).

---
## 2026-12-02

### Change



### 20261130.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Deprecated

Removed the legacy Gemini CLI and its JupyterLab launcher extension.

### Security

Addressed reported security vulnerabilities in bundled packages. The slim images no longer install the mupdf-tools package (mutool).

### Change



### 20261201.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Updated the Antigravity CLI to version 1.5.14 (and Antigravity Hub on Debian 12 VMs).

### Feature

Updated the pre-installed Antigravity CLI to v1.5.21.

### Breaking

To address reported security vulnerabilities, the image no longer includes Emacs, the operating system's pip, wheel, and setuptools packages for Python, or Ray's Java and cross-language worker support. pip in the preinstalled environments is unchanged. virtualenv no longer creates environments for Python 3.9 unless --no-seed is passed.

### Deprecated

Removed the legacy Gemini CLI and its JupyterLab launcher extension.

### Security

Removed the HAProxy binary bundled by the ray-haproxy wheel from the base environment to clear HAProxy CVE findings. Ray Serve's default Python proxy is unaffected; the opt-in HAProxy proxy (RAY\_SERVE\_ENABLE\_HA\_PROXY=1) now needs a user-provided haproxy binary on PATH or via RAY\_SERVE\_HAPROXY\_BINARY\_PATH.

### Fixed

The system Python 3 is installed using the latest upstream pip release. The `pip` command on the default path is unchanged.

### Security

Addressed reported security vulnerabilities in bundled packages.

### Change

Updated the Agent Platform Workbench JupyterLab extension.

### Change

The Dataproc JupyterLab plugin is now turned off on instances whose workbench-jurisdiction metadata is set to a value other than global, regardless of the disable-mixer metadata value.

---
## 2026-12-01

### Change



### 20261201-2230-rc0 Release



### Change



### 20261201-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Change

Updated the Vertex AI Workbench JupyterLab extension.

### Deprecated

Removed the legacy Gemini CLI and its JupyterLab launcher extension.

### Security

Removed the HAProxy binary bundled by the ray-haproxy wheel from the base environment to clear HAProxy CVE findings. Ray Serve's default Python proxy is unaffected; the opt-in HAProxy proxy (RAY\_SERVE\_ENABLE\_HA\_PROXY=1) now needs a user-provided haproxy binary on PATH or via RAY\_SERVE\_HAPROXY\_BINARY\_PATH.

### Security

Addressed reported security vulnerabilities in bundled packages.

### Change

The Dataproc JupyterLab plugin is now turned off on instances whose workbench-jurisdiction metadata is set to a value other than global, regardless of the disable-mixer metadata value.

### Deprecated

Removed the legacy Gemini CLI and its JupyterLab launcher extension.

### Security

Addressed reported security vulnerabilities in bundled packages. The slim images no longer install the mupdf-tools package (mutool).

### Change



### M158 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Updated the Agent Platform Workbench JupyterLab extension.

### Change

The Dataproc JupyterLab plugin is now turned off on instances whose workbench-jurisdiction metadata is set to a value other than global, regardless of the disable-mixer metadata value.

### Fixed

Removed an unused uv.lock file from the
Gemini CLI Vertex AI extension.

### Deprecated

Removed the legacy Gemini CLI and its JupyterLab launcher extension.

---
## 2026-11-30

### Change



### 20261130-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

The Dataproc JupyterLab plugin is now turned off on instances whose workbench-jurisdiction metadata is set to a value other than global, regardless of the disable-mixer metadata value.

### Change

Updated the Antigravity CLI to version 1.5.14 (and Antigravity Hub on Debian 12 VMs).

### Fixed

Idle shutdown no longer stops an instance while an Antigravity Hub agent task runs, for up to 24 hours.

### Security

Removed the HAProxy binary bundled by the ray-haproxy wheel from the base environment to clear HAProxy CVE findings. Ray Serve's default Python proxy is unaffected; the opt-in HAProxy proxy (RAY\_SERVE\_ENABLE\_HA\_PROXY=1) now needs a user-provided haproxy binary on PATH or via RAY\_SERVE\_HAPROXY\_BINARY\_PATH.

### Deprecated

Removed OpenCode from Workbench instances. After an upgrade, instances remove the OpenCode launcher tiles at the next start. Your OpenCode data in your home directory is not deleted.

### Deprecated

Removed the legacy Gemini CLI and its JupyterLab launcher extension.

### Fixed

Removed an unused uv.lock file from the
Gemini CLI Vertex AI extension.

### Change

Updated the Agent Platform Workbench JupyterLab extension.

### Deprecated

**End of support for Python 3.10 (legacy) Agent Platform Workbench images**

Python 3.10 (legacy) Agent Platform Workbench images will reach end of support on
December 15, 2026. After this date, the following image families stop receiving
new versions, security updates (CVEs), and bug fixes:

* `workbench-instances` (Debian 11, Python 3.10) VM image
* `workbench-container` (Python 3.10) custom container base image
* `workbench-container-slim` (Python 3.10) custom container base image

Existing instances continue to run, and you can still create an instance from a
specific image name in these families, but this isn't recommended. To continue
receiving security and bug fixes, upgrade to an actively supported image family,
such as `workbench-instances-2603` (Debian 12, Python 3.12) for VM images or
`workbench-container-2606` (Python 3.12) for custom containers. For more
information, see [Image versioning and
lifecycle](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/image-versioning)
and [Manage image
versions](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/manage-image-versions).

### Feature

**Antigravity CLI in Agent Platform Workbench instances is generally available**

The Antigravity CLI is now generally available
([GA](https://cloud.google.com/products#product-launch-stages)) in Agent
Platform Workbench instances that use a Debian 12 (`workbench-instances-2603`)
or later image. New instances have it turned on by default. In a JupyterLab
terminal, you can use it to create, explain, edit, check, and run notebooks.
You can also create Jupyter kernels and run shell or Google Cloud commands.
To turn it off for an instance, set the `enable-antigravity` metadata key to
`false`. For more information, see [Use the Antigravity
CLI](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/antigravity-cli).

### Deprecated



### End of support: December 15, 2026

The `workbench-instances` (Debian 11, Python 3.10) image family
will reach end of support on December 15, 2026. After this date,
it will stop receiving new image versions, security updates
(CVEs), and bug fixes.

Existing instances will continue to run, and previously published
`workbench-instances` images will remain available. You can still
create instances from a specific image version in this family,
though doing so isn't recommended because those images won't
receive future security or bug fixes.

To continue receiving security updates and bug fixes, create new
instances using an actively supported image family—such as
`workbench-instances-2603` (Debian 12, Python 3.12). For more
information, see [Image versioning and
lifecycle](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/image-versioning).

### Deprecated



### End of support: December 15, 2026

The `workbench-container` (Python 3.10) custom container
base image family will reach end of support on December 15, 2026.
After this date, it will stop receiving new image versions,
security updates (CVEs), and bug fixes.

Existing instances will continue to run, and previously published
`workbench-container` image tags will remain available in
Artifact Registry. You can still build custom containers from
an existing image tag, though doing so isn't recommended because
those images won't receive future security or bug fixes.

To continue receiving security updates and bug fixes, update your
derivative container's `FROM` statement to an actively supported
base image family—such as `workbench-container-2606`
(Python 3.12)—and rebuild your custom container. For more
information, see [Image versioning and
lifecycle](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/image-versioning).

### Deprecated



### End of support: December 15, 2026

The `workbench-container-slim` (Python 3.10) custom container
base image family will reach end of support on December 15, 2026.
After this date, it will stop receiving new image versions,
security updates (CVEs), and bug fixes.

Existing instances will continue to run, and previously published
`workbench-container-slim` image tags will remain available in
Artifact Registry. You can still build custom containers from
an existing image tag, though doing so isn't recommended because
those images won't receive future security or bug fixes.

To continue receiving security updates and bug fixes, update your
derivative container's `FROM` statement to an actively supported
base image family—such as `workbench-container-slim-2606`
(Python 3.12)—and rebuild your custom container. For more
information, see [Image versioning and
lifecycle](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/image-versioning).

---
## 2026-11-16

### Change



### 20261115.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

JupyterLab extension settings are now prepared when the image is built, so Workbench instances that use an unmodified container image with JupyterLab 4 (the default) restart faster.

### Change



### 20261115.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

JupyterLab extension settings are now prepared when the image is built, so Workbench instances that use an unmodified container image with JupyterLab 4 (the default) restart faster.

### Feature

**Upgrade and roll back Secure Boot instances that use Container-Optimized OS custom containers**

You can now upgrade and roll back Agent Platform Workbench instances that have
Secure Boot enabled and use a custom container that runs on [Container-Optimized
OS](https://docs.cloud.google.com/container-optimized-os/docs/concepts/features-and-benefits) (COS). Agent
Platform Workbench replaces the VM during these operations. The instance keeps
its name, data disk, and reserved IP addresses, and gets a new Compute Engine
VM ID and new ephemeral IP addresses. If the replacement VM can't be created,
the instance enters the
[`ORPHANED`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/reference/rest/v2/projects.locations.instances#State)
state. To recover the instance, retry the upgrade or roll back. For
instructions, see [Upgrade the environment of an
instance](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/upgrade).

---
## 2026-11-15

### Change



### 20261115-2230-rc0 Release



### Change



### 20261115-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Change

JupyterLab extension settings are now prepared when the image is built, so Workbench instances that use an unmodified container image with JupyterLab 4 (the default) restart faster.

### Change

JupyterLab extension settings are now prepared when the image is built, so Workbench instances that use an unmodified container image with JupyterLab 4 (the default) restart faster.

### Change



### M157 Release



### Change

Installed latest packages from upstream dependencies.

### Deprecated

Removed the
deprecated open-source inverting proxy agent image
(gcr.io/inverting-proxy/agent). Instances always run the current Agent Platform
Workbench proxy agent, and the new-proxy-agent-enabled metadata key no longer
has any effect.

---
## 2026-11-14

### Change



### 20261114-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Deprecated

Removed the
deprecated open-source inverting proxy agent image
(gcr.io/inverting-proxy/agent). Instances always run the current Agent Platform
Workbench proxy agent, and the new-proxy-agent-enabled metadata key no longer
has any effect.

### Security

Updated the Java CA certificate store.

### Fixed

Instances that change from a pre-Turing GPU, such as NVIDIA V100, to a Turing or newer GPU, such as NVIDIA T4, now switch back to CUDA 13 and the CUDA 13 builds of PyTorch, torchvision, and CuPy at boot. This boot takes longer and needs internet access.

---
## 2026-11-10

### Feature

**Antigravity CLI in Agent Platform Workbench instances**

[Preview](https://cloud.google.com/products#product-launch-stages): The
Antigravity CLI is available in Agent Platform Workbench instances that use a
Debian 12 (`workbench-instances-2603`) or later image. The Antigravity CLI is
the terminal surface of Google Antigravity, an AI agent that works in a
terminal. New instances have it turned on by default. You can use the
Antigravity CLI to do tasks like the following:

* Create, explain, edit, check, and run notebooks.
* Create a Jupyter kernel with the packages that you need.
* Run shell commands and Google Cloud commands, such as `gcloud` and `bq`.
* Write the code for a notebook cell from a description, with the `%%agy` cell
  magic.

The Antigravity CLI asks for your approval before it edits a file or runs a
command. To turn it off for an instance, set the `enable-antigravity` metadata
key to `false`. To get started, see [Use the Antigravity
CLI](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/antigravity-cli).

---
## 2026-11-02

### Change



### 20261101.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Security

Upgraded the container host to the latest Container-Optimized OS LTS release, rebasing onto the newest operating system, Go, and containerd security fixes.

### Security

Updated the CA certificate configuration.

### Change



### 20261101.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Security

Upgraded the container host to the latest Container-Optimized OS LTS release, rebasing onto the newest operating system, Go, and containerd security fixes.

### Security

Updated the CA certificate configuration.

---
## 2026-11-01

### Change



### 20261101-2230-rc0 Release



### Change



### 20261101-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Security

Updated the CA certificate configuration.

### Security

Upgraded the container host to the latest Container-Optimized OS LTS release, rebasing onto the newest operating system, Go, and containerd security fixes.

### Security

Updated the CA certificate configuration.

### Security

Upgraded the container host to the latest Container-Optimized OS LTS release, rebasing onto the newest operating system, Go, and containerd security fixes.

### Change



### 20261101-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Security

Updated the CA certificate configuration.

### Fixed

Changes to the idle shutdown timeout now take effect on running instances without a restart. Previously, an instance could still be stopped after the old timeout until it was restarted.

### Fixed

Fixed an issue where temporary metadata server errors could delay idle shutdown or stop it from working until the instance was restarted.

### Change



### M155 Release



### Change

Installed latest packages from upstream dependencies.

### Security

Updated the CA certificate configuration.

### Fixed

Changes to the idle shutdown timeout now take effect on running instances without a restart. Previously, an instance could still be stopped after the old timeout until it was restarted.

### Fixed

Fixed an issue where temporary metadata server errors could delay idle shutdown or stop it from working until the instance was restarted.

---
## 2026-10-26

### Change



### 20261025.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Security

Updated certifi, pip, and conda ca-certificates to the latest versions.

### Change



### 20261025.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Security

Addressed multiple reported security vulnerabilities in bundled packages.

### Security

Updated certifi, pip, and conda ca-certificates to the latest versions.

### Feature

**Custom organization policies for Agent Platform Workbench instances**

You can now use custom organization policies to allow or deny the creation and
update of Agent Platform Workbench instances based on their configuration. Custom
constraints for the `notebooks.googleapis.com/Instance` resource are enforced
when you create or update an instance, and support dry-run mode. This feature is
now generally available
([GA](https://cloud.google.com/products#product-launch-stages)). For more
information, see [Create custom organization policy
constraints](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/custom-constraints).

---
## 2026-10-25

### Change



### 20261025-2230-rc0 Release



### Change



### 20261025-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Security

Updated certifi, pip, and conda ca-certificates to the latest versions.

### Fixed

Fixed dataset and table search in the BigQuery panel, which sometimes failed to return results. Root cause is due to Datacatalog API being sunsetted in favor of Dataplex API.

### Fixed

Fixed an issue where Jupyter Server terminal configuration could overwrite the Dataproc plugin server extension setting or fail to apply the terminal disable setting on container startup.

### Security

Addressed multiple reported security vulnerabilities in bundled packages.

### Security

Updated certifi, pip, and conda ca-certificates to the latest versions.

### Fixed

Fixed an issue where Jupyter Server terminal configuration could overwrite the Dataproc plugin server extension setting or fail to apply the terminal disable setting on container startup.

### Security

Addressed multiple reported security vulnerabilities in bundled packages.

### Change



### 20261025-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

---
## 2026-10-20

### Change



### M154 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed dataset and table search in the BigQuery panel, which sometimes failed to return results. Root cause is due to Datacatalog API being sunsetted in favor of Dataplex API.

---
## 2026-10-19

### Change



### 20261018.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed an issue where Jupyter Server terminal configuration could overwrite the Dataproc plugin server extension setting or fail to apply the terminal disable setting on container startup.

### Change



### 20261018.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed an issue where Jupyter Server terminal configuration could overwrite the Dataproc plugin server extension setting or fail to apply the terminal disable setting on container startup.

---
## 2026-10-13

### Change



### 20261013-2230-rc0 Release



### Change



### 20261013-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

---
## 2026-10-12

### Change



### 20261011.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed an issue where gcloud and gsutil failed to load with an AttributeError in OpenSSL.crypto due to a version mismatch between pyOpenSSL and cryptography.

### Change



### 20261011.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed an issue where gcloud and gsutil failed to load with an AttributeError in OpenSSL.crypto due to a version mismatch between pyOpenSSL and cryptography.

---
## 2026-10-11

### Change



### 20261011-2230-rc0 Release



### Change



### 20261011-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed an issue where gcloud and gsutil failed to load with an AttributeError in OpenSSL.crypto due to a version mismatch between pyOpenSSL and cryptography.

### Fixed

Fixed an issue where gcloud and gsutil failed to load with an AttributeError in OpenSSL.crypto due to a version mismatch between pyOpenSSL and cryptography.

### Change



### 20261011-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

---
## 2026-10-06

### Change



### M153 Release



### Change

Installed latest packages from upstream dependencies.

---
## 2026-10-05

### Change



### 20261004.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

The BigQuery JupyterLab plugin is now enabled independently of the Dataproc plugin: it is enabled by default and can be turned off with the new disable-bigquery instance metadata key, while disable-mixer now controls only the Dataproc plugin.

### Change



### 20261004.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

---
## 2026-10-04

### Change



### 20261004-2230-rc0 Release



### Change



### 20261004-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Change

The BigQuery JupyterLab plugin is now enabled independently of the Dataproc plugin: it is enabled by default and can be turned off with the new disable-bigquery instance metadata key, while disable-mixer now controls only the Dataproc plugin.

### Security

Bulk security patch remediating Critical and High-severity CVEs in the Agent Platform Workbench custom container images.

### Security

Bulk security patch remediating Critical and High-severity CVEs in the Agent Platform Workbench custom container images.

### Change



### 20261004-2157-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Preinstall CUDA drivers for Pre-Turing GPUs such as V100s.

### Change

The BigQuery JupyterLab plugin is now enabled independently of the Dataproc plugin: it is enabled by default and can be turned off with the new disable-bigquery instance metadata key, while disable-mixer now controls only the Dataproc plugin.

### Change



### M152 Release



### Change

Installed latest packages from upstream dependencies.

### Change

The BigQuery JupyterLab plugin is now enabled independently of the Dataproc plugin: it is enabled by default and can be turned off with the new disable-bigquery instance metadata key, while disable-mixer now controls only the Dataproc plugin.

---
## 2026-09-28

### Change



### 20260927.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Security

Bulk security patch remediating Critical and High-severity CVEs in the Workbench custom container images.

### Change



### 20260927.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Security

Bulk security patch remediating Critical and High-severity CVEs in the Workbench custom container images.

---
## 2026-09-27

### Change



### 20260927-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change



### M151 Release



### Change

Installed latest packages from upstream dependencies.

### Feature

JupyterLab now forwards client-side logs (console errors, uncaught exceptions, unhandled promise rejections, and failed network requests) to the instance backend, where they surface in Cloud Logging for easier debugging.

### Change



### 20260927-1408-rc0 Release



### Change



### 20260927-1408-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

---
## 2026-09-21

### Change



### 20260920.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Feature

JupyterLab now forwards client-side logs (console errors, uncaught exceptions, unhandled promise rejections, and failed network requests) to the instance backend, where they surface in Cloud Logging for easier debugging.

### Change



### 20260920.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Feature

JupyterLab now forwards client-side logs (console errors, uncaught exceptions, unhandled promise rejections, and failed network requests) to the instance backend, where they surface in Cloud Logging for easier debugging.

---
## 2026-09-18

### Change



### 20260918-2230-rc0 Release



### Change



### 20260918-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Feature

JupyterLab now forwards client-side logs (console errors, uncaught exceptions, unhandled promise rejections, and failed network requests) to the instance backend, where they surface in Cloud Logging for easier debugging.

### Feature

JupyterLab now forwards client-side logs (console errors, uncaught exceptions, unhandled promise rejections, and failed network requests) to the instance backend, where they surface in Cloud Logging for easier debugging.

### Change



### 20260918-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Feature

JupyterLab now forwards client-side logs (console errors, uncaught exceptions, unhandled promise rejections, and failed network requests) to the instance backend, where they surface in Cloud Logging for easier debugging.

---
## 2026-09-14

### Change



### M150 Release



### Change

Installed latest packages from upstream dependencies.

---
## 2026-09-13

### Change



### 20260911.00_p0 Release



### Change



### 20260913.00_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed the %%bigquery notebook cell magic, which returned an error instead of query results in JupyterLab 4.

### Fixed

Fixed the %%bigquery notebook cell magic, which returned an error instead of query results in JupyterLab 4.

### Change



### 20260913-2230-rc0 Release



### Change



### 20260913-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed an issue where the `notebook-disable-nbconvert` metadata flag was ignored in custom containers.

### Change

The obsolete
`google-cloud-sdk` transitional package is no longer installed. The Google Cloud
CLI itself is unchanged; it was already provided by the `google-cloud-cli`
package.

### Fixed

Fixed the %%bigquery notebook cell magic, which returned an error instead of query results in JupyterLab 4.

### Fixed

Fixed an issue where the `notebook-disable-nbconvert` metadata flag was ignored in custom containers.

### Fixed

Fixed the %%bigquery notebook cell magic, which returned an error instead of query results in JupyterLab 4.

### Change



### 20260913-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed the %%bigquery notebook cell magic, which returned an error instead of query results in JupyterLab 4.

### Change



### M149 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed the %%bigquery notebook cell magic, which returned an error instead of query results in JupyterLab 4.

---
## 2026-09-09

### Feature

**New configuration options for scheduled notebook runs**

When you schedule a notebook run from an Agent Platform Workbench instance, you
can now configure the following:

* **Execution identity.** You can choose your own user account instead of a
  service account. The notebook runs as you, so Application Default
  Credentials inside the notebook resolve to your identity and the run
  accesses only the resources you can access. If you have not yet granted
  consent, the scheduler provides a link for authorizing access.
* **Shielded VM options.** To meet workload requirements that mandate verified
  boot integrity, you can enable Shielded VM options, including
  Secure Boot, on the compute that runs the notebook. For more information, see
  [Modifying Shielded VM
  options](https://cloud.google.com/compute/docs/instances/modifying-shielded-vm).
* **Runtime environment.** In addition to the default environment, you can
  specify a VM image or a custom container, so that scheduled runs use the
  same dependencies as your interactive environment.

Ensure that `scheduler-jupyter-plugin` is at version 0.1.8 or later for these
features to be accessible. For more information, see [Schedule a notebook
run](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/schedule-notebook-run-quickstart).

---
## 2026-09-08

### Fixed

**Scheduled upgrade metadata is validated**

The value of the `notebook-upgrade-schedule` metadata key is now validated when
you create or update an Agent Platform Workbench instance. The value must be a
single-line [unix-cron
format](https://man7.org/linux/man-pages/man5/crontab.5.html) schedule. For more
information, see [Manage features through
metadata](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/manage-metadata#keys).

---
## 2026-08-30

### Change



### 20260830-2330-rc0 Release



### Change



### 20260831.01_p0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Fixed

The terminal and file browser are now more responsive when working in a Cloud Storage bucket that is mounted through the file browser. Frequent background checks for non-existent files are now cached instead of repeatedly querying Cloud Storage, which previously could make actions such as listing files or running terminal commands take several seconds.

### Fixed

Cloud Storage buckets that you mount through the file browser are now automatically re-mounted after the instance is restarted or is stopped and started. Previously the mounted folder could be left behind as an empty, unusable directory that had to be manually removed and re-mounted.

### Change

The obsolete
google-cloud-sdk transitional package is no longer installed. The Google Cloud
CLI itself is unchanged; it was already provided by the google-cloud-cli
package.

### Change



### 20260830-2230-rc0 Release



### Change



### 20260830-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Fixed

Cloud Storage buckets that you mount through the file browser are now automatically re-mounted after the instance is restarted or is stopped and started. Previously the mounted folder could be left behind as an empty, unusable directory that had to be manually removed and re-mounted.

### Fixed

The terminal and file browser are now more responsive when working in a Cloud Storage bucket that is mounted through the file browser. Frequent background checks for non-existent files are now cached instead of repeatedly querying Cloud Storage, which previously could make actions such as listing files or running terminal commands take several seconds.

### Change



### 20260830-2154-rc1 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed an issue where a notebook's cells and their outputs could be unexpectedly erased. The automatic reload of an open notebook (which keeps it in sync with changes made to its file on disk) is now restricted to run only while the Gemini CLI is in use, so notebooks are no longer overwritten at other times.

### Fixed

Cloud Storage buckets that you mount through the file browser are now automatically re-mounted after the instance is restarted or is stopped and started. Previously the mounted folder could be left behind as an empty, unusable directory that had to be manually removed and re-mounted.

### Fixed

The terminal and file browser are now more responsive when working in a Cloud Storage bucket that is mounted through the file browser. Frequent background checks for non-existent files are now cached instead of repeatedly querying Cloud Storage, which previously could make actions such as listing files or running terminal commands take several seconds.

### Change

Agent Platform Workbench instances internal agents now honor custom CA certificates installed on the host OS (e.g. via a custom VM image), fixing TLS certificate verification failures when Google API traffic is routed through a customer-managed proxy.

### Change



### M148 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed an issue where a notebook's cells and their outputs could be unexpectedly erased. The automatic reload of an open notebook (which keeps it in sync with changes made to its file on disk) is now restricted to run only while the Gemini CLI is in use, so notebooks are no longer overwritten at other times.

### Fixed

The terminal and file browser are now more responsive when working in a Cloud Storage bucket that is mounted through the file browser. Frequent background checks for non-existent files are now cached instead of repeatedly querying Cloud Storage, which previously could make actions such as listing files or running terminal commands take several seconds.

### Fixed

Cloud Storage buckets that you mount through the file browser are now automatically re-mounted after the instance is restarted or is stopped and started. Previously the mounted folder could be left behind as an empty, unusable directory that had to be manually removed and re-mounted.

### Change

Agent Platform Workbench instances internal agents now honor custom CA certificates installed on the host OS (e.g. via a custom VM image), fixing TLS certificate verification failures when Google API traffic is routed through a customer-managed proxy.

---
## 2026-08-23

### Change



### 20260823-2330-rc0 Release



### Change



### 20260823-2330-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Change



### 20260823-2230-rc0 Release



### Change



### 20260823-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Change



### 20260823-2130-rc0 Release



### Fixed

Scheduled notebook executions now report their final status when the execution user's credentials stop working part way through a run, instead of continuing until the execution timeout.

### Change

Installed latest packages from upstream dependencies.

### Change



### M147 Release



### Fixed

Scheduled notebook executions now report their final status when the execution user's credentials stop working part way through a run, instead of continuing until the execution timeout.

### Change

Installed latest packages from upstream dependencies.

---
## 2026-08-16

### Change



### 20260816-2330-rc0 Release



### Change



### 20260816-2330-rc0 Release



### Security

Updated the bundled Ruby gems rexml and net-imap to patched versions, addressing known vulnerabilities.

### Security

Updated aiohttp, joblib and cryptography to patched versions, addressing known vulnerabilities including CVE-2022-21797 and CVE-2025-69223.

### Change

Installed latest packages from upstream dependencies.

### Change

Updated the CUDA base image from 12.8.1 to 12.9.2 (CUDA 12.9, cuDNN 9.10). This is a minor CUDA 12 update, binary compatible with the previous image, and also addresses known vulnerabilities in a bundled NVIDIA profiler component.

### Security

Updated the bundled Ruby gems rexml and net-imap to patched versions, addressing known vulnerabilities.

### Deprecated

Removed the JupyterLab 3 environment from the Python 3.12 custom container; JupyterLab 4 is now the only JupyterLab environment and is always used. The Python 3.10 images are unaffected.

### Security

Updated aiohttp, joblib and cryptography to patched versions, addressing known vulnerabilities including CVE-2022-21797 and CVE-2025-69223.

### Change

Installed latest packages from upstream dependencies.

### Change



### 20260816-2230-rc0 Release



### Change



### 20260816-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Change



### 20260816-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change



### M146 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed the Git panel's grayed out buttons, which were disabled due to an issue with the Jupyter Lab's Git plugin introduced in version 0.54.0.

---
## 2026-08-09

### Change

Installed latest packages from upstream dependencies.

### Change



### 20260809-2330-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change



### 20260809-2330-rc0 Release



### Fixed

Fixed the Git panel's grayed out buttons which were disabled due to an issue with the Jupyter Lab's Git plugin introduced in version 0.54.0.

### Change



### 20260809-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed the Git panel's grayed out buttons which were disabled due to an issue with the Jupyter Lab's Git plugin introduced in version 0.54.0.

### Change



### 20260809-2230-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change



### 20260809-2130-rc0 Release



### Change

Updated the NVIDIA GPU driver on Workbench Debian 12 images from 580.65.06 to 580.126.20 for compatibility with the Debian 12 6.1.0-52 kernel.

### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed the Git panel's grayed out buttons which were disabled due to an issue with the Jupyter Lab's Git plugin introduced in version 0.54.0.

---
## 2026-08-02

### Change



### 20260802-2330-rc0 Release



### Change



### 20260802-2330-rc0 Release



### Fixed

Fixed issue with JupyterLab UI silently reverting file changes and interrupting kernels due to Gemini CLI's auto reload extension.

### Change

The JupyterLab last-active and auto-reload extensions are now enabled only when Gemini CLI is configured, preventing them from affecting the native JupyterLab UI otherwise.

### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed issue with JupyterLab UI silently reverting file changes and interrupting kernels due to Gemini CLI's auto reload extension.

### Change

The JupyterLab last-active and auto-reload extensions are now enabled only when Gemini CLI is configured, preventing them from affecting the native JupyterLab UI otherwise.

### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed an error that could prevent creating new `micromamba` environments at runtime due to package cache permissions.

### Fixed

Fixed an error that could prevent creating new `micromamba` environments at runtime due to package cache permissions.

### Change



### 20260802-2230-rc0 Release



### Change



### 20260802-2230-rc0 Release



### Fixed

Fixed issue with JupyterLab UI silently reverting file changes and interrupting kernels due to Gemini CLI's auto reload extension.

### Change

The JupyterLab last-active and auto-reload extensions are now enabled only when Gemini CLI is configured, preventing them from affecting the native JupyterLab UI otherwise.

### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed issue with JupyterLab UI silently reverting file changes and interrupting kernels due to Gemini CLI's auto reload extension.

### Change

The JupyterLab last-active and auto-reload extensions are now enabled only when Gemini CLI is configured, preventing them from affecting the native JupyterLab UI otherwise.

### Change

Installed latest packages from upstream dependencies.

---
## 2026-07-30

### Change



### M145 Release



### Change



### 20260730-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed issue with JupyterLab UI silently reverting file changes and interrupting kernels due to Gemini CLI's auto reload extension.

### Change

The JupyterLab last-active and auto-reload extensions are now enabled only when Gemini CLI is configured, preventing them from affecting the native JupyterLab UI otherwise.

### Fixed

Fixed the JupyterLab Git extension's Pull and Push buttons being disabled by pinning `jupyterlab-git` to 0.53.0.

### Fixed

Fixed the JupyterLab Git extension's Pull and Push buttons being disabled by pinning `jupyterlab-git` to 0.53.0.

### Fixed

Fixed an error that could prevent creating new `micromamba` environments at runtime due to package cache permissions.

### Fixed

Fixed an error that could prevent creating new `micromamba` environments at runtime due to package cache permissions.

### Fixed

Workbench internal agents now trust custom and enterprise CA certificates installed on the host operating system, fixing TLS certificate verification failures for connections routed through the instance proxy.

### Fixed

Workbench internal agents now trust custom and enterprise CA certificates installed on the host operating system, fixing TLS certificate verification failures for connections routed through the instance proxy.

### Fixed

Files created by the post-startup script are now owned by the `jupyter` user, and `git safe.directory` is configured so that root-owned repositories continue to work.

### Fixed

Files created by the post-startup script are now owned by the `jupyter` user, and `git safe.directory` is configured so that root-owned repositories continue to work.

### Fixed

Fixed issue with JupyterLab UI silently reverting file changes and interrupting kernels due to Gemini CLI's auto reload extension.

### Change

The JupyterLab last-active and auto-reload extensions are now enabled only when Gemini CLI is configured, preventing them from affecting the native JupyterLab UI otherwise.

### Change

The JupyterLab last-active and auto-reload extensions are now enabled only when Gemini CLI is configured, preventing them from affecting the native JupyterLab UI otherwise.

---
## 2026-07-13

### Feature

**Agent Platform Workbench image release**

The following Agent Platform Workbench instances image releases are available:

* **20260712-2130-rc0 (`workbench-instances-2603` - Debian 12)**
  + Installed latest packages from upstream dependencies.
  + Fixed broken cupy installation.
* **M144 (`workbench-instances` - Debian 11)**
  + Installed latest packages from upstream dependencies.
  + Fixed a race condition that could cause JupyterLab to be unreachable (HTTP 524) on GPU instances.

### Change



### M144 Release



### Change



### 20260712-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed a race condition that could cause JupyterLab to be unreachable (HTTP 524) on GPU instances.

### Fixed

Fixed broken cupy installation.

### Feature

**Secure Boot is compatible with GPUs**

You can now enable Secure Boot on Agent Platform Workbench instances that have a
GPU attached. Secure Boot with GPUs is supported on the `workbench-instances-2603`
VM image and the `workbench-container-2606` custom container, which include a
Secure Boot-signed NVIDIA GPU driver so the driver loads under Secure Boot. For
more information, see [Create an
instance](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/create).

### Feature

**Secure Boot is compatible with GPUs**

You can now enable Secure Boot on Agent Platform Workbench instances that have a
GPU attached. Secure Boot with GPUs is supported on the `workbench-instances-2603`
VM image and the `workbench-container-2606` custom container, which include a
Secure Boot-signed NVIDIA GPU driver so the driver loads under Secure Boot. For
more information, see [Create an
instance](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/create).

### Feature

**Secure Boot is compatible with GPUs**

You can now enable Secure Boot on Agent Platform Workbench instances that have a
GPU attached. Secure Boot with GPUs is supported on the `workbench-instances-2603`
VM image and the `workbench-container-2606` custom container, which include a
Secure Boot-signed NVIDIA GPU driver so the driver loads under Secure Boot. For
more information, see [Create an
instance](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/create).

---
## 2026-07-06

### Feature

**Agent Platform Workbench image release**

The following Agent Platform Workbench instances image release is available:

* **20260701-2130-rc0 (`workbench-instances-2603` - Debian 12)**
  + Installed latest packages from upstream dependencies.
  + Fixed a race condition that could cause JupyterLab to be unreachable (HTTP 524) on GPU instances.
  + Fixed an issue where long-running requests (for example, streaming or long-poll connections) could be terminated after about 60 seconds.

### Change



### 20260701-2130-rc0 Release



### Change

Installed latest packages from upstream dependencies.

### Fixed

Fixed a race condition that could cause JupyterLab to be unreachable (HTTP 524) on GPU instances.

### Fixed

Fixed an issue where long-running requests (for example, streaming or long-poll connections) could be terminated after about 60 seconds.

---
## 2026-06-30

### Feature

**Python 3.12 base containers for Agent Platform Workbench custom containers**

You can build [custom containers](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/create-custom-container)
for Agent Platform Workbench instances using Python 3.12 base containers, in addition
to the default Python 3.10 base containers. The Python 3.12 standard and slim
base containers are available at the following URIs:

* `us-docker.pkg.dev/workbench-images/gcr.io/workbench-container-2606:latest`
* `us-docker.pkg.dev/workbench-images/gcr.io/workbench-container-slim-2606:latest`

---
## 2026-06-29

### Feature

**Agent Platform Workbench image release**

The following Agent Platform Workbench instances image release is available:

* **20260628-2130-rc0 (`workbench-instances-2603` - Debian 12)**
  + Installed latest packages from upstream dependencies.
  + Installed TensorFlow and PyTorch packages to the default kernel.

---
## 2026-06-24

### Feature

**Agent Platform Workbench image release**

The following Agent Platform Workbench instances image release is available:

* **20260624-1604-rc0 (`workbench-instances-2603` - Debian 12)**
  + Installed latest packages from upstream dependencies.
  + Fixed an issue where notebook kernels could become unavailable if the Dataproc plugin failed to load.

---
## 2026-06-23

### Feature

**Agent Platform Workbench image release**

The following Agent Platform Workbench instances image releases are available:

* **20260622-2130-rc0 (`workbench-instances-2603` - Debian 12)**
  + Installed latest packages from upstream dependencies.
  + Fixed a duplicate "Python 3 (ipykernel)" kernel appearing in the launcher.
* **M143 (`workbench-instances` - Debian 11)**
  + Installed latest packages from upstream dependencies.

---
