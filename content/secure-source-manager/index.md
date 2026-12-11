# Secure Source Manager

## 2026-12-04

### Feature

Secure Source Manager is available in the `us-west2` (Los Angeles, California) [region](https://docs.cloud.google.com/secure-source-manager/docs/locations#regions).

---
## 2026-11-20

### Announcement

Starting the week of November 30, 2026, as part of internal infrastructure
improvements, the IP addresses behind some public Secure Source Manager
hostnames (`*.sourcemanager.dev` for the web UI, Git over HTTPS, and the API)
will change. SSH endpoints (`*-ssh.*.sourcemanager.dev`) and Private Service
Connect instances aren't affected.

If you have firewall rules or allowlists pinned to an instance's IP address,
update them to allow the instance's hostname (`*.sourcemanager.dev`) instead.
For more information, see
[Public endpoint IP addresses](https://docs.cloud.google.com/secure-source-manager/docs/public-network-integrations#public-endpoint-ip-addresses).

---
## 2026-10-30

### Feature

You can now enable [vulnerability scanning](https://docs.cloud.google.com/secure-source-manager/docs/enable-vulnerability-scanning) to detect known vulnerabilities in your dependencies.

---
## 2026-09-29

### Feature

Secure Source Manager webhooks now support service account authorization. For
more information, see
[Webhooks overview](https://docs.cloud.google.com/secure-source-manager/docs/webhooks-overview)
and [Set up webhooks](https://docs.cloud.google.com/secure-source-manager/docs/set-up-webhooks).

---
## 2026-09-21

### Feature

Secure Source Manager now supports rendering Mermaid diagrams in Markdown files,
pull requests, issues, and comments. You can use standard `mermaid` fenced
code blocks to create flowcharts, sequence diagrams, class diagrams,
entity-relationship diagrams, state diagrams, and XY charts.

For more information, see
[Add diagrams with Mermaid](https://docs.cloud.google.com/secure-source-manager/docs/work-with-issues-pull-requests#add-diagrams-with-mermaid).

---
## 2026-09-16

### Feature

Secure Source Manager webhooks now support **Pull request comment** trigger events.
You can configure webhooks to trigger notifications whenever a comment is
added, edited, or deleted on a pull request.

For more information, see the
[Pull request comment event payload](https://docs.cloud.google.com/secure-source-manager/docs/webhooks-overview#pull-request-comment-event-payload) in the
[Webhooks overview](https://docs.cloud.google.com/secure-source-manager/docs/webhooks-overview).

---
## 2026-08-15

### Feature

The Secure Source Manager Model Context Protocol (MCP) server is available in
[Preview](https://docs.cloud.google.com/products#product-launch-stages). You can use the
Secure Source Manager MCP server to connect AI tools and coding assistants directly
to your repositories, branch rules, pull requests, and issues.

For more information, see the
[Secure Source Manager MCP reference](https://docs.cloud.google.com/secure-source-manager/docs/reference/mcp).

---
## 2026-07-02

### Feature

Secure Source Manager is now compliant with EU VPAT / WCAG 2.2.

---
## 2026-05-28

### Breaking

To enhance security and address potential vulnerabilities (such as GHSA-3m6q-h5gj-7mrw), the Secure Source Manager Git-over-SSH server configuration has removed support for several legacy and insecure SSH algorithms.

SSH clients must support one or more of the following modern algorithms to connect:

* **Key Exchange Algorithms:** `curve25519-sha256`, `diffie-hellman-group14-sha256`
* **Ciphers:** `chacha20-poly1305@openssh.com`, `aes128-ctr`, `aes192-ctr,aes256-ctr`, `aes128-gcm@openssh.com`, `aes256-gcm@openssh.com`
* **MACs:** `hmac-sha2-256-etm@openssh.com`, `hmac-sha2-256`

Users with old or non-standard SSH clients lacking support for these algorithms will be unable to connect using SSH for Git operations. Ensure your SSH client is up-to-date.

---
## 2026-05-27

### Feature

Secure Source Manager enforces a daily rate quota on the size of code
scanned for credentials per instance. The default quota limit is 1 GB per day
per instance. For more information, see [Quotas and
limits](https://docs.cloud.google.com/secure-source-manager/docs/quotas).

---
## 2026-05-06

### Feature

You can now use [CODEOWNERS files](https://docs.cloud.google.com/secure-source-manager/docs/codeowners) to define required reviewers for pull requests.

---
## 2026-02-06

### Feature

You can now [connect to Secure Source Manager](https://docs.cloud.google.com/developer-connect/docs/connect-secure-source-manager) using Developer Connect.

---
## 2026-02-03

### Feature

You can now assign custom domains for your private Secure Source Manager
instance's HTML, API, Git HTTP, and Git SSH endpoints. To use custom domains, you
must provide your own Certificate Authority (CA) certificate and CA pool during
instance creation. You can only create custom domains using the API when you
first create an instance. For more information, see [Create a Private Service
Connect Secure Source Manager
instance](https://docs.cloud.google.com/secure-source-manager/docs/create-private-service-connect-instance).

---
## 2026-02-02

### Feature

Secure Source Manager is now available in the following [regions](https://docs.cloud.google.com/secure-source-manager/docs/locations#regions):

* us-east1 (South Carolina)

---
## 2025-09-10

### Announcement

Secure Source Manager is [compliant with the Health Insurance Portability and Accountability Act](https://cloud.google.com/security/compliance/hipaa) (HIPAA), and is also [FedRAMP High compliant](https://cloud.google.com/security/compliance/fedramp).

---
## 2025-08-21

### Feature

You can now use a Google-managed certificate when you create a [create a Private Service Connect Secure Source Manager instance](https://cloud.google.com/secure-source-manager/docs/create-private-service-connect-instance#create-private-service-connect-instance).

---
## 2025-08-14

### Changed

Integrated data loss prevention (DLP) is now [generally available](https://cloud.google.com/products#product-launch-stages)

---
## 2025-08-04

### Announcement

Secure Source Manager is now [generally available](https://cloud.google.com/products#product-launch-stages) for all customers.

---
## 2025-07-08

### Changed

Secure Source Manager is now available in the following [regions](https://cloud.google.com/secure-source-manager/docs/locations#regions):

* australia-southeast1 (Sydney)
* asia-northeast1 (Tokyo)

---
