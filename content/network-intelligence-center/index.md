# Network Intelligence Center

## 2026-12-10

### Feature

[Cloud Network Insights](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/overview)
supports using Terraform to deploy
[Microsoft Azure](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/deploy-azure-monitoring-points)
and [Amazon Web Services (AWS)](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/deploy-aws-monitoring-points)
Monitoring Point installation bundles.

---
## 2026-11-19

### Feature

[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview)
supports testing connectivity from a Datastream private connection to a
Cloud SQL instance.

For more information, see
[Test from a Database Migration Service or Datastream private connection to a Cloud SQL instance](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/how-to/running-connectivity-tests#testing-dms-private-connection).

---
## 2026-10-05

### Feature

[Flow Analyzer](https://docs.cloud.google.com/network-intelligence-center/docs/flow-analyzer/overview)
displays packet drops, allowing you to analyze packet loss in your traffic
flows. For more information, see
[Display flows in packet drop mode](https://docs.cloud.google.com/network-intelligence-center/docs/flow-analyzer/analyze-traffic-flows#display-packet-drops).

---
## 2026-10-01

### Announcement

[Network Services Monitoring](https://docs.cloud.google.com/network-intelligence-center/docs/network-services-monitoring/overview)
is available in **Preview**.

Network Services Monitoring visualizes communication paths and
network metrics for Google Kubernetes Engine services
and workloads with ambient networking enabled.

### Feature

[Cloud Network Insights](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/overview)
supports using Google Cloud CLI commands to download
[Microsoft Azure](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/deploy-azure-monitoring-points)
and [Amazon Web Services (AWS)](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/deploy-aws-monitoring-points)
Monitoring Point installation bundles.

---
## 2026-09-22

### Feature

[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview)
analyzes firewall policy rules that use
[Google Threat Intelligence data](https://docs.cloud.google.com/firewall/docs/threat-intelligence-overview).

---
## 2026-09-14

### Feature

When adding a new Google Cloud Compute Engine, container, or VM Monitoring Point,
[Cloud Network Insights](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/)
lets you generate Google Cloud CLI commands in the Google Cloud console to
download Monitoring Point installation bundles.

---
## 2026-09-09

### Feature

You can deploy Monitoring Points optimized for [Amazon Web Services (AWS)](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/deploy-aws-monitoring-points)
or [Microsoft Azure](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/deploy-azure-monitoring-points)
cloud infrastructure from [Cloud Network Insights](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/).

---
## 2026-08-12

### Feature

[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview)
supports using a Cloud Run job as a source endpoint
for connectivity testing.

For more information, see
[Test from a Cloud Run job to a destination](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/how-to/running-connectivity-tests#test-jobs).

---
## 2026-08-03

### Feature

[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview)
supports testing connectivity from a
Database Migration Service private connection to a Cloud SQL instance.

For more information, see
[Test from a Database Migration Service private connection to a Cloud SQL instance](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/how-to/running-connectivity-tests#testing-dms-private-connection).

---
## 2026-07-08

### Feature

[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview)
analyzes Proxy Network Load Balancers that are configured with
Server Name Indication (SNI) routing for TLS traffic.

---
## 2026-06-08

### Feature

[Cloud Network Insights](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/) is in **General Availability**.

Cloud Network Insights monitors your network and web application performance
across multicloud and hybrid networks and provides visualization tools to help
identify and diagnose network issues.

The following additional features are included in this release:

* **Compute Engine VM Monitoring Points**: [deploy a Monitoring Point](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/add-monitoring-points#gce_vm) optimized for Google Cloud directly to your Google
  Cloud infrastructure using Terraform.
* **Connectivity Tests support**: [run Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/run-connectivity-tests)
  from Cloud Network Insights to validate connectivity
  between endpoints of some dual-ended network paths.

---
## 2026-04-17

### Feature

You can use the [Network Management API](https://docs.cloud.google.com/network-intelligence-center/docs/reference/networkmanagement/mcp)
remote Model Context Protocol (MCP) server to create, view, and delete
[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview).

---
## 2026-03-05

### Feature

The following features are available in
[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview):

* **Google Kubernetes Engine (GKE) Pod as an endpoint**: you can specify a GKE
  Pod as the source or destination endpoint for a connectivity test.
* **IP masquerading evaluation**: Connectivity Tests evaluates whether IP
  masquerading is applied to traffic sent from a GKE Pod endpoint.
  If IP masquerading is applied, the translated address is used for
  the test.
* **Network policy evaluation**: for GKE clusters where
  [FQDN network policies](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/fqdn-network-policies)
  aren't enabled, Connectivity Tests evaluates GKE network policies that apply
  to a GKE Pod endpoint.

For more information, see
[Considerations for Google Kubernetes Engine](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview.md#gke-supported-features).

---
## 2026-02-27

### Feature

[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview)
evaluates [hybrid subnet routing](https://docs.cloud.google.com/vpc/docs/hybrid-subnets#routing), including
routing for
[unmatched resources in hybrid subnets](https://docs.cloud.google.com/vpc/docs/routes#hybrid-subnet-no-match).

---
## 2026-02-25

### Feature

The following features are available in
[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview):

* **Source IP type selection**: you can select a specific source IP address
  type when creating a connectivity test in the Google Cloud console.

  Options include: an internal IP address in a VPC network; an internal IP
  address outside of Google Cloud; an external IP
  address; or automatic source detection that evaluates all possible paths.
* **New network type**: the Network Management API includes the
  [`INTERNET`](https://docs.cloud.google.com/network-intelligence-center/docs/reference/networkmanagement/rest/v1/projects.locations.global.connectivityTests#networktype)
  network type, which maps to the **External IP address** source IP type
  in the Google Cloud console.
* **Your own IP address as the source**: you can select your
  user IP address as the source IP address for a connectivity test in the
  Google Cloud console.
* **Automatic VPC network detection**: for destination IP addresses within
  Google Cloud, Connectivity Tests automatically detects the destination
  VPC network. You no longer need to select it manually.

---
## 2026-02-19

### Feature

[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview)
identifies the following routes as invalid: peering dynamic routes and
Network Connectivity
Center dynamic routes that are dropped due to
[network-](https://docs.cloud.google.com/vpc/docs/quota#per_network) or
[hub-level](https://docs.cloud.google.com/network-connectivity/quotas#quotas_5) quotas.

---
## 2026-02-18

### Feature

[Cloud Network Insights](https://docs.cloud.google.com/network-intelligence-center/docs/cloud-network-insights/overview)
is available in **Preview**.

Cloud Network Insights monitors your network and web application performance across
multicloud and hybrid networks and provides visualization
tools to help identify and diagnose network issues.

Contact your Technical Account Manager to request access.

---
## 2026-02-13

### Feature

[Flow Analyzer](https://docs.cloud.google.com/network-intelligence-center/docs/flow-analyzer/overview)
supports latency mode, allowing you to analyze round-trip time in your
traffic flows.
For more information, see
[Display flows in latency mode](https://docs.cloud.google.com/network-intelligence-center/docs/flow-analyzer/analyze-traffic-flows#display-latency).

---
## 2026-01-29

### Feature

[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview)
analyzes
[firewall policies](https://docs.cloud.google.com/firewall/docs/regional-network-app-lb)
that apply to managed Envoy proxies.

---
## 2025-12-09

### Feature

[Connectivity Tests](https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview)
analyzes configurations that use
[geolocation objects](https://docs.cloud.google.com/firewall/docs/firewall-policies-rule-details#geo-location-object)
in firewall policy rules.

---
## 2025-11-10

### Feature

The following insight types and subtypes are available in Network Analyzer:

* Recommender insight subtypes:
  + `ROUTE_NEXT_HOP_FORWARDING_RULE_IP_MISMATCH`
  + `ROUTE_NEXT_HOP_FORWARDING_RULE_TYPE_INVALID`
  + `ROUTE_NEXT_HOP_ILB_VIP_NOT_ASSIGNED`
  + `ROUTE_NEXT_HOP_IP_NOT_ASSIGNED`
  + `ROUTE_NEXT_HOP_VM_NON_PRIMARY_IP`
  + `ROUTE_NEXT_HOP_VM_WRONG_NETWORK`
  + `ROUTE_NEXT_HOP_VPN_TUNNEL_NOT_ESTABLISHED`
  + `NCC_DYNAMIC_ROUTE_FULLY_SHADOWED`
* Cloud Logging insight types:
  + `ROUTE_INVALID_NEXT_HOP_FORWARDING_RULE_IP_MISMATCH`
  + `ROUTE_INVALID_NEXT_HOP_FORWARDING_RULE_TYPE_INVALID`
  + `ROUTE_INVALID_NEXT_HOP_ILB_VIP_NOT_ASSIGNED`
  + `ROUTE_INVALID_NEXT_HOP_IP_NOT_ASSIGNED`
  + `ROUTE_INVALID_NEXT_HOP_VM_NON_PRIMARY_IP`
  + `ROUTE_INVALID_NEXT_HOP_VM_WRONG_NETWORK`
  + `ROUTE_INVALID_NEXT_HOP_VPN_TUNNEL_NOT_ESTABLISHED`
  + `DYNAMIC_ROUTE_SHADOWED_FULLY_SHADOWED_BY_NCC_SUBNET_ROUTE`
  + `NCC_DYNAMIC_ROUTE_SHADOWED_FULLY_SHADOWED_BY_PEERING_SUBNET_ROUTE`
  + `NCC_DYNAMIC_ROUTE_SHADOWED_FULLY_SHADOWED_BY_STATIC_ROUTE`
  + `NCC_DYNAMIC_ROUTE_SHADOWED_FULLY_SHADOWED_BY_SUBNET_ROUTE`

For more information, see
[Routes with an invalid next hop](https://docs.cloud.google.com/network-intelligence-center/docs/network-analyzer/insight-groups-types#routes_with_an_invalid_next_hop)
and [Shadowed dynamic routes](https://docs.cloud.google.com/network-intelligence-center/docs/network-analyzer/insight-groups-types#shadowed_dynamic_routes).

### Changed

Network Analyzer no longer generates the following insight types and subtypes:

* Recommender insight subtypes:
  + `ROUTE_NEXT_HOP_ILB_BACKEND_IP_FORWARDING_DISABLED`
  + `DYNAMIC_ROUTE_PARTIALLY_SHADOWED`
  + `PEERING_DYNAMIC_ROUTE_PARTIALLY_SHADOWED`
* Cloud Logging insight types:
  + `ROUTE_INVALID_NEXT_HOP_ILB_BACKEND_IP_FORWARDING_DISABLED`
  + `DYNAMIC_ROUTE_SHADOWED_PARTIALLY_SHADOWED_BY_SUBNET_ROUTE`
  + `DYNAMIC_ROUTE_SHADOWED_PARTIALLY_SHADOWED_BY_PEERING_SUBNET_ROUTE`
  + `DYNAMIC_ROUTE_SHADOWED_PARTIALLY_SHADOWED_BY_STATIC_ROUTE`
  + `DYNAMIC_ROUTE_SHADOWED_PARTIALLY_SHADOWED_BY_PEERING_STATIC_ROUTE`

---
## 2025-09-30

### Deprecated

The following insight types and subtypes are no longer supported in [Network Analyzer](https://docs.cloud.google.com/network-intelligence-center/docs/network-analyzer/overview):

* Recommender insight type and subtypes:
  + `google.networkanalyzer.managedservices.cloudSqlInsight`, including `BLOCKED_BY_EGRESS_FIREWALL`, `BLOCKED_BY_ROUTING_ISSUE`, and `INSTANCE_NOT_RUNNING`
  + `CONTROL_PLANE_TO_NODE_BLOCKED_BY_INGRESS_FIREWALL`
  + `CONTROL_PLANE_TO_NODE_BLOCKED_BY_ROUTING_ISSUE`
  + `EXTERNAL_IP_UNASSIGNED`
  + `MISSING_ROUTES_TO_GOOGLE_APIS_AND_SERVICES`
  + `PRIVATE_GOOGLE_ACCESS_DISABLED`
* Cloud Logging insight types:
  + `CLOUD_SQL_PRIVATE_IP_BLOCKED_BY_EGRESS_FIREWALL`
  + `CLOUD_SQL_PRIVATE_IP_BLOCKED_BY_ROUTING_ISSUE`
  + `CLOUD_SQL_PRIVATE_IP_INSTANCE_NOT_RUNNING`
  + `GKE_CONTROL_PLANE_TO_NODE_BLOCKED_BY_INGRESS_FIREWALL_ON_NODE`
  + `GKE_CONTROL_PLANE_TO_NODE_BLOCKED_BY_ROUTING_ISSUE`

---
