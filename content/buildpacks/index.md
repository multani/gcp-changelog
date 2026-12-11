# Buildpacks

## 2026-11-23

### Feature

Support for the
[Static 24 (`static24`)](https://docs.cloud.google.com/docs/buildpacks/runtime-support#static) runtime is in
[Preview](https://cloud.google.com/products#product-launch-stages). The
Static runtime lets you deploy static websites, single-page applications
(SPAs), and static site generator outputs (HTML, CSS, and JavaScript) directly
from source using a preconfigured Nginx web server, without a Dockerfile. For
more information, see [Configure the Static runtime](https://docs.cloud.google.com/docs/buildpacks/static).

---
## 2026-11-21

### Security

The following runtime language contains important security updates:

* [PHP 8.2 and later](https://docs.cloud.google.com/docs/buildpacks/runtime-support#php): `8.2.36`, `8.3.37`, `8.4.28`, `8.5.13`

Take immediate action by rebuilding and redeploying your applications to pick up
the patched PHP runtime, and then remove any temporary
`session.upload_progress.enabled = 0` mitigation settings from the `php.ini`
file.

For more information, see security bulletin
[GCP-2026-090](https://docs.cloud.google.com/support/bulletins#gcp-2026-090).

---
## 2026-11-20

### Security

The following runtime language contains important security updates:

* [Java 17 and later](https://docs.cloud.google.com/docs/buildpacks/runtime-support#java): `17.0.21.1+2`, `21.0.13.1+2`, `25.0.5.1+2`

Take immediate action by rebuilding and redeploying your applications to pick up
the patched Java runtime, and then remove any temporary `JDK_JAVA_OPTIONS`
mitigation flags.

For more information, see security bulletin
[GCP-2026-082](https://docs.cloud.google.com/support/bulletins#gcp-2026-082).

---
## 2026-10-24

### Security

The following runtime languages contain important security updates:

* [Go 1.24 and later](https://docs.cloud.google.com/docs/buildpacks/runtime-support#go): `1.24.13`, `1.25.14`, `1.26.10`, `1.27.3`
* [Node.js 22 and later](https://docs.cloud.google.com/docs/buildpacks/runtime-support#node.js): `22.23.4`, `24.22.1`, `26.12.1`
* [Java 17 and later](https://docs.cloud.google.com/docs/buildpacks/runtime-support#java): `17.0.20_101`, `21.0.12_101.0.LTS`, `25.0.5_8.0.LTS`
* [PHP 8.2 and later](https://docs.cloud.google.com/docs/buildpacks/runtime-support#php): `8.2.35`, `8.3.36`, `8.4.27`, `8.5.12`
* [Python 3.10 and later](https://docs.cloud.google.com/docs/buildpacks/runtime-support#python): `3.10.22`, `3.11.17`, `3.12.15`, `3.13.15`, `3.14.6`
* [Ruby 3.3 and later](https://docs.cloud.google.com/docs/buildpacks/runtime-support#ruby): `3.3.12`, `3.4.11`, `4.0.7`
* [.NET 6 and later](https://docs.cloud.google.com/docs/buildpacks/runtime-support#.net): `6.0.428`, `8.0.415`, `10.0.100`

The following stacks and their underlying operating system packages have also been updated:

* `google-22`, `google-22-full`
* `google-24`, `google-24-full`

Take immediate protective action by rebuilding and redeploying your resources with updated dependencies.

See [Security bulletins for Google Cloud](https://docs.cloud.google.com/support/bulletins) for more information.

---
## 2026-10-21

### Feature

Patch updates to [PHP runtimes](https://docs.cloud.google.com/appengine/docs/flexible/lifecycle/support-schedule#php) are available on `google-22` and `google-24` tags: `8.5.12`, `8.4.27`, `8.3.36`, and `8.2.35`. Take immediate action to protect your PHP workloads by rebuilding your workloads with updated dependencies. See [Responding to core PHP vulnerabilities](https://cloud.google.com/blog/products/identity-security/responding-to-core-php-vulnerabilities-cve-2026-109618-cve-2026-109619) for more information.

---
## 2026-08-19

### Feature

Starting from Go runtime version 1.26 and later, the lifecycle support dates
align more closely with the
[Go community release cycle](https://go.dev/wiki/Go-Release-Cycle). For more
information, see
[Runtime support schedule](https://docs.cloud.google.com/docs/buildpacks/runtime-support#go).

---
## 2026-05-12

### Feature

The `latest` tag of [generic builder](https://docs.cloud.google.com/docs/buildpacks/builders#generic_builder)
uses the `google-24` stack.

---
## 2026-04-03

### Feature

The Node.js buildpack supports the Bun package manager in [General Availability](https://cloud.google.com/products#product-launch-stages). For more information, see
[Building a Node.js application](https://docs.cloud.google.com/docs/buildpacks/nodejs#bun_package_manager).

---
## 2026-03-13

### Feature

The Node.js buildpack supports the Bun package manager in [Preview](https://cloud.google.com/products?e=48754805#product-launch-stages). For more information, see
[Building a Node.js application](https://docs.cloud.google.com/docs/buildpacks/nodejs#bun_package_manager).

---
## 2026-02-17

### Feature

Cloud Run [source deployment](https://docs.cloud.google.com/run/docs/deploying-source-code) supports Ubuntu 24
LTS base images in [General Availability](https://cloud.google.com/products?e=48754805#product-launch-stages). This builder is available under
`gcr.io/buildpacks/builder:google-24`. For more information, see
[Builders](https://docs.cloud.google.com/docs/buildpacks/builders).

---
## 2026-02-11

### Feature

Support for [osonly24 runtime](https://docs.cloud.google.com/docs/buildpacks/runtime-support#osonly) is in [General Availability](https://cloud.google.com/products?e=48754805#product-launch-stages). The OS only runtime lets you deploy binaries such as Dart and Go. For more information, see [Configure the OS only runtime](https://docs.cloud.google.com/docs/buildpacks/osonly).

---
## 2026-01-22

### Feature

The Python buildpack supports default entrypoint detection for the [Agent Development Kit (ADK) framework](https://docs.cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-adk-service) in [General Availability](https://cloud.google.com/products#product-launch-stages). For more information, see [Build a Python application](https://docs.cloud.google.com/docs/buildpacks/python#entrypoint).

---
## 2026-01-13

### Feature

Cloud Run and Cloud Run functions source deployments support the `pyproject.toml`
file for managing dependencies. This feature is in [General Availability](https://cloud.google.com/products#product-launch-stages) for all
[supported Python versions](https://docs.cloud.google.com/docs/buildpacks/runtime-support#python).
For more information, see [Deploy Python applications with a `pyproject.toml`
file](https://docs.cloud.google.com/docs/buildpacks/python#deploy-with-toml).

---
## 2025-12-19

### Feature

The Python buildpack supports default entrypoint detection for the [Agent Development Kit (ADK) framework](https://docs.cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-adk-service) (Preview). For more information, see [Build a Python application](https://docs.cloud.google.com/docs/buildpacks/python#entrypoint).

### Feature

Cloud Run and Cloud Run functions source deployments support `pyproject.toml`
file for managing dependencies. This feature is in General Availability for Python version 3.13 and later, and is in Preview for Python version 3.12 and earlier.
For more information, see [Deploy Python applications with a `pyproject.toml`
file](https://docs.cloud.google.com/docs/buildpacks/python#deploy-with-toml).

---
## 2025-12-18

### Feature

Support for [osonly24 runtime](https://docs.cloud.google.com/buildpacks/docs/runtime-support#osonly) is in [Preview](https://cloud.google.com/products?e=48754805#product-launch-stages). The OS only runtime lets you deploy Go applications from source, and binaries such as Dart and Go. For more information, see [Configure the OS only runtime](https://docs.cloud.google.com/docs/buildpacks/osonly).

---
## 2025-11-14

### Feature

Cloud Run and Cloud Run functions source deployments support `pyproject.toml`
file for managing dependencies. If you use a `pyproject.toml` file, source deployments
use one of the following to find and install dependencies:

* `pip`
* `uv`
* `poetry`

For more information, see [Deploy Python applications with a `pyproject.toml`
file](https://docs.cloud.google.com/docs/buildpacks/python#deploy-with-toml) (Preview).

---
## 2025-09-18

### Feature

Ubuntu 24 builder with the `google-24` stack is available for Google Cloud's Buildpacks. For more information, see [Builders](https://cloud.google.com/docs/buildpacks/builders) and [Use a specific builder](https://cloud.google.com/docs/buildpacks/use-a-specific-builder).

---
## 2025-08-14

### Feature

The Python buildpack supports Cloud Run source deployments for modern web frameworks such as [FastAPI](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-fastapi-service.md), [Gradio](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-gradio-service), and [Streamlit](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-streamlit-service).

For Python version 3.13 and later, the Python buildpack sets the default entrypoint for [Cloud Run source deployments](https://cloud.google.com/run/docs/deploying-source-code) based on the web server or framework configuration in your `requirements.txt` file. For more information, see [Build a Python application](https://cloud.google.com/docs/buildpacks/python#entrypoint).

---
