# App Engine standard environment PHP

## 2026-11-21

### Security

The following runtime language contains important security updates:

* [PHP 8.2 and later](https://docs.cloud.google.com/appengine/docs/standard/lifecycle/support-schedule#php): `8.2.36`, `8.3.37`, `8.4.28`, `8.5.13`

Applications receive the patched runtime automatically with no action required.

To refresh warm instances immediately, redeploy your application.

If you added a temporary `session.upload_progress.enabled = 0` mitigation
setting in the `php.ini` file, remove it and redeploy.

For more information, see security bulletin
[GCP-2026-090](https://docs.cloud.google.com/support/bulletins#gcp-2026-090).

---
## 2026-11-17

### Feature

Support for migrating your App Engine push queues to Cloud Tasks by updating the
bundled services SDK is in
[General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).
This method lets you upgrade your app without needing to modify your application
code. For more information on how to migrate, see the
[push queues migration guide](https://docs.cloud.google.com/appengine/migration-center/standard/php/migrating-push-queues-upgrade-sdk).

---
## 2026-11-12

### Feature

Support for Direct VPC egress in the App Engine standard environment is in [General Availability (GA)](https://cloud.google.com/products/#product-launch-stages). For more information, see [Configure Direct VPC egress](https://docs.cloud.google.com/appengine/docs/standard/vpc-direct-vpc) and [Best practices for App Engine networking](https://docs.cloud.google.com/appengine/docs/standard/networking-best-practices).

### Feature

You can deploy an active version in the App Engine standard environment to Cloud Run directly from the Migration hub in the Google Cloud console. You don't need access to your source code, and you don't need to rebuild your app. The deployment doesn't affect your live App Engine traffic. For more information, see [Use a previously built image](https://docs.cloud.google.com/appengine/migration-center/run/migrate-app-engine-standard-to-run#existing-app-deploys) ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-10-24

### Security

The following runtime language contains important security updates:

* [PHP 8.2 and later](https://docs.cloud.google.com/appengine/docs/standard/lifecycle/support-schedule#php): `8.2.35`, `8.3.36`, `8.4.27`, `8.5.12`

The following stacks and their underlying operating system packages have also been updated:

* `google-22`, `google-22-full`
* `google-24`, `google-24-full`

Take immediate protective action by rebuilding and redeploying your resources with updated dependencies.

See [Security bulletins for Google Cloud](https://docs.cloud.google.com/support/bulletins) for more information.

---
## 2026-10-22

### Security

All supported versions of [PHP 8.2](https://docs.cloud.google.com/appengine/docs/standard/lifecycle/support-schedule#php) and later are patched. Take immediate protective action by redeploying your resources with updated dependencies.

See [Responding to core PHP vulnerabilities](https://cloud.google.com/blog/products/identity-security/responding-to-core-php-vulnerabilities-cve-2026-109618-cve-2026-109619) for more information.

---
## 2026-10-21

### Security

This note is incorrect; follow guidance in the entry for [October 22, 2026](#October_22_2026).

Patch updates to [supported PHP runtimes](https://docs.cloud.google.com/appengine/docs/standard/lifecycle/support-schedule#php) are available with deployments from source: `8.5.12`, `8.4.27`, `8.3.36`, and `8.2.35`. PHP workloads have automatically been patched. See [Responding to core PHP vulnerabilities](https://cloud.google.com/blog/products/identity-security/responding-to-core-php-vulnerabilities-cve-2026-109618-cve-2026-109619) for more information.

---
## 2026-09-29

### Feature

App Engine permanently blocks insecure traffic with TLS version 1.1 and earlier.
For `appspot.com` domains, this block occurs at the connection level. For custom
domains, the connection might succeed, but the requests are blocked. For more
information, see
[Secure minimum TLS](https://docs.cloud.google.com/appengine/docs/standard/secure-minimum-tls).

---
## 2026-08-14

### Feature

To improve security, starting in August 2026, App Engine opts your application into TLS version 1.2 and later. You can opt out until the end of August 2026. Starting in September 2026, App Engine might permanently block insecure traffic with TLS version 1.1 and earlier. For more information, see [Secure minimum TLS](https://docs.cloud.google.com/appengine/docs/standard/secure-minimum-tls).

---
## 2026-07-29

### Feature

Support for enabling only needed legacy bundled services using the
[`app_engine_bundled_services`](https://docs.cloud.google.com/appengine/docs/standard/reference/app-yaml?tab=php#app_engine_bundled_services)
field is in [General Availability](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-06-03

### Feature

App Engine supports [Direct VPC egress](https://docs.cloud.google.com/appengine/docs/standard/vpc-direct-vpc) in [Preview](https://cloud.google.com/products#product-launch-stages). Direct VPC egress lets your workloads access VPC network resources as a simpler, more cost-effective [alternative to Serverless VPC Access connectors](https://docs.cloud.google.com/appengine/docs/standard/compare-direct-vpc-egress-connectors).

---
## 2026-05-27

### Feature

Enable only needed legacy bundled services using the [`app_engine_bundled_services`](https://docs.cloud.google.com/appengine/docs/standard/reference/app-yaml?tab=php#app_engine_bundled_services) field for improved security and maintainability of your applications ([Preview](https://cloud.google.com/products/#product-launch-stages)).

---
## 2026-05-21

### Feature

The App Engine Migration hub lets you migrate services in the App Engine standard environment to Cloud Run, and also provides cost-saving recommendations. For more information, see [Deploy an App Engine app in the standard environment to Cloud Run](https://docs.cloud.google.com/appengine/migration-center/run/migrate-app-engine-standard-to-run) ([Preview](https://cloud.google.com/products?e=48754805#product-launch-stages)).

---
## 2026-02-27

### Feature

Support for the [PHP 8.5 runtime](https://docs.cloud.google.com/appengine/docs/standard/php-gen2/runtime) is
in [General Availability](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-02-12

### Feature

Support for deploying your existing apps in the standard environment to Cloud Run using
the `gcloud beta app migrate-to-run` command is in [Preview](https://cloud.google.com/products/#product-launch-stages). For more information, see [Deploy an App Engine app in the standard environment to Cloud Run](https://docs.cloud.google.com/appengine/migration-center/run/migrate-app-engine-standard-to-run).

---
## 2026-02-02

### Feature

Support for the [PHP 8.5 runtime](https://docs.cloud.google.com/appengine/docs/standard/php-gen2/runtime) is
in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-01-31

### Deprecated

PHP 5 is [deprecated](https://docs.cloud.google.com/appengine/docs/standard/lifecycle/runtime-lifecycle#deprecated).
You won't be able to deploy PHP 5 applications, even if your
organization previously used an organization policy to re-enable
deployments of legacy runtimes. Your existing PHP 5 applications
will continue to run and receive traffic. We recommend that you
[migrate to the latest supported version of PHP](https://docs.cloud.google.com/appengine/migration-center/standard/migrate-to-second-gen/php-differences).

---
## 2025-08-07

### Feature

To increase security, starting in March 2025, support for Transport Layer Security (TLS) version 1.1 and earlier is deprecated. [Update your application settings](https://cloud.google.com/appengine/docs/standard/secure-minimum-tls) in the App Engine standard environment to use TLS version 1.2 and later, along with a corresponding secure set of cipher suites (Preview).

---
## 2025-06-17

### Feature

Support for the [PHP 8.4 runtime](https://cloud.google.com/appengine/docs/standard/php-gen2/runtime) is in [General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).

---
