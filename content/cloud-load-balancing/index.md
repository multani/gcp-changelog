# Cloud Load Balancing

## 2026-12-08

### Breaking

Google Cloud is enforcing a 180 KiB maximum combined size for client
request `Cookie` headers in HTTP/2 requests to the following services:

* Regional external Application Load Balancer
* Regional internal Application Load Balancer
* Cross-region internal Application Load Balancer
* Secure Web Proxy

Global external Application Load Balancers and classic Application Load Balancers aren't affected.

The limit applies to incoming requests as follows:

* HTTP/2 `cookie` request headers: Clients can send cookies in a single `cookie`
  header field or across multiple `cookie` header fields. The load balancer or
  proxy limits the combined size of all `cookie` request headers to
  180 KiB, while the request URL and all other HTTP/2 request headers
  remain limited to 60 KiB combined. When an HTTP/2 request's combined
  `cookie` headers exceed 180 KiB, the load balancer or proxy now rejects
  the request by resetting the stream with an HTTP/2 `RST_STREAM` frame or by
  returning an HTTP `431 Request Header Fields Too Large` status code.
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

For more information, see [Header size for
Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/quotas#https-lb-header-limits).

---
## 2026-12-07

### Feature

Using a regional external Application Load Balancer or a regional internal
Application Load Balancer as an Agent Gateway is available in
[Preview](https://cloud.google.com/products#product-launch-stages) in
`europe-west1` and `us-central1`.

As part of the Gemini platform governance solution, [Agent
Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview)
defines customizable authentication and authorization, extensible policies,
credential management, AI security guardrails, and observability. With a
regional Application Load Balancer, you can apply these capabilities to govern
client interactions with AI agents and Model Context Protocol (MCP) servers.

You can route traffic to AI agents and MCP servers on Cloud Run by using
serverless network endpoint groups (NEGs), or to AI agents in Agent Runtime
by using regional Private Service Connect NEGs.

For more information, see the following documentation:

* [Application Load Balancer as an Agent Gateway](https://docs.cloud.google.com/load-balancing/docs/agent-gateway)
* [Govern internet client access with a regional external Application Load Balancer](https://docs.cloud.google.com/load-balancing/docs/set-up-ext-alb-agent-gateway)
* [Govern private VPC client access with a regional internal Application Load Balancer](https://docs.cloud.google.com/load-balancing/docs/set-up-int-alb-agent-gateway)

---
## 2026-11-23

### Feature

Support for IPv6-only backends is available in
[Preview](https://cloud.google.com/products#product-launch-stages) for global,
regional, and cross-region Application Load Balancers and proxy Network Load
Balancers (excluding classic load balancers).

You can route client IPv4 or IPv6 traffic over IPv6 to IPv6-only VM instance
group backends and zonal network endpoint group (NEG) backends with
`GCE_VM_IP_PORT` endpoints. To use IPv6-only backends, set the backend service's
IP address selection policy (`ipAddressSelectionPolicy`) to `IPV6_ONLY`.
Regional and cross-region load balancers require a dual-stack (`IPV4_IPV6`)
proxy-only subnet.

For more information, see the following documentation:

* [IPv6 for Application Load Balancers and proxy Network Load Balancers](https://docs.cloud.google.com/load-balancing/docs/ipv6)
* [Backend services overview](https://docs.cloud.google.com/load-balancing/docs/backend-service#supported-backends-scheme)
* [Proxy-only subnets for Envoy-based load balancers](https://docs.cloud.google.com/load-balancing/docs/proxy-only-subnets#dual_stack_proxy_only)

---
## 2026-11-19

### Feature

The `DENY_BY_DEFAULT` action for authorization policies is
generally available (GA) for regional external Application Load Balancers, regional internal Application Load Balancers,
and cross-region internal Application Load Balancers.

Attaching a `DENY_BY_DEFAULT` authorization policy to a load balancer's
forwarding rule establishes a deny-by-default security baseline that blocks all
requests unless they are explicitly permitted by a separate `ALLOW` or `CUSTOM`
authorization policy.

For more information, see the following documentation:
\* [Authorization policy overview](https://docs.cloud.google.com/load-balancing/docs/auth-policy/auth-policy-overview)
\* [Set up authorization policies for Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/auth-policy/set-up-auth-policy-app-lb#deny-by-default)

---
## 2026-11-16

### Feature

Cloud Load Balancing has entered Phase 2 of the rollout for TLS post-quantum
key exchange support across Application Load Balancers and external proxy Network Load Balancers.

In Phase 2 (October 2026 through October 2027), TLS post-quantum
key exchange is enabled by default. If you require additional testing or
encounter issues with client and intermediate network device negotiation,
you can elect to defer (opt out) by configuring SSL policies.

The following is the rollout summary:

* Phase 1 (Until October 2026): Post-quantum key exchange was available
  as an opt-in feature configured by using an SSL policy.
* Phase 2 (October 2026 – October 2027): Enabled by default,
  with an option for customers to defer if necessary by using an SSL policy.
* Phase 3 (After October 2027): Post-quantum key exchange will be enabled
  always, and deferral options will no longer be effective.

For more information, see [Post-quantum key exchange](https://docs.cloud.google.com/load-balancing/docs/post-quantum-tls#post-quantum-key-exchange).

---
## 2026-11-09

### Feature

Server Name Indication (SNI)-based routing with TLS routes for
Proxy Network Load Balancers is now in **General Availability**.

You can route TLS traffic to backend services based on SNI hostnames by using
the `TLSRoute` API resource. This provides TLS passthrough without terminating
the connection at the load balancer.

For more information, see the following documentation:

* [SNI-based routing with TLS routes](https://docs.cloud.google.com/load-balancing/docs/tcp#sni-based-routing)
* [Routing configuration size and quota units](https://docs.cloud.google.com/load-balancing/docs/routing-config-size-quota)
* [Quotas and limits](https://docs.cloud.google.com/load-balancing/docs/quotas#config-size-limits)

---
## 2026-11-02

### Feature

Distributed tracing with Cloud Trace is available in
[Preview](https://cloud.google.com/products#product-launch-stages) for
Global external Application Load Balancers, Regional external Application Load Balancers,
Regional internal Application Load Balancers, and Cross-region internal Application Load Balancers. Attach a
telemetry policy to a load balancer's forwarding rule to generate trace spans
that conform to W3C Trace Context and OpenTelemetry, and get end-to-end
visibility into requests from clients through the load balancer to your
backends. For more information, see
[Distributed tracing overview](https://docs.cloud.google.com/load-balancing/docs/distributed-tracing-overview).

### Feature

For mutual TLS (mTLS) on Application Load Balancers,
frontend mTLS validation relaxations are **generally available**.

The `ALLOW_VALIDATION_RELAXATIONS` client validation mode on the
Client Authentication (`ServerTlsPolicy`) resource allows you to
configure specific X.509 certificate validation exceptions to
standard client certificate validation rules.
This simplifies migrations of legacy workloads while
maintaining an active security posture.

This mode supports the following client certificate validation relaxation
parameters:

* `ALLOW_MISSING_EKU`: Bypasses Extended Key Usage validation if the EKU
  extension is absent in the client certificate.
* `ALLOW_SHA1_HASHING`: Permits client certificates signed with the legacy
  SHA-1 algorithm.
* `ALLOW_EXPIRED_LEAF_CERTIFICATE`: Evaluates expired leaf certificates by
  validating them as of 1 second prior to their actual expiration time.

This feature is available for all Application Load Balancer types.

For more information, see [Client validation modes](https://docs.cloud.google.com/load-balancing/docs/mtls#client-validation-mode).

---
## 2026-10-27

### Feature

Regular expression URL rewrites (`regexRewrite`) for route rules in URL maps are
now **generally available** (GA) for Application Load Balancers. You can use
regular expression pattern rewrite actions to rewrite URL paths by substituting
or removing URL path components before forwarding requests to your backends.

This feature is available in:

* Global external Application Load Balancers
* Regional external Application Load Balancers
* Cross-region internal Application Load Balancers
* Regional internal Application Load Balancers

For more information, see [Regular expression URL rewrites for route
rules](https://docs.cloud.google.com/load-balancing/docs/url-map-concepts#regex-url-rewrite).

---
## 2026-10-14

### Change

Google-managed public SSL certificates signed by [Public Certificate Authority](https://docs.cloud.google.com/certificate-manager/docs/public-ca) (`pki.goog`) are gradually transitioning from a 90-day
validity period to a 45-day validity period to improve security.

To align with modern industry-wide security standards and promote shorter
certificate lifespans, Google-managed public certificates signed by
Public Certificate Authority now rotate more frequently.

This proactive rotation enhances the overall security posture of load balancers.
Transition requires no manual intervention or configuration changes as
Google Cloud automatically manages issuance and renewal for both
Certificate Manager and Compute Engine SSL certificates.

For more information, see
[Renew a Google-managed SSL certificate](https://docs.cloud.google.com/load-balancing/docs/ssl-certificates/google-managed-certs#renewal).

### Feature

Service rate limiting policies are now available in **Preview** for
regional internal Application Load Balancers and Secure Web Proxies.

Service rate limiting policies let you maintain service availability among
trusted clients that might consume an inordinate amount of resources.

For more information, see the
[Service rate limiting overview](https://docs.cloud.google.com/load-balancing/docs/srl-policy/service-rate-limiting-overview).

---
## 2026-10-12

### Feature

Regular expression matchers in host and route rules in URL maps are now **generally available** (GA).

You can now use regular expressions (regex) matchers to configure more flexible and precise traffic routing rules within URL maps for Application Load Balancers. This feature allows you to leverage the power of RE2 syntax for matching on:

* **URL Paths:** Using the `regexMatch` field within `routeRules`.
* **HTTP Headers:** Using the `regexMatch` field within `headerMatches` in `routeRules`.
* **HTTP Query Parameters:** Using the `regexMatch` field within `queryParameterMatches` in `routeRules`.

This feature is available in:

* Global external Application Load Balancers
* Regional internal Application Load Balancers
* Cross-region internal Application Load Balancers
* Regional external Application Load Balancers

For more information, see [URL map concepts: Regular expressions matchers in host and route rules](https://docs.cloud.google.com/load-balancing/docs/url-map-concepts#regex-support).

---
## 2026-10-05

### Feature

External IPv6 addresses are now supported for
[Standard Tier](https://docs.cloud.google.com/network-tiers/docs/overview#standard_tier). For more
information, see [IPv6 subnet ranges](https://docs.cloud.google.com/vpc/docs/subnets#ipv6-ranges).

This feature is in **Preview**.

---
## 2026-09-30

### Feature

A new quota system governing the configuration size of Application Load Balancers
is now **generally available**. This update increases the individual URL map
size limit from 64 KB and 128 KB to 1 MB. For more information,
see [URL map size and quota units](https://docs.cloud.google.com/load-balancing/docs/url-map-size-quota).

Key aspects of this feature include:

* Complexity-based quota: *Quota units* reflect URL map complexity (number of
  rules, hostnames, and path matchers).
* Scoped measurement: Quota is measured and enforced on a per-project,
  per-region, or per-VPC depending on Application Load Balancer type.
* Active consumption: Only URL maps currently referenced by forwarding rules
  contribute to quota usage.
* New URL map size limit: The new quota has a new URL map
  size limit increased to 1 MB for global and regional external and internal
  Application Load Balancers. Classic Application Load Balancers remain
  restricted to 64 KB.

For more information on increasing your limit, please contact [Google Cloud Support](https://cloud.google.com/support).

---
## 2026-09-28

### Feature

Zonal network endpoint groups (NEGs) with `GCE_VM_IP` and `GCE_VM_IP_PORT`
endpoints support IPv6-only endpoints that reference IPv6-only or dual-stack
Compute Engine VM network interfaces.

This feature is available in **Preview**.

For more information, see [Zonal network endpoint groups overview](https://docs.cloud.google.com/load-balancing/docs/negs/zonal-neg-concepts).

---
## 2026-09-18

### Feature

Managed workload identity for backend mTLS is **generally available** for the
following Application Load Balancers:

* Global external Application Load Balancers
* Regional external Application Load Balancers
* Cross-region internal Application Load Balancers
* Regional internal Application Load Balancers

The key benefits are as follows:

* **Streamline certificate management**: Automated certificate and trust
  management for backend mTLS through seamless
  integration with Certificate Authority Service and Certificate Manager.
* **Eliminate operational toil**: Certificates are automatically rotated based
  on the workload identity pool's configuration, removing the complexity and
  manual bottleneck of private key provisioning and maintenance.
* **Improve visibility and governance**: Gain visibility into communication
  between distributed services and proactively apply governance to workloads
  across environments.

For more information, see
[Backend mTLS with managed workload identity overview](https://docs.cloud.google.com/load-balancing/docs/managed-workload-identities-load-balancers-overview)

---
## 2026-08-27

### Feature

For regional external passthrough Network Load Balancers, reserving specific or automatically allocated
bring your own IP (BYOIP) IPv6 addresses before creating a load balancer, and
promoting an ephemeral BYOIP IPv6 address in use by a load balancer to a
reserved static IP address, is generally available (GA).

For more information, see the following documentation:

* [Set up a regional external passthrough Network Load Balancer with a backend service](https://docs.cloud.google.com/load-balancing/docs/network/setting-up-network-backend-service#byoip-ipv6).
* [Set up a regional external passthrough Network Load Balancer for multiple IP protocols](https://docs.cloud.google.com/load-balancing/docs/network/setting-up-networklb-multiple-protocols#byoip-ipv6)
* [Set up a regional external passthrough Network Load Balancer with zonal NEGs](https://docs.cloud.google.com/load-balancing/docs/network/setting-up-network-zonal-neg#byoip-ipv6)

---
## 2026-08-26

### Feature

SSL policy cross-project referencing is now available for
Application Load Balancers and proxy Network Load Balancers in **Preview**. You can use
cross-project referencing to define and maintain a central SSL policy in an
administrative project and reference it from target HTTPS proxies or target SSL
proxies in different projects.

Cross-project referencing is supported for global and regional SSL policies. You
can use cross-project referencing with the following load balancers:

* Global external Application Load Balancer
* Regional external Application Load Balancer
* Cross-region internal Application Load Balancer
* Regional internal Application Load Balancer
* Global external proxy Network Load Balancer

For more information, see
[Cross-project SSL policy referencing](https://docs.cloud.google.com/load-balancing/docs/ssl-policies-concepts#cross-project-referencing).

---
## 2026-08-19

### Feature

Global Front End combines global external Application Load Balancers, Google Cloud Armor,
Cloud CDN, and Service Extensions into one solution
to help deliver, scale, and secure your
internet-facing applications.

For more information, see [Global Front End](https://docs.cloud.google.com/load-balancing/docs/https#global-front-end).

This feature is available in **Preview**.

---
## 2026-08-04

### Feature

Regular expression URL rewrites (`regexRewrite`) for route rules in URL maps are
now available for Application Load Balancers. You can use regular expression
pattern rewrite actions to rewrite URL paths by substituting or removing URL
path components before forwarding requests to your backends.

For more information, see [Regular expression URL rewrites for route
rules](https://docs.cloud.google.com/load-balancing/docs/url-map-concepts#regex-url-rewrite).

This feature is in **Preview**.

---
## 2026-07-31

### Feature

Cloud Load Balancing introduces a new version of the Network Load
Balancer—the global external passthrough Network Load Balancer, which is the global variant of the
regional external passthrough Network Load Balancer. The load balancer is available in **Preview**.

This load balancer variant solves use cases for Security Service Edge (SSE), DNS
hosting, Adtech (real-time bidding), real-time communications (RTC), live
streaming, and online gaming, among others.

Global external passthrough Network Load Balancers are Layer 4 passthrough load balancers that
distribute external traffic among backends (instance groups or network endpoint
groups) that can reside in multiple Google Cloud regions. By using
Google's global anycast IP routing, the global external passthrough Network Load Balancer steers
user traffic to the closest region with healthy backends and available capacity,
delivering ultra-low latency and dynamic cross-region failover
to ensure resilience to regional outages.

The load balancer provides you with two external IP addresses, each served by a
disjoint and isolated global load balancing control and data plane server
infrastructure (also known as an *availability group*) to provide high
availability.

The load balancer supports
TCP, UDP, ESP, GRE, ICMP, and ICMPv6
traffic and can
handle both IPv4 and IPv6 traffic. You can deploy your
backends in any of the following Google Cloud regions:

* North America: `us-west1`, `us-west4`, `us-east4`, `us-east5`
* Europe: `europe-west2`, `europe-west3`
* Asia: `asia-southeast1`, `asia-south1`, `asia-northeast1`
* South America: `southamerica-east1`
* Africa: `africa-south1`
* Australia: `australia-southeast1`

Note that this release doesn't support GKE backends
for the global external passthrough Network Load Balancer.

For details on the new load balancer, see [Global external passthrough Network Load Balancer overview](https://docs.cloud.google.com/load-balancing/docs/network/global-networklb-architecture).

---
## 2026-07-27

### Feature

Service load balancing policies (`serviceLbPolicy`) are now supported for
regional external Application Load Balancers and regional internal Application Load Balancers. This feature enables
advanced load balancing optimizations such as custom load balancing algorithms,
auto-capacity draining, failover thresholds, and the ability to designate
preferred backends for these load balancers.

For more information, see [Advanced load balancing
optimizations](https://docs.cloud.google.com/load-balancing/docs/service-lb-policy).

This feature is in **Preview**.

---
## 2026-07-20

### Feature

For regional external passthrough Network Load Balancers, you can reserve specific or automatically
allocated bring your own IP (BYOIP) IPv6 addresses before creating a load
balancer, so that the IPv6 address persists independently of the load balancer's lifecycle. You can also promote an ephemeral BYOIP IPv6 address that is in use
by a load balancer to a reserved static IP address.

For more information, see the following documentation:

* [Set up a regional external passthrough Network Load Balancer with a backend service](https://docs.cloud.google.com/load-balancing/docs/network/setting-up-network-backend-service#byoip-ipv6).
* [Set up a regional external passthrough Network Load Balancer for multiple IP protocols](https://docs.cloud.google.com/load-balancing/docs/network/setting-up-networklb-multiple-protocols#byoip-ipv6)
* [Set up a regional external passthrough Network Load Balancer with zonal NEGs](https://docs.cloud.google.com/load-balancing/docs/network/setting-up-network-zonal-neg#byoip-ipv6)

This feature is in **Preview**.

---
## 2026-06-02

### Feature

TLS post-quantum key exchange support is now available for
Application Load Balancers and external proxy Network Load Balancers.
Post-quantum key exchange is
essential for protecting today's traffic from future quantum computing
decryption risks (*harvest now, decrypt later* attacks).
With post-quantum key exchange enabled, the
load balancer uses post-quantum key exchange with clients that support TLS
1.3 and `X25519MLKEM768` key exchange.

This feature is rolling out in three phases:

* Phase 1 (Until October 2026): Post-quantum key exchange is not enabled by
  default. Customers can elect to opt in and enable it using their SSL policy.
* Phase 2 (October 2026 through October 2027): The feature is enabled by
  default. Customers can elect to defer (opt out) if required.
* Phase 3 (After October 2027): The feature is enabled by default,
  and options to defer are no longer effective.

We strongly encourage you to enable post-quantum key exchange now, even before
it is turned on by default. The opportunity to test this today will help you
verify that clients and any intermediate network devices can properly negotiate
post-quantum key exchange.

For more information, see [Post-quantum key exchange](https://docs.cloud.google.com/load-balancing/docs/post-quantum-tls#post-quantum-key-exchange).

---
## 2026-06-01

### Feature

A modernized, component-centric interface for Cloud Load Balancing is available
in **Preview**. This inaugural release provides an expanded perspective of load
balancing infrastructure, offering enhanced transparency into individual
component configurations.

[Go to Cloud Console](https://console.cloud.google.com/net-services/loadbalancing/advanced)

The key features of this release include the following:

* **Comprehensive resource inventory**: A centralized, searchable, and sortable
  management layer for granular resources—including forwarding rules,
  target proxies, and TLSRoutes—facilitating detailed monitoring of
  resource status and interdependencies.
* **Interactive resource topology**: A contextual visualization tool that maps
  traffic flow from forwarding rules through proxies to backends, enabling
  technical teams to efficiently analyze dependencies and accelerate issue
  resolution.
* **Integrated audit logging**: Embedded audit logs within the console that
  offer a unified module for monitoring and tracking
  historical configuration changes.

---
## 2026-05-26

### Feature

For global external Application Load Balancers, you can configure Cloud CDN cache policies at
various levels of a URL map. This provides granular control over caching
policies based on criteria like hostname, URL path, HTTP headers, and query
parameters. This feature is in **General availability**.

For more information, see [Configure a Cloud CDN cache policy](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-global-traffic-mgmt#cdn-cache-policy).

### Feature

Frontend configuration for load balancing incoming IPv6 traffic is now supported
for the following load balancers:

* Regional external Application Load Balancer
* Regional external proxy Network Load Balancer
* Regional internal Application Load Balancer
* Regional internal proxy Network Load Balancer
* Cross-region internal Application Load Balancer
* Cross-region internal proxy Network Load Balancer

This feature is in **Preview**.

For more information, see the following documentation:

* [Forwarding rules overview](https://docs.cloud.google.com/load-balancing/docs/forwarding-rule-concepts)
* [IPv6 for Application Load Balancers and proxy Network Load Balancers](https://docs.cloud.google.com/load-balancing/docs/ipv6)
* [Convert Application Load Balancer to IPv6](https://docs.cloud.google.com/load-balancing/docs/https/convert-applb-dualstack)
* [Convert Proxy Network Load Balancer to IPv6](https://docs.cloud.google.com/load-balancing/docs/tcp/convert-proxynetlb-dualstack)
* [Proxy-only subnets for Envoy-based load balancers](https://docs.cloud.google.com/load-balancing/docs/proxy-only-subnets#proxy_only_subnet_create)

---
## 2026-05-22

### Feature

Application Load Balancers now support the configuration of a
[traffic duration](https://docs.cloud.google.com/load-balancing/docs/backend-service#applb-csm-traffic-duration)
setting when you add backends to backend services. You can configure this
setting as `SHORT` or `LONG` based on the response time needed by backends to
complete HTTP requests.

Application Load Balancers also support the use of the
[*in-flight* balancing mode](https://docs.cloud.google.com/load-balancing/docs/backend-service#bmtc-inflight)
that lets you configure the load balancer's traffic distribution to supported
backends when requests take more than a second to complete.

This feature is in **General availability**.

---
## 2026-05-21

### Feature

Zonal affinity, which was previously available in Preview,
is generally available (GA).

For more information, see [Zonal affinity for internal passthrough Network Load Balancers](https://docs.cloud.google.com/load-balancing/docs/internal/zonal-affinity).

---
## 2026-05-19

### Feature

Google tag gateway for advertisers lets website owners host and deploy Google
tags through Google Cloud. You can use a
global external Application Load Balancer to route measurement traffic on your website through your
domain for improved measurement data accuracy. This provides more reliable data
for advertising campaign optimization.

For more information, see [Google tag gateway for advertisers](https://docs.cloud.google.com/load-balancing/docs/https#tag-gateway).

---
## 2026-05-14

### Feature

You can use three new variables in custom request and response headers for
Application Load Balancers:

* `asn`: The Autonomous System Number (ASN) associated with the client's IP
  address.
* `cloud_trace_id`: The trace ID extracted (or generated) from the HTTP request
  header.
* `hostname`: The original hostname specified by the client in the `Host` HTTP
  request header. This allows preservation of the original host header
  (equivalent to `X-Forwarded-Host`).

These variables are available for both global external Application Load Balancers
and classic Application Load Balancers.

For more information, see [Create custom headers in backend services](https://docs.cloud.google.com/load-balancing/docs/https/custom-headers-global).

---
## 2026-04-30

### Feature

Backend Cloud Storage buckets are available for regional external Application Load Balancers and
regional internal Application Load Balancers.

For more information, see:

* [Set up a regional external Application Load Balancer with Cloud Storage buckets](https://docs.cloud.google.com/load-balancing/docs/https/setup-reg-ext-app-lb-backend-buckets)
* [Set up a regional internal Application Load Balancer with Cloud Storage buckets](https://docs.cloud.google.com/load-balancing/docs/l7-internal/setup-regional-internal-buckets)
* [Set up a regional external Application Load Balancer with Cloud Storage buckets in a Shared VPC environment](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-reg-ext-shared-vpc-backend-buckets)
* [Set up a regional internal Application Load Balancer with Cloud Storage buckets in a Shared VPC environment](https://docs.cloud.google.com/load-balancing/docs/l7-internal/setup-regional-internal-shared-vpc-buckets)

This feature is in **General availability**.

---
## 2026-04-27

### Feature

A new quota system governing the configuration size of Application Load Balancer
is now available in **Preview**. This update increases the individual URL map
size limit from 64 KB and 128 KB to 1 MB. For more information,
see [URL map size and quota units](https://docs.cloud.google.com/load-balancing/docs/url-map-size-quota).

Key aspects of this feature include:

* Complexity-based quota: *Quota units* reflect URL map complexity (number of
  rules, hostnames, and path matchers).
* Scoped measurement: Quota is measured and enforced on a per-project,
  per-region, or per-VPC depending on Application Load Balancer type.
* Active consumption: Only URL maps currently referenced by forwarding rules
  contribute to quota usage.
* New URL map size limit: Projects enabled for the new quota have a new URL map
  size limit increased to 1 MB for global and regional external and internal
  Application Load Balancers. Classic Application Load Balancer remain
  restricted to 64 KB.

For more information on increasing your limit or to participate in the preview,
please contact [Google Cloud Support](https://cloud.google.com/support).

---
## 2026-04-22

### Feature

Policy profiles in authorization policies let you define the type of
authorization being performed at the load balancer. This feature is
available in **Preview**.

You can choose from the following profile types:

* Request authorization profile (`REQUEST_AUTHZ`): Evaluates access based on
  HTTP request headers. Authorization decisions can be made directly or
  delegated to custom services. This is the default profile.
* Content authorization profile (`CONTENT_AUTHZ`): Enables deep inspection of
  application payloads (headers, body, and trailers). This is used for
  content-based security, such as blocking prompt injection attacks and
  preventing sensitive data leaks. Authorization decisions are always delegated.

Policy profiles are supported for the following Google Cloud services:

* Regional external Application Load Balancers
* Regional internal Application Load Balancers
* Agent Gateway ([Preview](https://cloud.google.com/products#product-launch-stages))
* Secure Web Proxy

To learn more about policy profiles, see [Authorization policy overview](https://docs.cloud.google.com/load-balancing/docs/auth-policy/auth-policy-overview).

---
## 2026-04-10

### Feature

Published service backends let you configure [supported load balancers](https://docs.cloud.google.com/vpc/docs/about-accessing-vpc-hosted-services-endpoints#published-service-backend-support)
or [regional Cloud Service Mesh](https://docs.cloud.google.com/service-mesh/docs/regional-cloud-service-mesh#configuring-published-service-backends) to route
traffic to published services through Private Service Connect endpoints.

For more information, see
[Published service backends](https://docs.cloud.google.com/load-balancing/docs/backend-service#Published-service-backends).

This feature is in **Preview**.

---
## 2026-04-05

### Feature

Certificate Manager certificates are available in Google Cloud console
while provisioning a load balancer.

You can select a certificate map for the following load balancers:

* [Global external Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/https/setup-global-ext-https-compute#ssl-cert)
* [Classic Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/https/ext-https-lb-simple#ssl-cert)
* [Global external proxy Network Load Balancers](https://docs.cloud.google.com/load-balancing/docs/tcp/set-up-global-ext-proxy-ssl#ssl-cert)
* [Classic proxy Network Load Balancers](https://docs.cloud.google.com/load-balancing/docs/ssl/setting-up-ssl#ssl-cert)

You can select a Certificate Manager certificate
for the following load balancers:

* [Regional external Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-reg-ext-https-lb#lb-config)
* [Regional internal Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/l7-internal/setting-up-l7-internal#lb-config)
* [Cross-region internal Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/l7-internal/setting-up-l7-cross-reg-internal#lb-config)

This feature is in **General availability**.

---
## 2026-03-31

### Feature

SNI-based routing for proxy Network Load Balancers is now available in
**Preview**.

You can now route TLS traffic based on Server Name Indication (SNI) hostnames
by using the new `TLSRoute` resource. The load balancer inspects the
initial unencrypted `ClientHello` message to extract the SNI hostname and
route connections to the appropriate backend service.
This feature provides pure TLS passthrough without terminating the connection
at the load balancer. Key benefits include:

* **End-to-end encryption**: Clients can establish secure mTLS or TLS sessions
  directly with origin servers.
* **Role-oriented management**: The `TLSRoute` API lets platform administrators
  to manage frontend infrastructure while service owners manage their own routes
  and backends independently.
* **Simplified IP management**: Consolidate multiple services behind a single
  [Private Service Connect (PSC) endpoint](https://docs.cloud.google.com/vpc/docs/about-accessing-vpc-hosted-services-endpoints),
  reducing IPv4 address exhaustion.

This feature is available for regional and cross-region proxy Network Load Balancers.

For more information, see:

* [Create a regional external proxy Network Load Balancer load balancer with TLS routes](https://docs.cloud.google.com/load-balancing/docs/tcp/set-up-ext-reg-tcp-proxy-migs#configure-lb-tls-routes)
* [Create a regional internal proxy Network Load Balancer load balancer with TLS routes](https://docs.cloud.google.com/load-balancing/docs/tcp/set-up-int-tcp-proxy-migs#configure-lb-tls-routes)
* [Create a cross-region internal proxy Network Load Balancer load balancer with TLS routes](https://docs.cloud.google.com/load-balancing/docs/tcp/setup-cross-reg-proxy-migs#configure-lb-tls-routes)

---
## 2026-02-24

### Other

Backend Cloud Storage buckets are available for
regional external Application Load Balancers, regional internal Application Load Balancers, and
cross-region internal Application Load Balancers in a Shared VPC environment.

Support for this feature is available in **Preview** for
regional external Application Load Balancers and regional internal Application Load Balancers and in
**General availability** for cross-region internal Application Load Balancers. For more information,
see:

* [Set up a regional external Application Load Balancer with Cloud Storage buckets in a Shared VPC environment](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-reg-ext-shared-vpc-backend-buckets)
* [Set up a regional internal Application Load Balancer with Cloud Storage buckets in a Shared VPC environment](https://docs.cloud.google.com/load-balancing/docs/l7-internal/setup-regional-internal-shared-vpc-buckets)
* [Set up a cross-region internal Application Load Balancer with Cloud Storage buckets in a Shared VPC environment](https://docs.cloud.google.com/load-balancing/docs/l7-internal/setup-crilb-shared-vpc-backend-buckets)

---
## 2026-02-23

### Feature

Backend mutual TLS (mTLS) and backend authenticated TLS is now
**Generally available** for cross-region internal Application Load Balancers.

This update complements existing support for global and regional
Application Load Balancers, allowing you to enforce bidirectional
identity verification across your regional deployments.

For details, see the following:

* [Backend mTLS overview](https://docs.cloud.google.com/load-balancing/docs/backend-authenticated-tls-backend-mtls)
* [Set up backend authenticated TLS](https://docs.cloud.google.com/load-balancing/docs/backend-authenticated-tls-setup)
* [Set up backend mTLS](https://docs.cloud.google.com/load-balancing/docs/backend-mtls-setup)

---
## 2026-01-28

### Feature

To enhance security and help meet stringent compliance requirements like
FedRAMP, you can now apply a FIPS-compliant SSL policy to your
Application Load Balancers and proxy Network Load Balancers. This update also introduces
the ability to enforce TLS 1.3 as the minimum protocol version.

**New `FIPS_202205` profile**

The new `FIPS_202205` profile, available as a predefined SSL policy, restricts
the load balancer to use only FIPS 140-2/140-3 validated cryptographic modules
and ciphers.

When this profile is selected, the load balancer:

* Enforces strict TLS settings, negotiating connections
  only using TLS 1.2 or TLS 1.3.
* Uses a limited set of approved cipher suites for TLS 1.2,
  such as the cipher suites in `ECDHE-RSA-AES-GCM`
  and `ECDHE-ECDSA-AES-GCM` families.
* Excludes non-FIPS ciphers for TLS 1.3, such as `TLS_CHACHA20_POLY1305_SHA256`.

**Minimum TLS 1.3 Enforcement**

You can now specify TLS 1.3 as the minimum version for your SSL policy, which
must be paired with the `RESTRICTED` profile. If you mandate TLS 1.3 as the
minimum version, any clients attempting to connect via TLS 1.2 or lower will be
rejected. Ensure your client ecosystem supports TLS 1.3 before enforcing this
minimum TLS version.

For more information, see the following:

* [SSL policies overview](https://docs.cloud.google.com/load-balancing/docs/ssl-policies-concepts)
* [Use SSL policies](https://docs.cloud.google.com/load-balancing/docs/use-ssl-policies)

This feature is in **General availability**.

---
## 2026-01-23

### Feature

Application Load Balancers now support the configuration of a
[traffic duration](https://docs.cloud.google.com/load-balancing/docs/backend-service#applb-csm-traffic-duration)
setting when you add backends to the backend services. You can configure this
setting as `SHORT` or `LONG` based on the response time needed by backends to
complete HTTP requests.

Application Load Balancers also support the use of a new
[*in-flight* balancing mode](https://docs.cloud.google.com/load-balancing/docs/backend-service#bmtc-inflight)
that lets you configure the load balancer's traffic distribution to supported
backends when requests take more than a second to complete.

This feature is available in **Preview**.

---
## 2026-01-19

### Feature

Backend buckets are available for
regional external Application Load Balancers and regional internal Application Load Balancers.

This feature enables to serve static content (such as images, video, and CSS)
confined to a specific region, helping you meet strict data residency and
compliance requirements for regulated workloads. This update ensures backend
bucket availability across the entire Application Load Balancers portfolio.

For more information, see the following:

* [Set up a regional external Application Load Balancer with Cloud Storage buckets](https://docs.cloud.google.com/load-balancing/docs/https/setup-reg-ext-app-lb-backend-buckets)
* [Set up a regional internal Application Load Balancer with Cloud Storage buckets](https://docs.cloud.google.com/load-balancing/docs/l7-internal/setup-regional-internal-buckets)

This feature is in **Preview**.

---
## 2026-01-16

### Feature

**Managed workload identity** is available for **backend mutual TLS (mTLS)** in
global external Application Load Balancers.

This feature allows to:

* **Streamline certificate management**: Managed workload identity enables
  automated certificate and trust management for backend mTLS through seamless
  integration with Certificate Authority Service and Certificate Manager.
* **Eliminate operational toil**: Certificates are automatically rotated based
  on the workload identity pool's configuration, removing the complexity and
  manual bottleneck of private key provisioning and maintenance.
* **Improve visibility and governance**: Gain visibility into communication
  between distributed services and proactively apply governance to workloads
  across environments.

For more information, see
[Backend mTLS with managed workload identity overview](https://docs.cloud.google.com/load-balancing/docs/managed-workload-identities-load-balancers-overview)

This feature is in **Preview**.

---
## 2025-12-17

### Security

Starting *December 17, 2025*, requests with request methods that aren't
compliant with [RFC 9110, Section
5.6.2](https://datatracker.ietf.org/doc/html/rfc9110#section-5.6.2) will be
rejected by a first-layer Google Front End (GFE) before reaching your load
balancer or its backends. Previously, such non-compliant requests would have
been rejected by the load balancer or its backends with a variety of error
codes. With the GFE now handling such requests, you might observe a small
decrease in error rates.

This change applies only to global external Application Load Balancers and classic Application Load Balancers.

---
## 2025-12-03

### Feature

**Regular expressions matchers in host and route rules in URL maps**

You can now use regular expressions to configure more flexible and precise
traffic routing rules within URL maps for Application Load Balancer. This feature
lets you leverage the power of RE2 syntax for matching on:

* **Route rules**: Within `pathMatchers`, the `matchRules` array now supports a
  `regexMatch` field to validate the URL path against a specified regex pattern.
* **Header matches**: Within `matchRules`, the `headerMatches` array now
  supports a `regexMatch` field for pattern matching against HTTP header values.
* **Query parameter matches**: Within `matchRules`, the `queryParameterMatches`
  array now supports a `regexMatch` field for pattern matching against HTTP
  query parameters values.

This feature is available for the following load balancers:

* Regional internal Application Load Balancer
* Cross-region internal Application Load Balancer
* Regional external Application Load Balancer

For more details on usage and syntax, see [URL map concepts: Regular expressions
matchers in host and route
rules](https://docs.cloud.google.com/load-balancing/docs/url-map-concepts#regex-support).

This feature is in **Preview.**

---
## 2025-12-02

### Feature

Backend mutual TLS (mTLS) and backend authenticated TLS are now
**Generally available** for the following regional Application Load Balancers:

* Regional external Application Load Balancers
* Regional internal Application Load Balancers

This update complements existing support for global external Application Load Balancers,
allowing you to enforce bidirectional identity verification
across your regional deployments.

For details, see the following:

* [Backend mTLS overview](https://docs.cloud.google.com/load-balancing/docs/backend-authenticated-tls-backend-mtls)
* [Set up backend authenticated TLS](https://docs.cloud.google.com/load-balancing/docs/backend-authenticated-tls-setup)
* [Set up backend mTLS](https://docs.cloud.google.com/load-balancing/docs/backend-mtls-setup)

---
## 2025-11-04

### Feature

`GRPC_WITH_TLS` health checks are used for health checking gRPC backends
with TLS enabled. For more information, see the following:

* [Success criteria for gRPC](https://docs.cloud.google.com/load-balancing/docs/health-check-concepts#criteria-protocol-grpc)
* [Create health checks](https://docs.cloud.google.com/load-balancing/docs/health-checks#create-hc)

This feature is in **General availability**.

---
## 2025-10-31

### Changed

The global and classic external Application Load Balancers implemented on
Google Front-Ends (GFEs) now reject TLS connections when the client and the load
balancer support ALPN (Application-Layer Protocol Negotiation), but don't share
common ALPN protocols.

Previously, if a client proposed a list of application protocols during the TLS
handshake using the ALPN extension and none were supported by the load balancer,
ALPN would be deactivated and the connection would default to using HTTP/1 as
the default application protocol. After this update, the GFE instead returns
an `SSL_TLSEXT_ERR_ALERT_FATAL` response which causes the load balancer to
terminate the TLS handshake, and the connection to close. This change ensures
that an application-layer protocol is always explicitly negotiated between the
clients and the load balancers that support ALPN.

---
## 2025-10-29

### Feature

You can specify a custom ephemeral `/96` IPv6 address range when creating a
regional IPv6 forwarding rule. For more information, see the following:

* [Internal passthrough Network Load Balancer overview](https://docs.cloud.google.com/load-balancing/docs/internal)
* [Backend service-based external passthrough Network Load Balancer overview](https://docs.cloud.google.com/load-balancing/docs/network/networklb-backend-service)
* [Protocol forwarding overview](https://docs.cloud.google.com/load-balancing/docs/protocol-forwarding)

This feature is in **General availability**.

---
## 2025-10-28

### Feature

Application Load Balancers support authorization policies that let you
establish access control checks for incoming traffic.

For details, see
[Authorization policy overview](https://docs.cloud.google.com/load-balancing/docs/auth-policy/auth-policy-overview).

This feature is in **General availability**.

### Feature

Both internal passthrough Network Load Balancers and external passthrough Network Load Balancers support load balancing to managed
instance groups (MIGs) comprised of IPv6-only VM instances.

For more details, see the following pages:

* [Set up an external passthrough Network Load Balancer with a backend service](https://docs.cloud.google.com/load-balancing/docs/network/setting-up-network-backend-service)
* [Set up an internal passthrough Network Load Balancer with VM instance group backends](https://docs.cloud.google.com/load-balancing/docs/internal/setting-up-internal)

This feature is in **General availability**.

---
## 2025-10-06

### Feature

Percentage-based request mirroring is now supported for the global and regional external Application Load Balancers (classic is not supported). By default, the mirrored backend service receives all requests, even if the original traffic is being split between multiple weighted backend services. You
can now configure the mirrored backend service to receive only a percentage of the
requests by using the `mirrorPercent` flag to specify the percentage of
requests to be mirrored, expressed as a value between 0 and 100.0.

For an example, see [Set up traffic management for regional external Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-reg-traffic-mgmt#mirror_traffic).

This feature is available in **General availability**.

---
## 2025-09-17

### Security

A security fix was made which changes the behavior of requests and responses sent with the `Transfer-Encoding: Chunked` header to be more RFC 9112 compliant. The [RFC states](https://datatracker.ietf.org/doc/html/rfc9112#name-chunked-transfer-coding) that both the `chunked_body` and the `last-chunk` fields must end in `CRLF`. This is now enforced.

---
## 2025-09-12

### Changed

The global and classic external Application Load Balancers implemented on Google Front-Ends (GFEs) now support HTTP/1.0 explicitly as a protocol during ALPN (Application-Layer Protocol Negotiation) negotiation.

Previously, when the GFEs didn't support HTTP/1.0 explicitly, the GFE would return an `SSL_TLSEXT_ERR_NOACK` response, disable ALPN, and fall back to using HTTP/1 (which includes HTTP/1.0 and HTTP/1.1) as the default application protocol. After this change, GFEs will instead return `HTTP/1.0`, which provides clients with positive confirmation that their advertised `HTTP/1.0` was accepted.

You are not expected to make any changes with this update. If a TLS handshake with HTTP/1.0 is unsuccessful, please contact [support](https://cloud.google.com/load-balancing/docs/getting-support).

---
## 2025-08-26

### Feature

The internal and external passthrough Network Load Balancers now support load balancing to unmanaged instance groups comprised of IPv6-only VM instances.

Protocol forwarding also supports IPv6-only target instances.

For more details, see the following pages:

* [Protocol forwarding overview](https://cloud.google.com/load-balancing/docs/protocol-forwarding)
* [Backend service-based external passthrough Network Load Balancer overview](https://cloud.google.com/load-balancing/docs/network/networklb-backend-service)
* [Internal passthrough Network Load Balancer overview](https://cloud.google.com/load-balancing/docs/internal)
* [Set up an internal passthrough Network Load Balancer with IPv6-only subnets and backends](https://cloud.google.com/load-balancing/docs/internal/setting-up-internal#configure-ipv6-only)

This feature is available in **General Availability**.

---
## 2025-08-05

### Feature

Cross-region internal Application Load Balancers can now route requests for static content to Cloud Storage buckets.

For more information, see [Set up a cross-region internal Application Load Balancer with Cloud Storage buckets](https://cloud.google.com/load-balancing/docs/l7-internal/setup-cross-region-internal-https-buckets).

This capability is now in **General Availability**.

---
## 2025-07-30

### Changed

**Starting October 15, 2025, the global and classic external Application Load Balancers are improving HTTP header handling for headers with obs-fold values to comply with the [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112.html#section-5.2) standard**

Previously, these load balancers would forward HTTP headers with obs-fold values (those split across multiple lines, with subsequent lines starting with a space or a tab) without any changes. Starting October 15, 2025, each obs-fold will be replaced with one or more space characters (SP octets) before forwarding the message upstream. This ensures that the header is correctly interpreted as a single line, as required by the HTTP specification.

**What you need to do**

Review your current client applications and backend services before October 15, 2025 and ensure that they generate HTTP headers with obs-fold values in a single-line format when communicating with these load balancers.

Because the obs-fold header fields have been deprecated in RFC 9112, compliant clients and servers should already avoid using this format. However, there is a possibility that services that specifically rely on the old, non-compliant multi-line format of headers with obs-fold values might experience unexpected behavior. You should proactively check your backend service logs for any errors originating from your services due to the modified obs-fold headers.

For more information on the HTTP specification regarding headers with obs-fold values, review [RFC 9112, Section 5.2: Obsolete Line Folding](https://www.rfc-editor.org/rfc/rfc9112.html#section-5.2).

---
## 2025-07-28

### Feature

Global external Application Load Balancers now support the [JA4 fingerprint](https://github.com/FoxIO-LLC/ja4/blob/main/technical_details/JA4.md). The JA4 fingerprint can be added to a [custom request header](https://cloud.google.com/load-balancing/docs/https/custom-headers-global?variables#variables) using the `tls_ja4_fingerprint` variable.

This capability is now in **General Availability**.

---
## 2025-07-09

### Feature

Application Load Balancers and Proxy Network Load Balancers now support TLS certificates with large key sizes. Previously, these load balancers supported only certificates with RSA-2048 or ECDSA P-256 key types. With this update, you can now use self-managed certificates with RSA-3072, RSA-4096, and ECDSA P-384 keys.

**Key details**:

* Supported key types (for self-managed certificates): RSA-2048, RSA-3072, RSA-4096, ECDSA P-256, and ECDSA P-384
* Load balancing coverage for self managed certificates:

  + Certificate Manager SSL certificates: Global and regional load balancing
  + Compute Engine SSL Certificates: Regional load balancing
* Pricing: An additional charge of $0.45 per 1 million connections applies with certificates that use RSA-3072 and RSA-4096 key types. There are no per-connection charges for certificates that use RSA-2048, ECDSA P-256, or ECDSA P-384 key types.

For more information, see the documentation for [Supported key types](https://cloud.google.com/load-balancing/docs/ssl-certificates#key-types).

This capability is now in **General Availability**.

---
## 2025-07-08

### Feature

Zonal affinity, configured on the backend service of an internal passthrough Network Load Balancer, lets you limit cross-zone traffic, reduce latency, and improve performance, all while maintaining the benefits of a multi-zonal architecture.

Internal passthrough Network Load Balancers support three zonal affinity options that offer varying degrees of preference for routing new connections to eligible backends that are in the same zone as a supported client.

For more information, see [Zonal affinity for internal passthrough Network Load Balancers](https://cloud.google.com/load-balancing/docs/internal/zonal-affinity).

This feature is in **Preview**.

---
## 2025-06-26

### Feature

In typical HTTPS communication, neither the load balancer nor the backend verify each other's identity, assuming that they are within a secure perimeter and can be trusted. However, when perimeter security needs reinforcement or communication extends beyond the perimeter, backend mTLS becomes essential. Backend mTLS ensures secure communication by requiring both the load balancer and the backend to mutually verify their identities.

With *backend authenticated TLS*, the load balancer verifies the backend server's certificate by checking its chain of trust, thereby confirming the backend's identity. Conversely, with *backend mTLS*, the backend server verifies the client certificate presented by the load balancer. Together, these mechanisms enable backend mTLS, ensuring that both parties validate each other's identity.

Backend mTLS complements frontend mTLS, which is already generally available (GA).

For details, see the following:

* [Backend mTLS overview](https://cloud.google.com/load-balancing/docs/backend-authenticated-tls-backend-mtls)
* [Set up backend authenticated TLS](https://cloud.google.com/load-balancing/docs/backend-authenticated-tls-setup)
* [Set up backend mTLS](https://cloud.google.com/load-balancing/docs/backend-mtls-setup)

This capability is in **General Availability** for global external Application Load Balancers.

---
## 2025-06-13

### Feature

Cloud Load Balancing supports load balancing to multi-NIC instances that use [Dynamic NICs](https://cloud.google.com/vpc/docs/multiple-interfaces-concepts).

This capability is in **Preview**.

---
## 2025-06-03

### Feature

Application Load Balancers now support the use of *custom metrics* that let you configure your load balancer's traffic distribution behavior to be based on metrics specific to your application or infrastructure requirements, rather than Google Cloud's standard utilization or rate-based metrics. Defining custom metrics for your load balancer gives you the flexibility to route application requests to the backend instances and endpoints that are most optimal for your workload.

For more information, see [Custom metrics for Application Load Balancers](https://cloud.google.com/load-balancing/docs/https/applb-custom-metrics).

This capability is in **General availability**.

### Feature

Cleartext HTTP/2 over TCP, also known as H2C, lets you use HTTP/2 without TLS. H2C is supported by internal and external Application Load Balancers for both of the following connections:

* Connections between clients and the load balancer. No special configuration is required. Support for this capability is already in **General Availability**.
* Connections between the load balancer and its backends. Support for this capability is now in **General Availability**.

  To configure H2C for connections between the load balancer and its backends, you set the backend service protocol to `H2C`.

---
