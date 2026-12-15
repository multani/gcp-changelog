# Apigee hybrid

## 2026-12-14

### Announcement



### v1.14.12

On December 14, 2026, we released an updated version of the Apigee hybrid
software, v1.14.12.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.14.12](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **593316683** | **Security fix for Apigee. Enforced per-document limits on XML DTD entity declarations, entity expansion count, and expanded entity characters in the Apigee XML parser to prevent denial-of-service `OutOfMemoryError` issues from entity-expansion payloads.** |
| **592890406** | **Security fix for Apigee. Fixed a regular-expression backtracking issue in wildcard pattern matching (used by policies such as `ParseDialogflowRequest`, `ExtractVariables`, `DataCapture`, and flow `Matches` or `MatchesPath` conditions) that can cause high Message Processor CPU utilization.** |
| **592886274** | **Security fix for Apigee. Hardened the `JavaCallout` and `Script` policy sandbox: Apigee hybrid evaluates untrusted tasks on shared JDK thread pools (such as `CompletableFuture.runAsync`, `CompletableFuture.supplyAsync`, `parallelStream`, and `CompletableFuture.delayedExecutor`) against the runtime security policy and blocks untrusted thread creation that bypasses sandbox confinement.** |
| **591190905** | **Apigee hybrid Java components (including `apigee-runtime`, `apigee-synchronizer`, and `apigee-mart-server`) pass `-XX:+ExitOnOutOfMemoryError` by default so Kubernetes restarts pods on JVM `OutOfMemoryError` events. Fixed the Message Processor analytics collector to requeue rejected batches without throwing `Queue full` errors and to recover drainer executors after fatal scheduling or logging errors.** |
| **589954878** | **Fixed an issue where an environment or organization remained in the `releasing` state after its service account keys were moved to a `SecretProviderClass` during an upgrade.** |
| **587374496** | **Fixed an issue where `TargetServer` `<SSLInfo><CommonName>` validation wasn't enforced on initial NIO `HTTPClient` forward-proxy `CONNECT` tunnel connections. Before sending requests on these connections, Apigee hybrid now enforces `<CommonName>` validation, `HTTPClient.must.use.TLSv1`, and TLS session invalidation when session resumption or the negotiated TLS protocol is disallowed, and rejects TLS tunnels where a forward proxy sends unexpected data after `CONNECT 200`.** |
| **584904476** | **Security fix for Apigee. Confined Cassandra backup-and-restore (`apigee-hybrid-cassandra-client`) archive extraction to the designated restore directory.** |
| **582604902** | **Fixed an issue where Cassandra non-CSI backup and restore operations in `apigee-hybrid-cassandra-client` didn't close all CQL connections after use.** |
| **436041866** | **Fixed an issue where `apigee-runtime` NIO client error logs (such as `eof unexpected` and `onConnectTimeout`) were missing `messageId` and `trackingId`.** |
| **434379645** | **Fixed an issue where long HTTP `User-Agent` headers caused high Message Processor CPU utilization from regular-expression backtracking. Apigee hybrid truncates `User-Agent` strings longer than 256 characters before analytics parsing. To change this limit (up to `2048`), set `conf_analytics_com.apigee.ax.useragent.max.length` under `runtime.cwcAppend` in your `overrides.yaml` file; for an example, see [Configure target timeout limit](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/configure-target-timeout-limit).** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-145366](https://nvd.nist.gov/vuln/detail/CVE-2026-145366) * [CVE-2026-145367](https://nvd.nist.gov/vuln/detail/CVE-2026-145367) * [CVE-2026-145368](https://nvd.nist.gov/vuln/detail/CVE-2026-145368) * [CVE-2026-145369](https://nvd.nist.gov/vuln/detail/CVE-2026-145369) * [CVE-2026-145370](https://nvd.nist.gov/vuln/detail/CVE-2026-145370) * [CVE-2026-145371](https://nvd.nist.gov/vuln/detail/CVE-2026-145371) * [CVE-2026-145372](https://nvd.nist.gov/vuln/detail/CVE-2026-145372) * [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/CVE-2026-18374) * [CVE-2026-19499](https://nvd.nist.gov/vuln/detail/CVE-2026-19499) * [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/CVE-2026-19542) * [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/CVE-2026-5435) * [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/CVE-2026-6238) * [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/CVE-2026-6368) * [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/CVE-2026-6791) * [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/CVE-2026-77117) * [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/CVE-2026-80489) * [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/CVE-2026-8674) * [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/CVE-2026-86805) * [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/CVE-2026-89092) * [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/CVE-2026-95818) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) * [CVE-2026-97399](https://nvd.nist.gov/vuln/detail/CVE-2026-97399) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-145366](https://nvd.nist.gov/vuln/detail/CVE-2026-145366) * [CVE-2026-145367](https://nvd.nist.gov/vuln/detail/CVE-2026-145367) * [CVE-2026-145368](https://nvd.nist.gov/vuln/detail/CVE-2026-145368) * [CVE-2026-145369](https://nvd.nist.gov/vuln/detail/CVE-2026-145369) * [CVE-2026-145370](https://nvd.nist.gov/vuln/detail/CVE-2026-145370) * [CVE-2026-145371](https://nvd.nist.gov/vuln/detail/CVE-2026-145371) * [CVE-2026-145372](https://nvd.nist.gov/vuln/detail/CVE-2026-145372) * [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/CVE-2026-18374) * [CVE-2026-19499](https://nvd.nist.gov/vuln/detail/CVE-2026-19499) * [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/CVE-2026-19542) * [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/CVE-2026-5435) * [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/CVE-2026-6238) * [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/CVE-2026-6368) * [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/CVE-2026-6791) * [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/CVE-2026-77117) * [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/CVE-2026-80489) * [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/CVE-2026-8674) * [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/CVE-2026-86805) * [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/CVE-2026-89092) * [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/CVE-2026-95818) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) * [CVE-2026-97399](https://nvd.nist.gov/vuln/detail/CVE-2026-97399) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-116591](https://nvd.nist.gov/vuln/detail/CVE-2026-116591) * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-141524](https://nvd.nist.gov/vuln/detail/CVE-2026-141524) * [CVE-2026-141525](https://nvd.nist.gov/vuln/detail/CVE-2026-141525) * [CVE-2026-141526](https://nvd.nist.gov/vuln/detail/CVE-2026-141526) * [CVE-2026-141527](https://nvd.nist.gov/vuln/detail/CVE-2026-141527) * [CVE-2026-141528](https://nvd.nist.gov/vuln/detail/CVE-2026-141528) * [CVE-2026-141529](https://nvd.nist.gov/vuln/detail/CVE-2026-141529) * [CVE-2026-141530](https://nvd.nist.gov/vuln/detail/CVE-2026-141530) * [CVE-2026-141531](https://nvd.nist.gov/vuln/detail/CVE-2026-141531) * [CVE-2026-141532](https://nvd.nist.gov/vuln/detail/CVE-2026-141532) * [CVE-2026-141535](https://nvd.nist.gov/vuln/detail/CVE-2026-141535) * [CVE-2026-141536](https://nvd.nist.gov/vuln/detail/CVE-2026-141536) * [CVE-2026-141537](https://nvd.nist.gov/vuln/detail/CVE-2026-141537) * [CVE-2026-141538](https://nvd.nist.gov/vuln/detail/CVE-2026-141538) * [CVE-2026-141539](https://nvd.nist.gov/vuln/detail/CVE-2026-141539) |

---
## 2026-12-10

### v1.15.13

On December 10, 2026, we released an updated version of the Apigee hybrid
software, v1.15.13.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.15.13](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Change

**The runtime continues to use `ApigeeValkey` (`ApigeeRedis` remains installed)**

Apigee hybrid v1.15.13 makes no further change to the
[Valkey migration](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade#valkey-patch-sequence)
introduced in v1.15.11. As in v1.15.11, the runtime uses the `ApigeeValkey`
resource as its key-value store with
[`ao.args.valkeyBackend`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#ao-args-valkeybackend)
set to `true` by default, and the `ApigeeRedis` resource and `apigee-redis`
chart remain installed and aren't removed in v1.15.13. Keep the `apigee-redis`
chart installed and continue to upgrade it with the other charts, because a
rollback needs it.

If you upgrade directly from v1.15.10 to v1.15.13, follow the Valkey cutover
steps described for v1.15.11 in
[Prepare to move the runtime to Valkey](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade#prepare-valkey-cutover):

* Make sure that your cluster runs v1.15.10 or a later 1.15 version. If you
  upgrade from v1.14, upgrade to v1.15.10 first. Otherwise, the
  `apigee-operator` chart stops the upgrade with an error.
* In your overrides file, add a `valkey` block with the same properties and
  values as your `redis` block, except the `redis.image` properties.
* After you upgrade the Apigee operator, install the `apigee-valkey` chart and
  wait until the `ApigeeValkey` resource named `default` is running. Keep the
  `apigee-redis` chart installed.

When you upgrade from a release earlier than v1.15.11 and the runtime moves to
`ApigeeValkey`, the rate-limit counters reset to zero. While the runtime pods
restart, the old and new pods keep separate counters, so the runtime can
briefly allow more requests than a rate limit permits. Plan the upgrade for a
time with low traffic.

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **592890406** | **Security fix for Apigee. Fixed a regular-expression backtracking issue in wildcard pattern matching (used by policies such as `ParseDialogflowRequest`, `ExtractVariables`, `DataCapture`, and flow `Matches` or `MatchesPath` conditions) that can cause high Message Processor CPU utilization.** |
| **592837233** | **Updated the `ca-certificates` package metadata in the `apigee-runtime`, `apigee-synchronizer`, `apigee-mart-server`, `apigee-mint-task-scheduler`, `apigee-hybrid-cassandra`, `apigee-hybrid-cassandra-client`, `apigee-redis`, and `apigee-valkey` images to match the shipped version (`20250419~deb12u2`), resolving false-positive image scanner reports of [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943).** |
| **592636106** | **Security fix for Apigee. Upgraded Eclipse Temurin 11 JRE to `11.0.33.1.0+1-0` in the `apigee-runtime`, `apigee-mart-server`, `apigee-synchronizer`, and `apigee-mint-task-scheduler` images to remediate [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) and [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940).** |
| **591766825** | **Removed cluster-scoped `Namespace` and `CustomResourceDefinition` lookup requirements from the `apigee-valkey` CRD preflight check so namespace-scoped Helm deployers can install and upgrade the `apigee-valkey` chart, and added [`valkey.crdCheck.enabled`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#valkey-crdcheck-enabled) (default `true`) in your `overrides.yaml` file to let you skip the check when needed.** |
| **591190905** | **Apigee hybrid Java components (including `apigee-synchronizer`, `apigee-mart-server`, and `apigee-runtime`) pass `-XX:+ExitOnOutOfMemoryError` by default so Kubernetes restarts pods on JVM `OutOfMemoryError` events.** |
| **584904476** | **Security fix for Apigee. Confined Cassandra backup-and-restore (`apigee-hybrid-cassandra-client`) archive extraction to the designated restore directory.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-145366](https://nvd.nist.gov/vuln/detail/CVE-2026-145366) * [CVE-2026-145367](https://nvd.nist.gov/vuln/detail/CVE-2026-145367) * [CVE-2026-145368](https://nvd.nist.gov/vuln/detail/CVE-2026-145368) * [CVE-2026-145369](https://nvd.nist.gov/vuln/detail/CVE-2026-145369) * [CVE-2026-145370](https://nvd.nist.gov/vuln/detail/CVE-2026-145370) * [CVE-2026-145371](https://nvd.nist.gov/vuln/detail/CVE-2026-145371) * [CVE-2026-145372](https://nvd.nist.gov/vuln/detail/CVE-2026-145372) * [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/CVE-2026-18374) * [CVE-2026-19499](https://nvd.nist.gov/vuln/detail/CVE-2026-19499) * [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/CVE-2026-19542) * [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/CVE-2026-5435) * [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/CVE-2026-6238) * [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/CVE-2026-6368) * [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/CVE-2026-6791) * [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/CVE-2026-77117) * [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/CVE-2026-80489) * [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/CVE-2026-8674) * [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/CVE-2026-86805) * [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/CVE-2026-89092) * [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/CVE-2026-95818) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) * [CVE-2026-97399](https://nvd.nist.gov/vuln/detail/CVE-2026-97399) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-145366](https://nvd.nist.gov/vuln/detail/CVE-2026-145366) * [CVE-2026-145367](https://nvd.nist.gov/vuln/detail/CVE-2026-145367) * [CVE-2026-145368](https://nvd.nist.gov/vuln/detail/CVE-2026-145368) * [CVE-2026-145369](https://nvd.nist.gov/vuln/detail/CVE-2026-145369) * [CVE-2026-145370](https://nvd.nist.gov/vuln/detail/CVE-2026-145370) * [CVE-2026-145371](https://nvd.nist.gov/vuln/detail/CVE-2026-145371) * [CVE-2026-145372](https://nvd.nist.gov/vuln/detail/CVE-2026-145372) * [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/CVE-2026-18374) * [CVE-2026-19499](https://nvd.nist.gov/vuln/detail/CVE-2026-19499) * [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/CVE-2026-19542) * [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/CVE-2026-5435) * [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/CVE-2026-6238) * [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/CVE-2026-6368) * [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/CVE-2026-6791) * [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/CVE-2026-77117) * [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/CVE-2026-80489) * [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/CVE-2026-8674) * [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/CVE-2026-86805) * [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/CVE-2026-89092) * [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/CVE-2026-95818) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) * [CVE-2026-97399](https://nvd.nist.gov/vuln/detail/CVE-2026-97399) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |

---
## 2026-12-09

### v1.16.16

On December 9, 2026, we released an updated version of the Apigee hybrid
software, v1.16.16.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.16.16](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Change

**The runtime continues to use `ApigeeValkey` (`ApigeeRedis` remains installed)**

Apigee hybrid v1.16.16 makes no further change to the
[Valkey migration](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade#valkey-patch-sequence)
introduced in v1.16.14. As in v1.16.14, the runtime uses the `ApigeeValkey`
resource as its key-value store with
[`ao.args.valkeyBackend`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/config-prop-ref#ao-args-valkeybackend)
set to `true` by default, and the `ApigeeRedis` resource and `apigee-redis`
chart remain installed and aren't removed in v1.16.16. Keep the `apigee-redis`
chart installed and continue to upgrade it with the other charts, because a
rollback needs it.

If you upgrade directly from v1.16.13 (or v1.15.10 or a later 1.15 version) to
v1.16.16, follow the Valkey cutover steps described for v1.16.14 in
[Prepare to move the runtime to Valkey](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade#prepare-valkey-cutover):

* Make sure that your cluster runs v1.16.13 or a later 1.16 version, or
  v1.15.10 or a later 1.15 version. If it doesn't, the `apigee-operator` chart
  stops the upgrade with an error.
* In your overrides file, add a `valkey` block with the same properties and
  values as your `redis` block, except the `redis.image` properties.
* After you upgrade the Apigee operator, install the `apigee-valkey` chart and
  wait until the `ApigeeValkey` resource named `default` is running. Keep the
  `apigee-redis` chart installed.

When you upgrade from a release earlier than v1.16.14 and the runtime moves to
`ApigeeValkey`, the rate-limit counters reset to zero. While the runtime pods
restart, the old and new pods keep separate counters, so the runtime can
briefly allow more requests than a rate limit permits. Plan the upgrade for a
time with low traffic.

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **592837233** | **Updated the `ca-certificates` package metadata in the `apigee-runtime`, `apigee-synchronizer`, `apigee-mart-server`, `apigee-mint-task-scheduler`, `apigee-hybrid-cassandra`, `apigee-hybrid-cassandra-client`, `apigee-redis`, and `apigee-valkey` images to match the shipped version (`20250419~deb12u2`), resolving false-positive image scanner reports of [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943).** |
| **592636106** | **Security fix for Apigee. Upgraded Eclipse Temurin 11 JRE to `11.0.33.1.0+1-0` in the `apigee-runtime`, `apigee-mart-server`, `apigee-synchronizer`, and `apigee-mint-task-scheduler` images to remediate [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) and [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940).** |
| **591190905** | **Added a Kubernetes liveness probe (`ContractSyncLivenessProbe`) for Message Processor contract polling so pods whose contract sync stops or stalls are restarted automatically. Fixed the Message Processor analytics collector to requeue rejected batches without throwing `Queue full` errors and to recover drainer executors after fatal scheduling or logging errors.** |
| **589954878** | **Fixed an issue where an environment or organization remained in the `releasing` state after its service account keys were moved to a `SecretProviderClass` during an upgrade.** |
| **585134138** | **Security fix for Apigee. [`SetDialogflowResponse`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/set-dialogflow-response-policy) no longer evaluates message templates in values taken from `JSONPath`, `Header`, or `Ref` elements; text such as `{variable}` in those values is returned verbatim. Templates in the `Value` element are still evaluated.** |
| **584904476** | **Security fix for Apigee. Confined Cassandra backup-and-restore (`apigee-hybrid-cassandra-client`) archive extraction to the designated restore directory.** |
| **584406721** | **Debug traces of `EventFlow` Server-Sent Events (SSE) proxies show the step that ends each event pass as `EventFlowPause` instead of a generated lambda class name.** |
| **582604902** | **Fixed an issue where Cassandra non-CSI backup and restore operations in `apigee-hybrid-cassandra-client` didn't close all CQL connections after use.** |
| **573369409** | **Fixed an issue where Apigee Connect agent metrics (`apigee.googleapis.com/connectagent/*`) were scraped but weren't exported to Cloud Monitoring.** |
| **573312848** | **Fixed an issue where `VerifyAPIKey` and `VerifyAccessToken` failed with an internal error when a request matched an LLM operation without a model in the API product; the `apiproduct.operation.llmTokenQuota.model` flow variable isn't set in that case.** |
| **571801004** | **Fixed an issue where `envoy/redis/*` metrics were missing by removing the `prometheus.io/type` annotation from the `apigee-redis-envoy` and `apigee-valkey-envoy` pods.** |
| **565812002** | **Apigee hybrid now supports a configurable composite `<CacheKey>` in the [`SemanticCacheLookup`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-lookup-policy) and [`SemanticCachePopulate`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-populate-policy) policies to isolate cache partitions across tenants, users, and models.** |
| **489829192** | **Apigee runtime queue wait-time metrics (`server_nio` states `main_task_wait_time`, `netty_task_wait_time`, and `nio_task_wait_time`) report `0` when fewer than 10 tasks run in a 60-second interval, preventing a few heavy tasks at pod startup from triggering Horizontal Pod Autoscaler (HPA) scale-outs. To restore the previous behavior, set `conf_threadpool_low.task.threshold` and `conf_http_HTTPTransport.nio.metric.threshold` to `-1` under `runtime.cwcAppend` in your `overrides.yaml` file. For an example of `runtime.cwcAppend`, see [Configure target timeout limit](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/configure-target-timeout-limit).** |
| **436041866** | **Fixed an issue where `apigee-runtime` NIO client error logs (such as `eof unexpected` and `onConnectTimeout`) were missing `messageId` and `trackingId`.** |
| **434379645** | **Fixed an issue where long HTTP `User-Agent` headers caused high Message Processor CPU utilization from regular-expression backtracking. Apigee hybrid truncates `User-Agent` strings longer than 256 characters before analytics parsing. To change this limit (up to `2048`), set `conf_analytics_com.apigee.ax.useragent.max.length` under `runtime.cwcAppend` in your `overrides.yaml` file; for an example, see [Configure target timeout limit](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/configure-target-timeout-limit).** |
| **427930029** | **Fixed an issue where `SemanticCacheLookup` stopped responding when its cache didn't exist; the request continues to the target as on a cache miss.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-145366](https://nvd.nist.gov/vuln/detail/CVE-2026-145366) * [CVE-2026-145367](https://nvd.nist.gov/vuln/detail/CVE-2026-145367) * [CVE-2026-145368](https://nvd.nist.gov/vuln/detail/CVE-2026-145368) * [CVE-2026-145369](https://nvd.nist.gov/vuln/detail/CVE-2026-145369) * [CVE-2026-145370](https://nvd.nist.gov/vuln/detail/CVE-2026-145370) * [CVE-2026-145371](https://nvd.nist.gov/vuln/detail/CVE-2026-145371) * [CVE-2026-145372](https://nvd.nist.gov/vuln/detail/CVE-2026-145372) * [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/CVE-2026-18374) * [CVE-2026-19499](https://nvd.nist.gov/vuln/detail/CVE-2026-19499) * [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/CVE-2026-19542) * [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/CVE-2026-5435) * [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/CVE-2026-6238) * [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/CVE-2026-6368) * [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/CVE-2026-6791) * [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/CVE-2026-77117) * [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/CVE-2026-80489) * [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/CVE-2026-8674) * [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/CVE-2026-86805) * [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/CVE-2026-89092) * [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/CVE-2026-95818) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) * [CVE-2026-97399](https://nvd.nist.gov/vuln/detail/CVE-2026-97399) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-145366](https://nvd.nist.gov/vuln/detail/CVE-2026-145366) * [CVE-2026-145367](https://nvd.nist.gov/vuln/detail/CVE-2026-145367) * [CVE-2026-145368](https://nvd.nist.gov/vuln/detail/CVE-2026-145368) * [CVE-2026-145369](https://nvd.nist.gov/vuln/detail/CVE-2026-145369) * [CVE-2026-145370](https://nvd.nist.gov/vuln/detail/CVE-2026-145370) * [CVE-2026-145371](https://nvd.nist.gov/vuln/detail/CVE-2026-145371) * [CVE-2026-145372](https://nvd.nist.gov/vuln/detail/CVE-2026-145372) * [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/CVE-2026-18374) * [CVE-2026-19499](https://nvd.nist.gov/vuln/detail/CVE-2026-19499) * [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/CVE-2026-19542) * [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/CVE-2026-5435) * [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/CVE-2026-6238) * [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/CVE-2026-6368) * [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/CVE-2026-6791) * [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/CVE-2026-77117) * [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/CVE-2026-80489) * [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/CVE-2026-8674) * [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/CVE-2026-86805) * [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/CVE-2026-89092) * [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/CVE-2026-95818) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) * [CVE-2026-97399](https://nvd.nist.gov/vuln/detail/CVE-2026-97399) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |

---
## 2026-12-08

### v1.17.7

On December 8, 2026, we released an updated version of the Apigee hybrid
software, v1.17.7.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.17.7](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Change

**The runtime continues to use `ApigeeValkey` (`ApigeeRedis` remains installed)**

Apigee hybrid v1.17.7 makes no further change to the
[Valkey migration](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/upgrade#valkey-patch-sequence)
introduced in v1.17.4. As in v1.17.4, the runtime uses the `ApigeeValkey`
resource as its key-value store with
[`ao.args.valkeyBackend`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/config-prop-ref#ao-args-valkeybackend)
set to `true` by default, and the `ApigeeRedis` resource and `apigee-redis`
chart remain installed and aren't removed in v1.17.7. Keep the `apigee-redis`
chart installed and continue to upgrade it with the other charts, because a
rollback needs it.

If you upgrade directly from v1.17.3 (or v1.16.13 or a later 1.16 version) to
v1.17.7, follow the Valkey cutover steps described for v1.17.4 in
[Prepare to move the runtime to Valkey](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/upgrade#prepare-valkey-cutover):

* Make sure that your cluster runs v1.17.3 or a later 1.17 version, or
  v1.16.13 or a later 1.16 version. If it doesn't, the `apigee-operator` chart
  stops the upgrade with an error.
* In your overrides file, add a `valkey` block with the same properties and
  values as your `redis` block, except the `redis.image` properties.
* After you upgrade the Apigee operator, install the `apigee-valkey` chart and
  wait until the `ApigeeValkey` resource named `default` is running. Keep the
  `apigee-redis` chart installed.

When upgrading from a release earlier than v1.17.4 moves the runtime to
`ApigeeValkey`, the rate-limit counters reset to zero. While the runtime pods
restart, the old and new pods keep separate counters, so the runtime can
briefly allow more requests than a rate limit permits. Plan the upgrade for a
time with low traffic.

### Issue

**Known issue: `JavaCallout` outbound HTTPS calls fail with `AccessControlException`**

In Apigee hybrid v1.17.7, `JavaCallout` policies that make outbound HTTPS
requests using `HttpsURLConnection` or `SSLSocket` fail with
`AccessControlException` (`modifyThreadGroup`) due to the sandbox hardening in
bug `579642568`. If your API proxies rely on outbound HTTPS requests from
`JavaCallout` policies, stay on v1.17.6 or use a `ServiceCallout` policy. For
more information, see
[Known Issue 594238478](https://docs.cloud.google.com/apigee/docs/release/known-issues#594238478).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **593111113** | **Fixed an issue where legacy MCP proxies on multi-hostname environment groups failed with HTTP `500` on tool-level OAuth Protected Resource Metadata requests.** |
| **592837233** | **Updated the `ca-certificates` package metadata in the `apigee-runtime`, `apigee-synchronizer`, `apigee-mart-server`, `apigee-mint-task-scheduler`, `apigee-hybrid-cassandra`, `apigee-hybrid-cassandra-client`, `apigee-redis`, and `apigee-valkey` images to match the shipped version (`20250419~deb12u2`), resolving false-positive image scanner reports of [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943).** |
| **592636106** | **Security fix for Apigee. Upgraded Eclipse Temurin 17 JRE to `17.0.21.1.0+2-0` in the `apigee-runtime`, `apigee-mart-server`, `apigee-synchronizer`, and `apigee-mint-task-scheduler` images to remediate [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938), [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939), and [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940).** |
| **591190905** | **Apigee hybrid Java components (including `apigee-runtime`, `apigee-synchronizer`, and `apigee-mart-server`) pass `-XX:+ExitOnOutOfMemoryError` by default so Kubernetes restarts pods on JVM `OutOfMemoryError` events. Fixed the Message Processor analytics collector to requeue rejected batches without throwing `Queue full` errors and to recover drainer executors after fatal scheduling or logging errors.** |
| **589954878** | **Fixed an issue where an environment or organization remained in the `releasing` state after its service account keys were moved to a `SecretProviderClass` during an upgrade.** |
| **584904476** | **Security fix for Apigee. Confined Cassandra backup-and-restore (`apigee-hybrid-cassandra-client`) archive extraction to the designated restore directory.** |
| **584406721** | **Debug traces of `EventFlow` Server-Sent Events (SSE) proxies show the step that ends each event pass as `EventFlowPause` instead of a generated lambda class name.** |
| **582789138** | **Apigee hybrid validates `ProxyEndpoint` `EventFlow` configurations at deployment and rejects misplaced or invalid `<KeepAlive>` elements. Apigee hybrid doesn't execute `<KeepAlive>` elements at runtime.** |
| **582604902** | **Fixed an issue where Cassandra non-CSI backup and restore operations in `apigee-hybrid-cassandra-client` didn't close all CQL connections after use.** |
| **579642568** | **Security fix for Apigee. Fixed a Jython sandbox escape and hardened `<JythonURL>` Python policy deployment and child classloader confinement with bytecode verification and restricted `python:*` grants. Apigee hybrid evaluates Java callout tasks on shared JDK pools (such as `CompletableFuture.supplyAsync` and `parallelStream`) against the global security policy and blocks creating platform threads directly or from shared-pool workers. Warning: In v1.17.7, this change breaks outbound `HttpsURLConnection` and `SSLSocket` calls from `JavaCallout` policies with `AccessControlException` (`modifyThreadGroup`); see [Known Issue 594238478](https://docs.cloud.google.com/apigee/docs/release/known-issues#594238478).** |
| **573369409** | **Fixed an issue where Apigee Connect agent metrics (`apigee.googleapis.com/connectagent/*`) were scraped but weren't exported to Cloud Monitoring.** |
| **573312848** | **Fixed an issue where `VerifyAPIKey` and `VerifyAccessToken` failed with an internal error when a request matched an LLM operation without a model in the API product; the `apiproduct.operation.llmTokenQuota.model` flow variable isn't set in that case.** |
| **571801004** | **Fixed an issue where `envoy/redis/*` metrics were missing by removing the `prometheus.io/type` annotation from the `apigee-redis-envoy` and `apigee-valkey-envoy` pods.** |
| **565812002** | **Apigee hybrid now supports a configurable composite `<CacheKey>` in the [`SemanticCacheLookup`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-lookup-policy) and [`SemanticCachePopulate`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-populate-policy) policies to isolate cache partitions across tenants, users, and models.** |
| **489829192** | **Apigee runtime queue wait-time metrics (`server_nio` states `main_task_wait_time`, `netty_task_wait_time`, and `nio_task_wait_time`) report `0` when fewer than 10 tasks run in a 60-second interval, preventing a few heavy tasks at pod startup from triggering Horizontal Pod Autoscaler (HPA) scale-outs. To restore the previous behavior, set `conf_threadpool_low.task.threshold` and `conf_http_HTTPTransport.nio.metric.threshold` to `-1` under `runtime.cwcAppend` in your `overrides.yaml` file. For an example of `runtime.cwcAppend`, see [Configure target timeout limit](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/configure-target-timeout-limit).** |
| **436041866** | **Fixed an issue where `apigee-runtime` NIO client error logs (such as `eof unexpected` and `onConnectTimeout`) were missing `messageId` and `trackingId`.** |
| **434379645** | **Fixed an issue where long HTTP `User-Agent` headers caused high Message Processor CPU utilization from regular-expression backtracking. Apigee hybrid truncates `User-Agent` strings longer than 256 characters before analytics parsing. To change this limit (up to `2048`), set `conf_analytics_com.apigee.ax.useragent.max.length` under `runtime.cwcAppend` in your `overrides.yaml` file; for an example, see [Configure target timeout limit](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/configure-target-timeout-limit).** |
| **427930029** | **Fixed an issue where `SemanticCacheLookup` stopped responding when its cache didn't exist; the request continues to the target as on a cache miss.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938) * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938) * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938) * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938) * [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) * [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940) |

---
## 2026-12-04

### v1.15.12

On December 4, 2026, we released an updated version of the Apigee hybrid
software, v1.15.12.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.15.12](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Breaking

**JWKS endpoints must present a trusted TLS certificate**

In Apigee hybrid v1.15.12, the security fix for issue 579641399 enforces TLS
certificate and hostname verification when the `VerifyJWT`, `VerifyJWS`, and
`GenerateJWT` policies fetch a JWKS from the `uri` or `uriRef` attribute of the
[`<JWKS>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/verify-jwt-policy#publickeyjwks)
element. In earlier releases, the runtime accepted the JWKS even when the
endpoint's certificate failed verification, which allowed an on-path attacker
to serve a forged JWKS and sign tokens that passed verification. The same change
is included in Apigee hybrid v1.17.6, v1.16.15, and v1.14.11.

If the JWKS endpoint presents a self-signed certificate, a certificate issued by
a private certificate authority (CA), or a certificate that isn't valid for the
hostname in the URI, the runtime no longer loads the JWKS and the policy fails. For example, `VerifyJWT` fails with the
`steps.jwt.InvalidKeyConfiguration` fault (HTTP `401`). JWKS endpoints that
present a certificate from a publicly trusted CA, and JWKS URIs that use plain
`http`, aren't affected.

If your JWKS endpoint uses a private CA or a self-signed certificate, do one of
the following before you upgrade:

* Serve the JWKS endpoint with a certificate issued by a publicly trusted CA
  that is valid for the hostname in the JWKS URI.
* Fetch the JWKS with a
  [`ServiceCallout`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/service-callout-policy)
  policy whose
  [`<HTTPTargetConnection><SSLInfo>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/service-callout-policy#sslinfo)
  element sets `<Enforce>true</Enforce>` and a `<TrustStore>` that contains
  your CA certificate. Store the JWKS JSON with the
  [`PopulateCache`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/populate-cache-policy)
  policy, with an
  [`<ExpirySettings>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/populate-cache-policy#ExpirySettingsElement)
  expiry that matches your key rotation schedule, read it back with the
  [`LookupCache`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/lookup-cache-policy)
  policy, and pass it to the JWT or JWS policy in a flow variable with
  `<PublicKey><JWKS ref="VARIABLE"/></PublicKey>`. For information about
  truststores, see
  [Options for configuring TLS](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/options-configuring-tls).

To temporarily restore the previous behavior, set
`conf_feature-flags_jwt.utils.use.trustAll.certs.reattempt` to `true` under
`runtime.cwcAppend` in your `overrides.yaml` file (see
[Configure target timeout limit](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/configure-target-timeout-limit)
for an example of `runtime.cwcAppend`).

**Warning:** Setting `conf_feature-flags_jwt.utils.use.trustAll.certs.reattempt`
to `true` disables certificate and hostname verification for every JWKS fetch
whose first attempt fails, for any reason, and reopens the vulnerability. Use
it only until your JWKS endpoint presents a trusted certificate or your proxies
use the `ServiceCallout` pattern.

### Change

**The runtime continues to use `ApigeeValkey` (`ApigeeRedis` remains installed)**

Apigee hybrid v1.15.12 makes no further change to the
[Valkey migration](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade#valkey-patch-sequence)
introduced in v1.15.11. As in v1.15.11, the runtime uses the `ApigeeValkey`
resource as its key-value store with
[`ao.args.valkeyBackend`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#ao-args-valkeybackend)
set to `true` by default, and the `ApigeeRedis` resource and `apigee-redis`
chart remain installed and are not removed in v1.15.12. Keep the `apigee-redis`
chart installed and continue to upgrade it with the other charts, because a
rollback needs it.

If you upgrade directly from v1.15.10 to v1.15.12, follow the Valkey cutover
steps described for v1.15.11 in
[Prepare to move the runtime to Valkey](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade#prepare-valkey-cutover):

* Make sure that your cluster runs v1.15.10 or a later 1.15 version. If you
  upgrade from v1.14, upgrade to v1.15.10 first. Otherwise, the
  `apigee-operator` chart stops the upgrade with an error.
* In your overrides file, add a `valkey` block with the same properties and
  values as your `redis` block, except the `redis.image` properties.
* After you upgrade the Apigee operator, install the `apigee-valkey` chart and
  wait until the `ApigeeValkey` resource named `default` is running. Keep the
  `apigee-redis` chart installed.

When upgrading from a release earlier than v1.15.11 moves the runtime to
`ApigeeValkey`, the rate-limit counters reset to zero. While the runtime pods
restart, the old and new pods keep separate counters, so the runtime can
briefly allow more requests than a rate limit permits. Plan the upgrade for a
time with low traffic.

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **591190905** | **Apigee hybrid runtime Message Processors now pass `-XX:+ExitOnOutOfMemoryError` by default so Kubernetes restarts pods cleanly on JVM `OutOfMemoryError` events.** |
| **591152099** | **Fixed an issue where the `apigee-valkey-envoy-readiness` init container of the runtime pod ignored the [`hub`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#hub) and [`runtime.image.url`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#runtime-image-url) properties and used a default image.** |
| **586590981** | **Fixed an issue where `apigee-watcher` status reports for instances with many environments and environment groups exceeded the 7 MB request size system limit and caused the Deployments API to report `ERROR`.** |
| **579641399** | **Security fix for Apigee. Enforced TLS certificate and hostname verification when fetching a JWKS from a URI. JWKS endpoints that use a self-signed or private-CA certificate require action; see the breaking change for this release.** |
| **489829192** | **Apigee runtime queue wait-time metrics (`server_nio` states `main_task_wait_time`, `netty_task_wait_time`, and `nio_task_wait_time`) now report `0` when fewer than 10 tasks run in a 60-second interval, preventing a few heavy tasks at pod startup from driving Horizontal Pod Autoscaler (HPA) scale-outs. To restore the previous behavior, set `conf_threadpool_low.task.threshold` and `conf_http_HTTPTransport.nio.metric.threshold` to `-1` under `runtime.cwcAppend` in your `overrides.yaml` file (see [Configure target timeout limit](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/configure-target-timeout-limit) for an example of `runtime.cwcAppend`).** |
| **443636823** | **Fixed an issue where `apigee-redis-envoy` wrote unstructured `INFO` logs to `stderr`, causing them to be ingested with `ERROR` severity in Cloud Logging.** |
| **436041866** | **Fixed an issue where `apigee-runtime` NIO client error logs (such as `eof unexpected` and `onConnectTimeout`) were missing `messageId` and `trackingId`.** |
| **434379645** | **Fixed an issue where long HTTP `User-Agent` headers caused high Message Processor CPU utilization from regular-expression backtracking by truncating `User-Agent` strings longer than 256 characters before analytics parsing (configurable up to `2048` by setting `conf_analytics_com.apigee.ax.useragent.max.length` under `runtime.cwcAppend` in your `overrides.yaml` file; see [Configure target timeout limit](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/configure-target-timeout-limit) for an example of `runtime.cwcAppend`).** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-107364](https://nvd.nist.gov/vuln/detail/CVE-2026-107364) * [CVE-2026-107884](https://nvd.nist.gov/vuln/detail/CVE-2026-107884) * [CVE-2026-111423](https://nvd.nist.gov/vuln/detail/CVE-2026-111423) * [CVE-2026-112314](https://nvd.nist.gov/vuln/detail/CVE-2026-112314) * [CVE-2026-112315](https://nvd.nist.gov/vuln/detail/CVE-2026-112315) * [CVE-2026-112316](https://nvd.nist.gov/vuln/detail/CVE-2026-112316) * [CVE-2026-112317](https://nvd.nist.gov/vuln/detail/CVE-2026-112317) * [CVE-2026-112318](https://nvd.nist.gov/vuln/detail/CVE-2026-112318) * [CVE-2026-112319](https://nvd.nist.gov/vuln/detail/CVE-2026-112319) * [CVE-2026-112320](https://nvd.nist.gov/vuln/detail/CVE-2026-112320) * [CVE-2026-112321](https://nvd.nist.gov/vuln/detail/CVE-2026-112321) * [CVE-2026-112322](https://nvd.nist.gov/vuln/detail/CVE-2026-112322) * [CVE-2026-112323](https://nvd.nist.gov/vuln/detail/CVE-2026-112323) * [CVE-2026-116303](https://nvd.nist.gov/vuln/detail/CVE-2026-116303) * [CVE-2026-116304](https://nvd.nist.gov/vuln/detail/CVE-2026-116304) * [CVE-2026-116306](https://nvd.nist.gov/vuln/detail/CVE-2026-116306) * [CVE-2026-116307](https://nvd.nist.gov/vuln/detail/CVE-2026-116307) * [CVE-2026-116308](https://nvd.nist.gov/vuln/detail/CVE-2026-116308) * [CVE-2026-116309](https://nvd.nist.gov/vuln/detail/CVE-2026-116309) * [CVE-2026-116310](https://nvd.nist.gov/vuln/detail/CVE-2026-116310) * [CVE-2026-116311](https://nvd.nist.gov/vuln/detail/CVE-2026-116311) * [CVE-2026-116312](https://nvd.nist.gov/vuln/detail/CVE-2026-116312) * [CVE-2026-116314](https://nvd.nist.gov/vuln/detail/CVE-2026-116314) * [CVE-2026-116315](https://nvd.nist.gov/vuln/detail/CVE-2026-116315) * [CVE-2026-116316](https://nvd.nist.gov/vuln/detail/CVE-2026-116316) * [CVE-2026-116317](https://nvd.nist.gov/vuln/detail/CVE-2026-116317) * [CVE-2026-116319](https://nvd.nist.gov/vuln/detail/CVE-2026-116319) * [CVE-2026-116320](https://nvd.nist.gov/vuln/detail/CVE-2026-116320) * [CVE-2026-116321](https://nvd.nist.gov/vuln/detail/CVE-2026-116321) * [CVE-2026-116323](https://nvd.nist.gov/vuln/detail/CVE-2026-116323) * [CVE-2026-116325](https://nvd.nist.gov/vuln/detail/CVE-2026-116325) * [CVE-2026-116326](https://nvd.nist.gov/vuln/detail/CVE-2026-116326) * [CVE-2026-116327](https://nvd.nist.gov/vuln/detail/CVE-2026-116327) * [CVE-2026-116328](https://nvd.nist.gov/vuln/detail/CVE-2026-116328) * [CVE-2026-116330](https://nvd.nist.gov/vuln/detail/CVE-2026-116330) * [CVE-2026-116331](https://nvd.nist.gov/vuln/detail/CVE-2026-116331) * [CVE-2026-116332](https://nvd.nist.gov/vuln/detail/CVE-2026-116332) * [CVE-2026-116333](https://nvd.nist.gov/vuln/detail/CVE-2026-116333) * [CVE-2026-116335](https://nvd.nist.gov/vuln/detail/CVE-2026-116335) * [CVE-2026-116336](https://nvd.nist.gov/vuln/detail/CVE-2026-116336) * [CVE-2026-118380](https://nvd.nist.gov/vuln/detail/CVE-2026-118380) * [CVE-2026-11850](https://nvd.nist.gov/vuln/detail/CVE-2026-11850) * [CVE-2026-119079](https://nvd.nist.gov/vuln/detail/CVE-2026-119079) * [CVE-2026-120139](https://nvd.nist.gov/vuln/detail/CVE-2026-120139) * [CVE-2026-120141](https://nvd.nist.gov/vuln/detail/CVE-2026-120141) * [CVE-2026-120142](https://nvd.nist.gov/vuln/detail/CVE-2026-120142) * [CVE-2026-120143](https://nvd.nist.gov/vuln/detail/CVE-2026-120143) * [CVE-2026-120145](https://nvd.nist.gov/vuln/detail/CVE-2026-120145) * [CVE-2026-120146](https://nvd.nist.gov/vuln/detail/CVE-2026-120146) * [CVE-2026-120147](https://nvd.nist.gov/vuln/detail/CVE-2026-120147) * [CVE-2026-120148](https://nvd.nist.gov/vuln/detail/CVE-2026-120148) * [CVE-2026-120149](https://nvd.nist.gov/vuln/detail/CVE-2026-120149) * [CVE-2026-120150](https://nvd.nist.gov/vuln/detail/CVE-2026-120150) * [CVE-2026-120151](https://nvd.nist.gov/vuln/detail/CVE-2026-120151) * [CVE-2026-120152](https://nvd.nist.gov/vuln/detail/CVE-2026-120152) * [CVE-2026-120153](https://nvd.nist.gov/vuln/detail/CVE-2026-120153) * [CVE-2026-120154](https://nvd.nist.gov/vuln/detail/CVE-2026-120154) * [CVE-2026-14661](https://nvd.nist.gov/vuln/detail/CVE-2026-14661) * [CVE-2026-16237](https://nvd.nist.gov/vuln/detail/CVE-2026-16237) * [CVE-2026-16240](https://nvd.nist.gov/vuln/detail/CVE-2026-16240) * [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/CVE-2026-18374) * [CVE-2026-18447](https://nvd.nist.gov/vuln/detail/CVE-2026-18447) * [CVE-2026-19499](https://nvd.nist.gov/vuln/detail/CVE-2026-19499) * [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/CVE-2026-19542) * [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/CVE-2026-5435) * [CVE-2026-58055](https://nvd.nist.gov/vuln/detail/CVE-2026-58055) * [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/CVE-2026-6238) * [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/CVE-2026-6368) * [CVE-2026-6460](https://nvd.nist.gov/vuln/detail/CVE-2026-6460) * [CVE-2026-6467](https://nvd.nist.gov/vuln/detail/CVE-2026-6467) * [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/CVE-2026-6791) * [CVE-2026-71199](https://nvd.nist.gov/vuln/detail/CVE-2026-71199) * [CVE-2026-71200](https://nvd.nist.gov/vuln/detail/CVE-2026-71200) * [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/CVE-2026-77117) * [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/CVE-2026-80489) * [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/CVE-2026-8674) * [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/CVE-2026-86805) * [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/CVE-2026-89092) * [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/CVE-2026-95818) * [CVE-2026-97399](https://nvd.nist.gov/vuln/detail/CVE-2026-97399) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-141524](https://nvd.nist.gov/vuln/detail/CVE-2026-141524) * [CVE-2026-141525](https://nvd.nist.gov/vuln/detail/CVE-2026-141525) * [CVE-2026-141526](https://nvd.nist.gov/vuln/detail/CVE-2026-141526) * [CVE-2026-141527](https://nvd.nist.gov/vuln/detail/CVE-2026-141527) * [CVE-2026-141528](https://nvd.nist.gov/vuln/detail/CVE-2026-141528) * [CVE-2026-141529](https://nvd.nist.gov/vuln/detail/CVE-2026-141529) * [CVE-2026-141530](https://nvd.nist.gov/vuln/detail/CVE-2026-141530) * [CVE-2026-141531](https://nvd.nist.gov/vuln/detail/CVE-2026-141531) * [CVE-2026-141532](https://nvd.nist.gov/vuln/detail/CVE-2026-141532) * [CVE-2026-141535](https://nvd.nist.gov/vuln/detail/CVE-2026-141535) * [CVE-2026-141536](https://nvd.nist.gov/vuln/detail/CVE-2026-141536) * [CVE-2026-141537](https://nvd.nist.gov/vuln/detail/CVE-2026-141537) * [CVE-2026-141538](https://nvd.nist.gov/vuln/detail/CVE-2026-141538) * [CVE-2026-141539](https://nvd.nist.gov/vuln/detail/CVE-2026-141539) |

---
## 2026-12-03

### v1.16.15

On December 3, 2026, we released an updated version of the Apigee hybrid
software, v1.16.15.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.16.15](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Breaking

**JWKS endpoints must present a trusted TLS certificate**

In Apigee hybrid v1.16.15, the security fix for issue 579641399 enforces TLS
certificate and hostname verification when the `VerifyJWT`, `VerifyJWS`, and
`GenerateJWT` policies fetch a JWKS from the `uri` or `uriRef` attribute of the
[`<JWKS>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/verify-jwt-policy#publickeyjwks)
element. In earlier releases, the runtime accepted the JWKS even when the
endpoint's certificate failed verification, which allowed an on-path attacker
to serve a forged JWKS and sign tokens that passed verification. The same change
is included in Apigee hybrid v1.17.6, v1.15.12, and v1.14.11.

If the JWKS endpoint presents a self-signed certificate, a certificate issued by
a private certificate authority (CA), or a certificate that isn't valid for the
hostname in the URI, the runtime no longer loads the JWKS and the policy fails. For example, `VerifyJWT` fails with the
`steps.jwt.InvalidKeyConfiguration` fault (HTTP `401`). JWKS endpoints that
present a certificate from a publicly trusted CA, and JWKS URIs that use plain
`http`, aren't affected.

If your JWKS endpoint uses a private CA or a self-signed certificate, do one of
the following before you upgrade:

* Serve the JWKS endpoint with a certificate issued by a publicly trusted CA
  that is valid for the hostname in the JWKS URI.
* Fetch the JWKS with a
  [`ServiceCallout`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/service-callout-policy)
  policy whose
  [`<HTTPTargetConnection><SSLInfo>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/service-callout-policy#sslinfo)
  element sets `<Enforce>true</Enforce>` and a `<TrustStore>` that contains
  your CA certificate. Store the JWKS JSON with the
  [`PopulateCache`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/populate-cache-policy)
  policy, with an
  [`<ExpirySettings>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/populate-cache-policy#ExpirySettingsElement)
  expiry that matches your key rotation schedule, read it back with the
  [`LookupCache`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/lookup-cache-policy)
  policy, and pass it to the JWT or JWS policy in a flow variable with
  `<PublicKey><JWKS ref="VARIABLE"/></PublicKey>`. For information about
  truststores, see
  [Options for configuring TLS](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/options-configuring-tls).

To temporarily restore the previous behavior, set
`conf_feature-flags_jwt.utils.use.trustAll.certs.reattempt` to `true` under
`runtime.cwcAppend` in your `overrides.yaml` file (see
[Configure target timeout limit](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/configure-target-timeout-limit)
for an example of `runtime.cwcAppend`).

**Warning:** Setting `conf_feature-flags_jwt.utils.use.trustAll.certs.reattempt`
to `true` disables certificate and hostname verification for every JWKS fetch
whose first attempt fails, for any reason, and reopens the vulnerability. Use
it only until your JWKS endpoint presents a trusted certificate or your proxies
use the `ServiceCallout` pattern.

### Change

**The runtime continues to use `ApigeeValkey` (`ApigeeRedis` remains installed)**

Apigee hybrid v1.16.15 makes no further change to the Valkey migration
introduced in v1.16.14. As in v1.16.14, the runtime uses the `ApigeeValkey`
resource as its key-value store with
[`ao.args.valkeyBackend`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/config-prop-ref#ao-args-valkeybackend)
set to `true` by default, and the `ApigeeRedis` resource and `apigee-redis`
chart remain installed and are not removed in v1.16.15. Keep the `apigee-redis`
chart installed and continue to upgrade it with the other charts, because a
rollback needs it.

If you upgrade directly from v1.16.13 (or v1.15.10 or a later 1.15 version) to
v1.16.15, follow the Valkey cutover steps described for v1.16.14 in
[Prepare to move the runtime to Valkey](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade#prepare-valkey-cutover):

* Make sure that your cluster runs v1.16.13 or a later 1.16 version, or
  v1.15.10 or a later 1.15 version. If it doesn't, the `apigee-operator` chart
  stops the upgrade with an error.
* In your overrides file, add a `valkey` block with the same properties and
  values as your `redis` block, except the `redis.image` properties.
* After you upgrade the Apigee operator, install the `apigee-valkey` chart and
  wait until the `ApigeeValkey` resource named `default` is running. Keep the
  `apigee-redis` chart installed.

When upgrading from a release earlier than v1.16.14 moves the runtime to
`ApigeeValkey`, the rate-limit counters reset to zero. While the runtime pods
restart, the old and new pods keep separate counters, so the runtime can
briefly allow more requests than a rate limit permits. Plan the upgrade for a
time with low traffic.

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **591152099** | **Fixed an issue where the `apigee-valkey-envoy-readiness` init container of the runtime pod ignored the [`hub`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/config-prop-ref#hub) and [`runtime.image.url`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/config-prop-ref#runtime-image-url) properties and used a default image.** |
| **586590981** | **Fixed an issue where `apigee-watcher` status reports for instances with many environments and environment groups exceeded the 7 MB request size system limit and caused the Deployments API to report `ERROR`.** |
| **583672651** | **Fixed a connection count leak in the `apigee-runtime` HTTP server on management ports (for example, `8843`) that could inflate the Horizontal Pod Autoscaler (HPA) `AverageValue` metric and pin runtime replicas at `maxReplicas`.** |
| **582790971** | **Fixed an issue where debug sessions could show unmasked payloads, query parameters, headers, or flow variables when another session or a masking error intervened.** |
| **582790249** | **Fixed an issue where debug traces dropped the `Execution` entry of a policy that failed with an exception that had no message.** |
| **582789138** | **Added the `response.event.stream.state` and `response.event.stream.content.length` flow variables on Server-Sent Events (SSE) `EventFlow` responses, readable in `PostClientFlow` so a `MessageLogging` policy can distinguish `COMPLETE`, `UPSTREAM_ABORT`, `DOWNSTREAM_ABORT`, and `TIMEOUT` terminations and log bytes sent.** |
| **579642864** | **Security fix for Apigee. Fixed an OAuth 2.0 `redirect_uri` validation bypass in non-strict sub-resource matching and enforced `<EnforceStrictCallbackURI>` on `GenerateAuthorizationCode` policies.** |
| **579642568** | **Security fix for Apigee. Fixed a Jython sandbox escape.** |
| **579641399** | **Security fix for Apigee. Enforced TLS certificate and hostname verification when fetching a JWKS from a URI. JWKS endpoints that use a self-signed or private-CA certificate require action; see the breaking change for this release.** |
| **579640924** | **Security fix for Apigee. Hardened the `JavaCallout`, `Script`, and `JavaScript` policy sandboxes.** |
| **579213551** | **Fixed Message Processor memory leaks and `OutOfMemoryError` issues when compiling and validating large OpenAPI 3.0 specifications in `OASValidation` policies, deploying proxies, reloading environments, and deleting environments. Recursive schemas in `OASValidation` policies now report a validation failure instead of causing a stack overflow.** |
| **443636823** | **Fixed an issue where `apigee-redis-envoy` wrote unstructured `INFO` logs to `stderr`, causing them to be ingested with `ERROR` severity in Cloud Logging.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerability:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerability:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-107364](https://nvd.nist.gov/vuln/detail/CVE-2026-107364) * [CVE-2026-107884](https://nvd.nist.gov/vuln/detail/CVE-2026-107884) * [CVE-2026-111423](https://nvd.nist.gov/vuln/detail/CVE-2026-111423) * [CVE-2026-112314](https://nvd.nist.gov/vuln/detail/CVE-2026-112314) * [CVE-2026-112315](https://nvd.nist.gov/vuln/detail/CVE-2026-112315) * [CVE-2026-112316](https://nvd.nist.gov/vuln/detail/CVE-2026-112316) * [CVE-2026-112317](https://nvd.nist.gov/vuln/detail/CVE-2026-112317) * [CVE-2026-112318](https://nvd.nist.gov/vuln/detail/CVE-2026-112318) * [CVE-2026-112319](https://nvd.nist.gov/vuln/detail/CVE-2026-112319) * [CVE-2026-112320](https://nvd.nist.gov/vuln/detail/CVE-2026-112320) * [CVE-2026-112321](https://nvd.nist.gov/vuln/detail/CVE-2026-112321) * [CVE-2026-112322](https://nvd.nist.gov/vuln/detail/CVE-2026-112322) * [CVE-2026-112323](https://nvd.nist.gov/vuln/detail/CVE-2026-112323) * [CVE-2026-116303](https://nvd.nist.gov/vuln/detail/CVE-2026-116303) * [CVE-2026-116304](https://nvd.nist.gov/vuln/detail/CVE-2026-116304) * [CVE-2026-116306](https://nvd.nist.gov/vuln/detail/CVE-2026-116306) * [CVE-2026-116307](https://nvd.nist.gov/vuln/detail/CVE-2026-116307) * [CVE-2026-116308](https://nvd.nist.gov/vuln/detail/CVE-2026-116308) * [CVE-2026-116309](https://nvd.nist.gov/vuln/detail/CVE-2026-116309) * [CVE-2026-116310](https://nvd.nist.gov/vuln/detail/CVE-2026-116310) * [CVE-2026-116311](https://nvd.nist.gov/vuln/detail/CVE-2026-116311) * [CVE-2026-116312](https://nvd.nist.gov/vuln/detail/CVE-2026-116312) * [CVE-2026-116314](https://nvd.nist.gov/vuln/detail/CVE-2026-116314) * [CVE-2026-116315](https://nvd.nist.gov/vuln/detail/CVE-2026-116315) * [CVE-2026-116316](https://nvd.nist.gov/vuln/detail/CVE-2026-116316) * [CVE-2026-116317](https://nvd.nist.gov/vuln/detail/CVE-2026-116317) * [CVE-2026-116319](https://nvd.nist.gov/vuln/detail/CVE-2026-116319) * [CVE-2026-116320](https://nvd.nist.gov/vuln/detail/CVE-2026-116320) * [CVE-2026-116321](https://nvd.nist.gov/vuln/detail/CVE-2026-116321) * [CVE-2026-116323](https://nvd.nist.gov/vuln/detail/CVE-2026-116323) * [CVE-2026-116325](https://nvd.nist.gov/vuln/detail/CVE-2026-116325) * [CVE-2026-116326](https://nvd.nist.gov/vuln/detail/CVE-2026-116326) * [CVE-2026-116327](https://nvd.nist.gov/vuln/detail/CVE-2026-116327) * [CVE-2026-116328](https://nvd.nist.gov/vuln/detail/CVE-2026-116328) * [CVE-2026-116330](https://nvd.nist.gov/vuln/detail/CVE-2026-116330) * [CVE-2026-116331](https://nvd.nist.gov/vuln/detail/CVE-2026-116331) * [CVE-2026-116332](https://nvd.nist.gov/vuln/detail/CVE-2026-116332) * [CVE-2026-116333](https://nvd.nist.gov/vuln/detail/CVE-2026-116333) * [CVE-2026-116335](https://nvd.nist.gov/vuln/detail/CVE-2026-116335) * [CVE-2026-116336](https://nvd.nist.gov/vuln/detail/CVE-2026-116336) * [CVE-2026-118380](https://nvd.nist.gov/vuln/detail/CVE-2026-118380) * [CVE-2026-11850](https://nvd.nist.gov/vuln/detail/CVE-2026-11850) * [CVE-2026-119079](https://nvd.nist.gov/vuln/detail/CVE-2026-119079) * [CVE-2026-120139](https://nvd.nist.gov/vuln/detail/CVE-2026-120139) * [CVE-2026-120141](https://nvd.nist.gov/vuln/detail/CVE-2026-120141) * [CVE-2026-120142](https://nvd.nist.gov/vuln/detail/CVE-2026-120142) * [CVE-2026-120143](https://nvd.nist.gov/vuln/detail/CVE-2026-120143) * [CVE-2026-120145](https://nvd.nist.gov/vuln/detail/CVE-2026-120145) * [CVE-2026-120146](https://nvd.nist.gov/vuln/detail/CVE-2026-120146) * [CVE-2026-120147](https://nvd.nist.gov/vuln/detail/CVE-2026-120147) * [CVE-2026-120148](https://nvd.nist.gov/vuln/detail/CVE-2026-120148) * [CVE-2026-120149](https://nvd.nist.gov/vuln/detail/CVE-2026-120149) * [CVE-2026-120150](https://nvd.nist.gov/vuln/detail/CVE-2026-120150) * [CVE-2026-120151](https://nvd.nist.gov/vuln/detail/CVE-2026-120151) * [CVE-2026-120152](https://nvd.nist.gov/vuln/detail/CVE-2026-120152) * [CVE-2026-120153](https://nvd.nist.gov/vuln/detail/CVE-2026-120153) * [CVE-2026-120154](https://nvd.nist.gov/vuln/detail/CVE-2026-120154) * [CVE-2026-14661](https://nvd.nist.gov/vuln/detail/CVE-2026-14661) * [CVE-2026-16237](https://nvd.nist.gov/vuln/detail/CVE-2026-16237) * [CVE-2026-16240](https://nvd.nist.gov/vuln/detail/CVE-2026-16240) * [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/CVE-2026-18374) * [CVE-2026-18447](https://nvd.nist.gov/vuln/detail/CVE-2026-18447) * [CVE-2026-19499](https://nvd.nist.gov/vuln/detail/CVE-2026-19499) * [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/CVE-2026-19542) * [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/CVE-2026-5435) * [CVE-2026-58055](https://nvd.nist.gov/vuln/detail/CVE-2026-58055) * [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/CVE-2026-6238) * [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/CVE-2026-6368) * [CVE-2026-6460](https://nvd.nist.gov/vuln/detail/CVE-2026-6460) * [CVE-2026-6467](https://nvd.nist.gov/vuln/detail/CVE-2026-6467) * [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/CVE-2026-6791) * [CVE-2026-71199](https://nvd.nist.gov/vuln/detail/CVE-2026-71199) * [CVE-2026-71200](https://nvd.nist.gov/vuln/detail/CVE-2026-71200) * [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/CVE-2026-77117) * [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/CVE-2026-80489) * [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/CVE-2026-8674) * [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/CVE-2026-86805) * [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/CVE-2026-89092) * [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/CVE-2026-95818) * [CVE-2026-97399](https://nvd.nist.gov/vuln/detail/CVE-2026-97399) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2022-25857](https://nvd.nist.gov/vuln/detail/CVE-2022-25857) * [CVE-2022-38749](https://nvd.nist.gov/vuln/detail/CVE-2022-38749) * [CVE-2022-38750](https://nvd.nist.gov/vuln/detail/CVE-2022-38750) * [CVE-2022-38751](https://nvd.nist.gov/vuln/detail/CVE-2022-38751) * [CVE-2022-38752](https://nvd.nist.gov/vuln/detail/CVE-2022-38752) * [CVE-2022-41854](https://nvd.nist.gov/vuln/detail/CVE-2022-41854) * [CVE-2023-6378](https://nvd.nist.gov/vuln/detail/CVE-2023-6378) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerability:  * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerability:  * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerability:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerability:  * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerability:  * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) |
| **N/A** | **Security fixes for `apigee-valkey`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943) * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |

---
## 2026-12-02

### v1.17.6

On December 2, 2026, we released an updated version of the Apigee hybrid
software, v1.17.6.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.17.6](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Breaking

**JWKS endpoints must present a trusted TLS certificate**

In Apigee hybrid v1.17.6, the security fix for issue 579641399 enforces TLS
certificate and hostname verification when the `VerifyJWT`, `VerifyJWS`, and
`GenerateJWT` policies fetch a JWKS from the `uri` or `uriRef` attribute of the
[`<JWKS>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/verify-jwt-policy#publickeyjwks)
element. In earlier releases, the runtime accepted the JWKS even when the
endpoint's certificate failed verification, which allowed an on-path attacker
to serve a forged JWKS and sign tokens that passed verification. The same change
is included in Apigee hybrid v1.16.15, v1.15.12, and v1.14.11.

If the JWKS endpoint presents a self-signed certificate, a certificate issued by
a private certificate authority (CA), or a certificate that isn't valid for the
hostname in the URI, the runtime no longer loads the JWKS and the policy fails. For example, `VerifyJWT` fails with the
`steps.jwt.InvalidKeyConfiguration` fault (HTTP `401`). JWKS endpoints that
present a certificate from a publicly trusted CA, and JWKS URIs that use plain
`http`, aren't affected.

If your JWKS endpoint uses a private CA or a self-signed certificate, do one of
the following before you upgrade:

* Serve the JWKS endpoint with a certificate issued by a publicly trusted CA
  that is valid for the hostname in the JWKS URI.
* Fetch the JWKS with a
  [`ServiceCallout`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/service-callout-policy)
  policy whose
  [`<HTTPTargetConnection><SSLInfo>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/service-callout-policy#sslinfo)
  element sets `<Enforce>true</Enforce>` and a `<TrustStore>` that contains
  your CA certificate. Store the JWKS JSON with the
  [`PopulateCache`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/populate-cache-policy)
  policy, with an
  [`<ExpirySettings>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/populate-cache-policy#ExpirySettingsElement)
  expiry that matches your key rotation schedule, read it back with the
  [`LookupCache`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/lookup-cache-policy)
  policy, and pass it to the JWT or JWS policy in a flow variable with
  `<PublicKey><JWKS ref="VARIABLE"/></PublicKey>`. For information about
  truststores, see
  [Options for configuring TLS](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/options-configuring-tls).

To temporarily restore the previous behavior, set
`conf_feature-flags_jwt.utils.use.trustAll.certs.reattempt` to `true` under
`runtime.cwcAppend` in your `overrides.yaml` file (see
[Configure target timeout limit](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/configure-target-timeout-limit)
for an example of `runtime.cwcAppend`).

**Warning:** Setting `conf_feature-flags_jwt.utils.use.trustAll.certs.reattempt`
to `true` disables certificate and hostname verification for every JWKS fetch
whose first attempt fails, for any reason, and reopens the vulnerability. Use
it only until your JWKS endpoint presents a trusted certificate or your proxies
use the `ServiceCallout` pattern.

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **591152099** | **Fixed an issue where the `apigee-valkey-envoy-readiness` init container of the runtime pod ignored the [`hub`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/config-prop-ref#hub) and [`runtime.image.url`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/config-prop-ref#runtime-image-url) properties and used a default image.** |
| **586590981** | **Fixed an issue where `apigee-watcher` status reports for instances with many environments and environment groups exceeded the 7 MB request size system limit and caused the Deployments API to report `ERROR`.** |
| **579641399** | **Security fix for Apigee. Enforced TLS certificate and hostname verification when fetching a JWKS from a URI. JWKS endpoints that use a self-signed or private-CA certificate require action; see the breaking change for this release.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-107364](https://nvd.nist.gov/vuln/detail/CVE-2026-107364) * [CVE-2026-107884](https://nvd.nist.gov/vuln/detail/CVE-2026-107884) * [CVE-2026-111423](https://nvd.nist.gov/vuln/detail/CVE-2026-111423) * [CVE-2026-112314](https://nvd.nist.gov/vuln/detail/CVE-2026-112314) * [CVE-2026-112315](https://nvd.nist.gov/vuln/detail/CVE-2026-112315) * [CVE-2026-112316](https://nvd.nist.gov/vuln/detail/CVE-2026-112316) * [CVE-2026-112317](https://nvd.nist.gov/vuln/detail/CVE-2026-112317) * [CVE-2026-112318](https://nvd.nist.gov/vuln/detail/CVE-2026-112318) * [CVE-2026-112319](https://nvd.nist.gov/vuln/detail/CVE-2026-112319) * [CVE-2026-112320](https://nvd.nist.gov/vuln/detail/CVE-2026-112320) * [CVE-2026-112321](https://nvd.nist.gov/vuln/detail/CVE-2026-112321) * [CVE-2026-112322](https://nvd.nist.gov/vuln/detail/CVE-2026-112322) * [CVE-2026-112323](https://nvd.nist.gov/vuln/detail/CVE-2026-112323) * [CVE-2026-116303](https://nvd.nist.gov/vuln/detail/CVE-2026-116303) * [CVE-2026-116304](https://nvd.nist.gov/vuln/detail/CVE-2026-116304) * [CVE-2026-116306](https://nvd.nist.gov/vuln/detail/CVE-2026-116306) * [CVE-2026-116307](https://nvd.nist.gov/vuln/detail/CVE-2026-116307) * [CVE-2026-116308](https://nvd.nist.gov/vuln/detail/CVE-2026-116308) * [CVE-2026-116309](https://nvd.nist.gov/vuln/detail/CVE-2026-116309) * [CVE-2026-116310](https://nvd.nist.gov/vuln/detail/CVE-2026-116310) * [CVE-2026-116311](https://nvd.nist.gov/vuln/detail/CVE-2026-116311) * [CVE-2026-116312](https://nvd.nist.gov/vuln/detail/CVE-2026-116312) * [CVE-2026-116314](https://nvd.nist.gov/vuln/detail/CVE-2026-116314) * [CVE-2026-116315](https://nvd.nist.gov/vuln/detail/CVE-2026-116315) * [CVE-2026-116316](https://nvd.nist.gov/vuln/detail/CVE-2026-116316) * [CVE-2026-116317](https://nvd.nist.gov/vuln/detail/CVE-2026-116317) * [CVE-2026-116319](https://nvd.nist.gov/vuln/detail/CVE-2026-116319) * [CVE-2026-116320](https://nvd.nist.gov/vuln/detail/CVE-2026-116320) * [CVE-2026-116321](https://nvd.nist.gov/vuln/detail/CVE-2026-116321) * [CVE-2026-116323](https://nvd.nist.gov/vuln/detail/CVE-2026-116323) * [CVE-2026-116325](https://nvd.nist.gov/vuln/detail/CVE-2026-116325) * [CVE-2026-116326](https://nvd.nist.gov/vuln/detail/CVE-2026-116326) * [CVE-2026-116327](https://nvd.nist.gov/vuln/detail/CVE-2026-116327) * [CVE-2026-116328](https://nvd.nist.gov/vuln/detail/CVE-2026-116328) * [CVE-2026-116330](https://nvd.nist.gov/vuln/detail/CVE-2026-116330) * [CVE-2026-116331](https://nvd.nist.gov/vuln/detail/CVE-2026-116331) * [CVE-2026-116332](https://nvd.nist.gov/vuln/detail/CVE-2026-116332) * [CVE-2026-116333](https://nvd.nist.gov/vuln/detail/CVE-2026-116333) * [CVE-2026-116335](https://nvd.nist.gov/vuln/detail/CVE-2026-116335) * [CVE-2026-116336](https://nvd.nist.gov/vuln/detail/CVE-2026-116336) * [CVE-2026-118380](https://nvd.nist.gov/vuln/detail/CVE-2026-118380) * [CVE-2026-11850](https://nvd.nist.gov/vuln/detail/CVE-2026-11850) * [CVE-2026-119079](https://nvd.nist.gov/vuln/detail/CVE-2026-119079) * [CVE-2026-120139](https://nvd.nist.gov/vuln/detail/CVE-2026-120139) * [CVE-2026-120141](https://nvd.nist.gov/vuln/detail/CVE-2026-120141) * [CVE-2026-120142](https://nvd.nist.gov/vuln/detail/CVE-2026-120142) * [CVE-2026-120143](https://nvd.nist.gov/vuln/detail/CVE-2026-120143) * [CVE-2026-120145](https://nvd.nist.gov/vuln/detail/CVE-2026-120145) * [CVE-2026-120146](https://nvd.nist.gov/vuln/detail/CVE-2026-120146) * [CVE-2026-120147](https://nvd.nist.gov/vuln/detail/CVE-2026-120147) * [CVE-2026-120148](https://nvd.nist.gov/vuln/detail/CVE-2026-120148) * [CVE-2026-120149](https://nvd.nist.gov/vuln/detail/CVE-2026-120149) * [CVE-2026-120150](https://nvd.nist.gov/vuln/detail/CVE-2026-120150) * [CVE-2026-120151](https://nvd.nist.gov/vuln/detail/CVE-2026-120151) * [CVE-2026-120152](https://nvd.nist.gov/vuln/detail/CVE-2026-120152) * [CVE-2026-120153](https://nvd.nist.gov/vuln/detail/CVE-2026-120153) * [CVE-2026-120154](https://nvd.nist.gov/vuln/detail/CVE-2026-120154) * [CVE-2026-14661](https://nvd.nist.gov/vuln/detail/CVE-2026-14661) * [CVE-2026-16237](https://nvd.nist.gov/vuln/detail/CVE-2026-16237) * [CVE-2026-16240](https://nvd.nist.gov/vuln/detail/CVE-2026-16240) * [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/CVE-2026-18374) * [CVE-2026-18447](https://nvd.nist.gov/vuln/detail/CVE-2026-18447) * [CVE-2026-19499](https://nvd.nist.gov/vuln/detail/CVE-2026-19499) * [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/CVE-2026-19542) * [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/CVE-2026-5435) * [CVE-2026-58055](https://nvd.nist.gov/vuln/detail/CVE-2026-58055) * [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/CVE-2026-6238) * [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/CVE-2026-6368) * [CVE-2026-6460](https://nvd.nist.gov/vuln/detail/CVE-2026-6460) * [CVE-2026-6467](https://nvd.nist.gov/vuln/detail/CVE-2026-6467) * [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/CVE-2026-6791) * [CVE-2026-71199](https://nvd.nist.gov/vuln/detail/CVE-2026-71199) * [CVE-2026-71200](https://nvd.nist.gov/vuln/detail/CVE-2026-71200) * [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/CVE-2026-77117) * [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/CVE-2026-80489) * [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/CVE-2026-8674) * [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/CVE-2026-86805) * [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/CVE-2026-89092) * [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/CVE-2026-95818) * [CVE-2026-97399](https://nvd.nist.gov/vuln/detail/CVE-2026-97399) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerability:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-valkey`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |

---
## 2026-11-30

### v1.14.11

On November 30, 2026, we released an updated version of the Apigee hybrid
software, v1.14.11.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.14.11](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Breaking

**JWKS endpoints must present a trusted TLS certificate**

In Apigee hybrid v1.14.11, the security fix for issue 579641399 enforces TLS
certificate and hostname verification when the `VerifyJWT`, `VerifyJWS`, and
`GenerateJWT` policies fetch a JWKS from the `uri` or `uriRef` attribute of the
[`<JWKS>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/verify-jwt-policy#publickeyjwks)
element. In earlier releases, the runtime accepted the JWKS even when the
endpoint's certificate failed verification, which allowed an on-path attacker
to serve a forged JWKS and sign tokens that passed verification. The same change
is included in Apigee hybrid v1.17.6, v1.16.15, and v1.15.12.

If the JWKS endpoint presents a self-signed certificate, a certificate issued by
a private certificate authority (CA), or a certificate that isn't valid for the
hostname in the URI, the runtime no longer loads the JWKS and the policy fails. For example, `VerifyJWT` fails with the
`steps.jwt.InvalidKeyConfiguration` fault (HTTP `401`). JWKS endpoints that
present a certificate from a publicly trusted CA, and JWKS URIs that use plain
`http`, aren't affected.

If your JWKS endpoint uses a private CA or a self-signed certificate, do one of
the following before you upgrade:

* Serve the JWKS endpoint with a certificate issued by a publicly trusted CA
  that is valid for the hostname in the JWKS URI.
* Fetch the JWKS with a
  [`ServiceCallout`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/service-callout-policy)
  policy whose
  [`<HTTPTargetConnection><SSLInfo>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/service-callout-policy#sslinfo)
  element sets `<Enforce>true</Enforce>` and a `<TrustStore>` that contains
  your CA certificate. Store the JWKS JSON with the
  [`PopulateCache`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/populate-cache-policy)
  policy, with an
  [`<ExpirySettings>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/populate-cache-policy#ExpirySettingsElement)
  expiry that matches your key rotation schedule, read it back with the
  [`LookupCache`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/lookup-cache-policy)
  policy, and pass it to the JWT or JWS policy in a flow variable with
  `<PublicKey><JWKS ref="VARIABLE"/></PublicKey>`. For information about
  truststores, see
  [Options for configuring TLS](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/options-configuring-tls).

To temporarily restore the previous behavior, set
`conf_feature-flags_jwt.utils.use.trustAll.certs.reattempt` to `true` under
`runtime.cwcAppend` in your `overrides.yaml` file (see
[Configure target timeout limit](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/configure-target-timeout-limit)
for an example of `runtime.cwcAppend`).

**Warning:** Setting `conf_feature-flags_jwt.utils.use.trustAll.certs.reattempt`
to `true` disables certificate and hostname verification for every JWKS fetch
whose first attempt fails, for any reason, and reopens the vulnerability. Use
it only until your JWKS endpoint presents a trusted certificate or your proxies
use the `ServiceCallout` pattern.

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **583672651** | **Fixed a connection count leak in the `apigee-runtime` HTTP server on management ports (for example, `8843`) that could inflate the Horizontal Pod Autoscaler (HPA) `AverageValue` metric and pin runtime replicas at `maxReplicas`.** |
| **582790971** | **Fixed an issue where debug sessions could show unmasked payloads, query parameters, headers, or flow variables when another session or a masking error intervened.** |
| **582790249** | **Fixed an issue where debug traces dropped the `Execution` entry of a policy that failed with an exception that had no message.** |
| **579642864** | **Security fix for Apigee. Fixed an OAuth 2.0 `redirect_uri` validation bypass in non-strict sub-resource matching and enforced `<EnforceStrictCallbackURI>` on `GenerateAuthorizationCode` policies.** |
| **579642568** | **Security fix for Apigee. Fixed a Jython sandbox escape.** |
| **579641399** | **Security fix for Apigee. Enforced TLS certificate and hostname verification when fetching a JWKS from a URI. JWKS endpoints that use a self-signed or private-CA certificate require action; see the breaking change for this release.** |
| **579640924** | **Security fix for Apigee. Hardened the `JavaCallout`, `Script`, and `JavaScript` policy sandboxes.** |
| **579213551** | **Fixed Message Processor memory leaks and `OutOfMemoryError` issues when compiling and validating large OpenAPI 3.0 specifications in `OASValidation` policies, deploying proxies, reloading environments, and deleting environments. Recursive schemas in `OASValidation` policies now report a validation failure instead of causing a stack overflow.** |
| **572875915** | **Fixed an issue where the `apigee-env` Helm chart and Apigee operator ignored the synchronizer `pollInterval` configuration ([`synchronizer.pollInterval`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/config-prop-ref#synchronizer-pollinterval), [`envs[].pollInterval`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/config-prop-ref#envs-pollinterval), and [`envs[].components.synchronizer.pollInterval`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/config-prop-ref#envs-components-synchronizer-pollinterval)); configured values now take effect, and values below `60` seconds are raised to `60`.** |
| **568860869** | **Fixed an issue in the `RegularExpressionProtection` policy where patterns starting and ending with `.*` whose middle section contained regular expression syntax were matched as literal text instead of regular expressions.** |
| **519116013** | **Disabled weak Diffie-Hellman (DH) TLS cipher suites on port `7070` (Prometheus `jmx_exporter`) in the `apigee-hybrid-cassandra` container.** |
| **443636823** | **Fixed an issue where `apigee-redis-envoy` wrote unstructured `INFO` logs to `stderr`, causing them to be ingested with `ERROR` severity in Cloud Logging.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943) * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943) * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-107364](https://nvd.nist.gov/vuln/detail/CVE-2026-107364) * [CVE-2026-107884](https://nvd.nist.gov/vuln/detail/CVE-2026-107884) * [CVE-2026-111423](https://nvd.nist.gov/vuln/detail/CVE-2026-111423) * [CVE-2026-112314](https://nvd.nist.gov/vuln/detail/CVE-2026-112314) * [CVE-2026-112315](https://nvd.nist.gov/vuln/detail/CVE-2026-112315) * [CVE-2026-112316](https://nvd.nist.gov/vuln/detail/CVE-2026-112316) * [CVE-2026-112317](https://nvd.nist.gov/vuln/detail/CVE-2026-112317) * [CVE-2026-112318](https://nvd.nist.gov/vuln/detail/CVE-2026-112318) * [CVE-2026-112319](https://nvd.nist.gov/vuln/detail/CVE-2026-112319) * [CVE-2026-112320](https://nvd.nist.gov/vuln/detail/CVE-2026-112320) * [CVE-2026-112321](https://nvd.nist.gov/vuln/detail/CVE-2026-112321) * [CVE-2026-112322](https://nvd.nist.gov/vuln/detail/CVE-2026-112322) * [CVE-2026-112323](https://nvd.nist.gov/vuln/detail/CVE-2026-112323) * [CVE-2026-116303](https://nvd.nist.gov/vuln/detail/CVE-2026-116303) * [CVE-2026-116304](https://nvd.nist.gov/vuln/detail/CVE-2026-116304) * [CVE-2026-116306](https://nvd.nist.gov/vuln/detail/CVE-2026-116306) * [CVE-2026-116307](https://nvd.nist.gov/vuln/detail/CVE-2026-116307) * [CVE-2026-116308](https://nvd.nist.gov/vuln/detail/CVE-2026-116308) * [CVE-2026-116309](https://nvd.nist.gov/vuln/detail/CVE-2026-116309) * [CVE-2026-116310](https://nvd.nist.gov/vuln/detail/CVE-2026-116310) * [CVE-2026-116311](https://nvd.nist.gov/vuln/detail/CVE-2026-116311) * [CVE-2026-116312](https://nvd.nist.gov/vuln/detail/CVE-2026-116312) * [CVE-2026-116314](https://nvd.nist.gov/vuln/detail/CVE-2026-116314) * [CVE-2026-116315](https://nvd.nist.gov/vuln/detail/CVE-2026-116315) * [CVE-2026-116316](https://nvd.nist.gov/vuln/detail/CVE-2026-116316) * [CVE-2026-116317](https://nvd.nist.gov/vuln/detail/CVE-2026-116317) * [CVE-2026-116319](https://nvd.nist.gov/vuln/detail/CVE-2026-116319) * [CVE-2026-116320](https://nvd.nist.gov/vuln/detail/CVE-2026-116320) * [CVE-2026-116321](https://nvd.nist.gov/vuln/detail/CVE-2026-116321) * [CVE-2026-116323](https://nvd.nist.gov/vuln/detail/CVE-2026-116323) * [CVE-2026-116325](https://nvd.nist.gov/vuln/detail/CVE-2026-116325) * [CVE-2026-116326](https://nvd.nist.gov/vuln/detail/CVE-2026-116326) * [CVE-2026-116327](https://nvd.nist.gov/vuln/detail/CVE-2026-116327) * [CVE-2026-116328](https://nvd.nist.gov/vuln/detail/CVE-2026-116328) * [CVE-2026-116330](https://nvd.nist.gov/vuln/detail/CVE-2026-116330) * [CVE-2026-116331](https://nvd.nist.gov/vuln/detail/CVE-2026-116331) * [CVE-2026-116332](https://nvd.nist.gov/vuln/detail/CVE-2026-116332) * [CVE-2026-116333](https://nvd.nist.gov/vuln/detail/CVE-2026-116333) * [CVE-2026-116335](https://nvd.nist.gov/vuln/detail/CVE-2026-116335) * [CVE-2026-116336](https://nvd.nist.gov/vuln/detail/CVE-2026-116336) * [CVE-2026-118380](https://nvd.nist.gov/vuln/detail/CVE-2026-118380) * [CVE-2026-11850](https://nvd.nist.gov/vuln/detail/CVE-2026-11850) * [CVE-2026-119079](https://nvd.nist.gov/vuln/detail/CVE-2026-119079) * [CVE-2026-120139](https://nvd.nist.gov/vuln/detail/CVE-2026-120139) * [CVE-2026-120141](https://nvd.nist.gov/vuln/detail/CVE-2026-120141) * [CVE-2026-120142](https://nvd.nist.gov/vuln/detail/CVE-2026-120142) * [CVE-2026-120143](https://nvd.nist.gov/vuln/detail/CVE-2026-120143) * [CVE-2026-120145](https://nvd.nist.gov/vuln/detail/CVE-2026-120145) * [CVE-2026-120146](https://nvd.nist.gov/vuln/detail/CVE-2026-120146) * [CVE-2026-120147](https://nvd.nist.gov/vuln/detail/CVE-2026-120147) * [CVE-2026-120148](https://nvd.nist.gov/vuln/detail/CVE-2026-120148) * [CVE-2026-120149](https://nvd.nist.gov/vuln/detail/CVE-2026-120149) * [CVE-2026-120150](https://nvd.nist.gov/vuln/detail/CVE-2026-120150) * [CVE-2026-120151](https://nvd.nist.gov/vuln/detail/CVE-2026-120151) * [CVE-2026-120152](https://nvd.nist.gov/vuln/detail/CVE-2026-120152) * [CVE-2026-120153](https://nvd.nist.gov/vuln/detail/CVE-2026-120153) * [CVE-2026-120154](https://nvd.nist.gov/vuln/detail/CVE-2026-120154) * [CVE-2026-14661](https://nvd.nist.gov/vuln/detail/CVE-2026-14661) * [CVE-2026-16237](https://nvd.nist.gov/vuln/detail/CVE-2026-16237) * [CVE-2026-16240](https://nvd.nist.gov/vuln/detail/CVE-2026-16240) * [CVE-2026-18374](https://nvd.nist.gov/vuln/detail/CVE-2026-18374) * [CVE-2026-18447](https://nvd.nist.gov/vuln/detail/CVE-2026-18447) * [CVE-2026-19499](https://nvd.nist.gov/vuln/detail/CVE-2026-19499) * [CVE-2026-19542](https://nvd.nist.gov/vuln/detail/CVE-2026-19542) * [CVE-2026-27171](https://nvd.nist.gov/vuln/detail/CVE-2026-27171) * [CVE-2026-5435](https://nvd.nist.gov/vuln/detail/CVE-2026-5435) * [CVE-2026-58055](https://nvd.nist.gov/vuln/detail/CVE-2026-58055) * [CVE-2026-6238](https://nvd.nist.gov/vuln/detail/CVE-2026-6238) * [CVE-2026-6368](https://nvd.nist.gov/vuln/detail/CVE-2026-6368) * [CVE-2026-6460](https://nvd.nist.gov/vuln/detail/CVE-2026-6460) * [CVE-2026-6467](https://nvd.nist.gov/vuln/detail/CVE-2026-6467) * [CVE-2026-6791](https://nvd.nist.gov/vuln/detail/CVE-2026-6791) * [CVE-2026-71199](https://nvd.nist.gov/vuln/detail/CVE-2026-71199) * [CVE-2026-71200](https://nvd.nist.gov/vuln/detail/CVE-2026-71200) * [CVE-2026-77117](https://nvd.nist.gov/vuln/detail/CVE-2026-77117) * [CVE-2026-80489](https://nvd.nist.gov/vuln/detail/CVE-2026-80489) * [CVE-2026-85091](https://nvd.nist.gov/vuln/detail/CVE-2026-85091) * [CVE-2026-8674](https://nvd.nist.gov/vuln/detail/CVE-2026-8674) * [CVE-2026-86805](https://nvd.nist.gov/vuln/detail/CVE-2026-86805) * [CVE-2026-89092](https://nvd.nist.gov/vuln/detail/CVE-2026-89092) * [CVE-2026-95818](https://nvd.nist.gov/vuln/detail/CVE-2026-95818) * [CVE-2026-97399](https://nvd.nist.gov/vuln/detail/CVE-2026-97399) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2022-25857](https://nvd.nist.gov/vuln/detail/CVE-2022-25857) * [CVE-2022-38749](https://nvd.nist.gov/vuln/detail/CVE-2022-38749) * [CVE-2022-38750](https://nvd.nist.gov/vuln/detail/CVE-2022-38750) * [CVE-2022-38751](https://nvd.nist.gov/vuln/detail/CVE-2022-38751) * [CVE-2022-38752](https://nvd.nist.gov/vuln/detail/CVE-2022-38752) * [CVE-2022-41854](https://nvd.nist.gov/vuln/detail/CVE-2022-41854) * [CVE-2023-6378](https://nvd.nist.gov/vuln/detail/CVE-2023-6378) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-116585](https://nvd.nist.gov/vuln/detail/CVE-2026-116585) * [CVE-2026-116586](https://nvd.nist.gov/vuln/detail/CVE-2026-116586) * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) * [CVE-2026-10050](https://nvd.nist.gov/vuln/detail/CVE-2026-10050) * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) * [CVE-2026-2332](https://nvd.nist.gov/vuln/detail/CVE-2026-2332) * [CVE-2026-49875](https://nvd.nist.gov/vuln/detail/CVE-2026-49875) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-6790](https://nvd.nist.gov/vuln/detail/CVE-2026-6790) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) * [CVE-2026-10050](https://nvd.nist.gov/vuln/detail/CVE-2026-10050) * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) * [CVE-2026-2332](https://nvd.nist.gov/vuln/detail/CVE-2026-2332) * [CVE-2026-49875](https://nvd.nist.gov/vuln/detail/CVE-2026-49875) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-6790](https://nvd.nist.gov/vuln/detail/CVE-2026-6790) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerability:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) * [CVE-2026-49875](https://nvd.nist.gov/vuln/detail/CVE-2026-49875) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-126075](https://nvd.nist.gov/vuln/detail/CVE-2026-126075) * [CVE-2026-126080](https://nvd.nist.gov/vuln/detail/CVE-2026-126080) * [CVE-2026-126348](https://nvd.nist.gov/vuln/detail/CVE-2026-126348) * [CVE-2026-126349](https://nvd.nist.gov/vuln/detail/CVE-2026-126349) * [CVE-2026-126350](https://nvd.nist.gov/vuln/detail/CVE-2026-126350) * [CVE-2026-126351](https://nvd.nist.gov/vuln/detail/CVE-2026-126351) * [CVE-2026-126352](https://nvd.nist.gov/vuln/detail/CVE-2026-126352) * [CVE-2026-126354](https://nvd.nist.gov/vuln/detail/CVE-2026-126354) * [CVE-2026-126366](https://nvd.nist.gov/vuln/detail/CVE-2026-126366) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) * [CVE-2026-49875](https://nvd.nist.gov/vuln/detail/CVE-2026-49875) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) |
| **N/A** | **Security fixes for `apigee-udca`.**  This addresses the following vulnerabilities:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943) * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |

---
## 2026-11-24

### v1.15.11

On November 24, 2026, we released an updated version of the Apigee hybrid
software, v1.15.11.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.15.11](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** Before upgrading to v1.15.11, you must upgrade to v1.15.10 first. As part
of the phased migration from `ApigeeRedis` to `ApigeeValkey`, v1.15.11 changes
the default value of
[`ao.args.valkeyBackend`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#ao-args-valkeybackend)
to `true`. During the `apigee-operator` upgrade, v1.15.11 verifies that
`ApigeeRedis` was upgraded through v1.15.10. For more information, see
[Upgrading Apigee hybrid](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade#valkey-patch-sequence).
**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **583672651** | **Fixed a connection count leak in the `apigee-runtime` HTTP server on management ports (for example, `8843`) that could inflate the Horizontal Pod Autoscaler (HPA) `AverageValue` metric and pin runtime replicas at `maxReplicas`.** |
| **582790971** | **Fixed an issue where debug sessions could show unmasked payloads, query parameters, headers, or flow variables when another session or a masking error intervened.** |
| **582790249** | **Fixed an issue where debug traces dropped the `Execution` entry of a policy that failed with an exception that had no message.** |
| **579642864** | **Security fix for Apigee. Fixed an OAuth 2.0 `redirect_uri` validation bypass in non-strict sub-resource matching and enforced `<EnforceStrictCallbackURI>` on `GenerateAuthorizationCode` policies.** |
| **579642568** | **Security fix for Apigee. Fixed a Jython sandbox escape.** |
| **579640924** | **Security fix for Apigee. Hardened the `JavaCallout`, `Script`, and `JavaScript` policy sandboxes.** |
| **579213551** | **Fixed Message Processor memory leaks and `OutOfMemoryError` issues when compiling and validating large OpenAPI 3.0 specifications in `OASValidation` policies, deploying proxies, reloading environments, and deleting environments. The Message Processor now shares compiled `OASValidation` specifications by content hash and releases resources and debug session managers from superseded or failed environment loads. Unregistering health monitors now removes `HealthMonitorServiceImpl` registrations, and recursive schemas report a validation failure instead of causing a stack overflow.** |
| **572875915** | **Fixed an issue where the `apigee-env` Helm chart and Apigee operator ignored the synchronizer `pollInterval` configuration (`synchronizer.pollInterval`, `envs[].pollInterval`, and `envs[].components.synchronizer.pollInterval`); configured values now take effect, and values below `60` seconds are raised to `60`.** |
| **572025634** | **Fixed an issue where responses with a compressed `text/event-stream` body to a proxy with an `EventFlow` returned a corrupted body; compressed `text/event-stream` responses now skip `EventFlow` processing and pass through intact.** |
| **554114419** | **Fixed an issue where an `AssignMessage`, `HTTPModifier`, or `RaiseFault` policy that creates a new request (`createNew="true"`) in an HTTP/2 flow could not set the `:path` and `:authority` pseudo-headers and failed with an invalid-header error.** |
| **519116013** | **Disabled weak Diffie-Hellman (DH) TLS cipher suites on port `7070` (Prometheus `jmx_exporter`) in the `apigee-hybrid-cassandra` container.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943) * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943) * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-27171](https://nvd.nist.gov/vuln/detail/CVE-2026-27171) * [CVE-2026-85091](https://nvd.nist.gov/vuln/detail/CVE-2026-85091) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2022-25857](https://nvd.nist.gov/vuln/detail/CVE-2022-25857) * [CVE-2022-38749](https://nvd.nist.gov/vuln/detail/CVE-2022-38749) * [CVE-2022-38750](https://nvd.nist.gov/vuln/detail/CVE-2022-38750) * [CVE-2022-38751](https://nvd.nist.gov/vuln/detail/CVE-2022-38751) * [CVE-2022-38752](https://nvd.nist.gov/vuln/detail/CVE-2022-38752) * [CVE-2022-41854](https://nvd.nist.gov/vuln/detail/CVE-2022-41854) * [CVE-2023-6378](https://nvd.nist.gov/vuln/detail/CVE-2023-6378) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-116585](https://nvd.nist.gov/vuln/detail/CVE-2026-116585) * [CVE-2026-116586](https://nvd.nist.gov/vuln/detail/CVE-2026-116586) * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) * [CVE-2026-10050](https://nvd.nist.gov/vuln/detail/CVE-2026-10050) * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) * [CVE-2026-2332](https://nvd.nist.gov/vuln/detail/CVE-2026-2332) * [CVE-2026-49875](https://nvd.nist.gov/vuln/detail/CVE-2026-49875) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-6790](https://nvd.nist.gov/vuln/detail/CVE-2026-6790) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) * [CVE-2026-10050](https://nvd.nist.gov/vuln/detail/CVE-2026-10050) * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) * [CVE-2026-2332](https://nvd.nist.gov/vuln/detail/CVE-2026-2332) * [CVE-2026-49875](https://nvd.nist.gov/vuln/detail/CVE-2026-49875) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-6790](https://nvd.nist.gov/vuln/detail/CVE-2026-6790) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerabilities:  * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) * [CVE-2026-49875](https://nvd.nist.gov/vuln/detail/CVE-2026-49875) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-126075](https://nvd.nist.gov/vuln/detail/CVE-2026-126075) * [CVE-2026-126080](https://nvd.nist.gov/vuln/detail/CVE-2026-126080) * [CVE-2026-126348](https://nvd.nist.gov/vuln/detail/CVE-2026-126348) * [CVE-2026-126349](https://nvd.nist.gov/vuln/detail/CVE-2026-126349) * [CVE-2026-126350](https://nvd.nist.gov/vuln/detail/CVE-2026-126350) * [CVE-2026-126351](https://nvd.nist.gov/vuln/detail/CVE-2026-126351) * [CVE-2026-126352](https://nvd.nist.gov/vuln/detail/CVE-2026-126352) * [CVE-2026-126354](https://nvd.nist.gov/vuln/detail/CVE-2026-126354) * [CVE-2026-126366](https://nvd.nist.gov/vuln/detail/CVE-2026-126366) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) * [CVE-2026-49875](https://nvd.nist.gov/vuln/detail/CVE-2026-49875) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) |
| **N/A** | **Security fixes for `apigee-udca`.**  This addresses the following vulnerabilities:  * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943) * [CVE-2026-128085](https://nvd.nist.gov/vuln/detail/CVE-2026-128085) * [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) * [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) * [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) * [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) * [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) * [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) * [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) * [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) * [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) * [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) * [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) * [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) |

---
## 2026-11-20

### v1.17.5

On November 20, 2026 we released an updated version of the Apigee hybrid
software, v1.17.5.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.17.5](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.** |

---
## 2026-11-18

### v1.17.4

On November 18, 2026 we released an updated version of the Apigee hybrid
software, v1.17.4.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.17.4](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Feature

**Support for Kubernetes pod topology spread constraints**

In this release, you can configure Kubernetes pod topology spread constraints
for Apigee hybrid runtime components (`apigeeIngressGateway`, `connectAgent`,
`ingressGateways`, `istiod`, `mart`, `mcpServer`, `redis`, `redis.envoy`,
`runtime`, `synchronizer`, and `watcher`) to distribute pods across availability
zones and nodes (`maxSkew: 1`). You can enable and customize these constraints
globally using the
[`topologySpreadConstraints`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/config-prop-ref#topologyspreadconstraints)
property or override them for individual runtime components using
`<component>.topologySpreadConstraints` in your `overrides.yaml` file.

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **586658318** | **Security fix for Apigee.** Mitigates [CVE-2026-114938](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114938) in the Apigee runtime, including customer-supplied Java code run by the JavaCallout policy. Customers don't need to change their callouts. |
| **579213551** | **Fixed Message Processor memory leaks during proxy deployment, environment reload, and environment deletion: compiled `OASValidation` specifications are now shared by content hash, resources and debug session managers from superseded or failed environment loads are released, and `HealthMonitorServiceImpl` registrations are properly removed when unregistering health monitors.** |
| **576697209** | **Fixed an issue where the `LLMTokenQuota` policy counted tokens for responses served from the semantic cache by the `SemanticCacheLookup` policy; cached responses now count as zero tokens and do not record `ai_llm_response_token_count` in analytics.** |
| **572875915** | **Fixed an issue where the `apigee-env` Helm chart and Apigee operator ignored the synchronizer `pollInterval` configuration (`synchronizer.pollInterval`, `envs[].pollInterval`, and `envs[].components.synchronizer.pollInterval`); configured values now take effect, and values below `60` seconds are raised to `60`.** |
| **567551009** | **Added support for mutual TLS (mTLS) per environment group between the Apigee hybrid MCP data plane and `apigee-ingressgateway` using the `virtualhosts[].mcpMtls` configuration in the `apigee-virtualhost` Helm chart.** |
| **565490083** | **Apigee hybrid MCP now supports the MCP `2026-07-28` stateless protocol by default and forwards OpenTelemetry trace context (`traceparent`, `tracestate`, and `baggage`) from a tool call's `_meta` field to the backend as HTTP headers on both stateless and stateful tool calls.** |
| **519116013** | **Disabled weak Diffie-Hellman (DH) TLS cipher suites on port `7070` (Prometheus `jmx_exporter`) in the `apigee-hybrid-cassandra` container.** |
| **500345401** | **The `apigee-telemetry` Helm chart now supports independent `tolerations` and `nodeSelector` configuration for the OpenTelemetry Collector (`metrics.collector`), Prometheus Adapter (`metrics.adapter`), and Stackdriver Exporters (`metrics.proxyStackdriverExporter` and `metrics.appStackdriverExporter`).** |
| **263483775** | **Added support for configuring Kubernetes [`topologySpreadConstraints`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/config-prop-ref#topologyspreadconstraints) globally (`topologySpreadConstraints`) and per component (`<component>.topologySpreadConstraints`) for Apigee hybrid runtime-pool workloads.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-111497](https://nvd.nist.gov/vuln/detail/CVE-2026-111497) * [CVE-2026-27171](https://nvd.nist.gov/vuln/detail/CVE-2026-27171) * [CVE-2026-76844](https://nvd.nist.gov/vuln/detail/CVE-2026-76844) * [CVE-2026-85091](https://nvd.nist.gov/vuln/detail/CVE-2026-85091) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-116585](https://nvd.nist.gov/vuln/detail/CVE-2026-116585) * [CVE-2026-116586](https://nvd.nist.gov/vuln/detail/CVE-2026-116586) * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerability:  * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2026-116585](https://nvd.nist.gov/vuln/detail/CVE-2026-116585) * [CVE-2026-116586](https://nvd.nist.gov/vuln/detail/CVE-2026-116586) * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) |

### Change

**The runtime moves to `ApigeeValkey`**

In Apigee hybrid v1.17.4, the runtime moves its key-value store from the
`ApigeeRedis` resource to the `ApigeeValkey` resource. The
[`ao.args.valkeyBackend`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/config-prop-ref#ao-args-valkeybackend)
property is now `true` by default. Apigee hybrid v1.17.5 contains the same
change. If you upgrade from v1.17.3 directly to v1.17.5, follow the same steps.

Before you upgrade to v1.17.4 or v1.17.5, read
[Prepare to move the runtime to Valkey](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/upgrade#prepare-valkey-cutover).
You must do the following:

* Make sure that your cluster runs v1.17.3 or a later 1.17 version, or
  v1.16.13 or a later 1.16 version. If it doesn't, the `apigee-operator` chart
  stops the upgrade with an error.
* In your overrides file, add a `valkey` block with the same properties and
  values as your `redis` block, except the `redis.image` properties.
* After you upgrade the Apigee operator, install the `apigee-valkey` chart and
  wait until the `ApigeeValkey` resource named `default` is running. Keep the
  `apigee-redis` chart installed, because a rollback needs it.

When the runtime moves to `ApigeeValkey`, the rate-limit counters reset to
zero. While the runtime pods restart, the old and new pods keep separate
counters, so the runtime can briefly allow more requests than a rate limit
permits. Plan the upgrade for a time with low traffic.

Before you upgrade to v1.18, you must upgrade to v1.17.6 or a later 1.17 patch
release. For the supported upgrade sequence, see
[Upgrading Apigee hybrid](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/upgrade#valkey-patch-sequence).

---
## 2026-11-11

### v1.16.14

On November 11, 2026 we released an updated version of the Apigee hybrid
software, v1.16.14.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.16.14](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Feature

**SanitizeUserPrompt and SanitizeModelResponse policies now support function calling**

The SanitizeUserPrompt and SanitizeModelResponse policies now handle LLM function calling
(tool use) flows. Two new optional XML elements extract function calling content for
Model Armor sanitization:

* `<FunctionResponseSource>` in SanitizeUserPrompt: extracts function/tool
  response data from user turns. Used as a fallback when `<UserPromptSource>`
  returns empty on function calling turns.
* `<FunctionCallSource>` in SanitizeModelResponse: extracts function call
  arguments from model responses. Used as a fallback when `<LLMResponseSource>`
  returns empty.

Default templates target the Gemini format and require no additional configuration.
For OpenAI and Anthropic formats, configure custom JSONPath templates.
For more information, see
[FunctionResponseSource](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/sanitize-user-prompt-policy#functionresponsesource) and
[FunctionCallSource](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/sanitize-llm-response-policy#functioncallsource).

### Change

**The runtime moves to `ApigeeValkey`**

In Apigee hybrid v1.16.14, the runtime moves its key-value store from the
`ApigeeRedis` resource to the `ApigeeValkey` resource. The
[`ao.args.valkeyBackend`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/config-prop-ref#ao-args-valkeybackend)
property is now `true` by default.

Before you upgrade to v1.16.14, read
[Prepare to move the runtime to Valkey](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade#prepare-valkey-cutover).
You must do the following:

* Make sure that your cluster runs v1.16.13 or a later 1.16 version, or
  v1.15.10 or a later 1.15 version. If it doesn't, the `apigee-operator` chart
  stops the upgrade with an error.
* In your overrides file, add a `valkey` block with the same properties and
  values as your `redis` block, except the `redis.image` properties.
* After you upgrade the Apigee operator, install the `apigee-valkey` chart and
  wait until the `ApigeeValkey` resource named `default` is running. Keep the
  `apigee-redis` chart installed, because a rollback needs it.

When the runtime moves to `ApigeeValkey`, the rate-limit counters reset to
zero. While the runtime pods restart, the old and new pods keep separate
counters, so the runtime can briefly allow more requests than a rate limit
permits. Plan the upgrade for a time with low traffic.

Before you upgrade to v1.18, you must upgrade to v1.17.6 or a later 1.17
patch release. From v1.16.14, you can use either of these upgrade paths:

* Upgrade to v1.16.15 or a later 1.16 patch release, and then upgrade to
  v1.17.6 or a later 1.17 patch release.
* Upgrade to v1.17.4 or v1.17.5, and then upgrade to v1.17.6 or a later 1.17
  patch release.

For the supported upgrade sequence, see
[Upgrading Apigee hybrid](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade#valkey-patch-sequence).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **575563262** | **Updated the Google Cloud client library stack to match Apigee hybrid 1.17 (protobuf 4.x, gRPC 1.82, GAX 2.83, Guava 33.5). With this update: (1) a malformed inbound gRPC request frame is now reported to the client as `grpc-status` `INTERNAL` (`13`) and recorded in analytics as `x-apigee.grpc.status=13`, instead of an Apigee `ServiceUnavailable` fault (`UNAVAILABLE`, `14`) with no `x-apigee.grpc.status`; (2) an `ExternalCallout` policy whose Google service account does not exist now fails with gRPC `UNAUTHENTICATED` (`16`) instead of `UNAVAILABLE` (`14`); and (3) Gson parse-error messages, such as in proxy validation errors, now end with a link to Gson's troubleshooting guide.** |
| **572875915** | **Fixed an issue where the `apigee-env` Helm chart and Apigee operator ignored the synchronizer `pollInterval` configuration (`synchronizer.pollInterval`, `envs[].pollInterval`, and `envs[].components.synchronizer.pollInterval`); configured values now take effect, and values below `60` seconds are raised to `60`.** |
| **572025634** | **Fixed an issue where responses with a compressed `text/event-stream` body to a proxy with an `EventFlow` returned a corrupted body; compressed `text/event-stream` responses now skip `EventFlow` processing and pass through intact.** |
| **560272924** | **Apigee hybrid now supports continuous-scan bidirectional gRPC streaming for the `SanitizeModelResponse` policy over Server-Sent Events (SSE) streams, preserving native LLM provider SSE JSON envelopes and event framing.** |
| **555332621** | **Fixed an issue where Model Armor policies did not honor `HTTPClient.managementplane.skip.proxy`: when set, Model Armor callouts now bypass the forward proxy like other `googleapis` traffic, while streaming (`ContinuousScan`) Model Armor traffic uses the forward proxy.** |
| **549779897** | **Apigee analytics now reports the Model Armor template, verdict, and matched filters for each request on both the prompt and model-response directions.** |
| **524115876** | **Fixed an intermittent HTTP `400` error in the `OASValidation` policy's strict parameter validation that rejected valid requests under load.** |
| **519116013** | **Disabled weak Diffie-Hellman (DH) TLS cipher suites on port `7070` (Prometheus `jmx_exporter`) in the `apigee-hybrid-cassandra` container.** |
| **500345401** | **The `apigee-telemetry` Helm chart now supports independent `tolerations` and `nodeSelector` configuration for the OpenTelemetry Collector (`metrics.collector`), Prometheus Adapter (`metrics.adapter`), and Stackdriver Exporters (`metrics.proxyStackdriverExporter` and `metrics.appStackdriverExporter`).** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-27171](https://nvd.nist.gov/vuln/detail/CVE-2026-27171) * [CVE-2026-76844](https://nvd.nist.gov/vuln/detail/CVE-2026-76844) * [CVE-2026-85091](https://nvd.nist.gov/vuln/detail/CVE-2026-85091) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerability:  * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-116585](https://nvd.nist.gov/vuln/detail/CVE-2026-116585) * [CVE-2026-116586](https://nvd.nist.gov/vuln/detail/CVE-2026-116586) * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerability:  * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) |

---
## 2026-11-03

### v1.15.10

On November 3, 2026 we released an updated version of the Apigee hybrid
software, v1.15.10.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.15.10](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **578314600** | **Fixed an issue where `apigee-connect-agent` ignored `HTTPS_PROXY` and failed to establish a tether in clusters that require an HTTP forward proxy for egress; the agent now uses HTTP/2 keepalive pings on the control-plane connection while honoring `HTTPS_PROXY` (including proxy credentials).** |
| **576707253** | **Removed the compromised emSign roots and the cross-signing Comodo AAA Services root from the system and Java (`cacerts`) trust stores across containers.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-116585](https://nvd.nist.gov/vuln/detail/CVE-2026-116585) * [CVE-2026-116586](https://nvd.nist.gov/vuln/detail/CVE-2026-116586) * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-116585](https://nvd.nist.gov/vuln/detail/CVE-2026-116585) * [CVE-2026-116586](https://nvd.nist.gov/vuln/detail/CVE-2026-116586) * [CVE-2026-40179](https://nvd.nist.gov/vuln/detail/CVE-2026-40179) * [CVE-2026-42151](https://nvd.nist.gov/vuln/detail/CVE-2026-42151) * [CVE-2026-42154](https://nvd.nist.gov/vuln/detail/CVE-2026-42154) * [CVE-2026-44903](https://nvd.nist.gov/vuln/detail/CVE-2026-44903) * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) |
| **N/A** | **Security fixes for `apigee-envoy`.**  This addresses the following vulnerabilities:  * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-111497](https://nvd.nist.gov/vuln/detail/CVE-2026-111497) * [CVE-2026-8286](https://nvd.nist.gov/vuln/detail/CVE-2026-8286) * [CVE-2026-8924](https://nvd.nist.gov/vuln/detail/CVE-2026-8924) * [CVE-2026-8927](https://nvd.nist.gov/vuln/detail/CVE-2026-8927) * [CVE-2026-92392](https://nvd.nist.gov/vuln/detail/CVE-2026-92392) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerability:  * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-udca`.**  This addresses the following vulnerabilities:  * [CVE-2026-116585](https://nvd.nist.gov/vuln/detail/CVE-2026-116585) * [CVE-2026-116586](https://nvd.nist.gov/vuln/detail/CVE-2026-116586) * [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerability:  * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) |

---
## 2026-10-30

### v1.16.13

On October 30, 2026 we released an updated version of the Apigee hybrid software, v1.16.13.

* For information about upgrading, see
  [Upgrading Apigee hybrid to v1.16.13](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information about new installations, see
  [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** Do not use Apigee hybrid v1.16.12 due to a potential regression in `apigee-connect-agent` (see known issue [578314600](https://docs.cloud.google.com/apigee/docs/release/known-issues#578314600)). Use v1.16.13 instead.
**Note:** This is a patch release. The container images used in patch releases are
integrated with the Apigee hybrid Helm charts. Upgrading to a patch by using
the Helm chart automatically updates the images. You don't typically need to
make manual image changes. For information about container image support in
Apigee hybrid releases, see
[Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **578314600** | **Fixed an issue where `apigee-connect-agent` ignored `HTTPS_PROXY` and failed to establish a tether in clusters that require an HTTP forward proxy for egress; the agent now uses HTTP/2 keepalive pings on the control-plane connection while honoring `HTTPS_PROXY` (including proxy credentials).** |
| **576707253** | **Removed the compromised emSign roots and the cross-signing Comodo AAA Services root from the system and Java (`cacerts`) trust stores across containers.** |
| **573622417** | **Fixed an issue where `apigee-ingressgateway` forwarded the `x-envoy-decorator-operation` header to upstream runtime and target backends.** |
| **492041991** | **Fixed an issue where `VerifyAPIKey` and `VerifyAccessToken` set the `apiproduct.operation.llmTokenQuota.*` flow variables from unmatched LLM operations; they are now set only from the LLM operations that matched the request.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-40179](https://nvd.nist.gov/vuln/detail/CVE-2026-40179) * [CVE-2026-42151](https://nvd.nist.gov/vuln/detail/CVE-2026-42151) * [CVE-2026-42154](https://nvd.nist.gov/vuln/detail/CVE-2026-42154) * [CVE-2026-44903](https://nvd.nist.gov/vuln/detail/CVE-2026-44903) * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) |
| **N/A** | **Security fixes for `apigee-envoy`.**  This addresses the following vulnerabilities:  * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-8286](https://nvd.nist.gov/vuln/detail/CVE-2026-8286) * [CVE-2026-8924](https://nvd.nist.gov/vuln/detail/CVE-2026-8924) * [CVE-2026-8927](https://nvd.nist.gov/vuln/detail/CVE-2026-8927) * [CVE-2026-92392](https://nvd.nist.gov/vuln/detail/CVE-2026-92392) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2026-18401](https://nvd.nist.gov/vuln/detail/CVE-2026-18401) * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-39822](https://nvd.nist.gov/vuln/detail/CVE-2026-39822) * [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/CVE-2026-42505) * [CVE-2026-54512](https://nvd.nist.gov/vuln/detail/CVE-2026-54512) * [CVE-2026-54513](https://nvd.nist.gov/vuln/detail/CVE-2026-54513) * [CVE-2026-54514](https://nvd.nist.gov/vuln/detail/CVE-2026-54514) * [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-59888](https://nvd.nist.gov/vuln/detail/CVE-2026-59888) * [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) * [CVE-2026-68494](https://nvd.nist.gov/vuln/detail/CVE-2026-68494) * [CVE-2026-77310](https://nvd.nist.gov/vuln/detail/CVE-2026-77310) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerability:  * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerability:  * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) |

---
## 2026-10-29

### v1.17.3

On October 29, 2026 we released an updated version of the Apigee hybrid software, v1.17.3.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.17.3](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/big-picture).

**Note:** Do not use Apigee hybrid v1.17.2 due to a potential regression in `apigee-connect-agent` (see known issue [578314600](https://docs.cloud.google.com/apigee/docs/release/known-issues#578314600)). Use v1.17.3 instead.
**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **578314600** | **Fixed an issue where `apigee-connect-agent` ignored `HTTPS_PROXY` and failed to establish a tether in clusters that require an HTTP forward proxy for egress; the agent now uses HTTP/2 keepalive pings on the control-plane connection while honoring `HTTPS_PROXY` (including proxy credentials).** |
| **576707253** | **Removed the compromised emSign roots and the cross-signing Comodo AAA Services root from the system and Java (`cacerts`) trust stores across containers.** |
| **573622417** | **Fixed an issue where `apigee-ingressgateway` forwarded the `x-envoy-decorator-operation` header to upstream runtime and target backends.** |
| **572025634** | **Fixed an issue where responses with a compressed `text/event-stream` body to a proxy with an `EventFlow` returned a corrupted body; compressed `text/event-stream` responses now skip `EventFlow` processing and pass through intact.** |
| **571378258** | **The `apigee-redis` container now uses the Valkey engine (version 8.1.10). The RESP2 wire protocol and `redis-server` and `redis-cli` binary names are unchanged.** |
| **568860869** | **Fixed an issue in the `RegularExpressionProtection` policy where patterns starting and ending with `.*` whose middle section contained regular expression syntax were matched as literal text instead of regular expressions.** |
| **560272924** | **Apigee hybrid now supports continuous-scan bidirectional gRPC streaming for the `SanitizeModelResponse` policy over Server-Sent Events (SSE) streams, preserving native LLM provider SSE JSON envelopes and event framing.** |
| **555332621** | **Fixed an issue where Model Armor policies did not honor `HTTPClient.managementplane.skip.proxy`: when set, Model Armor callouts now bypass the forward proxy like other `googleapis` traffic, while streaming (`ContinuousScan`) Model Armor traffic uses the forward proxy.** |
| **554114419** | **Fixed an issue where an `AssignMessage`, `HTTPModifier`, or `RaiseFault` policy that creates a new request (`createNew="true"`) in an HTTP/2 flow could not set the `:path` and `:authority` pseudo-headers and failed with an invalid-header error.** |
| **549779897** | **Apigee analytics now reports the Model Armor template, verdict, and matched filters for each request on both the prompt and model-response directions.** |
| **546141116** | **The `SemanticCacheLookup` policy now reports the cache key and cache name to analytics in the `ai_semantic_cache_key` and `ai_semantic_cache_name` fields.** |
| **535395491** | **Extension Processor (`ext_proc`) denials now return the status and body that the policy or FaultRule produced, instead of always returning HTTP `500`.** |
| **524115876** | **Fixed an intermittent HTTP `400` error in the `OASValidation` policy's strict parameter validation that rejected valid requests under load.** |
| **502231886** | **Fixed an issue where the `SanitizeUserPrompt` and `SanitizeModelResponse` policies failed to extract content using default source templates when the `<Source>` element was omitted and `<IgnoreUnresolvedVariables>` was set to `false`.** |
| **492041991** | **Fixed an issue where `VerifyAPIKey` and `VerifyAccessToken` set the `apiproduct.operation.llmTokenQuota.*` flow variables from unmatched LLM operations; they are now set only from the LLM operations that matched the request.** |
| **449228485** | **Fixed an issue where `podDisruptionBudget` overrides configured in the Helm charts were dropped by the Kubernetes API server.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-40179](https://nvd.nist.gov/vuln/detail/CVE-2026-40179) * [CVE-2026-42151](https://nvd.nist.gov/vuln/detail/CVE-2026-42151) * [CVE-2026-42154](https://nvd.nist.gov/vuln/detail/CVE-2026-42154) * [CVE-2026-44903](https://nvd.nist.gov/vuln/detail/CVE-2026-44903) * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) * [GHSA-gcjh-h69q-9w9g](https://osv.dev/vulnerability/GHSA-gcjh-h69q-9w9g) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-envoy`.**  This addresses the following vulnerabilities:  * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-35189](https://nvd.nist.gov/vuln/detail/CVE-2026-35189) * [CVE-2026-35191](https://nvd.nist.gov/vuln/detail/CVE-2026-35191) * [CVE-2026-42772](https://nvd.nist.gov/vuln/detail/CVE-2026-42772) * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-54872](https://nvd.nist.gov/vuln/detail/CVE-2026-54872) * [CVE-2026-54873](https://nvd.nist.gov/vuln/detail/CVE-2026-54873) * [CVE-2026-54875](https://nvd.nist.gov/vuln/detail/CVE-2026-54875) * [CVE-2026-58050](https://nvd.nist.gov/vuln/detail/CVE-2026-58050) * [CVE-2026-58051](https://nvd.nist.gov/vuln/detail/CVE-2026-58051) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) * [CVE-2026-66032](https://nvd.nist.gov/vuln/detail/CVE-2026-66032) * [CVE-2026-66033](https://nvd.nist.gov/vuln/detail/CVE-2026-66033) * [CVE-2026-66034](https://nvd.nist.gov/vuln/detail/CVE-2026-66034) * [CVE-2026-66035](https://nvd.nist.gov/vuln/detail/CVE-2026-66035) * [CVE-2026-72897](https://nvd.nist.gov/vuln/detail/CVE-2026-72897) * [CVE-2026-75804](https://nvd.nist.gov/vuln/detail/CVE-2026-75804) * [CVE-2026-75805](https://nvd.nist.gov/vuln/detail/CVE-2026-75805) * [CVE-2026-75806](https://nvd.nist.gov/vuln/detail/CVE-2026-75806) * [CVE-2026-77696](https://nvd.nist.gov/vuln/detail/CVE-2026-77696) * [CVE-2026-8286](https://nvd.nist.gov/vuln/detail/CVE-2026-8286) * [CVE-2026-84782](https://nvd.nist.gov/vuln/detail/CVE-2026-84782) * [CVE-2026-84784](https://nvd.nist.gov/vuln/detail/CVE-2026-84784) * [CVE-2026-8924](https://nvd.nist.gov/vuln/detail/CVE-2026-8924) * [CVE-2026-8927](https://nvd.nist.gov/vuln/detail/CVE-2026-8927) * [CVE-2026-92392](https://nvd.nist.gov/vuln/detail/CVE-2026-92392) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) * [GHSA-gcjh-h69q-9w9g](https://osv.dev/vulnerability/GHSA-gcjh-h69q-9w9g) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-63209](https://nvd.nist.gov/vuln/detail/CVE-2026-63209) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |

---
## 2026-10-21

### v1.15.9

On October 21, 2026 we released an updated version of the Apigee hybrid software, v1.15.9.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.15.9](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **573622417** | **Fixed an issue where `apigee-ingressgateway` forwarded the `x-envoy-decorator-operation` header to upstream runtime and target backends.** |
| **571378258** | **The `apigee-redis` container now uses the Valkey engine (version 8.1.10). The RESP2 wire protocol and `redis-server` and `redis-cli` binary names are unchanged.** |
| **568860869** | **Fixed an issue in the `RegularExpressionProtection` policy where patterns starting and ending with `.*` whose middle section contained regular expression syntax were matched as literal text instead of regular expressions.** |
| **565072374** | **Fixed an issue where `VerifyJWT` policies using a JWKS `uriRef` could return `steps.jwt.NoMatchingPublicKey` on the first request after the 5-minute JWKS cache TTL expired when the identity provider rotated keys. The cache now refreshes synchronously upon expiration.** |
| **535395491** | **Extension Processor (`ext_proc`) denials now return the status and body that the policy or FaultRule produced, instead of always returning HTTP `500`.** |
| **524115876** | **Fixed an intermittent HTTP `400` error in the `OASValidation` policy's strict parameter validation that rejected valid requests under load.** |
| **519729209** | **Fixed a SAML XML Signature Wrapping vulnerability in the `ValidateSAMLAssertion` policy.** |
| **502231886** | **Fixed an issue where the `SanitizeUserPrompt` and `SanitizeModelResponse` policies failed to extract content using default source templates when the `<Source>` element was omitted and `<IgnoreUnresolvedVariables>` was set to `false`.** |
| **432315283** | **Fixed an issue where changes to a multi-certificate truststore's trust anchors required a Message Processor restart when `features.truststore.multi_cert_bundle.enabled` was toggled at runtime; the outbound `SSLContext` now rebuilds automatically.** |
| **428750492** | **Removed the `required` validation constraint on the `strategy` and `stages` fields in the `ApigeeDeployment` CRD.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-35189](https://nvd.nist.gov/vuln/detail/CVE-2026-35189) * [CVE-2026-35191](https://nvd.nist.gov/vuln/detail/CVE-2026-35191) * [CVE-2026-42772](https://nvd.nist.gov/vuln/detail/CVE-2026-42772) * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-54872](https://nvd.nist.gov/vuln/detail/CVE-2026-54872) * [CVE-2026-54873](https://nvd.nist.gov/vuln/detail/CVE-2026-54873) * [CVE-2026-54875](https://nvd.nist.gov/vuln/detail/CVE-2026-54875) * [CVE-2026-58050](https://nvd.nist.gov/vuln/detail/CVE-2026-58050) * [CVE-2026-58051](https://nvd.nist.gov/vuln/detail/CVE-2026-58051) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) * [CVE-2026-66032](https://nvd.nist.gov/vuln/detail/CVE-2026-66032) * [CVE-2026-66033](https://nvd.nist.gov/vuln/detail/CVE-2026-66033) * [CVE-2026-66034](https://nvd.nist.gov/vuln/detail/CVE-2026-66034) * [CVE-2026-66035](https://nvd.nist.gov/vuln/detail/CVE-2026-66035) * [CVE-2026-72897](https://nvd.nist.gov/vuln/detail/CVE-2026-72897) * [CVE-2026-75804](https://nvd.nist.gov/vuln/detail/CVE-2026-75804) * [CVE-2026-75805](https://nvd.nist.gov/vuln/detail/CVE-2026-75805) * [CVE-2026-75806](https://nvd.nist.gov/vuln/detail/CVE-2026-75806) * [CVE-2026-77696](https://nvd.nist.gov/vuln/detail/CVE-2026-77696) * [CVE-2026-84782](https://nvd.nist.gov/vuln/detail/CVE-2026-84782) * [CVE-2026-84784](https://nvd.nist.gov/vuln/detail/CVE-2026-84784) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) * [CVE-2025-46392](https://nvd.nist.gov/vuln/detail/CVE-2025-46392) * [CVE-2026-10050](https://nvd.nist.gov/vuln/detail/CVE-2026-10050) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-2332](https://nvd.nist.gov/vuln/detail/CVE-2026-2332) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-6790](https://nvd.nist.gov/vuln/detail/CVE-2026-6790) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) * [CVE-2025-46392](https://nvd.nist.gov/vuln/detail/CVE-2025-46392) * [CVE-2026-10050](https://nvd.nist.gov/vuln/detail/CVE-2026-10050) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-2332](https://nvd.nist.gov/vuln/detail/CVE-2026-2332) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-6790](https://nvd.nist.gov/vuln/detail/CVE-2026-6790) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2025-46392](https://nvd.nist.gov/vuln/detail/CVE-2025-46392) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) * [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) * [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) * [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) |
| **N/A** | **Security fixes for `apigee-udca`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) * [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) * [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) * [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) * [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) * [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) * [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) * [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) * [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) * [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) * [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) * [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) * [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) * [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) * [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) |

---
## 2026-10-14

### v1.16.11

On October 14, 2026 we released an updated version of the Apigee hybrid software, v1.16.11.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.16.11](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **565072374** | **Fixed an issue where `VerifyJWT` policies using a JWKS `uriRef` could return `steps.jwt.NoMatchingPublicKey` on the first request after the 5-minute JWKS cache TTL expired when the identity provider rotated keys. The cache now refreshes synchronously upon expiration.** |
| **556680325** | **Fixed a server-side request forgery (SSRF) vulnerability in URL host validation for the `SemanticCacheLookup` policy.** |
| **535395491** | **Extension Processor (`ext_proc`) denials now return the status and body that the policy or FaultRule produced, instead of always returning HTTP `500`.** |
| **513032450** | **Fixed an issue where `apigee-connect-agent` control-plane connections could hang for up to 2 hours when silently dropped by a network intermediary by restoring a 15-second TCP keep-alive.** |
| **502540992** | **Fixed an issue where the `SemanticCacheLookup` policy was incompatible with Vertex AI Vector Search Private Service Connect (PSC) endpoints by adding gRPC transport support via `<PrivateServiceConnect><GrpcEndpoint>`.** |
| **492042425** | **Fixed an issue in the `LLMTokenQuota` policy where operation-level token quota values configured on an API product were not applied at runtime, causing product-level quota values to be enforced instead.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-35189](https://nvd.nist.gov/vuln/detail/CVE-2026-35189) * [CVE-2026-35191](https://nvd.nist.gov/vuln/detail/CVE-2026-35191) * [CVE-2026-42772](https://nvd.nist.gov/vuln/detail/CVE-2026-42772) * [CVE-2026-5450](https://nvd.nist.gov/vuln/detail/CVE-2026-5450) * [CVE-2026-54872](https://nvd.nist.gov/vuln/detail/CVE-2026-54872) * [CVE-2026-54873](https://nvd.nist.gov/vuln/detail/CVE-2026-54873) * [CVE-2026-54875](https://nvd.nist.gov/vuln/detail/CVE-2026-54875) * [CVE-2026-58050](https://nvd.nist.gov/vuln/detail/CVE-2026-58050) * [CVE-2026-58051](https://nvd.nist.gov/vuln/detail/CVE-2026-58051) * [CVE-2026-5928](https://nvd.nist.gov/vuln/detail/CVE-2026-5928) * [CVE-2026-66032](https://nvd.nist.gov/vuln/detail/CVE-2026-66032) * [CVE-2026-66033](https://nvd.nist.gov/vuln/detail/CVE-2026-66033) * [CVE-2026-66034](https://nvd.nist.gov/vuln/detail/CVE-2026-66034) * [CVE-2026-66035](https://nvd.nist.gov/vuln/detail/CVE-2026-66035) * [CVE-2026-72897](https://nvd.nist.gov/vuln/detail/CVE-2026-72897) * [CVE-2026-75804](https://nvd.nist.gov/vuln/detail/CVE-2026-75804) * [CVE-2026-75805](https://nvd.nist.gov/vuln/detail/CVE-2026-75805) * [CVE-2026-75806](https://nvd.nist.gov/vuln/detail/CVE-2026-75806) * [CVE-2026-77696](https://nvd.nist.gov/vuln/detail/CVE-2026-77696) * [CVE-2026-84782](https://nvd.nist.gov/vuln/detail/CVE-2026-84782) * [CVE-2026-84784](https://nvd.nist.gov/vuln/detail/CVE-2026-84784) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerability:  * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) * [CVE-2025-46392](https://nvd.nist.gov/vuln/detail/CVE-2025-46392) * [CVE-2026-10050](https://nvd.nist.gov/vuln/detail/CVE-2026-10050) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-2332](https://nvd.nist.gov/vuln/detail/CVE-2026-2332) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-6790](https://nvd.nist.gov/vuln/detail/CVE-2026-6790) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) * [CVE-2025-46392](https://nvd.nist.gov/vuln/detail/CVE-2025-46392) * [CVE-2026-10050](https://nvd.nist.gov/vuln/detail/CVE-2026-10050) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-2332](https://nvd.nist.gov/vuln/detail/CVE-2026-2332) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-6790](https://nvd.nist.gov/vuln/detail/CVE-2026-6790) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerability:  * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2025-46392](https://nvd.nist.gov/vuln/detail/CVE-2025-46392) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) |

---
## 2026-10-07

### v1.14.9

On October 7, 2026 we released an updated version of the Apigee hybrid software, v1.14.9.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.14.9](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **565072374** | **Fixed an issue where `VerifyJWT` policies using a JWKS `uriRef` could return `steps.jwt.NoMatchingPublicKey` on the first request after the 5-minute JWKS cache TTL expired when the identity provider rotated keys. The cache now refreshes synchronously upon expiration.** |
| **564969400** | **Fixed an issue where variables initialized from an empty `<Value/>` element in `AssignMessage` (`AssignVariable`) were not treated as empty strings when referenced in message template functions such as `replaceAll`.** |
| **558888960** | **Fixed an issue in distributed tracing where the target URL was omitted from outbound target request span attributes after a request-flow policy step executed.** |
| **554114419** | **Apigee hybrid now allows policies to modify HTTP/2 request pseudo-headers (`:path` and `:authority`) when communicating over HTTP/2.** |
| **548763108** | **Hardened Message Processor outbound HTTP validation to block requests to internal Kubernetes cluster hostnames (`*.svc.cluster.local`).** |
| **513032450** | **Fixed an issue where `apigee-connect-agent` control-plane connections could hang for up to 2 hours when silently dropped by a network intermediary by restoring a 15-second TCP keep-alive.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-14456](https://nvd.nist.gov/vuln/detail/CVE-2026-14456) * [CVE-2026-14457](https://nvd.nist.gov/vuln/detail/CVE-2026-14457) * [CVE-2026-18798](https://nvd.nist.gov/vuln/detail/CVE-2026-18798) * [CVE-2026-54874](https://nvd.nist.gov/vuln/detail/CVE-2026-54874) * [CVE-2026-63072](https://nvd.nist.gov/vuln/detail/CVE-2026-63072) * [CVE-2026-63073](https://nvd.nist.gov/vuln/detail/CVE-2026-63073) * [CVE-2026-63074](https://nvd.nist.gov/vuln/detail/CVE-2026-63074) * [CVE-2026-63075](https://nvd.nist.gov/vuln/detail/CVE-2026-63075) * [CVE-2026-63076](https://nvd.nist.gov/vuln/detail/CVE-2026-63076) * [CVE-2026-75803](https://nvd.nist.gov/vuln/detail/CVE-2026-75803) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2025-46392](https://nvd.nist.gov/vuln/detail/CVE-2025-46392) * [CVE-2026-13506](https://nvd.nist.gov/vuln/detail/CVE-2026-13506) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2025-46392](https://nvd.nist.gov/vuln/detail/CVE-2025-46392) * [CVE-2026-13506](https://nvd.nist.gov/vuln/detail/CVE-2026-13506) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerabilities:  * [CVE-2026-43871](https://nvd.nist.gov/vuln/detail/CVE-2026-43871) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-81871](https://nvd.nist.gov/vuln/detail/CVE-2026-81871) * [CVE-2026-81872](https://nvd.nist.gov/vuln/detail/CVE-2026-81872) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2025-46392](https://nvd.nist.gov/vuln/detail/CVE-2025-46392) * [CVE-2026-13506](https://nvd.nist.gov/vuln/detail/CVE-2026-13506) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-13506](https://nvd.nist.gov/vuln/detail/CVE-2026-13506) * [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) * [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) * [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763) |
| **N/A** | **Security fixes for `apigee-udca`.**  This addresses the following vulnerabilities:  * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |

---
## 2026-09-30

### v1.17.1

On September 30, 2026 we released an updated version of the Apigee hybrid software, v1.17.1.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.17.1](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Feature

**External Cassandra datastore support**

Apigee hybrid v1.17.1 adds support for connecting an Apigee hybrid runtime to a Cassandra datastore that runs in a separate Kubernetes cluster (**external datastore** mode). In external datastore mode, the runtime cluster runs with `cassandra.replicaCount: 0` (no local Cassandra pods) and connects to the remote Cassandra ring using the [`cassandra.properties.externalHost`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/config-prop-ref#cassandra) property (a comma-separated list of remote Cassandra IP addresses) and the optional [`cassandra.properties.externalEndpointsSync`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/config-prop-ref#cassandra) property for dynamic endpoint synchronization.

For more information, see [Use an external Cassandra datastore](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/cassandra-external) and [Configuration property reference](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/config-prop-ref#cassandra).

### Change

**The Apigee operator's Kubernetes manager role now includes the core `endpoints` permission.**

In v1.17.1, the Apigee operator's manager role is granted the core (`""` API group) [`endpoints`](https://kubernetes.io/docs/concepts/services-networking/service/#endpoints) resource, with the verbs `get`, `list`, `watch`, `create`, `update`, `patch`, and `delete`. This role is the namespaced `apigee-manager-role` Kubernetes `Role` created by default in the `apigee` namespace. The operator needs this permission for the external (cross-cluster) Cassandra datastore feature: when a datastore uses an external host, the operator directly manages the `Endpoints` object of the selectorless Kubernetes `Service` that fronts it.

This permission is granted to **all** v1.17.1 installations, whether or not you use an external datastore. It is added to the operator's manager role and is not gated on any configuration property, so security teams that audit operator permissions should expect it after upgrading. Because the grant is on a namespaced `Role`, the new access is limited to the Apigee namespace and does not extend cluster-wide.

Most installations require no action. The `apigee-operator` Helm chart defines this role, so running `helm upgrade` on the `apigee-operator` chart grants the permission automatically.

If you self-manage the Apigee operator's Kubernetes RBAC, meaning you prevent Helm from creating or updating the operator's `Role` objects, add the `endpoints` resource to the existing core (`""`) API group rule of the `apigee-manager-role` `Role` in the Apigee namespace, or append the following rule:

```
- apiGroups: [""]
  resources: ["endpoints"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

If you self-manage the operator's RBAC, add this permission before you upgrade to v1.17.1. If you have already upgraded without this permission, apply the update to your role configuration to ensure proper operator functionality. Without this permission, the operator cannot manage the `Endpoints` object of an external datastore, so the external datastore feature does not work. If you do not use an external datastore, the operator works without this permission.

**Note:** The [`ao.args.disableManagedClusterRoles`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/config-prop-ref#ao-args-disablemanagedclusterroles) property does not apply to this change. That property governs only `ClusterRole` and `ClusterRoleBinding` objects, whereas this permission is added to a namespaced `Role`.

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **565753858** | **Fixed an issue where the `apigee-mcp-server` controller dropped pod-level volumes configured on the `mcpServer` component (such as `fwi-token` volumes when Federated Workload Identity is enabled), causing `ReplicaSet` creation to fail.** |
| **565072374** | **Fixed an issue where `VerifyJWT` policies using a JWKS `uriRef` could return `steps.jwt.NoMatchingPublicKey` on the first request after the 5-minute JWKS cache TTL expired when the identity provider rotated keys. The cache now refreshes synchronously upon expiration.** |
| **564969400** | **Fixed an issue where variables initialized from an empty `<Value/>` element in `AssignMessage` (`AssignVariable`) were not treated as empty strings when referenced in message template functions such as `replaceAll`.** |
| **563557547** | **Fixed an issue where EventFlow (Server-Sent Events) could coalesce multiple events into a single policy invocation under burst traffic on the `http-adaptor` datapath, producing malformed SSE responses.** |
| **560372165** | **Fixed a synchronizer readiness-gate deadlock that could leave a Message Processor on an older contract revision and return `404 ApplicationNotFound` for newly deployed standard proxies.** |
| **560130499** | **Fixed a security issue by hardening the `JavaCallout` policy sandbox.** |
| **558888960** | **Fixed an issue in distributed tracing where the target URL was omitted from outbound target request span attributes after a request-flow policy step executed.** |
| **556750755** | **Fixed an issue where EventFlow (Server-Sent Events) dropped or truncated events following a large (>16 KB) event under load on the `http-adaptor` datapath.** |
| **556680325** | **Fixed a server-side request forgery (SSRF) vulnerability in URL host validation for the `SemanticCacheLookup` policy.** |
| **554114419** | **Apigee hybrid now allows policies to modify HTTP/2 request pseudo-headers (`:path` and `:authority`) when communicating over HTTP/2.** |
| **548763108** | **Hardened Message Processor outbound HTTP validation to block requests to internal Kubernetes cluster hostnames (`*.svc.cluster.local`).** |
| **547712217** | **Fixed an issue where EventFlow (Server-Sent Events) responses larger than 16 KB could be truncated or corrupted across socket reads.** |
| **531783017** | **Fixed a security issue in the `MessageLogging` policy where syslog-over-TLS did not verify the server TLS certificate hostname when `<Enforce>true</Enforce>` was configured in `<SSLInfo>`.** |
| **513032450** | **Fixed an issue where `apigee-connect-agent` control-plane connections could hang for up to 2 hours when silently dropped by a network intermediary by restoring a 15-second TCP keep-alive.** |
| **432315283** | **Fixed an issue where only the first certificate in a multi-certificate PEM bundle uploaded to a single truststore alias was registered when the `features.truststore.multi_cert_bundle.enabled` environment property is set to `true`.** |
| **357042873** | **Fixed an issue where `apigee-cassandra-schema-readiness` init container logs were redirected to `/dev/null`, improving troubleshooting visibility.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerability:  * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2022-42003](https://nvd.nist.gov/vuln/detail/CVE-2022-42003) * [CVE-2022-42004](https://nvd.nist.gov/vuln/detail/CVE-2022-42004) * [CVE-2024-45336](https://nvd.nist.gov/vuln/detail/CVE-2024-45336) * [CVE-2024-45341](https://nvd.nist.gov/vuln/detail/CVE-2024-45341) * [CVE-2024-47554](https://nvd.nist.gov/vuln/detail/CVE-2024-47554) * [CVE-2025-0913](https://nvd.nist.gov/vuln/detail/CVE-2025-0913) * [CVE-2025-22866](https://nvd.nist.gov/vuln/detail/CVE-2025-22866) * [CVE-2025-22870](https://nvd.nist.gov/vuln/detail/CVE-2025-22870) * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) * [CVE-2025-22873](https://nvd.nist.gov/vuln/detail/CVE-2025-22873) * [CVE-2025-4673](https://nvd.nist.gov/vuln/detail/CVE-2025-4673) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) * [CVE-2025-47906](https://nvd.nist.gov/vuln/detail/CVE-2025-47906) * [CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907) * [CVE-2025-47912](https://nvd.nist.gov/vuln/detail/CVE-2025-47912) * [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924) * [CVE-2025-52999](https://nvd.nist.gov/vuln/detail/CVE-2025-52999) * [CVE-2025-58183](https://nvd.nist.gov/vuln/detail/CVE-2025-58183) * [CVE-2025-58185](https://nvd.nist.gov/vuln/detail/CVE-2025-58185) * [CVE-2025-58186](https://nvd.nist.gov/vuln/detail/CVE-2025-58186) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58189](https://nvd.nist.gov/vuln/detail/CVE-2025-58189) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-61724](https://nvd.nist.gov/vuln/detail/CVE-2025-61724) * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-61727](https://nvd.nist.gov/vuln/detail/CVE-2025-61727) * [CVE-2025-61728](https://nvd.nist.gov/vuln/detail/CVE-2025-61728) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61730](https://nvd.nist.gov/vuln/detail/CVE-2025-61730) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) * [CVE-2025-68121](https://nvd.nist.gov/vuln/detail/CVE-2025-68121) * [CVE-2025-68161](https://nvd.nist.gov/vuln/detail/CVE-2025-68161) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) * [CVE-2026-27139](https://nvd.nist.gov/vuln/detail/CVE-2026-27139) * [CVE-2026-27140](https://nvd.nist.gov/vuln/detail/CVE-2026-27140) * [CVE-2026-27142](https://nvd.nist.gov/vuln/detail/CVE-2026-27142) * [CVE-2026-27143](https://nvd.nist.gov/vuln/detail/CVE-2026-27143) * [CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144) * [CVE-2026-27145](https://nvd.nist.gov/vuln/detail/CVE-2026-27145) * [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/CVE-2026-32280) * [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/CVE-2026-32281) * [CVE-2026-32282](https://nvd.nist.gov/vuln/detail/CVE-2026-32282) * [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/CVE-2026-32283) * [CVE-2026-32288](https://nvd.nist.gov/vuln/detail/CVE-2026-32288) * [CVE-2026-32289](https://nvd.nist.gov/vuln/detail/CVE-2026-32289) * [CVE-2026-33811](https://nvd.nist.gov/vuln/detail/CVE-2026-33811) * [CVE-2026-33814](https://nvd.nist.gov/vuln/detail/CVE-2026-33814) * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-34477](https://nvd.nist.gov/vuln/detail/CVE-2026-34477) * [CVE-2026-34480](https://nvd.nist.gov/vuln/detail/CVE-2026-34480) * [CVE-2026-39817](https://nvd.nist.gov/vuln/detail/CVE-2026-39817) * [CVE-2026-39819](https://nvd.nist.gov/vuln/detail/CVE-2026-39819) * [CVE-2026-39820](https://nvd.nist.gov/vuln/detail/CVE-2026-39820) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-39822](https://nvd.nist.gov/vuln/detail/CVE-2026-39822) * [CVE-2026-39823](https://nvd.nist.gov/vuln/detail/CVE-2026-39823) * [CVE-2026-39825](https://nvd.nist.gov/vuln/detail/CVE-2026-39825) * [CVE-2026-39826](https://nvd.nist.gov/vuln/detail/CVE-2026-39826) * [CVE-2026-39836](https://nvd.nist.gov/vuln/detail/CVE-2026-39836) * [CVE-2026-42499](https://nvd.nist.gov/vuln/detail/CVE-2026-42499) * [CVE-2026-42501](https://nvd.nist.gov/vuln/detail/CVE-2026-42501) * [CVE-2026-42504](https://nvd.nist.gov/vuln/detail/CVE-2026-42504) * [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/CVE-2026-42505) * [CVE-2026-42507](https://nvd.nist.gov/vuln/detail/CVE-2026-42507) * [CVE-2026-50193](https://nvd.nist.gov/vuln/detail/CVE-2026-50193) * [CVE-2026-54512](https://nvd.nist.gov/vuln/detail/CVE-2026-54512) * [CVE-2026-54513](https://nvd.nist.gov/vuln/detail/CVE-2026-54513) * [CVE-2026-54514](https://nvd.nist.gov/vuln/detail/CVE-2026-54514) * [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-r7wm-3cxj-wff9](https://osv.dev/vulnerability/GHSA-r7wm-3cxj-wff9) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2026-13506](https://nvd.nist.gov/vuln/detail/CVE-2026-13506) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2026-13506](https://nvd.nist.gov/vuln/detail/CVE-2026-13506) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerability:  * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerability:  * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2026-13506](https://nvd.nist.gov/vuln/detail/CVE-2026-13506) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-13506](https://nvd.nist.gov/vuln/detail/CVE-2026-13506) * [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) * [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) * [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerability:  * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) |

---
## 2026-09-24

### v1.15.8

On September 24, 2026 we released an updated version of the Apigee hybrid software, v1.15.8.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.15.8](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **535928300** | **Fixed a security issue in JWT refresh token revocation handling.** |
| **535683286** | **Fixed a security issue in HTTP target interim-response (`103 Early Hints`) handling to prevent response desynchronization.** |
| **534852923** | **Fixed a security issue in the `JavaCallout` policy.** |
| **534420582** | **The `JSONThreatProtection` policy now supports an optional `<RejectDuplicateKeys>` child element that rejects JSON payloads containing duplicate keys within the same object.** |
| **531773665** | **Fixed an issue where the `VerifyAPIKey` policy could fail with a `NullPointerException` when reading developer attributes.** |
| **469642464** | **Improved input validation in AI protection policies to prevent server-side request forgery (SSRF).** |
| **449228485** | **Apigee hybrid now supports configuring custom Kubernetes `PodDisruptionBudget` (`minAvailable` or `maxUnavailable`) values for Apigee hybrid components in your `overrides.yaml` file.** |

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2025-13151](https://nvd.nist.gov/vuln/detail/CVE-2025-13151) * [CVE-2025-14524](https://nvd.nist.gov/vuln/detail/CVE-2025-14524) * [CVE-2025-14819](https://nvd.nist.gov/vuln/detail/CVE-2025-14819) * [CVE-2026-14456](https://nvd.nist.gov/vuln/detail/CVE-2026-14456) * [CVE-2026-14457](https://nvd.nist.gov/vuln/detail/CVE-2026-14457) * [CVE-2026-14662](https://nvd.nist.gov/vuln/detail/CVE-2026-14662) * [CVE-2026-14663](https://nvd.nist.gov/vuln/detail/CVE-2026-14663) * [CVE-2026-14664](https://nvd.nist.gov/vuln/detail/CVE-2026-14664) * [CVE-2026-14666](https://nvd.nist.gov/vuln/detail/CVE-2026-14666) * [CVE-2026-14668](https://nvd.nist.gov/vuln/detail/CVE-2026-14668) * [CVE-2026-14669](https://nvd.nist.gov/vuln/detail/CVE-2026-14669) * [CVE-2026-14670](https://nvd.nist.gov/vuln/detail/CVE-2026-14670) * [CVE-2026-14671](https://nvd.nist.gov/vuln/detail/CVE-2026-14671) * [CVE-2026-14672](https://nvd.nist.gov/vuln/detail/CVE-2026-14672) * [CVE-2026-14673](https://nvd.nist.gov/vuln/detail/CVE-2026-14673) * [CVE-2026-14677](https://nvd.nist.gov/vuln/detail/CVE-2026-14677) * [CVE-2026-14678](https://nvd.nist.gov/vuln/detail/CVE-2026-14678) * [CVE-2026-14679](https://nvd.nist.gov/vuln/detail/CVE-2026-14679) * [CVE-2026-14680](https://nvd.nist.gov/vuln/detail/CVE-2026-14680) * [CVE-2026-14681](https://nvd.nist.gov/vuln/detail/CVE-2026-14681) * [CVE-2026-15741](https://nvd.nist.gov/vuln/detail/CVE-2026-15741) * [CVE-2026-15742](https://nvd.nist.gov/vuln/detail/CVE-2026-15742) * [CVE-2026-16239](https://nvd.nist.gov/vuln/detail/CVE-2026-16239) * [CVE-2026-16241](https://nvd.nist.gov/vuln/detail/CVE-2026-16241) * [CVE-2026-18024](https://nvd.nist.gov/vuln/detail/CVE-2026-18024) * [CVE-2026-18408](https://nvd.nist.gov/vuln/detail/CVE-2026-18408) * [CVE-2026-18798](https://nvd.nist.gov/vuln/detail/CVE-2026-18798) * [CVE-2026-19385](https://nvd.nist.gov/vuln/detail/CVE-2026-19385) * [CVE-2026-1965](https://nvd.nist.gov/vuln/detail/CVE-2026-1965) * [CVE-2026-34743](https://nvd.nist.gov/vuln/detail/CVE-2026-34743) * [CVE-2026-3783](https://nvd.nist.gov/vuln/detail/CVE-2026-3783) * [CVE-2026-3784](https://nvd.nist.gov/vuln/detail/CVE-2026-3784) * [CVE-2026-3805](https://nvd.nist.gov/vuln/detail/CVE-2026-3805) * [CVE-2026-4873](https://nvd.nist.gov/vuln/detail/CVE-2026-4873) * [CVE-2026-54874](https://nvd.nist.gov/vuln/detail/CVE-2026-54874) * [CVE-2026-5545](https://nvd.nist.gov/vuln/detail/CVE-2026-5545) * [CVE-2026-5773](https://nvd.nist.gov/vuln/detail/CVE-2026-5773) * [CVE-2026-6253](https://nvd.nist.gov/vuln/detail/CVE-2026-6253) * [CVE-2026-6276](https://nvd.nist.gov/vuln/detail/CVE-2026-6276) * [CVE-2026-63072](https://nvd.nist.gov/vuln/detail/CVE-2026-63072) * [CVE-2026-63073](https://nvd.nist.gov/vuln/detail/CVE-2026-63073) * [CVE-2026-63074](https://nvd.nist.gov/vuln/detail/CVE-2026-63074) * [CVE-2026-63075](https://nvd.nist.gov/vuln/detail/CVE-2026-63075) * [CVE-2026-63076](https://nvd.nist.gov/vuln/detail/CVE-2026-63076) * [CVE-2026-6429](https://nvd.nist.gov/vuln/detail/CVE-2026-6429) * [CVE-2026-6464](https://nvd.nist.gov/vuln/detail/CVE-2026-6464) * [CVE-2026-6469](https://nvd.nist.gov/vuln/detail/CVE-2026-6469) * [CVE-2026-6470](https://nvd.nist.gov/vuln/detail/CVE-2026-6470) * [CVE-2026-6471](https://nvd.nist.gov/vuln/detail/CVE-2026-6471) * [CVE-2026-6473](https://nvd.nist.gov/vuln/detail/CVE-2026-6473) * [CVE-2026-7168](https://nvd.nist.gov/vuln/detail/CVE-2026-7168) * [CVE-2026-75803](https://nvd.nist.gov/vuln/detail/CVE-2026-75803) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-54512](https://nvd.nist.gov/vuln/detail/CVE-2026-54512) * [CVE-2026-54513](https://nvd.nist.gov/vuln/detail/CVE-2026-54513) * [CVE-2026-54514](https://nvd.nist.gov/vuln/detail/CVE-2026-54514) * [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-59888](https://nvd.nist.gov/vuln/detail/CVE-2026-59888) * [GHSA-72hv-8253-57qq](https://osv.dev/vulnerability/GHSA-72hv-8253-57qq) * [GHSA-r7wm-3cxj-wff9](https://osv.dev/vulnerability/GHSA-r7wm-3cxj-wff9) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [GHSA-mhm7-754m-9p8w](https://osv.dev/vulnerability/GHSA-mhm7-754m-9p8w) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [GHSA-mhm7-754m-9p8w](https://osv.dev/vulnerability/GHSA-mhm7-754m-9p8w) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerabilities:  * [CVE-2026-43871](https://nvd.nist.gov/vuln/detail/CVE-2026-43871) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-81871](https://nvd.nist.gov/vuln/detail/CVE-2026-81871) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) * [GHSA-w67g-5rqw-f597](https://osv.dev/vulnerability/GHSA-w67g-5rqw-f597) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-81870](https://nvd.nist.gov/vuln/detail/CVE-2026-81870) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [CVE-2026-75595](https://nvd.nist.gov/vuln/detail/CVE-2026-75595) * [CVE-2026-75596](https://nvd.nist.gov/vuln/detail/CVE-2026-75596) * [GHSA-mhm7-754m-9p8w](https://osv.dev/vulnerability/GHSA-mhm7-754m-9p8w) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [GHSA-mhm7-754m-9p8w](https://osv.dev/vulnerability/GHSA-mhm7-754m-9p8w) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |

### Change

**Correction: API base path limit for Apigee hybrid organizations**

The [December 16, 2024](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#December_16_2024) release note for enhanced per-environment proxy limits stated that the maximum number of API base paths per Apigee organization is 3000. That number is incorrect. The maximum number of API base paths per organization is 6,000 for both Apigee and Apigee hybrid.

For optimal performance, Apigee recommends using no more than 3,000 API proxy basepaths per environment or environment group. This is a recommendation, not an enforced limit.

For more information, see [Limits](https://docs.cloud.google.com/apigee/docs/api-platform/reference/limits#environment-and-organization) and [Enhanced per-environment proxy limits](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/enhanced-proxy-limits).

---
## 2026-09-17

### v1.16.10

On September 17, 2026 we released an updated version of the Apigee hybrid software, v1.16.10.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.16.10](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **556750755** | **Fixed an issue where EventFlow (Server-Sent Events) dropped or truncated events following a large (>16 KB) event under load on the `http-adaptor` datapath.** |
| **547712217** | **Fixed an issue where EventFlow (Server-Sent Events) responses larger than 16 KB could be truncated or corrupted across socket reads.** |
| **519729209** | **Fixed a SAML XML Signature Wrapping (XSW) vulnerability in the `ValidateSAMLAssertion` policy.** |
| **514384893** | **Hardened the `Script` policy to block server-side request forgery (SSRF) to link-local addresses.** |
| **505645076** | **Fixed a security issue in the `OAuthV2` policy to prevent unauthorized token injection via HTTP form parameters.** |
| **505543289** | **Fixed thread-safety issues in the Netty client connection pool and channel lifecycle.** |
| **503817773** | **Improved security in the `OAuthV2` policy implicit grant `redirect_uri` validation.** |
| **502268966** | **Apigee hybrid now supports optional decoding of percent-encoded path separators (`%2F` and `%5C`) before flow selection via the `request.path.decode.encoded.separators` proxy property.** |
| **480770263** | **Fixed an issue in the `SpikeArrest` policy to handle edge cases that previously caused `NullPointerException` and `500` errors.** |
| **472526232** | **Improved SAML assertion validation in the `ValidateSAMLAssertion` policy against entity and comment injection.** |
| **470375542** | **Fixed a memory leak in `WSFrameDecoder` that could result in a spike in `503` responses with `no_healthy_upstream` errors.** |
| **449228485** | **Apigee hybrid now supports configuring custom Kubernetes `PodDisruptionBudget` (`minAvailable` or `maxUnavailable`) values for Apigee hybrid components in your `overrides.yaml` file.** |
| **402250928** | **Apigee hybrid now supports routing outbound calls from AI policies, such as the Model Armor and semantic caching policies, through an HTTP forward proxy.** |

### Feature

**Kubernetes 1.36 support**

Apigee hybrid v1.16.10 adds support for Kubernetes 1.36 on Google Kubernetes Engine (GKE), Google Distributed Cloud Virtual for VMware (vSphere), Google Distributed Cloud Virtual for bare metal, Amazon EKS, Azure AKS, and Rancher Kubernetes Engine (RKE2).

For more information, see [Supported platforms](https://docs.cloud.google.com/apigee/docs/hybrid/supported-platforms).

### Feature

**Forward proxy support for AI policies**

Apigee hybrid v1.16.10 adds forward proxy support for AI policies, such as the Model Armor and semantic caching policies. Outbound calls from these policies can now be routed through an HTTP forward proxy.

For more information, see [Configure a forward proxy](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/forward-proxy), [Get started with the Model Armor policies](https://docs.cloud.google.com/apigee/docs/api-platform/tutorials/using-model-armor-policies), and [Get started with semantic caching policies](https://docs.cloud.google.com/apigee/docs/api-platform/tutorials/using-semantic-caching-policies).

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2025-13151](https://nvd.nist.gov/vuln/detail/CVE-2025-13151) * [CVE-2025-14524](https://nvd.nist.gov/vuln/detail/CVE-2025-14524) * [CVE-2025-14819](https://nvd.nist.gov/vuln/detail/CVE-2025-14819) * [CVE-2026-14456](https://nvd.nist.gov/vuln/detail/CVE-2026-14456) * [CVE-2026-14457](https://nvd.nist.gov/vuln/detail/CVE-2026-14457) * [CVE-2026-14662](https://nvd.nist.gov/vuln/detail/CVE-2026-14662) * [CVE-2026-14663](https://nvd.nist.gov/vuln/detail/CVE-2026-14663) * [CVE-2026-14664](https://nvd.nist.gov/vuln/detail/CVE-2026-14664) * [CVE-2026-14666](https://nvd.nist.gov/vuln/detail/CVE-2026-14666) * [CVE-2026-14668](https://nvd.nist.gov/vuln/detail/CVE-2026-14668) * [CVE-2026-14669](https://nvd.nist.gov/vuln/detail/CVE-2026-14669) * [CVE-2026-14670](https://nvd.nist.gov/vuln/detail/CVE-2026-14670) * [CVE-2026-14671](https://nvd.nist.gov/vuln/detail/CVE-2026-14671) * [CVE-2026-14672](https://nvd.nist.gov/vuln/detail/CVE-2026-14672) * [CVE-2026-14673](https://nvd.nist.gov/vuln/detail/CVE-2026-14673) * [CVE-2026-14677](https://nvd.nist.gov/vuln/detail/CVE-2026-14677) * [CVE-2026-14678](https://nvd.nist.gov/vuln/detail/CVE-2026-14678) * [CVE-2026-14679](https://nvd.nist.gov/vuln/detail/CVE-2026-14679) * [CVE-2026-14680](https://nvd.nist.gov/vuln/detail/CVE-2026-14680) * [CVE-2026-14681](https://nvd.nist.gov/vuln/detail/CVE-2026-14681) * [CVE-2026-15741](https://nvd.nist.gov/vuln/detail/CVE-2026-15741) * [CVE-2026-15742](https://nvd.nist.gov/vuln/detail/CVE-2026-15742) * [CVE-2026-16239](https://nvd.nist.gov/vuln/detail/CVE-2026-16239) * [CVE-2026-16241](https://nvd.nist.gov/vuln/detail/CVE-2026-16241) * [CVE-2026-18024](https://nvd.nist.gov/vuln/detail/CVE-2026-18024) * [CVE-2026-18408](https://nvd.nist.gov/vuln/detail/CVE-2026-18408) * [CVE-2026-18798](https://nvd.nist.gov/vuln/detail/CVE-2026-18798) * [CVE-2026-19385](https://nvd.nist.gov/vuln/detail/CVE-2026-19385) * [CVE-2026-1965](https://nvd.nist.gov/vuln/detail/CVE-2026-1965) * [CVE-2026-34743](https://nvd.nist.gov/vuln/detail/CVE-2026-34743) * [CVE-2026-3783](https://nvd.nist.gov/vuln/detail/CVE-2026-3783) * [CVE-2026-3784](https://nvd.nist.gov/vuln/detail/CVE-2026-3784) * [CVE-2026-3805](https://nvd.nist.gov/vuln/detail/CVE-2026-3805) * [CVE-2026-4873](https://nvd.nist.gov/vuln/detail/CVE-2026-4873) * [CVE-2026-54874](https://nvd.nist.gov/vuln/detail/CVE-2026-54874) * [CVE-2026-5545](https://nvd.nist.gov/vuln/detail/CVE-2026-5545) * [CVE-2026-5773](https://nvd.nist.gov/vuln/detail/CVE-2026-5773) * [CVE-2026-6253](https://nvd.nist.gov/vuln/detail/CVE-2026-6253) * [CVE-2026-6276](https://nvd.nist.gov/vuln/detail/CVE-2026-6276) * [CVE-2026-63072](https://nvd.nist.gov/vuln/detail/CVE-2026-63072) * [CVE-2026-63073](https://nvd.nist.gov/vuln/detail/CVE-2026-63073) * [CVE-2026-63074](https://nvd.nist.gov/vuln/detail/CVE-2026-63074) * [CVE-2026-63075](https://nvd.nist.gov/vuln/detail/CVE-2026-63075) * [CVE-2026-63076](https://nvd.nist.gov/vuln/detail/CVE-2026-63076) * [CVE-2026-6429](https://nvd.nist.gov/vuln/detail/CVE-2026-6429) * [CVE-2026-6464](https://nvd.nist.gov/vuln/detail/CVE-2026-6464) * [CVE-2026-6469](https://nvd.nist.gov/vuln/detail/CVE-2026-6469) * [CVE-2026-6470](https://nvd.nist.gov/vuln/detail/CVE-2026-6470) * [CVE-2026-6471](https://nvd.nist.gov/vuln/detail/CVE-2026-6471) * [CVE-2026-6473](https://nvd.nist.gov/vuln/detail/CVE-2026-6473) * [CVE-2026-7168](https://nvd.nist.gov/vuln/detail/CVE-2026-7168) * [CVE-2026-75803](https://nvd.nist.gov/vuln/detail/CVE-2026-75803) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [CVE-2026-75595](https://nvd.nist.gov/vuln/detail/CVE-2026-75595) * [CVE-2026-75596](https://nvd.nist.gov/vuln/detail/CVE-2026-75596) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [CVE-2026-75595](https://nvd.nist.gov/vuln/detail/CVE-2026-75595) * [CVE-2026-75596](https://nvd.nist.gov/vuln/detail/CVE-2026-75596) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerability:  * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) * [GHSA-w67g-5rqw-f597](https://osv.dev/vulnerability/GHSA-w67g-5rqw-f597) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [CVE-2026-75595](https://nvd.nist.gov/vuln/detail/CVE-2026-75595) * [CVE-2026-75596](https://nvd.nist.gov/vuln/detail/CVE-2026-75596) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [CVE-2026-75595](https://nvd.nist.gov/vuln/detail/CVE-2026-75595) * [CVE-2026-75596](https://nvd.nist.gov/vuln/detail/CVE-2026-75596) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [CVE-2026-84303](https://nvd.nist.gov/vuln/detail/CVE-2026-84303) * [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) * [CVE-2026-84445](https://nvd.nist.gov/vuln/detail/CVE-2026-84445) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |

---
## 2026-09-14

### hybrid v1.17.0

On September 14, 2026 we released an updated version of the Apigee hybrid software, 1.17.0.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.17](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/big-picture).

**Note:** This is a minor release: The container images used in minor releases are integrated with the Apigee hybrid Helm charts. Upgrading to a minor via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Feature

**Model Context Protocol (MCP) support**

Apigee hybrid now supports [Model Context Protocol (MCP)](https://modelcontextprotocol.io), an open protocol that lets agentic AI applications use your APIs as tools through managed MCP endpoints. Apigee hybrid routes, authorizes, and secures these MCP tool calls the same way it manages your other APIs, so you don't need to run or maintain your own MCP servers.

MCP support is an optional feature that is not enabled by default. You must explicitly enable it in your Apigee hybrid configuration.

For more information, see [Model Context Protocol (MCP) overview](https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/apigee-mcp-overview), [Enable MCP for Apigee hybrid](https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/enable-mcp), and the [MCP quickstart](https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/apigee-mcp-quickstart).

### Feature

**Root CA certificate rotation**

Apigee hybrid v1.17.0 lets you rotate the root certificate authority (CA) certificate that anchors trust for TLS communication between your runtime components. You can now replace the root CA before it expires, without downtime.

For more information, see [Rotate the root CA](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/rotate-root-ca).

### Feature

**TLS 1.3 support**

Apigee hybrid v1.17.0 adds support for TLS 1.3, a newer version of the Transport Layer Security (TLS) protocol that offers faster connection handshakes and stronger security than earlier TLS versions.

For information about configuring TLS on the ingress gateway, see [Configuring TLS and mTLS on the Apigee ingress gateway](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/ingress-tls).

### Feature

**Forward proxy support for AI policies**

Apigee hybrid v1.17.0 adds forward proxy support for AI policies, such as the Model Armor and semantic caching policies. Outbound calls from these policies can now be routed through an HTTP forward proxy.

For more information, see [Configure a forward proxy](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/forward-proxy), [Get started with the Model Armor policies](https://docs.cloud.google.com/apigee/docs/api-platform/tutorials/using-model-armor-policies), and [Get started with semantic caching policies](https://docs.cloud.google.com/apigee/docs/api-platform/tutorials/using-semantic-caching-policies).

### Feature

**Semantic cache Private Service Connect (PSC) endpoint support**

Apigee hybrid v1.17.0 adds Private Service Connect (PSC) endpoint support for semantic caching. The semantic caching policies can now reach their backing services over a Private Service Connect endpoint, which keeps that traffic on your private network.

For more information, see [Configure semantic caching over Private Service Connect](https://docs.cloud.google.com/apigee/docs/api-platform/tutorials/using-semantic-caching-policies-psc).

### Feature

**Semantic cache distance measure support**

Apigee hybrid v1.17.0 adds support for non-default Vertex AI Vector Search distance measures in the SemanticCacheLookup policy. A new optional `<DistanceMeasureType>` element accepts `DOT_PRODUCT_DISTANCE` (the default, and the existing behavior), `COSINE_DISTANCE`, `SQUARED_L2_DISTANCE`, and `L1_DISTANCE`. The policy compares `<Threshold>` in the direction the declared measure implies, so declaring a non-default measure requires re-tuning the threshold in the same edit.

For more information, see [SemanticCacheLookup policy](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-lookup-policy).

### Feature

**Reduced service account permissions**

Apigee hybrid v1.17.0 reduces the Google Cloud IAM permissions that Apigee service accounts require. Service accounts that use Cloud Storage now require only the `storage.objects.get` and `storage.objects.create` permissions rather than the broader Storage Admin (`roles/storage.admin`) role. The Cassandra components also no longer run with the `privileged: true` security context.

For more information about service accounts, see [Create service accounts](https://docs.cloud.google.com/apigee/docs/hybrid/v1.17/create-service-account).

### Security

Various security and CVE fixes are included in this release.

---
## 2026-08-26

### v1.14.8

On August 26, 2026 we released an updated version of the Apigee hybrid software, v1.14.8.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.14.8](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-39822](https://nvd.nist.gov/vuln/detail/CVE-2026-39822) * [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/CVE-2026-42505) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-39822](https://nvd.nist.gov/vuln/detail/CVE-2026-39822) * [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/CVE-2026-42505) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2025-13151](https://nvd.nist.gov/vuln/detail/CVE-2025-13151) * [CVE-2025-14524](https://nvd.nist.gov/vuln/detail/CVE-2025-14524) * [CVE-2025-14819](https://nvd.nist.gov/vuln/detail/CVE-2025-14819) * [CVE-2026-14662](https://nvd.nist.gov/vuln/detail/CVE-2026-14662) * [CVE-2026-14663](https://nvd.nist.gov/vuln/detail/CVE-2026-14663) * [CVE-2026-14664](https://nvd.nist.gov/vuln/detail/CVE-2026-14664) * [CVE-2026-14666](https://nvd.nist.gov/vuln/detail/CVE-2026-14666) * [CVE-2026-14668](https://nvd.nist.gov/vuln/detail/CVE-2026-14668) * [CVE-2026-14669](https://nvd.nist.gov/vuln/detail/CVE-2026-14669) * [CVE-2026-14670](https://nvd.nist.gov/vuln/detail/CVE-2026-14670) * [CVE-2026-14671](https://nvd.nist.gov/vuln/detail/CVE-2026-14671) * [CVE-2026-14672](https://nvd.nist.gov/vuln/detail/CVE-2026-14672) * [CVE-2026-14673](https://nvd.nist.gov/vuln/detail/CVE-2026-14673) * [CVE-2026-14677](https://nvd.nist.gov/vuln/detail/CVE-2026-14677) * [CVE-2026-14678](https://nvd.nist.gov/vuln/detail/CVE-2026-14678) * [CVE-2026-14679](https://nvd.nist.gov/vuln/detail/CVE-2026-14679) * [CVE-2026-14680](https://nvd.nist.gov/vuln/detail/CVE-2026-14680) * [CVE-2026-14681](https://nvd.nist.gov/vuln/detail/CVE-2026-14681) * [CVE-2026-15741](https://nvd.nist.gov/vuln/detail/CVE-2026-15741) * [CVE-2026-15742](https://nvd.nist.gov/vuln/detail/CVE-2026-15742) * [CVE-2026-16239](https://nvd.nist.gov/vuln/detail/CVE-2026-16239) * [CVE-2026-16241](https://nvd.nist.gov/vuln/detail/CVE-2026-16241) * [CVE-2026-18024](https://nvd.nist.gov/vuln/detail/CVE-2026-18024) * [CVE-2026-18408](https://nvd.nist.gov/vuln/detail/CVE-2026-18408) * [CVE-2026-19385](https://nvd.nist.gov/vuln/detail/CVE-2026-19385) * [CVE-2026-1965](https://nvd.nist.gov/vuln/detail/CVE-2026-1965) * [CVE-2026-34743](https://nvd.nist.gov/vuln/detail/CVE-2026-34743) * [CVE-2026-3783](https://nvd.nist.gov/vuln/detail/CVE-2026-3783) * [CVE-2026-3784](https://nvd.nist.gov/vuln/detail/CVE-2026-3784) * [CVE-2026-3805](https://nvd.nist.gov/vuln/detail/CVE-2026-3805) * [CVE-2026-4873](https://nvd.nist.gov/vuln/detail/CVE-2026-4873) * [CVE-2026-5545](https://nvd.nist.gov/vuln/detail/CVE-2026-5545) * [CVE-2026-5773](https://nvd.nist.gov/vuln/detail/CVE-2026-5773) * [CVE-2026-6253](https://nvd.nist.gov/vuln/detail/CVE-2026-6253) * [CVE-2026-6276](https://nvd.nist.gov/vuln/detail/CVE-2026-6276) * [CVE-2026-6429](https://nvd.nist.gov/vuln/detail/CVE-2026-6429) * [CVE-2026-6464](https://nvd.nist.gov/vuln/detail/CVE-2026-6464) * [CVE-2026-6469](https://nvd.nist.gov/vuln/detail/CVE-2026-6469) * [CVE-2026-6470](https://nvd.nist.gov/vuln/detail/CVE-2026-6470) * [CVE-2026-6471](https://nvd.nist.gov/vuln/detail/CVE-2026-6471) * [CVE-2026-6473](https://nvd.nist.gov/vuln/detail/CVE-2026-6473) * [CVE-2026-7168](https://nvd.nist.gov/vuln/detail/CVE-2026-7168) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [GHSA-mhm7-754m-9p8w](https://osv.dev/vulnerability/GHSA-mhm7-754m-9p8w) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [GHSA-mhm7-754m-9p8w](https://osv.dev/vulnerability/GHSA-mhm7-754m-9p8w) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerability:  * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [GHSA-mhm7-754m-9p8w](https://osv.dev/vulnerability/GHSA-mhm7-754m-9p8w) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) * [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) * [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) * [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) * [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) * [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) * [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) * [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) * [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) * [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) * [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) * [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) * [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) * [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) * [GHSA-mhm7-754m-9p8w](https://osv.dev/vulnerability/GHSA-mhm7-754m-9p8w) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) * [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) * [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) * [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) * [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) * [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) * [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) * [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) * [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) * [GHSA-hrxh-6v49-42gf](https://osv.dev/vulnerability/GHSA-hrxh-6v49-42gf) |

---
## 2026-08-11

### v1.16.9

On August 11, 2026 we released an updated version of the Apigee hybrid software, v1.16.9.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.16.9](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **514973778** | **Fixed an issue where the `SanitizeUserPrompt` and `SanitizeModelResponse` policies failed to tolerate unknown fields while parsing responses from the Model Armor Service.** |
| **543171828** | **Fixed an issue where the `apigee-logger` DaemonSet failed to schedule on cluster nodes without custom node labels due to a default `logger.nodeSelector` in the Helm chart.** |

### Security

Various security and CVE fixes are included in this release.

---
## 2026-07-31

### v1.15.7

On July 31, 2026 we released an updated version of the Apigee hybrid software, v1.15.7.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.15.7](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Feature

**Runtime rollout strategy configuration**

In this release, you can configure the rollout strategy used when updating runtime (message processor) ReplicaSets by setting the [`runtime.release.strategy`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#runtime-release-strategy) property (with options `rolling`, `scale-down-first`, or `none`) or per-environment with `envs[].components.runtime.release.strategy` in your overrides configuration file. The property defaults to `rolling`.

### Security

Various security and CVE fixes are included in this release.

---
## 2026-07-24

### v1.16.8

On July 24, 2026 we released an updated version of the Apigee hybrid software, v1.16.8.

* For information on upgrading, see [Upgrading Apigee hybrid to version 1.16](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **493354568** | **Fixed an issue where component-specific nodeSelector configurations are ignored in Helm charts.** |

### Feature

**Runtime rollout strategy configuration**

In this release, you can configure the rollout strategy used when updating runtime (message processor) ReplicaSets by setting the [`runtime.release.strategy`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/config-prop-ref#runtime-release-strategy) property (with options `rolling`, `scale-down-first`, or `none`) or per-environment with `envs[].components.runtime.release.strategy` in your overrides configuration file. The property defaults to `rolling`.

### Security

Various security and CVE fixes are included in this release.

---
## 2026-07-23

### v1.14.7

On July 23, 2026 we released an updated version of the Apigee hybrid software, v1.14.7.

* For information on upgrading, see [Upgrading Apigee hybrid to version 1.14](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Feature

**Runtime rollout strategy configuration**

In this release, you can configure the rollout strategy used when updating runtime (message processor) ReplicaSets by setting the [`runtime.release.strategy`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/config-prop-ref#runtime-release-strategy) property (with options `rolling`, `scale-down-first`, or `none`) or per-environment with `envs[].components.runtime.release.strategy` in your overrides configuration file. The property defaults to `rolling`.

### Security

Various security and CVE fixes are included in this release.

---
## 2026-07-15

### v1.15.6

On July 15, 2026 we released an updated version of the Apigee hybrid software, v1.15.6.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.15.6](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Security

Various security and CVE fixes are included in this release.

---
## 2026-07-10

### v1.16.7

On July 10, 2026 we released an updated version of the Apigee hybrid software, v1.16.7.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.16.7](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Security

Various security and CVE fixes are included in this release.

---
## 2026-07-03

### v1.15.5

On July 3, 2026 we released an updated version of the Apigee hybrid software, v1.15.5.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.15.5](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Security

Various security and CVE fixes are included in this release.

---
## 2026-06-19

### v1.16.6

On June 19, 2026 we released an updated version of the Apigee hybrid software, v1.16.6.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.16.6](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Feature

**HAProxy PROXY-protocol support on Apigee ingress gateway**

In this release, you can opt into HAProxy PROXY-protocol parsing by setting the [`ingressGateways[].proxyProtocol.mode`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/config-prop-ref#ingressgateways-proxyprotocol-mode) property (with options `strict`, `permissive`, or `disable`) in your overrides configuration file. The property defaults to `disable`.

### Security

Various security and CVE fixes are included in this release.

---
## 2026-06-16

### v1.14.6

On June 16, 2026 we released an updated version of the Apigee hybrid software, v1.14.6.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.14.6](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Security

Various security and CVE fixes are included in this release.

---
## 2026-06-08

### v1.16.5

On June 8, 2026 we released an updated version of the Apigee hybrid software, v1.16.5.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.16.5](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Security

Various security and CVE fixes are included in this release.

---
## 2026-05-30

### v1.15.4

On May 30, 2026 we released an updated version of the Apigee hybrid software, v1.15.4.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.15.4](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Security

Various security and CVE fixes are included in this release.

---
## 2026-05-22

### v1.14.5

On May 22, 2026 we released an updated version of the Apigee hybrid software, v1.14.5.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.14.5](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Security

Various security and CVE fixes are included in this release.

### Announcement

On May 22, 2026 we released an updated version of the Apigee UI.

The **Management > Instances** page now displays Apigee hybrid instances. The display includes the instance name, location, and runtime version.

See [Managing instances](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/instances).

### Apigee Emulator is now released independently

Starting May 22, 2026, the Apigee Emulator is versioned and released
independently from Apigee hybrid. Emulator updates, including security patches,
are no longer tied to hybrid release cycles.

The emulator image continues to be available at
`gcr.io/apigee-release/hybrid/apigee-emulator`. The first independent release
is **v2.0.0**.

For emulator release notes going forward, see
[Apigee release notes](https://docs.cloud.google.com/apigee/docs/release/release-notes).

---
## 2026-05-21

### v1.16.4

On May 21, 2026 we released an updated version of the Apigee hybrid software, v1.16.4.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.16.4](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **515424331** | **Fixed an issue with missing container images in the `gcr.io/apigee-release/hybrid/` repository.** |

---
## 2026-05-19

### v1.16.3

On May 19, 2026 we released an updated version of the Apigee hybrid software, v1.16.3.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.16.3](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **512866352** | **Fixed an issue where the `apigee-redis` pod entered a `CrashLoopBackOff` state when deployed with Vault-based secret injection due to a GLIBC version mismatch in the bundled `/bin/sh` and `/bin/cat` binaries.** |

### Feature

**Custom environment variables for Guardrail pods (`guardrails.envVars`)**

Starting in version v1.16.3, you can inject custom environment variables into Apigee hybrid Guardrail pods using the new `guardrails.envVars` property in `overrides.yaml`. This is most commonly used to set `NO_PROXY` (or `no_proxy`) so that Guardrail pods bypass a configured forward HTTP proxy when calling internal in-cluster endpoints such as the Kubernetes API server, which previously failed in restricted-network environments with a global `httpProxy` configured. The property is supported on Guardrail pods for the following components: `apigee-datastore`, `apigee-env`, `apigee-ingress-manager`, `apigee-operator`, `apigee-org`, `apigee-redis`, `apigee-telemetry`, and `apigee-virtualhost`.

Example:

```
guardrails:
  envVars:
    NO_PROXY: 'kubernetes.default.svc,172.20.0.1'
```

---
## 2026-05-13

### v1.16.2

On May 13, 2026 we released an updated version of the Apigee hybrid software, v1.16.2.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.16.2](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Feature

**Basic Auth credential support for forward proxies**

Starting in version v1.16.2, Apigee hybrid runtime components can accept credentials for an upstream forward proxy that enforces HTTP Basic Auth. You can now configure a Basic Auth username and password for the forward proxy in your overrides.yaml. This resolves known issue tracked in b/499322601. See [Configure Apigee hybrid to use a forward proxy](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/forward-proxy).

### Feature

**Sidecar authentication for Workload Identity Federation on AKS and EKS**

Starting in version v1.16.2, you can now use a sidecar along with Workload Identity Federation on AKS and EKS to mount security tokens from your preferred identity provider (IDP) for service account authentication. This method is an alternative to using Kubernetes Projected Service Account Tokens, and is useful when you need to integrate with a custom Identity Provider. See [Use sidecar authentication for Workload Identity Federation on AKS and EKS](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/use-sidecar-for-wif).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **485738013** | **Fixed an issue where API products with `LLMTokenQuota` operations were not enforcing model-based access restrictions, allowing requests to models not listed in the product to bypass the operations check.** |
| **479288727** | **Fixed an issue where the Apigee UI and API reported a 10+ minute delay in deployment status after performing a proxy deployment.** |
| **499223890** | **Fixed an issue where the runtime could not handle HTTP proxy passwords containing special characters in Apigee hybrid 1.16.0-hotfix-1 configurations.** |
| **500861814** | **Fixed an issue that caused excessive Message Processor (MP) upscaling and failure to downscale.** |
| **510438578** | **Fixed an ingestion-blocking issue with `apigee-stackdriver-prometheus-sidecar` in Apigee hybrid 1.16.1.** |

### Security

Various security and CVE fixes are included in this release.

---
## 2026-05-04

### v1.15.3

On May 4, 2026 we released an updated version of the Apigee hybrid software, v1.15.3.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.15.3](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2026-34040](https://nvd.nist.gov/vuln/detail/CVE-2026-34040) * [CVE-2026-33997](https://nvd.nist.gov/vuln/detail/CVE-2026-33997) * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2026-0915](https://nvd.nist.gov/vuln/detail/CVE-2026-0915) * [CVE-2026-0861](https://nvd.nist.gov/vuln/detail/CVE-2026-0861) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) * [CVE-2025-15558](https://nvd.nist.gov/vuln/detail/CVE-2025-15558) * [CVE-2025-15281](https://nvd.nist.gov/vuln/detail/CVE-2025-15281) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2026-35469](https://nvd.nist.gov/vuln/detail/CVE-2026-35469) * [CVE-2026-34040](https://nvd.nist.gov/vuln/detail/CVE-2026-34040) * [CVE-2026-33997](https://nvd.nist.gov/vuln/detail/CVE-2026-33997) * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) * [CVE-2025-15558](https://nvd.nist.gov/vuln/detail/CVE-2025-15558) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/CVE-2026-32283) * [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/CVE-2026-32281) * [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/CVE-2026-32280) * [CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144) * [CVE-2026-27143](https://nvd.nist.gov/vuln/detail/CVE-2026-27143) * [CVE-2026-27140](https://nvd.nist.gov/vuln/detail/CVE-2026-27140) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-31789](https://nvd.nist.gov/vuln/detail/CVE-2026-31789) * [CVE-2026-28387](https://nvd.nist.gov/vuln/detail/CVE-2026-28387) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2026-34481](https://nvd.nist.gov/vuln/detail/CVE-2026-34481) * [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/CVE-2026-32283) * [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/CVE-2026-32281) * [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/CVE-2026-32280) * [CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144) * [CVE-2026-27143](https://nvd.nist.gov/vuln/detail/CVE-2026-27143) * [CVE-2026-27140](https://nvd.nist.gov/vuln/detail/CVE-2026-27140) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-39883](https://nvd.nist.gov/vuln/detail/CVE-2026-39883) * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/CVE-2026-32283) * [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/CVE-2026-32281) * [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/CVE-2026-32280) * [CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144) * [CVE-2026-27143](https://nvd.nist.gov/vuln/detail/CVE-2026-27143) * [CVE-2026-27140](https://nvd.nist.gov/vuln/detail/CVE-2026-27140) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerabilities:  * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2026-34481](https://nvd.nist.gov/vuln/detail/CVE-2026-34481) * [CVE-2026-34480](https://nvd.nist.gov/vuln/detail/CVE-2026-34480) * [CVE-2026-34478](https://nvd.nist.gov/vuln/detail/CVE-2026-34478) * [CVE-2026-21932](https://nvd.nist.gov/vuln/detail/CVE-2026-21932) * [CVE-2025-48913](https://nvd.nist.gov/vuln/detail/CVE-2025-48913) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2026-34481](https://nvd.nist.gov/vuln/detail/CVE-2026-34481) * [CVE-2026-34480](https://nvd.nist.gov/vuln/detail/CVE-2026-34480) * [CVE-2026-34478](https://nvd.nist.gov/vuln/detail/CVE-2026-34478) * [CVE-2026-21932](https://nvd.nist.gov/vuln/detail/CVE-2026-21932) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerabilities:  * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/CVE-2026-32283) * [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/CVE-2026-32281) * [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/CVE-2026-32280) * [CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144) * [CVE-2026-27143](https://nvd.nist.gov/vuln/detail/CVE-2026-27143) * [CVE-2026-27140](https://nvd.nist.gov/vuln/detail/CVE-2026-27140) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/CVE-2026-32283) * [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/CVE-2026-32281) * [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/CVE-2026-32280) * [CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144) * [CVE-2026-27143](https://nvd.nist.gov/vuln/detail/CVE-2026-27143) * [CVE-2026-27140](https://nvd.nist.gov/vuln/detail/CVE-2026-27140) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-39883](https://nvd.nist.gov/vuln/detail/CVE-2026-39883) * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/CVE-2026-32283) * [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/CVE-2026-32281) * [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/CVE-2026-32280) * [CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144) * [CVE-2026-27143](https://nvd.nist.gov/vuln/detail/CVE-2026-27143) * [CVE-2026-27140](https://nvd.nist.gov/vuln/detail/CVE-2026-27140) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/CVE-2026-32283) * [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/CVE-2026-32281) * [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/CVE-2026-32280) * [CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144) * [CVE-2026-27143](https://nvd.nist.gov/vuln/detail/CVE-2026-27143) * [CVE-2026-27140](https://nvd.nist.gov/vuln/detail/CVE-2026-27140) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2026-34481](https://nvd.nist.gov/vuln/detail/CVE-2026-34481) * [CVE-2026-34480](https://nvd.nist.gov/vuln/detail/CVE-2026-34480) * [CVE-2026-34478](https://nvd.nist.gov/vuln/detail/CVE-2026-34478) * [CVE-2026-21932](https://nvd.nist.gov/vuln/detail/CVE-2026-21932) * [CVE-2025-48913](https://nvd.nist.gov/vuln/detail/CVE-2025-48913) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-41316](https://nvd.nist.gov/vuln/detail/CVE-2026-41316) * [CVE-2026-35611](https://nvd.nist.gov/vuln/detail/CVE-2026-35611) * [CVE-2026-33210](https://nvd.nist.gov/vuln/detail/CVE-2026-33210) * [CVE-2026-33176](https://nvd.nist.gov/vuln/detail/CVE-2026-33176) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-34481](https://nvd.nist.gov/vuln/detail/CVE-2026-34481) * [CVE-2026-34480](https://nvd.nist.gov/vuln/detail/CVE-2026-34480) * [CVE-2026-34478](https://nvd.nist.gov/vuln/detail/CVE-2026-34478) * [CVE-2026-21932](https://nvd.nist.gov/vuln/detail/CVE-2026-21932) * [CVE-2025-48913](https://nvd.nist.gov/vuln/detail/CVE-2025-48913) |
| **N/A** | **Security fixes for `apigee-udca`.**  This addresses the following vulnerabilities:  * [CVE-2026-39883](https://nvd.nist.gov/vuln/detail/CVE-2026-39883) * [CVE-2026-34986](https://nvd.nist.gov/vuln/detail/CVE-2026-34986) * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/CVE-2026-32283) * [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/CVE-2026-32281) * [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/CVE-2026-32280) * [CVE-2026-29181](https://nvd.nist.gov/vuln/detail/CVE-2026-29181) * [CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144) * [CVE-2026-27143](https://nvd.nist.gov/vuln/detail/CVE-2026-27143) * [CVE-2026-27140](https://nvd.nist.gov/vuln/detail/CVE-2026-27140) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2026-35469](https://nvd.nist.gov/vuln/detail/CVE-2026-35469) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) |

---
## 2026-04-27

### v1.14.4

On April 27, 2026 we released an updated version of the Apigee hybrid software, v1.14.4.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.14.4](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Feature

**Sidecar authentication for Workload Identity Federation on non-GKE platforms**

Starting in version v1.14.4, you can now use a sidecar along with Workload Identity Federation on non-GKE platforms to mount security tokens from your preferred identity provider (IDP) for service account authentication. See [Use sidecar authentication for Workload Identity Federation on non-GKE platforms](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/use-sidecar-for-wif).

### Security

| Bug ID | Description |
| --- | --- |
| **471527485, 471173296, 471172082, 471171833** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2025-55163](https://nvd.nist.gov/vuln/detail/CVE-2025-55163) * [CVE-2025-58056](https://nvd.nist.gov/vuln/detail/CVE-2025-58056) * [CVE-2025-58057](https://nvd.nist.gov/vuln/detail/CVE-2025-58057) * [CVE-2025-67735](https://nvd.nist.gov/vuln/detail/CVE-2025-67735) |
| **471290390, 471199955, 471197958, 470990914** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2025-55163](https://nvd.nist.gov/vuln/detail/CVE-2025-55163) * [CVE-2025-58056](https://nvd.nist.gov/vuln/detail/CVE-2025-58056) * [CVE-2025-58057](https://nvd.nist.gov/vuln/detail/CVE-2025-58057) * [CVE-2025-67735](https://nvd.nist.gov/vuln/detail/CVE-2025-67735) |
| **470992132, 470991089, 470989623, 470989232, 470988977** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924) * [CVE-2025-55163](https://nvd.nist.gov/vuln/detail/CVE-2025-55163) * [CVE-2025-58056](https://nvd.nist.gov/vuln/detail/CVE-2025-58056) * [CVE-2025-58057](https://nvd.nist.gov/vuln/detail/CVE-2025-58057) * [CVE-2025-67735](https://nvd.nist.gov/vuln/detail/CVE-2025-67735) |
| **470953507, 470953254, 470952893** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2022-40897](https://nvd.nist.gov/vuln/detail/CVE-2022-40897) * [CVE-2023-2976](https://nvd.nist.gov/vuln/detail/CVE-2023-2976) * [CVE-2025-47273](https://nvd.nist.gov/vuln/detail/CVE-2025-47273) |
| **451224723, 451224123** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2010-4756](https://nvd.nist.gov/vuln/detail/CVE-2010-4756) * [CVE-2011-3389](https://nvd.nist.gov/vuln/detail/CVE-2011-3389) * [CVE-2013-4392](https://nvd.nist.gov/vuln/detail/CVE-2013-4392) * [CVE-2015-3276](https://nvd.nist.gov/vuln/detail/CVE-2015-3276) * [CVE-2017-14159](https://nvd.nist.gov/vuln/detail/CVE-2017-14159) * [CVE-2017-17740](https://nvd.nist.gov/vuln/detail/CVE-2017-17740) * [CVE-2018-20796](https://nvd.nist.gov/vuln/detail/CVE-2018-20796) * [CVE-2018-5709](https://nvd.nist.gov/vuln/detail/CVE-2018-5709) * [CVE-2018-6829](https://nvd.nist.gov/vuln/detail/CVE-2018-6829) * [CVE-2019-1010022](https://nvd.nist.gov/vuln/detail/CVE-2019-1010022) * [CVE-2019-1010023](https://nvd.nist.gov/vuln/detail/CVE-2019-1010023) * [CVE-2019-1010024](https://nvd.nist.gov/vuln/detail/CVE-2019-1010024) * [CVE-2019-1010025](https://nvd.nist.gov/vuln/detail/CVE-2019-1010025) * [CVE-2019-9192](https://nvd.nist.gov/vuln/detail/CVE-2019-9192) * [CVE-2020-15719](https://nvd.nist.gov/vuln/detail/CVE-2020-15719) * [CVE-2022-27943](https://nvd.nist.gov/vuln/detail/CVE-2022-27943) * [CVE-2023-2953](https://nvd.nist.gov/vuln/detail/CVE-2023-2953) * [CVE-2023-31437](https://nvd.nist.gov/vuln/detail/CVE-2023-31437) * [CVE-2023-31438](https://nvd.nist.gov/vuln/detail/CVE-2023-31438) * [CVE-2023-31439](https://nvd.nist.gov/vuln/detail/CVE-2023-31439) * [CVE-2023-45853](https://nvd.nist.gov/vuln/detail/CVE-2023-45853) * [CVE-2024-2236](https://nvd.nist.gov/vuln/detail/CVE-2024-2236) * [CVE-2024-2379](https://nvd.nist.gov/vuln/detail/CVE-2024-2379) * [CVE-2024-26458](https://nvd.nist.gov/vuln/detail/CVE-2024-26458) * [CVE-2024-26461](https://nvd.nist.gov/vuln/detail/CVE-2024-26461) * [CVE-2025-0725](https://nvd.nist.gov/vuln/detail/CVE-2025-0725) * [CVE-2025-10148](https://nvd.nist.gov/vuln/detail/CVE-2025-10148) * [CVE-2025-27587](https://nvd.nist.gov/vuln/detail/CVE-2025-27587) * [CVE-2025-62813](https://nvd.nist.gov/vuln/detail/CVE-2025-62813) * [CVE-2025-9086](https://nvd.nist.gov/vuln/detail/CVE-2025-9086) * [CVE-2025-9230](https://nvd.nist.gov/vuln/detail/CVE-2025-9230) * [CVE-2025-9232](https://nvd.nist.gov/vuln/detail/CVE-2025-9232) |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2026-4437](https://nvd.nist.gov/vuln/detail/CVE-2026-4437) * [CVE-2026-4046](https://nvd.nist.gov/vuln/detail/CVE-2026-4046) * [CVE-2026-34040](https://nvd.nist.gov/vuln/detail/CVE-2026-34040) * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-15558](https://nvd.nist.gov/vuln/detail/CVE-2025-15558) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2026-34040](https://nvd.nist.gov/vuln/detail/CVE-2026-34040) * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-15558](https://nvd.nist.gov/vuln/detail/CVE-2025-15558) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2025-68121](https://nvd.nist.gov/vuln/detail/CVE-2025-68121) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) |
| **N/A** | **Security fixes for `apigee-envoy`.**  This addresses the following vulnerabilities:  * [CVE-2026-4437](https://nvd.nist.gov/vuln/detail/CVE-2026-4437) * [CVE-2026-4046](https://nvd.nist.gov/vuln/detail/CVE-2026-4046) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerabilities:  * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerabilities:  * [CVE-2026-33871](https://nvd.nist.gov/vuln/detail/CVE-2026-33871) * [CVE-2026-33870](https://nvd.nist.gov/vuln/detail/CVE-2026-33870) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerabilities:  * [CVE-2026-34040](https://nvd.nist.gov/vuln/detail/CVE-2026-34040) * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-32287](https://nvd.nist.gov/vuln/detail/CVE-2026-32287) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerability:  * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2026-34040](https://nvd.nist.gov/vuln/detail/CVE-2026-34040) * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2025-32023](https://nvd.nist.gov/vuln/detail/CVE-2025-32023) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.**  This addresses the following vulnerabilities:  * [CVE-2026-33176](https://nvd.nist.gov/vuln/detail/CVE-2026-33176) * [CVE-2025-61594](https://nvd.nist.gov/vuln/detail/CVE-2025-61594) * [CVE-2025-24294](https://nvd.nist.gov/vuln/detail/CVE-2025-24294) * [CVE-2023-33953](https://nvd.nist.gov/vuln/detail/CVE-2023-33953) * [CVE-2022-32511](https://nvd.nist.gov/vuln/detail/CVE-2022-32511) * [CVE-2022-29181](https://nvd.nist.gov/vuln/detail/CVE-2022-29181) * [CVE-2022-24839](https://nvd.nist.gov/vuln/detail/CVE-2022-24839) * [CVE-2022-24836](https://nvd.nist.gov/vuln/detail/CVE-2022-24836) * [CVE-2022-0759](https://nvd.nist.gov/vuln/detail/CVE-2022-0759) * [CVE-2021-41817](https://nvd.nist.gov/vuln/detail/CVE-2021-41817) * [CVE-2021-31799](https://nvd.nist.gov/vuln/detail/CVE-2021-31799) * [CVE-2021-30560](https://nvd.nist.gov/vuln/detail/CVE-2021-30560) * [CVE-2021-28965](https://nvd.nist.gov/vuln/detail/CVE-2021-28965) * [CVE-2021-23214](https://nvd.nist.gov/vuln/detail/CVE-2021-23214) * [CVE-2020-25695](https://nvd.nist.gov/vuln/detail/CVE-2020-25695) * [CVE-2020-25694](https://nvd.nist.gov/vuln/detail/CVE-2020-25694) * [CVE-2020-25613](https://nvd.nist.gov/vuln/detail/CVE-2020-25613) * [CVE-2019-3881](https://nvd.nist.gov/vuln/detail/CVE-2019-3881) * [CVE-2018-25032](https://nvd.nist.gov/vuln/detail/CVE-2018-25032) * [CVE-2018-1115](https://nvd.nist.gov/vuln/detail/CVE-2018-1115) * [CVE-2018-10915](https://nvd.nist.gov/vuln/detail/CVE-2018-10915) * [CVE-2018-1058](https://nvd.nist.gov/vuln/detail/CVE-2018-1058) * [CVE-2018-1053](https://nvd.nist.gov/vuln/detail/CVE-2018-1053) * [CVE-2017-7546](https://nvd.nist.gov/vuln/detail/CVE-2017-7546) * [CVE-2017-7484](https://nvd.nist.gov/vuln/detail/CVE-2017-7484) * [CVE-2017-15098](https://nvd.nist.gov/vuln/detail/CVE-2017-15098) * [CVE-2017-14798](https://nvd.nist.gov/vuln/detail/CVE-2017-14798) * [CVE-2016-7954](https://nvd.nist.gov/vuln/detail/CVE-2016-7954) * [CVE-2016-7048](https://nvd.nist.gov/vuln/detail/CVE-2016-7048) * [CVE-2016-5424](https://nvd.nist.gov/vuln/detail/CVE-2016-5424) * [CVE-2016-5423](https://nvd.nist.gov/vuln/detail/CVE-2016-5423) * [CVE-2016-0766](https://nvd.nist.gov/vuln/detail/CVE-2016-0766) * [CVE-2015-3167](https://nvd.nist.gov/vuln/detail/CVE-2015-3167) * [CVE-2015-3166](https://nvd.nist.gov/vuln/detail/CVE-2015-3166) * [CVE-2015-0244](https://nvd.nist.gov/vuln/detail/CVE-2015-0244) * [CVE-2015-0243](https://nvd.nist.gov/vuln/detail/CVE-2015-0243) * [CVE-2015-0241](https://nvd.nist.gov/vuln/detail/CVE-2015-0241) |
| **N/A** | **Security fixes for `apigee-udca`.**  This addresses the following vulnerabilities:  * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerability:  * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) |

---
## 2026-04-20

### v1.16.1

On April 20, 2026 we released an updated version of the Apigee hybrid software, v1.16.1.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.16.1](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **469900037** | **Apigee hybrid now supports `LLMTokenQuota` and `PromptTokenLimit` policies.** |
| **502577947** | **Enhanced the `ParsePayload` policy to support a broader set of Model Context Protocol (MCP) methods and implemented governance bypass for essential system-level methods.** |
| **503029410** | **Removed PII from `ParsePayload` policy outputs to improve security and privacy.** |

### Security

| Bug ID | Description |
| --- | --- |
| **485998102, 482978613** | **Security fixes for `apigee-runtime`, `apigee-mart-server`, and `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2026-21945](https://nvd.nist.gov/vuln/detail/CVE-2026-21945) * [CVE-2026-21932](https://nvd.nist.gov/vuln/detail/CVE-2026-21932) * [CVE-2025-55163](https://nvd.nist.gov/vuln/detail/CVE-2025-55163) * [CVE-2023-2976](https://nvd.nist.gov/vuln/detail/CVE-2023-2976) * [CVE-2022-48174](https://nvd.nist.gov/vuln/detail/CVE-2022-48174) * [CVE-2022-1471](https://nvd.nist.gov/vuln/detail/CVE-2022-1471) |
| **471527485, 471173296, 471172082, 471171833** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2025-67735](https://nvd.nist.gov/vuln/detail/CVE-2025-67735) * [CVE-2025-58057](https://nvd.nist.gov/vuln/detail/CVE-2025-58057) * [CVE-2025-58056](https://nvd.nist.gov/vuln/detail/CVE-2025-58056) * [CVE-2025-55163](https://nvd.nist.gov/vuln/detail/CVE-2025-55163) |
| **454672970** | **Security fix for `apigee-runtime`.**  This adds strict input validation to the `IntegrationRegion` parameter in the `SetIntegrationRequest` policy to prevent potential server-side request forgery (SSRF). |
| **493067053, 493061344, 492959383, 492957334, 492359443, 492358696, 492067139, 490280970, 489908390, 489907729, 489489437, 488070159, 485580973** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2025-66566](https://nvd.nist.gov/vuln/detail/CVE-2025-66566) * [CVE-2025-4802](https://nvd.nist.gov/vuln/detail/CVE-2025-4802) * [CVE-2025-12183](https://nvd.nist.gov/vuln/detail/CVE-2025-12183) * [CVE-2023-6246](https://nvd.nist.gov/vuln/detail/CVE-2023-6246) * [CVE-2023-5156](https://nvd.nist.gov/vuln/detail/CVE-2023-5156) * [CVE-2023-4911](https://nvd.nist.gov/vuln/detail/CVE-2023-4911) * [CVE-2023-0687](https://nvd.nist.gov/vuln/detail/CVE-2023-0687) * [CVE-2022-3715](https://nvd.nist.gov/vuln/detail/CVE-2022-3715) |
| **494902472, 493902764, 493747531, 493747186, 493066364, 492956556, 492812098, 492810982, 492737291, 492733739, 492067214, 491191150, 490628133, 490627481, 490279890, 490278396, 489905507, 489904404, 477290192** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerabilities:  * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61728](https://nvd.nist.gov/vuln/detail/CVE-2025-61728) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-61724](https://nvd.nist.gov/vuln/detail/CVE-2025-61724) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58186](https://nvd.nist.gov/vuln/detail/CVE-2025-58186) * [CVE-2025-58185](https://nvd.nist.gov/vuln/detail/CVE-2025-58185) |
| **494874583, 493352686, 493350530, 493065065, 492958506, 492958221, 492810419, 492734198, 492360831, 491606491, 491602959, 490628958, 490628720, 490625335, 489487288, 477290192** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61724](https://nvd.nist.gov/vuln/detail/CVE-2025-61724) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-47912](https://nvd.nist.gov/vuln/detail/CVE-2025-47912) |
| **493904046, 493748763, 493353749, 492959837, 492959353, 492958532, 492734063, 492358967, 491163162, 489907974, 489494841, 477290192** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2026-27139](https://nvd.nist.gov/vuln/detail/CVE-2026-27139) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61728](https://nvd.nist.gov/vuln/detail/CVE-2025-61728) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-58181](https://nvd.nist.gov/vuln/detail/CVE-2025-58181) |
| **493940049, 493935866, 492812693, 492811208, 490847438, 490285784, 443494822, 430609333, 428036268, 428035602** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2026-22795](https://nvd.nist.gov/vuln/detail/CVE-2026-22795) * [CVE-2025-69419](https://nvd.nist.gov/vuln/detail/CVE-2025-69419) * [CVE-2025-69418](https://nvd.nist.gov/vuln/detail/CVE-2025-69418) * [CVE-2018-5709](https://nvd.nist.gov/vuln/detail/CVE-2018-5709) |
| **494873893, 492957899, 492811896, 492735230, 492734621, 492362013, 492358145, 492044636, 491192904, 491163716, 490628292, 490283689, 489908590, 489487798, 485998102, 482978613** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerabilities:  * [CVE-2025-68156](https://nvd.nist.gov/vuln/detail/CVE-2025-68156) * [CVE-2025-47913](https://nvd.nist.gov/vuln/detail/CVE-2025-47913) |
| **495206280, 492736206, 492358267, 491606961, 491603879, 490845184, 490842872, 490626346, 490625529, 490278258, 489155677** | **Security fixes for `apigee-udca`.**  This addresses the following vulnerability:  * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) |
| **492959491, 492959470, 492959266, 492812323, 492736535, 492736355, 492736200, 492734720, 492549333, 492528258, 492528186, 492361814, 492360845, 492359742, 492359020, 492039084, 490625473, 489488025, 489120498** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerability:  * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) |
| **492959323, 492958717, 492813153, 492736850, 492736096, 492735265, 492360419, 492359937, 492359237, 492041473, 491604321, 491602140, 490847572, 490627493, 490282905, 489151338, 489127231** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerability:  * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) |
| **492736867, 492735320, 492550947, 492549407, 492360316, 492359543, 492358244, 491608063, 491603446, 491169265, 490282128, 490278007, 490276323, 489127588, 489124394** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerability:  * [CVE-2025-15558](https://nvd.nist.gov/vuln/detail/CVE-2025-15558) |
| **492956844, 492956300, 492812417, 492811007, 492810814, 492528300, 492361776, 492360457, 492360310, 492360053, 492358006, 492037890, 491606683, 489492294, 489152529** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) |

---
## 2026-03-12

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **490308770** | **Fixed malformed `http_proxy` and `https_proxy` strings in Helm templates that occurred when using authenticated outbound proxy configurations.** |
| **488417252** | **Fixed an issue where the Apigee Operator guardrails pod failed to run on EKS with Workload Identity Federation (WIF) by ensuring it runs as the federated principal rather than the default service account.** |
| **485526221** | **Removed the deprecated `apigee-stackdriver-logging-agent` image from the `apigee-pull-push.sh` tool, resolving image pull failures during automated deployments.** |
| **484405364** | **Helm chart images with the `1.16.0-hotfix.1` tag are available for download.** |
| **482209901** | **Added the `watch` permission to the `apigee-manager` role to allow the controller to monitor Deployment resources and resolve watch failures in the namespace.** |
| **482077193** | **Fixed an issue where proxy chaining failed with HTTP 404 `route_not_found` errors in multi-organization, single-namespace configurations.** |
| **481793880** | **Fixed a bug in the `apigeeorg` admission webhook controller that prevented upgrading organizations when monetization was enabled.** |
| **479872706** | **Resolved an issue that prevented loading API products, apps, and developers after migrating data to Apigee hybrid 1.16.0 in configurations using Workload Identity Federation (WIF) with an HTTP Forward Proxy.** |
| **479040521** | **Resolved a regression where the `apigee-operator-guardrails-sa` ServiceAccount was not correctly created on AKS and EKS platforms with Federated Workload Identity enabled.** |

### hybrid 1.16.0-hotfix.1

On March 12, 2026 we released an update to Apigee hybrid 1.16.0-hotfix.1.

**Important:** If your installation is already on Apigee hybrid v1.16.0, use the following procedure to apply this hotfix. For new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture) and then apply the hotfix to the new installation with the following instructions.

#### Apply this hotfix with the following steps:

**Note:** This release reflects a change to both the component images and the Helm chart templates.

Apply this hotfix with the following steps:

1. In your hybrid Helm charts directory, download the Apigee hybrid 1.16.0-hotfix.1 Helm charts into your hybrid Helm charts directory with the following commands:

   ```
   export CHART_REPO=oci://us-docker.pkg.dev/apigee-release/apigee-hybrid-helm-charts
   export CHART_VERSION=1.16.0-hotfix.1
   helm pull $CHART_REPO/apigee-operator --version $CHART_VERSION --untar
   helm pull $CHART_REPO/apigee-datastore --version $CHART_VERSION --untar
   helm pull $CHART_REPO/apigee-env --version $CHART_VERSION --untar
   helm pull $CHART_REPO/apigee-ingress-manager --version $CHART_VERSION --untar
   helm pull $CHART_REPO/apigee-org --version $CHART_VERSION --untar
   helm pull $CHART_REPO/apigee-redis --version $CHART_VERSION --untar
   helm pull $CHART_REPO/apigee-telemetry --version $CHART_VERSION --untar
   helm pull $CHART_REPO/apigee-virtualhost --version $CHART_VERSION --untar
   ```
2. Install the hotfix release for Apigee operators, beginning with a dry run:

   ```
   helm upgrade operator apigee-operator/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     -f overrides.yaml \
     --dry-run=server
   ```
3. After the dry run is successful, install the hotfix release for Apigee operators:

   ```
   helm upgrade operator apigee-operator/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     -f overrides.yaml
   ```
4. Install the hotfix release for your organization, beginning with a dry run:

   ```
   helm upgrade $ORG_NAME apigee-org/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     -f overrides.yaml \
     --dry-run=server
   ```
5. After the dry run is successful, install the hotfix release for your organization:

   ```
   helm upgrade $ORG_NAME apigee-org/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     -f overrides.yaml
   ```
6. Verify the organization chart by checking the state:

   ```
   kubectl -n APIGEE_NAMESPACE get apigeeorg
   ```
7. Install the hotfix release for your environments. Repeat the following steps for each environment, beginning with a dry run:

   ```
   helm upgrade ENV_RELEASE_NAME apigee-env/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     --set env=$ENV_NAME \
     -f overrides.yaml \
     --dry-run=server
   ```
8. After the dry run is successful, install the hotfix release for your environment:

   ```
   helm upgrade ENV_RELEASE_NAME apigee-env/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     --set env=$ENV_NAME \
     -f overrides.yaml
   ```
9. Verify the environment chart by checking the state:

   ```
   kubectl -n APIGEE_NAMESPACE get apigeeenv
   ```

---
## 2026-03-11

### hybrid v1.15.2

On March 11, 2026 we released an updated version of the Apigee hybrid software, v1.15.2.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.15.2](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **469694040** | **Fixed an issue where custom Java security policies were intermittently not applied during runtime pod restarts or environment contract updates, which could lead to "Permission denied" errors in Java callouts.** |

### Security

| Bug ID | Description |
| --- | --- |
| **471502899, 471173561** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924) * [CVE-2025-67735](https://nvd.nist.gov/vuln/detail/CVE-2025-67735) |
| **471502752, 471191392** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924) * [CVE-2025-67735](https://nvd.nist.gov/vuln/detail/CVE-2025-67735) |
| **471502495, 471501875, 471126425** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924) * [CVE-2025-67735](https://nvd.nist.gov/vuln/detail/CVE-2025-67735) |
| **471016560, 471015664, 471015120** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2022-40897](https://nvd.nist.gov/vuln/detail/CVE-2022-40897) * [CVE-2025-47273](https://nvd.nist.gov/vuln/detail/CVE-2025-47273) * [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924) |
| **451224723, 451224123** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2010-4756](https://nvd.nist.gov/vuln/detail/CVE-2010-4756) * [CVE-2011-3389](https://nvd.nist.gov/vuln/detail/CVE-2011-3389) * [CVE-2013-4392](https://nvd.nist.gov/vuln/detail/CVE-2013-4392) * [CVE-2015-3276](https://nvd.nist.gov/vuln/detail/CVE-2015-3276) * [CVE-2017-14159](https://nvd.nist.gov/vuln/detail/CVE-2017-14159) * [CVE-2017-17740](https://nvd.nist.gov/vuln/detail/CVE-2017-17740) * [CVE-2018-20796](https://nvd.nist.gov/vuln/detail/CVE-2018-20796) * [CVE-2018-5709](https://nvd.nist.gov/vuln/detail/CVE-2018-5709) * [CVE-2018-6829](https://nvd.nist.gov/vuln/detail/CVE-2018-6829) * [CVE-2019-1010022](https://nvd.nist.gov/vuln/detail/CVE-2019-1010022) * [CVE-2019-1010023](https://nvd.nist.gov/vuln/detail/CVE-2019-1010023) * [CVE-2019-1010024](https://nvd.nist.gov/vuln/detail/CVE-2019-1010024) * [CVE-2019-1010025](https://nvd.nist.gov/vuln/detail/CVE-2019-1010025) * [CVE-2019-9192](https://nvd.nist.gov/vuln/detail/CVE-2019-9192) * [CVE-2020-15719](https://nvd.nist.gov/vuln/detail/CVE-2020-15719) * [CVE-2022-27943](https://nvd.nist.gov/vuln/detail/CVE-2022-27943) * [CVE-2023-2953](https://nvd.nist.gov/vuln/detail/CVE-2023-2953) * [CVE-2023-31437](https://nvd.nist.gov/vuln/detail/CVE-2023-31437) * [CVE-2023-31438](https://nvd.nist.gov/vuln/detail/CVE-2023-31438) * [CVE-2023-31439](https://nvd.nist.gov/vuln/detail/CVE-2023-31439) * [CVE-2023-45853](https://nvd.nist.gov/vuln/detail/CVE-2023-45853) * [CVE-2024-2236](https://nvd.nist.gov/vuln/detail/CVE-2024-2236) * [CVE-2024-2379](https://nvd.nist.gov/vuln/detail/CVE-2024-2379) * [CVE-2024-26458](https://nvd.nist.gov/vuln/detail/CVE-2024-26458) * [CVE-2024-26461](https://nvd.nist.gov/vuln/detail/CVE-2024-26461) * [CVE-2025-0725](https://nvd.nist.gov/vuln/detail/CVE-2025-0725) * [CVE-2025-10148](https://nvd.nist.gov/vuln/detail/CVE-2025-10148) * [CVE-2025-27587](https://nvd.nist.gov/vuln/detail/CVE-2025-27587) * [CVE-2025-62813](https://nvd.nist.gov/vuln/detail/CVE-2025-62813) * [CVE-2025-9086](https://nvd.nist.gov/vuln/detail/CVE-2025-9086) * [CVE-2025-9230](https://nvd.nist.gov/vuln/detail/CVE-2025-9230) * [CVE-2025-9232](https://nvd.nist.gov/vuln/detail/CVE-2025-9232) |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerability:  * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerability:  * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2025-68121](https://nvd.nist.gov/vuln/detail/CVE-2025-68121) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-68121](https://nvd.nist.gov/vuln/detail/CVE-2025-68121) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerabilities:  * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerabilities:  * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-68156](https://nvd.nist.gov/vuln/detail/CVE-2025-68156) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) * [CVE-2025-29786](https://nvd.nist.gov/vuln/detail/CVE-2025-29786) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector:`.**  This addresses the following vulnerability:  * [CVE-2025-29786](https://nvd.nist.gov/vuln/detail/CVE-2025-29786) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerability:  * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-47913](https://nvd.nist.gov/vuln/detail/CVE-2025-47913) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2025-68121](https://nvd.nist.gov/vuln/detail/CVE-2025-68121) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907) * [CVE-2025-4674](https://nvd.nist.gov/vuln/detail/CVE-2025-4674) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.**  This addresses the following vulnerabilities:  * [CVE-2025-61594](https://nvd.nist.gov/vuln/detail/CVE-2025-61594) * [CVE-2025-24294](https://nvd.nist.gov/vuln/detail/CVE-2025-24294) |
| **N/A** | **Security fixes for `apigee-udca`.**  This addresses the following vulnerabilities:  * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2025-68121](https://nvd.nist.gov/vuln/detail/CVE-2025-68121) * [CVE-2025-68119](https://nvd.nist.gov/vuln/detail/CVE-2025-68119) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907) |

---
## 2026-02-06

### hybrid 1.16.0-hotfix.1

On February 6, 2026 we released Apigee hybrid 1.16.0-hotfix.1.

**Important:** If your installation is already on Apigee hybrid v1.16.0, use the following procedure to apply this hotfix. For new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture) and then apply the hotfix to the new installation with the following instructions.

#### Apply this hotfix with the following steps:

**Note:** This hotfix installs the `apigee-mart-server` container images. All other container images are unchanged from Hybrid v1.16.0.

1. In your overrides file, update the `image.url` and `image.tag` properties of `ao` and `mart` to version `1.16.0-hotfix.1`:

   ```
   ao:
     image:
       url: "gcr.io/apigee-release/hybrid/apigee-operators"
       tag: "1.16.0-hotfix.1"

   mart:
     image:
       url: "gcr.io/apigee-release/hybrid/apigee-mart-server"
       tag: "1.16.0-hotfix.1"
   ```
2. Install the hotfix release for Apigee operators, beginning with a dry run:

   ```
   helm upgrade operator apigee-operator/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     -f overrides.yaml \
     --dry-run=server
   ```
3. If the dry run is successful, install the hotfix release for Apigee operators:

   ```
   helm upgrade operator apigee-operator/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     -f overrides.yaml
   ```
4. Install the hotfix release for your organization, beginning with a dry run:

   ```
   helm upgrade $ORG_NAME apigee-org/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     -f overrides.yaml \
     --dry-run=server
   ```
5. If the dry run is successful, install the hotfix release for your organization:

   ```
   helm upgrade $ORG_NAME apigee-org/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     -f overrides.yaml
   ```
6. Verify the organization chart by checking the state:

   ```
   kubectl -n APIGEE_NAMESPACE get apigeeorg
   ```
7. Install the hotfix release for your environment, beginning with a dry run:

   ```
   helm upgrade ENV_RELEASE_NAME apigee-env/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     --set env=$ENV_NAME \
     -f overrides.yaml \
     --dry-run=server
   ```
8. If the dry run is successful, install the hotfix release for your environment:

   ```
   helm upgrade ENV_RELEASE_NAME apigee-env/ \
     --install \
     --namespace APIGEE_NAMESPACE \
     --atomic \
     --set env=$ENV_NAME \
     -f overrides.yaml
   ```
9. Verify the environment chart by checking the state:

   ```
   kubectl -n APIGEE_NAMESPACE get apigeeenv
   ```

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **479872706** | **An issue that prevented loading API products, apps, and developers after migrating data to Apigee hybrid 1.16.0 in certain configurations has been resolved.** |
| **481793880** | **An issue that prevented upgrading an existing organization when monetization was enabled has been fixed.** |

---
## 2025-12-19

### Change

**UDCA component removed**

In Apigee hybrid v1.16, the Unified Data Collection Agent (UDCA) component has been removed. The responsibilities of sending analytics, trace, and deployment status data to the Apigee control plane are now handled using a [Google Cloud Pub/Sub](https://docs.cloud.google.com/pubsub/docs) based data pipeline. Using the Pub/Sub based data pipeline has been the default data collection mechanism since [Apigee hybrid v1.14.0](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1140).

### Feature

**`apigee-guardrails` service account**

In v1.16.0, Apigee Hybrid introduces an `apigee-guardrails` Google IAM service account. This is used by the `apigee-operator` chart during initial installation to check that all needed APIs are enabled in your project.

**Note:** The `apigee-guardrails` service account is required for both upgraded and new installations. See [Upgrading to Apigee hybrid to version 1.16: Set up the `apigee-guardrails` service account](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade#set-up-the-apigee-guardrails-service-account) for upgrade instructions.

See:

* [Diagnosing issues with guardrails](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/guardrails)
* [About service accounts: `apigee-guardrails`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/sa-about#apigee-guardrails)
* [`create-service-account`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/create-service-account)
* [Upgrading to Apigee hybrid to version 1.16](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade#changes-from-previous-version)
* [Installation Part 2: Step 4: Create service accounts](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/install-service-accounts)
* [Installation Part 2: Step 5: Set up service account authentication](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/install-sa-authentication)

### Change

**Support for cert-manager release 1.18 and 1.19**

Apigee hybrid v1.16 supports cert-manager release 1.18 and 1.19.

**Note:** cert-manager release 1.18 introduces a change to the default certificate `Spec.PrivateKey.RotationPolicy` value that can impact traffic on upgraded Apigee hybrid installations. This does not affect new installations of Apigee Hybrid. See [Known issue 465834046](https://docs.cloud.google.com/apigee/docs/release/known-issues#465834046).

### Fixed

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **448647917** | **Fixed a issue where non-SSL connections through a forward proxy could be improperly shared.** (also fixed in [Apigee 1-16-0-apigee-4](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_31_2025)) |
| **442501403** | **Fixed an issue that caused incorrect target latency metrics in Apigee Analytics when a TargetEndpoint is configured with a <LoadBalancer>.** (also fixed in [Apigee 1-16-0-apigee-3](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025)) |
| **438192028** | **Updated the geolocation database to mitigate stale IP-to-location mappings.** (also fixed in [Apigee 1-16-0-apigee-3](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025)) |
| **437999897** | **Reduced the log level for failed geo IP lookups to address excessive log messages for private IP addresses.** (also fixed in [Apigee 1-16-0-apigee-3](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025)) |
| **436323210** | **Fixed ingress cert keys to allow both `tls.key`/`key` and `tls.crt`/`cert`.** |
| **N/A** | **Updates to security, infrastructure, and libraries.** (also fixed in [Apigee 1-16-0-apigee-4](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_31_2025)) |

### hybrid v1.16.0

On December 19, 2025 we released an updated version of the Apigee hybrid software, 1.16.0.

* For information on upgrading, see [Upgrading Apigee hybrid to version v1.16](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/big-picture).

**Note:** This is a minor release: The container images used in minor releases are integrated with the Apigee hybrid Helm charts. Upgrading to a minor via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Security

#### Fixed in this release

| Bug ID | Description |
| --- | --- |
| **452621774, 452381632, 441266643, 448498138** | **Security fix for Apigee infrastructure.** (also fixed in [Apigee 1-16-0-apigee-4](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_31_2025))  This addresses the following vulnerabilities:  * [CVE-2025-53864](https://nvd.nist.gov/vuln/detail/CVE-2025-53864) Updated Nimbus JWT library from 9.37.2 to 9.37.4, which introduced changes in behavior including changes to error string verbiage. * [CVE-2025-8916](https://nvd.nist.gov/vuln/detail/CVE-2025-8916) * [CVE-2025-5115](https://nvd.nist.gov/vuln/detail/CVE-2025-5115) * [CVE-2024-40094](https://nvd.nist.gov/vuln/detail/CVE-2024-40094) |
| **440419558, 433759657** | **Security fix for Apigee infrastructure.** (also fixed in [Apigee 1-16-0-apigee-3](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025)) This addresses the following vulnerabilities:   * [CVE-2025-22868](https://nvd.nist.gov/vuln/detail/CVE-2025-22868) * [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924) **Note**: This fix updates a Java library that is included in Apigee. Reliance on Java libraries that are included with Apigee is not supported. Those libraries are for Apigee product functionality only, and there's no guarantee that a library will be available from release to release. For more information, see [Restrictions](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/java-callout-policy#Restrictions). |
| **443902061** | **Security fix for Apigee infrastructure** (also fixed in [Apigee 1-16-0-apigee-3](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025)) This addresses the following vulnerability:   * [CVE-2025-13292](https://nvd.nist.gov/vuln/detail/CVE-2025-13292) Fixed an issue with improper access control that resulted in cross-tenant analytics modification and access to log data. |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerabilities:  * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerabilities:  * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerabilities:  * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerability:  * [CVE-2025-9230](https://nvd.nist.gov/vuln/detail/CVE-2025-9230) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-47913](https://nvd.nist.gov/vuln/detail/CVE-2025-47913) * [CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerabilities:  * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerabilities:  * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2025-53066](https://nvd.nist.gov/vuln/detail/CVE-2025-53066) * [CVE-2025-50106](https://nvd.nist.gov/vuln/detail/CVE-2025-50106) * [CVE-2025-50059](https://nvd.nist.gov/vuln/detail/CVE-2025-50059) * [CVE-2025-48913](https://nvd.nist.gov/vuln/detail/CVE-2025-48913) * [CVE-2025-30749](https://nvd.nist.gov/vuln/detail/CVE-2025-30749) * [CVE-2024-13009](https://nvd.nist.gov/vuln/detail/CVE-2024-13009) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.**  This addresses the following vulnerabilities:  * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-29786](https://nvd.nist.gov/vuln/detail/CVE-2025-29786) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerabilities:  * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2022-48174](https://nvd.nist.gov/vuln/detail/CVE-2022-48174) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerabilities:  * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-47907](https://nvd.nist.gov/vuln/detail/CVE-2025-47907) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2025-50106](https://nvd.nist.gov/vuln/detail/CVE-2025-50106) * [CVE-2025-50059](https://nvd.nist.gov/vuln/detail/CVE-2025-50059) * [CVE-2025-48913](https://nvd.nist.gov/vuln/detail/CVE-2025-48913) * [CVE-2025-30749](https://nvd.nist.gov/vuln/detail/CVE-2025-30749) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.**  This addresses the following vulnerability:  * [CVE-2025-24294](https://nvd.nist.gov/vuln/detail/CVE-2025-24294) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2025-50106](https://nvd.nist.gov/vuln/detail/CVE-2025-50106) * [CVE-2025-50059](https://nvd.nist.gov/vuln/detail/CVE-2025-50059) * [CVE-2025-48913](https://nvd.nist.gov/vuln/detail/CVE-2025-48913) * [CVE-2025-30749](https://nvd.nist.gov/vuln/detail/CVE-2025-30749) |
| **N/A** | **Security fixes for `apigee-udca`.**  This addresses the following vulnerabilities:  * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-47913](https://nvd.nist.gov/vuln/detail/CVE-2025-47913) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerabilities:  * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-58188](https://nvd.nist.gov/vuln/detail/CVE-2025-58188) * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) |

### Feature

**Seccomp Profiles**

Apigee Hybrid now offers the capability to apply Seccomp Profiles to your runtime components, significantly enhancing the security posture of your deployment.

This feature allows Apigee administrators and security teams to restrict the system calls (syscalls) a containerized process can make to the host's kernel. By limiting a container to only the necessary syscalls, you can:

* Enhance Security: Mitigate the risk of container breakouts and privilege escalation.
* Enforce Least Privilege: Ensure components only have access to the exact system calls required for their operation.
* Meet Compliance: Provide a critical control for meeting stringent security compliance requirements.

Seccomp profiles are not enabled by default. To enable the feature, see [Configure Seccomp profiles for pod security](https://docs.cloud.google.com/apigee/docs/hybrid/v1.16/configure-seccomp-profiles).

### Security

#### Fixed since last minor release

| Bug ID | Description |
| --- | --- |
| **448498138** | **Security fixes for `apigee-runtime`.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151))  This addresses the following vulnerability:  * [CVE-2024-40094](https://nvd.nist.gov/vuln/detail/CVE-2024-40094) |
| **447367372** | **Security fixes for `apigee-runtime`.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151))  This addresses the following vulnerability:  * [CVE-2025-58057](https://nvd.nist.gov/vuln/detail/CVE-2025-58057) |
| **433952146** | **Security fix.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143))  This addresses the following vulnerability:  * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) |
| **433951774** | **Security fix.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143))  This addresses the following vulnerability:  * [CVE-2024-7254](https://nvd.nist.gov/vuln/detail/CVE-2024-7254) |
| **433950558** | **Security fix.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143))  This addresses the following vulnerability:  * [CVE-2024-47554](https://nvd.nist.gov/vuln/detail/CVE-2024-47554) |
| **433950370** | **Security fix.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143))  This addresses the following vulnerability:  * [CVE-2025-25193](https://nvd.nist.gov/vuln/detail/CVE-2025-25193) |
| **418557195** | **Security fixes for `apigee-fluent-bit`.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151))  This addresses the following vulnerabilities:  * [CVE-2025-24528](https://nvd.nist.gov/vuln/detail/CVE-2025-24528) * [CVE-2025-4207](https://nvd.nist.gov/vuln/detail/CVE-2025-4207) * [CVE-2025-1390](https://nvd.nist.gov/vuln/detail/CVE-2025-1390) * [CVE-2024-26462](https://nvd.nist.gov/vuln/detail/CVE-2024-26462) * [CVE-2024-13176](https://nvd.nist.gov/vuln/detail/CVE-2024-13176) |
| **396944778** | **Security fixes for `apigee-synchronizer`.** (Fixed in [v1.13.4](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1134))  This addresses the following vulnerabilities:  * [CVE-2025-25193](https://nvd.nist.gov/vuln/detail/CVE-2025-25193) * [CVE-2025-24970](https://nvd.nist.gov/vuln/detail/CVE-2025-24970) * [CVE-2025-23184](https://nvd.nist.gov/vuln/detail/CVE-2025-23184) * [CVE-2024-47554](https://nvd.nist.gov/vuln/detail/CVE-2024-47554) |
| **392934392** | **Security fixes for `apigee-logger`.** |
| **N/A** | **Incorporated an updated base image for `stackdriver-logging-agent`, improving the overall security of the service.** (Fixed in [1.14.2-hotfix.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_1142-hotfix1))  This addresses the following vulnerabilities (among others and not limited to):  * [CVE-2022-32221](https://nvd.nist.gov/vuln/detail/CVE-2022-32221) * [GHSA-jvgm-pfqv-887x](https://osv.dev/vulnerability/GHSA-jvgm-pfqv-887x) |
| **N/A** | **Security fixes for `apigee-asm-ingress`.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143))  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143))  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-envoy`.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143))  This addresses the following vulnerability:  * [CVE-2025-0395](https://nvd.nist.gov/vuln/detail/CVE-2025-0395) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143) & [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151))  This addresses the following vulnerabilities:  * [CVE-2025-32990](https://nvd.nist.gov/vuln/detail/CVE-2025-32990) * [CVE-2025-32988](https://nvd.nist.gov/vuln/detail/CVE-2025-32988) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143))  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143))  This addresses the following vulnerabilities:  * [CVE-2025-23015](https://nvd.nist.gov/vuln/detail/CVE-2025-23015) * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) * [CVE-2025-24970](https://nvd.nist.gov/vuln/detail/CVE-2025-24970) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151))  This addresses the following vulnerability:  * [CVE-2025-23015](https://nvd.nist.gov/vuln/detail/CVE-2025-23015) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143))  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-mart-server`.** (Fixed in [v1.13.4](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1134))  This addresses the following vulnerability:  * [CVE-2024-20952](https://nvd.nist.gov/vuln/detail/CVE-2024-20952) |
| **N/A** | **Security fixes for `apigee-mart-server`.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143))  This addresses the following vulnerabilities:  * [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924) * [CVE-2025-48795](https://nvd.nist.gov/vuln/detail/CVE-2025-48795) * [CVE-2025-48734](https://nvd.nist.gov/vuln/detail/CVE-2025-48734) * [CVE-2025-24970](https://nvd.nist.gov/vuln/detail/CVE-2025-24970) * [CVE-2024-47554](https://nvd.nist.gov/vuln/detail/CVE-2024-47554) * [CVE-2024-47535](https://nvd.nist.gov/vuln/detail/CVE-2024-47535) * [CVE-2024-13009](https://nvd.nist.gov/vuln/detail/CVE-2024-13009) * [CVE-2024-8184](https://nvd.nist.gov/vuln/detail/CVE-2024-8184) * [CVE-2024-7254](https://nvd.nist.gov/vuln/detail/CVE-2024-7254) * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) |

### Fixed

#### Fixed since last minor release

| Bug ID | Description |
| --- | --- |
| **451841788** | **Apigee hybrid required the `mintTaskScheduler.serviceAccountPath` property even when Monetization was not enabled.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151) & [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143)) |
| **451375397** | **The `apigee-pull-push.sh` script could return a No such image error message.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151) & [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143)) |
| **445912919** | **Unused files and folders have been removed from the Apigee hybrid Helm charts to prevent potential security exposure and streamline the product installation and upgrade process.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151)) |
| **442501403** | **Fixed an issue that caused incorrect target latency metrics in Apigee Analytics when a `TargetEndpoint` is configured with a `<LoadBalancer>`.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151)) |
| **437999897** | **Reduced the log level for failed geo IP lookups to address excessive log messages for private IP addresses.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151)) |
| **431930277**, **395272878** | **When the configuration property [`envs.managementCallsSkipProxy`](https://docs.cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#envs-managementcallsskipproxy) is set to `true` via helm for environment-level forward proxy, trace and analytics (which use `googleapis.com`) will skip forward proxy.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151)) |
| **423597917** | **Post of an [`AppGroupAppKey`](https://docs.cloud.google.com/apigee/docs/reference/apis/apigee/rest/v1/organizations.appgroups.apps.keys/updateAppGroupAppKey) scopes should result in insert operation instead of update.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151) & [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143)) |
| **420675540** | **Fixed Cassandra based replication for runtime contracts in synchronizer.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151), [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143) & [v1.13.4](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1134)) |
| **419578402** | **Mint-Mart forward proxy compatible.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151) & [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143)) |
| **416634326** | **Presence of istio.io Custom Resource Definitions (CRDs) in an Apigee hybrid cluster could cause failure in apigee-ingressgateway-manager pods.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151), [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143) & [v1.13.4](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1134)) |
| **414499328** | **`ApigeeTelemetry` could become stuck in `creating` state** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143) & [v1.13.4](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1134)) |
| **412740465** | **Fixed issue where zipkin headers were not generated by Apigee Ingress Gateway.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151) & [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143)) |
| **409048431** | **Fixes a vulnerability which could allow a SAML signature verification to be bypassed.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151) & [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143)) |
| **401746333** | **Fixed a `java.lang.ClassCircularityError` that could occur in Java Callouts due to an issue with the class loading mechanism.**(Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151) & [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143)) |
| **395272878** | **Separate Forward proxy support for `googleapis.com` and `non-googleapis.com` runtime traffic.** (Fixed in [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143)) |
| **393615439** | **OASValidation behavior for `allOf` with `additionalProperties: true`.** (Fixed in [1.14.2-hotfix.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_1142-hotfix1)) |
| **382565315** | **A memory leak within the Security Policy has been addressed, improving system stability.** (Fixed in [v1.13.4](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1134)) |
| **378686709** | **The use of wildcards (\*) in Apigee proxy basepaths would conflict with other explicit basepaths, resulting in a 404 error.** To apply this fix, follow the procedure in [Known issue 378686709](https://docs.cloud.google.com/apigee/docs/release/known-issues#378686709). (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151) & [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143)) |
| **375360455** | **Updated apigee-runtime drain timeout to 300s to fix connection termination issue during pod termination.** (Fixed in [v1.13.4](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1134)) |
| **367815792** | **Two new Flow Variables: `app_group_app` and `app_group_name` have been added to VerifyApiKey and Access Token policy.** (Fixed in [v1.15.1](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1151) & [v1.14.3](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143)) |

---
## 2025-10-12

### hybrid v1.15.1

On October 10, 2025 we released an updated version of the Apigee hybrid software, 1.15.1.

* For information on upgrading, see [Upgrading Apigee hybrid to version 1.15](https://cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information on new installations, see [The big picture](https://cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Feature

**Recurring, top-up, and setup fees for Apigee hybrid monetization**

Apigee hybrid now supports recurring, top-up, and setup fees for monetization. For information see [Enabling monetization for Apigee hybrid](https://cloud.google.com/apigee/docs/hybrid/v1.15/monetization-for-hybrid).

### Feature

**Apigee policies for LLM/GenAI workloads**

Apigee hybrid now supports the following Apigee policies with support for LLM/GenAI workloads.

* [SemanticCacheLookup policy](https://cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-lookup-policy)
* [SemanticCachePopulate policy](https://cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-populate-policy)
* [SanitizeUserPrompt](https://cloud.google.com/apigee/docs/api-platform/reference/policies/sanitize-user-prompt-policy)
* [SanitizeModelResponse](https://cloud.google.com/apigee/docs/api-platform/reference/policies/sanitize-user-prompt-policy)

The Apigee semantic caching policies enable intelligent response reuse based on semantic similarity. Using these policies in your Apigee API proxies can minimize redundant backend API calls, reduce latency, and lower operational costs. With this release, the semantic caching policies support URL templating, enabling the use of variables for AI model endpoint values.

The Model Armor policies protect your AI applications by sanitizing user prompts to and responses from large language models (LLMs). Using these policies in your Apigee API proxies can mitigate the risks associated with LLM usage by leveraging Model Armor to detect prompt injection, prevent jailbreak attacks, apply responsible AI filters, filter malicious URLs, and protect sensitive data.

**Note:** In Apigee hybrid, this feature has the following limitations:

* Support for these policies is limited to installations on Google Cloud Platform.
* Apigee hybrid does not support forward proxy with these policies.

For more information on using these policies in your Apigee API proxies, see:

* [Get started with semantic caching policies](https://cloud.google.com/apigee/docs/api-platform/tutorials/using-semantic-caching-policies)
* [Get started with Apigee Model Armor policies](https://cloud.google.com/apigee/docs/api-platform/tutorials/using-model-armor-policies)

### Fixed

| Bug ID | Description |
| --- | --- |
| **451841788** | **Apigee hybrid required the `mintTaskScheduler.serviceAccountPath` property even when Monetization was not enabled.** |
| **451375397** | **The `apigee-pull-push.sh` script could return a "No such image error" message.** |
| **445912919** | **Unused files and folders have been removed from the Apigee hybrid Helm charts to prevent potential security exposure and streamline the product installation and upgrade process.** |
| **442501403** | **Fixed an issue that caused incorrect target latency metrics in Apigee Analytics when a `TargetEndpoint` is configured with a `<LoadBalancer>`.** |
| **437999897** | **Reduced the log level for failed geo IP lookups to address excessive log messages for private IP addresses.** |
| **431930277**, **395272878** | **When the configuration property [`envs.managementCallsSkipProxy`](https://cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#envs-managementcallsskipproxy) is set to `true` via helm for environment-level forward proxy, trace and analytics (which use `googleapis.com`) will skip forward proxy.** |
| **423597917** | **Post of an [`AppGroupAppKey`](https://cloud.google.com/apigee/docs/reference/apis/apigee/rest/v1/organizations.appgroups.apps.keys/updateAppGroupAppKey) scopes should result in insert operation instead of update.** |
| **420675540** | **Fixed Cassandra based replication for runtime contracts in synchronizer.** |
| **419578402** | **Mint-Mart forward proxy compatible.** |
| **416634326** | **Presence of istio.io Custom Resource Definitions (CRDs) in an Apigee hybrid cluster could cause failure in apigee-ingressgateway-manager pods.** |
| **412740465** | **Fixed issue where zipkin headers were not generated by Apigee Ingress Gateway.** |
| **409048431** | **Fixes a vulnerability which could allow a SAML signature verification to be bypassed.** |
| **378686709** | **The use of wildcards (\*) in Apigee proxy basepaths would conflict with other explicit basepaths, resulting in a 404 error.** To apply this fix, follow the procedure in [Known issue 378686709](https://cloud.google.com/apigee/docs/release/known-issues#378686709). |
| **367815792** | **Two new Flow Variables: `app_group_app` and `app_group_name` have been added to VerifyApiKey and Access Token policy.** |

### Security

| Bug ID | Description |
| --- | --- |
| **448498138** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerability:  * [CVE-2024-40094](https://nvd.nist.gov/vuln/detail/CVE-2024-40094) |
| **447367372** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerability:  * [CVE-2025-58057](https://nvd.nist.gov/vuln/detail/CVE-2025-58057) |
| **418557195** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2025-24528](https://nvd.nist.gov/vuln/detail/CVE-2025-24528) * [CVE-2025-4207](https://nvd.nist.gov/vuln/detail/CVE-2025-4207) * [CVE-2025-1390](https://nvd.nist.gov/vuln/detail/CVE-2025-1390) * [CVE-2024-26462](https://nvd.nist.gov/vuln/detail/CVE-2024-26462) * [CVE-2024-13176](https://nvd.nist.gov/vuln/detail/CVE-2024-13176) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2025-32990](https://nvd.nist.gov/vuln/detail/CVE-2025-32990) * [CVE-2025-32988](https://nvd.nist.gov/vuln/detail/CVE-2025-32988) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerability:  * [CVE-2025-23015](https://nvd.nist.gov/vuln/detail/CVE-2025-23015) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2025-58057](https://nvd.nist.gov/vuln/detail/CVE-2025-58057) * [CVE-2025-58056](https://nvd.nist.gov/vuln/detail/CVE-2025-58056) * [CVE-2025-55163](https://nvd.nist.gov/vuln/detail/CVE-2025-55163) * [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924) * [CVE-2025-48795](https://nvd.nist.gov/vuln/detail/CVE-2025-48795) * [CVE-2025-48734](https://nvd.nist.gov/vuln/detail/CVE-2025-48734) * [CVE-2025-24970](https://nvd.nist.gov/vuln/detail/CVE-2025-24970) * [CVE-2024-47554](https://nvd.nist.gov/vuln/detail/CVE-2024-47554) * [CVE-2024-47535](https://nvd.nist.gov/vuln/detail/CVE-2024-47535) * [CVE-2024-13009](https://nvd.nist.gov/vuln/detail/CVE-2024-13009) * [CVE-2024-8184](https://nvd.nist.gov/vuln/detail/CVE-2024-8184) * [CVE-2024-7254](https://nvd.nist.gov/vuln/detail/CVE-2024-7254) * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.**  This addresses the following vulnerabilities:  * [CVE-2025-58767](https://nvd.nist.gov/vuln/detail/CVE-2025-58767) * [CVE-2025-24294](https://nvd.nist.gov/vuln/detail/CVE-2025-24294) * [CVE-2023-33953](https://nvd.nist.gov/vuln/detail/CVE-2023-33953) * [CVE-2022-32511](https://nvd.nist.gov/vuln/detail/CVE-2022-32511) * [CVE-2022-29181](https://nvd.nist.gov/vuln/detail/CVE-2022-29181) * [CVE-2022-24839](https://nvd.nist.gov/vuln/detail/CVE-2022-24839) * [CVE-2022-24836](https://nvd.nist.gov/vuln/detail/CVE-2022-24836) * [CVE-2022-0759](https://nvd.nist.gov/vuln/detail/CVE-2022-0759) * [CVE-2021-41817](https://nvd.nist.gov/vuln/detail/CVE-2021-41817) * [CVE-2021-31799](https://nvd.nist.gov/vuln/detail/CVE-2021-31799) * [CVE-2021-30560](https://nvd.nist.gov/vuln/detail/CVE-2021-30560) * [CVE-2021-28965](https://nvd.nist.gov/vuln/detail/CVE-2021-28965) * [CVE-2021-23214](https://nvd.nist.gov/vuln/detail/CVE-2021-23214) * [CVE-2020-25695](https://nvd.nist.gov/vuln/detail/CVE-2020-25695) * [CVE-2020-25694](https://nvd.nist.gov/vuln/detail/CVE-2020-25694) * [CVE-2020-25613](https://nvd.nist.gov/vuln/detail/CVE-2020-25613) * [CVE-2019-3881](https://nvd.nist.gov/vuln/detail/CVE-2019-3881) * [CVE-2018-25032](https://nvd.nist.gov/vuln/detail/CVE-2018-25032) * [CVE-2018-1115](https://nvd.nist.gov/vuln/detail/CVE-2018-1115) * [CVE-2018-10915](https://nvd.nist.gov/vuln/detail/CVE-2018-10915) * [CVE-2018-1058](https://nvd.nist.gov/vuln/detail/CVE-2018-1058) * [CVE-2018-1053](https://nvd.nist.gov/vuln/detail/CVE-2018-1053) * [CVE-2017-7546](https://nvd.nist.gov/vuln/detail/CVE-2017-7546) * [CVE-2017-7484](https://nvd.nist.gov/vuln/detail/CVE-2017-7484) * [CVE-2017-15098](https://nvd.nist.gov/vuln/detail/CVE-2017-15098) * [CVE-2017-14798](https://nvd.nist.gov/vuln/detail/CVE-2017-14798) * [CVE-2016-7954](https://nvd.nist.gov/vuln/detail/CVE-2016-7954) * [CVE-2016-7048](https://nvd.nist.gov/vuln/detail/CVE-2016-7048) * [CVE-2016-5424](https://nvd.nist.gov/vuln/detail/CVE-2016-5424) * [CVE-2016-5423](https://nvd.nist.gov/vuln/detail/CVE-2016-5423) * [CVE-2016-0766](https://nvd.nist.gov/vuln/detail/CVE-2016-0766) * [CVE-2015-3167](https://nvd.nist.gov/vuln/detail/CVE-2015-3167) * [CVE-2015-3166](https://nvd.nist.gov/vuln/detail/CVE-2015-3166) * [CVE-2015-0244](https://nvd.nist.gov/vuln/detail/CVE-2015-0244) * [CVE-2015-0243](https://nvd.nist.gov/vuln/detail/CVE-2015-0243) * [CVE-2015-0241](https://nvd.nist.gov/vuln/detail/CVE-2015-0241) |

### Changed

**Documentation change**

The following documents have been changed or introduced to align the Apigee hybrid installation guides with the supported methods for service account authentication:

* [Service account authentication methods in Apigee hybrid](https://cloud.google.com/apigee/docs/hybrid/v1.15/sa-authentication-methods) - A new overview topic for service account authentication.
* [Storing service account keys in Kubernetes secrets](https://cloud.google.com/apigee/docs/hybrid/v1.15/storing-sa-keys-in-k8s-secrets) - A new topic.
* [Step 4: Create service accounts](https://cloud.google.com/apigee/docs/hybrid/v1.15/install-service-accounts) - Rewritten to accommodate all supported methods of service account authentication.
* [Step 5: Set up service account authentication](https://cloud.google.com/apigee/docs/hybrid/v1.15/install-sa-authentication) - A new topic on configuring authentication after creating service accounts.
* [Step 7: Create the overrides](https://cloud.google.com/apigee/docs/hybrid/v1.15/install-create-overrides) and [Step 11: Install Apigee hybrid Using Helm](https://cloud.google.com/apigee/docs/hybrid/v1.15/install-helm-charts) - Topics revised to provide templates, examples, and procedures for each supported type of service account authentication.
* **Step 11(Optional): Configure Workload Identity** - Topic removed. The procedures are included in [Step 11: Install Apigee hybrid Using Helm: WIF for GKE](https://cloud.google.com/apigee/docs/hybrid/v1.15/install-helm-charts.html#wif-for-gke)

---
## 2025-10-07

### hybrid v1.14.3

On October 7, 2025 we released an enhancement to Apigee hybrid version 1.14.3, recurring, top-up, and setup fees for Apigee hybrid monetization.

**Note:** This is an enhancement to an existing release.

* For complete information on the contents of the v1.14.3 release, see [Apigee hybrid v1.14.3 release notes](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1143).

### Feature

**Recurring, top-up, and setup fees for Apigee hybrid monetization**

Apigee hybrid now supports recurring, top-up, and setup fees for monetization. For information see [Enabling monetization for Apigee hybrid](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/monetization-for-hybrid).

### Fixed

| Bug ID | Description |
| --- | --- |
| **419578402** | **Mint-Mart forward proxy compatible.** |

---
## 2025-09-29

### hybrid v1.14.3

On September 29, 2025 we released an updated version of the Apigee hybrid software, 1.14.3.

* For information on upgrading, see [Upgrading Apigee hybrid to version 1.14](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/upgrade).
* For information on new installations, see [The big picture](https://docs.cloud.google.com/apigee/docs/hybrid/v1.14/big-picture).

**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://docs.cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

| Bug ID | Description |
| --- | --- |
| **423597917** | **Post of an [`AppGroupAppKey`](https://docs.cloud.google.com/apigee/docs/reference/apis/apigee/rest/v1/organizations.appgroups.apps.keys/updateAppGroupAppKey) scopes should result in insert operation instead of update.** |
| **420675540** | **Fixed Cassandra based replication for runtime contracts in synchronizer.** |
| **416634326** | **Presence of istio.io Custom Resource Definitions (CRDs) in an Apigee hybrid cluster could cause failure in apigee-ingressgateway-manager pods.** |
| **414499328** | **`ApigeeTelemetry` could become stuck in `creating` state** |
| **412740465** | **Fixed issue where zipkin headers were not generated by Apigee Ingress Gateway.** |
| **409048431** | **Fixes a vulnerability which could allow a SAML signature verification to be bypassed.** |
| **395272878** | **Separate Forward proxy support for `googleapis.com` and `non-googleapis.com` runtime traffic.** |
| **378686709** | **The use of wildcards (\*) in Apigee proxy basepaths would conflict with other explicit basepaths, resulting in a 404 error.** To apply this fix, follow the procedure in [Known issue 378686709](https://docs.cloud.google.com/apigee/docs/release/known-issues#378686709). |
| **367815792** | **Two new Flow Variables: `app_group_app` and `app_group_name` have been added to VerifyApiKey and Access Token policy.** |

### Security

| Bug ID | Description |
| --- | --- |
| **433952146** | **Security fix.**  This addresses the following vulnerability:  * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) |
| **433951774** | **Security fix.**  This addresses the following vulnerability:  * [CVE-2024-7254](https://nvd.nist.gov/vuln/detail/CVE-2024-7254) |
| **433950558** | **Security fix.**  This addresses the following vulnerability:  * [CVE-2024-47554](https://nvd.nist.gov/vuln/detail/CVE-2024-47554) |
| **433950370** | **Security fix.**  This addresses the following vulnerability:  * [CVE-2025-25193](https://nvd.nist.gov/vuln/detail/CVE-2025-25193) |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-envoy`.**  This addresses the following vulnerability:  * [CVE-2025-0395](https://nvd.nist.gov/vuln/detail/CVE-2025-0395) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerabilities:  * [CVE-2025-32990](https://nvd.nist.gov/vuln/detail/CVE-2025-32990) * [CVE-2025-32988](https://nvd.nist.gov/vuln/detail/CVE-2025-32988) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2025-23015](https://nvd.nist.gov/vuln/detail/CVE-2025-23015) * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) * [CVE-2025-24970](https://nvd.nist.gov/vuln/detail/CVE-2025-24970) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerabilities:  * [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/2025-48924) * [CVE-2025-48795](https://nvd.nist.gov/vuln/detail/2025-48795) * [CVE-2025-48734](https://nvd.nist.gov/vuln/detail/2025-48734) * [CVE-2025-24970](https://nvd.nist.gov/vuln/detail/2025-24970) * [CVE-2024-47554](https://nvd.nist.gov/vuln/detail/2024-47554) * [CVE-2024-47535](https://nvd.nist.gov/vuln/detail/2024-47535) * [CVE-2024-13009](https://nvd.nist.gov/vuln/detail/2024-13009) * [CVE-2024-8184](https://nvd.nist.gov/vuln/detail/2024-8184) * [CVE-2024-7254](https://nvd.nist.gov/vuln/detail/2024-7254) * [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/2024-6763) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.**  This addresses the following vulnerabilities:  * [CVE-2025-43857](https://nvd.nist.gov/vuln/detail/CVE-2025-43857) * [CVE-2024-41946](https://nvd.nist.gov/vuln/detail/CVE-2024-41946) * [CVE-2024-41123](https://nvd.nist.gov/vuln/detail/CVE-2024-41123) * [CVE-2024-25062](https://nvd.nist.gov/vuln/detail/CVE-2024-25062) * [CVE-2023-42915](https://nvd.nist.gov/vuln/detail/CVE-2023-42915) * [CVE-2023-33953](https://nvd.nist.gov/vuln/detail/CVE-2023-33953) * [CVE-2022-34169](https://nvd.nist.gov/vuln/detail/CVE-2022-34169) * [CVE-2022-32511](https://nvd.nist.gov/vuln/detail/CVE-2022-32511) * [CVE-2022-32207](https://nvd.nist.gov/vuln/detail/CVE-2022-32207) * [CVE-2022-29181](https://nvd.nist.gov/vuln/detail/CVE-2022-29181) * [CVE-2022-28739](https://nvd.nist.gov/vuln/detail/CVE-2022-28739) * [CVE-2022-27782](https://nvd.nist.gov/vuln/detail/CVE-2022-27782) * [CVE-2022-24839](https://nvd.nist.gov/vuln/detail/CVE-2022-24839) * [CVE-2022-24836](https://nvd.nist.gov/vuln/detail/CVE-2022-24836) * [CVE-2022-23308](https://nvd.nist.gov/vuln/detail/CVE-2022-23308) * [CVE-2022-0759](https://nvd.nist.gov/vuln/detail/CVE-2022-0759) * [CVE-2021-41819](https://nvd.nist.gov/vuln/detail/CVE-2021-41819) * [CVE-2021-41817](https://nvd.nist.gov/vuln/detail/CVE-2021-41817) * [CVE-2021-4044](https://nvd.nist.gov/vuln/detail/CVE-2021-4044) * [CVE-2021-3518](https://nvd.nist.gov/vuln/detail/CVE-2021-3518) * [CVE-2021-3517](https://nvd.nist.gov/vuln/detail/CVE-2021-3517) * [CVE-2021-32740](https://nvd.nist.gov/vuln/detail/CVE-2021-32740) * [CVE-2021-32066](https://nvd.nist.gov/vuln/detail/CVE-2021-32066) * [CVE-2021-31799](https://nvd.nist.gov/vuln/detail/CVE-2021-31799) * [CVE-2021-30560](https://nvd.nist.gov/vuln/detail/CVE-2021-30560) * [CVE-2021-28966](https://nvd.nist.gov/vuln/detail/CVE-2021-28966) * [CVE-2021-28965](https://nvd.nist.gov/vuln/detail/CVE-2021-28965) * [CVE-2021-23214](https://nvd.nist.gov/vuln/detail/CVE-2021-23214) * [CVE-2021-22926](https://nvd.nist.gov/vuln/detail/CVE-2021-22926) * [CVE-2020-7595](https://nvd.nist.gov/vuln/detail/CVE-2020-7595) * [CVE-2020-25695](https://nvd.nist.gov/vuln/detail/CVE-2020-25695) * [CVE-2020-25694](https://nvd.nist.gov/vuln/detail/CVE-2020-25694) * [CVE-2020-25613](https://nvd.nist.gov/vuln/detail/CVE-2020-25613) * [CVE-2019-9193](https://nvd.nist.gov/vuln/detail/CVE-2019-9193) * [CVE-2019-3881](https://nvd.nist.gov/vuln/detail/CVE-2019-3881) * [CVE-2019-20388](https://nvd.nist.gov/vuln/detail/CVE-2019-20388) * [CVE-2019-10211](https://nvd.nist.gov/vuln/detail/CVE-2019-10211) * [CVE-2019-10210](https://nvd.nist.gov/vuln/detail/CVE-2019-10210) * [CVE-2019-10128](https://nvd.nist.gov/vuln/detail/CVE-2019-10128) * [CVE-2019-10127](https://nvd.nist.gov/vuln/detail/CVE-2019-10127) * [CVE-2018-25032](https://nvd.nist.gov/vuln/detail/CVE-2018-25032) * [CVE-2018-1115](https://nvd.nist.gov/vuln/detail/CVE-2018-1115) * [CVE-2018-10915](https://nvd.nist.gov/vuln/detail/CVE-2018-10915) * [CVE-2018-1058](https://nvd.nist.gov/vuln/detail/CVE-2018-1058) * [CVE-2018-1053](https://nvd.nist.gov/vuln/detail/CVE-2018-1053) * [CVE-2017-7546](https://nvd.nist.gov/vuln/detail/CVE-2017-7546) * [CVE-2017-7486](https://nvd.nist.gov/vuln/detail/CVE-2017-7486) * [CVE-2017-7484](https://nvd.nist.gov/vuln/detail/CVE-2017-7484) * [CVE-2017-17405](https://nvd.nist.gov/vuln/detail/CVE-2017-17405) * [CVE-2017-15098](https://nvd.nist.gov/vuln/detail/CVE-2017-15098) * [CVE-2017-14798](https://nvd.nist.gov/vuln/detail/CVE-2017-14798) * [CVE-2016-7954](https://nvd.nist.gov/vuln/detail/CVE-2016-7954) * [CVE-2016-7048](https://nvd.nist.gov/vuln/detail/CVE-2016-7048) * [CVE-2016-5424](https://nvd.nist.gov/vuln/detail/CVE-2016-5424) * [CVE-2016-5423](https://nvd.nist.gov/vuln/detail/CVE-2016-5423) * [CVE-2016-0766](https://nvd.nist.gov/vuln/detail/CVE-2016-0766) * [CVE-2015-3167](https://nvd.nist.gov/vuln/detail/CVE-2015-3167) * [CVE-2015-3166](https://nvd.nist.gov/vuln/detail/CVE-2015-3166) * [CVE-2015-0244](https://nvd.nist.gov/vuln/detail/CVE-2015-0244) * [CVE-2015-0243](https://nvd.nist.gov/vuln/detail/CVE-2015-0243) * [CVE-2015-0242](https://nvd.nist.gov/vuln/detail/CVE-2015-0242) * [CVE-2015-0241](https://nvd.nist.gov/vuln/detail/CVE-2015-0241) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |

---
## 2025-09-24

### Apigee Operator for Kubernetes for Apigee Hybrid (Preview)

On September 24, 2025 we released the Apigee Operator for Kubernetes for Apigee Hybrid 1.15.0 and newer.

The Apigee Operator for Kubernetes allows you to perform API management tasks, such as defining API products and operations, using Kubernetes tools. This preview release allows you to integrate this capability with your Apigee hybrid (v1.15.0 or newer) installation.

For more information, see:

* [Apigee Operator for Kubernetes overview](https://cloud.google.com/apigee/docs/api-platform/apigee-kubernetes/apigee-apim-operator-overview)
* [Install the Apigee Operator for Kubernetes for Apigee hybrid](https://cloud.google.com/apigee/docs/api-platform/apigee-kubernetes/apigee-apim-operator-install-hybrid)

---
## 2025-07-09

### hybrid v1.13.4

On July 9, 2025 we released an updated version of the Apigee hybrid software, 1.13.4.

* For information on upgrading, see [Upgrading Apigee hybrid to version 1.13](https://cloud.google.com/apigee/docs/hybrid/v1.13/upgrade).
* For information on new installations, see [The big picture](https://cloud.google.com/apigee/docs/hybrid/v1.13/big-picture).

**Note:** if you are upgrading to Apigee hybrid version 1.13.4 from version 1.13.2 or earlier, see [APPENDIX: Validate policies after upgrade to 1.13.3 or later](https://cloud.google.com/apigee/docs/hybrid/v1.13/upgrade#recommended-actions-upgrade-1133) for steps to address stricter class instantiation checks introduced in [version 1.13.3](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1133).
**Note:** This is a patch release: The container images used in patch releases are integrated with the Apigee hybrid Helm charts. Upgrading to a patch via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Fixed

| Bug ID | Description |
| --- | --- |
| **420675540** | **Fixed Cassandra based replication for runtime contracts in synchronizer.** |
| **401746333** | **Fixed a `java.lang.ClassCircularityError` that could occur in Java Callouts due to an issue with the class loading mechanism.** |
| **382565315** | **A memory leak within the Security Policy has been addressed, improving system stability.** |
| **375360455** | **Updated apigee-runtime drain timeout to 300s to fix connection termination issue during pod termination.** |

### Security

| Bug ID | Description |
| --- | --- |
| **396944778** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2025-25193](https://nvd.nist.gov/vuln/detail/CVE-2025-25193) * [CVE-2025-24970](https://nvd.nist.gov/vuln/detail/CVE-2025-24970) * [CVE-2025-23184](https://nvd.nist.gov/vuln/detail/CVE-2025-23184) * [CVE-2024-47554](https://nvd.nist.gov/vuln/detail/CVE-2024-47554) |
| **392934392** | **Security fixes for `apigee-logger`.** |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerability:  * [CVE-2024-20952](https://nvd.nist.gov/vuln/detail/CVE-2024-20952) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.**  This addresses the following vulnerability:  * [CVE-2024-20952](https://nvd.nist.gov/vuln/detail/CVE-2024-20952) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2022-24834](https://nvd.nist.gov/vuln/detail/CVE-2022-24834) * [CVE-2022-24735](https://nvd.nist.gov/vuln/detail/CVE-2022-24735) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerability:  * [CVE-2024-20952](https://nvd.nist.gov/vuln/detail/CVE-2024-20952) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerability:  * [CVE-2024-20952](https://nvd.nist.gov/vuln/detail/CVE-2024-20952) |
| **N/A** | **Security fixes for `vault`.**  This addresses the following vulnerability:  * [CVE-2025-0377](https://nvd.nist.gov/vuln/detail/CVE-2025-0377) |

---
## 2025-06-04

### Announcement



### hybrid v1.15.0

On June 4, 2025 we released an updated version of the Apigee hybrid software, 1.15.0.

* For information on upgrading, see [Upgrading Apigee hybrid to version 1.15](https://cloud.google.com/apigee/docs/hybrid/v1.15/upgrade).
* For information on new installations, see [The big picture](https://cloud.google.com/apigee/docs/hybrid/v1.15/big-picture).

**Note:** This is a minor release: The container images used in minor releases are integrated with the Apigee hybrid Helm charts. Upgrading to a minor via the Helm chart automatically updates the images. No manual image changes are typically needed. For information on container image support in Apigee hybrid releases, see [Apigee release process](https://cloud.google.com/apigee/docs/release/apigee-release-process#apigee-hybrid-container-images).

### Feature

**Large message payload support in Apigee hybrid**

Apigee now supports message payloads up to 30MB. You configure support for large message payloads in Apigee hybrid for individual environments or for your whole installation. See [Configure large message payload support in Apigee hybrid](https://cloud.google.com/apigee/docs/hybrid/v1.15/configure-large-payload-support).

### Fixed

| Bug ID | Description |
| --- | --- |
| **412324617** | **Fixed issue where Runtime container could spin at 100% cpu limit.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142)) |
| **399447688** | **API proxy deployment could become stuck in `PROGRESSING` state.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142)) |
| **396886110** | **Fixed a bug where the HPA max replicas could be lower than min.** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141)) |
| **413708061**, **396571537** | **Rotating Cassandra credentials in Kubernetes secrets fixed for Multi-region deployments.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142)) |
| **392547038** | **Add Helm chart template checks for non-existent environments and virtualhosts.** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141)) |
| **391861216** | **Restore for Google Cloud Platform and HYBRID Cloud Providers no longer affects system keyspaces. This fixes [Known Issue 391861216](https://cloud.google.com/apigee/docs/release/known-issues#391861216).** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141)) |
| **390258745**, **388608440** | **Any left over Cassandra snapshots are automatically removed. This fixes [known issue 388608440](https://cloud.google.com/apigee/docs/release/known-issues#388608440).** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141)) |
| **384937220** | **Fixed `ApigeeRoute` name collision on internal chaining gateway for Enhanced Proxy Limits.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142)) |
| **383441226** | **Added the following `metrics` configuration properties:**  * [metrics.adapter.resources.limits.cpu](https://cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#metrics-adapter-resources-limits-cpu) * [metrics.adapter.resources.limits.memory](https://cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#metrics-adapter-resources-limits-memory) * [metrics.adapter.resources.requests.cpu](https://cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#metrics-adapter-resources-requests-cpu) * [metrics.adapter.resources.requests.memory](https://cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#metrics-adapter-resources-requests-memory) * [metrics.prometheus.resources.limits.cpu](https://cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#metrics-prometheus-resources-limits-cpu) * [metrics.prometheus.resources.limits.memory](https://cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#metrics-prometheus-resources-limits-memory) * [metrics.prometheus.resources.requests.cpu](https://cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#metrics-prometheus-resources-requests-cpu) * [metrics.prometheus.resources.requests.memory](https://cloud.google.com/apigee/docs/hybrid/v1.15/config-prop-ref#metrics-prometheus-resources-requests-memory)  (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141)) |
| **368155212** | **Auto Cassandra secret rotation could fail when [Enhanced per-environment proxy limits](https://cloud.google.com/apigee/docs/hybrid/v1.15/enhanced-proxy-limits) are enabled.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142)) |
| **367681534** | **Tagging [`apigee-stackdriver-prometheus-sidecar`](http://gcr.io/apigee-release/hybrid/apigee-stackdriver-prometheus-sidecar:0.10.0) to prevent removal from customer repos after 2 years due to infrequent updates.** (Fixed in [1.14.0-hotfix.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_1140-hotfix1)) |

### Security

**Fixed in this release**

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fixes for `apigee-asm-ingress`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-connect-agent`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-envoy`.**  This addresses the following vulnerabilities:  * [CVE-2025-4802](https://nvd.nist.gov/vuln/detail/CVE-2025-4802) * [CVE-2025-0395](https://nvd.nist.gov/vuln/detail/CVE-2025-0395) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.**  This addresses the following vulnerability:  * [CVE-2025-4802](https://nvd.nist.gov/vuln/detail/CVE-2025-4802) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.**  This addresses the following vulnerabilities:  * [CVE-2025-23015](https://nvd.nist.gov/vuln/detail/CVE-2025-23015) * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-mart-server`.**  This addresses the following vulnerability:  * [CVE-2022-3715](https://nvd.nist.gov/vuln/detail/CVE-2022-3715) |
| **N/A** | **Security fixes for `apigee-operators`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-prom-prometheus`.**  This addresses the following vulnerabilities:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) * [CVE-2025-22869](https://nvd.nist.gov/vuln/detail/CVE-2025-22869) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `apigee-redis`.**  This addresses the following vulnerabilities:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) * [CVE-2024-24791](https://nvd.nist.gov/vuln/detail/CVE-2024-24791) |
| **N/A** | **Security fixes for `apigee-runtime`.**  This addresses the following vulnerabilities:  * [CVE-2025-0725](https://nvd.nist.gov/vuln/detail/CVE-2025-0725) * [CVE-2022-3715](https://nvd.nist.gov/vuln/detail/CVE-2022-3715) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.**  This addresses the following vulnerabilities:  * [CVE-2025-43857](https://nvd.nist.gov/vuln/detail/CVE-2025-43857) * [CVE-2025-32415](https://nvd.nist.gov/vuln/detail/CVE-2025-32415) * [CVE-2025-32414](https://nvd.nist.gov/vuln/detail/CVE-2025-32414) * [CVE-2025-27788](https://nvd.nist.gov/vuln/detail/CVE-2025-27788) * [CVE-2025-27113](https://nvd.nist.gov/vuln/detail/CVE-2025-27113) * [CVE-2024-49761](https://nvd.nist.gov/vuln/detail/CVE-2024-49761) * [CVE-2024-41946](https://nvd.nist.gov/vuln/detail/CVE-2024-41946) * [CVE-2024-41123](https://nvd.nist.gov/vuln/detail/CVE-2024-41123) * [CVE-2024-25062](https://nvd.nist.gov/vuln/detail/CVE-2024-25062) * [CVE-2023-42915](https://nvd.nist.gov/vuln/detail/CVE-2023-42915) * [CVE-2023-33953](https://nvd.nist.gov/vuln/detail/CVE-2023-33953) * [CVE-2022-34169](https://nvd.nist.gov/vuln/detail/CVE-2022-34169) * [CVE-2022-32511](https://nvd.nist.gov/vuln/detail/CVE-2022-32511) * [CVE-2022-32207](https://nvd.nist.gov/vuln/detail/CVE-2022-32207) * [CVE-2022-29181](https://nvd.nist.gov/vuln/detail/CVE-2022-29181) * [CVE-2022-28739](https://nvd.nist.gov/vuln/detail/CVE-2022-28739) * [CVE-2022-27782](https://nvd.nist.gov/vuln/detail/CVE-2022-27782) * [CVE-2022-24839](https://nvd.nist.gov/vuln/detail/CVE-2022-24839) * [CVE-2022-24836](https://nvd.nist.gov/vuln/detail/CVE-2022-24836) * [CVE-2022-23308](https://nvd.nist.gov/vuln/detail/CVE-2022-23308) * [CVE-2022-0759](https://nvd.nist.gov/vuln/detail/CVE-2022-0759) * [CVE-2021-41819](https://nvd.nist.gov/vuln/detail/CVE-2021-41819) * [CVE-2021-41817](https://nvd.nist.gov/vuln/detail/CVE-2021-41817) * [CVE-2021-4044](https://nvd.nist.gov/vuln/detail/CVE-2021-4044) * [CVE-2021-3518](https://nvd.nist.gov/vuln/detail/CVE-2021-3518) * [CVE-2021-3517](https://nvd.nist.gov/vuln/detail/CVE-2021-3517) * [CVE-2021-32740](https://nvd.nist.gov/vuln/detail/CVE-2021-32740) * [CVE-2021-32066](https://nvd.nist.gov/vuln/detail/CVE-2021-32066) * [CVE-2021-31799](https://nvd.nist.gov/vuln/detail/CVE-2021-31799) * [CVE-2021-30560](https://nvd.nist.gov/vuln/detail/CVE-2021-30560) * [CVE-2021-28966](https://nvd.nist.gov/vuln/detail/CVE-2021-28966) * [CVE-2021-28965](https://nvd.nist.gov/vuln/detail/CVE-2021-28965) * [CVE-2021-23214](https://nvd.nist.gov/vuln/detail/CVE-2021-23214) * [CVE-2021-22926](https://nvd.nist.gov/vuln/detail/CVE-2021-22926) * [CVE-2020-7595](https://nvd.nist.gov/vuln/detail/CVE-2020-7595) * [CVE-2020-25695](https://nvd.nist.gov/vuln/detail/CVE-2020-25695) * [CVE-2020-25694](https://nvd.nist.gov/vuln/detail/CVE-2020-25694) * [CVE-2020-25613](https://nvd.nist.gov/vuln/detail/CVE-2020-25613) * [CVE-2019-9193](https://nvd.nist.gov/vuln/detail/CVE-2019-9193) * [CVE-2019-3881](https://nvd.nist.gov/vuln/detail/CVE-2019-3881) * [CVE-2019-20388](https://nvd.nist.gov/vuln/detail/CVE-2019-20388) * [CVE-2019-10211](https://nvd.nist.gov/vuln/detail/CVE-2019-10211) * [CVE-2019-10210](https://nvd.nist.gov/vuln/detail/CVE-2019-10210) * [CVE-2019-10128](https://nvd.nist.gov/vuln/detail/CVE-2019-10128) * [CVE-2019-10127](https://nvd.nist.gov/vuln/detail/CVE-2019-10127) * [CVE-2018-25032](https://nvd.nist.gov/vuln/detail/CVE-2018-25032) * [CVE-2018-1115](https://nvd.nist.gov/vuln/detail/CVE-2018-1115) * [CVE-2018-10915](https://nvd.nist.gov/vuln/detail/CVE-2018-10915) * [CVE-2018-1058](https://nvd.nist.gov/vuln/detail/CVE-2018-1058) * [CVE-2018-1053](https://nvd.nist.gov/vuln/detail/CVE-2018-1053) * [CVE-2017-7546](https://nvd.nist.gov/vuln/detail/CVE-2017-7546) * [CVE-2017-7486](https://nvd.nist.gov/vuln/detail/CVE-2017-7486) * [CVE-2017-7484](https://nvd.nist.gov/vuln/detail/CVE-2017-7484) * [CVE-2017-17405](https://nvd.nist.gov/vuln/detail/CVE-2017-17405) * [CVE-2017-15098](https://nvd.nist.gov/vuln/detail/CVE-2017-15098) * [CVE-2017-14798](https://nvd.nist.gov/vuln/detail/CVE-2017-14798) * [CVE-2016-7954](https://nvd.nist.gov/vuln/detail/CVE-2016-7954) * [CVE-2016-7048](https://nvd.nist.gov/vuln/detail/CVE-2016-7048) * [CVE-2016-5424](https://nvd.nist.gov/vuln/detail/CVE-2016-5424) * [CVE-2016-5423](https://nvd.nist.gov/vuln/detail/CVE-2016-5423) * [CVE-2016-0766](https://nvd.nist.gov/vuln/detail/CVE-2016-0766) * [CVE-2015-3167](https://nvd.nist.gov/vuln/detail/CVE-2015-3167) * [CVE-2015-3166](https://nvd.nist.gov/vuln/detail/CVE-2015-3166) * [CVE-2015-0244](https://nvd.nist.gov/vuln/detail/CVE-2015-0244) * [CVE-2015-0243](https://nvd.nist.gov/vuln/detail/CVE-2015-0243) * [CVE-2015-0242](https://nvd.nist.gov/vuln/detail/CVE-2015-0242) * [CVE-2015-0241](https://nvd.nist.gov/vuln/detail/CVE-2015-0241) |
| **N/A** | **Security fixes for `apigee-synchronizer`.**  This addresses the following vulnerabilities:  * [CVE-2025-0725](https://nvd.nist.gov/vuln/detail/CVE-2025-0725) * [CVE-2022-3715](https://nvd.nist.gov/vuln/detail/CVE-2022-3715) |
| **N/A** | **Security fixes for `apigee-watcher`.**  This addresses the following vulnerability:  * [CVE-2025-22871](https://nvd.nist.gov/vuln/detail/CVE-2025-22871) |
| **N/A** | **Security fixes for `cert-manager-cainjector`.**  This addresses the following vulnerabilities:  * [CVE-2023-45287](https://nvd.nist.gov/vuln/detail/CVE-2023-45287) * [CVE-2023-45285](https://nvd.nist.gov/vuln/detail/CVE-2023-45285) * [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) * [CVE-2023-39325](https://nvd.nist.gov/vuln/detail/CVE-2023-39325) * [CVE-2023-39323](https://nvd.nist.gov/vuln/detail/CVE-2023-39323) * [CVE-2023-29405](https://nvd.nist.gov/vuln/detail/CVE-2023-29405) * [CVE-2023-29404](https://nvd.nist.gov/vuln/detail/CVE-2023-29404) * [CVE-2023-29403](https://nvd.nist.gov/vuln/detail/CVE-2023-29403) * [CVE-2023-29402](https://nvd.nist.gov/vuln/detail/CVE-2023-29402) * [CVE-2023-29400](https://nvd.nist.gov/vuln/detail/CVE-2023-29400) * [CVE-2023-24540](https://nvd.nist.gov/vuln/detail/CVE-2023-24540) * [CVE-2023-24539](https://nvd.nist.gov/vuln/detail/CVE-2023-24539) * [CVE-2023-24538](https://nvd.nist.gov/vuln/detail/CVE-2023-24538) * [CVE-2023-24537](https://nvd.nist.gov/vuln/detail/CVE-2023-24537) * [CVE-2023-24536](https://nvd.nist.gov/vuln/detail/CVE-2023-24536) * [CVE-2023-24534](https://nvd.nist.gov/vuln/detail/CVE-2023-24534) * [CVE-2022-41725](https://nvd.nist.gov/vuln/detail/CVE-2022-41725) * [CVE-2022-41724](https://nvd.nist.gov/vuln/detail/CVE-2022-41724) * [CVE-2022-41723](https://nvd.nist.gov/vuln/detail/CVE-2022-41723) * [CVE-2022-41715](https://nvd.nist.gov/vuln/detail/CVE-2022-41715) * [CVE-2022-32189](https://nvd.nist.gov/vuln/detail/CVE-2022-32189) * [CVE-2022-30635](https://nvd.nist.gov/vuln/detail/CVE-2022-30635) * [CVE-2022-30633](https://nvd.nist.gov/vuln/detail/CVE-2022-30633) * [CVE-2022-30632](https://nvd.nist.gov/vuln/detail/CVE-2022-30632) * [CVE-2022-30631](https://nvd.nist.gov/vuln/detail/CVE-2022-30631) * [CVE-2022-30630](https://nvd.nist.gov/vuln/detail/CVE-2022-30630) * [CVE-2022-30580](https://nvd.nist.gov/vuln/detail/CVE-2022-30580) * [CVE-2022-2880](https://nvd.nist.gov/vuln/detail/CVE-2022-2880) * [CVE-2022-2879](https://nvd.nist.gov/vuln/detail/CVE-2022-2879) * [CVE-2022-28327](https://nvd.nist.gov/vuln/detail/CVE-2022-28327) * [CVE-2022-28131](https://nvd.nist.gov/vuln/detail/CVE-2022-28131) * [CVE-2022-27664](https://nvd.nist.gov/vuln/detail/CVE-2022-27664) * [CVE-2022-24921](https://nvd.nist.gov/vuln/detail/CVE-2022-24921) * [CVE-2022-24675](https://nvd.nist.gov/vuln/detail/CVE-2022-24675) * [CVE-2022-23806](https://nvd.nist.gov/vuln/detail/CVE-2022-23806) * [CVE-2022-23773](https://nvd.nist.gov/vuln/detail/CVE-2022-23773) * [CVE-2022-23772](https://nvd.nist.gov/vuln/detail/CVE-2022-23772) * [CVE-2021-44716](https://nvd.nist.gov/vuln/detail/CVE-2021-44716) * [CVE-2021-41772](https://nvd.nist.gov/vuln/detail/CVE-2021-41772) * [CVE-2021-41771](https://nvd.nist.gov/vuln/detail/CVE-2021-41771) * [CVE-2021-39293](https://nvd.nist.gov/vuln/detail/CVE-2021-39293) * [CVE-2021-38297](https://nvd.nist.gov/vuln/detail/CVE-2021-38297) * [CVE-2021-33198](https://nvd.nist.gov/vuln/detail/CVE-2021-33198) * [CVE-2021-33196](https://nvd.nist.gov/vuln/detail/CVE-2021-33196) * [CVE-2021-33195](https://nvd.nist.gov/vuln/detail/CVE-2021-33195) * [CVE-2021-33194](https://nvd.nist.gov/vuln/detail/CVE-2021-33194) * [CVE-2021-29923](https://nvd.nist.gov/vuln/detail/CVE-2021-29923) * [CVE-2021-27918](https://nvd.nist.gov/vuln/detail/CVE-2021-27918) * [CVE-2020-28367](https://nvd.nist.gov/vuln/detail/CVE-2020-28367) * [CVE-2020-28366](https://nvd.nist.gov/vuln/detail/CVE-2020-28366) * [CVE-2020-28362](https://nvd.nist.gov/vuln/detail/CVE-2020-28362) * [CVE-2020-16845](https://nvd.nist.gov/vuln/detail/CVE-2020-16845) |
| **N/A** | **Security fixes for `cert-manager-controller`.**  This addresses the following vulnerabilities:  * [CVE-2023-45287](https://nvd.nist.gov/vuln/detail/CVE-2023-45287) * [CVE-2023-45285](https://nvd.nist.gov/vuln/detail/CVE-2023-45285) * [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) * [CVE-2023-39325](https://nvd.nist.gov/vuln/detail/CVE-2023-39325) * [CVE-2023-39323](https://nvd.nist.gov/vuln/detail/CVE-2023-39323) * [CVE-2023-29405](https://nvd.nist.gov/vuln/detail/CVE-2023-29405) * [CVE-2023-29404](https://nvd.nist.gov/vuln/detail/CVE-2023-29404) * [CVE-2023-29403](https://nvd.nist.gov/vuln/detail/CVE-2023-29403) * [CVE-2023-29402](https://nvd.nist.gov/vuln/detail/CVE-2023-29402) * [CVE-2023-29400](https://nvd.nist.gov/vuln/detail/CVE-2023-29400) * [CVE-2023-24540](https://nvd.nist.gov/vuln/detail/CVE-2023-24540) * [CVE-2023-24539](https://nvd.nist.gov/vuln/detail/CVE-2023-24539) * [CVE-2023-24538](https://nvd.nist.gov/vuln/detail/CVE-2023-24538) * [CVE-2023-24537](https://nvd.nist.gov/vuln/detail/CVE-2023-24537) * [CVE-2023-24536](https://nvd.nist.gov/vuln/detail/CVE-2023-24536) * [CVE-2023-24534](https://nvd.nist.gov/vuln/detail/CVE-2023-24534) * [CVE-2022-41725](https://nvd.nist.gov/vuln/detail/CVE-2022-41725) * [CVE-2022-41724](https://nvd.nist.gov/vuln/detail/CVE-2022-41724) * [CVE-2022-41723](https://nvd.nist.gov/vuln/detail/CVE-2022-41723) * [CVE-2022-41715](https://nvd.nist.gov/vuln/detail/CVE-2022-41715) * [CVE-2022-32189](https://nvd.nist.gov/vuln/detail/CVE-2022-32189) * [CVE-2022-30635](https://nvd.nist.gov/vuln/detail/CVE-2022-30635) * [CVE-2022-30633](https://nvd.nist.gov/vuln/detail/CVE-2022-30633) * [CVE-2022-30632](https://nvd.nist.gov/vuln/detail/CVE-2022-30632) * [CVE-2022-30631](https://nvd.nist.gov/vuln/detail/CVE-2022-30631) * [CVE-2022-30630](https://nvd.nist.gov/vuln/detail/CVE-2022-30630) * [CVE-2022-30580](https://nvd.nist.gov/vuln/detail/CVE-2022-30580) * [CVE-2022-2880](https://nvd.nist.gov/vuln/detail/CVE-2022-2880) * [CVE-2022-2879](https://nvd.nist.gov/vuln/detail/CVE-2022-2879) * [CVE-2022-28327](https://nvd.nist.gov/vuln/detail/CVE-2022-28327) * [CVE-2022-28131](https://nvd.nist.gov/vuln/detail/CVE-2022-28131) * [CVE-2022-27664](https://nvd.nist.gov/vuln/detail/CVE-2022-27664) * [CVE-2022-24921](https://nvd.nist.gov/vuln/detail/CVE-2022-24921) * [CVE-2022-24675](https://nvd.nist.gov/vuln/detail/CVE-2022-24675) * [CVE-2022-23806](https://nvd.nist.gov/vuln/detail/CVE-2022-23806) * [CVE-2022-23773](https://nvd.nist.gov/vuln/detail/CVE-2022-23773) * [CVE-2022-23772](https://nvd.nist.gov/vuln/detail/CVE-2022-23772) * [CVE-2021-44716](https://nvd.nist.gov/vuln/detail/CVE-2021-44716) * [CVE-2021-41772](https://nvd.nist.gov/vuln/detail/CVE-2021-41772) * [CVE-2021-41771](https://nvd.nist.gov/vuln/detail/CVE-2021-41771) * [CVE-2021-39293](https://nvd.nist.gov/vuln/detail/CVE-2021-39293) * [CVE-2021-38297](https://nvd.nist.gov/vuln/detail/CVE-2021-38297) * [CVE-2021-33198](https://nvd.nist.gov/vuln/detail/CVE-2021-33198) * [CVE-2021-33196](https://nvd.nist.gov/vuln/detail/CVE-2021-33196) * [CVE-2021-33195](https://nvd.nist.gov/vuln/detail/CVE-2021-33195) * [CVE-2021-33194](https://nvd.nist.gov/vuln/detail/CVE-2021-33194) * [CVE-2021-29923](https://nvd.nist.gov/vuln/detail/CVE-2021-29923) * [CVE-2021-27918](https://nvd.nist.gov/vuln/detail/CVE-2021-27918) * [CVE-2020-28367](https://nvd.nist.gov/vuln/detail/CVE-2020-28367) * [CVE-2020-28366](https://nvd.nist.gov/vuln/detail/CVE-2020-28366) * [CVE-2020-28362](https://nvd.nist.gov/vuln/detail/CVE-2020-28362) * [CVE-2020-16845](https://nvd.nist.gov/vuln/detail/CVE-2020-16845) |
| **N/A** | **Security fixes for `cert-manager-webhook`.**  This addresses the following vulnerabilities:  * [CVE-2023-45287](https://nvd.nist.gov/vuln/detail/CVE-2023-45287) * [CVE-2023-45285](https://nvd.nist.gov/vuln/detail/CVE-2023-45285) * [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) * [CVE-2023-39325](https://nvd.nist.gov/vuln/detail/CVE-2023-39325) * [CVE-2023-39323](https://nvd.nist.gov/vuln/detail/CVE-2023-39323) * [CVE-2023-29405](https://nvd.nist.gov/vuln/detail/CVE-2023-29405) * [CVE-2023-29404](https://nvd.nist.gov/vuln/detail/CVE-2023-29404) * [CVE-2023-29403](https://nvd.nist.gov/vuln/detail/CVE-2023-29403) * [CVE-2023-29402](https://nvd.nist.gov/vuln/detail/CVE-2023-29402) * [CVE-2023-29400](https://nvd.nist.gov/vuln/detail/CVE-2023-29400) * [CVE-2023-24540](https://nvd.nist.gov/vuln/detail/CVE-2023-24540) * [CVE-2023-24539](https://nvd.nist.gov/vuln/detail/CVE-2023-24539) * [CVE-2023-24538](https://nvd.nist.gov/vuln/detail/CVE-2023-24538) * [CVE-2023-24537](https://nvd.nist.gov/vuln/detail/CVE-2023-24537) * [CVE-2023-24536](https://nvd.nist.gov/vuln/detail/CVE-2023-24536) * [CVE-2023-24534](https://nvd.nist.gov/vuln/detail/CVE-2023-24534) * [CVE-2022-41725](https://nvd.nist.gov/vuln/detail/CVE-2022-41725) * [CVE-2022-41724](https://nvd.nist.gov/vuln/detail/CVE-2022-41724) * [CVE-2022-41723](https://nvd.nist.gov/vuln/detail/CVE-2022-41723) * [CVE-2022-41715](https://nvd.nist.gov/vuln/detail/CVE-2022-41715) * [CVE-2022-32189](https://nvd.nist.gov/vuln/detail/CVE-2022-32189) * [CVE-2022-30635](https://nvd.nist.gov/vuln/detail/CVE-2022-30635) * [CVE-2022-30633](https://nvd.nist.gov/vuln/detail/CVE-2022-30633) * [CVE-2022-30632](https://nvd.nist.gov/vuln/detail/CVE-2022-30632) * [CVE-2022-30631](https://nvd.nist.gov/vuln/detail/CVE-2022-30631) * [CVE-2022-30630](https://nvd.nist.gov/vuln/detail/CVE-2022-30630) * [CVE-2022-30580](https://nvd.nist.gov/vuln/detail/CVE-2022-30580) * [CVE-2022-2880](https://nvd.nist.gov/vuln/detail/CVE-2022-2880) * [CVE-2022-2879](https://nvd.nist.gov/vuln/detail/CVE-2022-2879) * [CVE-2022-28327](https://nvd.nist.gov/vuln/detail/CVE-2022-28327) * [CVE-2022-28131](https://nvd.nist.gov/vuln/detail/CVE-2022-28131) * [CVE-2022-27664](https://nvd.nist.gov/vuln/detail/CVE-2022-27664) * [CVE-2022-24921](https://nvd.nist.gov/vuln/detail/CVE-2022-24921) * [CVE-2022-24675](https://nvd.nist.gov/vuln/detail/CVE-2022-24675) * [CVE-2022-23806](https://nvd.nist.gov/vuln/detail/CVE-2022-23806) * [CVE-2022-23773](https://nvd.nist.gov/vuln/detail/CVE-2022-23773) * [CVE-2022-23772](https://nvd.nist.gov/vuln/detail/CVE-2022-23772) * [CVE-2021-44716](https://nvd.nist.gov/vuln/detail/CVE-2021-44716) * [CVE-2021-41772](https://nvd.nist.gov/vuln/detail/CVE-2021-41772) * [CVE-2021-41771](https://nvd.nist.gov/vuln/detail/CVE-2021-41771) * [CVE-2021-39293](https://nvd.nist.gov/vuln/detail/CVE-2021-39293) * [CVE-2021-38297](https://nvd.nist.gov/vuln/detail/CVE-2021-38297) * [CVE-2021-33198](https://nvd.nist.gov/vuln/detail/CVE-2021-33198) * [CVE-2021-33196](https://nvd.nist.gov/vuln/detail/CVE-2021-33196) * [CVE-2021-33195](https://nvd.nist.gov/vuln/detail/CVE-2021-33195) * [CVE-2021-33194](https://nvd.nist.gov/vuln/detail/CVE-2021-33194) * [CVE-2021-29923](https://nvd.nist.gov/vuln/detail/CVE-2021-29923) * [CVE-2021-27918](https://nvd.nist.gov/vuln/detail/CVE-2021-27918) * [CVE-2020-28367](https://nvd.nist.gov/vuln/detail/CVE-2020-28367) * [CVE-2020-28366](https://nvd.nist.gov/vuln/detail/CVE-2020-28366) * [CVE-2020-28362](https://nvd.nist.gov/vuln/detail/CVE-2020-28362) * [CVE-2020-16845](https://nvd.nist.gov/vuln/detail/CVE-2020-16845) |
| **N/A** | **Security fixes for `vault`.**  This addresses the following vulnerability:  * [CVE-2025-0377](https://nvd.nist.gov/vuln/detail/CVE-2025-0377) |

### Security

**Fixed since last minor release**

| Bug ID | Description |
| --- | --- |
| **391923260** | **Security fixes for `apigee-watcher`.** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141))  This addresses the following vulnerabilities:  * [CVE-2024-24789](https://nvd.nist.gov/vuln/detail/CVE-2024-24789) * [CVE-2024-45337](https://nvd.nist.gov/vuln/detail/CVE-2024-45337) * [CVE-2024-45338](https://nvd.nist.gov/vuln/detail/CVE-2024-45338) * [CVE-2024-24790](https://nvd.nist.gov/vuln/detail/CVE-2024-24790) * [CVE-2022-23635](https://nvd.nist.gov/vuln/detail/CVE-2022-23635) * [CVE-2022-31045](https://nvd.nist.gov/vuln/detail/CVE-2022-31045) * [CVE-2021-39156](https://nvd.nist.gov/vuln/detail/CVE-2021-39156) * [CVE-2021-39155](https://nvd.nist.gov/vuln/detail/CVE-2021-39155) * [CVE-2019-14993](https://nvd.nist.gov/vuln/detail/CVE-2019-14993) |
| **391923260** | **Security fixes for `apigee-udca`.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142))  This addresses the following vulnerabilities:  * [CVE-2025-27788](https://nvd.nist.gov/vuln/detail/CVE-2025-27788) * [CVE-2025-22869](https://nvd.nist.gov/vuln/detail/CVE-2025-22869) * [CVE-2025-22868](https://nvd.nist.gov/vuln/detail/CVE-2025-22868) * [CVE-2024-45337](https://nvd.nist.gov/vuln/detail/CVE-2024-45337) * [CVE-2024-34158](https://nvd.nist.gov/vuln/detail/CVE-CVE-2024-34158) * [CVE-2024-34156](https://nvd.nist.gov/vuln/detail/CVE-CVE-2024-34156) * [CVE-2023-6481](https://nvd.nist.gov/vuln/detail/CVE-2023-6481) |
| **385394193**, **383850393**, **383778273** | **Security fixes for `apigee-cassandra-backup-utility`, `apigee-cassandra-client`, and `apigee-hybrid-cassandra`.** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141))  This addresses the following vulnerabilities:  * [CVE-2024-0727](https://nvd.nist.gov/vuln/detail/CVE-2024-0727) * [CVE-2023-5678](https://nvd.nist.gov/vuln/detail/CVE-2023-5678) * [CVE-2022-3715](https://nvd.nist.gov/vuln/detail/CVE-2022-3715) |
| **385394193**, **383850393**, **383778273** | **Security fixes for `apigee-cassandra-backup-utility`, `apigee-cassandra-client`, and `apigee-hybrid-cassandra`.** (Fixed in [v1.13.3](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1133))  This addresses the following vulnerabilities:  * [CVE-2022-3715](https://nvd.nist.gov/vuln/detail/CVE-2022-3715) * [CVE-2024-0727](https://nvd.nist.gov/vuln/detail/CVE-2024-0727) * [CVE-2023-5678](https://nvd.nist.gov/vuln/detail/CVE-2023-5678) |
| **383113773, 382967738** | **Fixed a vulnerability in PythonScript policy.** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141)) |
| **365178914** | **Security fixes for `apigee-cassandra-backup-utility` and `apigee-hybrid-cassandra`.** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141))  This addresses the following vulnerability:  * [CVE-2023-37920](https://nvd.nist.gov/vuln/detail/CVE-2023-37920) |
| **N/A** | **Security fixes for `apigee-watcher`.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142))  This addresses the following vulnerabilities:  * [CVE-2025-22869](https://nvd.nist.gov/vuln/detail/CVE-2025-22869) * [CVE-2025-22868](https://nvd.nist.gov/vuln/detail/CVE-2025-22868) |
| **N/A** | **Security fixes for `apigee-udca`.** (Fixed in [v1.13.3](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1133))  This addresses the following vulnerability:  * [CVE-2024-24790](https://nvd.nist.gov/vuln/detail/CVE-2024-24790) |
| **N/A** | **Security fixes for `apigee-stackdriver-logging-agent`.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142))  This addresses the following vulnerabilities:  * [CVE-2025-24928](https://nvd.nist.gov/vuln/detail/CVE-2025-24928) * [CVE-2025-24855](https://nvd.nist.gov/vuln/detail/CVE-2025-24855) * [CVE-2025-0306](https://nvd.nist.gov/vuln/detail/CVE-2025-0306) * [CVE-2024-56171](https://nvd.nist.gov/vuln/detail/CVE-2024-56171) * [CVE-2024-55549](https://nvd.nist.gov/vuln/detail/CVE-2024-55549) |
| **N/A** | **Security fixes for `apigee-redis`.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142))  This addresses the following vulnerabilities:  * [CVE-2025-22869](https://nvd.nist.gov/vuln/detail/CVE-2025-22869) * [CVE-2024-56171](https://nvd.nist.gov/vuln/detail/CVE-2024-56171) * [CVE-2024-24791](https://nvd.nist.gov/vuln/detail/CVE-2024-24791) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142))  This addresses the following vulnerability:  * [CVE-2025-22868](https://nvd.nist.gov/vuln/detail/CVE-2025-22868) |
| **N/A** | **Security fixes for `apigee-prometheus-adapter`.** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141))  This addresses the following vulnerabilities:  * [CVE-2024-45338](https://nvd.nist.gov/vuln/detail/CVE-2024-45338) * [CVE-2024-45337](https://nvd.nist.gov/vuln/detail/CVE-2024-45337) |
| **N/A** | **Security fixes for `apigee-operators`.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142))  This addresses the following vulnerabilities:  * [CVE-2025-22869](https://nvd.nist.gov/vuln/detail/CVE-2025-22869) * [CVE-2025-22868](https://nvd.nist.gov/vuln/detail/CVE-2025-22868) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142))  This addresses the following vulnerabilities:  * [CVE-2025-29786](https://nvd.nist.gov/vuln/detail/CVE-2025-29786) * [CVE-2025-22869](https://nvd.nist.gov/vuln/detail/CVE-2025-22869) * [CVE-2025-22868](https://nvd.nist.gov/vuln/detail/CVE-2025-22868) |
| **N/A** | **Security fixes for `apigee-open-telemetry-collector`.** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141))  This addresses the following vulnerability:  * [CVE-2024-45338](https://nvd.nist.gov/vuln/detail/CVE-2024-45338) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142))  This addresses the following vulnerability:  * [CVE-2025-21587](https://nvd.nist.gov/vuln/detail/CVE-2025-21587) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141))  This addresses the following vulnerabilities:  * [CVE-2025-24970](https://nvd.nist.gov/vuln/detail/CVE-2025-24970) * [CVE-2024-47535](https://nvd.nist.gov/vuln/detail/CVE-2024-47535) |
| **N/A** | **Security fixes for `apigee-mint-task-scheduler`.** (Fixed in [v1.13.3](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1133))  This addresses the following vulnerability:  * [CVE-2024-47535](https://nvd.nist.gov/vuln/detail/CVE-2024-47535) |
| **N/A** | **Security fixes for `apigee-kube-rbac-proxy`.** (Fixed in [v1.13.3](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1133))  This addresses the following vulnerabilities:  * [CVE-2024-24790](https://nvd.nist.gov/vuln/detail/CVE-2024-24790) * [CVE-2019-9192](https://nvd.nist.gov/vuln/detail/CVE-2019-9192) * [CVE-2019-1010023](https://nvd.nist.gov/vuln/detail/CVE-2019-1010023) * [CVE-2019-1010022](https://nvd.nist.gov/vuln/detail/CVE-2019-1010022) * [CVE-2018-20796](https://nvd.nist.gov/vuln/detail/CVE-2018-20796) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142))  This addresses the following vulnerability:  * [CVE-2025-23015](https://nvd.nist.gov/vuln/detail/CVE-2025-23015) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141))  This addresses the following vulnerability:  * [CVE-2023-37920](https://nvd.nist.gov/vuln/detail/CVE-2023-37920) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra`.** (Fixed in [v1.13.3](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1133))  This addresses the following vulnerability:  * [CVE-2024-9287](https://nvd.nist.gov/vuln/detail/CVE-2024-9287) |
| **N/A** | **Security fixes for `apigee-hybrid-cassandra-client`.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142))  This addresses the following vulnerability:  * [CVE-2025-22868](https://nvd.nist.gov/vuln/detail/CVE-2025-22868) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.** (Fixed in [v1.14.2](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1142))  This addresses the following vulnerabilities:  * [CVE-2025-1094](https://nvd.nist.gov/vuln/detail/CVE-2025-1094) * [CVE-2025-0395](https://nvd.nist.gov/vuln/detail/CVE-2025-0395) |
| **N/A** | **Security fixes for `apigee-fluent-bit`.** (Fixed in [v1.13.3](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1133))  This addresses the following vulnerability:  * [CVE-2024-10979](https://nvd.nist.gov/vuln/detail/CVE-2024-10979) |
| **N/A** | **Security fixes for `apigee-asm-istiod`.** (Fixed in [v1.14.1](https://cloud.google.com/apigee/docs/hybrid/release-notes#hybrid_v1141))  This addresses the following vulnerability:  * [CVE-2024-45338](https://nvd.nist.gov/vuln/detail/CVE-2024-45338) |

---
## 2025-05-29

### Announcement

On May 29, 2025 we announced the shutdown schedule for the Apigee Classic UI.

### Deprecated

The Apigee Classic UI will be shutdown as of August 29, 2025.

This is the final phase of moving Apigee to the Google Cloud console. Apigee in the Google Cloud console gives you the ability to manage all of your Apigee functionality in one place.

To prepare for the shutdown of the Apigee Classic UI, familiarize yourself with the new Apigee UI in Google Cloud console by reviewing [UI overview](https://cloud.google.com/apigee/docs/api-platform/fundamentals/ui-overview).

See [Apigee Classic UI shutdown](https://cloud.google.com/apigee/docs/deprecations/apigee-classic-ui) for details on shutdown dates and exception request.

---
