# API Gateway

## 2026-12-14

### Feature

**Post-quantum key exchange for connections to backends**

API Gateway is rolling out hybrid post-quantum key exchange
(`X25519MLKEM768`) on TLS 1.3 connections from gateways to backend
services. It protects backend traffic against "store now, decrypt later"
attacks, in which an attacker records encrypted traffic now and decrypts it
later with a quantum computer.

New gateways offer post-quantum key exchange first, followed by existing
gateways in phases. Backends that don't support post-quantum key exchange
continue to use a classical key exchange. No configuration is required.

If a backend, or a device in front of it, can't handle the larger TLS
handshake, see
[API request to a backend fails with a TLS error](https://docs.cloud.google.com/api-gateway/docs/troubleshoot#backend-tls).

### Feature

**TLS version and key exchange group in request logs**

API Gateway request logs include the TLS version and the key exchange group of
the connection to your backend, in the
`jsonPayload.backendRequest.tlsVersion` and
`jsonPayload.backendRequest.tlsGroup` fields. You can use these
fields to see which TLS version and key exchange group your backend negotiates.

For more information, see
[Request logs](https://docs.cloud.google.com/api-gateway/docs/platform-logging#backend-tls-fields).

---
## 2026-12-02

### Feature

**API Gateway agent skills**

API Gateway agent skills are available in the public
[`google/skills`](https://github.com/google/skills) repository:
`api-gateway-openapi-spec-authoring`,
`api-gateway-backend-security-and-rate-limiting`, `api-gateway-mcp-server`, and
`api-gateway-troubleshooting`. AI coding agents that use these skills can help
you write OpenAPI documents for API Gateway, require API keys or JSON Web Tokens
(JWTs), set quotas, expose your REST APIs as Model Context Protocol (MCP) tools
(Preview), and troubleshoot failed requests. For more information, see
[API Gateway agent skills](https://docs.cloud.google.com/api-gateway/docs/agent-skills-overview).

---
## 2026-11-18

### Feature

**Model routers can route to Google API endpoints on different hosts**

A model router can now reference Google API backends on different hosts, for
example the global `aiplatform.googleapis.com` endpoint and a
regional endpoint such as `us-central1-aiplatform.googleapis.com`,
and in different projects. Previously, every backend referenced by a router had
to share one hostname.

Every backend referenced by a router must use `https`. Creating an
API config with a router that uses `http` for any of its backends now
fails; existing deployed gateways aren't affected.

For more information, see [Configure model routing](https://docs.cloud.google.com/api-gateway/docs/model-routing-configure#backend-hosts-and-schemes).

---
## 2026-11-10

### Feature

**MCP method and tool name in request logs**

API Gateway request logs now include the Model Context Protocol (MCP) method of
each MCP request, and the tool name of each `tools/call` request, in
the `jsonPayload.mcp` field. You can use this field to find MCP
traffic and the calls to a specific tool.

For more information, see
[Configure Model Context Protocol](https://docs.cloud.google.com/api-gateway/docs/mcp-configure#observability).

### Feature

**TLS 1.3 for connections to backends**

API Gateway is rolling out support for TLS 1.3 on connections to backend
services. Once the rollout reaches a gateway, it uses TLS 1.3 with backends
that support it. No configuration is required.

---
## 2026-11-04

### Announcement

**Negative backend deadlines are no longer deprecated**

The deprecation of negative backend `deadline` values announced on
October 23, 2026 is withdrawn. In an OpenAPI 2.0 `x-google-backend`
extension or a gRPC `BackendRule`, a negative deadline continues to
use the default deadline, the same as `0`, and won't be rejected.
OpenAPI 3.x backends still reject a negative deadline.

For more information, see [OpenAPI 2.0 extensions](https://docs.cloud.google.com/api-gateway/docs/oasv2-extensions#deadline) and [OpenAPI 3.x extensions](https://docs.cloud.google.com/api-gateway/docs/oasv3-extensions#backends_object).

---
## 2026-11-03

### Feature

**Call Google Cloud APIs from streaming gateways**

Streaming gateways can now call Google Cloud APIs such as `aiplatform.googleapis.com`. A gateway with an `effectiveStreamingMode` of `EFFECTIVE_STREAMING_MODE_ENABLED` authenticates to backends whose host ends in `.googleapis.com` or `.vertexai.goog` with an access token for the gateway's service account. Other backends still receive an ID token. An existing streaming gateway switches when API Gateway next rolls out a gateway update, or immediately when you update it to a new API config.

For more information, see [Securing backend services](https://docs.cloud.google.com/api-gateway/docs/securing-backend-services#other-gcp-apis).

---
## 2026-10-23

### Deprecated

**Negative backend deadlines are deprecated**

A negative backend `deadline` in an OpenAPI 2.0
`x-google-backend` extension or a gRPC `BackendRule` uses
the default deadline, the same as `0`. Negative values there are
deprecated and will be rejected in a future release; until then, creating an API
config with one returns a warning in the operation metadata. OpenAPI 3.x backends
already reject a negative deadline. To use the default, omit the field or set it
to `0`.

For more information, see [OpenAPI 2.0 extensions](https://docs.cloud.google.com/api-gateway/docs/oasv2-extensions#deadline) and [OpenAPI 3.x extensions](https://docs.cloud.google.com/api-gateway/docs/oasv3-extensions#backends_object).

---
## 2026-10-07

### Deprecated

**Negative backend deadlines are deprecated**

A negative backend `deadline` in an OpenAPI 2.0
`x-google-backend` extension or a gRPC `BackendRule` uses
the default deadline, the same as `0`. Negative values there are
deprecated and will be rejected in a future release; until then, creating an API
config with one returns a warning in the operation metadata. OpenAPI 3.x backends
already reject a negative deadline. To use the default, omit the field or set it
to `0`.

For more information, see [OpenAPI 2.0 extensions](https://docs.cloud.google.com/api-gateway/docs/oasv2-extensions#deadline) and [OpenAPI 3.x extensions](https://docs.cloud.google.com/api-gateway/docs/oasv3-extensions).

---
## 2026-09-30

### Feature

**Authenticate MCP tool discovery with an API key**

API key authentication is now supported for the Model Context Protocol (MCP) `tools/list` method. You can name an API key security scheme in `tools-list.security`, in addition to a JWT security scheme.

For more information, see [Configure Model Context Protocol](https://docs.cloud.google.com/api-gateway/docs/mcp-configure).

---
## 2026-09-29

### Feature

**Configure streaming for LLM responses and other traffic**

You can now create API Gateway gateways that stream requests and responses instead of buffering them. This Public Preview feature supports incremental response delivery over HTTP/2 or HTTP/1.1 chunked transfer encoding, Server-Sent Events (SSE), WebSockets, and gRPC bidirectional streaming. A common use is streaming token-by-token responses from a large language model (LLM).

To enable streaming, create a gateway with the `--enable-streaming` flag. The streaming mode is fixed when you create the gateway and can't be changed later.

For more information, see [Configure streaming for LLM responses and other traffic](https://docs.cloud.google.com/api-gateway/docs/streaming-configure).

---
## 2026-09-11

### Feature

**Enable Model Context Protocol (MCP)**

You can now configure API Gateway to act as a remote Model Context Protocol (MCP) server. This Public Preview feature allows you to expose your existing REST APIs to AI agents as tools, without requiring changes to your backend services. You can enable MCP by annotating your OpenAPI 3.x specification using custom Google extensions.

For more information, see [Model Context Protocol overview](https://docs.cloud.google.com/api-gateway/docs/mcp-overview) and [Configure Model Context Protocol](https://docs.cloud.google.com/api-gateway/docs/mcp-configure).

---
## 2026-09-03

### Change

**New model routing gateways might use a gateway.dev default hostname**

If you create a gateway that uses model routing on or after September 3, 2026, it
might receive a `gateway.dev` default hostname instead of a `run.app` one, in the
form `https://GATEWAY_ID-PROJECT_NUMBER.REGION.gateway.dev` — for example, `https://my-gateway-123456789012.us-central1.gateway.dev`. This is a second `gateway.dev` format; other gateways keep the existing one.

To get a gateway's URL, read its `defaultHostname` property.

For more information, see [Deploy an API to a gateway](https://docs.cloud.google.com/api-gateway/docs/deploying-api).

---
## 2026-08-03

### Feature

**Route LLM requests with model routing**

You can now use model routing in API Gateway as a managed traffic management layer to accept OpenAI-compatible prompt requests, transcode them in-flight, and route them to specific foundation models in Gemini Enterprise Agent Platform Model Garden (including Gemini, Anthropic Claude, and OpenAI GPT models).

Key benefits and capabilities include:

* **Centralized traffic management**: Consolidate AI traffic routing and lifecycle management at the network edge without hosting standalone client-side proxies.
* **In-flight transcoding**: Standardize client applications on an OpenAI-compatible REST interface while dynamically dispatching requests to diverse underlying Agent Platform Model Garden endpoints.
* **OpenAPI 3.x configuration**: Define model routing tables, explicit routing rules, and default model fallbacks using the new `x-google-api-management.ai.models.routing` and `x-google-model-router` OpenAPI 3.x extensions.

For more information, see [Overview of model routing](https://docs.cloud.google.com/api-gateway/docs/model-routing-overview) and [Configure model routing](https://docs.cloud.google.com/api-gateway/docs/model-routing-configure).

---
## 2026-06-18

### Change

**Update to the API Gateway runtime architecture**

The API Gateway runtime architecture is being updated to improve its integration
with Google Cloud Platform and its services.

This update does not affect existing API Gateway features.
However, be aware of the following differences:

* Status code changes for **gRPC** API Gateways

  | Error | New status code | Previous status code |
  | --- | --- | --- |
  | Quota exceeded | `ResourceExhausted` | `Unavailable` |
  | Invalid API key | `InvalidArgument` | `InternalError` |
* For 4xx client-side quota failures, API Gateway will now reject requests
  (fail closed). This applies to both **gRPC** and **OpenAPI** API Gateways.

If you experience any other differences in behavior due to this update, contact [Google
Cloud Customer Care](https://cloud.google.com/support-hub).

**Note**: Rollouts of this release to production instances might take up to 4 weeks to complete
across all Google Cloud zones. Your instances might not be updated until the rollout is complete.

---
## 2026-04-27

### Change

**New validations on paths in API configurations**

API Gateway now enforces stricter syntax validations on templated paths when you create new API configurations and gateways.

See [path templating syntax rules](https://docs.cloud.google.com/api-gateway/docs/path-templating#syntax_rules) and [limits](https://docs.cloud.google.com/api-gateway/docs/path-templating#limits) for more information.

---
## 2026-02-02

### Change

**Connect API Gateway to Apigee API hub instances that use VPC Service Controls**

API Gateway can now be [connected to Apigee API hub](https://docs.cloud.google.com/api-gateway/docs/api-hub-connect) instances that use [VPC Service Controls](https://docs.cloud.google.com/apigee/docs/api-platform/security/vpc-sc).

---
## 2026-01-12

### Feature

**Centralize API Gateway API management using Apigee API hub**

Connect API Gateway to Apigee API hub to enable seamless publishing of API metadata
from your API Gateway project to API hub. This integration provides a
centralized, unified view of your APIs across different gateways,
simplifying API discovery, governance, and management.

Key benefits include:

* **Centralized API discovery**: All your API Gateway APIs are discoverable in API hub alongside APIs from other sources
* **Enhanced visibility**: Gain insights into your API landscape with consolidated metadata
* **Streamlined management**: Simplify API governance and lifecycle management across your diverse API ecosystem

For more detail, see [Centralize API management using API hub](https://docs.cloud.google.com/api-gateway/docs/api-hub-overview).

**Note**: Rollouts of this release to production instances might take up to 5 business days to complete
across all Google Cloud zones. Your instances might not have the feature
available until the rollout is complete.

---
## 2025-11-12

### Announcement

On November 12, 2025, we released a new version of API Gateway.

### Feature

**API Gateway now supports OpenAPI version 3.0.**

With this release, API Gateway now supports OpenAPI version 3.0, including all patch versions (3.0.x).

Key Benefits:

* Simplified Deployment: Directly upload and deploy OpenAPI version 3.0.x specifications without prior conversion to 2.0.
* Enhanced Compatibility: Seamlessly integrate your OpenAPI version 3.0.x definitions with API Gateway.

For more detail, see [OpenAPI overview](https://docs.cloud.google.com/api-gateway/docs/openapi-overview).

---
## 2025-07-23

### Announcement

On July 23, 2025, we released an updated version of API Gateway.

### Deprecated

**Deprecation of Transport Layer Security (TLS) v1.0 and v1.1 protocols**

API Gateway now enforces TLS v1.2+. You can opt out of enforcing TLS v1.2+ for your API Gateway's new security settings by reaching out to [Google Cloud Support](https://cloud.google.com/support) to continue using your current protocol.

---
## 2025-06-09

### Announcement

On June 9, 2025, we released an updated version of API Gateway.

### Feature

With this release, the limit on the number of API gateways that can be created per region is increased to **50**.

For more information, see [Quotas and limits](https://cloud.google.com/api-gateway/docs/quotas)

---
