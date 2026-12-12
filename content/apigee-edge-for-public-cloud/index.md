# Apigee Edge for Public Cloud

## 2026-12-11

### Announcement

**Emergency maintenance of Management/Control Plane for Apigee Edge for Public
Cloud on December 11, 2026.**

Emergency maintenance of Management/Control Plane for Apigee Edge for Public
Cloud will take place on Friday, December 11, 2026, from 9:00 PM PT to 10:00 PM
PT (Saturday, December 12, 2026, from 5:00 AM UTC to 6:00 AM UTC).

During the maintenance window, the following services will be temporarily
unavailable, and attempts to access them will return a `4xx` status code:

* Management Services UI
* Management Services APIs
* Monetization Management APIs
* New proxy deployments
* DevPortal Service
* Microgateway Services
* Edge Query (Analytics Stats APIs)

Runtime API calls to deployed API proxies are unaffected. Although access to
analytics queries might be temporarily unavailable during the maintenance
window, all analytics and metrics data from this period will be available after
maintenance ends.

---
## 2026-12-10

### Announcement

On December 10, 2026, Apigee began releasing Edge UI updates for Apigee Edge for
Public Cloud.

### Fixed

| Bug ID | Component | Description |
| --- | --- | --- |
| **514281276** | Edge UI | Fixed an issue in Analytics Custom Reports where pagination controls remained pinned while scrolling and overlapped the toolbar in **Table** view. Pagination controls scroll with page content in **Chart**, **Table**, and **Analyze** views. |
| **514281639** | Edge UI | Fixed an issue in Analytics Custom Reports where clicking the delete icon removed a report immediately without prompting. Deleting a custom report displays a **Delete Report** confirmation dialog with **Cancel** and **Delete** buttons. |
| **534657840** | Edge UI | Fixed an issue on the Apps page where the **+ App** button remained disabled with an incorrect permissions tooltip when an organization had no developers or companies. When you have permission to create apps, the **+ App** button remains enabled even if no developers or companies exist. |
| **591841522** | Edge UI | Fixed an issue on the API product details page where API products linked to more than 100 developer apps displayed incomplete results when developer lookups exceeded the 100-ID system limit. The Edge UI deduplicates and batches developer lookups and retries failed batches when you revisit the page. |

### Announcement

Released the Edge Microgateway 3.3.13-sec.1 Docker container image update.

This update rebuilds only the Docker image
(`gcr.io/apigee-microgateway/edgemicro:3.3.13-sec.1` and `latest`) using the
unchanged `edgemicro@3.3.13` npm package. Standalone npm installations on
`edgemicro@3.3.13` don't need to upgrade. For container upgrade instructions,
see [Using Docker for Edge Microgateway](https://docs.apigee.com/api-platform/microgateway/3.3.x/docker).

### Security

Fixed security vulnerabilities in the Edge Microgateway 3.3.13-sec.1 Docker
image by updating the base image to `node:24.24.0-trixie-slim` and patching
Debian OS packages
([CVE-2026-84243](https://nvd.nist.gov/vuln/detail/CVE-2026-84243),
[CVE-2026-84786](https://nvd.nist.gov/vuln/detail/CVE-2026-84786),
[CVE-2026-100290](https://nvd.nist.gov/vuln/detail/CVE-2026-100290),
[CVE-2026-107493](https://nvd.nist.gov/vuln/detail/CVE-2026-107493),
[CVE-2026-107496](https://nvd.nist.gov/vuln/detail/CVE-2026-107496),
[CVE-2026-115819](https://nvd.nist.gov/vuln/detail/CVE-2026-115819),
[CVE-2026-120666](https://nvd.nist.gov/vuln/detail/CVE-2026-120666),
[CVE-2026-121757](https://nvd.nist.gov/vuln/detail/CVE-2026-121757),
[CVE-2026-121758](https://nvd.nist.gov/vuln/detail/CVE-2026-121758),
[CVE-2026-124024](https://nvd.nist.gov/vuln/detail/CVE-2026-124024),
[CVE-2026-124851](https://nvd.nist.gov/vuln/detail/CVE-2026-124851),
[CVE-2026-126765](https://nvd.nist.gov/vuln/detail/CVE-2026-126765),
[CVE-2026-136270](https://nvd.nist.gov/vuln/detail/CVE-2026-136270)).

---
## 2026-11-23

### Announcement

Released Edge Microgateway 3.3.13.

| Component | Version |
| --- | --- |
| [microgateway](https://github.com/apigee-internal/microgateway/releases) | 3.3.13 |
| [plugins](https://github.com/apigee/microgateway-plugins/releases) | 3.3.9 |
| [edgeauth](https://github.com/apigee/microgateway-edgeauth/releases) | 3.2.2 |

To upgrade, install `edgemicro@3.3.13` from npm or pull
`gcr.io/apigee-microgateway/edgemicro:3.3.13`. For upgrade instructions, see
[Upgrading Edge Microgateway](https://docs.apigee.com/api-platform/microgateway/3.3.x/operation-and-configuration-reference-edge-microgateway#upgradingedgemicrogateway)
and
[Using Docker with Edge Microgateway](https://docs.apigee.com/api-platform/microgateway/3.3.x/docker).

### Breaking

Changed the default bind address of the Edge Microgateway admin `/stats`
endpoint from all network interfaces (`0.0.0.0`) to loopback (`127.0.0.1`) to
prevent unauthenticated remote access.

### Security

Fixed security vulnerabilities in Edge Microgateway 3.3.13:

* **`edgemicro` package:** Hardened configuration TLS option handling, local
  proxy serialization, and environment-tag escaping (**570053366**); hardened
  core request path canonicalization, hop-by-hop header filtering, bounded
  request-pattern caching, and metrics header handling (**587833624**); and
  updated npm dependencies
  ([CVE-2026-118764](https://nvd.nist.gov/vuln/detail/CVE-2026-118764),
  [CVE-2026-118773](https://nvd.nist.gov/vuln/detail/CVE-2026-118773)).
* **Docker image:** Updated base image to `node:24.22.3-trixie-slim` and
  patched Debian OS packages
  ([CVE-2026-27171](https://nvd.nist.gov/vuln/detail/CVE-2026-27171),
  [CVE-2026-85091](https://nvd.nist.gov/vuln/detail/CVE-2026-85091)).

### Fixed

| Bug ID | Description |
| --- | --- |
| **587349448** | Fixed an issue where first-time `edgemicro configure` and `edgemicro private configure` runs failed while deploying `edgemicro-auth` due to updated `tmp` and `rimraf` package APIs. |

---
## 2026-11-11

### Announcement

On November 11, 2026, we began releasing Edge UI updates for Apigee Edge for
Public Cloud.

### Fixed

| Bug ID | Component | Description |
| --- | --- | --- |
| **392653797, 399185014** | Edge UI | Fixed an issue where navigating to the App Details or New App pages in organizations with a large number of API products experienced slowness or UI freezing during the initial page load. The Edge UI now fetches API products on demand when you open the **Add Product** dialog, improving initial page load performance. |
| **576859695** | Edge UI | Fixed an issue in the Analytics Error Code Analysis dashboard where `504 Gateway Timeout` responses caused by target timeouts were excluded from the **Proxy errors** charts. Target timeout `504` responses are now counted under **Proxy errors**. |
| **188163219** | Edge UI | Fixed a UI formatting issue in the Analytics Custom Reports list view so that dimensions display without overlapping. |

---
## 2026-11-05

### Announcement

**Scheduled maintenance of Management/Control Plane for the Apigee Edge for Public Cloud on November 6, 2026.**

Scheduled maintenance of Management/Control Plane for the Apigee Edge for Public Cloud production will take place on Friday, November 6, 2026, from 9:00 PM PT to
10:00 PM PT (Saturday, November 7, 2026, from 5:00 AM UTC to 6:00 AM UTC). This
maintenance follows the monthly maintenance window schedule documented in the
[Apigee Edge release notes archive](https://docs.apigee.com/release/notes/apigee-release-notes).

During the scheduled maintenance window, the following services will be
temporarily unavailable, and attempts to access them will return a `4xx` status
code:

* Management Services UI
* Management Services APIs
* Monetization Management APIs
* New proxy deployments
* DevPortal Service
* Microgateway Services
* Edge Query (Analytics Stats APIs)

Runtime API calls to deployed API proxies are unaffected. While access to
analytics queries may be temporarily unavailable during the maintenance window, all
analytics and metrics data from this period will be available once maintenance
ends.

---
## 2026-10-15

### Announcement

On October 15, 2026, we began releasing Single Sign-On (SSO) updates for Apigee
Edge for Public Cloud.

### Fixed

| Bug ID | Component | Description |
| --- | --- | --- |
| **560310696** | SSO | Fixed an issue where the Portal SSO endpoint inadvertently accepted deprecated TLS 1.1 connections. The endpoint now strictly enforces TLS 1.2+. |

---
## 2026-10-05

### Security

**Security fixes for the integrated portal and API specs in the Apigee Edge
management UIs.**

The Apigee Edge UIs for managing integrated portals and API specs were updated
to patch vulnerabilities in underlying libraries and serving components.
Functionality is unchanged, but some pages might show minor styling differences.

---
## 2026-09-02

### Announcement

Apigee Edge for Public Cloud release notes are now published on Google Cloud
documentation.

Release notes for Apigee Edge for Public Cloud, including its Edge UI, SSO,
Message Processor, and integrated portal components, are published on the
[Apigee Edge for Public Cloud release notes](https://docs.cloud.google.com/apigee/docs/edge-public-cloud/release-notes)
page from September 2026 onward. You can
[subscribe](https://docs.cloud.google.com/apigee/docs/edge-public-cloud/release-notes#sub) to that page with
a feed reader to be notified when a new release is published.

Release notes published before September 2026 remain available in the
[Apigee Edge release notes archive](https://docs.apigee.com/release/notes/apigee-release-notes).

---
