# Apigee X

## 2026-12-10

### Announcement

On December 10, 2026, we released an updated version of Apigee (1-18-0-apigee-12).

**Note:** Rollouts of this release began today and can take four or more business
days to complete across all Google Cloud zones. Your instances might not have
the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **592636106** | **Security fix for Apigee.** Upgraded the Eclipse Temurin 21 JRE in the Apigee runtime images to address [CVE-2026-114939](https://nvd.nist.gov/vuln/detail/CVE-2026-114939) and [CVE-2026-114940](https://nvd.nist.gov/vuln/detail/CVE-2026-114940). |
| **586574422** | **Security fix for Apigee.** Cache entries in the legacy `SealedObject` format are now deserialized through the deserialization gadget filter; an entry that carries a known deserialization gadget is treated as a cache miss instead of being instantiated. |
| **592889329** | **Security fix for Apigee.** Fixed a hash-collision algorithmic complexity denial-of-service vulnerability in the XML parser string cache. |
| **592890406** | **Security fix for Apigee.** Bounded wildcard backtracking in text and path pattern matching to prevent CPU exhaustion. Wildcard loops now stop at end-of-input rather than at an embedded NUL character, so inputs that contain NUL characters match and capture across them instead of truncating or false-matching at the first NUL. |
| **594437313, 593006912** | **Security fix for Apigee.** Upgraded the ingress gateway to patch security vulnerabilities. |
| **592837233** | **Security fix for Apigee.** The Apigee runtime, synchronizer, MART, Mint task scheduler, Cassandra client, and Redis images now record the `ca-certificates` package version that they ship (`20250419~deb12u2`), which includes the fix for [CVE-2026-111943](https://nvd.nist.gov/vuln/detail/CVE-2026-111943). Image scanners previously reported this CVE against the stale package record. |
| **N/A** | **Security fix for Apigee infrastructure.** |

### Fixed

| Bug ID | Description |
| --- | --- |
| **591326197** | Semantic Governance traces now include the `sgp.user_intent_matching` and `sgp.constraints_applied` attributes, and verdict log entries include `userIntentMatching` and `constraintsApplied`, matching the `user_intent_matching` and `constraints_applied` metric labels. |
| **562737183** | With OTel span semantics, each pass of an SSE EventFlow now emits a `gcp.apigee.event_flow.response` span, and the spans of the policies that run in the pass are its children. Traces with legacy span semantics are unchanged. |
| **579031711** | The Message Processor can now offer the post-quantum key exchange `X25519MLKEM768` on outbound TLS 1.3 connections to targets and syslog servers, and falls back to a classical TLS provider when a target rejects it. This is off by default. Set the Message Processor property `HTTPClient.outbound.tls.pqc.enabled=true` to enable it, or set the target connection property `allow.pqc.key.exchange=false` to turn it off for an endpoint. `HTTPClient.tls.pqc.fallback.ttl.seconds` (default 3600) sets how long a target that fell back stays on the classical provider. The `actualTargetTlsKeyExchange` flow variable reports the negotiated key exchange. |
| **564862017** | The `<LoadBalancer>` element of an `<HTTPTargetConnection>` now accepts an optional `<Path>` prefix on each `<Server>`, which is prepended to the outbound request URI for that target server, so you can load balance and fail over across backends that differ by URL path without creating separate TargetEndpoints. The selected server's prefix is exposed in the `loadbalancing.pathprefix` flow variable. |
| **593111113** | Fixed an issue where legacy MCP proxies on multi-hostname environment groups failed with HTTP 500 on tool-level OAuth Protected Resource Metadata requests. |
| **164446346** | Debug sessions now mask request headers in the target request details when the debug mask names a header in a different letter case than the request. |
| **586976123** | A verified token without a principal claim now returns `401 InvalidToken` instead of `500 AuthManagerInternalError`. |
| **586976516** | A LoadBalancer TargetEndpoint whose retry fails with a non-health-check error now returns a fault instead of hanging until the timeout. |
| **573649282** | Added the property `HTTPClient.netty.all.outbound` (default false). When true, all outbound HTTP requests, not only those to HTTP/2 targets, are sent using the Netty client. |
| **587431996** | LookupCache now sets `lookupcache.{policy_name}.cachehit` to false and clears `lookupcache.{policy_name}.cachekey` on a run that does not hit when the same policy already ran in the request, for example on an earlier event of an EventFlow. |
| **548763108** | In Apigee hybrid, the synchronizer now evaluates every Message Processor contract, signal, and DEK poll in dry-run mode, logging rate-limited warnings for missing or mismatched tenant client certificates without rejecting any request. The Message Processor does not present its workload client certificate to the synchronizer by default; set `conf_com.apigee.sync.client.tls.enabled=true` in `runtime.cwcAppend` to opt in, or `conf_sync.com.apigee.sync.auth.enforcement.phase=OFF` in `synchronizer.cwcAppend` to turn off the dry-run evaluation. |
| **591190905** | Apigee Java components, including the synchronizer, MART, and the runtime, now start with `-XX:+ExitOnOutOfMemoryError` by default, so Kubernetes restarts pods cleanly on a JVM out-of-memory error. Set `conf_system_exitOnOutOfMemoryError=false` to opt out. |
| **593135240** | gRPC probe handlers in component overrides are now applied instead of being ignored. |
| **589954878** | Fixed an issue where an environment or organization could stay in the releasing state after its service account keys were moved to a SecretProviderClass during an upgrade. |
| **582604902** | Cassandra non-CSI backup and restore now close all CQL, Cloud Storage, SSH, and Jolokia client connections after use, and a backup or restore request that arrives while another operation is active is rejected before any client sessions are opened. |
| **N/A** | Updates to infrastructure and libraries. |

---
## 2026-12-08

### Announcement

**Apigee Emulator**

### Apigee Emulator v2.0.4

On December 8, 2026, we released Apigee Emulator version 2.0.4.

This release upgrades the embedded Apache Cassandra from `4.0.19` to `5.0.7`
and addresses 31 container security vulnerabilities across the embedded Go
standard library, Jackson, SnakeYAML, Logback, and Google Guava.

The emulator image is available at
[Artifact Registry](https://console.cloud.google.com/artifacts/docker/apigee-release/us/gcr.io/hybrid%2Fapigee-emulator).

To upgrade, update the emulator version in your Cloud Code for VS Code settings
to `2.0.4`. See
[Manage the Apigee Emulator](https://docs.cloud.google.com/apigee/docs/api-platform/local-development/vscode/manage-apigee-emulator#choose_the_emulator_version)
for details.

**Note:** Emulator versions 2.0.3 and earlier can't read emulator data written by
version 2.0.4, and they fail to start on a volume that version 2.0.4 used. To go
back to an earlier version, first remove the emulator's Cassandra data volume
(mounted at `/opt/apigee/apigee-cassandra`), or start the earlier version on a
fresh volume.

### Feature

**Apigee Emulator**

#### Changed in this release

* Upgraded the embedded Apache Cassandra to `5.0.7` (from `4.0.19`).
* Cassandra inside the emulator now runs on Java 17 (Eclipse Temurin) instead
  of Java 8. The emulator process itself is unchanged and still runs on
  Java 21.

**Note:** The container memory requirement is unchanged. The emulator container
needs at least 3.5 GB of memory.

### Security

**Apigee Emulator**

#### Security

This release addresses 31 container security vulnerabilities across the embedded
Go standard library, Jackson, SnakeYAML, Logback, and Google Guava:

| CVE / Advisory | Component |
| --- | --- |
| [CVE-2026-97033](https://nvd.nist.gov/vuln/detail/CVE-2026-97033) | Go standard library |
| [CVE-2026-97034](https://nvd.nist.gov/vuln/detail/CVE-2026-97034) | Go standard library |
| [CVE-2026-97035](https://nvd.nist.gov/vuln/detail/CVE-2026-97035) | Go standard library |
| [CVE-2026-97036](https://nvd.nist.gov/vuln/detail/CVE-2026-97036) | Go standard library |
| [CVE-2026-97037](https://nvd.nist.gov/vuln/detail/CVE-2026-97037) | Go standard library |
| [CVE-2026-97038](https://nvd.nist.gov/vuln/detail/CVE-2026-97038) | Go standard library |
| [CVE-2026-97039](https://nvd.nist.gov/vuln/detail/CVE-2026-97039) | Go standard library |
| [CVE-2026-97040](https://nvd.nist.gov/vuln/detail/CVE-2026-97040) | Go standard library |
| [CVE-2026-97041](https://nvd.nist.gov/vuln/detail/CVE-2026-97041) | Go standard library |
| [CVE-2026-97042](https://nvd.nist.gov/vuln/detail/CVE-2026-97042) | Go standard library |
| [CVE-2026-97043](https://nvd.nist.gov/vuln/detail/CVE-2026-97043) | Go standard library |
| [CVE-2026-97054](https://nvd.nist.gov/vuln/detail/CVE-2026-97054) | Go standard library |
| [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) | Jackson (`jackson-core` / `jackson-databind`) |
| [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) | Jackson (`jackson-core` / `jackson-databind`) |
| [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) | Jackson (`jackson-core` / `jackson-databind`) |
| [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) | Jackson (`jackson-core` / `jackson-databind`) |
| [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) | Jackson (`jackson-core` / `jackson-databind`) |
| [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) | Jackson (`jackson-core` / `jackson-databind`) |
| [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) | Jackson (`jackson-core` / `jackson-databind`) |
| [CVE-2022-1471](https://nvd.nist.gov/vuln/detail/CVE-2022-1471) | SnakeYAML |
| [CVE-2022-25857](https://nvd.nist.gov/vuln/detail/CVE-2022-25857) | SnakeYAML |
| [CVE-2022-38749](https://nvd.nist.gov/vuln/detail/CVE-2022-38749) | SnakeYAML |
| [CVE-2022-38750](https://nvd.nist.gov/vuln/detail/CVE-2022-38750) | SnakeYAML |
| [CVE-2022-38751](https://nvd.nist.gov/vuln/detail/CVE-2022-38751) | SnakeYAML |
| [CVE-2022-38752](https://nvd.nist.gov/vuln/detail/CVE-2022-38752) | SnakeYAML |
| [CVE-2022-41854](https://nvd.nist.gov/vuln/detail/CVE-2022-41854) | SnakeYAML |
| [CVE-2023-6378](https://nvd.nist.gov/vuln/detail/CVE-2023-6378) | Logback |
| [CVE-2024-12798](https://nvd.nist.gov/vuln/detail/CVE-2024-12798) | Logback |
| [CVE-2024-12801](https://nvd.nist.gov/vuln/detail/CVE-2024-12801) | Logback |
| [CVE-2020-8908](https://nvd.nist.gov/vuln/detail/CVE-2020-8908) | Google Guava |
| [CVE-2023-2976](https://nvd.nist.gov/vuln/detail/CVE-2023-2976) | Google Guava |

**Note:** The Apigee Emulator v2.0.3 release notes previously listed seven Jackson
vulnerabilities as fixed. Version 2.0.3 didn't include those fixes. Version
2.0.4 fixes them, and they're listed in the preceding table. The v2.0.3 release
notes are now corrected.

---
## 2026-12-07

### Feature

**Expanded Model Context Protocol (MCP) tool capacity**

This change applies to Apigee X in all supported regions (not Apigee
hybrid).

MCP tool capacity per organization in Apigee X is now bounded by size
rather than the previous fixed 1,000-tool limit. Three size limits bound this
capacity: OpenAPI specification file size, MCP proxy bundle size, and
`tools/list` response size per hostname. Actual capacity varies with
OpenAPI specification shape, including parameter counts, request-body
properties, and description lengths.

You don't need to modify MCP clients. Existing deployed MCP proxies retain
their previous configuration until you deploy a new proxy revision.

For more information, see
[Limitations](https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/apigee-mcp-overview#limitations)
and [MCP in
Apigee limits](https://docs.cloud.google.com/apigee/docs/api-platform/reference/limits#mcp).

---
## 2026-12-03

### Announcement

On December 3, 2026, we released an updated version of Apigee (1-18-0-apigee-11).

**Note:** Rollouts of this release began today and can take four or more business
days to complete across all Google Cloud zones. Your instances might not have
the features and fixes available until the rollout is complete.

### Feature

**LLM API proxies**

Available in Apigee `1-18-0-apigee-11` and later, Apigee provides native support
for API proxies that front a large language model (LLM). You can apply Apigee AI
gateway, security, quota, and analytics controls to agent-to-model traffic. This
release adds the following capabilities:

* **Proxy operation mode.** Set `<ProxyOperationMode>LLM</ProxyOperationMode>` on
  the proxy bundle's `<APIProxy>` root element to identify a proxy as an LLM proxy
  and enable LLM-specific behavior. Use the optional `defaultFormat` attribute to
  format request-path faults or to set the response envelope for dynamic or custom
  target URLs. For more information, see
  [The ProxyOperationMode element](https://docs.cloud.google.com/apigee/docs/api-platform/develop/llm-proxies-overview#proxyoperationmode)
  and the
  [API proxy configuration reference](https://docs.cloud.google.com/apigee/docs/api-platform/reference/api-proxy-configuration-reference#baseconfiguration-baseconfigurationelements).
* **Provider-native response formatting.** Apigee automatically formats
  gateway-generated responses (such as policy faults, upstream errors, and custom
  messages) into the LLM provider's native format: OpenAI, Gemini, or Anthropic.
  Agents, SDKs, and frameworks can parse these responses without gateway-specific
  error handling. You can also author provider-native custom responses by adding
  the
  [`<LLMResponse>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/assign-message-policy#llmresponse)
  element to an AssignMessage policy. For more information, see
  [Format Apigee responses for an LLM proxy](https://docs.cloud.google.com/apigee/docs/api-platform/develop/create-llm-proxy#format-responses).
* **Token usage in Analytics.** An LLM proxy captures token usage from model
  responses and reports it to Apigee Analytics, so you can monitor token
  consumption across your LLM traffic.
* **Proxy creation wizard.** When you create a proxy from the **LLM** template in
  the proxy creation wizard, Apigee declares it as an LLM proxy by adding
  `<ProxyOperationMode>LLM</ProxyOperationMode>` to the bundle, in addition to
  configuring request routing and authentication for your selected provider and
  model.

This feature is generally available to all Apigee X customers. For more
information, see
[About LLM API proxies](https://docs.cloud.google.com/apigee/docs/api-platform/develop/llm-proxies-overview)
and [Create an LLM API proxy](https://docs.cloud.google.com/apigee/docs/api-platform/develop/create-llm-proxy).

### Security

| Bug ID | Description |
| --- | --- |
| **586999708** | **Security fix for Apigee.** Mitigates [CVE-2026-114938](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114938) in the Semantic Governance runtime by disabling the HotSpot Base64 intrinsic. |
| **579642568** | **Security fix for Apigee.** Hardened `<JythonURL>` Python policy deployment and child classloader confinement with bytecode verification and restricted `python:*` grants. Java callouts that run work on shared JDK pools (for example, `CompletableFuture.supplyAsync` or `parallelStream`) are evaluated against the global security policy, and creating platform threads directly or from shared-pool workers is blocked. |
| **579641399** | **Security fix for Apigee.** TLS certificate and hostname verification is now enforced in the internal HTTP client when `trustAllTLS` is false, and JWKS HTTPS fetches fail closed on TLS errors by default. |
| **585459687** | **Security fix for Apigee.** Upgraded the ingress gateway to patch security vulnerabilities. |
| **N/A** | **Security fix for Apigee infrastructure.** |

### Fixed

| Bug ID | Description |
| --- | --- |
| **565812002** | The SemanticCacheLookup and SemanticCachePopulate policies support a configurable composite `CacheKey` that isolates cache partitions across tenants, users, and models. |
| **584176622** | The Message Processor now blocks outbound HTTP from API proxies (TargetEndpoint, ServiceCallout, and the JavaScript `httpClient`) to Kubernetes-internal hostnames under `cluster.local`, including short service names that resolve through the pod's DNS search domains. |
| **585349502** | GenerateJWS and GenerateJWT no longer fail when the `AdditionalHeaders` variable is unset and `IgnoreUnresolvedVariables` is true. The token is issued without the headers that the variable would have supplied. |
| **581399859** | A WebSocket connection that carried a frame larger than 512 bytes is now closed by the gateway after both peers send a Close frame, and pending data, including the Close frame, is written to each peer before the connection is closed. |
| **489829192** | Apigee runtime queue wait-time metrics (`main_task_wait_time`, `netty_task_wait_time`, and `nio_task_wait_time`) now report 0 when fewer than 10 tasks ran in the 60-second interval, so a few heavy tasks at pod startup no longer drive autoscaling. |
| **567830531** | A remotely executed policy that modifies a binary request or response body no longer has that change silently dropped when the modified body differs from the original only in bytes that are not valid UTF-8. |
| **587374496** | TargetServer `<SSLInfo><CommonName>` validation is now enforced on forward-proxy CONNECT tunnel connections before the request is sent, and TLS tunnels where a forward proxy sends unexpected data after its CONNECT 200 response are rejected. |
| **585662384, 472237693** | The OASValidation policy now supports OpenAPI 3.1 in runtime. |
| **436647780** | Fixed a bug where `Unable to align timeouts` warning log entries with `ClassCastException` stack traces were emitted on every request that parsed a payload through a blocking output channel, such as a Java callout. Message flow was not affected. |
| **378607157** | Analytics `request_processing_latency`, `response_processing_latency`, and `total_response_time` are now reported as zero instead of negative values for streamed requests and responses, and a missing target timestamp no longer produces a very large latency. |
| **427930029** | SemanticCacheLookup no longer hangs a request when its cache does not exist; the request continues to the target as on a cache miss. |
| **544820285** | Added the Message Processor property `proxy.operation.mode.processing.enabled` (default true); set it to false to disable LLM and MCP `ProxyOperationMode` handling. |
| **567966477** | The Semantic Governance runtime now reports per-policy dry-run evaluations to the `aiplatform.googleapis.com/semantic_governance/evaluation_count` metric with the boolean `policy_dry_run=true` label. The `final_verdict` values `DROPPED` and `FAILED` mark samples the dry-run pool never evaluated and evaluations that reached no verdict. |
| **434379645** | HTTP `User-Agent` values longer than 256 characters are truncated before analytics User-Agent parsing, preventing high Message Processor CPU utilization from regex backtracking. |
| **546595182** | The `x-goog-sgp-verdict` header is no longer set on streamed (server-sent events) model responses, which Semantic Governance does not evaluate. |
| **574548069** | The HTTP health monitor now uses the runtime HTTP client, for behavior consistent with runtime traffic. |
| **436041866** | Fixed an issue where runtime NIO client error logs (such as `eof unexpected` and `onConnectTimeout`) were missing `messageId` and `trackingId`. |
| **573312848** | VerifyAPIKey and VerifyAccessToken no longer fail with an internal error when a request matches an LLM operation that has no model in the API product; the `apiproduct.operation.llmTokenQuota.model` flow variable is not set in that case. |
| **586905643** | Fixed an issue where Java callouts could loop on `getContentAsStream()` reads. |
| **586922223** | ParsePayload with `Protocol=MCP` now accepts the MCP `server/discover` and `notifications/roots/list_changed` methods in addition to the methods it already accepted, so proxies with ParsePayload in PreFlow no longer reject these requests before they reach the MCP data plane. |
| **578163993** | Semantic Governance policy-sync status records are now written to the `semantic-governance-policy-status` log, and a verdict record that stopped the call (an enforced `DENY` or `ERROR`) is written at WARNING severity. |
| **578163535** | Semantic Governance verdict logs now include `messageId`, enabling correlation between enforcing and dry-run records. |
| **584406721** | Debug traces of EventFlow (SSE) proxies show the step that ends each event pass as `EventFlowPause` instead of a generated lambda class name. |
| **582789138** | EventFlow responses accept an `<ErrorEvent>` element whose text is sent as the final SSE event when the upstream fails or times out mid-stream or an EventFlow policy faults, and can send SSE keep-alives during upstream silence with `<KeepAlive interval="N">text</KeepAlive>` in `<EventFlow><Response>`; `response.event.stream.keepalive.count` reports how many were sent. EventFlow configurations are validated at deployment, and a misplaced or invalid `<KeepAlive>` element is rejected. |
| **568096524** | `check_jvm` now detects the JDK version correctly when `JAVA_TOOL_OPTIONS`, `_JAVA_OPTIONS`, or `JDK_JAVA_OPTIONS` is set, restoring the JDK 17+ launch flags and Metaspace sizing that were silently dropped. |
| **578163256** | Enforcing Semantic Governance verdict records now carry `sgpDryRunPolicyEvaluation=false`, so queries can exclude dry-run records with `NOT sgpDryRunPolicyEvaluation=true`. |
| **585134138** | SetDialogflowResponse no longer evaluates message templates in values taken from `JSONPath`, `Header`, or `Ref` elements; text such as `{variable}` in those values is returned verbatim. Templates in the `Value` element are still evaluated. |
| **582789558** | WS-Security validation reports accurate errors for a missing serial number, unresolvable references, and missing signed elements, and matches `accept_subject_cns` case-insensitively. |
| **591152099** | Fixed an issue where the `apigee-valkey-envoy-readiness` init container of the runtime pod ignored the configured image hub and URL and used a default image. |
| **443636823** | Fixed an issue where `apigee-redis-envoy` wrote unstructured INFO logs to stderr, causing them to be ingested with ERROR severity in Cloud Logging. |
| **N/A** | Updates to infrastructure and libraries. |

---
## 2026-11-17

### Announcement

On November 17, 2026, we released an updated version of Apigee (1-18-0-apigee-10).
This release is a security update that addresses the vulnerability described in
security bulletin [GCP-2026-082](https://docs.cloud.google.com/apigee/docs/security-bulletins/security-bulletins#gcp-2026-082).

**Note:** Rollouts of this release began today. Because this is a security update,
instances running an affected version are patched on an expedited schedule,
including instances with maintenance windows configured. See the security
bulletin for rollout details and for how to check your instance version.

### Security

| Bug ID | Description |
| --- | --- |
| **586658318** | **Security fix for Apigee.** Mitigates [CVE-2026-114938](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-114938) in the Apigee runtime, including customer-supplied Java code run by the JavaCallout policy. Customers don't need to change their callouts. |

**Security bulletin published: [GCP-2026-082](https://docs.cloud.google.com/apigee/docs/security-bulletins/security-bulletins#gcp-2026-082)**

---
## 2026-11-16

### Announcement

**Apigee Emulator**

### Apigee Emulator v2.0.3

On November 16, 2026, we released Apigee Emulator version 2.0.3.

This release refreshes the Apigee Emulator runtime and embedded Apache Cassandra
base image from the latest Apigee runtime baseline, upgrades Google Guava to
`33.7.2-jre`, hardens policy execution sandboxes, and addresses 15 container
security vulnerabilities in the embedded Cassandra Go standard library
health-check binary.

The emulator image is available at
[Artifact Registry](https://console.cloud.google.com/artifacts/docker/apigee-release/us/gcr.io/hybrid%2Fapigee-emulator).

To upgrade, update the emulator version in your Cloud Code for VS Code settings
to `2.0.3`. See
[Manage the Apigee Emulator](https://docs.cloud.google.com/apigee/docs/api-platform/local-development/vscode/manage-apigee-emulator#choose_the_emulator_version)
for details.

### Feature

**Apigee Emulator**

#### Changed in this release

* Refreshed the embedded Apache Cassandra (`4.0.19`) base image to pick up Go
  standard library `1.27.3` (from `1.27.0`) in the `/opt/apigee/ready`
  health-check binary.
* Upgraded Google Guava across the emulator runtime, `ConfigUtil.jar`, and
  `graphql-java` to `33.7.2-jre` (from `33.5.0-jre`), and removed shaded
  `auto-value` JARs from the emulator distribution.
* Hardened the `JavaCallout`, `Script`, `JavaScript`, and Python (`Jython`)
  policy sandboxes, and enforced strict OAuth 2.0 `redirect_uri` sub-resource
  matching and `<EnforceStrictCallbackURI>` validation on
  `GenerateAuthorizationCode` policies.
* Incorporated Apigee runtime fixes and policy enhancements through
  `1-18-0-apigee-9`, including Server-Sent Events (SSE) `EventFlow` lifecycle
  flow variables (`response.event.stream.state` and
  `response.event.stream.content.length`), `<ProxyOperationMode>MCP` proxy
  recognition, `LLMTokenQuota` semantic-cache-hit exclusion,
  `SanitizeUserPrompt` and `SanitizeModelResponse` `MA-Client-Correlation-Id`
  header forwarding, and `OASValidation` compiled specification caching.

### Security

**Apigee Emulator**

#### Security

This release addresses 15 container security vulnerabilities in the embedded Go
standard library:

| CVE / Advisory | Component |
| --- | --- |
| [CVE-2026-56857](https://nvd.nist.gov/vuln/detail/CVE-2026-56857) | Go standard library |
| [CVE-2026-56866](https://nvd.nist.gov/vuln/detail/CVE-2026-56866) | Go standard library |
| [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) | Go standard library |
| [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) | Go standard library |
| [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) | Go standard library |
| [CVE-2026-78667](https://nvd.nist.gov/vuln/detail/CVE-2026-78667) | Go standard library |
| [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) | Go standard library |
| [CVE-2026-94439](https://nvd.nist.gov/vuln/detail/CVE-2026-94439) | Go standard library |
| [CVE-2026-94440](https://nvd.nist.gov/vuln/detail/CVE-2026-94440) | Go standard library |
| [CVE-2026-94444](https://nvd.nist.gov/vuln/detail/CVE-2026-94444) | Go standard library |
| [CVE-2026-94447](https://nvd.nist.gov/vuln/detail/CVE-2026-94447) | Go standard library |
| [CVE-2026-94448](https://nvd.nist.gov/vuln/detail/CVE-2026-94448) | Go standard library |
| [CVE-2026-97030](https://nvd.nist.gov/vuln/detail/CVE-2026-97030) | Go standard library |
| [CVE-2026-97031](https://nvd.nist.gov/vuln/detail/CVE-2026-97031) | Go standard library |
| [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) | Go standard library |

---
## 2026-11-13

### Announcement

On November 13, 2026, we released an updated version of Apigee (1-18-0-apigee-9).

**Note:** Rollouts of this release began today and can take four or more business
days to complete across all Google Cloud zones. Your instances might not have
the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **579640924** | **Security fix for Apigee.** Hardened the JavaCallout, Script, and JavaScript policy sandboxes. |
| **579642864** | **Security fix for Apigee.** Fixed an OAuth 2.0 `redirect_uri` validation bypass in non-strict sub-resource matching and enforced `<EnforceStrictCallbackURI>` on GenerateAuthorizationCode policies. |
| **579642568** | **Security fix for Apigee.** Fixed a Jython sandbox escape where user-supplied `<JythonURL>` JARs defining `org.python.core.PyReflected` classes received the unrestricted `pythonns:` protection domain. |
| **582347995, 577964152** | **Security fix for Apigee.** Upgraded the ingress gateway to patch security vulnerabilities. |
| **N/A** | **Security fix for Apigee infrastructure.** |

### Fixed

| Bug ID | Description |
| --- | --- |
| **582789138** | Added the `response.event.stream.state` and `response.event.stream.content.length` flow variables on SSE EventFlow responses, readable in PostClientFlow so a MessageLogging step can distinguish COMPLETE, UPSTREAM\_ABORT, DOWNSTREAM\_ABORT, and TIMEOUT terminations and log bytes sent. Use with `response.event.processed.count` for the per-stream event count. |
| **582791025** | WS-Security signing with SignatureConfirmation values no longer duplicates or fails, and signed confirmations and other signed elements now validate. |
| **582790275** | WS-Security signature validation with `max_lifetime` no longer rejects every document. |
| **582790249** | Debug traces no longer drop the Execution entry of a policy that fails with an exception that has no message. |
| **582790971** | Debug sessions no longer show unmasked payloads, query parameters, headers, or flow variables when another session or a masking error intervenes. |
| **582790557** | Management API paths now match registered base paths on whole path segments only; for example, `/optimizer` no longer routes to the `/o` resource. |
| **583643203** | The SanitizeUserPrompt and SanitizeModelResponse policies now forward the `MA-Client-Correlation-Id` header to Model Armor. |
| **579213551** | Fixed Message Processor memory leaks during proxy deployment and environment reload. Compiled OASValidation specifications are shared by content hash, and resources of superseded or failed environment loads are released. |
| **583672651** | Fixed a connection count leak in the runtime HTTP server on management ports (for example, 8843) that could inflate the autoscaling metric and pin runtime replicas at the maximum, exhausting cluster CPU. |
| **568062600** | Semantic Governance traces now record the LLM family and model of each request, including requests it skips. |
| **576448578** | Fixed an issue where streamed target responses lasting longer than the inbound connection timeout (120s) could be truncated when the proxy endpoint buffered a large request body. |
| **572000222** | Apigee distributed-trace spans on the Envoy ext\_proc path now continue the caller's inbound W3C or B3 trace context instead of starting a new trace. |
| **N/A** | Updates to infrastructure and libraries. |

---
## 2026-11-03

### Announcement

On November 3, 2026, we released an updated version of Apigee (1-18-0-apigee-8).

**Note:** Rollouts of this release began today and can take four or more business
days to complete across all Google Cloud zones. Your instances might not have
the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fix for Apigee infrastructure.** |

### Fixed

| Bug ID | Description |
| --- | --- |
| **574037227** | Added config override token `oauth_default_access_token_expiry_time_in_millis` (per-org via the deployment contract) that overrides the default OAuthV2 access token lifetime (ms) applied when a policy omits `<ExpiresIn>`. When unset, behavior is unchanged (installation default, typically 30 days). |
| **573326336** | Proxies that declare `<ProxyOperationMode>MCP` are now recognized as [MCP proxies](https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/apigee-mcp-overview) regardless of their basepath. |
| **576697209** | LLMTokenQuota no longer counts tokens for responses that SemanticCacheLookup serves from the cache, and records no ai\_llm\_response\_token\_count for them. |
| **578314600** | The Apigee Connect agent now uses HTTP/2 keepalive pings on the control-plane connection, detecting a silently dropped connection in ~80s (vs ~2h) while honoring HTTPS\_PROXY (including proxy credentials), so proxy-only clusters re-establish connectivity. |
| **N/A** | Updates to infrastructure and libraries. |

---
## 2026-11-02

### Announcement

On November 2, 2026, we released an updated version of Apigee.

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Feature

**EKM health monitoring**

You can now monitor EKM health and configure alerts for EKM-related issues using Cloud Logging. For more information, see [EKM health monitoring](https://docs.cloud.google.com/apigee/docs/api-platform/security/ekm-monitoring).

---
## 2026-10-27

### Feature

The **Apigee API Health & Availability** dashboard is now generally available in [Cloud Monitoring](https://console.cloud.google.com/monitoring/dashboards) to help you monitor the health, performance, and availability of your Apigee API proxies in real time:

* **Golden signal scorecards**: track aggregate **Traffic** (requests per
  second), **Error Rate (5xx)**, and **Latency (p95)** scorecards.
* **Status code and error trends**: visualize the **Request Rate by Status
  Code** chart over time and identify problematic APIs using the dedicated
  **5xx Error Rate by Proxy** and **4xx Error Rate by Proxy** charts.
* **Granular filtering**: filter telemetry by `project_id`, `location`, and
  `proxy_name` to troubleshoot specific regions or proxies.

For more information, see [API Monitoring](https://docs.cloud.google.com/apigee/docs/api-monitoring).

---
## 2026-10-26

### Feature

**Model Context Protocol (MCP) tool arguments are sent to the location their OpenAPI
parameter declares**

This change applies to Apigee X in all supported regions.

An MCP tool argument whose OpenAPI parameter declares `in: header` is now sent to
your backend as a request header, and one that declares `in: cookie` is sent in the
`Cookie` header. Previously both were appended to the query string.
`in: query` and `in: path` parameters are unchanged, and every parameter
still appears in the tool's `inputSchema`, so MCP clients supply arguments exactly as
before. If a backend reads one of these values from the query string, declare the parameter
`in: query` or read it from its declared location.

On a tool call that supplies at least one cookie argument, the `Cookie` header is
replaced with only the declared cookie parameters, omitting any others. Any cookie your backend
relies on must be declared as an `in: cookie` parameter.

An MCP proxy that was already deployed continues to use the previous query-string behavior
until its configuration is next regenerated. To adopt the new routing on an existing MCP proxy,
deploy a new revision of it.

For the full mapping, see
[Tool
argument placement on the backend request](https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/apigee-mcp-overview#tool-argument-placement).

### Security

**On October 24, 2026, we published a security bulletin for Apigee.**

Two vulnerabilities in PHP core
([CVE-2026-109618](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-109618)
and
[CVE-2026-109619](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-109619),
"PHP2Shell") allow an unauthenticated attacker to execute code remotely on a
server running a vulnerable PHP version. The impact is limited to Drupal-based
Apigee developer portals, which customers deploy and operate. Apigee, Apigee
Hybrid, and the Apigee integrated portal don't use PHP and aren't affected.

**Security bulletin published: [GCP-2026-072](https://docs.cloud.google.com/apigee/docs/security-bulletins/security-bulletins#gcp-2026-072)**

---
## 2026-10-22

### Announcement

On October 22, 2026, we released an updated version of Apigee (1-18-0-apigee-7).

**Note:** Rollouts of this release began today and can take four or more business
days to complete across all Google Cloud zones. Your instances might not have
the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **573663408** | **Security fix for Apigee.** Upgraded the ingress gateway to patch security vulnerabilities. |
| **N/A** | **Security fix for Apigee infrastructure.** |

### Fixed

| Bug ID | Description |
| --- | --- |
| **568535165** | Skip main\_task\_wait\_time and nio\_task\_wait\_time metrics for the first 12 Prometheus scrapes during Message Processor startup warmup. |
| **573602919** | Fix generated OpenAPI specs' servers[] to carry the Apigee envgroup hostname instead of the backend target host. |
| **562964081** | The sgpUserIntentMatchingMode verdict-log field is now always present, including on dry-run policy records, and shows the mode used for the evaluation, including when sgpUserIntentMatching isn't set (CONSTRAINTS\_AND\_INTENT, or INTENT\_ONLY when no policies match the tool call). |
| **524115876** | Fix an intermittent HTTP 400 error in the OASValidation policy's strict parameter validation that rejected valid requests. |
| **572025634** | Responses with a compressed text/event-stream body to a proxy with an EventFlow now skip EventFlow processing and pass through intact instead of returning a corrupted body. |
| **549078690** | If no SGP policy is attributed for a denial, a customer sees the generic fallback message. This fix short-circuits to show the rationale instead when no matched policy has a configured denial message. |
| **492041991** | VerifyAPIKey and VerifyAccessToken now set the apiproduct.operation.llmTokenQuota.\* flow variables only from the LLM operation(s) that matched the request; they are no longer set from unmatched LLM operations or for requests that match no LLM operation. |
| **567244615** | Semantic Governance now evaluates LLM requests it previously skipped, such as OpenAI requests whose message content is an array of parts, which can produce new denials and judge-model usage. It considers every system message rather than only the last, and a non-streaming OpenAI or an Ollama tool call whose arguments are not valid JSON is now an evaluation error. |
| **567244615** | Semantic Governance no longer evaluates a request or response with a field it cannot read when a tool call is involved. It records verdict ERROR naming the field, with status MODEL\_ERROR. The inline SemanticGovernance policy instead raises GovernedLLMResponseParseError or GovernedLLMProviderDetectionFailed (HTTP 500), in DRY\_RUN too unless continueOnError is true. It also reads every text part of a Gemini system instruction and Gemini tool parameters given as parametersJsonSchema, and no longer loses the rest of a Claude or Gemini request when one field has an unexpected shape. |
| **560272924** | Added continuous-scan bidirectional gRPC streaming support for the SanitizeModelResponse policy over Server-Sent Events (SSE) streams, preserving native LLM provider SSE JSON envelopes and event framing. |
| **555332621** | Model Armor policies now honor HTTPClient.managementplane.skip.proxy: with it set, Model Armor callouts bypass the forward proxy like other googleapis traffic. Streaming (ContinuousScan) Model Armor traffic uses the forward proxy. |
| **158204922** | VerifyJWT now rejects a JWT whose header contains "b64":false, with fault steps.jwt.InvalidToken, as RFC 7797 section 7 requires. Previously, such a token could be accepted if KnownHeaders listed b64, IgnoreCriticalHeaders was true, or the header had no crit. |
| **158204922** | GenerateJWS supports RFC 7797 unencoded payloads. GenerateJWS now raises MissingPayload, InvalidPayload or FailedToResolveVariable for payload errors, where it previously raised GenerationFailed. KnownHeaders and CriticalHeaders in the JWS and JWT policies accept names separated by whitespace, such as one per line. A b64 header supplied through AdditionalHeaders is now rejected, with steps.jws.InvalidNameForAdditionalHeader for GenerateJWS and steps.jwt.InvalidNameForAdditionalHeader for GenerateJWT. A proxy that set b64 through an AdditionalHeaders variable produced an RFC 7797 JWS before this change, and must move to UnencodedPayload, with DetachContent for the detached form. |
| **158204922** | VerifyJWS verifies RFC 7797 unencoded-payload JWS (b64:false), attached or detached. b64 in crit no longer needs a KnownHeaders entry. VerifyJWS rejects b64:false unless crit lists b64, with the new fault steps.jws.UnencodedPayloadNotCritical; IgnoreCriticalHeaders does not change that. DecodeJWS reports the raw payload of such a JWS. |
| **559228730** | ext\_proc: ImmediateResponse now carries any Content-Type (raw body bytes + preserved Content-Type); replies too large to buffer use StreamedImmediateResponse. |
| **544751120** | Semantic Governance Policies marked as dry run are now evaluated and logged without blocking the request. Each dry-run policy adds a second judge evaluation per tool-calling response, whose tokens are billed. Dry-run verdicts are written to the semantic-governance-policy log as separate records flagged sgpDryRunPolicyEvaluation=true; queries that count verdicts should add sgpDryRunPolicyEvaluation != true to exclude them. |
| **554114419** | Fixed: an AssignMessage/HTTPModifier/RaiseFault policy that creates a new request (createNew="true") in an HTTP/2 flow can now set the :path and :authority pseudo-headers instead of failing with an invalid-header error. |
| **567812025** | FILESYSTEM persistence mode makes the synchronizer skip Cassandra entirely (no connections, reads, writes, or datastore health probes). |
| **559009293** | Fixed elevated OAuth latency and Cassandra read load for AppGroup apps, including access token verification and token and authorization-code generation, by caching AppGroup lookups in the message processor runtime, matching Developer behavior. |
| **568860869** | Fixed `RegularExpressionProtection` patterns of the form `"...."` whose middle section contains regular expression syntax (for example, `".?Exception in thread."` or `"(?i).<script.>.*"`) being matched as literal text instead of as regular expressions. Such patterns now raise `steps.regexprotection.ThreatDetected` for all matching input. |
| **564945600** | Enhance VerifyAPIKey policy to better handle leading spaces. |
| **502231886** | Fixed the default source templates for SanitizeUserPrompt and SanitizeModelResponse so a policy that omits the source element extracts content correctly when IgnoreUnresolvedVariables is false. |
| **562964081** | Semantic Governance now honors the `sgpUserIntentMatching` `AuthzExtension` metadata key (`ENABLED` or `DISABLED`) to toggle user-intent matching in policy evaluation; `DISABLED` evaluates against constraints only. |
| **565004219** | Fixed Semantic Governance Policy skipping evaluation for Anthropic requests that send `system` as a content-block array (the form ADK and LiteLlm emit). Affected agents are now evaluated, which may produce new denials and new judge-model usage on the consumer project. |
| **527517087** | SGP policy logs written to your project now identify their originating region. resource.type changes from "global" to "generic\_node" and the region appears in resource.labels.location. Anything selecting these entries by resource.type="global" must be updated -- including log-based metrics, sinks, exclusion filters and alerts, which stop matching silently rather than erroring. |
| **575439485** | JavaCallout policies that run remotely (per-contract offload) can now pass every value type allowed by the GCP-2025-023 setVariable restriction between policies (collections, maps, arrays, primitive wrappers including Character, Date, BigDecimal, UUID, java.time, atomics, JDK enums, Optional), with their types preserved, instead of failing with steps.remotepolicy.NonSerializableVariable. |
| **575439485** | Remotely executed (per-contract offload) JavaCallout policies with continueOnError="true" now continue the flow when the callout faults, instead of returning HTTP 500. |
| **567244901** | In enforce mode, Semantic Governance now blocks a tool call when the governance check cannot be completed, instead of letting it through. |
| **573622417** | Fixed an issue where istio-ingressgateway forwarded the x-envoy-decorator-operation header to upstream runtime and target backends. |
| **571679067** | removes old version of ApigeeTelemetry CRD. |
| **571378258** | The Apigee Redis container is now built from the Valkey engine (BSD-3-Clause, Linux Foundation) at version 8.1.10. Wire protocol is unchanged (RESP2) and the redis-server/redis-cli binary names are preserved. |
| **N/A** | Updates to infrastructure and libraries. |

---
## 2026-10-21

### Announcement

**Apigee Emulator**

### Apigee Emulator v2.0.2

On October 21, 2026, we released Apigee Emulator version 2.0.2.

This release upgrades the Apigee Emulator runtime to Java 21 (Eclipse Temurin
JRE 21) to align local proxy development and policy execution with the
production Apigee runtime, while keeping the embedded Apache Cassandra
datastore pinned to Java 8. It also addresses 46 security vulnerabilities across
Netty, Jackson, Apache Log4j, BouncyCastle, Apache CXF, Eclipse Jetty, and the
embedded Cassandra Go standard library health-check binary.

The emulator image is available at
[Artifact Registry](https://console.cloud.google.com/artifacts/docker/apigee-release/us/gcr.io/hybrid%2Fapigee-emulator).

To upgrade, update the emulator version in your Cloud Code for VS Code settings
to `2.0.2`. See
[Manage the Apigee Emulator](https://docs.cloud.google.com/apigee/docs/api-platform/local-development/vscode/manage-apigee-emulator#choose_the_emulator_version)
for details.

### Feature

**Apigee Emulator**

#### Changed in this release

* Upgraded the Apigee Emulator runtime JVM to Eclipse Temurin JRE 21
  (`21.0.12.1.0+1-0`, from JRE 11 `11.0.31+11`), adding JVM 21 compatibility
  flags (`-Djava.security.manager=allow` and `--add-opens` module flags) for
  `JavaCallout`, JavaScript (Rhino), and Python (Jython) policies while keeping
  the embedded Apache Cassandra `4.0.19` datastore pinned to Eclipse Temurin
  JRE 8.
* Upgraded Netty to `4.1.137.Final` (from `4.1.135.Final`) and updated
  `netty-tcnative-boringssl-static` and `netty-tcnative-classes` to
  `2.0.81.Final` (from `2.0.77.Final`).
* Upgraded Jackson (`jackson-core`, `jackson-databind`, and
  `jackson-dataformat-yaml`) to `2.21.7` (from `2.18.6` and `2.19.2`) and
  `jackson-annotations` to `2.21`.
* Upgraded shaded Apache Log4j (`log4j-api` and `log4j-core`) in
  `ConfigUtil.jar` to `2.25.5` (from `2.17.1` and `2.25.4`).
* Upgraded BouncyCastle (`bcprov-jdk18on`, `bcpkix-jdk18on`, and
  `bcutil-jdk18on`) to `1.85` (from `1.84`).
* Upgraded Apache CXF (`cxf-*`) to `3.6.12` (from `3.5.11`).
* Upgraded gRPC to `1.82.3` (from `1.62.2`), Protobuf (`protobuf-java` and
  `protobuf-java-util`) to `4.33.6` (from `3.25.5`), and Guava to `33.5.0-jre`
  (from `33.4.8-jre`).
* Removed unused `org.eclipse.jetty:jetty-*` (`9.4.58.v20250814`) and
  `commons-collections:commons-collections` (`3.2.2`) JARs from the emulator
  distribution.
* Refreshed the Cassandra base image to pick up Go standard library `1.27.0`
  (from `1.25.11`) in the embedded `/opt/apigee/ready` health-check binary.

### Security

**Apigee Emulator**

#### Security

This release addresses 46 security vulnerabilities across Netty, the embedded
Go standard library, Jackson, Apache Log4j, Eclipse Jetty, BouncyCastle, and
Apache CXF:

| CVE / Advisory | Component |
| --- | --- |
| [CVE-2026-75595](https://nvd.nist.gov/vuln/detail/CVE-2026-75595) | Netty (`netty-handler`) |
| [CVE-2026-75596](https://nvd.nist.gov/vuln/detail/CVE-2026-75596) | Netty (`netty-handler`) |
| [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) | Netty (`netty-codec`) |
| [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) | Netty (`netty-codec-http`) |
| [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) | Netty (`netty-codec-http`) |
| [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) | Netty (`netty-codec-http`) |
| [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) | Netty (`netty-codec-http`) |
| [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) | Netty (`netty-codec-http`) |
| [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) | Netty (`netty-codec-http`) |
| [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) | Netty (`netty-codec-http`) |
| [CVE-2026-59921](https://nvd.nist.gov/vuln/detail/CVE-2026-59921) | Netty (`netty-codec-http`) |
| [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) | Netty (`netty-codec-http2`) |
| [CVE-2026-59900](https://nvd.nist.gov/vuln/detail/CVE-2026-59900) | Netty (`netty-codec-http2`) |
| [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) | Netty (`netty-codec-dns`) |
| [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) | Go standard library |
| [CVE-2026-33818](https://nvd.nist.gov/vuln/detail/CVE-2026-33818) | Go standard library |
| [CVE-2026-39822](https://nvd.nist.gov/vuln/detail/CVE-2026-39822) | Go standard library |
| [CVE-2026-42505](https://nvd.nist.gov/vuln/detail/CVE-2026-42505) | Go standard library |
| [CVE-2026-56853](https://nvd.nist.gov/vuln/detail/CVE-2026-56853) | Go standard library |
| [CVE-2026-56858](https://nvd.nist.gov/vuln/detail/CVE-2026-56858) | Go standard library |
| [CVE-2026-56859](https://nvd.nist.gov/vuln/detail/CVE-2026-56859) | Go standard library |
| [CVE-2026-56860](https://nvd.nist.gov/vuln/detail/CVE-2026-56860) | Go standard library |
| [CVE-2026-56862](https://nvd.nist.gov/vuln/detail/CVE-2026-56862) | Go standard library |
| [CVE-2026-56864](https://nvd.nist.gov/vuln/detail/CVE-2026-56864) | Go standard library |
| [CVE-2026-56865](https://nvd.nist.gov/vuln/detail/CVE-2026-56865) | Go standard library |
| [CVE-2026-68494](https://nvd.nist.gov/vuln/detail/CVE-2026-68494) | Jackson (`jackson-core`) |
| [CVE-2026-18401](https://nvd.nist.gov/vuln/detail/CVE-2026-18401) | Jackson (`jackson-core`) |
| [CVE-2026-54512](https://nvd.nist.gov/vuln/detail/CVE-2026-54512) | Jackson (`jackson-databind`) |
| [CVE-2026-54513](https://nvd.nist.gov/vuln/detail/CVE-2026-54513) | Jackson (`jackson-databind`) |
| [CVE-2026-54514](https://nvd.nist.gov/vuln/detail/CVE-2026-54514) | Jackson (`jackson-databind`) |
| [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) | Jackson (`jackson-databind`) |
| [CVE-2026-59888](https://nvd.nist.gov/vuln/detail/CVE-2026-59888) | Jackson (`jackson-databind`) |
| [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) | Jackson (`jackson-databind`) |
| [CVE-2026-77310](https://nvd.nist.gov/vuln/detail/CVE-2026-77310) | Jackson (`jackson-databind`) |
| [GHSA-mhm7-754m-9p8w](https://github.com/advisories/GHSA-mhm7-754m-9p8w) | Jackson (`jackson-databind`) |
| [CVE-2025-68161](https://nvd.nist.gov/vuln/detail/CVE-2025-68161) | Apache Log4j (`log4j-core`) |
| [CVE-2026-34477](https://nvd.nist.gov/vuln/detail/CVE-2026-34477) | Apache Log4j (`log4j-core`) |
| [CVE-2026-34480](https://nvd.nist.gov/vuln/detail/CVE-2026-34480) | Apache Log4j (`log4j-core`) |
| [CVE-2026-49844](https://nvd.nist.gov/vuln/detail/CVE-2026-49844) | Apache Log4j (`log4j-api`) |
| [CVE-2026-10050](https://nvd.nist.gov/vuln/detail/CVE-2026-10050) | Eclipse Jetty (`jetty-security`) |
| [CVE-2026-2332](https://nvd.nist.gov/vuln/detail/CVE-2026-2332) | Eclipse Jetty (`jetty-http`) |
| [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) | Eclipse Jetty (`jetty-http`) |
| [CVE-2026-6790](https://nvd.nist.gov/vuln/detail/CVE-2026-6790) | Eclipse Jetty (`jetty-server`) |
| [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763) | BouncyCastle (`bcprov-jdk18on`) |
| [CVE-2026-13506](https://nvd.nist.gov/vuln/detail/CVE-2026-13506) | BouncyCastle (`bcprov-jdk18on`) |
| [CVE-2026-50645](https://nvd.nist.gov/vuln/detail/CVE-2026-50645) | Apache CXF (`cxf-core`) |

---
## 2026-10-20

### Announcement

On October 20th, 2026, we began maintenance updates of Apigee instances [configured for maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

If you set a preferred window for maintenance for your instance, and your instance version is
below **1-18-0-apigee-6**, your instance will be updated to **1-18-0-apigee-6** within the
next seven to 21 days. A notification containing the expected date of upgrade will be sent within the next two business days.

Note: Instances that meet either of the following two criteria will **not** be updated:

* Your instance has a DNS misconfiguration, as described in [Known Issue 445936920](https://docs.cloud.google.com/apigee/docs/release/known-issues).
* Your instance uses an Apigee Java Library that has been removed, as described in [Apigee release notes dated October 16, 2025](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025).

For more information on participating in scheduled maintenance windows, see [Maintenance overview](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance) and [Manage Apigee instance maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

---
## 2026-10-15

### Fixed

| Bug ID | Description |
| --- | --- |
| **466116259** | Updated the startup script for the managed instance group (MIG) that routes external traffic to Apigee. `net.ipv4.ip_forward` is now written to `/etc/sysctl.d/`, so an instance no longer stops forwarding traffic when a reboot or an OS update resets it. The script does not change unrelated `iptables` NAT rules. Instances pick up the change the next time they are restarted or recreated. |

---
## 2026-10-02

### Announcement

On October 2, 2026, we released an updated version of Apigee (1-18-0-apigee-6).

**Note:** Rollouts of this release began today and can take four or more business
days to complete across all Google Cloud zones. Your instances might not have
the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **564386425** | **Security fix for Apigee.** Upgraded the Apigee ingress gateway (ASM) to patch security vulnerabilities. |
| **561666530** | **Security fix for Apigee.** Upgraded the Prometheus library to patch the following vulnerabilities:    * [CVE-2026-42151](https://nvd.nist.gov/vuln/detail/CVE-2026-42151) * [CVE-2026-42154](https://nvd.nist.gov/vuln/detail/CVE-2026-42154) * [CVE-2026-44903](https://nvd.nist.gov/vuln/detail/CVE-2026-44903) * [CVE-2026-40179](https://nvd.nist.gov/vuln/detail/CVE-2026-40179) |
| **N/A** | **Security fix for Apigee infrastructure.** |

### Fixed

| Bug ID | Description |
| --- | --- |
| **432315283** | Fixed a multi-certificate truststore so that its trust anchors take effect without a Message Processor restart when `features.truststore.multi_cert_bundle.enabled` is toggled at runtime; the outbound SSL context is now rebuilt automatically on any trust-anchor change. |
| **565072374** | VerifyJWT policies that use a JWKS `uriRef` no longer return `steps.jwt.NoMatchingPublicKey` on the first request after the JWKS cache TTL expires when the identity provider has rotated to a new key ID. The cache now re-fetches synchronously when its entry expires. |
| **535395491** | Extension Processor (ext\_proc) denials now return the status and body that the policy or FaultRule produced, instead of always returning HTTP 500. |
| **558421499** | Apigee runtime runs on JRE 21. |
| **517953321** | The `lookupcache.<n>.isEncrypted` and `responsecache.<n>.isEncrypted` flow variables now report the per-entry on-disk encryption state of the L2 cache, rather than approximating whether the cache-encryption key is loaded. L1 cache hits report `false`. Review any policy conditions that rely on these flow variables. |
| **563557547** | Fixed EventFlow (Server-Sent Events) coalescing multiple events into a single policy invocation under burst load on the http-adaptor data path, which produced malformed SSE output to the client. |
| **562740573** | Apigee Analytics now populates the `processing_mode` dimension, distinguishing proxy traffic from extension-processor traffic. This dimension is not populated in billing-only analytics mode. |
| **357042873** | Stopped redirecting `apigee-cassandra-schema-readiness` init container logs to `/dev/null`, improving troubleshooting. Workloads undergo a rolling restart upon upgrade. |
| **564969400** | Fixed an issue where variables initialized from an empty `<Value/>` element in `AssignMessage` (`AssignVariable`) were not treated as empty strings when referenced in message template functions such as `replaceAll`. |
| **N/A** | Updates to infrastructure and libraries. |

---
## 2026-09-21

### Announcement

On September 21st, 2026, we began maintenance updates of Apigee instances [configured for maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

If you set a preferred window for maintenance for your instance, and your instance version is
below **1-18-0-apigee-4**, your instance will be updated to **1-18-0-apigee-4** within the
next seven to 21 days. A notification containing the expected date of upgrade will be sent within the next two business days.

Note: Instances that meet either of the following two criteria will **not** be updated:

* Your instance has a DNS misconfiguration, as described in [Known Issue 445936920](https://docs.cloud.google.com/apigee/docs/release/known-issues).
* Your instance uses an Apigee Java Library that has been removed, as described in [Apigee release notes dated October 16, 2025](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025).

For more information on participating in scheduled maintenance windows, see [Maintenance overview](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance) and [Manage Apigee instance maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

### Announcement

On September 21st, 2026, we released an updated version of Apigee (1-18-0-apigee-5).

**Note:** Rollouts of this release began today and can take four or more business days to be completed across all Google Cloud zones. Your instances might not have the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **560130499** | **Security fix for Apigee.** Fixed a security issue in the Java Callout policy. |
| **547681234** | **Security fix for Apigee.** Patched [CVE-2026-69247](https://nvd.nist.gov/vuln/detail/CVE-2026-69247) by upgrading a third-party library used by the Apigee model-security engine. |
| **556568593** | **Security fix for Apigee.** Patched [CVE-2026-84304](https://nvd.nist.gov/vuln/detail/CVE-2026-84304) by upgrading gRPC. |
| **N/A** | **Security fix for Apigee infrastructure.** |

### Fixed

| Bug ID | Description |
| --- | --- |
| **559009293** | Fixed elevated OAuth and VerifyAPIKey latency and Cassandra read load for AppGroup apps by caching the AppGroup entity in the Message Processor runtime, matching Developer-app behavior. |
| **558888960** | Fixed distributed tracing so that the target URL is included as a span attribute in all scenarios. |
| **556750755** | Fixed EventFlow (Server-Sent Events) dropping or truncating events that follow a large (greater than 16 KB) event under load on the http-adaptor data path. |
| **553931019** | The MCP tools/list method now aggregates tools across all approved API products. |
| **531783017** | Implemented the `<Enforce>true</Enforce>` element of SSLInfo for a Syslog endpoint, so that the syslog target's TLS server identity is verified. |
| **554114419** | Policies can now change request pseudo-headers (for example, :path and :authority) when HTTP/2 is in use. |
| **548763108** | Blocked outbound HTTP from the Message Processor to Kubernetes-internal targets. |
| **513032450** | Restored a 15-second TCP keep-alive on the Apigee Connect control-plane connection so that a silently dropped connection recovers in seconds rather than approximately two hours. |
| **N/A** | Updates to infrastructure and libraries. |

---
## 2026-09-10

### Fixed

Addendum to Apigee release notes dated [August 27, 2026](#August_27_2026) (1-18-0-apigee-4).

| Bug ID | Description |
| --- | --- |
| **502540992** | Fixed an issue where the SemanticCacheLookup policy was incompatible with Vertex AI Vector Search Private Service Connect (PSC) endpoints. |

---
## 2026-09-09

### Feature

**SemanticCacheLookup policy supports non-default Vector Search distance measures**

Available in Apigee `1-18-0-apigee-4` and later. A new optional
`<DistanceMeasureType>` element accepts `DOT_PRODUCT_DISTANCE` (the
default, and the existing behavior), `COSINE_DISTANCE`,
`SQUARED_L2_DISTANCE` and `L1_DISTANCE`. The policy now compares
`<Threshold>` in the direction the declared measure implies, so declaring a
non-default measure requires re-tuning the threshold in the same edit. The 0-to-1 restriction on
`<Threshold>` is also removed.

---
## 2026-08-27

### Announcement

On August 27th, 2026, we released an updated version of Apigee (1-18-0-apigee-4).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Fixed

| Bug ID | Description |
| --- | --- |
| **507878328** | Upgraded the Apigee runtime to run on JDK 17, while maintaining backward compatibility with JDK 11. |
| **530965355** | Added an opt-in Message Processor connection-failure back-off (CWC property HTTPClient.backoff.enabled, defaults to false) that prevents the Message Processor from consuming excessive CPU when a target is completely unavailable. |
| **532793298** | Fixed an API product bug where combining a payloadOperationGroup with a REST or llmOperationGroup rejected REST/LLM traffic with a 401. |
| **534420582** | The JSONThreatProtection policy adds a new optional child element <RejectDuplicateKeys> that rejects request bodies containing duplicate JSON keys within the same object. Defaults to false to preserve existing behavior. |
| **N/A** | Updates to infrastructure and libraries. |

This list is incomplete; see entries for
[September 9, 2026](#September_09_2026) and [September 10, 2026](#September_10_2026).

### Security

| Bug ID | Description |
| --- | --- |
| **544570126** | **Security fix for Apigee.** Fixed a security issue in the PythonScript policy. |
| **N/A** | **Security fix for Apigee infrastructure.** |

---
## 2026-08-13

### Announcement

On August 13th, 2026, we began maintenance updates of Apigee instances [configured for maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

If you set a preferred window for maintenance for your instance, and your instance version is
below **1-18-0-apigee-2**, your instance will be updated to **1-18-0-apigee-2** within the
next seven to 21 days. A notification containing the expected date of upgrade will be sent within the next two business days.

Note: Instances that meet either of the following two criteria will **not** be updated:

* Your instance has a DNS misconfiguration, as described in [Known Issue 445936920](https://docs.cloud.google.com/apigee/docs/release/known-issues).
* Your instance uses an Apigee Java Library that has been removed, as described in [Apigee release notes dated October 16, 2025](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025).

For more information on participating in scheduled maintenance windows, see [Maintenance overview](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance) and [Manage Apigee instance maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

### Announcement

On August 13th, 2026, we released an updated version of Apigee (1-18-0-apigee-3).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Fixed

| Bug ID | Description |
| --- | --- |
| **532147587** | To fix forward proxy support. |
| **537657987** | Fixed a bug where watcher failed to reconcile all routes if an environment was not found in the control plane. |
| **543022076** | Google Cloud BOM upgrade (protobuf 4.x, gRPC 1.81, Guava 33.5). One user-visible change: a malformed inbound gRPC request frame is now reported to the client as grpc-status INTERNAL(13) and recorded in analytics as x-apigee.grpc.status=13, where it was previously an Apigee ServiceUnavailable fault seen as UNAVAILABLE(14) with no x-apigee.grpc.status recorded. Otherwise no user facing impact, but any prod issue related to gcp, protobuf or gRPC may relate to this. |
| **542242046** | Fixed LLMTokenQuota metering the request against an arbitrary quota bucket when the API Product declared multiple models and the request carried no model. |
| **531731614** | Apigee analytics fields ai\_llm\_response\_token\_count, ai\_llm\_prompt\_token\_count, ai\_llm\_model\_name, and ai\_llm\_model\_provider are available in the Custom Report when LLMTokenQuota and PromptTokenLimit policies are used in Apigee proxies. |
| **492044413** | LLMTokenQuota resolves the model from the API Product LLM Operation when LLMModelSource is omitted and the request body has no model field. |
| **67169710** | Adds an opt-in <DynamicClientIdSupported> boolean XML element to the OAuthV2 policy. When true, AbstractOAuthStepExecution.extractClientDetails() preserves any non-empty ClientID/ClientSecret already present on the OAuthClientContext. |
| **531731614** | Apigee auto identifies the providers and publishes them to analytics. |
| **537396574** | Added feature to rotate the apigee-ca certificate. |
| **540861752** | Aligned the ApigeeDeployment conversion hub with its v1alpha3 storage version. Internal change; no effect on existing ApigeeDeployment resources. |
| **540861752** | Aligned the ApigeeDeployment custom resource's conversion hub with its v1alpha3 storage version. This internal change does not affect existing ApigeeDeployment resources. |
| **N/A** | Updates to infrastructure and libraries. |

### Security

| Bug ID | Description |
| --- | --- |
| **535928300** | **Security fix for Apigee.** Fixed a security issue in JWT refresh token revocation handling. |
| **539515020** | **Security fix for Apigee.** Fixed a security issue in the MessageValidation policy. |
| **535928530** | **Security fix for Apigee.** Fixed a security issue in the OAuthV2 policy. |
| **535683286** | **Security fix for Apigee.** Fixed a security issue in HTTP target interim-response handling. |
| **N/A** | **Security fix for Apigee infrastructure.** |

---
## 2026-07-27

### Announcement

On July 27th, 2026, we released an updated version of Apigee (1-18-0-apigee-2).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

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

### Security

| Bug ID | Description |
| --- | --- |
| **534852923** | **Security fix for Apigee.** Fixed a security issue in the Java Callout policy. |
| **N/A** | **Security fix for Apigee infrastructure.** |

### Fixed

| Bug ID | Description |
| --- | --- |
| **N/A** | Updates to infrastructure and libraries. |

---
## 2026-07-16

### Announcement

On July 16th, 2026, we began maintenance updates of Apigee instances [configured for maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

If you set a preferred window for maintenance for your instance, and your instance version is
below **1-17-0-apigee-10**, your instance will be updated to **1-17-0-apigee-10** within the
next seven to 21 days. A notification containing the expected date of upgrade will be sent within the next two business days.

Note: Instances that meet either of the following two criteria will **not** be updated:

* Your instance has a DNS misconfiguration, as described in [Known Issue 445936920](https://docs.cloud.google.com/apigee/docs/release/known-issues).
* Your instance uses an Apigee Java Library that has been removed, as described in [Apigee release notes dated October 16, 2025](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025).

For more information on participating in scheduled maintenance windows, see [Maintenance overview](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance) and [Manage Apigee instance maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

---
## 2026-07-15

### Announcement

On July 15th, 2026, we released an updated version of Apigee (1-18-0-apigee-1).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Fixed

| Bug ID | Description |
| --- | --- |
| **527586459** | Fixed a cache policy throttling bug (CacheThrottlerV2 key poisoning) to enhance reliability. |
| **525697701** | Fixed an issue where API proxy deployments could get stuck during basepath migrations in Apigee X. |
| **N/A** | Updates to infrastructure and libraries. |

### Security

| Bug ID | Description |
| --- | --- |
| **527415966, 524656652** | **Security fix for Apigee.** Upgraded the Apigee ingress gateway (ASM) to patch security vulnerabilities. |
| **527956223** | **Security fix for Apigee.** Enhanced security in the Java Callout policy to prevent sandbox escape. |
| **519729209** | **Security fix for Apigee.** Fixed a SAML XML Signature Wrapping (XSW) vulnerability in the ValidateSAMLAssertion policy. |
| **530886487** | **Security fix for Apigee.** Upgraded the apigee-connect-agent to patch [CVE-2026-25680](https://nvd.nist.gov/vuln/detail/CVE-2026-25680). |
| **N/A** | **Security fix for Apigee infrastructure.** |

---
## 2026-07-08

### Security

An Improper Input Validation vulnerability in BigQuery DAO in Google Cloud Apigee versions prior to 2026-06-12 on Google Cloud Platform allowed an authenticated attacker to exfiltrate cross-tenant data.

This vulnerability was patched on 12 June 2026 on the Apigee Servers, and no customer action is needed. Apigee hybrid was not affected.

For more information, see [CVE-2026-12879](http://cve.org/CVERecord?id=CVE-2026-12879).

---
## 2026-07-06

### Feature

**Support for payload operations matching in API Products**

Apigee now supports payload operations matching (`payloadOperationGroup`) in API
Products, powered by the new **ParsePayload** policy.

Payload operations matching allows you to define API Product operations that
match fields within request payloads, such as JSON-RPC requests used by the
Model Context Protocol (MCP). Apigee can then route, monetize, authorize, and
apply distinct quota limits to traffic based on the derived payload operation.

This feature is available to all Apigee X customers in all supported regions
with no additional charge. For more information, see [Manage MCP tool access
with API products](https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/manage-mcp-tool-access)
and the [ParsePayload policy
reference](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/parse-payload-policy).

---
## 2026-06-24

### Announcement

**Apigee Emulator**

### Apigee Emulator v2.0.1

On June 24, 2026, we released Apigee Emulator version 2.0.1.

This is a security-only hotfix release on top of v2.0.0 that addresses
10 security vulnerabilities in the Netty networking library and the embedded
Cassandra Go standard library health-check binary. There are no functional,
API, or configuration changes -- v2.0.1 is a drop-in replacement for v2.0.0.

The emulator image is available at
[Google Artifact Registry](https://console.cloud.google.com/artifacts/docker/apigee-release/us/gcr.io/hybrid%2Fapigee-emulator).

To upgrade, update the emulator version in your VS Code Cloud Code settings
to `2.0.1`. See
[Manage the Apigee Emulator](https://docs.cloud.google.com/apigee/docs/api-platform/local-development/vscode/manage-apigee-emulator#choose_the_emulator_version)
for details.

### Feature

**Apigee Emulator**

#### Changed in this release

* Upgraded Netty to `4.1.135.Final` (from `4.1.133.Final`) and pinned all
  transitive `netty-*` artifacts via `netty-bom`.
* Refreshed the Cassandra base image to pick up Go standard library `1.25.11`
  (from `1.25.10`) in the embedded health-check binary.
* Updated `netty-tcnative-boringssl-static` classifier variants from
  `2.0.53.Final` to `2.0.77.Final`.

### Security

**Apigee Emulator**

#### Security

This release addresses 10 security vulnerabilities in the Netty networking
library and the embedded Go standard library. All Netty fixes come from
upgrading to `4.1.135.Final`; all Go standard library fixes come from a
Cassandra base image rebuild against Go `1.25.11`.

| CVE | Component |
| --- | --- |
| [CVE-2026-50010](https://nvd.nist.gov/vuln/detail/CVE-2026-50010) | Netty (`netty-handler`) |
| [CVE-2026-50020](https://nvd.nist.gov/vuln/detail/CVE-2026-50020) | Netty (`netty-codec-http`) |
| [CVE-2026-50560](https://nvd.nist.gov/vuln/detail/CVE-2026-50560) | Netty (`netty-codec-http2`) |
| [CVE-2026-48043](https://nvd.nist.gov/vuln/detail/CVE-2026-48043) | Netty (`netty-codec-http2`) |
| [CVE-2026-44249](https://nvd.nist.gov/vuln/detail/CVE-2026-44249) | Netty (`netty-handler`) |
| [CVE-2026-45416](https://nvd.nist.gov/vuln/detail/CVE-2026-45416) | Netty (`netty-handler`) |
| [CVE-2026-47244](https://nvd.nist.gov/vuln/detail/CVE-2026-47244) | Netty (`netty-codec-http2`) |
| [CVE-2026-27145](https://nvd.nist.gov/vuln/detail/CVE-2026-27145) | Go standard library |
| [CVE-2026-42504](https://nvd.nist.gov/vuln/detail/CVE-2026-42504) | Go standard library |
| [CVE-2026-42507](https://nvd.nist.gov/vuln/detail/CVE-2026-42507) | Go standard library |

---
## 2026-06-22

### Announcement

On June 22nd, 2026, we released an updated version of Apigee (1-17-0-apigee-10).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **519996459** | **Security fix for Apigee.** Upgraded the Apigee ingress gateway to patch the following vulnerabilities:    * [CVE-2026-27143](https://nvd.nist.gov/vuln/detail/CVE-2026-27143) * [CVE-2019-14993](https://nvd.nist.gov/vuln/detail/CVE-2019-14993) * [CVE-2021-39155](https://nvd.nist.gov/vuln/detail/CVE-2021-39155) * [CVE-2021-39156](https://nvd.nist.gov/vuln/detail/CVE-2021-39156) * [CVE-2022-23635](https://nvd.nist.gov/vuln/detail/CVE-2022-23635) * [CVE-2026-27140](https://nvd.nist.gov/vuln/detail/CVE-2026-27140) * [CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144) * [CVE-2026-29181](https://nvd.nist.gov/vuln/detail/CVE-2026-29181) * [CVE-2026-32280](https://nvd.nist.gov/vuln/detail/CVE-2026-32280) * [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/CVE-2026-32281) * [CVE-2026-32283](https://nvd.nist.gov/vuln/detail/CVE-2026-32283) * [CVE-2026-33811](https://nvd.nist.gov/vuln/detail/CVE-2026-33811) * [CVE-2026-33814](https://nvd.nist.gov/vuln/detail/CVE-2026-33814) * [CVE-2026-34986](https://nvd.nist.gov/vuln/detail/CVE-2026-34986) * [CVE-2026-35469](https://nvd.nist.gov/vuln/detail/CVE-2026-35469) * [CVE-2026-39820](https://nvd.nist.gov/vuln/detail/CVE-2026-39820) * [CVE-2026-39836](https://nvd.nist.gov/vuln/detail/CVE-2026-39836) * [CVE-2026-39883](https://nvd.nist.gov/vuln/detail/CVE-2026-39883) * [CVE-2026-4046](https://nvd.nist.gov/vuln/detail/CVE-2026-4046) * [CVE-2026-42499](https://nvd.nist.gov/vuln/detail/CVE-2026-42499) * [CVE-2026-42501](https://nvd.nist.gov/vuln/detail/CVE-2026-42501) * [CVE-2026-42504](https://nvd.nist.gov/vuln/detail/CVE-2026-42504) * [CVE-2022-31045](https://nvd.nist.gov/vuln/detail/CVE-2022-31045) * [CVE-2026-27145](https://nvd.nist.gov/vuln/detail/CVE-2026-27145) * [CVE-2026-32282](https://nvd.nist.gov/vuln/detail/CVE-2026-32282) * [CVE-2026-32288](https://nvd.nist.gov/vuln/detail/CVE-2026-32288) * [CVE-2026-32289](https://nvd.nist.gov/vuln/detail/CVE-2026-32289) * [CVE-2026-39350](https://nvd.nist.gov/vuln/detail/CVE-2026-39350) * [CVE-2026-39817](https://nvd.nist.gov/vuln/detail/CVE-2026-39817) * [CVE-2026-39819](https://nvd.nist.gov/vuln/detail/CVE-2026-39819) * [CVE-2026-39823](https://nvd.nist.gov/vuln/detail/CVE-2026-39823) * [CVE-2026-39825](https://nvd.nist.gov/vuln/detail/CVE-2026-39825) * [CVE-2026-39826](https://nvd.nist.gov/vuln/detail/CVE-2026-39826) * [CVE-2026-41413](https://nvd.nist.gov/vuln/detail/CVE-2026-41413) * [CVE-2026-42507](https://nvd.nist.gov/vuln/detail/CVE-2026-42507) * [CVE-2026-4437](https://nvd.nist.gov/vuln/detail/CVE-2026-4437) * [CVE-2026-4438](https://nvd.nist.gov/vuln/detail/CVE-2026-4438) |
| **N/A** | **Security fix for Apigee infrastructure.** |

### Fixed

| Bug ID | Description |
| --- | --- |
| **515788622** | Upgraded the default outbound TLS protocol from TLSv1.2 to TLSv1.3 on JVMs that support it. Per-proxy `<SSLInfo><Protocols>` settings continue to take precedence, and the new `HTTPClient.outbound.tls.protocol` override lets operators force a specific protocol. |
| **184266748** | Fixed an issue where ApigeeDatastore TLS certificate creation could fail in namespaces with longer names when the certificate common name exceeded the 64-byte limit. |
| **286069772** | Added a per-gateway `proxyProtocol.mode` property (strict, permissive, disable) on Apigee ingress gateway components to opt in to HAProxy PROXY-protocol parsing. The property defaults to disable. |
| **N/A** | Updates to infrastructure and libraries. |

---
## 2026-06-18

### Announcement

On June 18th, 2026, we began maintenance updates of Apigee instances [configured for maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

If you set a preferred window for maintenance for your instance, and your instance version is
below **1-17-0-apigee-9**, your instance will be updated to **1-17-0-apigee-9** within the
next seven to 21 days. A notification containing the expected date of upgrade will be sent within the next two business days.

Note: Instances that meet either of the following two criteria will **not** be updated:

* Your instance has a DNS misconfiguration, as described in [Known Issue 445936920](https://docs.cloud.google.com/apigee/docs/release/known-issues).
* Your instance uses an Apigee Java Library that has been removed, as described in [Apigee release notes dated October 16, 2025](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025).

For more information on participating in scheduled maintenance windows, see [Maintenance overview](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance) and [Manage Apigee instance maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

---
## 2026-06-08

### Announcement

On June 8th, 2026, we released an updated version of Apigee (1-17-0-apigee-9).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **514384893** | **Security fix for Apigee.** Hardened the Script policy to block server-side request forgery (SSRF) to link-local addresses. |
| **N/A** | **Security fix for Apigee infrastructure.** |

### Fixed

| Bug ID | Description |
| --- | --- |
| **512850756** | Added observability metrics for the OpenTelemetry trace export pipeline, reporting spans exported, export latency, batch size, and dropped spans. |
| **515039499** | Fixed an issue where OpenTelemetry trace export over HTTP could fail to authenticate when sent through a forward proxy that requires basic authentication. |

---
## 2026-06-02

### Announcement

On June 2nd, 2026, we released an updated version of Apigee Cassandra.

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **Apigee Cassandra security update** | **Security fix for Apigee Cassandra infrastructure.** This addresses the following vulnerabilities:   * [CVE-2026-39820](https://nvd.nist.gov/vuln/detail/CVE-2026-39820) * [CVE-2026-42499](https://nvd.nist.gov/vuln/detail/CVE-2026-42499) * [CVE-2026-39836](https://nvd.nist.gov/vuln/detail/CVE-2026-39836) * [CVE-2026-33814](https://nvd.nist.gov/vuln/detail/CVE-2026-33814) * [CVE-2026-42501](https://nvd.nist.gov/vuln/detail/CVE-2026-42501) * [CVE-2026-33811](https://nvd.nist.gov/vuln/detail/CVE-2026-33811) * [CVE-2026-39825](https://nvd.nist.gov/vuln/detail/CVE-2026-39825) * [CVE-2026-39817](https://nvd.nist.gov/vuln/detail/CVE-2026-39817) * [CVE-2026-39823](https://nvd.nist.gov/vuln/detail/CVE-2026-39823) * [CVE-2026-39819](https://nvd.nist.gov/vuln/detail/CVE-2026-39819) * [CVE-2026-39826](https://nvd.nist.gov/vuln/detail/CVE-2026-39826) |

---
## 2026-05-29

### Announcement

On May 29, 2026, we released an updated version of the Apigee UI.

### Feature

**Apigee EventFlow now supports the DataCapture policy**

You can now use the DataCapture policy within an EventFlow to extract and
persist data from server-sent events (SSE) streams, such as token counts and
other fields from streaming LLM responses.
For more information, see
[Use the DataCapture policy to capture token counts](https://docs.cloud.google.com/apigee/docs/api-platform/develop/server-sent-events#datacapture-token-counts).

### Feature

**Manage Spaces in the Apigee UI**

You can now create, view, update, and delete spaces, and manage their Identity and Access Management (IAM) policies directly in the Apigee UI.
Previously, these actions could only be performed using the Apigee API.
For more information, see
[Apigee Spaces overview](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/spaces/apigee-spaces-overview).

---
## 2026-05-22

### Announcement

**Apigee Emulator**

### Apigee Emulator v2.0.0

On May 22, 2026, we released Apigee Emulator version 2.0.0.

Starting with this release, the Apigee Emulator is versioned and released
independently from Apigee hybrid. This enables faster delivery of security
patches and updates without waiting for hybrid release cycles. The emulator
image continues to be available at
[Google Artifact Registry](https://console.cloud.google.com/artifacts/docker/apigee-release/us/gcr.io/hybrid%2Fapigee-emulator).

To use the new version, update the emulator version in your VS Code Cloud Code
settings to `2.0.0`. See
[Manage the Apigee Emulator](https://docs.cloud.google.com/apigee/docs/api-platform/local-development/vscode/manage-apigee-emulator#choose_the_emulator_version)
for details.

### Feature

**Apigee Emulator**

#### Changed in this release

* The Apigee Emulator now follows independent semantic versioning
  (MAJOR.MINOR.PATCH), decoupled from Apigee hybrid versioning.
* Updated base Cassandra image to version 4.0.19.
* Updated Java runtime to Eclipse Temurin JRE 11.0.31.

### Security

**Apigee Emulator**

#### Security

This release addresses 78 security vulnerabilities across Cassandra base image,
Go standard library, Java dependencies, and Python packages. Key fixes include:

| CVE | Component |
| --- | --- |
| [CVE-2022-42003](https://nvd.nist.gov/vuln/detail/CVE-2022-42003) | Jackson Databind |
| [CVE-2022-42004](https://nvd.nist.gov/vuln/detail/CVE-2022-42004) | Jackson Databind |
| [CVE-2022-38749](https://nvd.nist.gov/vuln/detail/CVE-2022-38749) | SnakeYAML |
| [CVE-2022-38750](https://nvd.nist.gov/vuln/detail/CVE-2022-38750) | SnakeYAML |
| [CVE-2023-2976](https://nvd.nist.gov/vuln/detail/CVE-2023-2976) | Google Guava |
| [CVE-2020-8908](https://nvd.nist.gov/vuln/detail/CVE-2020-8908) | Google Guava |
| [CVE-2024-12798](https://nvd.nist.gov/vuln/detail/CVE-2024-12798) | Logback |
| [CVE-2025-22866](https://nvd.nist.gov/vuln/detail/CVE-2025-22866) | Go stdlib |
| [CVE-2025-22870](https://nvd.nist.gov/vuln/detail/CVE-2025-22870) | Go stdlib |
| [CVE-2022-40897](https://nvd.nist.gov/vuln/detail/CVE-2022-40897) | Python setuptools |

And 68 additional CVEs fixed through updated upstream dependencies.

---
## 2026-05-21

### Announcement

On May 21st, 2026, we released an updated version of Apigee (1-17-0-apigee-8).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Fixed

| Bug ID | Description |
| --- | --- |
| **514973778** | Fixed Model Armor response parsing to gracefully handle unknown fields, so future Model Armor field additions no longer cause policy failures. |

---
## 2026-05-20

### Security

**On May 20, 2026, we published a security bulletin for Apigee.**

A vulnerability was found in Apigee
([CVE-2026-2264](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-2264))
where the `IntegrationRegion`
parameter in the `SetIntegrationRequest` policy lacks validation,
allowing for Server-Side Request Forgery (SSRF) and service account token
exfiltration. The issue arises when an attacker can control a flow variable used
for `IntegrationRegion`, leading to requests being sent to an
attacker-controlled host with the service account token.

**Security bulletin published: [GCP-2026-034](https://docs.cloud.google.com/apigee/docs/security-bulletins/security-bulletins#gcp-2026-034)**

---
## 2026-05-12

### Announcement

On May 12th, 2026, we released an updated version of Apigee (1-17-0-apigee-7).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **511325186, 505460952, 502250074, 491231600, 497357701, 509560467, 496969438, 495897297, 495033618, 511332617, 505183435, 500735547, 500890221** | **Security fix for Apigee infrastructure.** This addresses the following vulnerabilities:   * [CVE-2026-42587](https://nvd.nist.gov/vuln/detail/CVE-2026-42587) * [CVE-2026-5588](https://nvd.nist.gov/vuln/detail/CVE-2026-5588) * [CVE-2026-34480](https://nvd.nist.gov/vuln/detail/CVE-2026-34480) * [GHSA-72hv-8253-57qq](https://github.com/advisories/GHSA-72hv-8253-57qq) * [CVE-2026-33870](https://nvd.nist.gov/vuln/detail/CVE-2026-33870) * [CVE-2026-33871](https://nvd.nist.gov/vuln/detail/CVE-2026-33871) * [CVE-2026-35611](https://nvd.nist.gov/vuln/detail/CVE-2026-35611) * [CVE-2026-33170](https://nvd.nist.gov/vuln/detail/CVE-2026-33170) * [CVE-2026-33169](https://nvd.nist.gov/vuln/detail/CVE-2026-33169) * [CVE-2026-33176](https://nvd.nist.gov/vuln/detail/CVE-2026-33176) * [CVE-2026-33210](https://nvd.nist.gov/vuln/detail/CVE-2026-33210) * [CVE-2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) * [CVE-2026-42499](https://nvd.nist.gov/vuln/detail/CVE-2026-42499) * [CVE-2026-35469](https://nvd.nist.gov/vuln/detail/CVE-2026-35469) * [CVE-2026-32281](https://nvd.nist.gov/vuln/detail/CVE-2026-32281) * [CVE-2026-27144](https://nvd.nist.gov/vuln/detail/CVE-2026-27144) |

### Fixed

| Bug ID | Description |
| --- | --- |
| **480260846** | Improved XML processing security to prevent external entity injection. |
| **510061670, 505723451, 503723862, 503817773** | Improved security in OAuthV2 policy. |
| **505645076** | Fixed a security issue in OAuthV2 policy to prevent unauthorized token injection. |
| **503047744, 410026138, 496021751** | Improved security isolation for PythonScript policy execution. |
| **469694040** | Fixed an issue where custom security policies could intermittently fail to apply, and improved security policy resolution to ensure correct policy selection. |
| **502971220** | Fixed a concurrency issue to improve stability under high load. |
| **509692565** | Fixed content-length header handling in external processing to prevent incorrect values. |
| **282207038** | Improved performance while listing apps on scale. |
| **501102321** | Fixed recurring fee calculation in monetization to correctly apply rate plan overrides. |
| **449729840, 502604752** | Fixed streaming response handling to prevent race conditions in bidirectional flows. |
| **507167063** | Fixed preservation of client request IDs during proxy chaining. |
| **507580304** | Improved IPv4 address normalization for consistent access control evaluation. |
| **502692267** | MCP to handle /.well-known/oauth-protected-resource/mcp resource paths. |
| **430170696** | Changed the error response from 500 to 401 for expired consumer keys. |
| **480770263** | Fixed SpikeArrest policy to handle edge cases that previously caused 500 errors. |
| **500861814** | Gracefully handle connection failures involving the forward proxy, resolving an issue where port exhaustion could trigger aggressive retry storms, excessive CPU usage, and unnecessary scaling. |
| **500313309** | Fixed SSE streaming detection logic. |
| **494304819** | Hardened message processor management ports by blocking external access to internal management endpoints. |
| **469642464** | Improved input validation in AI protection policies to prevent Server-Side Request Forgery. |
| **472526232** | Improved SAML assertion validation. |
| **494590020** | Added enforcement for product association in OAuthV2 flow. Apps without valid products are now denied. |
| **479288727** | Improved performance and reduced redundant work in ingress status watcher. |
| **N/A** | Updates to infrastructure and libraries. |

---
## 2026-04-29

### Announcement

On April 29th, 2026, we began maintenance updates of Apigee instances [configured for maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

If you set a preferred window for maintenance for your instance, and your instance version is
below **1-17-0-apigee-4**, your instance will be updated to **1-17-0-apigee-4** within the
next seven to 21 days. A notification containing the expected date of upgrade will be sent within the next two business days.

Note: Instances that meet either of the following two criteria will **not** be updated:

* Your instance has a DNS misconfiguration, as described in [Known Issue 445936920](https://docs.cloud.google.com/apigee/docs/release/known-issues).
* Your instance uses an Apigee Java Library that has been removed, as described in [Apigee release notes dated October 16, 2025](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025).

For more information on participating in scheduled maintenance windows, see [Maintenance overview](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance) and [Manage Apigee instance maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

---
## 2026-04-09

### Change

**Relaxed limitation on header name for Client IP resolution**

The client IP can now be resolved from any header, not just the `X-Forwarded-For` header. The most common headers are `X-Forwarded-For` or `True-Client-Ip`.

For more information, see [Client IP resolution](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/client-ip-resolution).

---
## 2026-04-06

### Fixed

**Correction to [April 2, 2026 release note: Deployment disruption for Apigee Drupal Portal via Google Cloud Marketplace](#April_02_2026)**

For the deployment disruption announced on April 2, the announcement noted that deployment and management functionality using Google Cloud Deployment Manager would definitely be unavailable during the transition. This statement is incorrect. The functionality *might* be unavailable.

See the [Known issue](https://docs.cloud.google.com/apigee/docs/release/known-issues#495305258) for more information.

### Change

On April 6th, 2026, we released an updated version of Apigee.

This change introduces the new `apigee.coreServiceAgent` IAM role for
Apigee. **Effective immediately, use `apigee.coreServiceAgent` instead of the
`apigee.serviceAgent` role.**

For information on the new role, see
[`apigee.coreServiceAgent`](https://docs.cloud.google.com/iam/docs/roles-permissions/apigee#apigee.coreServiceAgent).

---
## 2026-04-02

### Breaking

**Deployment disruption for Apigee Drupal Portal via Google Cloud Marketplace**

Google Cloud Deployment Manager was deprecated as of March 31, 2026. We are currently transitioning the Apigee Drupal Portal Marketplace solution to use Infrastructure Manager. During this transition period, some deployment and management functionalities are unavailable.

**Impact:**

* **New Deployments:** Starting April 1, 2026, attempting to deploy a new Apigee Drupal Portal instance using the "Deploy" button on the Google Cloud Marketplace will fail.
* **Existing Deployments:** Your underlying resources (such as VMs and Cloud SQL databases) are unaffected and will continue to run normally. However, you can no longer use Deployment Manager-based features to manage the deployment via the Marketplace UI or the `gcloud deployment-manager` tool.

**Workaround & Resolution:**
Any configuration changes or management tasks must be performed directly on the individual Google Cloud resources (Compute Engine, Cloud SQL, etc.) rather than through the Marketplace UI.

We are actively working to release the updated Infrastructure Manager-based solution.

---
## 2026-03-31

### Announcement

On March 31st, 2026, we released an updated version of Apigee.

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Feature

**General Availability (GA) launch of Model Context Protocol (MCP) in Apigee**

With this release, Model Context Protocol (MCP) in Apigee is [generally available](https://docs.cloud.google.com/products#product-launch-stages), enabling you to expose your Apigee APIs as MCP tools to agentic applications.

Any MCP client that supports remote MCP endpoints over HTTP/S can access these tools. Because the endpoints are managed, you don't need to install or manage local MCP servers, remote MCP servers, or additional infrastructure to enable agentic applications to access your services.

MCP in Apigee is available for Subscription, Pay-as-you-go, and Evaluation organizations, including organizations with Data Residency and VPC Service Controls enabled.

For more information on using MCP in Apigee, see [MCP in Apigee overview](https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/apigee-mcp-overview).

### Feature

**Enhanced OAS server URL path handling for MCP in Apigee**

With this feature enhancement, your OpenAPI specification (OAS) configurations behave exactly
as defined in the OAS standard, automatically combining the `server.url` base path value with individual operation paths.

For example, a server URL of`https://example.com/api/v1` paired with a path of `/users` will now correctly route to `https://example.com/api/v1/users` without additional manual intervention.

If you previously prepended base paths to your OAS paths entries, remove the path segment from your `servers.url` field to prevent
duplication. For example, change `https://example.com/api/v1` to `https://example.com`.

For more information, see [Create an OpenAPI 3.0 specification](https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/apigee-mcp-quickstart#create-an-openapi-3.0.x-specification-describing-your-api-operations).

### Change

**Updated MCP server target endpoint for MCP Discovery Proxies**

With the GA launch of Model Context Protocol (MCP) in Apigee, the structure of the MCP server target endpoint for MCP Discover Proxies has changed to `ORG_NAME.mcp.apigee.internal`.

Private preview customers using the previous format (`mcp.apigee.internal`) are encouraged to update their proxies to reflect the new structure. Existing endpoints using the old format will continue to work, but new endpoints will use the new structure.

### Issue

**Known Issue 496552286: Deployment fails for MCP Discovery Proxies in regions with capacity limitations.**

For more information, see [Apigee known issues](https://docs.cloud.google.com/apigee/docs/release/known-issues).

---
## 2026-03-26

### Announcement

On March 26th, 2026, we released an updated version of Apigee (1-17-0-apigee-6).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **495897297, 495909767** | **Security fix for Apigee infrastructure.** This addresses the following vulnerabilities:   * [CVE-2026-33210](https://nvd.nist.gov/vuln/detail/CVE-2026-33210) * [CVE-2026-25679](https://nvd.nist.gov/vuln/detail/CVE-2026-25679) * [CVE-2026-27139](https://nvd.nist.gov/vuln/detail/CVE-2026-27139) * [CVE-2026-27142](https://nvd.nist.gov/vuln/detail/CVE-2026-27142) * [2026-33186](https://nvd.nist.gov/vuln/detail/CVE-2026-33186) |

### Fixed

| Bug ID | Description |
| --- | --- |
| **N/A** | **Updates to infrastructure and libraries.** |

---
## 2026-03-19

### Announcement

On March 19th, 2026, we began maintenance updates of Apigee instances [configured for maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

If you set a preferred window for maintenance for your instance, and your instance version is
below **1-16-0-apigee-6**, your instance will be updated to **1-16-0-apigee-6** within the
next seven to 21 days. A notification containing the expected date of upgrade will be sent within the next two business days.

Note: Instances that meet either of the following two criteria will **not** be updated:

* Your instance has a DNS misconfiguration, as described in [Known Issue 445936920](https://docs.cloud.google.com/apigee/docs/release/known-issues).
* Your instance uses an Apigee Java Library that has been removed, as described in [Apigee release notes dated October 16, 2025](https://docs.cloud.google.com/apigee/docs/release/release-notes#October_16_2025).

For more information on participating in scheduled maintenance windows, see [Maintenance overview](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance) and [Manage Apigee instance maintenance windows](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/maintenance-windows).

---
## 2026-03-17

### Announcement

On March 17th, 2026, we released an updated version of Apigee (1-17-0-apigee-5).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Fixed

| Bug ID | Description |
| --- | --- |
| **N/A** | **Updates to infrastructure and libraries.** |

---
## 2026-03-10

### Announcement

On March 10th, 2026, we released an updated version of Apigee (1-17-0-apigee-4).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Fixed

| Bug ID | Description |
| --- | --- |
| **N/A** | **Updates to infrastructure and libraries.** |

### Security

| Bug ID | Description |
| --- | --- |
| **483769763, 481735779** | **Security fix for Apigee infrastructure.** This addresses the following vulnerabilities:   * [CVE-2025-61726](https://nvd.nist.gov/vuln/detail/CVE-2025-61726) * [CVE-2025-61728](https://nvd.nist.gov/vuln/detail/CVE-2025-61728) * [CVE-2025-61730](https://nvd.nist.gov/vuln/detail/CVE-2025-61730) * [CVE-2025-61731](https://nvd.nist.gov/vuln/detail/CVE-2025-61731) * [CVE-2025-61732](https://nvd.nist.gov/vuln/detail/CVE-2025-61732) * [CVE-2026-24051](https://nvd.nist.gov/vuln/detail/CVE-2026-24051) * [CVE-2026-25765](https://nvd.nist.gov/vuln/detail/CVE-2026-25765 ) |

---
## 2026-02-24

### Announcement

On February 24th, 2026, we released an updated version of Apigee (1-17-0-apigee-3).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Fixed

| Bug ID | Description |
| --- | --- |
| **470375542** | Fixed a memory leak which could result in a spike in 503 responses with `no_healthy_upstream` messages. |
| **480997525** | Applied a fix for proxy calls failing with `The URI contains illegal characters` error after Netty upgrade. |
| **485595627** | Fixed an issue resulting in TLS handshake errors. |

### Security

| Bug ID | Description |
| --- | --- |
| **481735779, 457138941, 471232237** | **Security fix for Apigee infrastructure.** This addresses the following vulnerabilities:   * [CVE-2025-61730](https://nvd.nist.gov/vuln/detail/CVE-2025-61730) * [CVE-2025-68156](https://nvd.nist.gov/vuln/detail/CVE-2025-68156) * [CVE-2025-54388](https://nvd.nist.gov/vuln/detail/CVE-2025-54388) * [CVE-2025-61727](https://nvd.nist.gov/vuln/detail/CVE-2025-61727) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) |

---
## 2026-02-13

### Announcement

On February 13, 2026, we published a security bulletin for Apigee.

### Security

A vulnerability was identified in the Apigee platform ([CVE-2025-13292](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-13292)) that could have allowed a malicious actor with administrative or developer-level permissions in their own Apigee environment to elevate privileges and access cross-tenant data.

**Security bulletin published: [GCP-2026-010](https://docs.cloud.google.com/apigee/docs/security-bulletins/security-bulletins#gcp-2026-010)**

---
## 2026-02-10

### Announcement

**Note:** This release was rolled back to address an issue. See the entry for [February 24th, 2026](https://docs.cloud.google.com/apigee/docs/release-notes#February_24_2026) for the updated version number and payload.

On February 10, 2026, we released an updated version of Apigee (1-17-0-apigee-2).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Security

**Note:** This note is incorrect - these security fixes, including the removal of support for the `TLS_RSA` cipher suites, were rolled back. See the entry for [February 24th, 2026](https://docs.cloud.google.com/apigee/docs/release-notes#February_24_2026) for the updated version number and payload.

| Bug ID | Description |
| --- | --- |
| **481735779, 457138941, 471232237** | **Security fix for Apigee infrastructure.** This addresses the following vulnerabilities:   * [CVE-2025-61730](https://nvd.nist.gov/vuln/detail/CVE-2025-61730) * [CVE-2025-68156](https://nvd.nist.gov/vuln/detail/CVE-2025-68156) * [CVE-2025-54388](https://nvd.nist.gov/vuln/detail/CVE-2025-54388) * [CVE-2025-61727](https://nvd.nist.gov/vuln/detail/CVE-2025-61727) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) |
| **470375542** | Fixed a memory leak which could result in a spike in 503 responses with `no_healthy_upstream` messages. |
| **480997525** | Applied a fix for proxy calls failing with `The URI contains illegal characters` error after Netty upgrade. |
| **485543125** | Apigee no longer supports the following `TLS_RSA` cipher suites:  * `TLS_RSA_WITH_AES_256_GCM_SHA384` * `TLS_RSA_WITH_AES_128_GCM_SHA256` * `TLS_RSA_WITH_AES_256_CBC_SHA256` * `TLS_RSA_WITH_AES_128_CBC_SHA256` * `TLS_RSA_WITH_AES_256_CBC_SHA` * `TLS_RSA_WITH_AES_128_CBC_SHA` |

---
## 2026-02-06

### Announcement

On February 6th, 2026, we released an updated version of Apigee.

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **477294854, 477297075, 477297324, 470988850, 471662549** | **Security fix for Apigee infrastructure.** This addresses the following vulnerabilities:   * [CVE-2025-58187](https://nvd.nist.gov/vuln/detail/CVE-2025-58187) * [CVE-2025-61723](https://nvd.nist.gov/vuln/detail/CVE-2025-61723) * [CVE-2025-61725](https://nvd.nist.gov/vuln/detail/CVE-2025-61725) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-61727](https://nvd.nist.gov/vuln/detail/CVE-2025-61727) |

---
## 2026-02-02

### Issue

**Known Issue:** [480997525 - Proxy calls fail with `The URI contains illegal characters` error after Netty upgrade](https://docs.cloud.google.com/apigee/docs/release/known-issues#480997525)

---
## 2026-01-21

### Security

| Bug ID | Description |
| --- | --- |
| **471001896, 469829527, 470953822, 462478248, 474415498** | **Security fix for Apigee infrastructure.** This addresses the following vulnerabilities:   * [CVE-2025-68161](https://nvd.nist.gov/vuln/detail/CVE-2025-68161) * [CVE-2025-67735](https://nvd.nist.gov/vuln/detail/CVE-2025-67735) * [CVE-2025-47914](https://nvd.nist.gov/vuln/detail/CVE-2025-47914) * [CVE-2025-58181](https://nvd.nist.gov/vuln/detail/CVE-2025-58181) * [CVE-2025-58767](https://nvd.nist.gov/vuln/detail/CVE-2025-58767) * [CVE-2025-4802](https://nvd.nist.gov/vuln/detail/CVE-2025-4802) * [CVE-2025-8058](https://nvd.nist.gov/vuln/detail/CVE-2025-8058) * [CVE-2025-61727](https://nvd.nist.gov/vuln/detail/CVE-2025-61727) * [CVE-2025-61729](https://nvd.nist.gov/vuln/detail/CVE-2025-61729) * [CVE-2025-22868](https://nvd.nist.gov/vuln/detail/CVE-2025-22868) * [CVE-2025-22869](https://nvd.nist.gov/vuln/detail/CVE-2025-22869) * [CVE-2025-22870](https://nvd.nist.gov/vuln/detail/CVE-2025-22870) * [CVE-2025-22872](https://nvd.nist.gov/vuln/detail/CVE-2025-22872) |

### Fixed

| Bug ID | Description |
| --- | --- |
| **433999957** | **Implemented full TLS validation when fetching JWKS from remote URIs** |
| **467762922** | **Quota enforcement logic for Server-Sent Events (SSE) updated** Quotas for SSE are now calculated strictly for events containing explicit token counts. The quota enforcement logic skips SSE that lack token usage metadata. |
| **N/A** | **Updates to security, infrastructure, and libraries.** |

### Announcement

On January 21st, 2026, we released an updated version of Apigee (1-17-0-apigee-1).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

---
## 2025-12-29

### Announcement

On December 29th, 2025, we released an updated version of Apigee.

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Feature

**The Apigee Extension Processor provisioning API is available**

Apigee Extension Processor customers can now use the Extension Processor provisioning API to create traffic extensions.
For more information, see [Get started with the Apigee Extension Processor](https://docs.cloud.google.com/apigee/docs/api-platform/service-extensions/extension-processor-quickstart#create-traffic-ext)

---
## 2025-12-23

### Announcement

On December 23, 2025, we released an updated version of Apigee.

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Feature

**New Apigee policies for LLM Token Management are now Generally Available (GA)**

Two new Apigee policies for managing Large Language Model (LLM) workloads are now Generally Available (GA). These policies provide fine-grained control and rate-limiting for AI application traffic as follows:

* **LLMTokenQuota policy**
  + This policy monitors and enforces limits on **LLM response token usage** to control overall LLM expenditure and resource allocation.
  + It can be configured with `<CountOnly>` (placed in the response flow to track tokens consumed) or `<EnforceOnly>` (placed in the request flow to block calls if the quota is exceeded).
  + If the quota is reached, Apigee returns an `HTTP 429` (Too Many Requests) status code.
  + For more information, see [LLMTokenQuota Policy](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/llm-token-quota-policy).
* **PromptTokenLimit policy**
  + This policy provides a token-based rate-limiting mechanism analogous to the SpikeArrest policy, specifically for the tokens consumed by the user's prompt message.
  + It calculates the prompt's token count using the widely adopted `o200k_base` encoding technique.
  + If the configured token rate limit is exceeded, the incoming request is blocked, returning an `HTTP 429` (Too Many Requests) status code.
  + For more information, see [PromptTokenLimit policy](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/prompt-token-limit-policy).

**Related documents:**

* [Get started with Apigee AI token policies](https://docs.cloud.google.com/apigee/docs/api-platform/tutorials/using-ai-token-policies)
* [Rate-limiting](https://docs.cloud.google.com/apigee/docs/api-platform/develop/rate-limiting)
* [Comparing rate-limiting policies](https://docs.cloud.google.com/apigee/docs/api-platform/develop/comparing-quota-and-spike-arrest-policies)
* [Managing API products](https://docs.cloud.google.com/apigee/docs/api-platform/publish/create-api-products)
* [LLMTokenQuota policy](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/llm-token-quota-policy)
* [PromptTokenLimit policy](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/prompt-token-limit-policy)

---
## 2025-12-10

### Announcement

On December 10th, 2025, we released an updated version of Apigee (1-16-0-apigee-6).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Fixed

| Bug ID | Description |
| --- | --- |
| **458417250** | **Multiple authorization headers** Fixed issue where adding multiple authorization headers would cause Apigee to return a `500` error. |
| **N/A** | **Updates to security, infrastructure, and libraries.** |

---
## 2025-12-05

### Announcement

On December 5th, 2025, we released an updated version of Apigee.

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **388271708** | **Security fix for Apigee infrastructure** This addresses the following vulnerability:   * CVE-2025-13426 Fixed an issue with the JavaCallout policy that could result in remote code execution. |

---
## 2025-12-04

### Feature

**Mask KVM values**

You can now turn on key value map (KVM) masking to mask values with asterisks (\*\*\*\*\*).
For more information, see [About KVM masking](https://docs.cloud.google.com/apigee/docs/api-platform/cache/key-value-maps#aboutmasking).

---
## 2025-11-17

### Announcement

On November 17, 2025, we released an updated version of Apigee (1-16-0-apigee-5).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Feature

**Secure and validate documents using WS-Security with X.509 certificates**  
  
You can now secure and validate SOAP documents using WS-Security with X.509 certificates using crypto object methods. See [Secure SOAP documents using WS-Security with X.509 certificates](https://docs.cloud.google.com/apigee/docs/api-platform/reference/javascript-object-model#cryptoobjectreference-cryptowsSecRsaSign) and [Validate SOAP documents using WS-Security with X.509 certificates](https://docs.cloud.google.com/apigee/docs/api-platform/reference/javascript-object-model#cryptoobjectreference-cryptowsSecRsaValidate).

### Security

| Bug ID | Description |
| --- | --- |
| **454672970** | **Added strict input validation to the `SetIntegrationRequest` policy** |

### Changed

**New field available in the Apigee Organization API**

With this release, a new field is added to the [Apigee Organization API](https://docs.cloud.google.com/apigee/docs/reference/apis/apigee/rest/v1/organizations#Organization). The new `caCertificates` (plural) field returns the value of the original CA certificate field and can hold additional values. The original `caCertificate` (singular) field is deprecated.

### Fixed

| Bug ID | Description |
| --- | --- |
| **N/A** | **Updates to security, infrastructure, and libraries.** |

---
## 2025-10-31

### Announcement

On October 31, 2025, we released an updated version of Apigee (1-16-0-apigee-4).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **452621774, 452381632, 441266643, 448498138** | **Security fix for Apigee infrastructure.** This addresses the following vulnerabilities:   * [CVE-2025-53864](https://nvd.nist.gov/vuln/detail/CVE-2025-53864) Updated Nimbus JWT library from 9.37.2 to 9.37.4, which introduced changes in behavior including changes to error string verbiage. * [CVE-2025-8916](https://nvd.nist.gov/vuln/detail/CVE-2025-8916) * [CVE-2025-5115](https://nvd.nist.gov/vuln/detail/CVE-2025-5115) * [CVE-2024-40094](https://nvd.nist.gov/vuln/detail/CVE-2024-53864) |

### Fixed

| Bug ID | Description |
| --- | --- |
| **448647917** | **Fixed a issue where non-SSL connections through a forward proxy could be improperly shared.** |
| **N/A** | **Updates to security, infrastructure, and libraries.** |

---
## 2025-10-29

### Feature

**Enhanced Validation for API products**

Heightened validation logic for creating and updating API products is now available. Apigee now explicitly verifies proxy and environment resources against your organization when creating and updating API products.

Please ensure that all referenced resources exist and are correctly associated with your organization to avoid validation errors.

### Feature

**Support for API-product scoped quotas**

You can now set quotas at the API product level to limit the number of requests
all API proxies in the API product can process within a specified time frame.
See
[Configuring the quota policy to use API product quota settings](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/quota-policy#configuring-the-quota-policy-to-use-api-product-quota-settings)
for information and instructions.

NOTE: API product-scoped quotas are not supported in Apigee hybrid
at this time.

### Announcement

On October 29, 2025, we released an updated version of Apigee.

---
## 2025-10-27

### Feature

**Introduction of the `target.evaluated.url` flow variable**

This release includes a new flow variable, `target.evaluated.url`,
which should be used instead of the `target.url` flow variable in
cases when the URL is dynamically constructed based on user input.

For more information, see the
[target flow variables](https://docs.cloud.google.com/apigee/docs/api-platform/reference/variables-reference#target)
documentation.

### Announcement

On October 27, 2025, we released an updated version of Apigee.

---
## 2025-10-16

### Security

| Bug ID | Description |
| --- | --- |
| **440419558, 433759657** | **Security fix for Apigee infrastructure.** This addresses the following vulnerabilities:   * [CVE-2025-22868](https://nvd.nist.gov/vuln/detail/CVE-2025-22868) * [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924) **Note**: This fix updates a Java library that is included in Apigee. Reliance on Java libraries that are included with Apigee is not supported. Those libraries are for Apigee product functionality only, and there's no guarantee that a library will be available from release to release. For more information, see [Restrictions](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/java-callout-policy#Restrictions). |

### Announcement

On October 16, 2025, we released an updated version of Apigee (1-16-0-apigee-3).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Fixed

| Bug ID | Description |
| --- | --- |
| **442501403** | **Fixed an issue that caused incorrect target latency metrics in Apigee Analytics when a TargetEndpoint is configured with a <LoadBalancer>.** |
| **437999897** | **Reduced the log level for failed geo IP lookups to address excessive log messages for private IP addresses.** |
| **436323210** | **Fixed ingress cert keys to allow both `tls.key`/`key` and `tls.crt`/`cert`.** |
| **438192028** | **Updated the geolocation database to mitigate stale IP-to-location mappings.** |
| **N/A** | **Updates to security infrastructure and libraries.** |

---
## 2025-10-14

### Deprecated

**Removal of deprecated Gemini Code Assist `@Apigee` tool.**

The Gemini Code Assist `@Apigee` tool is shut down as of October 14, 2025.

See [Gemini Code Assist @Apigee tool deprecation](https://docs.cloud.google.com/apigee/docs/deprecations/apigee-tool) for information.

---
## 2025-10-09

### Deprecated

**Deprecation of the Gemini Code Assist `@Apigee` tool.**

The Gemini Code Assist `@Apigee` tool is deprecated and will be shut down as of October 14, 2025.

See [Gemini Code Assist @Apigee tool deprecation](https://docs.cloud.google.com/apigee/docs/deprecations/apigee-tool) for information.

---
## 2025-10-07

### Breaking

**Previously unreported customer DNS misconfigurations now result in DNS errors**

Apigee removed the automatic DNS fallback functionality that was in 1-16-0-apigee-2. This removal surfaces customer DNS misconfigurations that previously did not show as DNS errors.

See [Known Issue 445936920](https://docs.cloud.google.com/apigee/docs/release/known-issues#445936920).

---
## 2025-09-12

### Announcement

On September 12, 2025, we released an updated version of Apigee (1-16-0-apigee-2).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **N/A** | **Security fix for `apigee-runtime`.** |

---
## 2025-09-11

### Changed

**API hub navigation update**

The **API hub** section is now moved to the top level of the Apigee left navigation menu. This change improves discoverability and access to the API hub features.

---
## 2025-09-09

### Announcement

On September 9, 2025, we released an updated version of Apigee (1-16-0-apigee-1).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Changed

| Bug ID | Description |
| --- | --- |
| **N/A** | **Updates to security infrastructure and libraries.** |

---
## 2025-09-04

### Announcement

On September 4, 2025, we released an updated version of Apigee.

### Feature

**Apigee policies for LLM/GenAI workloads are Generally Available (GA)**

Four new Apigee policies supporting LLM/GenAI workloads are now [GA](https://cloud.google.com/products#product-launch-stages):

* [SemanticCacheLookup policy](https://cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-lookup-policy)
* [SemanticCachePopulate policy](https://cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-populate-policy)
* [SanitizeUserPrompt](https://cloud.google.com/apigee/docs/api-platform/reference/policies/sanitize-user-prompt-policy)
* [SanitizeModelResponse](https://cloud.google.com/apigee/docs/api-platform/reference/policies/sanitize-user-prompt-policy)

The Apigee semantic caching policies enable intelligent response reuse based on semantic similarity. Using these policies in your Apigee API proxies can minimize redundant backend API calls, reduce latency, and lower operational costs. With this release, the semantic caching policies support URL templating, enabling the use of variables for AI model endpoint values.

The Model Armor policies protect your AI applications by sanitizing user prompts to and responses from large language models (LLMs). Using these policies in your Apigee API proxies can mitigate the risks associated with LLM usage by leveraging Model Armor to detect prompt injection, prevent jailbreak attacks, apply responsible AI filters, filter malicious URLs, and protect sensitive data.

For more information on using these policies in your Apigee API proxies, see:

* [Get started with semantic caching policies](https://cloud.google.com/apigee/docs/api-platform/tutorials/using-semantic-caching-policies)
* [Get started with Apigee Model Armor policies](https://cloud.google.com/apigee/docs/api-platform/tutorials/using-model-armor-policies)

---
## 2025-09-03

### Announcement

On September 3, 2025, we released an updated version of Apigee.

### Feature

**Apigee Server-Sent Events (SSE) and EventFlows are supported for use with the Apigee Extension Processor.**

The Apigee SSE feature enables continuous response streaming from server-sent event (SSE) endpoints to clients in real time. To learn more about this feature, see [Streaming server-sent events](https://cloud.google.com/apigee/docs/api-platform/develop/server-sent-events).

The Apigee Extension Processor is a [traffic extension](https://cloud.google.com/service-extensions/docs/overview#integration-lb) that lets you use Cloud Load Balancing to send callouts from the data processing path of the application load balancer to the Apigee Extension Processor. To learn more, see the [Apigee Extension Processor overview](https://cloud.google.com/apigee/docs/api-platform/service-extensions/extension-processor-overview).

---
## 2025-08-27

### Announcement

On August 27, 2025, we released an updated version of Apigee (1-15-0-apigee-9).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Security

| Bug ID | Description |
| --- | --- |
| **427752569** | **Security fix for Apigee infrastructure.** This addresses the following vulnerabilities:  * [CVE-2025-22872](https://nvd.nist.gov/vuln/detail/CVE-2025-22872) * [CVE-2025-22870](https://nvd.nist.gov/vuln/detail/CVE-2025-22870) * [CVE-2025-22868](https://nvd.nist.gov/vuln/detail/CVE-2025-22868) * [CVE-2025-22869](https://nvd.nist.gov/vuln/detail/CVE-2025-22869) |

### Fixed

| Bug ID | Description |
| --- | --- |
| **420901514** | **Enhanced WebSocket authentication.** |
| **429245088** | **Implemented option to override endpoints in the PublishMessage policy.** |
| **405039175** | **Resolved issue causing duplicate x-b3-\* headers when Distributed Trace is enabled.** |
| **378686709** | **Resolved issue causing unexpected `404` errors when using wildcards in proxy basepaths.** |
| **429245268** | **Implemented option to override endpoints in the MessageLogging policy.** |
| **N/A** | **Updates to security infrastructure and libraries.** |

---
## 2025-08-04

### Announcement

On August 4, 2025, we released an updated version of Apigee (1-15-0-apigee-8).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Feature

**Server-sent events and EventFlows are [Generally Available (GA)](https://cloud.google.com/products#product-launch-stages)**

Apigee supports continuous response streaming from server-sent event (SSE) endpoints to clients in real time. The Apigee SSE feature is useful for handling large language model (LLM) APIs that operate most effectively by streaming their responses back to the client. SSE streaming reduces latency, and clients can receive response data as soon as it is generated by an LLM. This feature supports the use of AI agents that operate in real time environments, such as customer service bots or workflow orchestrators. For more information, see [Streaming server-sent events](https://cloud.google.com/apigee/docs/api-platform/develop/server-sent-events).

Streaming from SSE endpoints is available in Apigee and in Apigee hybrid v1.15.0 and newer.

### Fixed

| Bug ID | Description |
| --- | --- |
| **435620966** | **Fixed a regression that occurred when upgrading from ASM 1.22 to 1.23 that resulted in 503 errors.** |
| **422195061** | **Enhanced cache lookup performance.** |
| **269573358** | **Resolved issue with OASValidation policy schema references for parameters without body validation** The OASValidation policy correctly resolves and validates schemas passed by reference (`$ref`) for header, path, and query parameters, even when the <ValidateMessageBody> flag is set to `false`. |
| **421141062** | **Increased OAS validation limit to 20MB in JSON payloads to prevent validation failures.** |
| **417200603** | **Improved API connection stability to prevent premature timeouts for long-running requests.** |
| **423597917** | **`POST` operations for AppGroupApp keys updated** `POST` operations for AppGroup app keys now insert scopes and attributes instead of appending these values. This behavior is consistent with `POST` operations for companies in Apigee Edge for Public Cloud. |
| **390234048** | **Resolved issue resulting in missing fields in API responses for Monetization rate plans** The `createdAt` and `lastModifiedAt` fields are now present in responses from the `organizations.apiproducts.rateplans` API. |
| **422757662** | **Reverted problematic commit regarding X-b3 trace headers send when using distributed tracing.** |
| **409048431** | **Fixed a SAML signature verification bypass vulnerability.** |
| **N/A** | **Updates to security infrastructure and libraries.** |

---
## 2025-07-30

### Announcement

On July 30, 2025 we began redirecting the following Apigee Classic UI navigation items to Apigee UI in the Google Cloud console:

* Develop > API Proxies
* Develop > Shared Flows
* Develop > Offline Debug

See [Apigee UI in Cloud console navigation](https://cloud.google.com/apigee/docs/api-platform/fundamentals/ui-overview#console-compare) for a mapping of each Classic Apigee UI feature page to its location in the Apigee UI in Cloud console.

See [Apigee Classic UI shutdown](https://cloud.google.com/apigee/docs/deprecations/apigee-classic-ui) for details on shutdown dates.

If you require more time to transition to the Google Cloud console, submit the [exception request form](https://docs.google.com/forms/d/e/1FAIpQLSedFe2Pj2f9B8YxD7cgWOyf8-IjRA8IhRZpZ2jXMZ9DU1uz1g/viewform) by Aug 15, 2025.

---
## 2025-07-28

### Announcement

On July 28, 2025, we released an updated version of Apigee (1-15-0-apigee-7).

**Note:** This release has been rolled back to address am issue. See entry for [August 4, 2025](https://cloud.google.com/apigee/docs/release-notes#August_04_2025) for the updated version number and payload.

### Feature

**Server-sent events and EventFlows are [Generally Available (GA)](https://cloud.google.com/products#product-launch-stages)**

Apigee supports continuous response streaming from server-sent event (SSE) endpoints to clients in real time. The Apigee SSE feature is useful for handling large language model (LLM) APIs that operate most effectively by streaming their responses back to the client. SSE streaming reduces latency, and clients can receive response data as soon as it is generated by an LLM. This feature supports the use of AI agents that operate in real time environments, such as customer service bots or workflow orchestrators. For more information, see [Streaming server-sent events](https://cloud.google.com/apigee/docs/api-platform/develop/server-sent-events).

Streaming from SSE endpoints is available in Apigee and in Apigee hybrid v1.15.0 and newer.

### Fixed

| Bug ID | Description |
| --- | --- |
| **422195061** | **Enhanced cache lookup performance.** |
| **269573358** | **Resolved issue with OASValidation policy schema references for parameters without body validation** The OASValidation policy correctly resolves and validates schemas passed by reference (`$ref`) for header, path, and query parameters, even when the <ValidateMessageBody> flag is set to `false`. |
| **421141062** | **Increased OAS validation limit to 20MB in JSON payloads to prevent validation failures.** |
| **417200603** | **Improved API connection stability to prevent premature timeouts for long-running requests.** |
| **423597917** | **`POST` operations for AppGroupApp keys updated** `POST` operations for AppGroup app keys now insert scopes and attributes instead of appending these values. This behavior is consistent with `POST` operations for companies in Apigee Edge for Public Cloud. |
| **390234048** | **Resolved issue resulting in missing fields in API responses for Monetization rate plans** The `createdAt` and `lastModifiedAt` fields are now present in responses from the `organizations.apiproducts.rateplans` API. |
| **422757662** | **Reverted problematic commit regarding X-b3 trace headers send when using distributed tracing.** |
| **409048431** | **Fixed a SAML signature verification bypass vulnerability.** |
| **N/A** | **Updates to security infrastructure and libraries.** |

---
## 2025-07-24

### Announcement

On July 24, 2025 we began redirecting the following Apigee Classic UI navigation items to Apigee UI in the Google Cloud console:

* Publish > Portals

See [Apigee UI in Cloud console navigation](https://cloud.google.com/apigee/docs/api-platform/fundamentals/ui-overview#console-compare) for a mapping of each Classic Apigee UI feature page to its location in the Apigee UI in Cloud console.

See [Apigee Classic UI shutdown](https://cloud.google.com/apigee/docs/deprecations/apigee-classic-ui) for details on shutdown dates.

If you require more time to transition to the Google Cloud console, submit the [exception request form](https://docs.google.com/forms/d/e/1FAIpQLSedFe2Pj2f9B8YxD7cgWOyf8-IjRA8IhRZpZ2jXMZ9DU1uz1g/viewform) by Aug 15, 2025.

---
## 2025-06-03

### Announcement

On June 3, 2025, we released an updated version of Apigee.

### Feature

**Apigee API hub is enabled for new Apigee organizations in supported regions.**

With this release, we are enabling [Apigee API hub](https://cloud.google.com/apigee/docs/apihub/what-is-api-hub) for new Apigee organizations [in regions where API hub is supported](https://cloud.google.com/apigee/docs/locations#available-apigee-api-analytics-regions). All new Apigee organizations, including hybrid organizations, that select an API hub-supported region *for their Apigee Analytics region* during provisioning will have access to API hub features at no additional cost.

API hub allows you to view, organize, and manage all of the APIs in your Apigee organization in one central location. To learn more, see [What is Apigee API hub?](https://cloud.google.com/apigee/docs/apihub/what-is-api-hub)

No action on your part is required to provision API hub for your organization, with the following exceptions:

* If your Apigee organization has Data Residency or VPC Service Controls enabled, you must configure your API hub instance manually to support these services. See [VPC Service Controls for API hub](https://cloud.google.com/apigee/docs/apihub/vpc-service-control) and [API hub and data residency](https://cloud.google.com/apigee/docs/apihub/locations#drz-api-hub) for more information.
* If your Apigee organization uses Customer-Managed Encryption Keys (CMEK), you must deprovision the Apigee API hub instance provided by default and recreate it to support CMEK. See [Deprovision Apigee API hub](https://cloud.google.com/apigee/docs/apihub/deprovision) and [Provision API hub in the Cloud console](https://cloud.google.com/apigee/docs/apihub/provision) for step-by-step instructions.

Contact [Google Cloud Support](https://cloud.google.com/apigee/docs/support/getting-started-with-support) for questions or assistance.

---
## 2025-06-02

### Announcement

On June 2, 2025, we released an updated version of Apigee (1-15-0-apigee-5).

**Note:** Rollouts of this release began today and may take four or more business days to be completed across all Google Cloud zones. Your instances may not have the features and fixes available until the rollout is complete.

### Feature

**New flow variables available for VerifyAPIKey policy**

Two new flow variables have been added to the [VerifyAPIKey](https://cloud.google.com/apigee/docs/api-platform/reference/policies/verify-api-key-policy) policy.

* `app_group_app`
* `app_group_name`

To learn more, see [Using flow variables](https://cloud.google.com/apigee/docs/api-platform/fundamentals/introduction-flow-variables).

### Fixed

| Bug ID | Description |
| --- | --- |
| **410670597** | **Fixed the proxy response count metric (`proxy/response_count`) for EventFlow-enabled streaming proxies.** |
| **375360455** | **Resolved issues with connection termination when using HTTP streaming** Added automatic retries for connection reset due to upstream services. |
| **N/A** | **Updates to security infrastructure and libraries.** |
| **N/A** | **`x-b3` trace headers will be sent only when distributed tracing is enabled.** In previous releases Apigee was sending `x-b3` trace headers even when distributed tracing was disabled. This was an unexpected behavior which is fixed in this release. |

BigQuery
--------

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Node.js

### Changes for [@google-cloud/bigquery](https://github.com/googleapis/nodejs-bigquery)

#### [8.1.0](https://github.com/googleapis/nodejs-bigquery/compare/v8.0.0...v8.1.0) (2025-05-29)

##### Features

* Job creation mode GA ([#1480](https://github.com/googleapis/nodejs-bigquery/issues/1480)) ([b51359a](https://github.com/googleapis/nodejs-bigquery/commit/b51359a61d93a5d9cff729221f457a50a5c7a52f))
* Support per-job reservation assignment ([#1477](https://github.com/googleapis/nodejs-bigquery/issues/1477)) ([8151e72](https://github.com/googleapis/nodejs-bigquery/commit/8151e72bb1e149f6f36f7acdba25629d208b1074))

### Go

### Changes for [bigquery/storage/apiv1beta1](https://github.com/googleapis/google-cloud-go/tree/main/bigquery/storage/apiv1beta1)

#### [1.69.0](https://github.com/googleapis/google-cloud-go/compare/bigquery/v1.68.0...bigquery/v1.69.0) (2025-05-27)

##### Features

* **bigquery/analyticshub:** Add support for Analytics Hub & Marketplace Integration ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery/analyticshub:** Adding allow\_only\_metadata\_sharing to Listing resource ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery/analyticshub:** Adding CommercialInfo message to the Listing and Subscription resources ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery/analyticshub:** Adding delete\_commercial and revoke\_commercial to DeleteListingRequest and RevokeSubscriptionRequest ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery/analyticshub:** Adding DestinationDataset to the Subscription resource ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery/analyticshub:** Adding routine field to the SharedResource message ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **bigquery:** Add support for dataset view and update modes ([#12290](https://github.com/googleapis/google-cloud-go/issues/12290)) ([7c1f961](https://github.com/googleapis/google-cloud-go/commit/7c1f9616b7ea95436582eb3c40c94e6bd9b48610))
* **bigquery:** Job creation mode GA ([#12225](https://github.com/googleapis/google-cloud-go/issues/12225)) ([1d8990d](https://github.com/googleapis/google-cloud-go/commit/1d8990dbf2563a5fbc96769ac9c6ea4ed06b239e))

### Python

### Changes for [google-cloud-bigquery](https://github.com/googleapis/python-bigquery)

#### [3.34.0](https://github.com/googleapis/python-bigquery/compare/v3.33.0...v3.34.0) (2025-05-27)

##### Features

* Job creation mode GA ([#2190](https://github.com/googleapis/python-bigquery/issues/2190)) ([64cd39f](https://github.com/googleapis/python-bigquery/commit/64cd39fb395c4a03ef6d2ec8261e1709477b2186))

##### Bug Fixes

* **deps:** Update all dependencies ([#2184](https://github.com/googleapis/python-bigquery/issues/2184)) ([12490f2](https://github.com/googleapis/python-bigquery/commit/12490f2f03681516465fc34217dcdf57000f6fdd))

##### Documentation

* Update query.py ([#2192](https://github.com/googleapis/python-bigquery/issues/2192)) ([9b5ee78](https://github.com/googleapis/python-bigquery/commit/9b5ee78f046d9ca3f758eeca6244b8485fe35875))
* Use query\_and\_wait in the array parameters sample ([#2202](https://github.com/googleapis/python-bigquery/issues/2202)) ([28a9994](https://github.com/googleapis/python-bigquery/commit/28a9994792ec90a6a4d16835faf2137c09c0fb02))

### Feature

In the navigation menu, you can now go to **Settings** and select **Configuration settings** to [customize the BigQuery Studio experience](https://cloud.google.com/bigquery/docs/bigquery-web-ui#navigation_menu) for users within the selected project or organization. This is achieved by showing or hiding user interface elements. This feature is in [preview](https://cloud.google.com/products#product-launch-stages).

### Feature

BigQuery now supports using [Spanner external datasets](https://cloud.google.com/bigquery/docs/spanner-external-datasets) with [authorized views](https://cloud.google.com/bigquery/docs/authorized-views), [authorized routines](https://cloud.google.com/bigquery/docs/authorized-routines), and [Cloud resource connections](https://cloud.google.com/bigquery/docs/create-cloud-resource-connection). This feature is [generally available](https://cloud.google.com/products?e=48754805&hl=en#product-launch-stages) (GA).

### Feature

The [`CREATE EXTERNAL TABLE`](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_external_table_statement) and [`LOAD DATA`](https://cloud.google.com/bigquery/docs/reference/standard-sql/load-statements) statements now support the following options in [preview](https://cloud.google.com/products/#product-launch-stages):

* `time_zone`: specify a time zone to use when loading data
* `date_format`, `datetime_format`, `time_format`, and `timestamp_format`: define how date and time values are formatted in your source files

### Feature

In the BigQuery console, in the **Welcome** tab, you can now try the [Apache Spark demo notebook](https://cloud.google.com/bigquery/docs/bigquery-web-ui#run_spark_notebook_demo_guide) that walks you through the basics of Spark notebook and showcases [serverless Spark in BigQuery](https://cloud.google.com/bigquery/docs/use-spark). This feature is [generally available](https://cloud.google.com/products#product-launch-stages) (GA).

Bigtable
--------

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Node.js

### Changes for [@google-cloud/bigtable](https://github.com/googleapis/nodejs-bigtable)

#### [6.1.0](https://github.com/googleapis/nodejs-bigtable/compare/v6.0.0...v6.1.0) (2025-05-30)

##### Features

* Add full support for the universe domain ([#1604](https://github.com/googleapis/nodejs-bigtable/issues/1604)) ([4562e23](https://github.com/googleapis/nodejs-bigtable/commit/4562e2329e734c0c9d9f00cfa83aa2be13e9a7fe))

Cloud Composer
--------------

### Feature

Improved the startup times of Airflow workers for environments that have a large number of custom PyPI packages installed.

This change rolls out gradually. In this release, it's available in asia-east1, asia-northeast2, asia-south1, europe-north1, europe-west3, us-east1, us-south1, and us-west2 regions.

### Changed

*(Cloud Composer 3)* If a VPC network is attached to an environment, then all DNS addresses accessed by the Airflow components of the environment are resolved using the Cloud DNS configuration of the VPC network. In particular, Airflow workers that execute DAGs will resolve DNS addresses in this way.

### Changed

*(Cloud Composer 3)* All newly created private DNS zones are immediately visible to a Cloud Composer environment. Previously, re-attaching a VPC network was required.

### Fixed

*(Cloud Composer 3)* It's now possible to use [zones with cross-project binding](http://cloud.google.com/dns/docs/zones/cross-project-binding). Before this change, cross-project bound zones weren't supported in Cloud Composer 3.

### Changed

*(Cloud Composer 2)* In Cloud Composer versions 2.11.5 and later, log processing is switching to using OpenTelemetry instead of Fluentd.

This change was [announced previously](https://cloud.google.com/composer/docs/release-notes#May_14_2025) and is gradually rolling out over several releases. In this release, it's available in the following regions: asia-east1, asia-east2, asia-northeast2, asia-northeast3, asia-south2, asia-southeast2, australia-southeast1, australia-southeast2, europe-central2, europe-north1, europe-north2, europe-southwest1, europe-west, europe-west10, europe-west12, europe-west6, europe-west8, europe-west9, me-central1, me-central2, me-west1, northamerica-northeast2, northamerica-south1, southamerica-east1, southamerica-west1, us-east5, us-south1, us-west, and us-west3.

### Changed

New [Airflow builds](https://cloud.google.com/composer/docs/composer-versions#images-composer-3) are available in Cloud Composer 3:

* [composer-3-airflow-2.10.5-build.5](https://cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-5) (default)
* [composer-3-airflow-2.9.3-build.25](https://cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-9-3-build-25)

### Changed

New [images](https://cloud.google.com/composer/docs/composer-versions#images-composer-2) are available in Cloud Composer 2:

* [composer-2.13.3-airflow-2.10.5](https://cloud.google.com/composer/docs/versions-packages#composer-2-13-3-airflow-2-10-5) (default)
* [composer-2.13.3-airflow-2.9.3](https://cloud.google.com/composer/docs/versions-packages#composer-2-13-3-airflow-2-9-3)

### Deprecated

Cloud Composer version 2.8.1 has reached its [end of support period](https://cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support).

Cloud Data Fusion
-----------------

### Changed

The [Salesforce plugin](https://cloud.google.com/data-fusion/docs/how-to/configure-salesforce-batch-source) version 1.6.10 is available in Cloud Data Fusion versions 6.10.1 and 6.11.0. This release includes the following changes:

* Upgraded Salesforce API version from 53.0 to 62.0 ([PLUGIN-1891](https://cdap.atlassian.net/browse/PLUGIN-1891)).
* Added a retry mechanism for all Salesforce API calls from the Salesforce plugin ([PLUGIN-1892](https://cdap.atlassian.net/browse/PLUGIN-1892)).

Cloud Monitoring
----------------

### Feature

You can now add treemap widgets to your custom dashboards. Treemaps display the
most recent value of aggregated data as a series of nested rectangles, the
color saturation of a rectangle is proportional to the represented value.
For more information, see the following:

* [Display the most recent value as a treemap](https://cloud.google.com/monitoring/charts#dashboard_with_a_treemap_widget)
* [API: Dashboard with a Treemap widget](https://cloud.google.com/monitoring/dashboards/api-examples#dashboard_with_a_treemap_widget)

Cloud Storage
-------------

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Go

### Changes for [storage/internal/apiv2](https://github.com/googleapis/google-cloud-go/tree/main/storage/internal/apiv2)

#### [1.55.0](https://github.com/googleapis/google-cloud-go/compare/storage/v1.54.0...storage/v1.55.0) (2025-05-29)

##### Features

* **storage/control:** Add Client Libraries Storage IntelligenceConfig ([2aaada3](https://github.com/googleapis/google-cloud-go/commit/2aaada3fb7a9d3eaacec3351019e225c4038646b))
* **storage/internal:** Add IpFilter to Bucket ([#12309](https://github.com/googleapis/google-cloud-go/issues/12309)) ([d8ae687](https://github.com/googleapis/google-cloud-go/commit/d8ae6874a54b48fce49968664f14db63c055c6e2))
* **storage/internal:** Add Object.Retention message ([d8ae687](https://github.com/googleapis/google-cloud-go/commit/d8ae6874a54b48fce49968664f14db63c055c6e2))

##### Bug Fixes

* **storage:** Add EnableNewAuthLibrary internalOption to HTTP newClient ([#12320](https://github.com/googleapis/google-cloud-go/issues/12320)) ([0036073](https://github.com/googleapis/google-cloud-go/commit/0036073affee5451894654a983fba6b2638433cb))
* **storage:** Migrate oauth2/google usages to cloud.google.com/go/auth ([#11191](https://github.com/googleapis/google-cloud-go/issues/11191)) ([3a22349](https://github.com/googleapis/google-cloud-go/commit/3a22349c1ba6a192d70269f77e5804a9957aa572))
* **storage:** Omit check on MultiRangeDownloader ([#12342](https://github.com/googleapis/google-cloud-go/issues/12342)) ([774621c](https://github.com/googleapis/google-cloud-go/commit/774621c5baa5110f57fe79d817143416bd671d1e))
* **storage:** Retry url.Error and net.OpErrors when they wrap an io.EOF ([#12289](https://github.com/googleapis/google-cloud-go/issues/12289)) ([080f6b0](https://github.com/googleapis/google-cloud-go/commit/080f6b05c5e8bd5baaef71ed47f8d54c695f63d3))

##### Documentation

* **storage/internal:** Add explicit Optional annotations to fields that have always been treated as optional ([d8ae687](https://github.com/googleapis/google-cloud-go/commit/d8ae6874a54b48fce49968664f14db63c055c6e2))
* **storage/internal:** Add note that Bucket.project output format is always project number format ([d8ae687](https://github.com/googleapis/google-cloud-go/commit/d8ae6874a54b48fce49968664f14db63c055c6e2))
* **storage/internal:** Add note that managedFolders are supported for GetIamPolicy and SetIamPolicy ([d8ae687](https://github.com/googleapis/google-cloud-go/commit/d8ae6874a54b48fce49968664f14db63c055c6e2))

Compute Engine
--------------

### Feature

**Preview**: The general-purpose C4D machine series offers bare metal (`-metal`) machine types with 384 vCPUs. Bare metal instances let you create an instance with direct access to the machine's CPU and memory, without a virtualization layer in the middle. To learn more, see [C4D machine series](https://cloud.google.com/compute/docs/general-purpose-machines#c4d_series). For information about bare metal instances, including regional availability, see [Bare metal instances on Compute Engine](https://cloud.google.com/compute/docs/instances/bare-metal-instances).

Container Optimized OS
----------------------

### Changed

### cos-dev-125-19071-0-0

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.92](https://cos.googlesource.com/third_party/kernel/+/1c5a7e09f4791a79a02ae7d83967cd3e13b12755 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/19071.0.0/lakitu/gpu_driver_versions.textproto) |

### Changed

Upgraded google-guest-agent to 20250327.00. This included
new services like `google-guest-compat-manager.service` and
`google-guest-agent-manager.service` and new binaries like
`google_guest_compat_manager`, `gce_metadata_script_runner`,
`google_guest_agent_manager`, `ggactl_plugin_cleanup` and
`gce_compat_metadata_script_runner`.

### Changed

Updated the Linux kernel to v6.6.92.

### Feature

Supported NVIDIA MFT Tools.

### Feature

Injected IMEX channel char device for GB200 GPUs.

### Fixed

Updated cos-gpu-installer to v2.5.2: Added support for OTHER/NO\_GPU cases to enable GPU driver preloading on the ARM64 architecture and added support for IMEX Driver configuration installation for NVIDIA\_GB200 machine.

### Fixed

Upgraded app-admin/google-guest-configs to v20250516.00.

### Fixed

Fixed docker MTU mismatch.

### Fixed

Upgraded chromeos-base/chromeos-common-script to v0.0.1-r665.

### Fixed

Upgraded chromeos-base/google-breakpad to v2025.05.22.184901-r240.

### Fixed

Upgraded chromeos-base/session\_manager-client to v0.0.1-r2830.

### Fixed

Upgraded chromeos-base/power\_manager-client to v0.0.1-r2969.

### Fixed

Upgraded chromeos-base/shill-client to v0.0.1-r4866.

### Fixed

Upgraded chromeos-base/debugd-client to v0.0.1-r2734.

### Fixed

Upgraded sys-apps/rootdev to v0.0.1-r51.

### Fixed

Upgraded dev-lang/go to v1.23.9.

### Fixed

Upgraded sys-apps/dbus to v1.16.2-r197.

### Fixed

Upgraded sys-apps/less to v678.

### Fixed

Upgraded dev-db/sqlite to v3.49.2.

### Security

Fixed CVE-2024-23337 in app-misc/jq.

### Security

Upgraded net-misc/curl to version 8.12.1. This fixes CVE-2025-0167.

### Security

Fixed CVE-2025-46836 in sys-apps/net-tools

### Security

Fixed CVE-20250-3198 in sys-libs/bintuils-libs.

### Security

Fixed KCTF-3f98113 in the Linux kernel.

### Changed

Runtime sysctl changes:

* Changed: fs.file-max: 811729 -> 811798
* Changed: net.ipv6.conf.docker0.mtu: 1500 -> 1460

### Changed

### cos-117-18613-263-24

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.87](https://cos.googlesource.com/third_party/kernel/+/d7d9a34e59a967bd31420a1a629853632fc7d3a0 ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18613.263.24/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated cos-gpu-installer to v2.5.2: Added support for OTHER/NO\_GPU cases to enable GPU driver preloading on the ARM64 architecture and added support for IMEX Driver configuration installation for NVIDIA\_GB200 machine.

### Fixed

Upgraded sys-apps/less to v678.

### Security

Fixed CVE-2024-23337 in app-misc/jq.

### Security

Fixed CVE-2024-43840 in the Linux kernel.

### Security

Fixed KCTF-3f98113 in the Linux kernel.

### Security

Fixed KCTF-8478a72 in the Linux kernel.

### Changed

### cos-113-18244-382-29

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.134](https://cos.googlesource.com/third_party/kernel/+/e99d24367a9c6985bc9c997c6f3a053c2a7e2eff ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/18244.382.29/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated cos-gpu-installer to v2.5.2: Added support for OTHER/NO\_GPU cases to enable GPU driver preloading on the ARM64 architecture and added support for IMEX Driver configuration installation for NVIDIA\_GB200 machine.

### Fixed

Upgraded sys-apps/less to v678.

### Security

Fixed CVE-2024-23337 in app-misc/jq.

### Security

Fixed CVE-2024-36927 in the Linux kernel.

### Security

Fixed KCTF-3f98113 in the Linux kernel.

### Security

Fixed KCTF-8478a72 in the Linux kernel.

### Changed

### cos-121-18867-90-38

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.6.87](https://cos.googlesource.com/third_party/kernel/+/7217e46094ce6bf030248161190afe8b3d8678e8 ) | v27.5.1 | v2.0.4 | [See List](https://storage.googleapis.com/cos-tools/18867.90.38/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated cos-gpu-installer to v2.5.2: Added support for OTHER/NO\_GPU cases to enable GPU driver preloading on the ARM64 architecture and added support for IMEX Driver configuration installation for NVIDIA\_GB200 machine.

### Fixed

Upgraded sys-apps/less to v678.

### Security

Fixed CVE-2024-23337 in app-misc/jq.

### Security

Fixed KCTF-3f98113 in the Linux kernel.

### Security

Fixed KCTF-8478a72 in the Linux kernel.

### Changed

### cos-109-17800-519-18

|  |  |  |  |
| --- | --- | --- | --- |
| Kernel | Docker | Containerd | [GPU Drivers](https://cloud.google.com/container-optimized-os/docs/how-to/run-gpus) |
| [COS-6.1.135](https://cos.googlesource.com/third_party/kernel/+/2e89dc9fc1cfcb0184104491d7f412eee640086b ) | v24.0.9 | v1.7.27 | [See List](https://storage.googleapis.com/cos-tools/17800.519.18/lakitu/gpu_driver_versions.textproto) |

### Fixed

Updated cos-gpu-installer to v2.5.2: Added support for OTHER/NO\_GPU cases to enable GPU driver preloading on the ARM64 architecture and added support for IMEX Driver configuration installation for NVIDIA\_GB200 machine.

### Fixed

Upgraded sys-apps/less to v678.

### Security

Fixed CVE-2024-26783 in the Linux kernel.

### Security

Fixed KCTF-3f98113 in the Linux kernel.

### Security

Fixed KCTF-8478a72 in the Linux kernel.

Google Cloud Architecture Center
--------------------------------

### Feature

(New guide) [Optimize AI and ML workloads with Google Cloud Managed Lustre](https://cloud.google.com/architecture/optimize-ai-ml-workloads-managed-lustre): Shows how to use Managed Lustre to optimize the performance of AI and ML workloads.

Policy Controller
-----------------

### Changed

Policy Controller version 1.20.4 is now available.

Pub/Sub
-------

### Libraries

A weekly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Python

### Changes for [google-cloud-pubsub](https://github.com/googleapis/python-pubsub)

#### [2.29.1](https://github.com/googleapis/python-pubsub/compare/v2.29.0...v2.29.1) (2025-05-23)

##### Bug Fixes

* Remove setup.cfg configuration for creating universal wheels ([#1376](https://github.com/googleapis/python-pubsub/issues/1376)) ([60639c4](https://github.com/googleapis/python-pubsub/commit/60639c4928105ae8a72c8e37b1f48f75cc2ffcc3))

##### Documentation

* **sample:** Add samples for topic and subscription SMTs ([#1386](https://github.com/googleapis/python-pubsub/issues/1386)) ([4d072e0](https://github.com/googleapis/python-pubsub/commit/4d072e088b59f692dc3d59c3197a2993c125917e))
* Update documentation for JavaScriptUDF to indicate that the `message_id` metadata field is optional instead of required ([#1380](https://github.com/googleapis/python-pubsub/issues/1380)) ([be90054](https://github.com/googleapis/python-pubsub/commit/be9005412fea06bea917c8b6861546b7e6c62a1e))
* Update readme links ([#1409](https://github.com/googleapis/python-pubsub/issues/1409)) ([77ba05d](https://github.com/googleapis/python-pubsub/commit/77ba05d4ba5b84a25c1a07c5397bbc184fa6041d))

### Feature

General availability: Pub/Sub now offers Single Message Transforms (SMTs) that enable lightweight modifications to message data and attributes directly within Pub/Sub. SMTs can be set as properties of topics or subscriptions. The change is being rolled out in a phased manner over the rest of the week. For more information about SMTs, see [Single Message Transforms (SMTs) overview](https://cloud.google.com/pubsub/docs/smts/smts-overview).

Spanner
-------

### Feature

BigQuery now supports using [Spanner external datasets](https://cloud.google.com/bigquery/docs/spanner-external-datasets) with [authorized views](https://cloud.google.com/bigquery/docs/authorized-views), [authorized routines](https://cloud.google.com/bigquery/docs/authorized-routines), and [Cloud resource connections](https://cloud.google.com/bigquery/docs/create-cloud-resource-connection). This feature is [generally available](https://cloud.google.com/products?e=48754805&hl=en#product-launch-stages) (GA).

### Libraries

A monthly digest of client library updates from across the [Cloud SDK](https://cloud.google.com/sdk).

### Go

### Changes for [spanner/admin/database/apiv1](https://github.com/googleapis/google-cloud-go/tree/main/spanner/admin/database/apiv1)

#### [1.81.0](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.80.0...spanner/v1.81.0) (2025-05-09)

##### Features

* **spanner/spansql:** Add support for DROP SEARCH INDEX and ALTER SEARCH INDEX ([#11961](https://github.com/googleapis/google-cloud-go/issues/11961)) ([952cd7f](https://github.com/googleapis/google-cloud-go/commit/952cd7fd419af9eb74f5d30a111ae936094b0645))

##### Bug Fixes

* **spanner:** Row mismatch in SelectAll using custom type ([#12222](https://github.com/googleapis/google-cloud-go/issues/12222)) ([ce6a23a](https://github.com/googleapis/google-cloud-go/commit/ce6a23a45fe66cc12e1b5014d2d45f1968ddc067))

#### [1.81.1](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.81.0...spanner/v1.81.1) (2025-05-15)

##### Features

* **spanner:** Add support of AFE and GRPC metrics in client-side metrics ([#12067](https://github.com/googleapis/google-cloud-go/issues/12067)) ([7b77038](https://github.com/googleapis/google-cloud-go/commit/7b77038eb4afe31b1a0d42f7c35aeabce0f48810))

#### [1.82.0](https://github.com/googleapis/google-cloud-go/compare/spanner/v1.81.1...spanner/v1.82.0) (2025-05-20)

##### Features

* **spanner/admin/database:** Add throughput\_mode to UpdateDatabaseDdlRequest to be used by Spanner Migration Tool. See https ([#12287](https://github.com/googleapis/google-cloud-go/issues/12287)) ([2a9d8ee](https://github.com/googleapis/google-cloud-go/commit/2a9d8eec71a7e6803eb534287c8d2f64903dcddd))

### Java

### Changes for [google-cloud-spanner](https://github.com/googleapis/java-spanner)

#### [6.92.0](https://github.com/googleapis/java-spanner/compare/v6.91.1...v6.92.0) (2025-04-29)

* **spanner:** Do not export metrics during shutdown if prev export was less than 30 seconds ago ([#12266](https://github.com/googleapis/google-cloud-go/issues/12266)) ([8ad7511](https://github.com/googleapis/google-cloud-go/commit/8ad75111433be5424f9fff8aafd73463cb467734))
* **spanner:** Fix invalid trace in case of skipping trailers ([#12235](https://github.com/googleapis/google-cloud-go/issues/12235)) ([e54c439](https://github.com/googleapis/google-cloud-go/commit/e54c4398831b5a1c2998f9e8d159f0118aee1d0b))
  ### Changes for [google-cloud-spanner](https://github.com/googleapis/java-spanner)
  #### [6.94.0](https://github.com/googleapis/java-spanner/compare/v6.93.0...v6.94.0) (2025-05-21)

##### Features

* [Internal] client-side metrics for afe latency and connectivity error ([#3819](https://github.com/googleapis/java-spanner/issues/3819)) ([a8dba0a](https://github.com/googleapis/java-spanner/commit/a8dba0a83939fdbbc324f0a7aa6c44180462fa3a))
* Support begin with AbortedException for manager interface ([#3835](https://github.com/googleapis/java-spanner/issues/3835)) ([5783116](https://github.com/googleapis/java-spanner/commit/578311693bed836c8916f4b4ffa0782a468c1af3))
* Add throughput\_mode to UpdateDatabaseDdlRequest to be used by Spanner Migration Tool. See https://github.com/GoogleCloudPlatform/spanner-migration-tool ([3070f1d](https://github.com/googleapis/java-spanner/commit/3070f1db97788c2a55c553ab8a4de3419d1ccf5c))
* Enable AFE and gRPC metrics for DP ([#3852](https://github.com/googleapis/java-spanner/issues/3852)) ([203baae](https://github.com/googleapis/java-spanner/commit/203baae3996378435095cb90e3b2c7ee71a643cd))

##### Bug Fixes

* **deps:** Update the Java code generator (gapic-generator-java) to 2.56.2 ([11bfd90](https://github.com/googleapis/java-spanner/commit/11bfd90daa244dbd31a76bc5a1d2e694e43fa292))
* **deps:** Update the Java code generator (gapic-generator-java) to 2.58.0 ([3070f1d](https://github.com/googleapis/java-spanner/commit/3070f1db97788c2a55c553ab8a4de3419d1ccf5c))
* Remove trailing semicolons in DDL ([#3879](https://github.com/googleapis/java-spanner/issues/3879)) ([ca3a67d](https://github.com/googleapis/java-spanner/commit/ca3a67db715f398943382df1f8a9979905811ff8))
* Change server timing duration attribute to float as per w3c ([#3851](https://github.com/googleapis/java-spanner/issues/3851)) ([da8dd8d](https://github.com/googleapis/java-spanner/commit/da8dd8da3171a073d7b450d4413936351a4c1060))
* **deps:** Update the Java code generator (gapic-generator-java) to 2.57.0 ([23b985c](https://github.com/googleapis/java-spanner/commit/23b985c9a04837b0b38f2cfc5d96469e1d664d67))
* Non-ASCII Unicode characters in code ([#3844](https://github.com/googleapis/java-spanner/issues/3844)) ([85a0820](https://github.com/googleapis/java-spanner/commit/85a0820505889ae6482a9e4f845cd53430dd6b44))
* Only close and return sessions once ([#3846](https://github.com/googleapis/java-spanner/issues/3846)) ([32b2373](https://github.com/googleapis/java-spanner/commit/32b2373d62cac3047d9686c56af278c706d7c488))

##### Dependencies

* Update dependency com.google.cloud:sdk-platform-java-config to v3.46.2 ([#3836](https://github.com/googleapis/java-spanner/issues/3836)) ([2ee7f97](https://github.com/googleapis/java-spanner/commit/2ee7f971f3374b01d22e5a7f8f2483cf60c3363d))

#### [6.93.0](https://github.com/googleapis/java-spanner/compare/v6.92.0...v6.93.0) (2025-05-09)

* Update dependency com.google.cloud:sdk-platform-java-config to v3.48.0 ([#3869](https://github.com/googleapis/java-spanner/issues/3869)) ([afa17f7](https://github.com/googleapis/java-spanner/commit/afa17f73beab80639467916bc73b5c96305093aa))
* Update dependency com.google.cloud:sdk-platform-java-config to v3.48.0 ([#3880](https://github.com/googleapis/java-spanner/issues/3880)) ([f3b00b6](https://github.com/googleapis/java-spanner/commit/f3b00b663aa897fda1bc21222d29726e6be630cb))
* Update dependency com.google.cloud.opentelemetry:exporter-metrics to v0.34.0 ([#3861](https://github.com/googleapis/java-spanner/issues/3861)) ([676b14f](https://github.com/googleapis/java-spanner/commit/676b14f916dea783b40ddec4061bd7af157b5d98))
* Update dependency commons-io:commons-io to v2.19.0 ([#3863](https://github.com/googleapis/java-spanner/issues/3863)) ([80a6af8](https://github.com/googleapis/java-spanner/commit/80a6af836ca29ec196a2f509831e1d36c557168f))
* Update dependency io.opentelemetry:opentelemetry-bom to v1.50.0 ([#3865](https://github.com/googleapis/java-spanner/issues/3865)) ([ae63050](https://github.com/googleapis/java-spanner/commit/ae6305089b394be0c1eaf8ff7e188711288d87ad))
* Update googleapis/sdk-platform-java action to v2.58.0 ([#3870](https://github.com/googleapis/java-spanner/issues/3870)) ([d1e45fa](https://github.com/googleapis/java-spanner/commit/d1e45fa88bb005529bcfb2a6ff2df44065be0fd2))
* Update opentelemetry.version to v1.50.0 ([#3866](https://github.com/googleapis/java-spanner/issues/3866)) ([f7e09b8](https://github.com/googleapis/java-spanner/commit/f7e09b8148c0e51503255694bd3347c637724b34))

##### Documentation

* Add samples for unnamed (positional) parameters ([#3849](https://github.com/googleapis/java-spanner/issues/3849)) ([035cadd](https://github.com/googleapis/java-spanner/commit/035cadd5bb77a8f9f6fb25ac8c8e5a3e186d9a22))

### Node.js

### Changes for [@google-cloud/spanner](https://github.com/googleapis/nodejs-spanner)

#### [8.0.0](https://github.com/googleapis/nodejs-spanner/compare/v7.21.0...v8.0.0) (2025-05-12)

##### ⚠ BREAKING CHANGES

* remove the arrify package ([#2292](https://github.com/googleapis/nodejs-spanner/issues/2292))
* migrate to Node 18 ([#2271](https://github.com/googleapis/nodejs-spanner/issues/2271))

##### Features

* Add promise based signatures for createQueryPartitions ([#2284](https://github.com/googleapis/nodejs-spanner/issues/2284)) ([255d8a6](https://github.com/googleapis/nodejs-spanner/commit/255d8a6a5749b6a05cd87dd7444cab7dd75d3e42))
* Add promise based signatures on createReadPartitions ([#2300](https://github.com/googleapis/nodejs-spanner/issues/2300)) ([7b8a1f7](https://github.com/googleapis/nodejs-spanner/commit/7b8a1f70f0de3aa5886a2cde9325c9a36222a311))
* Support promise based signatures for execute method ([#2301](https://github.com/googleapis/nodejs-spanner/issues/2301)) ([bb857e1](https://github.com/googleapis/nodejs-spanner/commit/bb857e18459f717d67b9b3d144c2b022178363cb))

##### Bug Fixes

* **deps:** Update dependency @google-cloud/kms to v5 ([#2289](https://github.com/googleapis/nodejs-spanner/issues/2289)) ([1ccb505](https://github.com/googleapis/nodejs-spanner/commit/1ccb505935e70b6f576f06e566325146ee68f3ff))
* **deps:** Update dependency @google-cloud/precise-date to v5 ([#2290](https://github.com/googleapis/nodejs-spanner/issues/2290)) ([44f7575](https://github.com/googleapis/nodejs-spanner/commit/44f7575efd3751d0595beef2ec4eb9f39bc426d7))
* **deps:** Update dependency big.js to v7 ([#2286](https://github.com/googleapis/nodejs-spanner/issues/2286)) ([0911297](https://github.com/googleapis/nodejs-spanner/commit/0911297cc33aec93c09ef2be42413f20c75fc2bf))

##### Miscellaneous Chores

* Migrate to Node 18 ([#2271](https://github.com/googleapis/nodejs-spanner/issues/2271)) ([cab3f22](https://github.com/googleapis/nodejs-spanner/commit/cab3f229ccb2189bd5af0c25a3006b553f8a5453))
* Remove the arrify package ([#2292](https://github.com/googleapis/nodejs-spanner/issues/2292)) ([e8f5ca1](https://github.com/googleapis/nodejs-spanner/commit/e8f5ca15125d570949769e6e66f0d911cb21f58d))

### Python

### Changes for [google-cloud-spanner](https://github.com/googleapis/python-spanner)

#### [3.54.0](https://github.com/googleapis/python-spanner/compare/v3.53.0...v3.54.0) (2025-04-28)

##### Features

* Add interval type support ([#1340](https://github.com/googleapis/python-spanner/issues/1340)) ([6ca9b43](https://github.com/googleapis/python-spanner/commit/6ca9b43c3038eca1317c7c9b7e3543b5f1bc68ad))
* Add sample for pre-split feature ([#1333](https://github.com/googleapis/python-spanner/issues/1333)) ([ca76108](https://github.com/googleapis/python-spanner/commit/ca76108809174e4f3eea38d7ac2463d9b4c73304))
* Add SQL statement for begin transaction isolation level ([#1331](https://github.com/googleapis/python-spanner/issues/1331)) ([3ac0f91](https://github.com/googleapis/python-spanner/commit/3ac0f9131b38e5cfb2b574d3d73b03736b871712))
* Support transaction isolation level in dbapi ([#1327](https://github.com/googleapis/python-spanner/issues/1327)) ([03400c4](https://github.com/googleapis/python-spanner/commit/03400c40f1c1cc73e51733f2a28910a8dd78e7d9))

##### Bug Fixes

* Improve client-side regex statement parser ([#1328](https://github.com/googleapis/python-spanner/issues/1328)) ([b3c259d](https://github.com/googleapis/python-spanner/commit/b3c259deec817812fd8e4940faacf4a927d0d69c))

#### [3.55.0](https://github.com/googleapis/python-spanner/compare/v3.54.0...v3.55.0) (2025-05-28)

##### Features

* Add a `last` field in the `PartialResultSet` ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* Add support for multiplexed sessions ([#1381](https://github.com/googleapis/python-spanner/issues/1381)) ([97d7268](https://github.com/googleapis/python-spanner/commit/97d7268ac12a57d9d116ee3d9475580e1e7e07ae))
* Add throughput\_mode to UpdateDatabaseDdlRequest to be used by Spanner Migration Tool. See https://github.com/GoogleCloudPlatform/spanner-migration-tool ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* Support fine-grained permissions database roles in connect ([#1338](https://github.com/googleapis/python-spanner/issues/1338)) ([064d9dc](https://github.com/googleapis/python-spanner/commit/064d9dc3441a617cbc80af6e16493bc42c89b3c9))

##### Bug Fixes

* E2E tracing metadata append issue ([#1357](https://github.com/googleapis/python-spanner/issues/1357)) ([3943885](https://github.com/googleapis/python-spanner/commit/394388595a312f60b423dfbfd7aaf2724cc4454f))
* Pass through kwargs in dbapi connect ([#1368](https://github.com/googleapis/python-spanner/issues/1368)) ([aae8d61](https://github.com/googleapis/python-spanner/commit/aae8d6161580c88354d813fe75a297c318f1c2c7))
* Remove setup.cfg configuration for creating universal wheels ([#1324](https://github.com/googleapis/python-spanner/issues/1324)) ([e064474](https://github.com/googleapis/python-spanner/commit/e0644744d7f3fcea42b461996fc0ee22d4218599))

##### Documentation

* A comment for field `chunked_value` in message `.google.spanner.v1.PartialResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `precommit_token` in message `.google.spanner.v1.PartialResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `precommit_token` in message `.google.spanner.v1.ResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `query_plan` in message `.google.spanner.v1.ResultSetStats` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `row_count_lower_bound` in message `.google.spanner.v1.ResultSetStats` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `row_type` in message `.google.spanner.v1.ResultSetMetadata` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `rows` in message `.google.spanner.v1.ResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `stats` in message `.google.spanner.v1.PartialResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `stats` in message `.google.spanner.v1.ResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for field `values` in message `.google.spanner.v1.PartialResultSet` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for message `ResultSetMetadata` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* A comment for message `ResultSetStats` is changed ([d532d57](https://github.com/googleapis/python-spanner/commit/d532d57fd5908ecd7bc9dfff73695715cc4b1ebe))
* Fix markdown formatting in transactions page ([#1377](https://github.com/googleapis/python-spanner/issues/1377)) ([de322f8](https://github.com/googleapis/python-spanner/commit/de322f89642a3c13b6b1d4b9b1a2cdf4c8f550fb))

---
## 2025-05-30

### Announcement

On May 30, 2025 we released an updated version of Apigee.

### Feature

**Announcing the general availability of Gemini Code Assist API development features in Apigee**

With this functionality, you can accelerate your API development lifecycle within VS Code using Gemini Code Assist in Apigee. This feature allows you to use natural language prompts to design, create, iterate, and manage OpenAPI specifications with the following capabilities:

* **AI-Powered API Design**: Generate high-quality OpenAPI specifications from natural language prompts to the Apigee tool in Gemini Code Assist Chat, leveraging the Gemini model and the enterprise context of your API hub.
* **Effortless Iteration**: Refine existing or newly generated specifications using the intuitive Gemini chat interface.
* **Integrated Testing**: Quickly validate your APIs by deploying them to a local or Google Cloud-hosted mock server.
* **Streamlined Workflow**: Publish your completed API specifications directly to Apigee API hub and kick-start proxy development by creating Apigee proxy bundles from your API specifications.
* **Duplicate Endpoint Detection**: Proactively identify and prevent the creation of duplicate API endpoints already registered in your API hub.

For more information and usage instructions, see [Designing and editing APIs](https://cloud.google.com/apigee/docs/api-platform/local-development/vscode/develop-design-edit-apis), [Tutorial: Use Gemini Code Assist to design, develop, and test APIs in Apigee](https://cloud.google.com/apigee/docs/api-platform/local-development/vscode/tutorial-gemini), and [Setting up Apigee API Management in Cloud Code for VS Code](https://cloud.google.com/apigee/docs/api-platform/local-development/setup).

---
## 2025-05-29

### Announcement

On May 29, 2025 we announced the shutdown schedule for the Apigee Classic UI.

### Announcement

On May 29, 2025, we released an updated version of Apigee.

### Feature

**Public Preview: Apigee Extension Processor support for request and response body processing**

When creating a load balancer service extension, you can customize the behavior of the extension processor proxy to support request body processing, response body processing, or a combination of the two.

For more information, see [Get started with the Apigee Extension Processor](https://cloud.google.com/apigee/docs/api-platform/service-extensions/extension-processor-quickstart#create-lb-ext).

### Deprecated

The Apigee Classic UI will be shutdown as of August 29, 2025.

This is the final phase of moving Apigee to the Google Cloud console. Apigee in the Google Cloud console gives you the ability to manage all of your Apigee functionality in one place.

To prepare for the shutdown of the Apigee Classic UI, familiarize yourself with the new Apigee UI in Google Cloud console by reviewing [UI overview](https://cloud.google.com/apigee/docs/api-platform/fundamentals/ui-overview).

See [Apigee Classic UI shutdown](https://cloud.google.com/apigee/docs/deprecations/apigee-classic-ui) for details on shutdown dates and exception request.

---
