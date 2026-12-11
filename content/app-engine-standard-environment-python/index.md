# App Engine standard environment Python

## 2026-11-23

### Feature

Support for the [Python 3.15 runtime](https://docs.cloud.google.com/appengine/docs/standard/python3/runtime) is in
[General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-11-17

### Feature

Support for migrating your App Engine push queues to Cloud Tasks by updating the
bundled services SDK is in
[General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).
This method lets you upgrade your app without needing to modify your application
code. For more information on how to migrate, see the
[push queues migration guide](https://docs.cloud.google.com/appengine/migration-center/standard/python/migrating-push-queues-upgrade-sdk).

---
## 2026-11-12

### Feature

Support for Direct VPC egress in the App Engine standard environment is in [General Availability (GA)](https://cloud.google.com/products/#product-launch-stages). For more information, see [Configure Direct VPC egress](https://docs.cloud.google.com/appengine/docs/standard/vpc-direct-vpc) and [Best practices for App Engine networking](https://docs.cloud.google.com/appengine/docs/standard/networking-best-practices).

### Feature

You can deploy an active version in the App Engine standard environment to Cloud Run directly from the Migration hub in the Google Cloud console. You don't need access to your source code, and you don't need to rebuild your app. The deployment doesn't affect your live App Engine traffic. For more information, see [Use a previously built image](https://docs.cloud.google.com/appengine/migration-center/run/migrate-app-engine-standard-to-run#existing-app-deploys) ([Preview](https://cloud.google.com/products#product-launch-stages)).

---
## 2026-11-02

### Feature

Support for the [Python 3.15 runtime](https://docs.cloud.google.com/appengine/docs/standard/python3/runtime) is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-10-24

### Security

The following runtime language contains important security updates:

* [Python 3.10 and later](https://docs.cloud.google.com/appengine/docs/standard/lifecycle/support-schedule#python): `3.10.22`, `3.11.17`, `3.12.15`, `3.13.15`, `3.14.6`

The following stacks and their underlying operating system packages have also been updated:

* `google-22`, `google-22-full`
* `google-24`, `google-24-full`

Take immediate protective action by rebuilding and redeploying your resources with updated dependencies.

See [Security bulletins for Google Cloud](https://docs.cloud.google.com/support/bulletins) for more information.

---
## 2026-09-29

### Feature

App Engine permanently blocks insecure traffic with TLS version 1.1 and earlier.
For `appspot.com` domains, this block occurs at the connection level. For custom
domains, the connection might succeed, but the requests are blocked. For more
information, see
[Secure minimum TLS](https://docs.cloud.google.com/appengine/docs/standard/secure-minimum-tls).

---
## 2026-08-19

### Feature

You can migrate your App Engine push queues to Cloud Tasks by updating the
bundled services SDK. This method lets you upgrade your app without needing to
modify your application code. For more information on how to migrate, see the
[push queues migration guide](https://docs.cloud.google.com/appengine/migration-center/standard/python/migrating-push-queues-upgrade-sdk)
([Preview](https://cloud.google.com/products/#product-launch-stages)).

---
## 2026-08-18

### Feature

Support for [migrating from the App Engine Images service to
Cloud Run](https://docs.cloud.google.com/appengine/migration-center/standard/python/images-to-cloud-run) is in
[General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-08-14

### Feature

To improve security, starting in August 2026, App Engine opts your application into TLS version 1.2 and later. You can opt out until the end of August 2026. Starting in September 2026, App Engine might permanently block insecure traffic with TLS version 1.1 and earlier. For more information, see [Secure minimum TLS](https://docs.cloud.google.com/appengine/docs/standard/secure-minimum-tls).

---
## 2026-07-29

### Feature

Support for enabling only needed legacy bundled services using the
[`app_engine_bundled_services`](https://docs.cloud.google.com/appengine/docs/standard/reference/app-yaml?tab=python#app_engine_bundled_services)
field is in [General Availability](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-07-07

### Feature

To modernize image processing, [migrate from the App Engine Images service to
Cloud Run](https://docs.cloud.google.com/appengine/migration-center/standard/python/images-to-cloud-run) by
routing calls to a Cloud Run image transformation service while your app
continues to run on App Engine (Preview).

---
## 2026-06-03

### Feature

App Engine supports [Direct VPC egress](https://docs.cloud.google.com/appengine/docs/standard/vpc-direct-vpc) in [Preview](https://cloud.google.com/products#product-launch-stages). Direct VPC egress lets your workloads access VPC network resources as a simpler, more cost-effective [alternative to Serverless VPC Access connectors](https://docs.cloud.google.com/appengine/docs/standard/compare-direct-vpc-egress-connectors).

---
## 2026-05-27

### Feature

Enable only needed legacy bundled services using the [`app_engine_bundled_services`](https://docs.cloud.google.com/appengine/docs/standard/reference/app-yaml?tab=python#app_engine_bundled_services) field for improved security and maintainability of your applications ([Preview](https://cloud.google.com/products/#product-launch-stages)).

---
## 2026-05-21

### Feature

The App Engine Migration hub lets you migrate services in the App Engine standard environment to Cloud Run, and also provides cost-saving recommendations. For more information, see [Deploy an App Engine app in the standard environment to Cloud Run](https://docs.cloud.google.com/appengine/migration-center/run/migrate-app-engine-standard-to-run) ([Preview](https://cloud.google.com/products?e=48754805#product-launch-stages)).

---
## 2026-03-02

### Feature

Support for [migrating from the legacy Mail API to an SMTP-based email service](https://docs.cloud.google.com/appengine/migration-center/standard/python/mail-to-smtp), such as SendGrid, Mailgun, or Mailjet
is in [General Availability](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-02-12

### Feature

Support for deploying your existing apps in the standard environment to Cloud Run using
the `gcloud beta app migrate-to-run` command is in [Preview](https://cloud.google.com/products/#product-launch-stages). For more information, see [Deploy an App Engine app in the standard environment to Cloud Run](https://docs.cloud.google.com/appengine/migration-center/run/migrate-app-engine-standard-to-run).

---
## 2026-01-31

### Deprecated

Python 2.7 is [deprecated](https://docs.cloud.google.com/appengine/docs/standard/lifecycle/runtime-lifecycle#deprecated).
You won't be able to deploy Python 2.7 applications, even if your
organization previously used an organization policy to re-enable
deployments of legacy runtimes. Your existing Python 2.7 applications
will continue to run and receive traffic. We recommend that you
[migrate to the latest supported version of Python](https://docs.cloud.google.com/appengine/migration-center/standard/migrate-to-second-gen/python-differences).

---
## 2025-12-19

### Feature

Support for [Python 3.14 runtime](https://docs.cloud.google.com/appengine/docs/standard/python3/runtime) is in [General Availability](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-11-12

### Feature

Support for [Python 3.14 runtime](https://docs.cloud.google.com/appengine/docs/standard/python3/runtime) is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-10-31

### Feature

To improve email security and ensure reliable, high-volume email delivery,
[migrate from the legacy Mail API to an SMTP-based email service](https://docs.cloud.google.com/appengine/migration-center/standard/python/mail-to-smtp), such as SendGrid, Mailgun, or Mailjet (Preview).

---
## 2025-08-07

### Feature

To increase security, starting in March 2025, support for Transport Layer Security (TLS) version 1.1 and earlier is deprecated. [Update your application settings](https://cloud.google.com/appengine/docs/standard/secure-minimum-tls) in the App Engine standard environment to use TLS version 1.2 and later, along with a corresponding secure set of cipher suites (Preview).

---
## 2025-06-30

### Feature

For new deployments, the [URL Fetch API](https://cloud.google.com//appengine/docs/standard/services/urlfetch/issue-requests.md) validates the certificate of the host it contacts by default.

---
