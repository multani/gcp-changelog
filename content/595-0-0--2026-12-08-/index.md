# 595.0.0 (2026-12-08)

## 2026-12-08

### Breaking Changes

* **(Google Cloud CLI)** Removed the deprecated `skaffold` and `minikube` components from the
  `google-cloud-cli` Snap package. To keep using them, install Skaffold
  (<https://skaffold.dev/docs/install/>) and minikube
  (<https://minikube.sigs.k8s.io/docs/start/>) directly.
* **(Cluster Director)** Updated `gcloud beta cluster-director clusters import` to reject, and
  `gcloud beta cluster-director clusters export` to omit,
  `bootDisk.storagePools` on Slurm login nodes and node sets, to match the
  fields supported by `gcloud beta cluster-director clusters create` and
  `gcloud beta cluster-director clusters update`. To import or export
  `bootDisk.storagePools`, use `gcloud alpha cluster-director clusters import`
  and `gcloud alpha cluster-director clusters export`.
* **(Compute Engine)** Fixed issue where `gcloud compute disks update --replace-license` reported
  success when the license to be replaced was not present on the disk, and
  appended the replacement license instead. The command now returns an error
  in this case. To add a license without replacing one, use
  `--append-licenses`.
* **(Notebooks)** Removed `gcloud notebooks runtimes`, `gcloud notebooks instances` and
  `gcloud notebooks environments` command groups. User-managed and
  Google-managed notebooks (Notebooks API v1) have reached end of life. Use
  `gcloud workbench instances` instead. See
  [Migrate to Vertex AI Workbench instances](https://cloud.google.com/vertex-ai/docs/workbench/migrate).

### Google Cloud CLI

* Added warning message to indicate Python 3.10 support will be deprecated on
  2026-12-15.
* Updated `cryptography` to 50.0.2, which bundles OpenSSL 4.0.3, in bundled
  Python on Linux and 64-bit Windows and in `gcloud config virtualenv`.
* Added an unbundling warning for the `gsutil` component in Google Cloud CLI.
  After March 2027, `gsutil` will no longer be included in the default Google
  Cloud CLI installation package. Migrate your workloads to `gcloud storage`
  (<https://docs.cloud.google.com/storage/docs/gsutil-transition-to-gcloud>) or
  install `gsutil` separately via PyPI
  (<https://docs.cloud.google.com/storage/docs/gsutil_install>).
* Updated bundled Python to 3.14.10 on Linux and Windows, updating Python's
  OpenSSL to 3.5.10 on Linux.
* Released the opt-in Google Cloud CLI (Go-based) Preview for Linux and Windows,
  a new Go-based engine built to deliver faster startup times and improved CLI
  performance. In this initial release, only basic commands (`help` and
  `version`) run natively in Go for immediate speedups; all other commands
  automatically route to the standard runtime and will be migrated incrementally
  in upcoming releases. For installation and opt-in instructions, see
  <https://docs.cloud.google.com/sdk/docs/gcloud-go-based-instructions>.

### Agent Identity

* Added Regional Endpoints (REP) support for `gcloud agent-identity` commands.

### AlloyDB

* Updated AlloyDB Auth Proxy installation instructions in
  `gcloud alloydb connect` to download the latest release.

### Anthos

* Updated `anthoscli` to version 0.2.63 with Go 1.26.11 and updated library dependencies.

### Apigee

* Updated help text of `--from-template` flag of `gcloud apigee apis import`
  to state that feature file paths in a template are resolved relative to the
  directory that contains the template, so feature files can be in a
  subdirectory such as `features/`. The previous help text said feature files
  had to be in the same directory as the template.
* Promoted `--service-account` flag of `gcloud apigee apis deploy` to GA. The
  flag sets the service account a deployed proxy runs as, for proxy policies
  that authenticate to other Google services.

### App Engine

* Updated the Java SDK to version 5.2.1 build from the open source project
  <https://github.com/GoogleCloudPlatform/appengine-java-standard/releases/tag/v5.2.1>.
* Upgraded Jetty 12.1 to 12.1.15.
* Fixed the local development server classpath for the Jetty 12.1.15
  directory layout.
* Restricted Java exception deserialization in RemoteRpc to allowlisted
  Throwable types.

### Artifact Registry

* Fixed an issue in `gcloud artifacts repositories list` where `--limit` was
  not applied during API pagination, causing the command to fetch all pages
  before limiting output.

### Assured Workloads

* Fixed `--workload-id` placeholder in `gcloud assured workloads create` help
  text to display `WORKLOAD_ID` instead of `FLAG_WORKLOAD_ID`.

### Audit Manager

* Added `--report-export-formats` flag to `gcloud audit-manager audit-reports
  generate` to also export the audit report in PDF format.
* Added `--report-export-formats` flag to `gcloud audit-manager
  audit-schedules create` to also export each scheduled audit report in PDF
  format.

### Auth Login

* Updated `gcloud auth login` and `gcloud auth application-default login` to
  pass the specified account as the `login_hint` OAuth query parameter during
  browser-based sign-in to pre-select the account.

### BigQuery

* Updated `bq` to use Google Auth by default for impersonated and Compute Engine service accounts.

### Cloud Bigtable

* Promoted `gcloud bigtable memory-layers describe`,
  `gcloud bigtable memory-layers list`, and
  `gcloud bigtable memory-layers update` commands to GA.
* Promoted `--use-memory-layer` and `--no-use-memory-layer` flags to GA for
  `gcloud bigtable app-profiles create` and
  `gcloud bigtable app-profiles update`.
* Added `USE_MEMORY_LAYER` column to the output of
  `gcloud bigtable app-profiles list` and
  `gcloud beta bigtable app-profiles list`.
* Rebuilt `cbt` (1.25.10) with Go 1.26.11 to fix CVE-2026-97033,
  CVE-2026-97034, CVE-2026-97035, CVE-2026-97036, CVE-2026-97037,
  CVE-2026-97038, CVE-2026-97039, CVE-2026-97040, CVE-2026-97041,
  CVE-2026-97042, CVE-2026-97043, CVE-2026-97054, and CVE-2026-111943.
* Updated `cbt` (1.25.11) with `cloud.google.com/go/bigtable` v1.58.2 and
  added `universe_domain` propagation from the `gcloud` CLI,
  `-universe-domain`, `.cbtrc`, and `GOOGLE_CLOUD_UNIVERSE_DOMAIN`.
* Updated `cbt` (1.25.12) with `google.golang.org/api` v0.317.0,
  `cloud.google.com/go/auth` v0.24.5, and
  `cloud.google.com/go/auth/oauth2adapt` v0.3.1 to fix
  `GOOGLE_CLOUD_UNIVERSE_DOMAIN` endpoint resolution and DirectPath universe
  domain checks, fail closed when `gcloud` CLI credential lookup fails without
  explicit credentials, and propagate `cbt sql` query execution errors.

### Cloud Bigtable Emulator

* Rebuilt Cloud Bigtable Emulator (`cbtemulator`) with Go 1.26.11 to fix
  CVE-2026-97033, CVE-2026-97034, CVE-2026-97035, CVE-2026-97036,
  CVE-2026-97037, CVE-2026-97038, CVE-2026-97039, CVE-2026-97040,
  CVE-2026-97041, CVE-2026-97042, CVE-2026-97043, CVE-2026-97054, and
  CVE-2026-111943.

### Cloud Composer

* Updated `gcloud composer environments create` and
  `gcloud composer environments update` to include the error message returned
  by the Cloud Composer API in permission denied (HTTP 403) errors.

### Cloud Dataflow

* Added `--cloud-build-worker-pool` flag to `gcloud beta dataflow
  flex-template build` for specifying a private Cloud Build worker pool to
  build the template image in. The build runs on the worker release configured
  on the pool; set one with `gcloud builds worker-pools update
  --worker-release=stable` to avoid the legacy release.
* Added `--enable` and `--disable` flags to
  `gcloud dataflow config-store-settings create` to support creating boolean
  settings.

### Cloud Firestore

* Promoted `--enable-firestore-data-access`,
  `--enable-mongodb-compatible-data-access`, and `--enable-realtime-updates`
  flags on `gcloud firestore databases update` to beta and GA.

### Cloud IAM

* Updated `gcloud iam workforce-pools create-login-config` to include
  `revoke_url` in the generated login configuration file.
* Added `gcloud iam workforce-pools installed-apps` command group to create
  and manage workforce pool installed apps.

### Cloud Infrastructure Manager

* Fixed `gcloud infra-manager deployments apply` to populate `updateMask` when
  updating an existing deployment so `--labels=""`, `--annotations=""`, and
  `--input-values=""` clear existing entries while unspecified labels,
  annotations, and partial Git source fields are preserved.

### Cloud Run

* Updated `gcloud beta run worker-pools update` to update worker pool scaling
  mode from manual to automatic in place without creating a new revision.
* Fixed an issue where `gcloud run worker-pools update --gpu=0` failed with an
  HTTP 400 error.

### Cloud SQL

* Updated 'cloud-sql-proxy' packaged component to use 2.28.2 of the Cloud SQL
  Proxy.

### Cloud Spanner

* Promoted `gcloud spanner databases wait-for-reencryption` command to beta.

### Cloud Storage

* Rebuilt `gcloud-crc32c` (1.0.1) with Go 1.27.4 to fix Go standard library
  and toolchain CVEs.
* Added `--storage-class` flag to `gcloud storage rsync` to specify the
  storage class of destination objects.
* Fixed an issue in `gcloud storage cp` where a failed sliced download crashed
  with a `TypeError` instead of reporting the underlying HTTP error.
* Fixed an issue in `gcloud storage` where customer-supplied encryption key
  and `accept-encoding: gzip` download headers persisted onto subsequent
  requests on the same thread.

### Cloud Workstations

* Added `--push-oauth-credentials` flag to `gcloud beta workstations start`,
  `gcloud beta workstations ssh`, and
  `gcloud beta workstations start-tcp-tunnel` commands to push local OAuth
  credentials to workstations.
* Promoted `--boost-config` flag of `gcloud workstations configs create` and `gcloud workstations configs update` (including `enable-automatic-failover`, excluding `reservation-affinity`) to GA.
* Promoted `--boost` flag of `gcloud workstations start` to GA.
* Promoted `--console-base-url` flag of `gcloud workstations clusters create`
  and `gcloud workstations clusters update` to GA.

### Cluster Director

* Removed `additionalDisks` key from `--update-managed-instance-groups` flag
  of `gcloud beta cluster-director clusters update` because updating
  additional disks on existing managed instance groups is not supported. Use
  `--add-managed-instance-groups` and `--remove-managed-instance-groups` to
  replace a managed instance group with updated additional disks instead.
* Added `serviceAccount` to `--slurm-node-sets` and `--slurm-login-node`
  flags of `gcloud beta cluster-director clusters create`, and to
  `--add-slurm-node-sets` and `--update-slurm-login-node` flags of
  `gcloud beta cluster-director clusters update`, to attach a custom service
  account to Slurm login and compute nodes.
* Added `serviceAccount` to `--slurm-node-sets` and `--slurm-login-node`
  flags of `gcloud cluster-director clusters create`, and to
  `--add-slurm-node-sets` and `--update-slurm-login-node` flags of
  `gcloud cluster-director clusters update`, to attach a custom service
  account to Slurm login and compute nodes.

### Compliance Manager

* Added `gcloud compliance-manager frameworks update` to update custom
  frameworks across organization and project scopes.

### Compute Engine

* Promoted `--include-disks` and `--exclude-disks` flags of `gcloud compute
  machine-images create` to GA.
* Promoted `gcloud compute ssl-policies get-iam-policy`,
  `gcloud compute ssl-policies set-iam-policy`,
  `gcloud compute ssl-policies add-iam-policy-binding`, and
  `gcloud compute ssl-policies remove-iam-policy-binding` to GA.
* Promoted new allowed value: `CUSTOM_HARDWARE_LINK` for `--purpose` flag of
  `gcloud compute networks subnets create` to beta.
* Added `SYSTEM_MANAGED` as an allowed value for `--purpose` in
  `gcloud beta compute addresses create` to reserve regional internal IP
  addresses that are managed internally.
* Added `gcloud preview compute ha-controllers` command group to manage High
  Availability (HA) Controllers.
* Added `gcloud compute interconnects groups test-iam-permissions` command to test IAM permissions on an interconnect group in beta, preview, and GA.
* Added `gcloud preview compute hosts describe`, `gcloud preview compute
  hosts list`, `gcloud preview compute reservations hosts describe`, and
  `gcloud preview compute reservations hosts list` commands.
* Fixed an issue where `gcloud compute routers upload-route-policy` and
  `gcloud compute routers upload-named-set` failed with `Incorrect padding`
  or sent an incorrect fingerprint when the input file contained a URL-safe
  base64 `fingerprint`, such as one written by `download-route-policy` or
  `download-named-set`.
* Promoted `--ip-port-dynamic-forwarding`,
  `--forward-proxy-direct-forwarding`, and `--forward-proxy-cloud-run` flags
  of `gcloud compute backend-services create|update` to GA.
* Added `dynamicForwarding` support to GA for
  `gcloud compute backend-services import|export`.
* Modified `gcloud compute disks update --remove-licenses` to log a warning
  for each license that is not present on the disk.
* Added `--resource-manager-tags` flag to `gcloud preview compute
  target-pools create`, `gcloud preview compute target-instances create`,
  `gcloud preview compute network-edge-security-services create`,
  and `gcloud preview compute security-policies create` commands.
* Added support for specifying Resource Manager tags via `--file-name` in
  `gcloud preview compute security-policies create`.
* Added `--pqc-phase1-mode`, `--pqc-phase1-key-exchanges`,
  `--pqc-phase2-mode`, and `--pqc-phase2-key-exchanges` flags to
  `gcloud preview compute vpn-tunnels create` to configure Post-Quantum
  Cryptography (PQC) key exchanges for IKE Phase 1 and Phase 2.
* Added `MANAGED_VPC_ENDPOINT` as an allowed value for `--purpose` flag of
  `gcloud preview compute networks subnets create` to create subnetworks
  reserved for Managed VPC Endpoints.
* Promoted dynamic display of `HEALTH_STATE`, `ACTION`, `VERSION_NAME`, and
  `LAST_ERROR` columns for `gcloud compute instance-groups managed
  list-instances` to beta, and moved `LAST_ERROR` to the last column. Use
  `--format` to keep fixed columns in scripts.
* Promoted `--source-machine-image` and
  `--source-machine-image-disk-device-name` flags of `gcloud compute disks
  create` to GA.

### Config Connector

* Updated Google Cloud Config Connector to version 1.162.0.
  See Config Connector Overview for more details <https://cloud.google.com/config-connector/docs/overview>.

### Device Run

* Updated `gcloud beta device-run devices describe` to display `lifecycle`
  details.
* Updated `gcloud beta device-run devices list` to display the `STATE` column
  instead of `MODEL`.

### Eventarc

* Fixed an issue where no-op label updates (`--remove-labels`,
  `--clear-labels`, or idempotent `--update-labels`) in
  `gcloud eventarc message-buses update` failed with
  `Must specify at least one field to update` instead of printing
  `No update to perform`.
* Fixed an issue where `--avro-message` in
  `gcloud eventarc message-buses publish` failed validation for base64-encoded
  Avro binary CloudEvent payloads.

### GKE Hub

* Deprecated `gcloud container fleet|hub policycontroller`. Policy Controller
  reaches end of support on 2027-12-31. For migration steps, see
  <https://cloud.google.com/kubernetes-engine/docs/deprecations/policy-controller>.
* Promoted
  `gcloud container fleet|hub config-management enable` command to GA, including
  the `MembershipSpec` API field schema for its `--fleet-default-member-config`
  flag.

### Kubernetes Engine

* Fixed an issue where `gcloud beta container clusters create` with
  `--stack-type=ipv6` required `--enable-ip-alias` for
  `--default-max-pods-per-node` and `--max-pods-per-node`, although IP aliases
  do not apply to IPv6-only clusters.
* Added `--autopilot-cluster-policies` flag to `gcloud container clusters
  create` and `gcloud container clusters update`, and
  `--remove-autopilot-cluster-policies` flag to `gcloud container clusters
  update`. These flags enforce or stop enforcing Autopilot cluster policies,
  such as `no-system-mutation` and `no-system-impersonation`, in Standard
  clusters.
* Rebuilt default `kubectl` (`1.36.6`) and additional `kubectl` versions to
  fix CVE-2026-128085:
  + `1.32.13`
  + `1.33.13`
  + `1.34.13`
  + `1.35.10`
  + `1.36.6`
  + `1.37.2`
* Added `--enable-granular-nat` and `--network-suite` flags to
  `gcloud container clusters create`, `gcloud container clusters create-auto`,
  and `gcloud container clusters update` to configure Granular NAT and the
  networking suite tier.
* Added `net.ipv6.conf.default.forwarding` to the list of supported sysctls
  in `--system-config-from-file` for `gcloud container clusters create`,
  `gcloud container node-pools create`, and `gcloud container node-pools
  update`.
* Updated default `kubectl` from `1.36.6` to `1.36.7`.
* Additional `kubectl` versions:
  + `1.32.13`
  + `1.33.13`
  + `1.34.13`
  + `1.35.11`
  + `1.36.7`
  + `1.37.3`

### Model Armor

* Added `--csam-filter-settings-enforcement` and
  `--csam-filter-settings-confidence-level` flags to
  `gcloud model-armor templates create` and
  `gcloud model-armor templates update` to configure CSAM filter settings.
* Added `--csam-filter-settings-enforcement` and
  `--csam-filter-settings-confidence-level` flags to
  `gcloud model-armor floorsettings update` to configure CSAM filter settings.

### Network Management

* Added `--cloud-deployment-type` flag to `gcloud network-management
  network-monitoring-providers monitoring-points download-install-script` to
  download Terraform packages for `aws-ec2` and `azure-vm` Monitoring Points.
* Updated `gcloud network-management network-monitoring-providers
  monitoring-points download-install-script` to validate that `--hostname`
  contains only ASCII letters, digits, and hyphens, and that it follows
  Compute Engine VM and Terraform naming rules for
  `--monitoring-point-type=gce-vm`.

### Oracle Database

* Added `gcloud oracle-database odb-networks odb-dns-zones update` to update labels on an ODB DNS zone.
* Added `gcloud oracle-database locations list` and `gcloud oracle-database locations describe` commands to list and describe available Oracle Database locations.
* Added `--region` flag to `gcloud oracle-database odb-networks create` and
  `gcloud oracle-database odb-networks update` to specify the region of a
  Private Service Connect interface Network Attachment when providing a short
  ID to `--psc-interface-config-network-attachment`.
* Added `--clear-psc-interface-config-network-attachment` flag to
  `gcloud oracle-database odb-networks update` to clear the Private Service
  Connect interface Network Attachment.

### Secure Source Manager

* Promoted the following command groups to GA:
  + `gcloud source-manager branch-rules`
  + `gcloud source-manager hooks`
  + `gcloud source-manager issues`
  + `gcloud source-manager issues comments`
  + `gcloud source-manager pull-requests`
  + `gcloud source-manager pull-requests comments`

### Sensitive Data Protection

* Added Regional Endpoints (REP) support for `gcloud dlp` commands.

### Service Extensions

* Promoted `--kms-key-name` flag of
  `gcloud service-extensions wasm-plugins create` and
  `gcloud service-extensions wasm-plugins update` to GA to support Cloud KMS
  customer-managed encryption keys (CMEK).
* Added `gcloud beta service-extensions producer-extensions` command group to
  manage Service Extensions producer extensions.

### Vector Search

* Added `--force` flag to `gcloud vector-search collections delete` to also
  delete the collection's indexes and data objects.
* Added `gcloud vector-search collections indexes update` command to update
  Vector Search collection indexes.
* Added `--included-fields` and `--excluded-fields` flags to
  `gcloud vector-search collections export-data-objects` to select which data
  object fields are exported.

### Workload Manager

* Promoted `gcloud workload-manager` command group to beta.

Subscribe to these release notes at <https://groups.google.com/forum/#!forum/google-cloud-sdk-announce>.

---
