# App Engine flexible environment PHP

## 2026-11-21

### Security

The following runtime language contains important security updates:

* [PHP 8.2 and later](https://docs.cloud.google.com/appengine/docs/flexible/lifecycle/support-schedule#php): `8.2.36`, `8.3.37`, `8.4.28`, `8.5.13`

Take immediate action by rebuilding and redeploying your applications to pick up
the patched PHP runtime, and then remove any temporary
`session.upload_progress.enabled = 0` mitigation settings from the `php.ini`
file.

For more information, see security bulletin
[GCP-2026-090](https://docs.cloud.google.com/support/bulletins#gcp-2026-090).

---
## 2026-11-11

### Feature

The App Engine Migration hub lets you check compatibility and migrate services in the App Engine flexible environment to Cloud Run. For more information, see [Deploy an App Engine app in the flexible environment to Cloud Run](https://docs.cloud.google.com/appengine/migration-center/run/migrate-app-engine-flexible-to-run) ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-10-24

### Security

The following runtime language contains important security updates:

* [PHP 8.2 and later](https://docs.cloud.google.com/appengine/docs/flexible/lifecycle/support-schedule#php): `8.2.35`, `8.3.36`, `8.4.27`, `8.5.12`

The following stacks and their underlying operating system packages have also been updated:

* `google-22`, `google-22-full`
* `google-24`, `google-24-full`

Take immediate protective action by rebuilding and redeploying your resources with updated dependencies.

See [Security bulletins for Google Cloud](https://docs.cloud.google.com/support/bulletins) for more information.

---
## 2026-10-22

### Security

All supported versions of [PHP 8.2](https://docs.cloud.google.com/appengine/docs/flexible/lifecycle/support-schedule#php) and later are patched. Take immediate protective action by redeploying your resources with updated dependencies.

See [Responding to core PHP vulnerabilities](https://cloud.google.com/blog/products/identity-security/responding-to-core-php-vulnerabilities-cve-2026-109618-cve-2026-109619) for more information.

---
## 2026-10-21

### Security

This note is incorrect; follow guidance in the entry for [October 22, 2026](#October_22_2026).

Patch updates to [supported PHP runtimes](https://docs.cloud.google.com/appengine/docs/flexible/lifecycle/support-schedule#php) are available with deployments from source: `8.5.12`, `8.4.27`, `8.3.36`, and `8.2.35`. Take immediate action to protect your PHP workloads by redeploying your workloads with updated dependencies. If you use [custom runtimes](https://docs.cloud.google.com/appengine/docs/flexible/custom-runtimes), update your dependencies and redeploy. See [Responding to core PHP vulnerabilities](https://cloud.google.com/blog/products/identity-security/responding-to-core-php-vulnerabilities-cve-2026-109618-cve-2026-109619) for more information.

---
## 2026-09-29

### Feature

App Engine permanently blocks insecure traffic with TLS version 1.1 and earlier.
For `appspot.com` domains, this block occurs at the connection level. For custom
domains, the connection might succeed, but the requests are blocked. For more
information, see
[Secure minimum TLS](https://docs.cloud.google.com/appengine/docs/flexible/secure-minimum-tls).

---
## 2026-08-20

### Feature

Starting from August 2026, to provide modern security patches and support for MySQL 8.4 and later, the App Engine flexible environment uses Cloud SQL Auth Proxy v2 as the built-in sidecar container for connections to Cloud SQL. To use the latest Cloud SQL Auth Proxy container immediately, restart your VMs or deploy a new version of your application.

---
## 2026-08-14

### Feature

To improve security, starting in August 2026, App Engine opts your application into TLS version 1.2 and later. You can opt out until the end of August 2026. Starting in September 2026, App Engine might permanently block insecure traffic with TLS version 1.1 and earlier. For more information, see [Secure minimum TLS](https://docs.cloud.google.com/appengine/docs/flexible/secure-minimum-tls).

---
## 2026-06-29

### Feature

Support for deploying your existing apps in the flexible environment to Cloud Run using
the `gcloud beta app migrate-to-run` command is in [Preview](https://cloud.google.com/products/#product-launch-stages). For more information, see [Deploy an App Engine app in the flexible environment to Cloud Run](https://docs.cloud.google.com/appengine/migration-center/run/migrate-app-engine-flexible-to-run).

---
## 2026-02-27

### Feature

Support for the [PHP 8.5 runtime](https://docs.cloud.google.com/appengine/docs/flexible/php/runtime) is in [General Availability](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-02-02

### Feature

Support for the [PHP 8.5 runtime](https://docs.cloud.google.com/appengine/docs/flexible/php/runtime) is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-10-20

### Feature

[Support for TLS version 1.2 and later](https://docs.cloud.google.com/appengine/docs/flexible/secure-minimum-tls),
along with a corresponding secure set of cipher suites, is in General Availability (GA).

---
## 2025-08-07

### Feature

To increase security, starting in March 2025, support for Transport Layer Security (TLS) version 1.1 and earlier is deprecated. [Update your application settings](https://cloud.google.com/appengine/docs/flexible/secure-minimum-tls) in the App Engine flexible environment to use TLS version 1.2 and later, along with a corresponding secure set of cipher suites (Preview).

---
## 2025-06-17

### Feature

Support for the [PHP 8.4 runtime](https://cloud.google.com/appengine/docs/flexible/php/runtime) is in [General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).

---
