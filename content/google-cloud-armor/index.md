# Google Cloud Armor

## 2026-11-16

### Feature

Cloud Armor supports Autonomous System Numbers (ASNs), Network Threat
Intelligence (NTI), and HTTP filtering in [globally scoped edge security
policies](https://docs.cloud.google.com/armor/docs/security-policy-overview#expandable-1) for Cloud CDN edge
cache services in Preview.

---
## 2026-10-27

### Feature

Cloud Armor supports advanced match conditions to include attributes for
inspecting request body content and parameters. This lets you write
custom CEL rules to filter traffic based on raw body content, structured data
(JSON, Form Data, GraphQL), and query parameters. For more information, see
[Attributes](https://docs.cloud.google.com/armor/docs/create-security-policy-rules#attributes) in "Create and view Cloud Armor security policy
rules." This feature is
[generally available (GA)](https://cloud.google.com/products#product-launch-stages).

---
## 2026-10-19

### Security

Security fixes and enhancements to Cloud Armor preconfigured WAF `v33-stable`
rulesets. For more information, see [Tuning Google Cloud Armor WAF
rules](https://docs.cloud.google.com/armor/docs/rule-tuning).

The following rulesets have been updated:

* `sqli-v33-stable`
* `xss-v33-stable`
* `lfi-v33-stable`
* `rfi-v33-stable`
* `rce-v33-stable`
* `methodenforcement-v33-stable`
* `scannerdetection-v33-stable`
* `protocolattack-v33-stable`
* `php-v33-stable`
* `sessionfixation-v33-stable`
* `java-v33-stable`
* `nodejs-v33-stable`

### Security

Security fixes and enhancements to Cloud Armor preconfigured WAF `stable`
rulesets for v3.0. For more information, see [Tuning Google Cloud Armor WAF
rules](https://docs.cloud.google.com/armor/docs/rule-tuning).

The following rulesets have been updated:

* `sqli-stable`
* `xss-stable`
* `lfi-stable`
* `rfi-stable`
* `rce-stable`
* `methodenforcement-stable`
* `scannerdetection-stable`
* `protocolattack-stable`
* `php-stable`
* `sessionfixation-stable`

---
## 2026-10-14

### Feature

Cloud Armor supports service rate limiting. For more information, see [Cloud
Armor and service rate
limiting](https://docs.cloud.google.com/armor/docs/integrating-cloud-armor#service-rate-limiting). This
feature is available in Preview.

---
## 2026-09-17

### Feature

Cloud Armor managed rulesets protect your backend services and APIs from a wide
range of web application threats using threat signatures which are automatically
kept up-to-date. For more information, see [Managed rules
overview](https://docs.cloud.google.com/armor/docs/managed-rules-overview). This feature is available in
Preview.

---
## 2026-09-02

### Feature

Cloud Armor managed rulesets protect your backend services and APIs from a wide
range of web application threats using threat signatures which are automatically
kept up-to-date. For more information, see [Managed rules
overview](https://docs.cloud.google.com/armor/docs/managed-rules-overview). This feature is available in
Preview.

---
## 2026-08-27

### Security

Cloud Armor supports advanced match conditions to include attributes for
inspecting request body content and parameters in Preview. This lets you write
custom CEL rules to filter traffic based on raw body content, structured data
(JSON, Form Data, GraphQL), and query parameters. For more information, see
[Configure custom rules language
attributes](https://docs.cloud.google.com/armor/docs/rules-language-reference).

---
## 2026-08-19

### Feature

[Global Front
End](https://docs.cloud.google.com/docs/networking/cross-cloud-network/global-front-end/gfee-overview) is a
unified offering that simplifies billing by consolidating pricing across
networking products. Cloud Armor is included in the Global Front End Enterprise
billing tier. Enabling Global Front End Enterprise in a project enables specific
Cloud Armor Enterprise features for your global external Application Load
Balancers. For more information, see [Global Front
End](https://docs.cloud.google.com/armor/docs/armor-enterprise-overview#global-front-end).This feature is
available in Preview.

---
## 2026-07-08

### Feature

Cloud Armor preconfigured rules support [ModSecurity Core Rule Set (CRS)
4.22](https://github.com/coreruleset/coreruleset/releases/tag/v4.22.0)
as a rule source. For more information, see [Tuning Google Cloud Armor WAF
rules](https://docs.cloud.google.com/armor/docs/rule-tuning). This feature is Generally Available.

---
## 2026-04-06

### Feature

Cloud Armor preconfigured rules support [ModSecurity Core Rule Set (CRS)
4.22](https://github.com/coreruleset/coreruleset/releases/tag/v4.22.0)
as a rule source. For more information, see [Tuning Google Cloud Armor WAF
rules](https://docs.cloud.google.com/armor/docs/rule-tuning). This feature is available in Preview.

---
## 2026-03-31

### Feature

Cloud Armor supports a visual **Match Condition Builder** that allows you to
create complex expressions in Common Expression Language (CEL) without writing raw
code. For more information, see [Use the Match Condition Builder](https://docs.cloud.google.com/armor/docs/configure-security-policies#mcb).

---
## 2026-03-06

### Security

Security fixes and enhancements to Cloud Armor preconfigured WAF `canary`
rulesets for v3.0. For more information, see [Tuning Google Cloud Armor WAF
rules](https://docs.cloud.google.com/armor/docs/rule-tuning).

The following rulesets have been updated:

* `sqli-canary`
* `xss-canary`
* `lfi-canary`
* `rfi-canary`
* `rce-canary`
* `methodenforcement-canary`
* `scannerdetection-canary`
* `protocolattack-canary`
* `php-canary`
* `sessionfixation-canary`

---
## 2026-02-18

### Change

Cloud Armor [preconfigured WAF rules](https://docs.cloud.google.com/armor/docs/waf-rules) support for inspection up to the first 64 kB (either 8 kB, 16 kB, 32 kB, 48 kB, or 64 kB) of the [request body content](https://docs.cloud.google.com/armor/docs/security-policy-overview#request-body) is Generally Available.

---
## 2025-12-06

### Security

The Cloud Armor `cve-canary` rules include the
[`google-mrs-v202512-id000002-rce`
signature](https://docs.cloud.google.com/armor/docs/waf-rules#cves_and_other_vulnerabilities) to help detect
and mitigate [CVE-2025-55182](https://nvd.nist.gov/vuln/detail/CVE-2025-55182).
For more information, see
[Cloud Armor preconfigured WAF rules overview](https://docs.cloud.google.com/armor/docs/waf-rules).

---
## 2025-12-03

### Security

The Cloud Armor `cve-canary` rules include the
[`google-mrs-v202512-id000001-rce`
signature](https://docs.cloud.google.com/armor/docs/waf-rules#cves_and_other_vulnerabilities) to help detect
and mitigate [CVE-2025-55182](https://nvd.nist.gov/vuln/detail/CVE-2025-55182).
For more information, see
[Cloud Armor preconfigured WAF rules overview](https://docs.cloud.google.com/armor/docs/waf-rules).

---
## 2025-10-15

### Feature

Cloud Armor's [Hierarchical security policies](https://docs.cloud.google.com/armor/docs/hierarchical-policies-overview) that facilitate centralized control, enhanced consistency, operational efficiency, and effective delegation of security policy management is Generally Available.

---
## 2025-09-24

### Feature

Cloud Armor's support for Network Threat Intelligence (NTI) in [globally scoped edge security policies](https://cloud.google.com/armor/docs/security-policy-overview#expandable-1) for Media CDN edge cache services is Generally Available.

### Feature

Cloud Armor's support for Autonomous System Numbers (ASNs) in [globally scoped edge security policies](https://cloud.google.com/armor/docs/security-policy-overview#expandable-1) for Media CDN edge cache services is Generally Available.

---
## 2025-09-16

### Feature

Cloud Armor support for [organization-scoped address groups](https://cloud.google.com/armor/docs/address-groups-overview#organization-scoped-address-group) for security policies is Generally Available.

---
## 2025-08-08

### Feature

Cloud Armor supports Autonomous System Numbers (ASNs) in [globally scoped edge security policies](https://cloud.google.com/armor/docs/security-policy-overview#expandable-1) for Media CDN edge cache services in Preview.

---
## 2025-07-23

### Feature

Cloud Armor supports internal service security policies for the [service mesh](https://cloud.google.com/armor/docs/integrating-cloud-armor#service-mesh) to enforce global server-side rate limiting per client in Preview.

---
## 2025-07-08

### Changed

Cloud Armor [preconfigured WAF rules](https://cloud.google.com/armor/docs/waf-rules) can now inspect up to the first 64kB (either 8kB, 16kB, 32kB, 48kB, or 64kB) of the POST or PATCH [request body content](https://cloud.google.com/armor/docs/security-policy-overview#post-body) in Preview.

---
## 2025-06-27

### Feature

Cloud Armor's [Hierarchical security policies](https://cloud.google.com/armor/docs/hierarchical-policies-overview) facilitate centralized control, enhanced consistency, operational efficiency, and effective delegation of security policy management in Preview.

---
## 2025-06-24

### Feature

Cloud Armor supports [organization-scoped address groups](https://cloud.google.com/armor/docs/address-groups-overview#organization-scoped-address-group) for security policies in Preview.

---
## 2025-06-18

### Feature

Cloud Armor supports Network Threat Intelligence (NTI) in [globally scoped edge security policies](https://cloud.google.com/armor/docs/security-policy-overview#expandable-1) for Media CDN edge cache services in Preview.

---
## 2025-06-09

### Changed

Cloud Armor support for JA4 rate limiting key is Generally Available. For more information, see [Configure rate limiting](https://cloud.google.com/armor/docs/configure-rate-limiting).

---
