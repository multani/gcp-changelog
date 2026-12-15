# Virtual Private Cloud

## 2026-12-14

### Feature

**General Availability**: VPC Flow Logs adds the `encryption_details` field
to report the encryption state of traffic flows. For more information, see
[EncryptionDetails field format](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records#encryption-details).

---
## 2026-12-10

### Feature

**General Availability**: Service producers can enable [VPC-scoped DNS
resolution](https://docs.cloud.google.com/vpc/docs/about-private-service-connect-interfaces#dns) for Private
Service Connect interfaces. Producer workloads can resolve records in Cloud DNS
private zones that are visible to the consumer's VPC network and reach internal
resources by using their domain names.

---
## 2026-12-01

### Feature

**General Availability**: Service producers can [reserve static internal IPv4 or
IPv6 addresses from a network attachment's
subnet](https://docs.cloud.google.com/vpc/docs/about-private-service-connect-interfaces#static-ip-addresses)
for Private Service Connect interfaces. Reserved addresses persist when
producers delete or replace a VM or interface, keeping the IP address available
for reuse.

---
## 2026-11-09

### Feature

**General Availability**: You can create an internal range with the
`INTERNAL_ADDRESS` purpose to allocate global internal IPv4 addresses for
[Private Service Connect endpoints that access global Google
APIs](https://docs.cloud.google.com/vpc/docs/about-accessing-google-apis-endpoints).

For more information, see [Internal ranges for Private Service Connect
endpoints](https://docs.cloud.google.com/vpc/docs/internal-ranges#reserve-for-endpoints).

---
## 2026-11-03

### Feature

**General Availability**: VPC Flow Logs supports logging for IPv6 encapsulation
flows. For more information, see
[IpConnection field format](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records#IpConnection).

---
## 2026-10-19

### Feature

**General Availability**: VPC Flow Logs adds the following metadata annotations
and packet drop reasons for Cloud NAT:

* Metadata annotations: `connection.nat_ip`, `connection.nat_port`, and
  `nat_gateway_details`
* Drop reasons: `NAT_ENDPOINT_INDEPENDENT_CONFLICT`, `NAT_OUT_OF_CONNECTIONS`,
  and `NAT_OUT_OF_PORTS`

For more information, see
[Record format](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records#record_format) and
[Packet drop reasons](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records#drop-reason).

---
## 2026-10-07

### Feature

**General Availability**: VPC Flow Logs supports
[TCP connection logging](https://docs.cloud.google.com/vpc/docs/flow-logs#connection-logging) for
VM instances and serverless endpoints. Connection logging captures
outbound TCP connection attempts and acknowledged inbound TCP connections.

You can enable this feature in a VPC Flow Logs configuration for a
[subnet](https://docs.cloud.google.com/vpc/docs/using-flow-logs#network-management)
(through the Network Management API), a
[VPC network](https://docs.cloud.google.com/vpc/docs/using-flow-logs#enable-network), or an
[organization](https://docs.cloud.google.com/vpc/docs/using-flow-logs#enable-organization).

### Feature

Service producers can let service consumers establish more connections to a
Private Service Connect endpoint or backend by
[configuring the target published service (service attachment) to use an additional NAT
IP address](https://docs.cloud.google.com/vpc/docs/manage-private-service-connect-services#update-nat-ips-per-endpoint).
For more information, see
[Maximum connections](https://docs.cloud.google.com/vpc/docs/about-vpc-hosted-services#max-connections).

---
## 2026-10-05

### Feature

**Preview**: External IPv6 addresses are now supported for
[Standard Tier](https://docs.cloud.google.com/network-tiers/docs/overview#standard_tier). For more
information,
see [IPv6 subnet ranges](https://docs.cloud.google.com/vpc/docs/subnets#ipv6-ranges).

---
## 2026-09-16

### Feature

**General Availability**: You can add Dynamic NICs to the same VPC network used
by other network interfaces of a Compute Engine instance. For more information,
see [Multiple network interfaces](https://docs.cloud.google.com/vpc/docs/multiple-interfaces-concepts#specifications).

### Feature

**General Availability**: VPC Flow Logs supports logging for
App Engine resources that are configured with
[Direct VPC egress](https://docs.cloud.google.com/appengine/docs/standard/vpc-direct-vpc).
For more information, see
[Serverless flows](https://docs.cloud.google.com/vpc/docs/about-traffic-flows#serverless-flows) and
[ServerlessDetails field format](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records#serverless-details).

### Feature

**General Availability**: VPC Flow Logs adds the following metadata annotations
for Private Service Connect:

* `src_psc_interface` and `dest_psc_interface`
* `psc.consumer_connection`
* `psc.psc_endpoint.name`
* `psc.psc_attachment.name`

For more information, see
[Record format](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records#record_format).

---
## 2026-09-10

### Feature

**Preview**: [Propagated connections](https://docs.cloud.google.com/vpc/docs/about-propagated-connections)
support Private Service Connect
[endpoints that access global Google APIs](https://docs.cloud.google.com/vpc/docs/about-accessing-google-apis-endpoints).
With propagated connections,
endpoints that access global Google APIs in one consumer VPC spoke can be
privately accessed by other consumer VPC spokes that are connected to the same
Network Connectivity Center hub.

---
## 2026-08-31

### Feature

**General Availability**: You can create Compute Engine instances that have
multiple virtual network interfaces (vNICs) in the same VPC network.
For more information, see
[Multiple network interfaces in the same VPC network](https://docs.cloud.google.com/vpc/docs/multiple-interfaces-concepts#same-vpc).

---
## 2026-08-27

### Feature

**General Availability**: VPC Flow Logs generates log records for dropped
traffic. For more information, see
[Records for dropped traffic](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records#packet-drops).

### Feature

**General Availability**: You can reserve static external IPv6 addresses from
bring your own IP addresses (BYOIP) sub-prefixes that are in
`EXTERNAL_IPV6_FORWARDING_RULE_CREATION` mode.

You can assign these addresses to forwarding rules for external passthrough
Network Load Balancers and external protocol forwarding. You can also promote
ephemeral IPv6 BYOIP addresses that are used by external forwarding rules
to reserved static IP addresses.

For more information, see
[Create external forwarding rules](https://docs.cloud.google.com/vpc/docs/create-ipv6-sub-prefixes#create-subprefix-use).

---
## 2026-08-19

### Feature

**General Availability**: You can use Private Service Connect
[endpoints](https://docs.cloud.google.com/vpc/docs/about-accessing-regional-google-apis-endpoints) and
[backends](https://docs.cloud.google.com/vpc/docs/private-service-connect-backends#multiregional-google-apis)
to access multi-regional service endpoints such as
`storage.us.rep.googleapis.com`.

---
## 2026-08-03

### Feature

**Preview**: You can create v2 IPv4 public advertised prefixes for
bring your own IP addresses (BYOIP) that use
[Standard Tier](https://docs.cloud.google.com/network-tiers/docs/overview#standard_tier) IP addresses.
For more information, see [Network Service Tiers](https://docs.cloud.google.com/vpc/docs/bring-your-own-ip#service-tiers).

---
## 2026-07-30

### Feature

**General Availability**: You can use the **Resolve subnet mask** setting on a
subnet to configure all attached Compute Engine instances with the same netmask
as the subnet (instead of `/32`). Configuring larger instance netmasks lets
compute instances discover the MAC addresses of other machines within the same
subnet and directly communicate with them by using destination MAC addresses.

For more information, see
[Compute instance netmasks](https://docs.cloud.google.com/vpc/docs/compute-instance-netmasks).

---
## 2026-07-21

### Feature

For Google Cloud resources that are registered as
[App Hub](https://docs.cloud.google.com/app-hub/docs/overview)
workloads or services, VPC Flow Logs records contain
application-specific labels. For more information, see
[App Hub labels](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records#app-hub).

---
## 2026-07-20

### Feature

**Preview**: You can reserve static external IPv6 addresses from
bring your own IP addresses (BYOIP) sub-prefixes that are in
`EXTERNAL_IPV6_FORWARDING_RULE_CREATION` mode.

You can assign these addresses to forwarding rules for external passthrough
Network Load Balancers and external protocol forwarding. You can also promote
ephemeral IPv6 BYOIP addresses that are used by external forwarding rules
to reserved static IP addresses.

For more information, see
[Create external forwarding rules](https://docs.cloud.google.com/vpc/docs/create-ipv6-sub-prefixes#create-subprefix-use).

---
## 2026-06-30

### Feature

**General Availability**: If a consumer VPC network uses an
[RDMA network profile for Falcon VPC networks](https://docs.cloud.google.com/vpc/docs/rdma-network-profiles#falcon-supported-features),
a single Compute Engine instance can connect to it by using multiple virtual
Private Service Connect interfaces.

For more information, see
[Create VMs with Private Service Connect interfaces](https://docs.cloud.google.com/vpc/docs/create-manage-private-service-connect-interfaces#create).

---
## 2026-06-24

### Feature

**General Availability**: You can cancel pending deletion requests for VPC
Network Peering connections that are in consensus mode.
For more information, see
[Cancel a deletion request](https://docs.cloud.google.com/vpc/docs/using-vpc-peering#cancel-delete).

---
## 2026-06-23

### Feature

**General Availability**: Service consumers can authorize Private Service
Connect interfaces to connect to network attachments by adding service class IDs
to a network attachment's accept list.

For more information, see [Authorization policies](https://docs.cloud.google.com/vpc/docs/about-network-attachments#connection-policies).

---
## 2026-06-22

### Feature

**Preview**: RoCE VPC networks for VM instances support assigning alias IP
ranges to `MRDMA` vNICs. For more information about these features, see the
following:

* [RDMA network profiles](https://docs.cloud.google.com/vpc/docs/rdma-network-profiles)
* [Alias IP ranges](https://docs.cloud.google.com/vpc/docs/alias-ip)

---
## 2026-06-01

### Feature

**General Availability**: [Composite Health for Private Service
Connect](https://docs.cloud.google.com/vpc/docs/about-composite-health), formerly known as Private Service
Connect health, lets service producers define health criteria for published
services, enabling automatic cross-region failover for consumers that access the
service by using Private Service Connect backends.

---
## 2026-05-19

### Feature

The [December 2023 release notes](https://docs.cloud.google.com/vpc/docs/release-notes#December_19_2023)
include a release note for the **General Availability** of
Organization Policy Service custom constraints that provide more granular
control over specific fields for some VPC resources.

This feature has been available in **General Availability** since December
19, 2023, but the release note was previously omitted.

For more information, see
[Manage VPC resources by using custom organization policies](https://docs.cloud.google.com/vpc/docs/custom-constraints).

### Feature

You can cancel pending deletion requests for VPC Network Peering connections
that are in consensus mode. This feature is available in **Preview**.
For more information, see
[Cancel a deletion request](https://docs.cloud.google.com/vpc/docs/using-vpc-peering#cancel-delete).

---
## 2026-05-06

### Feature

Organization Policy Service custom constraints are available in
**General Availability** for private services access connections. For more
information, see
[Restrict private connections with organization policies](https://docs.cloud.google.com/vpc/docs/private-services-access#org-policies).

---
## 2026-04-10

### Feature

Private Service Connect consumers can configure supported load
balancers or regional Cloud Service Mesh to access published services through
Private Service Connect endpoints. This feature is available in **Preview**.

For more information, see
[Published service backends](https://docs.cloud.google.com/vpc/docs/about-accessing-vpc-hosted-services-endpoints#published-service-backends).

---
## 2026-04-03

### Feature

[Hybrid Subnets](https://docs.cloud.google.com/vpc/docs/hybrid-subnets) is available in
**General Availability**. Hybrid subnet routing
lets a VPC network share a CIDR block with a connected on-premises network.
This configuration helps you migrate workloads to Google Cloud without needing
to change any IP addresses. During migration, workloads that have migrated
to your VPC network can communicate with those remaining in the on-premises
network by using internal IP addresses. After all workloads have migrated,
you can disable hybrid subnet routing to restore normal routing behavior.

For information about pricing for Hybrid Subnets, see
[Virtual Private Cloud pricing](https://docs.cloud.google.com/vpc/pricing?e=0#hybrid-subnets).

---
## 2026-03-30

### Feature

Service producers can
[accept or reject connections from individual Private Service Connect endpoints](https://docs.cloud.google.com/vpc/docs/about-controlling-access-published-services#accept-endpoint).
This feature is available in **General Availability**.

---
## 2026-03-18

### Feature

You can
[update a service attachment's target service without recreating the service attachment](https://docs.cloud.google.com/vpc/docs/manage-private-service-connect-services#change-service).
Consumer connections are preserved during the update, but traffic is briefly
disrupted. This feature is available in **General Availability**.

For more information, including a list of supported configurations, see
[Service mutability](https://docs.cloud.google.com/vpc/docs/about-vpc-hosted-services#service-mutability).

---
## 2026-02-26

### Feature

You can create Compute Engine instances that have multiple network interfaces
in the same VPC network. This feature is available in **Preview**. For more
information, see
[Multiple network interfaces in the same VPC network](https://docs.cloud.google.com/vpc/docs/multiple-interfaces-concepts#same-vpc).

---
## 2026-02-10

### Feature

You can use constraints in custom organization policies to provide more granular
and customizable control over specific fields for internal ranges. For more
information, see [Manage VPC resources by using custom organization
policies](https://docs.cloud.google.com/vpc/docs/custom-constraints).

---
## 2026-02-09

### Feature

You can bring your own IPv6 global unicast addresses (GUAs)
to assign to a
[subnet's internal IPv6 address range](https://docs.cloud.google.com/vpc/docs/create-ipv6-sub-prefixes).
Although GUAs are typically public addresses, in this configuration they are
used privately and function in the same way as Google Cloud-provisioned ULAs.

For more information, see [Bring your own IP addresses](https://docs.cloud.google.com/vpc/docs/bring-your-own-ip).

---
## 2026-02-04

### Feature

You can create individual static external IPv4 addresses from
bring your own IP addresses (BYOIP) prefixes. This feature is
available in **General Availability** and only applies to IPv4
regional v2 prefixes that are created after
December 13, 2025.

For more information, see [Enhanced IP address allocation](https://docs.cloud.google.com/vpc/docs/bring-your-own-ip#enhanced-allocation).

---
## 2026-01-20

### Feature

For auto mode VPC networks, added a new subnet `10.232.0.0/20` for the Bangkok
`asia-southeast3` region. For more information, see
[Global locations](https://cloud.google.com/about/locations)
and [Auto mode IP ranges](https://cloud.google.com/vpc/docs/subnets#ip-ranges).

---
## 2025-11-14

### Feature

Dynamic Private Service Connect interfaces are available in
**General Availability**. Private Service Connect interfaces let service
producers initiate connections to service consumers. You can update a VM
instance to add or remove dynamic Private Service Connect interfaces without needing to restart or recreate the instance.

For more information, see
[Private Service Connect interface types](https://docs.cloud.google.com/vpc/docs/about-private-service-connect-interfaces#types).

---
## 2025-11-10

### Feature

Service producers can
[accept or reject connections from individual Private Service Connect endpoints](https://docs.cloud.google.com/vpc/docs/about-controlling-access-published-services#accept-endpoint).
This feature is available in **Preview**.

---
## 2025-11-03

### Feature

VPC Network Peering supports peering connections in consensus mode. This feature
is available in **General Availability**. For more information, see
[Connection mode](https://docs.cloud.google.com/vpc/docs/about-peering-connections#connection-mode).

---
## 2025-10-30

### Feature

Dynamic Network Interfaces (NICs) are available in **General Availability**.

Dynamic NICs let you update an instance to add or remove network interfaces without having to restart or recreate the instance.

You can also use Dynamic NICs when you need more network interfaces. The maximum number of vNICs for most machine types in Google Cloud is 10; however, you can configure up to 16 total interfaces by using Dynamic NICs.

For more information, see the following:

* [Dynamic NICs](https://docs.cloud.google.com/vpc/docs/multiple-interfaces-concepts#dynamic-nics)
* [Create a VM instance with Dynamic NICs](https://docs.cloud.google.com/vpc/docs/create-use-multiple-interfaces)
* [Add Dynamic NICs to an existing instance](https://docs.cloud.google.com/vpc/docs/add-dynamic-nics)

---
## 2025-10-29

### Feature

You can specify a `/96` IPv6 address range when reserving static regional IPv6
addresses. For more information, see the following:

* [Reserve a static internal IP address](https://docs.cloud.google.com/vpc/docs/reserve-static-internal-ip-address)
* [Reserve a static external IP address](https://docs.cloud.google.com/vpc/docs/reserve-static-external-ip-address)

This feature is available in **General Availability**.

---
## 2025-10-24

### Feature

You can view IP address utilization when you
[list](https://cloud.google.com/vpc/docs/create-modify-vpc-networks#listing_existing_subnets)
or
[describe](https://cloud.google.com/vpc/docs/create-modify-vpc-networks#describing_an_existing_subnet)
subnets. IP address utilization displays the number of free
and allocated IP addresses in a subnet. This feature is available in
**General Availability**.

---
## 2025-10-20

### Feature

VPC Flow Logs supports logging for Cloud Run resources that are configured with
[Direct VPC egress](https://docs.cloud.google.com/run/docs/configuring/vpc-direct-vpc). This feature is
available in **General Availability**.

For more information, see
[Serverless flows](https://docs.cloud.google.com/vpc/docs/about-traffic-flows#serverless-flows) and
[ServerlessDetails field format](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records#serverless-details).

---
## 2025-10-15

### Feature

Private Service Connect health is available in **Preview**.

Private Service Connect health lets service producers define health states to support automatic cross-region failover for consumers that use Private Service Connect backends. For more information, see [About Private Service Connect health for automatic cross-region failover](https://docs.cloud.google.com/vpc/docs/about-private-service-connect-health).

---
## 2025-09-26

### Feature

The following features of VPC Flow Logs are available in **General Availability**:

* Logging for [RDMA over Falcon transport](https://docs.cloud.google.com/vpc/docs/rdma-network-profiles#overview)
* Enhanced round-trip time precision for TCP and Falcon traffic

For more information, see [About VPC Flow Logs records](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records#record_format).

---
## 2025-09-25

### Feature

The following features of VPC Flow Logs are available in **General Availability** through the Network Management API:

* [Enabling VPC Flow Logs for an organization](https://cloud.google.com/vpc/docs/using-flow-logs#enable-organization)
* [Enabling VPC Flow Logs for a VPC network](https://cloud.google.com/vpc/docs/using-flow-logs#enable-network)
* [Enabling VPC Flow Logs for a subnet](https://cloud.google.com/vpc/docs/using-flow-logs#network-management)

For more information, see [Supported configurations](https://cloud.google.com/vpc/docs/flow-logs#configurations).

---
## 2025-09-23

### Feature

Service producers can publish services that are hosted on [cross-region internal Application Load Balancers](https://cloud.google.com/load-balancing/docs/l7-internal). This feature is available in **General Availability**. For more information, see [Publish services by using Private Service Connect](https://cloud.google.com/vpc/docs/configure-private-service-connect-producer).

---
## 2025-09-12

### Feature

You can create a VPC network that supports RDMA over [Falcon transport](https://cloud.google.com/blog/topics/systems/introducing-falcon-a-reliable-low-latency-hardware-transport), which lets you run AI and high performance computing (HPC) workloads on VM instances that have the `IRDMA` network interface type in Google Cloud, such as H4D instances. This feature is available in **Preview**. For more information, see [RDMA network profiles](https://cloud.google.com/vpc/docs/rdma-network-profiles).

---
## 2025-08-26

### Feature

IPv6-only subnets and instances are available in **General Availability**. For more information, see the following:

* [Add an IPv6-only subnet](https://cloud.google.com/vpc/docs/create-modify-vpc-networks#add-subnet-ipv6-only)
* [Create an IPv6-only instance](https://cloud.google.com/compute/docs/instances/create-ipv6-instance#create-vm-ipv6-only)
* [Configure IPv6-only subnets and instances with DNS64 and NAT64](https://cloud.google.com/vpc/docs/connect-ipv6-to-ipv4)

You can also use an IPv6-only NAT subnet to [publish a service with Private Service Connect](https://cloud.google.com/vpc/docs/configure-private-service-connect-producer#publish-service).

For information about which services support IPv6-only configurations, see [IPv6 support in Google Cloud](https://cloud.google.com/vpc/docs/ipv6-support).

### Feature

VPC Flow Logs supports logging for [RDMA flows over Converged Ethernet](https://cloud.google.com/vpc/docs/rdma-network-profiles#overview), such as GPU-to-GPU flows from A3 Ultra, A4, and A4X VMs. This feature is available in **General Availability**. For more information, see [About VPC Flow Logs records](https://cloud.google.com/vpc/docs/about-flow-logs-records).

---
## 2025-08-08

### Feature

VPC Flow Logs includes metadata annotations for Google services such as Google APIs and VPC-hosted services. The following annotations are available in **General Availability**:

* `service_name`
* `connectivity`
* `private_domain`

These annotations are supported for flows between VMs in VPC networks and Google services and for flows between on-premises endpoints and Google services (through Cloud Interconnect and Cloud VPN). For more information, see [GoogleServiceDetails field format](https://cloud.google.com/vpc/docs/about-flow-logs-records#google-service-details).

---
## 2025-08-04

### Feature

When you reserve an internal range with an automatically allocated IPv4 CIDR block, you can specify the [allocation strategy](https://cloud.google.com/vpc/docs/internal-ranges#allocation-strategies) that is used to select a free block. This feature is available in **General Availability**.

---
## 2025-07-09

### Feature

Dynamic Private Service Connect interfaces are available in **Preview**. You can update VM instances to add or remove dynamic Private Service Connect interfaces without restarting or recreating the instance.

For more information, see [Private Service Connect interface types](https://cloud.google.com/vpc/docs/about-private-service-connect-interfaces#types).

### Feature

VPC Network Peering supports peering connections in consensus mode. This feature is available in **Preview**. For more information, see [Update strategy](https://cloud.google.com/vpc/docs/using-vpc-peering#update-strategy).

---
## 2025-07-08

### Feature

The following features of policy-based routes are available in **General Availability**:

* Applying policy-based routes to IPv6 traffic
* Using a next hop that is in a peered VPC network

For more information, see [Create policy-based routes](https://cloud.google.com/vpc/docs/use-policy-based-routes#create).

---
## 2025-06-27

### Feature

Private Service Connect service connectivity automation periodically retries endpoint create or delete operations that fail due to errors. This feature is available in **General Availability**. For more information, see [Automatic retries for endpoint failures](https://cloud.google.com/vpc/docs/about-service-connectivity-automation#endpoint-automation).

---
## 2025-06-18

### Feature

The following features of VPC Flow Logs are available in **Preview** through the Network Management API:

* [Enabling VPC Flow Logs for an organization](https://cloud.google.com/vpc/docs/using-flow-logs#enable-organization)
* [Enabling VPC Flow Logs for a VPC network](https://cloud.google.com/vpc/docs/using-flow-logs#enable-network)
* [Enabling VPC Flow Logs for a subnet](https://cloud.google.com/vpc/docs/using-flow-logs#network-management)

For more information, see [Supported configurations](https://cloud.google.com/vpc/docs/flow-logs#configurations).

---
## 2025-06-16

### Feature

VPC Flow Logs annotates RDMA traffic that is reported from A3 Mega VMs. This feature is available in **General Availability**. For more information, see [About VPC Flow Logs records](https://cloud.google.com/vpc/docs/about-flow-logs-records).

---
## 2025-06-13

### Feature

Dynamic Network Interfaces (NICs) are available in **Preview**.

Dynamic NICs let you update an instance to add or remove network interfaces without having to restart or recreate the instance.

You can also use Dynamic NICs when you need more network interfaces. The maximum number of vNICs for most machine types in Google Cloud is 10; however, you can configure up to 16 total interfaces by using Dynamic NICs.

For more information, see the following:

* [Dynamic NICs](https://cloud.google.com/vpc/docs/multiple-interfaces-concepts#dynamic-nics)
* [Create a VM instance with Dynamic NICs](https://cloud.google.com/vpc/docs/create-use-multiple-interfaces)
* [Add Dynamic NICs to an existing instance](https://cloud.google.com/vpc/docs/add-dynamic-nics)

---
## 2025-06-05

### Feature

You can [publish a Secure Web Proxy instance](https://cloud.google.com/secure-web-proxy/docs/deploy-service-attachment) as a Private Service Connect service. Making Secure Web Proxy available as a published service lets you centralize egress traffic management across multiple VPC networks. This feature is available in **General Availability**.

---
## 2025-05-28

### Feature

You can assign IPv6 bring your own IP (BYOIP) addresses to a subnet's external address range. These subnet ranges can only be used by VM instances, either as ephemeral or reserved addresses. To reserve addresses from these ranges, create a static regional external IPv6 address with the VM endpoint type. This feature is available in **General Availability**.

For more information, see [Create and use IPv6 sub-prefixes](https://cloud.google.com/vpc/docs/create-ipv6-sub-prefixes).

---
