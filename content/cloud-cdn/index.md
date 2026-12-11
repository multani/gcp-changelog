# Cloud CDN

## 2026-12-02

### Feature

Cloud CDN image optimization offloads compute-intensive image
transformations, such as resizing, cropping, and format conversion to reduce
origin server load and egress costs. Cloud CDN image optimization now
also supports the Coalition for Content Provenance and Authenticity (C2PA)
content credentials. This feature is **Generally Available**.

For more information, see [Image optimization overview](https://docs.cloud.google.com/cdn/docs/imageoptimization).

For information on pricing, see [Cloud CDN pricing](https://cloud.google.com/cdn/pricing).

---
## 2026-08-19

### Feature

[Global Front End](https://docs.cloud.google.com/docs/networking/cross-cloud-network/global-front-end/gfee-overview)
is a unified offering that simplifies billing by consolidating pricing across
networking products, including Cloud CDN,
global external Application Load Balancer, Google Cloud Armor, and Service Extensions,
into one solution to help deliver, scale, and secure your internet-facing
applications. Cloud CDN is included in the
Global Front End Enterprise billing tier. This feature is available in **Preview**.

For more information, see [Global Front End](https://docs.cloud.google.com/cdn/docs/overview#cdn_with_globalfrontend).

---
## 2026-08-17

### Feature

Cloud CDN supports the targeted `CDN-Cache-Control` HTTP response
header [RFC 9213](https://www.rfc-editor.org/rfc/rfc9213). You can use
this header to specify caching directives specifically for Cloud CDN edge
caches without affecting browser-level caching.

For details, see [Cache control header precedence](https://docs.cloud.google.com/cdn/docs/caching#cache-control-headers).

---
## 2026-08-04

### Feature

Cloud CDN supports native image optimization at the Google network edge
for global external Application Load Balancers. This feature offloads
compute-intensive image transformations, such as resizing, cropping,
and format conversion to reduce origin server load and egress costs.
This feature is in **Preview**.

**Note:** During the Preview phase, image optimization is available free of charge.
Charges will apply once it becomes Generally Available (GA).

For more information, see [Optimize images with Cloud CDN](https://docs.cloud.google.com/cdn/docs/imageoptimization).

---
## 2026-07-03

### Feature

Cloud CDN and external Application Load Balancers support self-service
Private Bucket Access for Cloud Storage buckets. This feature allows you to
securely serve content without making your storage buckets public. The access
on the buckets is managed securely via IAM permissions on a Google-managed
service account. This feature is **Generally Available**.

For more information, see [Private bucket access](https://docs.cloud.google.com/cdn/docs/setting-up-cdn-with-bucket#enable_private_bucket_access).

---
## 2026-06-25

### Feature

Cloud CDN and external Application Load Balancers support self-service
Private Bucket Access for Cloud Storage buckets. This feature allows you to
securely serve content without making your storage buckets public. The access
on the buckets is managed securely via IAM permissions on a Google-managed
service account. This feature is **Generally Available**.

For more information, see [Private bucket access](https://docs.cloud.google.com/cdn/docs/setting-up-cdn-with-bucket#enable_private_bucket_access).

---
## 2026-05-26

### Feature

For [global external Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-global-traffic-mgmt#cdn-cache-policy), you can configure Cloud CDN
cache policies at various levels of a URL map, providing more granular control
over caching. You can now apply specific caching logic based on hostnames,
URL paths, HTTP headers, and query parameters. This feature is
**Generally Available**.

For more information, see [Cache policies in URL maps](https://docs.cloud.google.com/cdn/docs/caching#cache-policies-url-maps).

---
## 2026-04-30

### Feature

Google Kubernetes Engine (GKE) Gateway supports Cloud CDN to help you cache
content closer to your users, improve application latency, and reduce origin
load. Using GKE Gateway APIs, you can configure, manage, and fine-tune caching
configurations for different segments of your traffic. This feature is **Generally Available**.

For more information, see [Configure Cloud CDN for Gateway](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-cdn-for-gateway).

---
## 2026-04-13

### Feature

Google Kubernetes Engine (GKE) Gateway supports Cloud CDN to help you cache
content closer to your users, improve application latency, and reduce origin
load. Using GKE Gateway APIs, you can configure, manage, and fine-tune caching
configurations for different segments of your traffic. This feature is in **Preview**.

For more information, see [Configure Cloud CDN for Gateway](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-cdn-for-gateway).

---
## 2026-03-30

### Feature

For [global external Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-global-traffic-mgmt#cdn-cache-policy), you can configure Cloud CDN
cache policies at various levels of a URL map, providing more granular control
over caching. You can now apply specific caching logic based on hostnames,
URL paths, HTTP headers, and query parameters. This feature is in **Preview**.

For more information, see [Cache policies in URL maps](https://docs.cloud.google.com/cdn/docs/caching#cache-policies-url-maps).

---
## 2025-11-13

### Feature

Cloud CDN lets you [add custom code to the request processing path](https://docs.cloud.google.com/cdn/docs/integration-with-service-extensions) of global external Application Load Balancers by using Service Extensions edge extensions (pre-cache) and traffic extensions (post-cache). These extensions help you manipulate request headers early in the processing lifecycle to influence caching and routing decisions. This feature is in **General Availability**.

---
## 2025-10-07

### Feature

Cloud CDN provides predefined dashboards that are enabled by default for a quick
insight into system health and performance. These dashboards display key metrics
that enable you to monitor traffic distribution and cache effectiveness without
manual configuration. This feature is **Generally Available**.

For more information, see [Predefined dashboards](https://docs.cloud.google.com/cdn/docs/logging#predefined-cdn-dashboards).

---
## 2025-06-23

### Feature

Cloud CDN lets you add custom code to the request processing path of global external Application Load Balancers by using Service Extensions edge extensions. These extensions help you implement customizations in the request path pre-cache, which can influence how content is cached and the backend service is selected on the Application Load Balancer. This feature is in **Preview**.

For more information, see [Use Service Extensions for edge computing](https://cloud.google.com/cdn/docs/integration-with-service-extensions).

---
