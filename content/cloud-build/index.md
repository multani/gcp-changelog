# Cloud Build

## 2026-12-11

### Security

The authorization vulnerability [CVE-2026-126056](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-126056) was fixed.

---
## 2026-11-11

### Change

When storing build logs in Cloud Storage, a
[user-owned, regional bucket](https://docs.cloud.google.com/build/docs/securing-builds/store-manage-build-logs#store_build_logs_in_a_user-owned_and_regionalized_bucket)
is now used by default.

---
## 2026-10-12

### Announcement

You can now choose the [release channel](https://docs.cloud.google.com/build/docs/release-channels) for your
build config or private pool. The release channel determines how frequently the
underlying versions of Debian and Docker are updated.

---
## 2026-08-28

### Feature

You can now update access tokens from the **Connection details** page for
your 2nd generation Bitbucket and 2nd generation Gitlab host connections.
For more information, see the following:

* [Rotate old or expired Bitbucket Cloud access tokens](https://docs.cloud.google.com/build/docs/automating-builds/bitbucket/connect-host-bitbucket-cloud#rotate-token)
* [Rotate old or expired Bitbucket Data Center access tokens](https://docs.cloud.google.com/build/docs/automating-builds/bitbucket/connect-host-bitbucket-data-center?generation=2nd-gen#rotate-token)
* [Rotate old or expired Bitbucket Server access tokens](https://docs.cloud.google.com/build/docs/automating-builds/bitbucket/connect-host-bitbucket-server?generation=2nd-gen#rotate-token)
* [Rotate old or expired GitLab Enterprise Edition access tokens](https://docs.cloud.google.com/build/docs/automating-builds/gitlab/connect-host-gitlab-enterprise-edition#rotate-token)
* [Rotate old or expired GitLab access tokens](https://docs.cloud.google.com/build/docs/automating-builds/gitlab/connect-host-gitlab#rotate-token)

---
## 2026-08-24

### Security

An Incorrect Authorization vulnerability [CVE-2026-19410](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-19410),
in GitHub Trigger Comment Control in Cloud Build, was fixed. No customer action is needed.

---
## 2026-06-24

### Security

For GitLab Enterprise and Bitbucket Data Center connections, Cloud Build now
checks permissions on the calling principal.

When you create or update repository connections, Cloud Build uses Secret Manager
secrets to authenticate to third-party Git providers. Previously, these
referenced secrets were retrieved by the Cloud Build service agent (P4SA) on your
behalf, checking permissions only against the P4SA's credentials rather than
those of the calling principal. To adhere to the security principle of least
privilege, Cloud Build now checks permissions on both the calling principal
(using end-user credentials) and the P4SA, to ensure both have the
`secretmanager.versions.access` IAM permission on the referenced
secrets.

This check only affects GitLab Enterprise (GLE) and Bitbucket Data Center (BBDC)
connections.

For instructions and more details, see the
[Cloud Build security bulletin](https://cloud.google.com/build/docs/security-bulletins#gcp-2026-042).

---
## 2026-05-15

### Feature

You can now configure the `results` field in build config files. This
field allows a build step to store data and then attach that data in an
attestation within the build results after the build has completed.
For more information, see
[results](https://docs.cloud.google.com/build/docs/build-config-file-schema#results).

---
## 2026-03-30

### Feature

Cloud Build now supports uploading generic artifacts to generic
repositories, and also downloading generic repositories as build dependencies.
For more information, see [`genericArtifacts`](https://docs.cloud.google.com/build/docs/build-config-file-schema#generic-artifacts)
and [Specify a generic artifact as a dependency](https://docs.cloud.google.com/build/docs/building/manage-dependencies#specify-generic).

---
## 2026-03-16

### Feature

Cloud Build now supports uploading OCI images to Artifact Registry during
a build process. OCI artifacts for a build are shown in the following locations:

* The **Artifacts** column of Build history page
* The **Execution details** tab of the Build details page
* The **Build artifacts** tab of the Build details page

For more information, see
[Store an OCI image in Artifact Registry after your build completes](https://docs.cloud.google.com/build/docs/building/build-containers#store-oci-completes)
and the Cloud Build configuration file schema definition for [`oci`](https://docs.cloud.google.com/build/docs/build-config-file-schema#oci).

---
## 2026-03-03

### Fixed

The authorization vulnerability [CVE-2026-3136](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3136) was fixed.

---
## 2026-02-12

### Change

Cloud Build is now available in the `asia-southeast3` region.

For more information, see [Cloud Build locations](https://docs.cloud.google.com/build/docs/locations).

---
## 2026-01-20

### Change

Cloud Build is now available in the `asia-southeast3` region.

For more information, see [Cloud Build locations](https://docs.cloud.google.com/build/docs/locations).

---
## 2026-01-12

### Change

Cloud Build now supports OCI artifacts. OCI artifacts for a build
are shown in the following locations:

* The Artifacts column of Build history page
* The Execution details tab of the Build details page
* The Build Artifacts tab of the Build details page

For more information, see
[View build results](https://docs.cloud.google.com/build/docs/view-build-results).

---
## 2025-12-08

### Change

In build config files, the `mavenArtifacts` field now supports the
`deployFolder` field. You can use the `deployFolder` field to upload all Maven
files in a folder to a specific Artifact Registry repository. For more
information, see
[Upload all Maven files in a folder to an Artifact Registry repository](https://docs.cloud.google.com/build/docs/build-config-file-schema#upload-all-maven-files).

---
## 2025-10-09

### Changed

The Service Account User role has been removed from the Cloud Build Permissions page in the Google Cloud Console. Instead, when you enable certain roles on your Cloud Build service account, you can configure your Cloud Build Service account to impersonate the service account of the managed services related to those roles. This configuration lets you deploy builds using managed services while maintaining minimal permissions. For more information, see [Configure Cloud Build service account impersonation for managed services](https://docs.cloud.google.com/build/docs/deploying-builds/cb-sa-imp).

In addition, the Cloud Build Permissions page in the Google Cloud Console will only show the [legacy Cloud Build service account](https://docs.cloud.google.com/build/docs/cloud-build-service-account#about_legacy) if your organization's policy allows it.

---
## 2025-09-29

### Feature

Developer Connect build triggers are now [generally available](https://cloud.google.com/products/#product-launch-stages).

You can now create build triggers that build from [repositories connected to Developer Connect](https://docs.cloud.google.com/build/docs/triggers#devcon-triggers) using the Google Cloud Console, `gcloud`, the Cloud Build API, and Terraform.

---
## 2025-09-02

### Feature

Dark theme is now available for Cloud Build. To enable the dark theme, in the Google Cloud console, click **Settings and utilities** > **Preferences**. In the navigation menu, click **Appearance**, and then select your color theme and click **Save**.

---
## 2025-08-15

### Feature

C3 and N2D machine families are now generally available in private pools. For a complete list of supported machines, see the [`machineType`](https://cloud.google.com/build/docs/private-pools/private-pool-config-file-schema#machinetype) entry in the private pool configuration file schema.

In addition, the **Create private pool** and **Edit private pool** pages now show a monthly estimate based on the pool's machine type configuration. For more information, see [View private pool price estimates](https://cloud.google.com/build/docs/private-pools/create-manage-private-pools#view-price).

---
## 2025-05-27

### Feature

You can now create build triggers that build from [repositories connected to Developer Connect](https://cloud.google.com/build/docs/triggers#devcon-triggers).

---
