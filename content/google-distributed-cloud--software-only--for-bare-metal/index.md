# Google Distributed Cloud (software only) for bare metal

## 2026-12-10

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.1200-gke.219 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.34.1200-gke.219 runs on Kubernetes v1.34.13-gke.900.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Feature

The following changes were added in 1.34.1200-gke.219:

* Updated the `etcd-defrag`, `csi-snapshot-controller`, and
  `localpv-provisioner` components in the `kube-system` namespace to set CPU
  and memory requests and memory limits in all cluster profiles.

### Fixed

The following issues were fixed in 1.34.1200-gke.219:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where removing a node from a cluster left behind its local
  `PersistentVolume` resources instead of garbage collecting them. This fix
  applies to Google Distributed Cloud for bare metal local `PersistentVolume` resources
  created after upgrading to 1.34.1200-gke.219; existing orphaned
  `PersistentVolume` resources must be deleted manually.
* Fixed an issue where deleting a user cluster left an orphaned
  `k8s-health-check-reader-binding-<cluster-namespace>` `ClusterRoleBinding` on
  the admin cluster. Health check permissions now use a namespaced
  `RoleBinding`, and legacy `ClusterRoleBinding` objects are automatically
  cleaned up.
* Fixed an issue where `bmctl nodeagent rotate-credentials` failed for clusters
  in custom namespaces even when the `--namespace` flag was specified, and
  added `--namespace` support to `bmctl nodeagent deploy`.

---
## 2026-11-16

### Announcement

Google Distributed Cloud (software only) for bare metal 1.36.300-gke.150 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.36.300-gke.150 runs on Kubernetes v1.36.5-gke.700.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Feature

The following changes were added in 1.36.300-gke.150:

* Updated system components and container base images to remove the distrusted
  eMudhra (emSign) and AAA Certificate Services root CAs and reject compromised
  eMudhra intermediate CAs.

### Fixed

The following issues were fixed in 1.36.300-gke.150:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where deleting a user cluster left an orphaned
  `k8s-health-check-reader-binding-<cluster-namespace>` `ClusterRoleBinding` on
  the admin cluster. Health check permissions now use a namespaced
  `RoleBinding`, and legacy `ClusterRoleBinding` objects are automatically
  cleaned up.
* Fixed a race condition where `bmctl check cluster --snapshot` could fail with
  a `panic: send on closed channel` error when taking Node Agent snapshots.
* Fixed an issue where removing a node from a cluster left behind its local
  `PersistentVolume` resources instead of garbage collecting them. This fix
  applies to Google Distributed Cloud for bare metal local `PersistentVolume` resources
  created after upgrading to 1.36.300-gke.150; existing orphaned
  `PersistentVolume` resources must be deleted manually.
* Improved `containerd` resilience against state corruption if a node reboots
  while unpacking container images.
* Fixed an issue where resetting or removing a control plane node could remove
  the wrong `etcd` or `etcd-events` member if another control plane node's IP
  address shared the same prefix (for example, `10.201.0.2` and `10.201.0.26`),
  causing the affected node to become `NotReady` and stalling cluster upgrades.
* Fixed an issue where the periodic configuration drift health check failed with
  a `version not supported` error while a cluster upgrade or rollback was in
  progress.
* Fixed an issue where `audit-proxy` retried audit log exports indefinitely on
  permanent errors, generating excessive audit logging traffic.
* Fixed an issue where the Kubernetes preflight health check scanned all
  namespaces in the admin cluster instead of the target cluster's namespace,
  causing cluster upgrades to fail if an unrelated cluster had stale
  reconciling resources.

---
## 2026-11-11

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.1100-gke.125 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.34.1100-gke.125 runs on Kubernetes v1.34.12-gke.500.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Feature

The following changes were added in 1.34.1100-gke.125:

* Updated system components and container base images to remove the distrusted
  eMudhra (emSign) and AAA Certificate Services root CAs and reject compromised
  eMudhra intermediate CAs.

### Fixed

The following issues were fixed in 1.34.1100-gke.125:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where deleting a user cluster left an orphaned
  `k8s-health-check-reader-binding-<cluster-namespace>` `ClusterRoleBinding` on
  the admin cluster. Health check permissions now use a namespaced
  `RoleBinding`, and legacy `ClusterRoleBinding` objects are automatically
  cleaned up.
* Fixed a race condition where `bmctl check cluster --snapshot` could fail with
  a `panic: send on closed channel` error when taking Node Agent snapshots.
* Fixed an issue where removing a node from a cluster left behind its local
  `PersistentVolume` resources instead of garbage collecting them. This fix
  applies to Google Distributed Cloud for bare metal local `PersistentVolume` resources
  created after upgrading to 1.34.1100-gke.125; existing orphaned
  `PersistentVolume` resources must be deleted manually.
* Improved `containerd` resilience against state corruption if a node reboots
  while unpacking container images.
* Fixed an issue where resetting or removing a control plane node could remove
  the wrong `etcd` or `etcd-events` member if another control plane node's IP
  address shared the same prefix (for example, `10.201.0.2` and `10.201.0.26`),
  causing the affected node to become `NotReady` and stalling cluster upgrades.
* Fixed an issue where the periodic configuration drift health check failed with
  a `version not supported` error while a cluster upgrade or rollback was in
  progress.
* Fixed an issue where `audit-proxy` retried audit log exports indefinitely on
  permanent errors, generating excessive audit logging traffic.
* Fixed an issue where the Kubernetes preflight health check scanned all
  namespaces in the admin cluster instead of the target cluster's namespace,
  causing cluster upgrades to fail if an unrelated cluster had stale
  reconciling resources.

---
## 2026-11-04

### Announcement

Google Distributed Cloud (software only) for bare metal 1.35.700-gke.124 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.35.700-gke.124 runs on Kubernetes v1.35.8-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Feature

The following changes were added in 1.35.700-gke.124:

* Updated system components and container base images to remove the distrusted
  eMudhra (emSign) and AAA Certificate Services root CAs and reject compromised
  eMudhra intermediate CAs.

### Fixed

The following issues were fixed in 1.35.700-gke.124:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where removing a node from a cluster left behind its local
  `PersistentVolume` resources instead of garbage collecting them. This fix
  applies to Google Distributed Cloud for bare metal local `PersistentVolume` resources
  created after upgrading to 1.35.700-gke.124; existing orphaned
  `PersistentVolume` resources must be deleted manually.
* Fixed an issue where resetting or removing a control plane node could remove
  the wrong `etcd` or `etcd-events` member if another control plane node's IP
  address shared the same prefix (for example, `10.201.0.2` and `10.201.0.26`),
  causing the affected node to become `NotReady` and stalling cluster upgrades.
* Improved `containerd` resilience against state corruption if a node reboots
  while unpacking container images.
* Fixed an issue where the periodic configuration drift health check failed with
  a `version not supported` error while a cluster upgrade or rollback was in
  progress.
* Fixed an issue where `audit-proxy` retried audit log exports indefinitely on
  permanent errors, generating excessive audit logging traffic.
* Fixed an issue where the Kubernetes preflight health check scanned all
  namespaces in the admin cluster instead of the target cluster's namespace,
  causing cluster upgrades to fail if an unrelated cluster had stale
  reconciling resources.

---
## 2026-10-27

### Announcement

The release notes for the following versions incorrectly stated that a fix for
an issue where Metrics API operation, like `kubectl top`, Horizontal Pod
Autoscaling, and Vertical Pod Autoscaling, could fail with TLS verification
errors during certificate authority (CA) rotation:

* [1.33.700-gke.71](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/release-notes#April_22_2026)
* [1.34.300-gke.59](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/release-notes#April_15_2026)
* [1.35.0-gke.525](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/release-notes#May_6_2026)

This issue is fixed in the following versions:

* 1.34.700-gke.93 and later 1.34 patch versions
* 1.35.300-gke.87 and later 1.35 patch versions
* All 1.36 and later versions

This issue is not fixed in any 1.33 release as of this writing.

To get the fix, upgrade your clusters to one of these versions.

If you can't upgrade or you use a 1.33 version, see the workaround in
[Metrics API becomes unavailable after CA rotation](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues#metrics-api-cert-mismatch).

---
## 2026-10-26

### Fixed

The [1.34.1000-gke.111 release notes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/release-notes#October_22_2026)
incorrectly omitted the following fix, which is fixed in 1.34.1000-gke.111:

* Fixed an issue where the Whereabouts IPAM garbage collector
  (`whereabouts-gc`) prematurely deleted active IP address reservations on
  secondary networks, causing
  [duplicate IP addresses to be assigned to running Pods](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues#whereabouts-gc-duplicate-ip).

---
## 2026-10-22

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.1000-gke.111 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.34.1000-gke.111 runs on Kubernetes v1.34.7-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Feature

The following features were introduced in 1.34.1000-gke.111:

* Fixed an issue in clusters using bundled BGP load balancing where control
  plane upgrades or configuration updates could cause up to 20 seconds of API
  server connection failures while a control plane node restarted. After the fix, failover to a
  healthy control plane node completes in approximately 4 seconds.
* Fixed an issue where the `NodePool` controller prematurely updated `Status.ManagedFields`
  on partial reconciliation failures, causing removed taints and labels to remain
  stranded on affected nodes.

### Fixed

The following issues were fixed in 1.34.1000-gke.111:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed `BareMetalMachine` conditions during maintenance mode transitions.
* Fixed an issue where updating control plane configurations caused multiple API
  servers to restart simultaneously, leading to transient control plane
  unavailability.

This note is missing a fix included in 1.34.1000-gke.111. See entry for [October 26, 2026](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/release-notes#October_26_2026).

---
## 2026-10-21

### Announcement

Google Distributed Cloud (software only) for bare metal 1.36.200-gke.118 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.36.200-gke.118 runs on Kubernetes v1.36.4-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Feature

The following changes were added in 1.36.200-gke.118:

* Fixed an issue in clusters using bundled BGP load balancing where control
  plane upgrades or configuration updates could cause up to 20 seconds of API
  server connection failures while a control plane node restarted. After the fix, failover to a
  healthy control plane node completes in approximately 4 seconds.
* Fixed an issue where node drain in maintenance mode did not wait for attached storage volumes to detach.

### Fixed

The following issues were fixed in 1.36.200-gke.118:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed `BareMetalMachine` conditions during maintenance mode transitions.

---
## 2026-10-13

### Announcement

Google Distributed Cloud (software only) for bare metal 1.35.600-gke.141 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.35.600-gke.141 runs on Kubernetes v1.35.8-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Fixed

The following issues were fixed in 1.35.600-gke.141:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

---
## 2026-10-12

### Announcement

Google Distributed Cloud (software only) for bare metal 1.35.600-gke.140 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.35.600-gke.140 runs on Kubernetes v1.35.8-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Fixed

The following issues were fixed in 1.35.600-gke.140:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Improved `containerd` resilience against state corruption if a node reboots
  while unpacking container images.
* Fixed an issue where the periodic configuration drift health check failed with
  a `version not supported` error while a cluster upgrade or rollback was in
  progress.
* Fixed an issue where `audit-proxy` retried audit log exports indefinitely on
  permanent errors, generating excessive audit logging traffic.
* Fixed an issue where the Kubernetes preflight health check scanned all
  namespaces in the admin cluster instead of the target cluster's namespace,
  causing cluster upgrades to fail if an unrelated cluster had stale
  reconciling resources.
* Fixed an issue where upgrading or recreating a node during maintenance mode
  could proceed before storage volumes finished detaching, resulting in orphaned
  CSI `VolumeAttachment` resources or I/O errors. After the fix, node drain
  verifies that `kubelet` unmounts all host volumes and that CSI
  `VolumeAttachment` resources detach before completing the drain.
* Fixed an issue where Certificate Authority (CA) rotation failed for
  self-managing clusters (admin, hybrid, and standalone). The failure occurs
  during the final phase of the rotation when attempting to move management
  resources back from the temporary bootstrap cluster to the self-managing
  cluster, which can leave the cluster in an unmanageable state. You must
  upgrade your clusters to version 1.35.600-gke.140 before you rotate your CAs.
* Fixed an issue where `BareMetalMachine` status conditions prematurely
  reported nodes as ready and available during maintenance mode transitions.
* Fixed an issue in clusters using bundled BGP load balancing where control
  plane upgrades or configuration updates could cause up to 20 seconds of API
  server connection failures while a control plane node restarted. After the fix, failover to a
  healthy control plane node completes in approximately 4 seconds.
* Fixed an issue where user clusters repeatedly alternated between `reconciling`
  and `running` states if the management cluster configured a different pod
  density configuration than the user cluster.

---
## 2026-10-07

### Announcement

Google Distributed Cloud (software only) for bare metal 1.36.100-gke.144 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.36.100-gke.144 runs on Kubernetes v1.36.4-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Feature

The following changes were added in 1.36.100-gke.144:

* Extended the validity period for new certificates generated for
  GKE Identity Service from 5 years to 10 years.
* Fixed an issue in clusters using bundled BGP load balancing where control
  plane upgrades or configuration updates could cause up to 20 seconds of API
  server connection failures while a control plane node restarted. After the fix, failover to a
  healthy control plane node completes in approximately 4 seconds.
* Fixed an issue where node drain in maintenance mode did not wait for attached storage volumes to detach.
* Added support in `bgpadvertiser` for advertising IPv6 addresses in addition
  to IPv4 addresses for bundled BGP control plane load balancing.

### Fixed

The following issues were fixed in 1.36.100-gke.144:

* Link to [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities)
  for the list of security vulnerabilities addressed in this release.
* Fixed an issue where user clusters repeatedly alternated between `reconciling`
  and `running` states if the management cluster had a different pod
  density configuration than the user cluster.
* Updated `etcd` to `v3.5.33-0-gke.3` to address security vulnerabilities
  CVE-2026-46595 and CVE-2026-39821.
* Fixed an issue where updating control plane configurations could cause
  transient Kubernetes API server downtime. After the fix, the update process
  strictly verifies that each API server is healthy before restarting subsequent
  control plane nodes.
* Fixed an issue where deleting a cluster could stall indefinitely in the
  `terminating` state due to orphaned machine resources.
* Fixed an issue where worker node pool creation could stall during
  provisioning in environments with strict network firewall policies. The node
  pool controller no longer waits for all inventory machines to be ready before
  declaring the node pool, eliminating a provisioning deadlock.
* Fixed an issue where `BareMetalMachine` status conditions prematurely
  reported nodes as ready and available during maintenance mode transitions.

---
## 2026-09-23

### Announcement

Google Distributed Cloud (software only) for bare metal 1.35.500-gke.142 is available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.35.500-gke.142 runs on Kubernetes v1.35.8-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Fixed

The following issues were fixed in 1.35.500-gke.142:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where node drain in maintenance mode did not wait for attached storage volumes to detach.
* Fixed `BareMetalMachine` conditions during maintenance mode transitions.
* Fixed a reconciliation loop issue in `metrics-server` by checking the
  ConfigMap on the target cluster.
* Fixed an issue where the status for `Ingress` resources didn't update when
  using bundled ingress.
* Updated `etcd` to `v3.5.33-0-gke.3` to address security vulnerabilities
  CVE-2026-46595 and CVE-2026-39821.
* Fixed an issue where deleting a cluster stalled indefinitely because node pool
  controllers recreated machine resources during deletion.
* Fixed an issue where updating control plane configurations caused multiple API
  servers to restart simultaneously, leading to transient control plane
  unavailability.
* Fixed an issue where creating a worker node pool stalled indefinitely while
  waiting for node machines in the pool to become ready.

---
## 2026-09-17

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.900-gke.135 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.34.900-gke.135 runs on Kubernetes v1.34.7-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Fixed

The following issues were fixed in 1.34.900-gke.135:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where the status for `Ingress` resources was not updated when
  using bundled Ingress.
* Fixed an issue where user clusters repeatedly alternated between `reconciling`
  and `running` states if the management cluster had a different pod
  density configuration than the user cluster.
* Updated `etcd` to `v3.5.33-0-gke.3` to address security vulnerabilities
  CVE-2026-46595 and CVE-2026-39821.
* Fixed an issue where deleting a cluster could get stuck because the node pool
  controller attempted to recreate machine resources while cluster deletion was in
  progress.

---
## 2026-09-15

### Announcement

Google Distributed Cloud (software only) for bare metal 1.33.1200-gke.83 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.33.1200-gke.83 runs on Kubernetes v1.33.11-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Fixed

The following issues were fixed in 1.33.1200-gke.83:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

---
## 2026-08-25

### Announcement

Google Distributed Cloud (software only) for bare metal 1.36.0-gke.532 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.36.0-gke.532 runs on Kubernetes v1.36.0-gke.2800.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Feature

Google Distributed Cloud (software only) for bare metal includes the following feature
enhancements:

* Upgraded the Ansible version to 2.18. This version requires Python 3.8+ on
  target nodes. Because RHEL 8 defaults to Python 3.6, you must have
  Python 3.9 installed on nodes using RHEL 8.10. RHEL 8.8 is no
  longer supported.
* Updated the Kubernetes version to 1.36.
* Upgraded containerd from 2.1 to 2.2
* Containerd is required for new cluster installations and cluster migrations
  to Node Agent mode.
* Added support for the layer 4 gateway controller.
* `bmctl backup cluster` in Node Agent mode requires at least 12 GB of free
  space in `/tmp` on the admin workstation and all target nodes to buffer backup
  archives. You can configure a custom temporary directory by setting `TMPDIR`.
* If you use Node Agent and receive an error that creating the backup fails to
  create an archive file, you might need 12 GBs of free space in the `/tmp`
  directory on the admin node and all target nodes. For more information,
  see [Can't create a backup for a Node Agent node](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/bmctl-backup-restore.md#cant-create-na-backup%7D) .
* Removed the deprecated `anthos-metadata-agent` component that
  `kubestore-collector` replaced.
* Removed the deprecated `csi-snapshot-validation-webhook` component.
  Upstream Kubernetes validation is now handled natively via Common
  Expression Language (CEL) rules within the deployed Custom Resource
  Definitions (CRDs). For more information, see [Volume snapshots](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/volume-snapshots).
* Vertical pod autoscaling is generally available. For more information, see
  [Configure vertical Pod autoscaling](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/verticalpodautoscale)
* Unified registry mirror and private registry update behavior across all
  cluster types while preserving configurations.

### Fixed

The following issues were fixed in 1.36.0-gke.532:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where CA certificate secrets with identical names across
  different namespaces stalled cluster upgrades. In this release, the system
  automatically prepends the target namespace prefix to all the CA certificate
  secret names when forwarding them to the destination namespace. The prefix
  makes sure each CA certificate secret name is unique so the
  upgrade doesn't stall.
* Fixed an issue where Certificate Authority (CA) rotation failed for
  self-managing clusters (admin, hybrid, and standalone). The failure occurs
  during the final phase of the rotation when attempting to move management
  resources back from the temporary bootstrap cluster to the self-managing
  cluster, which can leave the cluster in an unmanageable state. You must
  upgrade your clusters to version 1.33.1000-gke.59 before you rotate your CAs.
* Fixed an issue where the status for `Ingress` resources didn't update when
  using bundled ingress.
* Fixed an issue where rolling back a node pool failed because stale Cluster API
  (CAPI) bootstrap secrets retained deprecated `kubelet` flags.
* Updated `cluster-proportional-autoscaler` to address security vulnerabilities.
* Fixed an issue where `etcd-events` installation entered an infinite retry loop
  during machine initialization due to incomplete cleanup of the data directory
  after a learner promotion failure.
* Fixed an issue where the `NodePool` controller prematurely updated `Status.ManagedFields`
  on partial reconciliation failures, causing removed taints and labels to remain
  stranded on affected nodes.
* Fixed an issue where recreating a user cluster using a previously used name
  caused cluster provisioning to stall indefinitely in the `PROVISIONING` state
  because of a missing `k8s-health-check` Service account.
* Fixed an issue where restarting `kube-apiserver` during etcd encryption
  updates abruptly terminates the container, causing stale service endpoints
  and transient connection failures for in-cluster workloads.
* Fixed an issue where the installer stalled for three minutes per control
  plane node during certificate rotation or etcd encryption updates because of
  an incorrect `kube-apiserver` container termination check.

---
## 2026-08-19

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.800-gke.90 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.34.800-gke.90 runs on Kubernetes v1.34.7-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Fixed

The following issues were fixed in 1.34.800-gke.90:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Removed `csi-snapshot-validation-webhook`, the [Snapshot validation webhook](https://kubernetes-csi.github.io/docs/snapshot-validation-webhook.html#description) component.

---
## 2026-08-11

### Announcement

Google Distributed Cloud (software only) for bare metal 1.35.400-gke.81 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.35.400-gke.81 runs on Kubernetes v1.35.3-gke.400.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Fixed

The following issues were fixed in 1.35.400-gke.81:

* Link to [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities) for the list of security vulnerabilities addressed in this release.

---
## 2026-08-04

### Announcement

Google Distributed Cloud (software only) for bare metal 1.33.1100-gke.72 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.33.1100-gke.72 runs on Kubernetes v1.33.11-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Feature

The following changes were added in 1.33.1100-gke.72:

* Removed the deprecated `csi-snapshot-validation-webhook` component.
  Upstream Kubernetes validation is now handled natively via Common
  Expression Language (CEL) rules within the deployed Custom Resource
  Definitions (CRDs). For more information, see [Volume snapshots](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/volume-snapshots).

### Fixed

The following issues were fixed in 1.33.1100-gke.72:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

---
## 2026-07-24

### Fixed

A release note published on [May 6, 2025](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/release-notes#May_06_2025) stated that each Keepalived instance
virtual router redundancy protocol (VRRP) configuration is configured with a
`nopreempt` flag to avoid elections when a non-master instance is restarted.

The `nopreempt` flag was removed in release 1.32.200 and later. For more
information, see [Control plane VIP isn't moved when HAProxy is unavailable](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues#keepalived-config-issue).

---
## 2026-07-22

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.700-gke.93 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.34.700-gke.93 runs on Kubernetes v1.34.7-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Feature

The following change was added in 1.34.700-gke.93:

* Removed the deprecated `csi-snapshot-validation-webhook` component. Upstream Kubernetes validation is now handled natively via Common Expression Language (CEL) rules within the deployed Custom Resource Definitions (CRDs). For more information, see [Volume snapshots](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/volume-snapshots).

### Fixed

The following issues were fixed in 1.34.700-gke.93:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

---
## 2026-07-20

### Announcement

Google Distributed Cloud (software only) for bare metal 1.35.300-gke.87 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.35.300-gke.87 runs on Kubernetes v1.35.3-gke.400.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Feature

The following change was added in 1.35.300-gke.87:

* Removed the deprecated `csi-snapshot-validation-webhook` component. Upstream Kubernetes validation is now handled natively via Common Expression Language (CEL) rules within the deployed Custom Resource Definitions (CRDs). For more information, see [Volume snapshots](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/volume-snapshots).

### Fixed

The following issues were fixed in 1.35.300-gke.87:

* Link to [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities) for the list of security vulnerabilities addressed in this release.

---
## 2026-07-10

### Announcement

Google Distributed Cloud (software only) for bare metal 1.33.1000-gke.59 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.33.1000-gke.59 runs on Kubernetes v1.33.11-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the listing of our
previously-qualified [storage partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage).

### Fixed

The following issues were fixed in 1.33.1000-gke.59:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where Certificate Authority (CA) rotation failed for
  self-managing clusters (admin, hybrid, and standalone). The failure occurs
  during the final phase of the rotation when attempting to move management
  resources back from the temporary bootstrap cluster to the self-managing
  cluster, which can leave the cluster in an unmanageable state. You must
  upgrade your clusters to version 1.33.1000-gke.59 before you rotate your CAs.
  Running a CA rotation on self-managing clusters in versions prior to
  1.33.1000-gke.59 triggers this issue and can disrupt your ability to manage
  the cluster.

---
## 2026-06-24

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.600-gke.53 is available. To upgrade, see [Upgrade clusters](how-to/upgrade). Runs on Kubernetes v1.34.7-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become available for installations or upgrades with the GKE On-Prem API clients: the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready storage partners document to make sure the storage vendor has already passed the qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.34.600-gke.53:

* Link to [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities) for the list of security vulnerabilities addressed in this release.
* Fixed an issue where Certificate Authority (CA) rotation failed for
  self-managing clusters (admin, hybrid, and standalone). The failure occurs
  during the final phase of the rotation when attempting to move management
  resources back from the temporary bootstrap cluster to the self-managing
  cluster, which can leave the cluster in an unmanageable state. You must
  upgrade your clusters to version 1.34.600-gke.53 before you rotate your CAs.
  Running a CA rotation on self-managing clusters in versions prior to
  1.34.600-gke.53 triggers this issue and can disrupt your ability to manage
  the cluster.
* Fixed an issue where a transient or partial failure during node pool updates
  could cause node taints or labels to become permanently stuck (stranded) on
  worker nodes, even after you removed them from the NodePool custom resource
  specification.

---
## 2026-06-16

### Announcement

Google Distributed Cloud (software only) for bare metal 1.35.200-gke.66 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.35.200-gke.66 runs on Kubernetes v1.35.3-gke.400.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.35.200-gke.66:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where a transient or partial failure during node pool updates
  could cause node taints or labels to become permanently stuck (stranded) on
  worker nodes, even after you removed them from the NodePool custom resource
  specification.
* Fixed an issue where, during the machine initialization phase, the
  `etcd-events` pod read the stale data directory when it started
  and attempted to reuse the old member ID to rejoin the cluster instead of the
  new one. Trying to use the old member ID to rejoin the cluster resulted in an
  infinite retry loop and caused the cluster to reject the connection. The fix
  ensures the `/var/lib/etcd-events` directory is
  cleared upon failure, and adds retry logic to `kubeadm-reset` to improve resiliency against transient API errors.
* Fixed an issue where, when enabling or updating etcd encryption, the API
  server was terminated abruptly, causing transient connection timeouts or
  failures for in-cluster workloads for up to five minutes.
* Fixed an issue where, during control plane certificate rotation or etcd
  encryption updates, the installer stalled for three minutes per control plane node
  while waiting for the local API server to restart, causing nodes to temporarily
  report an Unknown status and triggering transient routing disruptions (such as
  503 Service Unavailable or ImagePullBackOff errors) for workloads scheduled on
  those nodes.

---
## 2026-06-05

### Announcement

Google Distributed Cloud (software only) for bare metal 1.33.900-gke.90 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.33.900-gke.90 runs on Kubernetes v1.33.11-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.33.900-gke.90:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where a transient or partial failure during node pool updates
  could cause node taints or labels to become permanently stuck (stranded) on
  worker nodes, even after you removed them from the NodePool custom resource
  specification.
* Fixed an issue where, if a new control plane node failed to join a cluster
  during bootstrapping or scaling (associated with installer Ansible runner job
  failures), orphaned etcd memberships were not cleaned up, causing the existing
  control plane's API server to restart repeatedly (flap) and blocking subsequent
  retry attempts.
* Fixed an issue where, during control plane certificate rotation or etcd
  encryption updates, the installer stalled for three minutes per control plane
  node while waiting for the local API server to restart, causing nodes to
  temporarily report an Unknown status and triggering transient routing
  disruptions (such as 503 Service Unavailable or ImagePullBackOff errors) for
  workloads scheduled on those nodes.
* Fixed an issue where, when enabling or updating etcd encryption, the API
  server was terminated abruptly, causing transient connection timeouts or
  failures for in-cluster workloads for up to five minutes.
* Fixed an issue where, when recreating a user cluster with a previously used
  name (which commonly occurs during Terraform deployments or manual
  reinstalls), cluster provisioning stalled indefinitely in the provisioning
  state due to a missing k8s-health-check service account. The installer
  ensures that the service account is created, eliminating the need to manually
  create the service account as a workaround.

---
## 2026-05-27

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.500-gke.108 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.34.500-gke.108 runs on Kubernetes v1.34.7-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.34.500-gke.108:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where, if a new control plane node failed to join a cluster
  during bootstrapping or scaling (associated with installer Ansible runner job
  failures), orphaned etcd memberships were not cleaned up, causing the existing
  control plane's API server to restart repeatedly (flap) and blocking subsequent
  retry attempts.
* Fixed an issue where, during control plane certificate rotation or etcd
  encryption updates, the installer stalled for three minutes per control plane node
  while waiting for the local API server to restart, causing nodes to temporarily
  report an Unknown status and triggering transient routing disruptions (such as
  503 Service Unavailable or ImagePullBackOff errors) for workloads scheduled on
  those nodes.
* Fixed an issue where, when enabling or updating etcd encryption, the API
  server was terminated abruptly, causing transient connection timeouts or
  failures for in-cluster workloads for up to five minutes.
* Fixed an issue where, when recreating a user cluster with a previously used
  name (which commonly occurs during Terraform deployments or manual
  reinstalls), cluster provisioning stalled indefinitely in the provisioning
  state due to a missing k8s-health-check service account. The installer
  ensures that the service account is created, eliminating the need to manually
  create the service account as a workaround.

---
## 2026-05-21

### Announcement

Google Distributed Cloud (software only) for bare metal 1.35.100-gke.72 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.35.100-gke.72 runs on Kubernetes v1.35.3-gke.400.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.35.100-gke.72:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

---
## 2026-05-18

### Announcement

Google Distributed Cloud (software only) for bare metal 1.33.800-gke.75 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.33.800-gke.75 runs on Kubernetes v1.33.11-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.33.800-gke.75:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

---
## 2026-05-11

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.400-gke.88 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.34.400-gke.88 runs on Kubernetes v1.34.6-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Announcement

The following features were added in 1.34.400-gke.88:

* Added a periodic health check to detect stale mounts of Secrets and
  ConfigMaps on pods. This helps identify rare scenarios where nodes serve
  outdated secret data after a rotation, which can lead to authentication
  failures. Currently enabled for GKE Identity Service pods, the check
  runs on each node and compares the locally cached volume content with the
  live data from the API server, reporting a mismatch only after a 5-minute
  grace period to allow for normal update delays.

### Fixed

The following issues were fixed in 1.34.400-gke.88:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where, during the machine initialization phase, the
  `etcd-events` pod read the stale data directory when it started
  and attempted to reuse the old member ID to rejoin the cluster instead of the
  new one. Trying to use the old member ID to rejoin the cluster resulted in an
  infinite retry loop and caused the cluster to reject the connection. The fix
  ensures the `/var/lib/etcd-events` directory is
  cleared upon failure, and adds retry logic to `kubeadm-reset` to improve resiliency against transient API errors.
* Fixed an issue where concurrent tasks on the same node failed when
  `containerd` restarts. After the fix, tasks are locked and run
  sequentially to ensure each task completes successfully before the next
  begins. Each lock is held for up to 20 minutes or until the task reaches
  success or failure. To bypass this safety mechanism, you can run tasks
  concurrently by adding `baremetal.cluster.gke.io/concurrent-machine-update: "true"`
  to your cluster.
* Fixed an issue where node upgrades could hang indefinitely and bypass the
  20-minute maintenance timeout. This issue occurred when a node contained
  completed pods within a namespace that was in a `Terminating`
  state. Because the Kubernetes Eviction API rejects operations in terminating
  namespaces, the cluster controller entered an infinite retry loop. The fix
  updates the drain process to skip eviction for pods in terminal phases,
  allowing the upgrade to proceed normally.

---
## 2026-05-06

### Announcement

Google Distributed Cloud (software only) for bare metal 1.35.0-gke.525 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.35.0-gke.525 runs on Kubernetes v1.35.2-gke.300.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Announcement

The following features were added in 1.35.0-gke.525:

* Platform update to Kubernetes 1.35: This release updates the underlying Kubernetes version to 1.35.

  This release requires the use of `cgroupsv2`. Using `cgroupsv1` is no longer supported and cluster creation or upgrades will fail. A preflight check will actively block the operation if `cgroupsv1` is detected.
  + For customers using Red Hat Enterprise Linux (RHEL) 7 or 8, which default to `cgroupsv1`, you must manually configure your operating system to enable `cgroupsv2` before upgrading. For instructions, see the Red Hat knowledge base article on [enabling cgroup v2](https://access.redhat.com/articles/3735611).
  + For more information on migrating to `cgroupsv2`, see the Kubernetes documentation on [migrating to cgroupv2](https://kubernetes.io/docs/concepts/architecture/cgroups/#migrating-cgroupv2).
  + This release upgrades the container runtime, containerd, from version 2.0 to 2.1.
* Added a periodic health check to detect stale secret and ConfigMap mounts on
  Google Kubernetes Engine pods. To account for normal propagation delays, a
  content mismatch is only reported as an error if the data remains stale for
  more than 5 minutes.
* Upgraded the Ansible version to 2.18. This version requires
  Python 3.9 on target nodes. For customers using Red Hat Enterprise Linux,
  version 8.10 or later is required because the default Python version in
  earlier Red Hat 8 releases (Python 3.6) is not supported by Ansible 2.18.
* You can use the header section of the cluster configuration file to
  specify registry mirrors for your clusters. This simplifies the management of
  registry mirrors and provides a more consistent configuration experience. For
  instructions on how to update or remove these settings, see the [Registry
  Mirror documentation](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/registry-mirror#header_section).
* **Preview** Added support for EgressDSCP tagging. With this feature, you can
  mark IP headers with specific Differentiated Services Code Point (DSCP)
  values on packets leaving the cluster to prioritize network traffic. To use
  this feature, you must set `preview.baremetal.cluster.gke.io/traffic-selector:`
  to `enable` in your cluster configuration and manage traffic selection using
  the `EgressDSCP` and `TrafficSelector` custom resources. For more information,
  see [Configure EgressDSCP tagging](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/configure-egress-dscp-tagging).
* `bmctl` prints the Operation ID and OperationType to the console after
  cluster installation and upgrade operations.

### Fixed

The following issues were fixed in 1.35.0-gke.525:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where node upgrades could hang indefinitely and bypass the
  20-minute maintenance timeout. This issue occurred when a node contained
  completed pods within a namespace that was in a `Terminating` state. Because
  the Kubernetes Eviction API rejects operations in terminating namespaces, the
  cluster controller entered an infinite retry loop. The fix updates the drain
  process to skip eviction for pods in terminal phases, allowing the upgrade to
  proceed normally.
* Fixed an issue where concurrent tasks on the same node failed when containerd
  restarts. After the fix, tasks are locked and run sequentially to ensure each
  task completes successfully before the next begins. Each lock is held for up
  to 20 minutes or until the task reaches success or failure.
  To bypass this safety mechanismrun and run tasks concurrently, add the
  following annotation to your cluster:
  `baremetal.cluster.gke.io/concurrent-machine-update: "true"`.
* Fixed an issue where Metrics API operations—including `kubectl top`,
  Horizontal Pod Autoscaling, and Vertical Pod Autoscaling could
  fail with TLS verification errors during certificate authority rotation. This
  occurred because the leaf certificate was not immediately renewed when the
  certificate authority was rotated, causing a temporary mismatch between the
  trusted certificate authority bundle and the certificate presented by the
  metrics server.
* Fixed an issue where Cluster CA rotation could hang indefinitely on
  self-managed clusters, with the bmctl command hanging at the "Trust CA Bundle
  completed in 0/X machines" stage. This occurred due to a state deadlock
  during the resource pivot operation (moving resources between management and
  bootstrap clusters). This fix resolves the deadlock, eliminating the need to
  manually update cluster fields or remove lock ConfigMaps to recover.
* Fixed an issue where temporary API server connectivity failures (such as
  network timeouts) caused the system to unnecessarily re-register and redeploy
  the GKE Connect agent. This fix prevents these temporary errors from
  resetting manual or system-applied customizations to the agent deployment,
  improving cluster stability.
* Fixed an issue where bmctl could fail to capture the full log for
  long-running operations, resulting in empty or incomplete job logs in the
  workspace. This occurred because a strict internal timeout stopped log
  streaming prematurely. The fix ensures that log streaming continues for the
  full duration of the operation's pod lifecycle.
* Fixed an issue in the monitoring component of the cluster operator where
  delete operations could cause the operator to crash if the resource had no
  annotations. The fix ensures the system properly handles resources with empty
  annotation maps, preventing the crash.
* Fixed an issue where the anet-operator could be scheduled to an unreachable
  node and become stuck in a Pending state, eventually causing networking to
  fail. This occurred due to overly permissive scheduling rules. The fix
  restricts scheduling to prevent the operator from running on unreachable nodes
  and explicitly places it on control plane nodes to ensure reliability.

---
## 2026-04-23

### Announcement

Google Distributed Cloud (software only) for bare metal 1.32.1100-gke.84 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.32.1100-gke.84 runs on Kubernetes v1.32.13-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Announcement

The following features were added in 1.32.1100-gke.84:

* Added a periodic health check to detect stale mounts of Secrets and
  ConfigMaps on pods. This helps identify rare scenarios where nodes serve
  outdated secret data after a rotation, which can lead to authentication
  failures. Currently enabled for GKE Identity Service pods, the check
  runs on each node and compares the locally cached volume content with the
  live data from the API server, reporting a mismatch only after a 5-minute
  grace period to allow for normal update delays.

### Fixed

The following issues were fixed in 1.32.1100-gke.84:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where node upgrades could hang indefinitely and bypass the
  20-minute maintenance timeout. This issue occurred when a node contained
  completed pods within a namespace that was in a `Terminating` state. Because
  the Kubernetes Eviction API rejects operations in terminating namespaces, the
  cluster controller entered an infinite retry loop. The fix updates the drain
  process to skip eviction for pods in terminal phases, allowing the upgrade to
  proceed normally.
* Fixed an issue where, during the machine initialization phase, the
  `etcd-events` pod read the stale data directory when it started and attempted
  to reuse the old member ID to rejoin the cluster instead of the new one.
  Trying to use the old member ID to rejoin the cluster resulted in an
  infinite retry loop and caused the cluster to reject the connection. The fix
  ensures the `/var/lib/etcd-events` directory is
  cleared upon failure, and adds retry logic to `kubeadm-reset` to improve
  resiliency against transient API errors.
* Fixed an issue where concurrent tasks on the same node failed when `containerd`
  restarts. After the fix, tasks are locked and run sequentially to ensure each
  task completes successfully before the next begins. Each lock is held for up
  to 20 minutes or until the task reaches success or failure.
  To bypass this safety mechanismrun and run tasks concurrently, add the
  following annotation to your cluster: `baremetal.cluster.gke.io/
  concurrent-machine-update: "true"`.
* Fixed an issue on clusters running Kubernetes 1.31 and later where running
  `kubeadm-reset` during an upgrade or reset could crash and enter an infinite
  retry loop, blocking the operation. This occurred because the tool failed to
  read cluster configuration on newer Kubernetes versions.

---
## 2026-04-22

### Announcement

Google Distributed Cloud (software only) for bare metal 1.33.700-gke.71 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.33.700-gke.71 runs on Kubernetes v1.33.5-gke.2200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Announcement

The following features were added in 1.33.700-gke.71:

A health check was added to detect when secrets or config maps mounted in pods become "stale," or out-of-sync with the Kubernetes API server. This feature addresses scenarios where the Kubelet's local cache fails to update with the latest versions of configuration data. The check performs the following actions:

* Iterates through all running pods on the node to verify their mounts.
* Compares the local data in the Kubelet's atomic update symlink structure
  against the live objects and update timestamps in the API server.
* Uses a 5-minute threshold to prevent false positives caused by normal
  propagation delays. A mismatch is only reported as an error if the staleness
  persists for more than 5 minutes.

### Fixed

The following issues were fixed in 1.33.700-gke.71:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Fixed an issue where concurrent tasks on the same node failed when `containerd`
  restarts. After the fix, tasks are locked and run sequentially to ensure each
  task completes successfully before the next begins. Each lock is held for up
  to 20 minutes or until the task reaches success or failure.
  To bypass this safety mechanismrun and run tasks concurrently, add the
  following annotation to your cluster: `baremetal.cluster.gke.io/concurrent-machine-update: "true"`.
* Fixed an issue where, during the machine initialization phase, the
  `etcd-events` pod read the stale data directory when it started and attempted
  to reuse the old member ID to rejoin the cluster instead of the new one.
  Trying to use the old member ID to rejoin the cluster resulted in an
  infinite retry loop and caused the cluster to reject the connection. The fix
  ensures that the system clears the `/var/lib/etcd-events` directory upon
  failure, and adds retry logic to `kubeadm-reset` to improve
  resiliency against transient API errors.
* Fixed an issue where node upgrades could hang indefinitely and bypass the
  20-minute maintenance timeout. This issue occurred when a node contained
  completed pods within a namespace that was in a `Terminating` state. Because
  the Kubernetes Eviction API rejects operations in terminating namespaces, the
  cluster controller entered an infinite retry loop. The fix updates the drain
  process to skip eviction for pods in terminal phases, allowing the upgrade to
  proceed normally.
* Fixed an issue where Metrics API operations—including `kubectl top`,
  Horizontal Pod Autoscaling, and Vertical Pod Autoscaling could
  fail with TLS verification errors during certificate authority rotation. This
  occurred because the leaf certificate was not immediately renewed when the
  certificate authority was rotated, causing a temporary mismatch between the
  trusted certificate authority bundle and the certificate presented by the
  metrics server.

---
## 2026-04-15

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.300-gke.59 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.34.300-gke.59 runs on Kubernetes v1.34.3-gke.400.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.34.300-gke.59:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities)
* Cluster and node pool failures are now surfaced in the `RecentFailures` field
  in the cluster status. This change provides a centralized location for viewing
  errors from both worker node pools and control plane nodes, improving the
  troubleshooting and debugging experience.
* Fixed an issue where Metrics API operations—including
  `kubectl top`, Horizontal Pod Autoscaling (HPA), and Vertical Pod Autoscaling
  (VPA)—could fail with TLS verification errors during CA rotation.

---
## 2026-03-27

### Fixed

The following issues were fixed in 1.32.1000-gke.57:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).
* Cluster and node pool failures are now surfaced in the `RecentFailures` field
  in the cluster status. This change provides a centralized location for viewing
  errors from both worker node pools and control plane nodes, improving the
  troubleshooting and debugging experience.
* Fixed an issue where Metrics API operations—including
  `kubectl top`, Horizontal Pod Autoscaling (HPA), and Vertical Pod Autoscaling
  (VPA)—could fail with TLS verification errors during CA rotation.
* Resolved an issue where Certificate Authority (CA) rotation became stuck
  on self-managed clusters (admin, hybrid, or standalone). This fix resolves an
  internal resource synchronization error that previously prevented the rotation
  process from completing successfully.

### Announcement

Google Distributed Cloud (software only) for bare metal 1.32.1000-gke.57 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.32.1000-gke.57 runs on Kubernetes v1.32.13-gke.1000.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

---
## 2026-03-23

### Announcement

Google Distributed Cloud (software only) for bare metal 1.33.600-gke.39 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.33.600-gke.39 runs on Kubernetes v1.33.5-gke.2200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.33.600-gke.39:

* Resolved an issue where Certificate Authority (CA) rotation became stuck
  on self-managed clusters (admin, hybrid, or standalone). This fix resolves an
  internal resource synchronization error that previously prevented the rotation
  process from completing successfully.
* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

---
## 2026-03-18

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.200-gke.68 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.34.200-gke.68 runs on Kubernetes v1.34.3-gke.400.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.34.200-gke.68:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

---
## 2026-03-05

### Announcement

Google Distributed Cloud (software only) for bare metal 1.32.900-gke.60 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.32.900-gke.60 runs on Kubernetes v1.32.11-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.32.900-gke.60:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/version-history).

---
## 2026-03-03

### Announcement

Google Distributed Cloud (software only) for bare metal 1.33.500-gke.63 is now available for
download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal
1.33.500-gke.63 runs on Kubernetes v1.33.5-gke.2200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Announcement

In Google Distributed Cloud (software only) for bare metal versions 1.33.0 and later,
`bmctl` operations can fail to stream logs from pods to the local workspace,
causing empty or incomplete logs in `bmctl-workspace/{CLUSTER NAME}/log directory`.

This issue occurred because a recent Kubernetes library upgrade introduced a
required context parameter for pod log streaming. The bmctl tool was
incorrectly passing a context with a 10-second timeout, causing the log streamer
to terminate prematurely for pods with long lifecycles, such as Ansible runner
jobs.

This issue is resolved in the following versions:

* 1.33.500 and later
* 1.34.100 and later
* 1.35.0 and later

If you use an affected version and require the logs for a failed or ongoing
operation, check logs using `kubectl`. If the cluster is accessible, you can
manually retrieve logs directly from the relevant pods using the `kubectl logs`
command.

It is recommended to upgrade to a fixed version to ensure that all `bmctl`
operation logs are correctly captured in your local workspace for troubleshooting
and auditing purposes

### Security

The following issues were fixed in 1.33.500-gke.63:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/version-history).

---
## 2026-02-13

### Announcement

Google Distributed Cloud (software only) for bare metal 1.34.100-gke.93 is now available for
download. To upgrade, see Upgrade clusters. Google Distributed Cloud for bare metal
1.34.100-gke.93 runs on Kubernetes v1.34.1-gke.4700.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed the
qualification for this release of Google Distributed Cloud for bare metal.

### Feature

The following feature was added in 1.34.100-gke.93:

The `spec.taints` field in the `NodePoolClaim` resource is mutable. You can
add or remove taints on existing node pools without recreating the
`NodePoolClaim`. You can use this field to manage GPU nodes.

---
## 2026-02-05

### Announcement

Google Distributed Cloud (software only) for bare metal 1.32.800-gke.126 is now
available for download. To upgrade, see [Upgrade clusters](how-to/upgrade).
Google Distributed Cloud for bare metal 1.32.800-gke.126 runs on Kubernetes
v1.32.11-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed
the qualification for this release of Google Distributed Cloud for bare metal.

---
## 2026-02-04

### Announcement

Google Distributed Cloud (software only) for bare metal 1.33.400-gke.113 is now
available for download. To upgrade, see [Upgrade clusters](how-to/upgrade). Google Distributed Cloud for
bare metal 1.33.400-gke.113 runs on Kubernetes v1.33.5-gke.1900.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the GKE On-Prem API clients: the
Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the Google Distributed Cloud-ready
storage partners document to make sure the storage vendor has already passed
the qualification for this release of Google Distributed Cloud for bare metal.

---
## 2026-01-30

### Security

Multiple security vulnerabilities have been identified in the OpenSSL library.
The most significant finding is CVE-2025-15467, a critical vulnerability that
might allow for remote code execution (RCE) or denial of service (DoS) attacks
via network-based vectors.

For more details, see the [GCP-2026-006 security bulletin](https://docs.cloud.google.com/kubernetes-engine/security-bulletins#gcp-2026-006-gdcbm).

---
## 2026-01-16

### Change

Updated the [multiple network interfaces for Pods](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/multi-nic)
and [bundled load balancing with BGP](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/lb-bundled-bgp)
features to support admin clusters for version 1.34 or higher. Admin cluster
support for these features has also been added to the GKE On-Prem API, so you
can specify these features with clients like [Terraform](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/gkeonprem_bare_metal_admin_cluster).

---
## 2026-01-08

### Announcement

Google Distributed Cloud for bare metal 1.31.1200-gke.60 is now available for
[download](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To
upgrade, see [Upgrade
clusters](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Distributed Cloud for bare metal 1.31.1200-gke.60 runs on
Kubernetes v1.31.13-gke.1100.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage) document
to make sure the storage vendor has already passed the qualification for this
release of Distributed Cloud for bare metal.

---
## 2025-12-11

### Announcement

Google Distributed Cloud for bare metal 1.34.0-gke.566 is now available for
[download](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To
upgrade, see [Upgrade
clusters](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Distributed Cloud for bare metal 1.34.0-gke.566 runs on
Kubernetes v1.34.1-gke.2900.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage) document
to make sure the storage vendor has already passed the qualification for this
release of Distributed Cloud for bare metal.

### Feature

The following features were added in 1.34.0-gke.566:

* **Preview**: Vertical Pod autoscaling can now be configured to use your
  Prometheus instance as a persistent history provider for long-term CPU and
  memory usage data.
* **Preview**: Added support for horizontal Pod autoscaling that uses custom
  metrics from your Prometheus server to scale your applications, eliminating
  the operational burden of manually deploying and managing the adapter, its
  configuration, and RBAC. The automated solution handles the entire
  lifecycle, making it simpler to scale applications based on the metrics that
  matter most to your business.
* **Preview**: Added support for fast failover for the egress NAT gateway
  running in high availability. This feature improves both the reliability and
  throughput of egress traffic.
* **GA**: Added support for skip minor version cluster upgrades. You can
  directly upgrade your cluster control plane nodes (and entire cluster if
  worker node pools aren't pinned at a lower version) to two minor versions
  above the current version. Added the [`bmctl upgrade
  intermediate-version`](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/reference/bmctl#upgrade_intermediate-version)
  command to print the intermediate version for a skip minor version upgrade.
* **Preview**: Added support for advanced networking features on admin
  clusters. This capability lets you specify [multiple network interfaces for
  Pods](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/multi-nic)
  and lets you use [bundled load balancing with BGP](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/%0A%20docs/how-to/lb-bundled-bgp) on your version 1.34 or higher admin clusters.

  This note is incorrect; see entry for [January 16, 2026](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/release-notes#January_16_2026).

### Change

The following functional changes were made in 1.34.0-gke.566:

* Enabled Ansible SSH pipelining by default to improve performance. This can
  be disabled by adding the annotation
  `preview.baremetal.cluster.gke.io/ansible-ssh-pipelining: "disable"` to the
  Cluster custom resource.
* During cluster creation and update operations, NodePools validate IP address
  uniqueness against all existing underlay Nodes, regardless of status. Node
  deprovisioning is blocked until the associated Kubernetes Node is deleted,
  unless the `node-deletion-timeout-seconds` annotation is present on the
  cluster.
* Upgraded containerd from 1.7 to 2.0.
* Registry mirror configuration information has been migrated to the
  `hosts.toml` containerd config file.
* Upgrade preflight checks now validate PodDisruptionBudgets.
* GKE Identity Service has been migrated from a Deployment to a DaemonSet for
  improved reliability on control plane nodes.
* Added support for Red Hat Enterprise Linux 9.6.
* Removed support for Red Hat Enterprise Linux 9.2 as it is beyond the [Red
  Hat support
  window](https://access.redhat.com/support/policy/updates/errata#RHEL8_and_9_Life_Cycle).
* Added support for the 6.14 kernel package is supported for use with Ubuntu
  24.04 LTS.

### Fixed

The following issues were fixed in 1.34.0-gke.566:

* Updated the `bmctl restore` command so that it restores the Node Problem
  Detector systemd Service for admin clusters.
* Fixed the `etcd-cleanup` job timeout issue caused by the use of incorrect
  certificates.
* Fixed an issue where the cluster restore process leaves the Kubelet
  certificate files as regular files instead of symbolic links, preventing
  certificate rotation.

### Issue

For information about the latest known issues, see [Google Distributed Cloud for
bare metal known
issues](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

---
## 2025-12-05

### Issue

For information about the latest known issues, see [Google Distributed Cloud for
bare metal known
issues](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

### Fixed

The following issues were fixed in 1.33.300-gke.60:

* Fixed vulnerabilities listed in [Vulnerability
  fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Announcement

Google Distributed Cloud for bare metal 1.33.300-gke.60 is now available for
[download](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To
upgrade, see [Upgrade
clusters](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Distributed Cloud for bare metal 1.33.300-gke.60 runs on
Kubernetes v1.33.5-gke.900.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage) document
to make sure the storage vendor has already passed the qualification for this
release of Distributed Cloud for bare metal.

---
## 2025-12-02

### Issue

For information about the latest known issues, see [Google Distributed Cloud for
bare metal known
issues](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

### Fixed

The following issues were fixed in 1.32.700-gke.64:

* Fixed vulnerabilities listed in [Vulnerability
  fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Announcement

Google Distributed Cloud for bare metal 1.32.700-gke.64 is now available for
[download](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads).
To upgrade, see [Upgrade
clusters](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Google Distributed Cloud for bare metal 1.32.700-gke.64 runs on Kubernetes
v1.32.9-gke.700.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://docs.cloud.google.com/anthos/docs/resources/partner-storage)
document to make sure the storage vendor has already passed the qualification
for this release of Google Distributed Cloud for bare metal.

---
## 2025-11-12

### Announcement

Google Distributed Cloud for bare metal 1.33.200-gke.70 is now available for
[download](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To
upgrade, see [Upgrade
clusters](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Distributed Cloud for bare metal 1.33.200-gke.70 runs on
Kubernetes v1.33.-gke.900.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage) document
to make sure the storage vendor has already passed the qualification for this
release of Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.33.200-gke.70:

* Fixed an issue where configuring your cluster to use [Workload Identity
  Cluster
  Authentication](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/wi-cluster-auth)
  together with a [registry
  mirror](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/registry-mirror)
  caused containerd instability. To use the fix, add the
  `baremetal.cluster.gke.io/enable-gcr-image-credential-refresh: "false"`
  cluster annotation.
* Fixed a timeout issue for the `kubeadm` API server health check that runs
  during bootstrap cluster creation. The timeout issue blocked some cluster
  operations, such as restoring a cluster.
* This patch release doesn't include new [fixes for specific, externally-cited
  vulnerabilities](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for
bare metal known
issues](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

### Issue

For information about the latest known issues, see [Google Distributed Cloud
for bare metal known
issues](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

### Announcement

Google Distributed Cloud for bare metal 1.31.1100-gke.40 is now available for
[download](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To
upgrade, see [Upgrade
clusters](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Distributed Cloud for bare metal 1.31.1100-gke.40 runs on
Kubernetes v1.31.12-gke.600.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage) document
to make sure the storage vendor has already passed the qualification for this
release of Distributed Cloud for bare metal.

---
## 2025-10-29

### Fixed

The following issues were fixed in 1.32.600-gke.53:

* Fixed the `etcd-cleanup` job timeout issue caused by the use of incorrect certificates.
* Fixed vulnerabilities listed in [Vulnerability
  fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for
bare metal known
issues](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

### Announcement

Google Distributed Cloud for bare metal 1.32.600-gke.53 is now available for
[download](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads).
To upgrade, see [Upgrade
clusters](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Google Distributed Cloud for bare metal 1.32.600-gke.53 runs on Kubernetes
v1.32.9-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://docs.cloud.google.com/anthos/docs/resources/partner-storage)
document to make sure the storage vendor has already passed the qualification
for this release of Google Distributed Cloud for bare metal.

---
## 2025-10-15

### Announcement

Google Distributed Cloud for bare metal 1.31.1000-gke.44 is now available for
[download](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To
upgrade, see [Upgrade
clusters](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Distributed Cloud for bare metal 1.31.1000-gke.44 runs on
Kubernetes v1.31.12-gke.600.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage) document
to make sure the storage vendor has already passed the qualification for this
release of Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.31.1000-gke.44:

* Fixed an issue where the cluster restore process leaves the Kubelet
  certificate files as regular files instead of symbolic links, preventing
  certificate rotation.
* Fixed the `etcd-cleanup` job timeout issue caused by the use of incorrect
  certificates.
* Fixed vulnerabilities listed in [Vulnerability
  fixes](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud
for bare metal known
issues](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

---
## 2025-10-02

### Announcement

Google Distributed Cloud for bare metal 1.33.100-gke.89 is now available for
[download](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To
upgrade, see [Upgrade
clusters](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Distributed Cloud for bare metal 1.33.100-gke.89 runs on
Kubernetes v1.33.4-gke.900.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://docs.cloud.google.com/kubernetes-engine/enterprise/docs/resources/partner-storage) document
to make sure the storage vendor has already passed the qualification for this
release of Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.33.100-gke.89:

* Fixed an issue where the cluster restore process leaves the Kubelet
  certificate files as regular files instead of symbolic links, preventing
  certificate rotation.
* Fixed the `etcd-cleanup` job timeout issue caused by the use of incorrect
  certificates.
* This patch release doesn't include new [fixes for specific, externally-cited
  vulnerabilities](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for
bare metal known
issues](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

---
## 2025-09-24

### Announcement

Google Distributed Cloud for bare metal 1.32.500-gke.48 is now available for
[download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads).
To upgrade, see [Upgrade
clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Google Distributed Cloud for bare metal 1.32.500-gke.48 runs on Kubernetes
v1.32.8-gke.500.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://cloud.google.com/anthos/docs/resources/partner-storage)
document to make sure the storage vendor has already passed the qualification
for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.32.500-gke.48:

* Fixed an issue where the cluster restore process leaves the Kubelet
  certificate files as regular files instead of symbolic links, preventing
  certificate rotation.
* This patch release doesn't include new [fixes for specific, externally-cited
  vulnerabilities](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for
bare metal known
issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

---
## 2025-09-15

### Announcement

Google Distributed Cloud for bare metal 1.31.900-gke.38 is now available for
[download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads).
To upgrade, see [Upgrade
clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Google Distributed Cloud for bare metal 1.31.900-gke.38 runs on Kubernetes
v1.31.10-gke.300.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://cloud.google.com/anthos/docs/resources/partner-storage)
document to make sure the storage vendor has already passed the qualification
for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.31.900-gke.38:

* Fixed vulnerabilities listed in [Vulnerability
  fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for
bare metal known
issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

---
## 2025-09-02

### Announcement

Google Distributed Cloud for bare metal 1.33.0-gke.799 is now available for
[download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To
upgrade, see [Upgrade
clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Google Distributed Cloud for bare metal 1.33.0-gke.799 runs on Kubernetes
v1.33.2-gke.700.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://cloud.google.com/anthos/docs/resources/partner-storage) document to make sure the
storage vendor has already passed the qualification for this release of Google
Distributed Cloud for bare metal.

### Feature

The following features were added in 1.33.0-gke.799:

* **GA**: Introduced an Envoy sidecar into the GKE Identity Service to
  increase security, reliability, and performance.
* **GA**: Added support for the Ubuntu 24.04 LTS operating system with Linux
  kernel versions, such as 6.8 and 6.11. Support for Linux kernel 6.14 is
  explicitly excluded.
* **GA**: Added the ability to override the cluster-level pod density setting
  for individual node pools.
* **Preview**: Added Node Agent to give you the ability to transition from
  using Ansible over SSH for cluster operations to a more secure, agent-based
  model. Added [`bmctl
  nodeagent`](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/reference/bmctl#nodeagent)
  commands to provide a straightforward and reliable process of migrating
  existing clusters to use Node Agent.
* **Preview**: Added a bundled version of the [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html#about-the-nvidia-gpu-operator)
  (version 25.3.1). The bundled operator is an open-source solution for
  managing the NVIDIA software components needed to provision and manage GPU
  devices.
* **Preview**: Added Dynamic Resource Allocation, a Kubernetes API that lets
  you request and share generic resources, such as GPUs, among pods and
  containers. When enabled, this capability helps you run AI workloads by
  dynamically and precisely allocating the GPU resources within your bare
  metal clusters, improving resource utilization and performance for demanding
  workloads.
* **Preview**: Added vertical Pod autoscaling, which lets you analyze and set
  CPU and memory resources required by Pods. Instead of having to set
  up-to-date CPU requests and limits and memory requests and limits for the
  containers in your Pods, you can configure vertical Pod autoscaling to
  provide recommended values for CPU and memory requests and limits that you
  can use to manually update your Pods, or you can configure vertical Pod
  autoscaling to automatically update the values.
* **Preview**: Added support for skip minor version cluster upgrades. You can
  directly upgrade your cluster control plane nodes (and entire cluster if
  worker node pools aren't pinned at a lower version) to two minor versions
  above the current version. Added the [`bmctl upgrade
  intermediate-version`](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/reference/bmctl#upgrade_intermediate-version)
  to print the intermediate version for a skip minor version upgrade.
* Surface failures from node pool status to the `RecentFailures` field in
  cluster status.
* Surface failures from failed preflight checks triggered by the cluster
  controller to the `RecentFailures` field in cluster status.

### Changed

The following functional changes were made in 1.33.0-gke.799:

* Changed logging behavior so that kubeadm logs show up in the journald of the
  node machine where kubeadm runs.
* To help prevent stale ARP cache issues, `iptables-persistent` is installed
  in Debian nodes.
* Cluster manifests are deployed using a Kubernetes job, allowing the cluster
  operator to be more responsive to cluster events.
* Updated the validation checks for cluster upgrades to enforce the [cluster
  version skew
  rules](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade-lifecycle#version_skew)
  for user clusters. If the upgrade version information for a user cluster
  doesn't comply with the version skew rules, the upgrade is halted.
* Updated health checks and upgrade preflight checks to inspect for kubeadm
  certificate expiration.
* Updated etcd version to 3.5.21.
* Removed support for Red Hat Enterprise Linux 8.8 as it is beyond the [Red
  Hat support
  window](https://access.redhat.com/support/policy/updates/errata#RHEL8_and_9_Life_Cycle).
* Removed support for Ubuntu 20.04 LTS as it has reached the end of [standard
  security maintenance in May
  2025](https://ubuntu.com/about/release-cycle#ubuntu-kernel-release-cycle).
* Upgraded `ansible-core` to 2.16.4 to support Python 3.12.
* Increased the RSA key size for Cluster API certifications to 4096 bits for
  improved security.

### Fixed

The following issues were fixed in 1.33.0-gke.799:

* Fixed an issue where restoring a cluster that has a node with a GPU causes
  instability of pods on the nodes.
* Fixed an issue that caused the Ansible playbook for handling Cloud Audit
  Logging to fail and not complete.
* Fixed an issue that caused nodes to get stuck in maintenance mode. Health
  checks have been updated so that the network check job skips connectivity
  checks for nodes that are in maintenance mode.
* Fixed an issue where the CronJob for periodic health checks wasn't updating
  after configuration changes.
* Fixed vulnerabilities listed in [Vulnerability
  fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for bare metal known issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues) in the Troubleshooting section.

---
## 2025-08-28

### Announcement

Google Distributed Cloud for bare metal 1.32.400-gke.68 is now available for
[download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads).
To upgrade, see [Upgrade
clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Google Distributed Cloud for bare metal 1.32.400-gke.68 runs on Kubernetes
v1.32.7-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://cloud.google.com/anthos/docs/resources/partner-storage)
document to make sure the storage vendor has already passed the qualification
for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.32.400-gke.68:

* Fixed an issue that caused the Ansible playbook for handling
  Customer-Acquired Licenses (CAL) to fail and not complete.
* Fixed vulnerabilities listed in [Vulnerability
  fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for
bare metal known
issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

---
## 2025-08-13

### Announcement

Google Distributed Cloud for bare metal 1.31.800-gke.32 is now available for
[download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads).
To upgrade, see [Upgrade
clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade).
Google Distributed Cloud for bare metal 1.31.800-gke.32 runs on Kubernetes
v1.31.10-gke.300.

After a release, it takes approximately 7 to 14 days for the version to become
available for installations or upgrades with the [GKE On-Prem API
clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools):
the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage
partners](https://cloud.google.com/anthos/docs/resources/partner-storage)
document to make sure the storage vendor has already passed the qualification
for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.31.800-gke.32:

* Fixed an issue where the CronJob for periodic health checks wasn't updating
  after configuration changes.
* Fixed an issue that caused the Ansible playbook for handling
  Customer-Acquired Licenses (CAL) to fail and not complete.
* Fixed vulnerabilities listed in [Vulnerability
  fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for
bare metal known
issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues)
in the Troubleshooting section.

---
## 2025-08-12

### Announcement

Google Distributed Cloud for bare metal 1.30.1200-gke.63 is now available for [download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To upgrade, see [Upgrade clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade). Google Distributed Cloud for bare metal 1.30.1200-gke.63 runs on Kubernetes v1.30.12-gke.1200. This is the final patch for the 1.30 minor release.

After a release, it takes approximately 7 to 14 days for the version to become available for installations or upgrades with the [GKE On-Prem API clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools): the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage partners](https://cloud.google.com/anthos/docs/resources/partner-storage) document to make sure the storage vendor has already passed the qualification for this release of Google Distributed Cloud for bare metal.

### Changed

The following functional change was made in 1.30.1200-gke.63:

* Updated the validation checks for cluster upgrades to enforce the [cluster version skew rules](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade-lifecycle#version_skew) for user clusters. If the upgrade version information for a user cluster doesn't comply with the version skew rules, the upgrade is halted.

### Fixed

The following issues were fixed in 1.30.1200-gke.63:

* Fixed an issue where the CronJob for periodic health checks wasn't updating after configuration changes.
* Fixed vulnerabilities listed in [Vulnerability fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

---
## 2025-08-08

### Issue

For information about the latest known issues, see [Google Distributed Cloud for bare metal known issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues) in the Troubleshooting section.

### Announcement

Google Distributed Cloud for bare metal 1.32.300-gke.85 is now available for [download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To upgrade, see [Upgrade clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade). Google Distributed Cloud for bare metal 1.32.300-gke.85 runs on Kubernetes v1.32.4-gke.1000.

After a release, it takes approximately 7 to 14 days for the version to become available for installations or upgrades with the [GKE On-Prem API clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools): the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage partners](https://cloud.google.com/anthos/docs/resources/partner-storage) document to make sure the storage vendor has already passed the qualification for this release of Google Distributed Cloud for bare metal.

### Changed

The following functional change was made in 1.32.300-gke.85:

* Updated the validation checks for cluster upgrades to enforce the [cluster version skew rules](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade-lifecycle#version_skew) for user clusters. If the upgrade version information for a user cluster doesn't comply with the version skew rules, the upgrade is halted.

### Fixed

The following issues were fixed in 1.32.300-gke.85:

* Fixed a [known issue](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues#keepalived-config-issue) where Keepalived failover is blocked when the corresponding HAProxy instance is unreachable. This issue prevented the control plane VIP from being made available on a new, healthy node.
* Fixed an issue where the CronJob for periodic health checks wasn't updating after configuration changes.
* Fixed vulnerabilities listed in [Vulnerability fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for bare metal known issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues) in the Troubleshooting section.

---
## 2025-08-04

### Announcement

Google Distributed Cloud for bare metal 1.32.300-gke.85 is now available for [download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To upgrade, see [Upgrade clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade). Google Distributed Cloud for bare metal 1.32.300-gke.85 runs on Kubernetes v1.32.4-gke.1000.

After a release, it takes approximately 7 to 14 days for the version to become available for installations or upgrades with the [GKE On-Prem API clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools): the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage partners](https://cloud.google.com/anthos/docs/resources/partner-storage) document to make sure the storage vendor has already passed the qualification for this release of Google Distributed Cloud for bare metal.

### Changed

The following functional change was made in 1.32.300-gke.85:

* Updated the validation checks for cluster upgrades to enforce the [cluster version skew rules](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade-lifecycle#version_skew) for user clusters. If the upgrade version information for a user cluster doesn't comply with the version skew rules, the upgrade is halted.

### Fixed

The following issues were fixed in 1.32.300-gke.85:

* Fixed a [known issue](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues#keepalived-config-issue) where Keepalived failover is blocked when the corresponding HAProxy instance is unreachable. This issue prevented the control plane VIP from being made available on a new, healthy node.
* Fixed an issue where the CronJob for periodic health checks wasn't updating after configuration changes.
* Fixed vulnerabilities listed in [Vulnerability fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for bare metal known issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues) in the Troubleshooting section.

---
## 2025-07-22

### Announcement

Google Distributed Cloud for bare metal 1.31.700-gke.72 is now available for [download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To upgrade, see [Upgrade clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade). Google Distributed Cloud for bare metal 1.31.700-gke.72 runs on Kubernetes v1.31.10-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become available for installations or upgrades with the [GKE On-Prem API clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools): the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage partners](https://cloud.google.com/anthos/docs/resources/partner-storage) document to make sure the storage vendor has already passed the qualification for this release of Google Distributed Cloud for bare metal.

### Changed

The following functional changes were made in 1.31.700-gke.72:

* Updated the validation checks for cluster upgrades to enforce the [cluster version skew rules](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade-lifecycle#version_skew) for user clusters.

### Fixed

The following issues were fixed in 1.31.700-gke.72:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for bare metal known issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues) in the Troubleshooting section.

---
## 2025-07-21

### Announcement

Google Distributed Cloud for bare metal 1.30.1100-gke.67 is now available for [download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To upgrade, see [Upgrade clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade). Google Distributed Cloud for bare metal 1.30.1100-gke.67 runs on Kubernetes v1.30.12-gke.800.

After a release, it takes approximately 7 to 14 days for the version to become available for installations or upgrades with the [GKE On-Prem API clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools): the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage partners](https://cloud.google.com/anthos/docs/resources/partner-storage) document to make sure the storage vendor has already passed the qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.30.1100-gke.67:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for bare metal known issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues) in the Troubleshooting section.

---
## 2025-07-17

### Announcement

Google Distributed Cloud for bare metal 1.32.200-gke.104 is now available for [download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To upgrade, see [Upgrade clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade). Google Distributed Cloud for bare metal 1.32.200-gke.104 runs on Kubernetes v1.32.4-gke.1000.

After a release, it takes approximately 7 to 14 days for the version to become available for installations or upgrades with the [GKE On-Prem API clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools): the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage partners](https://cloud.google.com/anthos/docs/resources/partner-storage) document to make sure the storage vendor has already passed the qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.32.200-gke.104:

* Fixed a [known issue](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues#keepalived-config-issue) where Keepalived failover is blocked when the corresponding HAProxy instance is unreachable. This issue prevented the control plane VIP from being made available on a new, healthy node.
* Fixed an issue that caused nodes to get stuck in maintenance mode. Health checks have been updated so that the network check job skips connectivity checks for nodes that are in maintenance mode.
* Fixed vulnerabilities listed in [Vulnerability fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for bare metal known issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues) in the Troubleshooting section.

---
## 2025-06-23

### Announcement

Google Distributed Cloud for bare metal 1.31.600-gke.85 is now available for [download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To upgrade, see [Upgrade clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade). Google Distributed Cloud for bare metal 1.31.600-gke.85 runs on Kubernetes v1.31.8-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become available for installations or upgrades with the [GKE On-Prem API clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools): the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage partners](https://cloud.google.com/anthos/docs/resources/partner-storage) document to make sure the storage vendor has already passed the qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.31.600-gke.85:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for bare metal known issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues) in the Troubleshooting section.

---
## 2025-06-10

### Announcement

Google Distributed Cloud for bare metal 1.30.1000-gke.85 is now available for [download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To upgrade, see [Upgrade clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade). Google Distributed Cloud for bare metal 1.30.1000-gke.85 runs on Kubernetes v1.30.12-gke.100.

After a release, it takes approximately 7 to 14 days for the version to become available for installations or upgrades with the [GKE On-Prem API clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools): the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage partners](https://cloud.google.com/anthos/docs/resources/partner-storage) document to make sure the storage vendor has already passed the qualification for this release of Google Distributed Cloud for bare metal.

### Fixed

The following issues were fixed in 1.30.1000-gke.85:

* Fixed vulnerabilities listed in [Vulnerability fixes](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vulnerabilities).

### Issue

For information about the latest known issues, see [Google Distributed Cloud for bare metal known issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues) in the Troubleshooting section.

---
## 2025-06-04

### Announcement

Google Distributed Cloud for bare metal 1.32.100-gke.106 is now available for [download](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/downloads). To upgrade, see [Upgrade clusters](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/how-to/upgrade). Google Distributed Cloud for bare metal 1.32.100-gke.106 runs on Kubernetes v1.32.4-gke.200.

After a release, it takes approximately 7 to 14 days for the version to become available for installations or upgrades with the [GKE On-Prem API clients](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/installing/cluster-lifecycle-management-tools): the Google Cloud console, the gcloud CLI, and Terraform.

If you use a third-party storage vendor, check the [Ready storage partners](https://cloud.google.com/anthos/docs/resources/partner-storage) document to make sure the storage vendor has already passed the qualification for this release of Google Distributed Cloud for bare metal.

### Changed

Introduced an Envoy sidecar into the GKE Identity Service to increase security, reliability, and performance.

### Issue

For information about the latest known issues, see [Google Distributed Cloud for bare metal known issues](https://cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/troubleshooting/known-issues) in the Troubleshooting section.

---
