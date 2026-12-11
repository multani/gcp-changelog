# Anthos Config Management

## 2026-12-07

### Feature

The `nomos status` command now supports a `--poll-until` flag. This flag polls until `RootSync` and `RepoSync` objects reach a target state. Set `--poll-until=synced` to wait until they report `SYNCED` with no errors, or `--poll-until=current` to also wait until all reported managed resources reach `Current` status. For more information, see [Check Config Sync status](https://docs.cloud.google.com/kubernetes-engine/config-sync/docs/how-to/nomos-command#status-install).

### Change

Upgraded bundled Kustomize version from v5.4.2 to [v5.8.2](https://github.com/kubernetes-sigs/kustomize/releases/tag/kustomize%2Fv5.8.2) to pick up vulnerability fixes. To understand the changes in each release, review the [changelogs](https://github.com/kubernetes-sigs/kustomize/releases).

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

---
## 2026-11-09

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

### Change

Upgraded the `git-sync` dependency from v4.4.2 to v4.5.0 to pick up vulnerability fixes. For more details, see [git-sync releases](https://github.com/kubernetes/git-sync/releases).

### Change

Upgraded the Open Telemetry image from 0.152.0 to 0.159.0 to pick up vulnerability fixes. To understand the changes in each release, review the full changelog for [opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/CHANGELOG.md).

---
## 2026-09-21

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

### Fixed

Fixed an issue with duration histograms to ensure accurate latency reporting for sub-second operations.

---
## 2026-08-24

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

### Feature

You can now disable monitoring for specific custom `RootSync` or `RepoSync` objects by setting the `spec.monitoring.enabled` field to `false`. This disables metric telemetry collection and exporting for that reconciler, which can help reduce cluster resource consumption. For more information, see [Disable monitoring](https://docs.cloud.google.com/kubernetes-engine/config-sync/docs/how-to/monitoring-config-sync#disable-monitoring).

---
## 2026-07-27

### Change

Upgraded bundled Helm version from v3.20.2 to [v3.21.1](https://github.com/helm/helm/releases/tag/v3.21.1) to pick up vulnerability fixes. To understand the changes in each release, review the [changelogs](https://github.com/helm/helm/releases).

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

---
## 2026-06-25

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

### Change

Upgraded the Open Telemetry image from 0.150.0 to 0.152.0 to pick up vulnerability fixes. To understand the changes in each release, review the full changelog for [opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/CHANGELOG.md).

---
## 2026-06-04

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

---
## 2026-05-11

### Fixed

Removed the readinessProbe and deprecated health checks for the otel-agent sidecar to align its configuration with other containers.

### Feature

Changed `logLevel` configuration to support values as low as -10 to reduce log verbosity in Config Sync containers.

### Feature

Added support for token-based authentication when using OCI images from third-party registries.

---
## 2026-03-26

### Breaking

Upgraded the Open Telemetry image from v0.127.0 to v0.133.0 to pick up vulnerability fixes. This change promotes the `pkg.translator.prometheus.NormalizeName` feature gate to stable.
To understand the changes in each release, review the full changelog for [opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/CHANGELOG.md).

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

### Change

Upgraded bundled Helm version from v3.18.6 to [v3.20.0](https://github.com/helm/helm/releases/tag/v3.20.0) to pick up vulnerability fixes. To understand the changes in each release, review the [changelogs](https://github.com/helm/helm/releases).

---
## 2026-02-26

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

---
## 2026-01-29

### Breaking

Upgraded the Open Telemetry image from v0.119.0 to v0.127.0. This version removes the deprecated OpenCensus receiver. This change impacts only custom metric solutions that use the OpenCensus receiver. To understand the changes in each release, review the [change logs](https://github.com/open-telemetry/opentelemetry-collector-contrib/releases)

### Fixed

Resolved an issue where metrics for deleted ResourceGroups continued to show outdated values.

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

### Change

Upgraded bundled Helm version from v3.15.3 to [3.18.6](https://github.com/helm/helm/releases/tag/v3.18.6) to pick up vulnerability fixes. To understand the changes in each release, review the [changelogs](https://github.com/helm/helm/releases).

---
## 2026-01-28

### Change

Upgraded bundled Helm version from v3.15.3 to [3.18.6](https://github.com/helm/helm/releases/tag/v3.18.6) to pick up vulnerability fixes. To understand the changes in each release, review the [changelogs](https://github.com/helm/helm/releases).

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

---
## 2025-12-04

### Change

Config Sync now supports the `client.lifecycle.config.k8s.io/mutation: ignore` annotation for compatibility with other controllers. This enhancement provides more consistent behavior and correctly reports the resource status.

### Change

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

### Announcement

You can now control the scheduling of Config Sync pods using the Kubernetes-native resource [MutatingAdmissionPolicy](https://kubernetes.io/docs/reference/access-authn-authz/mutating-admission-policy/). For more information, see [Customize node placement of Config Sync system pods](https://docs.cloud.google.com/kubernetes-engine/config-sync/docs/how-to/custom-node-placement) to get started.

### Change

Config Sync's internal observability library has been updated from OpenCensus to OpenTelemetry, improving performance and aligning with industry standards with no breaking changes to metrics or functionality.

---
## 2025-10-09

### Changed

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

---
## 2025-09-18

### Changed

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

### Changed

Upgraded the Open Telemetry image from v0.118.0 to v0.119.0 to pick up vulnerability fixes. To understand the changes in each release, review the full changelog for [opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/CHANGELOG.md).

---
## 2025-09-02

### Announcement

Config Sync is now available as part of the standard GKE offering and no longer requires GKE Enterprise. For more details on the removal of GKE Enterprise, see the [GKE release notes](https://cloud.google.com/kubernetes-engine/docs/release-notes#September_02_2025).

---
## 2025-08-21

### Announcement

Announcing experimental features: help shape the future of Config Sync features by providing direct feedback.

* Introducing PostSync, a feature that lets you run custom actions like cleanup scripts or notifications right after your configurations are synced. We're looking for your feedback to shape its future! Check out the [Post Sync discussion](https://github.com/GoogleContainerTools/kpt-config-sync/discussions/1830) to share your thoughts, suggestions, and bug reports before December 1, 2025.

### Feature

Config Sync now supports syncing from Secure Source Manager git repositories. For more information, see [Grant access to Git](https://cloud.google.com/kubernetes-engine/enterprise/config-sync/docs/how-to/installing-config-sync#git-creds-secret).

### Changed

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

---
## 2025-07-24

### Changed

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

### Fixed

Updated the git-sync image from v4.3.0 to v4.4.2, which fixes an issue that could cause the git-sync container to crash loop. For more information see [git-sync releases](https://github.com/kubernetes/git-sync/releases).

### Fixed

Fixed a regression introduced in 1.21.0 that occasionally caused Config Sync to become stuck when applying [mutation ignored objects](https://cloud.google.com/kubernetes-engine/enterprise/config-sync/docs/concepts/configs#ignoring).

### Fixed

Fixed an issue where Config Sync waited longer than intended between retry attempts after failing to sync from Helm and OCI sources.

---
## 2025-06-26

### Changed

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

### Fixed

Fixed an issue with the nomos CLI which prevented setting up autocomplete by using the `nomos completion` command. For more information see [Use the nomos command-line tool](https://cloud.google.com/kubernetes-engine/enterprise/config-sync/docs/how-to/nomos-command).

### Fixed

Fixed an issue which prevented a resource conflict metric from being recorded in rare cases.

---
## 2025-05-29

### Changed

Addressed multiple Common Vulnerabilities and Exposures (CVEs) by updating dependencies.

---
