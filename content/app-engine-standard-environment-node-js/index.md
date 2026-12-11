# App Engine standard environment Node.js

## 2026-11-23

### Feature

Support for the [Node.js 26 runtime](https://docs.cloud.google.com/appengine/docs/standard/nodejs/runtime) is in [General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).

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

* [Node.js 22 and later](https://docs.cloud.google.com/appengine/docs/standard/lifecycle/support-schedule#nodejs): `22.23.4`, `24.22.1`, `26.12.1`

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
## 2026-08-14

### Feature

To improve security, starting in August 2026, App Engine opts your application into TLS version 1.2 and later. You can opt out until the end of August 2026. Starting in September 2026, App Engine might permanently block insecure traffic with TLS version 1.1 and earlier. For more information, see [Secure minimum TLS](https://docs.cloud.google.com/appengine/docs/standard/secure-minimum-tls).

---
## 2026-07-27

### Feature

Support for the [Node.js 26 runtime](https://docs.cloud.google.com/appengine/docs/standard/nodejs/runtime) is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-06-03

### Feature

App Engine supports [Direct VPC egress](https://docs.cloud.google.com/appengine/docs/standard/vpc-direct-vpc) in [Preview](https://cloud.google.com/products#product-launch-stages). Direct VPC egress lets your workloads access VPC network resources as a simpler, more cost-effective [alternative to Serverless VPC Access connectors](https://docs.cloud.google.com/appengine/docs/standard/compare-direct-vpc-egress-connectors).

---
## 2026-05-21

### Feature

The App Engine Migration hub lets you migrate services in the App Engine standard environment to Cloud Run, and also provides cost-saving recommendations. For more information, see [Deploy an App Engine app in the standard environment to Cloud Run](https://docs.cloud.google.com/appengine/migration-center/run/migrate-app-engine-standard-to-run) ([Preview](https://cloud.google.com/products?e=48754805#product-launch-stages)).

---
## 2026-02-12

### Feature

Support for deploying your existing apps in the standard environment to Cloud Run using
the `gcloud beta app migrate-to-run` command is in [Preview](https://cloud.google.com/products/#product-launch-stages). For more information, see [Deploy an App Engine app in the standard environment to Cloud Run](https://docs.cloud.google.com/appengine/migration-center/run/migrate-app-engine-standard-to-run).

---
## 2025-11-20

### Feature

Support for [Node.js 24 runtime](https://docs.cloud.google.com/appengine/docs/standard/nodejs/runtime) is in [General Availability](https://cloud.google.com/products/#product-launch-stages).

---
## 2025-08-07

### Feature

To increase security, starting in March 2025, support for Transport Layer Security (TLS) version 1.1 and earlier is deprecated. [Update your application settings](https://cloud.google.com/appengine/docs/standard/secure-minimum-tls) in the App Engine standard environment to use TLS version 1.2 and later, along with a corresponding secure set of cipher suites (Preview).

---
## 2025-07-30

### Feature

Support for [Node.js 24 runtime](https://cloud.google.com/appengine/docs/standard/nodejs/runtime) is in [Preview](https://cloud.google.com/products/#product-launch-stages). Node.js 24 is in the Current release state and enters long-term support (LTS) in October 2025. For more information, see [Node.js v24.0.0 (Current)](https://nodejs.org/en/blog/release/v24.0.0) in the Node.js website.

---
