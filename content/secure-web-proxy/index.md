# Secure Web Proxy

## 2026-12-11

### Feature

Organization Policy Service custom constraints are generally available
([GA](https://cloud.google.com/products#product-launch-stages)) for the
following Secure Web Proxy resources: `AuthzPolicy`, `GatewaySecurityPolicy`,
`GatewaySecurityPolicyRule`, `TlsInspectionPolicy`, and `UrlList`. For more
information, see
[Use custom organization policies](https://docs.cloud.google.com/secure-web-proxy/docs/custom-constraints).

---
## 2026-12-08

### Feature

Token management policies are available in
[Preview](https://cloud.google.com/products#product-launch-stages) when Secure
Web Proxy is deployed as an Agent Gateway. Configure token aggregation policies
and token budget policies in Gemini platform to monitor large language model
token consumption and enforce shared budgets. For more information, see
[Deploy Secure Web Proxy as an Agent Gateway](https://docs.cloud.google.com/secure-web-proxy/docs/deploy-swp-as-agent-gateway)
and
[Token management policies overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/token-management-overview).

### Breaking

Secure Web Proxy is enforcing a 180 KiB maximum combined size for client
request `Cookie` headers in HTTP/2 requests.

The limit applies to incoming requests as follows:

* HTTP/2 `cookie` request headers: Clients can send cookies in a single `cookie`
  header field or across multiple `cookie` header fields. The proxy limits the
  combined size of all `cookie` request headers to 180 KiB, while the
  request URL and all other HTTP/2 request headers remain limited to 60 KiB
  combined. When an HTTP/2 request's combined `cookie` headers exceed
  180 KiB, the proxy rejects the request by resetting the stream with an
  HTTP/2 `RST_STREAM` frame or by returning an HTTP `431 Request Header Fields
  Too Large` status code.
* Response headers: Backend `Set-Cookie` response headers aren't affected by
  this change.
* HTTP/1.1 requests: This change doesn't affect HTTP/1.1 traffic. For HTTP/1.1
  requests, the combined size of the request URL and all request headers
  (including `Cookie` headers) remains limited to 60 KiB.

**What you should do:** Review your client request patterns to stay within
HTTP/2 header limits:

* Verify that the combined size of all `cookie` headers in any HTTP/2 request
  doesn't exceed 180 KiB.
* Keep the total header size under 60 KiB where possible.
* Audit applications that set large or accumulating session, SSO, or
  identity-token cookies (such as OAuth or OIDC state cookies or JWTs). Where
  possible, move large state into server-side storage and store only a
  reference ID in the cookie.

---
## 2026-11-25

### Feature

Secure Web Proxy supports the `DENY_BY_DEFAULT` action for [authorization
policies](https://docs.cloud.google.com/secure-web-proxy/docs/policies-and-rules-overview#authorization-policies).
When you attach a `DENY_BY_DEFAULT` authorization policy to a Secure Web Proxy
gateway, the gateway denies all traffic that isn't explicitly permitted by a
separate `ALLOW` or `CUSTOM` authorization policy, which helps you establish a
secure-by-default posture for outbound web traffic. For more information, see
[Deny-by-default authorization
policy](https://docs.cloud.google.com/secure-web-proxy/docs/setup-authz-policies#deny-by-default).

This feature is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-11-12

### Feature

You can deploy Secure Web Proxy as an [Agent
Gateway](https://docs.cloud.google.com/secure-web-proxy/docs/overview#swp-with-agent-gateway) to centrally
secure, govern, and monitor outbound traffic from AI agents that run on Google
Kubernetes Engine (GKE) and Cloud Run. Use this feature to control how your
agents interact with *large language models* (*LLMs*), *Model Context Protocol*
(*MCP*) tools, remote agents, and external APIs in your Virtual Private Cloud
(VPC) network. For more information, see [Deploy Secure Web Proxy as an Agent
Gateway](https://docs.cloud.google.com/secure-web-proxy/docs/deploy-swp-as-agent-gateway).

This feature is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-10-14

### Feature

Secure Web Proxy supports [service rate limiting
policies](https://docs.cloud.google.com/secure-web-proxy/docs/policies-and-rules-overview#rate-limiting-policies).
Use these policies to protect external destinations from traffic overloads and
manage the costs of your outbound web traffic.

You can attach a service rate limiting policy to your Secure Web Proxy gateways,
whether they use an [authorization
policy](https://docs.cloud.google.com/secure-web-proxy/docs/policies-and-rules-overview#authorization-policies)
or a [gateway security
policy](https://docs.cloud.google.com/secure-web-proxy/docs/create-a-policy#gateway-security-policies).
For more information, see [Configure service rate limiting
policies](https://docs.cloud.google.com/secure-web-proxy/docs/configure-service-rate-limiting-policies).

This feature is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-10-09

### Feature

Secure Web Proxy supports [global
access](https://docs.cloud.google.com/secure-web-proxy/docs/configure-global-access). You can enable this
feature when creating a Secure Web Proxy instance to make sure that clients from
any Google Cloud region can connect to your proxy.

With global access, you can route your outbound traffic through specific regions
to meet regulatory compliance or cost requirements. You can also use this option
to simplify your network administration by managing outbound traffic from a
centralized location.

This feature is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-09-17

### Feature

Secure Web Proxy supports [distributed
tracing](https://docs.cloud.google.com/secure-web-proxy/docs/distributed-tracing-overview) by integrating
with [Cloud Trace](https://docs.cloud.google.com/trace/docs/overview). With distributed tracing, you can
[track the lifecycle of outbound
requests](https://docs.cloud.google.com/secure-web-proxy/docs/monitor-traces) from internal workloads through
your Secure Web Proxy gateways to external endpoints. This integration helps
you detect latency bottlenecks and troubleshoot connectivity errors.

This feature is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-08-20

### Feature

Secure Web Proxy now supports the [local intermediate CA
signing](https://docs.cloud.google.com/secure-web-proxy/docs/enable-tls-inspection#ca-pool-intermediate-ca-config)
certificate issuance mode for TLS inspection. By using this mode,
Secure Web Proxy caches a single intermediate certificate authority (CA)
certificate from your CA pool to sign leaf certificates locally for requested
domains, reducing certificate issuance requests and transaction costs. To use
this certificate issuance mode, you must make sure that your CA pool is
configured to issue intermediate CA certificates.

For more information, see [Certificate issuance
modes](https://docs.cloud.google.com/secure-web-proxy/docs/tls-inspection-overview#certificate_issuance_modes)
and [Configure a local intermediate CA
signing](https://docs.cloud.google.com/secure-web-proxy/docs/enable-tls-inspection#ca-pool-intermediate-ca-config).
This feature is [generally
available (GA)](https://cloud.google.com/products#product-launch-stages).

---
## 2026-06-16

### Feature

You can now use [authorization
policies](https://docs.cloud.google.com/secure-web-proxy/docs/policies-and-rules-overview#authorization-policies)
to perform identity-based and content-based access control checks when
processing outbound traffic requests through Secure Web Proxy.

By [configuring authorization
policies](https://docs.cloud.google.com/secure-web-proxy/docs/setup-authz-policies), you can set rules for
your workloads to access external destinations. You can also use these
authorization policies to delegate complex authorization decisions to identity
and content-scanning services like Service Extensions. This feature is
supported in [Preview](https://cloud.google.com/products#product-launch-stages).

### Feature

You can [integrate frontend mutual TLS (mTLS) with
Secure Web Proxy](https://docs.cloud.google.com/secure-web-proxy/docs/use-frontend-mtls-with-swp) to boost
the security of your applications and workloads.

With this integration, you can use validated client identities in
Secure Web Proxy [authorization
policies](https://docs.cloud.google.com/secure-web-proxy/docs/policies-and-rules-overview#authorization-policies)
to enforce granular access control for outbound traffic. This feature is
supported in [Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-05-21

### Feature

When deploying your Secure Web Proxy instance as [next
hop](https://docs.cloud.google.com/secure-web-proxy/docs/deploy-next-hop), you can now configure the gateway
to listen on all ports (from `1` to `65535`). By using this feature, your proxy
can automatically intercept and enforce security policies and rules to all
outbound traffic, removing the need to manage specific port lists.

This feature is supported in
[Preview](https://cloud.google.com/products#product-launch-stages).

---
## 2025-08-18

### Feature

Support for [VPC Service Controls](https://cloud.google.com/vpc-service-controls/docs/supported-products#table_swp) is [generally available](https://cloud.google.com/products/#general-availability) (GA).

---
