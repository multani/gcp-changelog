# Network Connectivity Center

## 2026-12-10

### Feature

Network Connectivity Center supports [hybrid spokes in a different project from the hub's project](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/overview#hybrid_spokes) in [Preview](https://cloud.google.com/products#product-launch-stages).

### Fixed

A Network Connectivity Center hub supports multiple routing VPC networks.
To make propagated Private Service Connect
connections available to on-premises networks connected by using hybrid spokes,
the [routing VPC network](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/dynamic-route-exchange-with-vpc-spokes#routing-vpc) that contains the
hybrid spokes must also be a VPC spoke.

---
## 2026-11-10

### Fixed

[IPv6 dynamic routes](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/spoke-filters-overview) (Preview) traffic sent to hybrid spokes from VPC spokes will incur Advanced Data Networking (ADN) charges at the same rate as IPv4 traffic. For detailed pricing information, see [Network Connectivity Center pricing](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/pricing#ncc-pricing).

---
## 2026-10-12

### Fixed

The technical issue causing incorrect billing for [producer VPC spokes](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/producer-vpc-spokes-overview) has been fixed. Starting today, projects with producer VPC spokes linked to Network Connectivity Center hubs will reflect hourly usage fees. Charges on your future billing invoices are based on [Network Connectivity Center pricing](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/pricing#ncc-pricing).

---
## 2026-10-02

### Feature

Network Connectivity Center supports [site-to-site data transfer](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/locations)
in the following country:

* Poland

---
## 2026-09-29

### Feature

[Network Connectivity Center (NCC)](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/overview)
support for [Partner Cross-Cloud Interconnect for Amazon Web Services (AWS)](https://docs.cloud.google.com/network-connectivity/docs/interconnect/concepts/partner-cci-for-aws-overview) is [Generally Available](https://cloud.google.com/products#product-launch-stages).

Billing for [Partner Cross-Cloud Interconnect for Amazon Web Services (AWS)](https://docs.cloud.google.com/network-connectivity/docs/interconnect/concepts/partner-cci-for-aws-overview)
is going to commence over the next 30 days following General Availability. For the
most current billing information, see
[Network Connectivity Center pricing](https://cloud.google.com/network-connectivity/pricing).

---
## 2026-09-10

### Feature

Support for [global Google APIs for endpoint propagation through Network
Connectivity Center](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/psc-propagated-connection-overview#access-gapi-through-psc) is available in
[Preview](https://cloud.google.com/products#product-launch-stages).

For information about the new quota for propagated global Google APIs, see
[NCC quotas](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/quotas#general-ncc-quotas).

---
## 2026-08-31

### Feature

IPv6 dynamic routes support for include and exclude [spoke filters](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/spoke-filters-overview)
for hybrid spokes is available in [Preview](https://cloud.google.com/products#product-launch-stages).

Export filters control which subnets or routes a spoke can
send to the hub. Import filters control which subnets or routes can be
accepted by a spoke from the hub.

---
## 2026-07-10

### Feature

Include and exclude [spoke filters](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/spoke-filters-overview)
for hybrid spokes are [generally available](https://cloud.google.com/products#product-launch-stages).

You can use export filters to control which subnets or routes a spoke can
send to the hub. Import filters control which subnets or routes can be
accepted by a spoke from the hub.

---
## 2026-06-09

### Feature

[NCC Gateway](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/ncc-gateway-overview)
is [generally available](https://cloud.google.com/products#product-launch-stages).

NCC Gateway lets you enable security functions, such
as third-party Security Service Edge (SSE), for cross-cloud network traffic.
You can use [Secure Access Connect](https://docs.cloud.google.com/secure-access-connect/docs/overview) with
NCC Gateway to securely connect remote workforces to private
applications in Google Cloud, on-premises, or other cloud providers and to
public applications, like Palo Alto Networks Prisma Access.

For information about pricing, see
[NCC Gateway pricing](https://cloud.google.com/network-connectivity/pricing#ncc-gateway-pricing).

---
## 2026-04-14

### Feature

Network Connectivity Center (NCC) support for
[Partner Cross-Cloud Interconnect for Amazon Web Services (AWS)](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/overview#partner-cross-cloud-interconnect-spokes)
is available in [public preview](https://cloud.google.com/products#product-launch-stages).

---
## 2026-03-25

### Feature

Include and exclude [spoke filters](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/spoke-filters-overview)
for hybrid spokes are available in [public preview](https://cloud.google.com/products#product-launch-stages).

You can use export filters to control which subnets or routes a spoke can
send to the hub. Import filters control which subnets or routes can be
accepted by a spoke from the hub.

---
## 2026-02-19

### Feature

Producer VPC spokes support for
[Google Cloud NetApp Volumes](https://docs.cloud.google.com/netapp/volumes/docs/get-started/configure-access/networking)
is [generally available](https://cloud.google.com/products#product-launch-stages).

---
## 2025-12-17

### Feature

Support for [privately used public IPv4 addresses](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/vpc-spokes-overview#privately-used-public-ip-addresses) is [generally available](https://docs.cloud.google.com/products#product-launch-stages) in Network Connectivity Center.

This feature lets you exchange privately used public IPv4 addresses with
VPC spokes and producer VPC spokes.

---
## 2025-12-16

### Feature

Network Connectivity Center supports [site-to-site data transfer](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/locations)
in the following countries:

* Brazil
* Indonesia
* South Africa

---
## 2025-08-29

### Feature

Static routes for Network Connectivity Center are available in [GA](https://cloud.google.com/products#product-launch-stages).

You can use static routes to define the next hop along the path that network traffic takes to reach a given destination. For more information about using static routes with Network Connectivity Center, see the
[Static routes overview](https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/static-routes-overview).

---
## 2025-08-25

### Feature

[IPv4 and IPv6 address range filtering for VPC spokes](https://cloud.google.com/network-connectivity/docs/network-connectivity-center/how-to/working-with-hubs-spokes#update-spoke-ipv4) is available in [GA](https://cloud.google.com/products#product-launch-stages).

This feature lets you change IPv4 and IPv6 address ranges for VPC spokes that are exported to a hub.

---
## 2025-08-18

### Feature

You can allow the exchange of
[privately used public IPv4 addresses](https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/vpc-spokes-overview#privately-used-public-ip-addresses) with
VPC spokes and producer VPC spokes.

---
## 2025-08-13

### Changed

[Site-to-site data transfer locations](https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/locations) in the following countries have been added to Network Connectivity Center:

* Qatar
* Switzerland

---
## 2025-06-26

### Feature

Static routes for Network Connectivity Center are available in [public preview](https://cloud.google.com/products#product-launch-stages).

You can use static routes to define the next hop along the path that network traffic takes to reach a given destination. For more information about using static routes with Network Connectivity Center, see the
[Static routes overview](https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/static-routes-overview).

---
## 2025-06-09

### Issue

Routes that NCC Gateway advertises don't show up in the list of a VPC network's effective routes.

---
## 2025-06-04

### Announcement

[NCC Gateway](https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/ncc-gateway-overview) is available in [public preview](https://cloud.google.com/products#product-launch-stages).

NCC Gateway is a regional product that enables security functions such as third-party Security Service Edge (SSE) for Cross-Cloud Network traffic. You can use [Secure Access Connect](https://cloud.google.com/secure-access-connect/docs/overview) with NCC Gateway to securely connect remote workforces to private applications in Google Cloud, on-premises, or other cloud providers and to public applications, like Palo Alto Networks Prisma Access and Symantec Cloud Secure Web Gateway.

---
