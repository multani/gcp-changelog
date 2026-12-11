# Secret Manager

## 2026-12-02

### Feature

Secret backup and restore in Secret Manager is available in
[Preview](https://cloud.google.com/products#product-launch-stages). This feature
lets you create point-in-time snapshots of global and regional secrets and
restore them to help protect against deletion, data corruption, or outages.

For more information, see
[Secret backup and restore overview](https://docs.cloud.google.com/secret-manager/docs/secret-backup-and-restore-overview)
and
[Regional secret backup and restore overview](https://docs.cloud.google.com/secret-manager/regional-secrets/secret-backup-and-restore-overview-rs).

---
## 2026-11-11

### Feature

Automatic rotation of regional Cloud SQL database credentials in
Secret Manager is generally available
([GA](https://cloud.google.com/products#product-launch-stages)). This feature
lets you automatically generate secure passwords, update target Cloud SQL
database instances for PostgreSQL or SQL Server, and rotate secret versions on
a configured schedule without custom Cloud Run functions.

For more information, see [Automatic rotation of Cloud SQL
secrets](https://docs.cloud.google.com/secret-manager/regional-secrets/autorotation-of-cloudsql-secrets-rs).

---
## 2026-09-14

### Feature

Parameter Manager supports CRC32C checksums to verify data integrity when you
add or access parameter versions.

For more information, see [Data integrity assurance](https://docs.cloud.google.com/secret-manager/parameter-manager/docs/data-integrity).

---
## 2026-09-08

### Feature

Parameter Manager supports using tags to group and organize parameters and
conditionally manage access control using Identity and Access Management (IAM)
policies.

For more information, see [Create and manage tags](https://docs.cloud.google.com/secret-manager/parameter-manager/docs/create-and-manage-tags).

---
## 2026-08-12

### Fixed

Parameter Manager enforces the location organization policy
(`constraints/gcp.resourceLocations`) on resources in the `global` location.

If your organization policy restricts allowed resource locations, you must
explicitly allow the `global` location in the policy. Otherwise, attempts to
create global resources fail.

This helps ensure that Parameter Manager consistently applies the location
organization policy checks to global resources.

For more information, see [Defining resource
locations](https://docs.cloud.google.com/organization-policy/restrict-locations).

---
## 2026-07-27

### Feature

Automatic rotation of regional Cloud SQL database credentials in Secret Manager
is available in
[Preview](https://cloud.google.com/products#product-launch-stages). This feature
lets you automatically generate secure passwords, update target Cloud SQL
database instances (PostgreSQL or SQL Server), and rotate secret versions on a
configured schedule without custom Cloud Run functions.

For more information, see [Automatic rotation of Cloud SQL
secrets](https://docs.cloud.google.com/secret-manager/regional-secrets/autorotation-of-cloudsql-secrets-rs).

---
## 2026-07-12

### Feature

Parameter templates are available in
[Preview](https://cloud.google.com/products#product-launch-stages). This feature
lets you define standardized configuration blueprints and securely substitute
environment-specific variables from parameter versions during deployment.

For more information, see [Parameter templates overview](https://docs.cloud.google.com/secret-manager/parameter-manager/docs/parameter-templates-overview).

---
## 2026-06-19

### Feature

Secret Manager supports multi-region storage. You can choose between a single
region or a multi-region location when you create a regional secret in the
Google Cloud console.

For more information, see [Create a regional secret](https://docs.cloud.google.com/secret-manager/regional-secrets/create-regional-secret).

---
## 2026-06-18

### Feature

Secret Manager is available in the following multi-regions:

* United States (`us`)
* European Union (`eu`)
* Canada (`ca`)
* India (`in`)

For more information, see
[Secret Manager locations](https://docs.cloud.google.com/secret-manager/docs/locations#location-mr).

---
## 2026-05-20

### Feature

Secret Manager and Parameter Manager integrate with the Agent
Development Kit (ADK) to retrieve secrets and parameters securely at runtime.
This integration prevents the exposure of sensitive credentials to the LLM
context window or conversation history.

For more information, see the following resources:

* [Manage secrets for external services in Agent Development Kit](https://docs.cloud.google.com/secret-manager/docs/integrate-secret-manager-with-adk)
* [Parameter Manager integration with Agent Development Kit](https://docs.cloud.google.com/secret-manager/parameter-manager/docs/parameter-manager-adk-integration)

---
## 2026-04-16

### Feature

The integrated secret synchronization feature is generally available
([GA](https://cloud.google.com/products#product-launch-stages)). You
can automatically synchronize secrets from Secret Manager into Kubernetes Secret
objects within your Google Kubernetes Engine (GKE) clusters.

For more information, see
[Synchronize secrets to Kubernetes Secrets](https://docs.cloud.google.com/secret-manager/docs/sync-k8-secrets).

---
## 2026-04-07

### Feature

Parameter Manager supports the `latest` identifier, which lets you fetch the
most recent parameter value without specifying a version ID. When you use the
gcloud CLI or REST API, you can use `latest` to retrieve the most recent version
of a parameter.

For more information, see [Access a parameter version](https://docs.cloud.google.com/secret-manager/parameter-manager/docs/render-parameter-version).

---
## 2026-02-06

### Feature

**Parameter version comparison**: You can compare two versions of a parameter to
identify changes in their payload. This feature lets you audit modifications over
time and debug issues related to specific parameter updates.

For more information, see [Compare parameter versions](https://docs.cloud.google.com/secret-manager/parameter-manager/docs/compare-parameter-versions).

---
## 2026-01-20

### Feature

Secret Manager is available in the following region:

* `asia-southeast3` (Bangkok)

For more information, see [Secret Manager locations](https://docs.cloud.google.com/secret-manager/docs/locations).

---
## 2025-10-13

### Feature

**Preview:** Integrated secret synchronization feature is now available in preview. You can automatically synchronize secrets from Secret Manager into Kubernetes Secret objects within your Google Kubernetes Engine (GKE) clusters. This process allows applications to access secrets from Secret Manager using standard Kubernetes methods, such as environment variables or volume mounts. Applications that are already configured to read secrets from Kubernetes Secret object can now seamlessly read secrets in Secret Manager.

For more information, see [Synchronize secrets to Kubernetes Secrets](https://docs.cloud.google.com/secret-manager/docs/sync-k8-secrets).

---
## 2025-09-01

### Feature

**Automatic secret rotation with the Secret Manager add-on for Google Kubernetes Engine (GKE)**: You can configure the Secret Manager add-on to automatically rotate secrets so that secrets updated in Secret Manager after initial pod deployment are automatically and periodically pushed to the pod. This feature is now Generally available (GA).

For more information, see [Configure automatic rotation of secrets](https://cloud.google.com/secret-manager/docs/secret-manager-managed-csi-component#configure_automatic_rotation_of_secrets).

---
## 2025-07-09

### Feature

**Enhanced tagging capabilities for Secret Manager**: You can now add tags directly at the time of secret creation. This new feature lets you provide essential metadata for your resources and helps with better organization, cost tracking, and automated policy application from the time a secret is created. In addition to this, *tagging for regional secrets* is now fully supported, both during secret creation and for existing regional secrets. For more information, see the documentation on tags for [global secrets](https://cloud.google.com/secret-manager/docs/create-and-manage-tags) and [regional secrets](https://cloud.google.com/secret-manager/regional-secrets/create-manage-tags-regional-secrets).

**Soft-enforced rate limits for modifying secrets and secret versions**: We have introduced soft-enforced rate limits for the following operations in Secret Manager:

* `AddSecretVersion`
* `UpdateSecret`
* `EnableSecretVersion`
* `DisableSecretVersion`
* `DestroySecretVersion`

Soft enforcement lets us continue serving requests beyond the defined quota as long as our backend systems can comfortably handle the increased load. For details, see the [Quotas and limits](https://cloud.google.com/secret-manager/quotas) documentation.

---
## 2025-06-23

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Go

### Changes for [secretmanager/apiv1](https://github.com/googleapis/google-cloud-go/tree/main/secretmanager/apiv1)

#### [1.15.0](https://github.com/googleapis/google-cloud-go/compare/secretmanager/v1.14.7...secretmanager/v1.15.0) (2025-06-17)

##### Features

* **secretmanager:** Update secret manager protos for tags ([#12406](https://github.com/googleapis/google-cloud-go/issues/12406)) ([feb078b](https://github.com/googleapis/google-cloud-go/commit/feb078b04ab541dd3bdceb2ac1f24938bb0354a3))

---
