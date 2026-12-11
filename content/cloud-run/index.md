# Cloud Run

## 2026-11-23

### Feature

Support for the [Python 3.15 runtime](https://docs.cloud.google.com/run/docs/runtime-support#python) is in
[General Availability (GA)](https://cloud.google.com/products#product-launch-stages).

### Feature

Support for the [Static 24 (`static24`)](https://docs.cloud.google.com/run/docs/runtime-support#static)
runtime is in
[Preview](https://cloud.google.com/products#product-launch-stages). The Static
runtime lets you deploy static websites, single-page applications (SPAs), and
static site generator outputs (HTML, CSS, and JavaScript) directly from source
using a preconfigured Nginx web server, without a Dockerfile. For more
information, see [Configure the Static runtime](https://docs.cloud.google.com/docs/buildpacks/static).

### Feature

Support for the [Node.js 26 runtime](https://docs.cloud.google.com/run/docs/runtime-support#node.js) is in [General Availability (GA)](https://cloud.google.com/products#product-launch-stages).

---
## 2026-11-21

### Security

The following runtime language contains important security updates:

* [PHP 8.2 and later](https://docs.cloud.google.com/run/docs/runtime-support#php): `8.2.36`, `8.3.37`, `8.4.28`, `8.5.13`

Workloads with automatic base image updates enabled receive the patched runtime
automatically with no action required. To refresh warm instances immediately,
redeploy your workload.

For custom containers, Cloud Run jobs and worker pools, and deployments without
automatic base image updates, rebuild and redeploy your workloads with a patched
PHP version or base image, and then remove any temporary
`session.upload_progress.enabled = 0` mitigation settings from the `php.ini`
file.

For more information, see security bulletin
[GCP-2026-090](https://docs.cloud.google.com/support/bulletins#gcp-2026-090).

---
## 2026-11-20

### Security

The following runtime language contains important security updates:

* [Java 17 and later](https://docs.cloud.google.com/run/docs/runtime-support#java): `17.0.21.1+2`, `21.0.13.1+2`, `25.0.5.1+2`

Workloads with automatic base image updates enabled receive the patched runtime
automatically with no action required. To refresh warm instances immediately,
redeploy your workload.

For custom containers, Cloud Run jobs and worker pools, and deployments without
automatic base image updates, rebuild and redeploy your workloads with a patched
JDK or base image, and then remove any temporary `JDK_JAVA_OPTIONS` mitigation
flags.

For more information, see security bulletin
[GCP-2026-082](https://docs.cloud.google.com/support/bulletins#gcp-2026-082).

---
## 2026-11-18

### Feature

You can configure fractional GPUs ([Preview](https://cloud.google.com/products#product-launch-stages)) on NVIDIA RTX PRO 6000 Blackwell for [services](https://docs.cloud.google.com/run/docs/configuring/services/gpu), [jobs](https://docs.cloud.google.com/run/docs/configuring/jobs/gpu), and [worker pools](https://docs.cloud.google.com/run/docs/configuring/workerpools/gpu).

### Feature

You can scale Cloud Run worker pool instances based on average CPU utilization
using
[CPU autoscaling](https://docs.cloud.google.com/run/docs/configuring/workerpools/cpu-autoscaling), with
default or custom CPU targets and instance limits
([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-11-16

### Feature

You can launch Cloud Run sandboxes as separate containers with their own images by configuring [sandbox templates](https://docs.cloud.google.com/run/docs/code-execution#sandbox-templates), and dynamically mount in-memory volumes to sandboxes. For more information, see how to configure sandbox templates for your [services](https://docs.cloud.google.com/run/docs/configuring/services/sandboxes#configure-sandbox-templates), [jobs](https://docs.cloud.google.com/run/docs/configuring/jobs/sandboxes#configure-sandbox-templates), [worker pools](https://docs.cloud.google.com/run/docs/configuring/workerpools/sandboxes#configure-sandbox-templates), or [instances](https://docs.cloud.google.com/run/docs/configuring/instances/sandboxes#configure-sandbox-templates) ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-11-13

### Feature

[Ambient networking](https://docs.cloud.google.com/run/docs/configuring/ambient-networking) in
Cloud Run simplifies workload traffic management, security, and observability
by routing through a fully managed, per-instance Envoy sidecar
([Preview](https://cloud.google.com/products#product-launch-stages)).

### Feature

Use [express links](https://docs.cloud.google.com/run/docs/configuring/express-links) with Cloud Run
[ambient networking](https://docs.cloud.google.com/run/docs/configuring/ambient-networking) to connect
Cloud Run services without writing authentication code or configuring a service
mesh ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-11-09

### Feature

Detect vulnerabilities and exposed secrets in the container images
of your Cloud Run services, jobs, and worker pools with
[Vulnerability Assessment for Cloud Run](https://docs.cloud.google.com/run/docs/securing/cloud-run-vulnerability-scanning)
([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-11-04

### Feature

Cloud Run ephemeral disk is in [General Availability (GA)](https://cloud.google.com/products#product-launch-stages). Ephemeral disk allows you to mount a volume that persists only for the duration of your [service](https://docs.cloud.google.com/run/docs/configuring/services/ephemeral-disk), [job](https://docs.cloud.google.com/run/docs/configuring/jobs/ephemeral-disk), or [worker pool](https://docs.cloud.google.com/run/docs/configuring/workerpools/ephemeral-disk) instance.

---
## 2026-11-02

### Feature

Support for the [Python 3.15 runtime](https://docs.cloud.google.com/run/docs/runtime-support#python) is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-10-30

### Feature

You can run Cloud Run jobs with [GPUs enabled](https://docs.cloud.google.com/run/docs/configuring/jobs/gpu) for [up to 12 hours](https://docs.cloud.google.com/run/docs/tutorials/long-running-gpu-jobs)
([Preview](https://cloud.google.com/products)).

---
## 2026-10-24

### Security

The following runtime languages contain important security updates:

* [Go 1.24 and later](https://docs.cloud.google.com/run/docs/runtime-support#go): `1.24.13`, `1.25.14`, `1.26.10`, `1.27.3`
* [Node.js 22 and later](https://docs.cloud.google.com/run/docs/runtime-support#node.js): `22.23.4`, `24.22.1`, `26.12.1`
* [Java 17 and later](https://docs.cloud.google.com/run/docs/runtime-support#java): `17.0.20_101`, `21.0.12_101.0.LTS`, `25.0.5_8.0.LTS`
* [PHP 8.2 and later](https://docs.cloud.google.com/run/docs/runtime-support#php): `8.2.35`, `8.3.36`, `8.4.27`, `8.5.12`
* [Python 3.10 and later](https://docs.cloud.google.com/run/docs/runtime-support#python): `3.10.22`, `3.11.17`, `3.12.15`, `3.13.15`, `3.14.6`
* [Ruby 3.3 and later](https://docs.cloud.google.com/run/docs/runtime-support#ruby): `3.3.12`, `3.4.11`, `4.0.7`
* [.NET 6 and later](https://docs.cloud.google.com/run/docs/runtime-support#.net): `6.0.428`, `8.0.415`, `10.0.100`

The following stacks and their underlying operating system packages have also been updated:

* `google-22`, `google-22-full`
* `google-24`, `google-24-full`

Take immediate protective action by rebuilding and redeploying your resources with updated dependencies.

See [Security bulletins for Google Cloud](https://docs.cloud.google.com/support/bulletins) for more information.

---
## 2026-10-22

### Feature

You can configure [Direct VPC ingress for Cloud Run instances](https://docs.cloud.google.com/run/docs/configuring/vpc-direct-vpc#direct-vpc-instance)
([Preview](https://cloud.google.com/products#product-launch-stages)). Direct VPC
ingress lets Cloud Run instances on a VPC network use their own ephemeral
private IP address to communicate with each other and with other resources on
the VPC network.

### Security

All supported versions of [PHP 8.2](https://docs.cloud.google.com/run/docs/runtime-support#php) and later are patched. Take immediate protective action by redeploying your resources with updated dependencies.

See [Responding to core PHP vulnerabilities](https://cloud.google.com/blog/products/identity-security/responding-to-core-php-vulnerabilities-cve-2026-109618-cve-2026-109619) for more information.

---
## 2026-10-21

### Security

This note is incorrect; follow guidance in the entry for [October 22, 2026](#October_22_2026).

Patch updates to [supported PHP runtimes](https://docs.cloud.google.com/run/docs/runtime-support#php) are available for Cloud Run resources [deployed from source code](https://docs.cloud.google.com/run/docs/deploying-source-code): `8.5.12`, `8.4.27`, `8.3.36`, and `8.2.35`. Take immediate action to protect your workloads by redeploying your Cloud Run resources with updated dependencies. Cloud Run resources with [automatic base image updates](https://docs.cloud.google.com/run/docs/configuring/services/automatic-base-image-updates) enabled have already been patched. See [Responding to core PHP vulnerabilities](https://cloud.google.com/blog/products/identity-security/responding-to-core-php-vulnerabilities-cve-2026-109618-cve-2026-109619) for more information.

---
## 2026-10-12

### Feature

Support for [Budget spend caps](https://docs.cloud.google.com/run/docs/configuring/billing-settings#spend-caps) to pause your Cloud Run workloads is in [General Availability (GA)](https://cloud.google.com/products#product-launch-stages).

---
## 2026-10-07

### Feature

[SSH for Cloud Run services and instances](https://docs.cloud.google.com/run/docs/troubleshooting/ssh) is in [Preview](https://cloud.google.com/products#product-launch-stages). Use this
feature to establish a secure, interactive shell connection to your running
instances.

---
## 2026-09-29

### Feature

Support for specifying custom target CPU or concurrency utilization using
[scaling controls](https://docs.cloud.google.com/run/docs/configuring/scaling-controls) is in
[General Availability (GA)](https://cloud.google.com/products#product-launch-stages).

---
## 2026-09-28

### Feature

Create [custom URLs](https://docs.cloud.google.com/run/docs/custom-urls), like
`example.cloud.run`, that are easy to remember and globally available
for your Cloud Run services. No DNS configuration, load balancers, or extra
costs required
([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-09-23

### Feature

Create [custom URLs](https://docs.cloud.google.com/run/docs/custom-urls), like
`example.cloud.run`, that are easy to remember and globally available
for your Cloud Run services. No DNS configuration, load balancers, or extra
costs required ([Preview](https://cloud.google.com/products)).

---
## 2026-09-08

### Feature

To take advantage of [reduced pricing](https://cloud.google.com/run/pricing#delayed-jobs)
for Cloud Run jobs, you can [delay job execution](https://docs.cloud.google.com/run/docs/delayed-jobs) to
defer non-urgent tasks for up to 12 hours ([Preview](https://cloud.google.com/products)).

---
## 2026-09-01

### Feature

Support for the [Go 1.27 runtime](https://docs.cloud.google.com/run/docs/runtime-support#go) is in
[General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).

### Feature

Configure [Agent Platform features](https://docs.cloud.google.com/run/docs/ai/agent-platform-features)
on your Cloud Run services and jobs to securely authenticate AI agents and MCP
servers using system-managed Agent Identities. This support also includes
automatic registration in the Agent Registry ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-08-25

### Feature

[Cloud Run instances](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run#cloud-run-instances)
are available in
[Preview](https://cloud.google.com/products#product-launch-stages). Instances
are specifically designed for running long-lived and individually addressable
workloads. To learn more, see the
[product overview](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run),
[resource comparison](https://docs.cloud.google.com/run/docs/resource-model#resource-comparison),
and [instance lifecycle](https://docs.cloud.google.com/run/docs/instances/instance-lifecycle) pages.

---
## 2026-08-19

### Feature

Support for the [Go 1.27 runtime](https://docs.cloud.google.com/run/docs/runtime-support#go) is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

### Feature

Starting from Go runtime version 1.26 and later, the lifecycle support dates
align more closely with the
[Go community release cycle](https://go.dev/wiki/Go-Release-Cycle). For more
information, see
[Runtime support schedule](https://docs.cloud.google.com/run/docs/runtime-support#go).

---
## 2026-08-11

### Feature

Cloud Run NVIDIA L4 GPU driver version 580.x.x is available for [services](https://docs.cloud.google.com/run/docs/configuring/services/gpu), [jobs](https://docs.cloud.google.com/run/docs/configuring/jobs/gpu), and [worker pools](https://docs.cloud.google.com/run/docs/configuring/workerpools/gpu).

---
## 2026-08-05

### Feature

Cloud Run supports [sandboxes](https://docs.cloud.google.com/run/docs/code-execution) for all resources, including [jobs](https://docs.cloud.google.com/run/docs/configuring/jobs/sandboxes) and [worker pools](https://docs.cloud.google.com/run/docs/configuring/workerpools/sandboxes) ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-07-27

### Feature

Support for the [Node.js 26 runtime](https://docs.cloud.google.com/run/docs/runtime-support#node.js) is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

Support for [Budget spend caps](https://docs.cloud.google.com/run/docs/configuring/billing-settings#spend-caps) to pause your Cloud Run workloads is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-07-14

### Feature

Cloud Run support for [importing public container images from GitHub Container Registry](https://docs.cloud.google.com/run/docs/deploying#images) is in [General Availability](https://cloud.google.com/products#product-launch-stages).

---
## 2026-07-08

### Feature

Cloud Run sandboxes provide a fast and secure isolated environment to execute untrusted code, such as code generated by AI agents. For more information, see [Configure sandboxes for services](https://docs.cloud.google.com/run/docs/configuring/services/sandboxes) and [Code execution in Cloud Run](https://docs.cloud.google.com/run/docs/code-execution) ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-06-29

### Feature

Deploy a highly available, multi-region Cloud Run service with automated failover and failback for internal and external traffic using [Cloud Run service health](https://docs.cloud.google.com/run/docs/configuring/configure-service-health) in [General Availability (GA)](https://cloud.google.com/products#product-launch-stages).

### Feature

[Configure HTTP and gRPC readiness probes](https://docs.cloud.google.com/run/docs/configuring/configure-service-health) for your Cloud Run services is in [General Availability (GA)](https://cloud.google.com/products#product-launch-stages).

---
## 2026-04-20

### Feature

Cloud Run ephemeral disk, which allows you to mount a volume that persists only for the duration of your [service](https://docs.cloud.google.com/run/docs/configuring/services/ephemeral-disk), [job](https://docs.cloud.google.com/run/docs/configuring/jobs/ephemeral-disk), or [worker pool](https://docs.cloud.google.com/run/docs/configuring/workerpools/ephemeral-disk) instance, is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-04-16

### Feature

Support for specifying custom CPU or concurrency targets using [scaling controls](https://docs.cloud.google.com/run/docs/configuring/scaling-controls) is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-04-15

### Feature

The [Cloud Run remote MCP server](https://docs.cloud.google.com/run/docs/use-cloud-run-mcp), which lets agents and AI applications deploy with Cloud Run, is in [General Availability (GA)](https://cloud.google.com/products#product-launch-stages).

---
## 2026-04-14

### Feature

Support for [worker pools](https://docs.cloud.google.com/run/docs/deploy-worker-pools) is in [General Availability (GA)](https://cloud.google.com/products#product-launch-stages).

---
## 2026-04-13

### Feature

Support for NVIDIA RTX PRO 6000 Blackwell GPU is in [General Availability](https://cloud.google.com/products#product-launch-stages).
For more information, see GPU support for [services](https://docs.cloud.google.com/run/docs/configuring/services/gpu),
[jobs](https://docs.cloud.google.com/run/docs/configuring/jobs/gpu), and [worker pools](https://docs.cloud.google.com/run/docs/configuring/workerpools/gpu).

---
## 2026-03-25

### Feature

[Deploying services using a Compose file](https://docs.cloud.google.com/run/docs/deploy-run-compose)
is in [General Availability](https://cloud.google.com/products?e=48754805#product-launch-stages).

---
## 2026-03-17

### Feature

Support for [Ruby 4.0 runtime](https://docs.cloud.google.com/run/docs/runtime-support#ruby) is in [General Availability](https://cloud.google.com/products#product-launch-stages).

---
## 2026-03-13

### Feature

[Configuring Identity-Aware Proxy (IAP) directly on Cloud Run](https://docs.cloud.google.com/run/docs/securing/identity-aware-proxy-cloud-run)
to secure your services without the need for load balancers is in
[General Availability (GA)](https://cloud.google.com/products?e=48754805#product-launch-stages).

---
## 2026-03-12

### Feature

Support for [Go 1.26 runtime](https://docs.cloud.google.com/run/docs/runtime-support#go) is in [General Availability](https://cloud.google.com/products#product-launch-stages).

---
## 2026-03-03

### Feature

Support for [Ruby 4.0 runtime](https://docs.cloud.google.com/run/docs/runtime-support#ruby) is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-02-27

### Feature

Support for [PHP 8.5 runtime](https://docs.cloud.google.com/run/docs/runtime-support#php) is in [General Availability](https://cloud.google.com/products#product-launch-stages).

---
## 2026-02-24

### Feature

Deploy a highly available, multi-region Cloud Run service with automated
failover and failback for [external traffic using Cloud Run service health](https://docs.cloud.google.com/run/docs/multiple-regions#service-health)
(Preview).

### Feature

You can use the [Cloud Run remote MCP server](https://docs.cloud.google.com/run/docs/reference/mcp) to let
agents and AI applications deploy with Cloud Run ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-02-19

### Feature

Support for [Go 1.26 runtime](https://docs.cloud.google.com/run/docs/runtime-support#go) is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-02-18

### Feature

Support for [.NET 10 runtime](https://docs.cloud.google.com/run/docs/runtime-support#.net) is in [General Availability](https://cloud.google.com/products#product-launch-stages).

---
## 2026-02-17

### Feature

Cloud Run [source deployment](https://docs.cloud.google.com/run/docs/deploying-source-code) supports Ubuntu 24
LTS base images in [General Availability](https://cloud.google.com/products?e=48754805#product-launch-stages). This builder is available under
`gcr.io/buildpacks/builder:google-24`. For more information, see
[Builders](https://docs.cloud.google.com/docs/buildpacks/builders).

---
## 2026-02-11

### Feature

Support for [osonly24 runtime](https://docs.cloud.google.com/run/docs/runtime-support#osonly) is in [General Availability](https://cloud.google.com/products?e=48754805#product-launch-stages). The OS only runtime lets you deploy binaries such as Dart and Go. For more information, see [Configure the OS only runtime](https://docs.cloud.google.com/docs/buildpacks/osonly).

---
## 2026-02-06

### Feature

Expanded coverage for compute flexible committed use discounts (CUDs) is
available to all Cloud Billing accounts. Your Cloud Billing accounts have
been automatically migrated to the
[new spend-based CUD model](https://docs.cloud.google.com/docs/cuds-multiprice) and you no longer need to opt-in
to benefit from the expanded coverage. For the full list of eligible SKUs
across Compute Engine, GKE, and Cloud Run,
see [SKU Groups - Compute Flexible CUD Eligible SKUs](https://cloud.google.com/skus/sku-groups/compute-flexible-cud-eligible-skus).

To learn more about compute flexible CUDs for Cloud Run and how they apply to your usage, see
the [compute flexible CUDs documentation](https://docs.cloud.google.com/run/cud).

---
## 2026-02-05

### Feature

You can configure [Direct VPC ingress for Cloud Run worker pools](https://docs.cloud.google.com/run/docs/configuring/vpc-direct-vpc#direct-vpc-workerpool). When you configure Direct VPC ingress,
each worker instance receives a private IP address on your configured network
and subnet. To access private IP addresses between instances in your VPC network for secure internal communication, see [Retrieve the private IP addresses using the metadata server (MDS)](https://docs.cloud.google.com/run/docs/configuring/vpc-direct-vpc#mds-support).

---
## 2026-02-02

### Feature

Support for [PHP 8.5 runtime](https://docs.cloud.google.com/run/docs/runtime-support#php) is in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

Support for NVIDIA RTX PRO 6000 Blackwell GPU is in [Preview](https://cloud.google.com/products#product-launch-stages).
For more information, see GPU support for [services](https://docs.cloud.google.com/run/docs/configuring/services/gpu),
[jobs](https://docs.cloud.google.com/run/docs/configuring/jobs/gpu), and [worker pools](https://docs.cloud.google.com/run/docs/configuring/workerpools/gpu).

---
## 2026-01-27

### Feature

Support for [.NET 10 runtime](https://docs.cloud.google.com/run/docs/runtime-support#.net) is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-01-22

### Feature

The Python buildpack supports default entrypoint detection for the [Agent Development Kit (ADK) framework](https://docs.cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-adk-service) in [General Availability](https://cloud.google.com/products#product-launch-stages). For more information, see [Build a Python application](https://docs.cloud.google.com/docs/buildpacks/python#entrypoint).

---
## 2026-01-20

### Feature

The following new region is now available: `asia-southeast3`.

---
## 2026-01-13

### Feature

Cloud Run and Cloud Run functions source deployments support the `pyproject.toml`
file for managing dependencies. This feature is in [General Availability](https://cloud.google.com/products#product-launch-stages) for all
[supported Python versions](https://docs.cloud.google.com/run/docs/runtime-support#python).
For more information, see [Deploy Python applications with a `pyproject.toml`
file](https://docs.cloud.google.com/docs/buildpacks/python#deploy-with-toml).

---
## 2025-12-22

### Feature

Support for [Java 25 runtime](https://docs.cloud.google.com/run/docs/runtime-support#java) is in [General Availability](https://cloud.google.com/products#product-launch-stages).

---
## 2025-12-19

### Feature

The Python buildpack supports default entrypoint detection for the [Agent Development Kit (ADK) framework](https://docs.cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-adk-service) (Preview). For more information, see [Build a Python application](https://docs.cloud.google.com/docs/buildpacks/python#entrypoint).

### Feature

Cloud Run and Cloud Run functions source deployments support `pyproject.toml`
file for managing dependencies. This feature is in General Availability for Python version 3.13 and later, and is in Preview for Python version 3.12 and earlier.
For more information, see [Deploy Python applications with a `pyproject.toml`
file](https://docs.cloud.google.com/docs/buildpacks/python#deploy-with-toml).

### Feature

Support for [Python 3.14 runtime](https://docs.cloud.google.com/run/docs/runtime-support#python) is in [General Availability](https://cloud.google.com/products?e=48754805#product-launch-stages). Starting from Python version 3.14 and later, the Python buildpack uses the uv package manager as the
default installer for the dependencies you specify in your `requirements.txt` file. You can also use pip as the default installer for these versions by setting the `GOOGLE_PYTHON_PACKAGE_MANAGER` environment variable to `pip`. For more information, see [Specify dependencies in Python](https://docs.cloud.google.com/run/docs/runtimes/python-dependencies.md#dependencies).

---
## 2025-12-18

### Feature

Support for [osonly24 runtime](https://docs.cloud.google.com/run/docs/runtime-support#osonly) is in [Preview](https://cloud.google.com/products?e=48754805#product-launch-stages). The OS only runtime lets you deploy Go applications from source, and binaries such as Dart and Go. For more information, see [Configure the OS only runtime](https://docs.cloud.google.com/docs/buildpacks/osonly).

---
## 2025-12-01

### Feature

You can use
[Developer Connect in the Cloud Run console](https://docs.cloud.google.com/run/docs/continuous-deployment)
to set up continuous deployments from GitHub, GitLab, and Bitbucket
repositories (Preview).

---
## 2025-11-21

### Feature

[Configure HTTP and gRPC readiness probes](https://docs.cloud.google.com/run/docs/configuring/healthchecks#readiness-probes)
for your Cloud Run services (Preview).

### Feature

Deploy a highly available, multi-region Cloud Run service with automated
failover and failback for internal traffic using [Cloud Run service health](https://docs.cloud.google.com/run/docs/multiple-regions#service-health)
(Preview).

---
## 2025-11-20

### Feature

Support for [Node.js 24 runtime](https://docs.cloud.google.com/run/docs/runtime-support#node.js) is in [General Availability](https://cloud.google.com/products?e=48754805#product-launch-stages).

---
## 2025-11-19

### Feature

You can [deploy source artifacts directly to
Cloud Run](https://docs.cloud.google.com/run/docs/deploying-source-code#deploy_from_source_without_build),
bypassing the Cloud Build step. (Preview)

---
## 2025-11-17

### Feature

The time it takes for initial deployments to Cloud Run in a new project has been reduced.
This change results in reduced latency and a faster getting started experience.

### Feature

Cloud Run and Cloud Run functions source deployments support `pyproject.toml`
file for managing dependencies. If you use a `pyproject.toml` file, source deployments
use one of the following to find and install dependencies:

* `pip`
* `uv`
* `poetry`

For more information, see [Deploy Python applications with a `pyproject.toml`
file](https://docs.cloud.google.com/docs/buildpacks/python#deploy-with-toml) (Preview).

---
## 2025-11-13

### Feature

You can deploy services to Cloud Run [using a Compose file](https://docs.cloud.google.com/run/docs/deploy-run-compose)
(Preview).

---
## 2025-11-12

### Feature

Cloud Run [source deployment](https://docs.cloud.google.com/run/docs/deploying-source-code) supports Ubuntu 24
LTS base images (Preview). This builder is available under
`gcr.io/buildpacks/builder:google-24`. For more information, see
[Builders](https://docs.cloud.google.com/docs/buildpacks/builders).

### Feature

Support for [Python 3.14 runtime](https://docs.cloud.google.com/run/docs/runtime-support#python) is in [Preview](https://cloud.google.com/products?e=48754805#product-launch-stages). Starting from Python version 3.14 and later, the Python buildpack uses the uv package manager as the
default installer for the dependencies you specify in your `requirements.txt` file. You can also use pip as the default installer for these versions by setting the `GOOGLE_PYTHON_PACKAGE_MANAGER` environment variable to `pip`. For more information, see [Specify dependencies in Python](https://docs.cloud.google.com/run/docs/runtimes/python-dependencies.md#dependencies).

---
## 2025-11-11

### Feature

You can set a [task timeout](https://docs.cloud.google.com/run/docs/configuring/task-timeout) up to 168 hours
(7 days) for Cloud Run jobs. (GA)

---
## 2025-11-06

### Feature

Use [dual-stack subnets with IPv6](https://docs.cloud.google.com/run/docs/configuring/vpc-dual-stack-subnet)
to let your Cloud Run resources send IPv4 and internal IPv6 traffic to a VPC
network with Direct VPC egress, and send external IPv6 traffic to the public
internet. (GA)

---
## 2025-10-31

### Feature

Support for [Java 25 runtime](https://docs.cloud.google.com/run/docs/runtime-support#java) is in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-10-30

### Feature

For Cloud Run source deployed services and functions with [GPU enabled](https://docs.cloud.google.com/run/docs/configuring/services/gpu), Cloud Run defaults to using Cloud Build's `e2-highcpu-8 machine` type for
the build process when using the gcloud CLI or the Google Cloud console. This
change allows for higher CPU support and faster build times, and also leads to a
moderate increase in the overall cost of your service (GA).

---
## 2025-10-21

### Feature

Support for [configuring GPU](https://docs.cloud.google.com/run/docs/configuring/jobs/gpu)
for your Cloud Run job is in General Availability (GA).

### Feature

[Direct VPC egress](https://docs.cloud.google.com/run/docs/configuring/vpc-direct-vpc) now supports [Private NAT](https://docs.cloud.google.com/nat/docs/private-nat) (GA).

---
## 2025-10-20

### Feature

Direct VPC egress now supports [VPC Flow Logs](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records) (Preview).

---
## 2025-10-06

### Feature

Support for [applying maximum instance configuration](https://docs.cloud.google.com/run/docs/configuring/max-instances#service-vs-revision-level) at the service level is in General Availability (GA).

---
## 2025-09-24

### Feature

Support for setting multiple environment variables using the `.env` file is in General Availability (GA). For more information, see [Configure environment variables for services](https://cloud.google.com/run/docs/configuring/services/environment-variables.md#set_multiple_environment_variables), [jobs](https://cloud.google.com/run/docs/configuring/jobs/environment-variables.md#set_multiple_environment_variables), and [worker pools](https://cloud.google.com/run/docs/configuring/workerpools/environment-variables.md#set_multiple_environment_variables).

---
## 2025-09-23

### Feature

You can specify mount options when you configure Cloud Storage volume mounts for Cloud Run [services](https://cloud.google.com/run/docs/configuring/services/cloud-storage-volume-mounts), [jobs](https://cloud.google.com/run/docs/configuring/jobs/cloud-storage-volume-mounts), and [worker pools](https://cloud.google.com/run/docs/configuring/workerpools/cloud-storage-volume-mounts). (GA)

---
## 2025-09-10

### Feature

You can deploy and configure a [multi-region service](https://cloud.google.com/run/docs/multiple-regions#deploy) from a single gcloud CLI command or by using a YAML or Terraform file (GA).

### Feature

[Cloud Run Threat Detection](https://cloud.google.com/run/docs/securing/cloud-run-threat-detection) is available in [General Availability](https://cloud.google.com/products#product-launch-stages).

---
## 2025-09-03

### Feature

You can [configure GPU](https://cloud.google.com/run/docs/configuring/workerpools/gpu) in your Cloud Run worker pool (Preview).

---
## 2025-08-21

### Feature

Support for [Go 1.25 runtime](https://cloud.google.com/run/docs/runtime-support#go) is in [General Availability (GA)](https://cloud.google.com/products?e=48754805&hl=en#product-launch-stages).

---
## 2025-08-20

### Feature

For Cloud Run source deployed services and functions with [GPU enabled](https://cloud.google.com/run/docs/configuring/services/gpu), Cloud Run defaults to using Cloud Build's `e2-highcpu-8` machine type for the build process when you use the `gcloud beta run` command (Preview). This change allows for higher CPU support and faster build times, and also leads to a moderate increase in the overall cost of your service.

---
## 2025-08-14

### Feature

The Python buildpack supports Cloud Run source deployments for modern web frameworks such as [FastAPI](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-fastapi-service.md), [Gradio](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-gradio-service), and [Streamlit](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-streamlit-service).

For Python version 3.13 and later, the Python buildpack sets the default entrypoint for [Cloud Run source deployments](https://cloud.google.com/run/docs/deploying-source-code) based on the web server or framework configuration in your `requirements.txt` file. For more information, see [Build a Python application](https://cloud.google.com/docs/buildpacks/python#entrypoint).

---
## 2025-08-13

### Feature

You can set multiple environment variables using the `.env` file (Preview). For more information, see [Configure environment variables for services](https://cloud.google.com/run/docs/configuring/services/environment-variables.md#set_multiple_environment_variables), [jobs](https://cloud.google.com/run/docs/configuring/jobs/environment-variables.md#set_multiple_environment_variables), and [worker pools](https://cloud.google.com/run/docs/configuring/workerpools/environment-variables.md#set_multiple_environment_variables).

---
## 2025-08-05

### Feature

Support for [manually scaling your Cloud Run service](https://cloud.google.com/run/docs/configuring/services/manual-scaling) is now at General Availability (GA).

---
## 2025-07-30

### Feature

Support for [Go 1.24 runtime](https://cloud.google.com/run/docs/runtime-support#go) is in [General Availability (GA)](https://cloud.google.com/products?e=48754805&hl=en#product-launch-stages).

### Feature

Support for [Go 1.25 runtime](https://cloud.google.com/run/docs/runtime-support#go) is in [Preview](https://cloud.google.com/products?e=48754805&hl=en#product-launch-stages). This runtime is available for early testers using existing [release candidates](https://go.dev/dl/#unstable).

### Feature

Support for [Node.js 24 runtime](https://cloud.google.com/run/docs/runtime-support#node.js) is in [Preview](https://cloud.google.com/products?e=48754805&hl=en#product-launch-stages). Node.js 24 is in the Current release state and enters long-term support (LTS) in October 2025. For more information, see [Node.js v24.0.0 (Current)](https://nodejs.org/en/blog/release/v24.0.0) in the Node.js website.

---
## 2025-07-16

### Feature

You can [disable the built-in `run.app` URL](https://cloud.google.com/run/docs/securing/ingress) of a Cloud Run service to ensure that traffic can only ingress through paths that you've explicitly configured ([GA](https://cloud.google.com/products#product-launch-stages)).

---
## 2025-07-15

### Feature

Compute flexible committed use discounts (CUDs) have expanded to also cover your Cloud Billing account's spend across Cloud Run services with request-based billing and Cloud Run functions.

The [improved spend-based CUD experience](https://cloud.google.com/docs/cuds-multiprice) is available without requiring an opt-in for new users or users who don't have an active spend-based CUD.

To learn more about how opting into the new model affects your flexible CUDs, see [Committed use discounts](https://cloud.google.com/run/cud).

### Feature

Support for the [Go 1.24 runtime](https://cloud.google.com/run/docs/runtime-support#go) is in [Preview](https://cloud.google.com/products?e=48754805&hl=en#product-launch-stages).

---
## 2025-06-30

### Feature

You can [apply maximum instance configuration](https://cloud.google.com/run/docs/configuring/max-instances#service-vs-revision-level) at the service level (in Preview).

---
## 2025-06-25

### Feature

Cloud Run [worker pools](https://cloud.google.com/run/docs/deploy-worker-pools) are now available (Preview). Worker pools are specifically designed for non-request workloads.

---
## 2025-06-24

### Feature

A new region is now available for [Cloud Run GPUs](https://cloud.google.com/run/docs/configuring/services/gpu#supported-regions): `us-east4`.

---
## 2025-06-17

### Feature

Support for the [PHP 8.4 runtime](https://cloud.google.com/run/docs/runtime-support#php) is in [General Availability (GA)](https://cloud.google.com/products/?_gl=1*dplot*_ga*MTM2MDk5MzEzMi4xNzQ1ODg0OTY5*_ga_4LYFWVHBEB*MTc0NjE0MTA3Ny4yMi4xLjE3NDYxNDEwOTYuMC4wLjA.#product-launch-stages).

### Feature

Support for the [Ruby 3.4 runtime](https://cloud.google.com/run/docs/runtime-support#ruby) is in [General Availability (GA)](https://cloud.google.com/products/?_gl=1*dplot*_ga*MTM2MDk5MzEzMi4xNzQ1ODg0OTY5*_ga_4LYFWVHBEB*MTc0NjE0MTA3Ny4yMi4xLjE3NDYxNDEwOTYuMC4wLjA.#product-launch-stages).

---
## 2025-06-16

### Feature

You can [configure GPU](https://cloud.google.com/run/docs/configuring/jobs/gpu) in your Cloud Run job (Preview).

---
## 2025-06-09

### Feature

You can [use request host and request path in IAM Conditions](https://cloud.google.com/run/docs/securing/managing-access#conditions) when defining access control for invoking Cloud Run services.

---
## 2025-05-30

### Feature

For Java Cloud Run functions that use `functions-framework` version 1.4.0 or later, you
can now use the logging class `java.util.logging.Logger` to add a [unique execution
ID](https://cloud.google.com/run/docs/runtimes/java#execution_id) to log outputs.

---
## 2025-05-28

### Feature

Multiple regions now benefit from enhanced responsiveness for latency-sensitive applications for [Cloud Run service URLs](https://cloud.google.com/run/docs/triggering/https-request#url).

---
