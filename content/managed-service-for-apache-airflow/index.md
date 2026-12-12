# Managed Service for Apache Airflow

## 2026-12-10

### Change

In December 2026, the default Airflow version for new Managed Airflow (Gen 3)
environments will change from Airflow 2 to Airflow 3. New
Managed Airflow (Gen 3) environments will use the latest default Airflow 3
build (`composer-3-airflow-3`). Currently, the default
version is `composer-3-airflow-2`.

---
## 2026-12-04

### Change

New Managed Airflow (Gen 2) environments can no longer be created in
Delhi (asia-south2), Dammam (me-central2), Tel Aviv (me-west1),
Toronto (northamerica-northeast2), and Santiago (southamerica-west1).

We are switching these regions to support only Managed Airflow (Gen 3)
environments. Existing Managed Airflow (Gen 2) environments in these regions
aren't affected by this change.

---
## 2026-12-02

### Announcement

After April 2027, no new Managed Airflow Gen 2 versions will be released:

* You can continue using existing Managed Airflow Gen 2 versions and upgrade to
  already released versions but new versions won't be released anymore.
* You will still be able to create new Managed Airflow Gen 2 environments. Per
  [Managed Airflow versioning policy](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support),
  you will be able to use already released versions to create environments
  within 12 months after the release date (18 months for extended upgrade
  timeline versions).

We recommend migrating from Managed Airflow Gen 2 to Managed Airflow Gen 3, and
planning your upgrade to Apache Airflow 3.

### Change

*(Airflow 3.3.1, 3.2.2, and 2.11.1)* Python upgraded to version 3.12.16 from
3.11.8:

* Newly created environments use Python 3.12.16. Python 3.11.8 is no longer
  available.
* Existing environments keep using Python 3.11.8 until you upgrade them to a
  version that uses Python 3.12.16.

Python 3.12 changes might require updates to your DAGs and custom PyPI packages:

* Removed modules and APIs: `imp`, `asyncore`, `asynchat`, `smtpd`, and
  deprecated APIs such as `configparser.SafeConfigParser` and `unittest`
  aliases like `assertEquals` are removed. The `backports.tarfile` module is
  no longer preinstalled. For the full list of removed modules and APIs, see
  [What's new in Python 3.12](https://docs.python.org/3/whatsnew/3.12.html#removed).
* `pkg_resources` in `PythonVirtualenvOperator`: Python 3.12 virtual
  environments don't include `setuptools`. The `setuptools` package version
  82 and later doesn't provide the `pkg_resources` module. If your virtualenv
  tasks use packages that need `pkg_resources`, add `setuptools<82` to the
  operator's `requirements`.
* Package versions without Python 3.12 support: old package versions that don't
  support Python 3.12 fail to install. If you use a version constraint,
  change it to a version that supports Python 3.12, or remove the constraint.
  To run code that requires Python 3.11, use
  [KubernetesPodOperator](https://docs.cloud.google.com/composer/docs/composer-3/use-kubernetes-pod-operator).
* Invalid escape sequences: invalid escape sequences in strings, such as
  `'\['`, now produce a `SyntaxWarning` instead of a hidden
  `DeprecationWarning`. The warning can appear in Airflow logs. Use raw
  strings, such as `r'\['`, to fix this warning.

Before you upgrade, check compatibility for your environment:

* Run an
  [agentic upgrade check](https://docs.cloud.google.com/composer/docs/composer-3/upgrade-environments#agentic-upgrade-check)
  to inspect your DAGs for Python 3.12 compatibility.
* Run a
  [PyPI package conflict check](https://docs.cloud.google.com/composer/docs/composer-3/upgrade-environments#upgrade-check)
  to find custom PyPI packages that can't be installed with the new build.

If custom PyPI packages fail to install during an upgrade, the upgrade fails
and your environment stays with the version and packages prior to the initiated
upgrade operation.

If your environment becomes unhealthy or your DAGs fail after the upgrade, you
can return to the previous state:

* In Managed Airflow (Gen 3),
  [roll back the upgrade](https://docs.cloud.google.com/composer/docs/composer-3/upgrade-environments#rollback)
  to a previous build that uses Python 3.11.8.
* In Managed Airflow (Gen 2), create an environment with a previous version
  that uses Python 3.11.8, and
  [load a snapshot](https://docs.cloud.google.com/composer/docs/composer-2/save-load-snapshots)
  of the environment taken before the upgrade.

### Change

*(Airflow 3.3.1, 3.2.2, and 2.11.1)* Managed Airflow images and builds no
longer pre-install `site-packages/ray/jars/ray_dist.jar`, the Java runtime that
Ray uses for Java and cross-language (Python-Java) workloads:

* Python-only Ray workloads are unaffected by this change.
* Remote Java or cross-language Ray jobs submitted to an external cluster (such
  as Ray on Vertex AI or KubeRay on GKE) are unaffected because they use the
  `ray_dist.jar` inside the remote cluster image, not the environment's local
  copy.
* Only workloads that start a local Java or cross-language Ray runtime directly
  inside the Airflow worker, or custom code directly reading
  `site-packages/ray/jars/ray_dist.jar`, might require action.
* Existing environments are affected by this change when you upgrade them
  to a version or build that doesn't have `ray/jars/ray_dist.jar`
  pre-installed.

If you start a local Java or cross-language Ray runtime directly inside an
Airflow worker, you must manually supply the missing runtime library. Follow
these steps:

1. Extract `ray_dist.jar` from the exact version of the `ray` package installed
   in your environment. For the list of packages in your environment, see
   [Preinstalled packages changelog](https://docs.cloud.google.com/composer/docs/versions-packages).
2. Upload the extracted `ray_dist.jar` to the `data/` folder of your
   Managed Airflow environment's bucket.
3. Add the JAR file path to your Ray jobs using Ray's native `java_jars`
   runtime environment configuration option.

### Change

*(Airflow 3.3.1, 3.2.2, and 2.11.1)*
The `apache-airflow-providers-google` package was upgraded to version 22.9.0.
For more information about changes, see the
[apache-airflow-providers-google changelog](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/changelog.html).

### Change

*(Airflow 3.3.1, 3.2.2, and 2.11.1)*
The `apache-airflow-providers-cncf-kubernetes` package was
[upgraded to version 11.0.0](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/changelog.html).
For changes in other packages, see the
[preinstalled packages changelog](https://cloud.google.com/composer/docs/versions-packages).

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.3.1-build.12](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-12)
* [composer-3-airflow-3.2.2-build.16](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-16)
* [composer-3-airflow-2.11.1-build.29](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-29) (default)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.19.0-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-19-0-airflow-2-11-1) (default)

---
## 2026-11-26

### Feature

[Agentic upgrade check](https://docs.cloud.google.com/composer/docs/composer-3/upgrade-environments#agentic-upgrade-check)
is available in Managed Airflow.

Before upgrading your environment, you can run an upgrade check in the Google
Cloud console to ask Managed Airflow Agent what changes your DAGs require to
work with a selected Airflow build or image version.

### Issue

Airflow tasks that use Apache Beam Java operators (`BeamRunJavaPipelineOperator`
and `DataflowCreateJavaJobOperator`) can stop responding or deadlock when the
`JAVA_TOOL_OPTIONS` environment variable is set on Airflow workers as part of
the [CVE-2026-114938](https://docs.cloud.google.com/composer/docs/release-notes#November_20_2026)
mitigation.

Starting November 25, 2026, Managed Airflow no longer automatically sets
`JAVA_TOOL_OPTIONS` in builds that already include a patched OpenJDK 21 version:

* Managed Airflow (Gen 3): `composer-3-airflow-3.3.1-build.10`,
  `composer-3-airflow-3.2.2-build.14`, `composer-3-airflow-2.11.1-build.27`,
  and later builds.
* Managed Airflow (Gen 2): `composer-2.18.2-airflow-2.11.1` and later versions.

To resolve this issue, upgrade your environment to one of these patched versions
and remove any manual `JAVA_TOOL_OPTIONS` environment variable, or install the
[`beam_pipe_deadlock_fix.py`](https://github.com/GoogleCloudPlatform/python-docs-samples/blob/main/composer/workflows/beam_pipe_deadlock_fix.py)
workaround plugin from GitHub in the `plugins/` folder of your environment's
bucket. For affected versions and step-by-step instructions, see the known issue
for
[Managed Airflow (Gen 3)](https://docs.cloud.google.com/composer/docs/composer-3/known-issues#apache-beam-java-tool-options-deadlock)
or
[Managed Airflow (Gen 2)](https://docs.cloud.google.com/composer/docs/composer-2/known-issues#apache-beam-java-tool-options-deadlock).

---
## 2026-11-24

### Announcement

In December 2026, new Managed Airflow images and builds will no longer
pre-install `site-packages/ray/jars/ray_dist.jar`, the Java runtime that Ray
uses for Java and cross-language (Python-Java) workloads:

* Python-only Ray workloads are unaffected by this change.
* Remote Java or cross-language Ray jobs submitted to an external cluster (such
  as Ray on Vertex AI or KubeRay on GKE) are unaffected because they use the
  `ray_dist.jar` inside the remote cluster image, not the environment's local
  copy.
* Only workloads that start a local Java or cross-language Ray runtime directly
  inside the Airflow worker, or custom code directly reading
  `site-packages/ray/jars/ray_dist.jar`, might require action.
* Existing environments will be affected by this change when you upgrade them
  to a version or build that doesn't have `ray/jars/ray_dist.jar`
  pre-installed.

If you start a local Java or cross-language Ray runtime directly inside an
Airflow worker, you will need to manually supply the missing runtime library.
Follow these steps:

1. Extract `ray_dist.jar` from the exact version of the `ray` package installed
   in your environment. For the list of packages in your environment, see
   [Preinstalled packages changelog](https://docs.cloud.google.com/composer/docs/versions-packages).
2. Upload the extracted `ray_dist.jar` to the `data/` folder of your
   Managed Airflow environment's bucket.
3. Add the JAR file path to your Ray jobs using Ray's native `java_jars`
   runtime environment configuration option.

### Announcement

In December 2026, Managed Airflow (Gen 3) and Managed Airflow (Gen 2)
environments will start using Python 3.12:

* New Airflow builds of Managed Airflow (Gen 3) and versions of
  Managed Airflow (Gen 2) will switch to Python 3.12.
* Python 3.11.8 will no longer be available in new versions and Airflow builds
  of Managed Airflow.
* Existing Managed Airflow (Gen 3) environments will keep using Python 3.11.8
  until you manually upgrade the Airflow build of your environment to a build
  that uses Python 3.12.
* Existing Managed Airflow (Gen 2) environments will keep using Python 3.11.8
  until you manually upgrade your environment to a version that uses
  Python 3.12.
* Managed Airflow (Gen 3) builds and Managed Airflow (Gen 2) versions released
  before this change will keep using Python 3.11.8.

---
## 2026-11-20

### Security

**Updated: 2026-11-20**

Managed Airflow service released new Managed Airflow versions addressing
[CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938)
vulnerability.

Users who want to eliminate scanner notifications about JVMs being vulnerable
to CVE-2026-114938 in their Managed Airflow Gen 2 environments are requested to
upgrade to the latest Gen 2 version: composer-2.18.2-airflow-2.11.1.

Users of early Managed Airflow (Gen 2) versions (composer-2.5.3-\* or earlier)
are requested to upgrade to the latest Gen 2 version, or migrate to Gen 3
versions:

* Gen 2 version: composer-2.18.2-airflow-2.11.1
* Gen 3 versions: 3.3.1-build.10, 3.2.2-build.14, and 2.11.1-build.27

As temporary mitigation solution that doesn't require upgrading, you can
[set the following environment variable](https://docs.cloud.google.com/composer/docs/composer-3/set-environment-variables)
in the environment:

* Variable name: `JAVA_TOOL_OPTIONS`
* Variable value: `-XX:+IgnoreUnrecognizedVMOptions -XX:UseAVX=2`

If the `JAVA_TOOL_OPTIONS` variable is already set, append the `-XX` flags to
the existing value.

Additionally, for all Managed Airflow Gen 3 and Gen 2 environments starting
from version composer-2.5.4-\*, running any of the following operations sets
this environment variable automatically, if it's not set already:

* Upgrading the environment to any other supported version (preferrably to the
  latest Managed Airflow version).
* Managed Airflow (Gen 2):

  + [Enabling or disabling saving task logs to the environment's bucket](https://docs.cloud.google.com/composer/docs/composer-2/enable-saving-logs-to-environment-bucket#existing).
* Managed Airflow (Gen 3):

  + Adding, removing or updating any environment variable.
  + Adding or removing custom PyPI packages, or changing their constraints.
  + Adding, removing or changing Airflow configuration option overrides.
  + Loading an environment snapshot.

**Note:** Setting `JAVA_TOOL_OPTIONS` can cause Airflow tasks that use Apache Beam
Java operators (`BeamRunJavaPipelineOperator` and
`DataflowCreateJavaJobOperator`) to stop responding. Starting November 25, 2026,
`composer-2.18.2-airflow-2.11.1`, `composer-3-airflow-3.3.1-build.10`,
`composer-3-airflow-3.2.2-build.14`, and `composer-3-airflow-2.11.1-build.27`
no longer automatically set `JAVA_TOOL_OPTIONS` because they include a patched
OpenJDK 21 version. For workaround instructions on earlier versions, see the
known issue for
[Managed Airflow (Gen 3)](https://docs.cloud.google.com/composer/docs/composer-3/known-issues#apache-beam-java-tool-options-deadlock)
or
[Managed Airflow (Gen 2)](https://docs.cloud.google.com/composer/docs/composer-2/known-issues#apache-beam-java-tool-options-deadlock).

**Published on: 2026-11-19**

Managed Airflow service is preparing a fix for the
[CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938)
vulnerability. This fix will be published in an upcoming Managed Airflow
version, and will be backported to past Managed Airflow versions released
between 2024 and 2026.

After the fix is deployed to production, Managed Airflow will provide
instructions detailing the steps customers must take to prevent potential
exploitation of CVE-2026-114938.

In the meantime, all customers are requested to configure the following
[environment variable](https://docs.cloud.google.com/composer/docs/composer-3/set-environment-variables)
in their Managed Airflow environments, which effectively blocks exploitation of
CVE-2026-114938:

`JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:UseAVX=2`

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.3.1-build.10](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-10) (extended upgrade timeline version)
* [composer-3-airflow-3.2.2-build.14](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-14) (extended upgrade timeline version)
* [composer-3-airflow-2.11.1-build.27](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-27) (default, extended upgrade timeline version)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.18.2-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-18-2-airflow-2-11-1) (default, extended upgrade timeline version)

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-3.1.0-build.2.

---
## 2026-11-19

### Security

Managed Airflow service is preparing a fix for the
[CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938)
vulnerability. This fix will be published in an upcoming Managed Airflow
version, and will be backported to past Managed Airflow versions released
between 2024 and 2026.

After the fix is deployed to production, Managed Airflow will provide
instructions detailing the steps customers must take to prevent potential
exploitation of CVE-2026-114938.

In the meantime, all customers are requested to configure the following
[environment variable](https://docs.cloud.google.com/composer/docs/composer-3/set-environment-variables)
in their Managed Airflow environments, which effectively blocks exploitation of
CVE-2026-114938:

`JAVA_TOOL_OPTIONS=-XX:+IgnoreUnrecognizedVMOptions -XX:UseAVX=2`

---
## 2026-11-16

### Fixed

Fixed an issue where the Airflow UI Grid View failed to load for dynamically
mapped tasks (`.expand()`) with operators that define extra UI links, such as
`GKEStartPodOperator`, when `[core]compress_serialized_dags` was set to `True`.

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.3.1-build.9](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-9)
* [composer-3-airflow-3.2.2-build.13](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-13)
* [composer-3-airflow-2.11.1-build.26](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-26) (default)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.18.1-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-18-1-airflow-2-11-1) (default)

---
## 2026-11-12

### Fixed

Resolved the Python 3.11 `google-api-core` (versions 2.28.0 to 2.43.0)
[performance degradation issue](https://docs.cloud.google.com/composer/docs/release-notes#October_30_2026)
for new environments and image updates:

* Images released on or after November 6, 2026
  (`composer-3-airflow-3.3.1-build.6`, `composer-3-airflow-3.2.2-build.10`,
  `composer-3-airflow-2.11.1-build.23`, and `composer-2.17.17-airflow-2.11.1`)
  preinstall `google-api-core` 2.43.1.
* Base container images for earlier affected Managed Airflow (Gen 3) and Managed
  Airflow (Gen 2) builds have been patched across all regions. Newly created
  environments aren't affected, even when created with an earlier build.

Existing environments continue running cached container images until updated
through scheduled maintenance or a manual environment update (such as upgrading
the image version, updating a PyPI package, or restarting Airflow workloads in
eligible Gen 3 regions). For step-by-step mitigation instructions, see the known
issue for
[Managed Airflow (Gen 3)](https://docs.cloud.google.com/composer/docs/composer-3/known-issues#google-api-core-2-30-3-to-2-43-0)
or
[Managed Airflow (Gen 2)](https://docs.cloud.google.com/composer/docs/composer-2/known-issues#google-api-core-2-30-3-to-2-43-0).

---
## 2026-11-10

### Breaking

*(Airflow 3.3.1, 3.2.2, and 2.11.1)* Upgraded the `pip` package from version
23.2.1 to version 26.2.2. This update is available in Managed Airflow (Gen 3)
builds `composer-3-airflow-3.3.1-build.8`,
`composer-3-airflow-3.2.2-build.12`, and `composer-3-airflow-2.11.1-build.25`
and later, and in the Managed Airflow (Gen 2) image
`composer-2.18.0-airflow-2.11.1` and later.

This version includes security fixes and changes how custom PyPI packages are
installed:

* **PEP 440 version specifiers**: `pip` 26.2.2 enforces
  [PEP 440](https://peps.python.org/pep-0440/#version-specifiers) compliance
  and supports the `.*` wildcard only with `==` and `!=`. For example, use
  `gcsfs>=0.8` instead of `gcsfs>=0.8.*`.
* **Isolated source builds**: source packages (`.tar.gz`) are always built in
  an isolated environment. If you install source packages from a private
  repository that is your only package index, make sure that the repository
  contains precompiled wheel packages (`.whl`) for `setuptools` and any other
  build dependencies (listed under `[build-system] requires` in
  `pyproject.toml`). Alternatively, publish your packages as `.whl` packages.
  As a temporary workaround to disable build isolation, add
  `no-build-isolation = false` to the `[global]` section of your `pip.conf`
  file. This workaround works only if the build dependencies are already
  installed in your environment.
* **Legacy `pkg_resources` builds**: older source packages that rely on
  `pkg_resources` might fail to build. Use newer package versions with
  precompiled `.whl` packages, or for your own private packages, build them
  as `.whl` packages or update their build scripts so that they don't use the
  legacy `pkg_resources` module.

Make sure that your custom PyPI packages are compatible with these changes
before you upgrade your environment. If the installation of PyPI packages fails
during an upgrade, your environment keeps running with its current version and
packages.

### Feature

[Environment hibernation](https://docs.cloud.google.com/composer/docs/composer-3/hibernate-environments)
is now supported for Managed Airflow (Gen 3) environments with Airflow 2.10.5
and Airflow 2.11.1.

### Fixed

Fixed an issue where running an Airflow CLI command through the API or the
`gcloud composer environments run` command returned an internal error instead
of a `FAILED_PRECONDITION` error when the environment's Airflow scheduler or
web server pod wasn't running.

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.3.1-build.8](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-8)
* [composer-3-airflow-3.2.2-build.12](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-12)
* [composer-3-airflow-2.11.1-build.25](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-25) (default)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.18.0-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-18-0-airflow-2-11-1) (default)

---
## 2026-10-30

### Issue

Starting October 24, 2026, Managed Airflow (Gen 3) and Managed Airflow (Gen 2)
environments running Python 3.11 with `google-api-core` package versions 2.28.0
to 2.43.0 (including versions 2.30.3 to 2.43.0, which weren't previously
affected) might experience degraded performance because of a Python 3.11
deprecation check that scans installed package metadata on every new Python
subprocess import. You might observe increased DAG parsing times, longer task
execution times, higher CPU usage on Airflow DAG processors and workers, and
frequent `FutureWarning` log entries from
`google/api_core/_python_version_support.py` about Python 3.11 support ending on
`2027-10-24`.

For the list of affected builds and available workarounds (installing
`google-api-core>=2.43.1` on compatible Airflow 3 builds or applying a
`sitecustomize.py` runtime patch), see the known issue for
[Managed Airflow (Gen 3)](https://docs.cloud.google.com/composer/docs/composer-3/known-issues#google-api-core-2-30-3-to-2-43-0)
or
[Managed Airflow (Gen 2)](https://docs.cloud.google.com/composer/docs/composer-2/known-issues#google-api-core-2-30-3-to-2-43-0).

---
## 2026-10-20

### Feature

[Upgrade rollbacks](https://docs.cloud.google.com/composer/docs/composer-3/upgrade-environments#rollback)
are available in Managed Airflow (Gen 3). You can roll back an environment
upgrade if you encounter degraded performance, Airflow bugs, or compatibility
issues with your DAGs, plugins, or dependencies.

This feature is gradually rolling out over several releases. In this release,
it's available in the following regions: africa-south1, asia-northeast2,
asia-south2, australia-southeast2, europe-north2, europe-southwest1,
europe-west10, europe-west12, europe-west8, me-central1, me-central2, me-west1,
northamerica-northeast2, northamerica-south1, southamerica-west1, us-south1,
asia-east1, asia-northeast3, asia-southeast2, europe-central2, europe-west4,
europe-west6, europe-west9, northamerica-northeast1, southamerica-east1,
us-east5, us-west3, us-west4, asia-east2, asia-southeast3.

### Change

Improved Airflow worker health checks to detect task queue connection issues
more quickly.

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.3.1-build.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-5)
* [composer-3-airflow-3.2.2-build.9](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-9)
* [composer-3-airflow-2.11.1-build.22](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-22) (default)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.16-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-16-airflow-2-11-1) (default)

---
## 2026-10-14

### Announcement

All Managed Airflow environment's GKE clusters will be set up with maintenance
exclusions from November 16, 2026 to December 2, 2026. For more information,
see
[Maintenance exclusions](https://cloud.google.com/kubernetes-engine/docs/concepts/maintenance-windows-and-exclusions#exclusions).

---
## 2026-10-13

### Feature

[Development mode environments](https://docs.cloud.google.com/composer/docs/composer-3/create-environments#development-mode)
and
[Environment hibernation](https://docs.cloud.google.com/composer/docs/composer-3/hibernate-environments) are now generally available (GA).

You can now create Managed Airflow (Gen 3) environments with Airflow 3 in
development mode to test and develop DAGs before publishing them to production.
You can hibernate development mode environments when you no longer need them.
Hibernation reduces most environment costs to zero.

### Feature

[Upgrade rollbacks](https://docs.cloud.google.com/composer/docs/composer-3/upgrade-environments#rollback)
are available in Managed Airflow (Gen 3). You can roll back an environment
upgrade if you encounter degraded performance, Airflow bugs, or compatibility
issues with your DAGs, plugins, or dependencies.

This feature is gradually rolling out over several releases. In this release,
it's available in the following regions: europe-north1, europe-west3, us-east1,
and us-west2.

### Feature

New Managed Airflow (Gen 3) environments created while the
Restrict Endpoint Usage (`constraints/gcp.restrictEndpointUsage`) organization
policy is active now use regional endpoints for services like Cloud Storage,
Cloud Logging, Pub/Sub, and Data Lineage.

### Feature

*(Managed Airflow Gen 3)* Added the scheduler loop duration metric:

* `composer.googleapis.com/workload/scheduler/loop_duration`: time spent
  running one Scheduler loop.

### Feature

[Database retention](https://docs.cloud.google.com/composer/docs/composer-3/configure-db-retention)
in Managed Airflow (Gen 3) now includes new Airflow 3
metadata tables, and updated retention logs to report the exact number of
removed rows.

This feature is gradually rolling out over several releases. In this release,
it's available in the following regions: europe-north1, europe-west3, us-east1,
and us-west2.

### Fixed

Managed Airflow (Gen 3) environments now report Airflow workloads startup
failure logs for issues such as internal quota limits, insufficient capacity, or
internal errors (excluding failures related to KubernetesPodOperator or
KubernetesExecutor).

This fix is available without an upgrade and will gradually roll out to all
Managed Airflow Gen 3 environments. You can upgrade your environment to receive
this update immediately.

### Fixed

Fixed an issue where a redundant `image-version` property set in the API request
body could sometimes cause a long-running operation to fail.

### Fixed

*(Managed Airflow Gen 2)* Fixed an issue where the `airflow-monitoring` pod
could run out of memory (`OOMKilled`) when calculating scheduled snapshot
metrics in environments with a large number of files in their environment's
bucket.

### Change

The `apache-airflow-providers-google` package was upgraded to version 22.6.0.
For more information about changes, see the
[apache-airflow-providers-google changelog](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/changelog.html).

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-2.9.3-build.35, composer-3-airflow-2.10.5-build.15,
composer-3-airflow-2.9.3-build.36, composer-3-airflow-2.10.5-build.16,
composer-2.14.3-airflow-2.9.3, composer-2.14.3-airflow-2.10.5,
composer-2.14.4-airflow-2.9.3, and composer-2.14.4-airflow-2.10.5.

### Change

The `apache-airflow-providers-cncf-kubernetes` package was
[upgraded to version 10.23.0](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/changelog.html).
For changes in other packages, see the
[preinstalled packages changelog](https://cloud.google.com/composer/docs/versions-packages).

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.15-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-15-airflow-2-11-1) (default)

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.3.1-build.4](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-4)
* [composer-3-airflow-3.2.2-build.8](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-8)
* [composer-3-airflow-2.11.1-build.21](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-21) (default)

---
## 2026-09-25

### Change

*(Airflow 3.3.1, 3.2.2, and 2.11.1)*
The `apache-airflow-providers-google` package was upgraded to version 22.4.0.
For more information about changes, see the
[apache-airflow-providers-google changelog](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/changelog.html).

### Fixed

Fixed an issue where OpenID Connect (OIDC) ID token audience strings were
incorrectly converted to lowercase. The audience field now preserves
case-sensitivity. This fixes integration failures with external services that
require case-sensitive audience values.

### Change

Airflow 2.10.5 is no longer included in new Managed Airflow images and builds

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.3.1-build.3](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-3)
* [composer-3-airflow-3.2.2-build.7](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-7)
* [composer-3-airflow-2.11.1-build.20](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-20) (default)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.14-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-14-airflow-2-11-1) (default)

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-2.9.3-build.33, composer-3-airflow-2.10.5-build.13,
composer-3-airflow-2.9.3-build.34, composer-3-airflow-2.10.5-build.14,
composer-2.14.1-airflow-2.9.3, composer-2.14.1-airflow-2.10.5,
composer-2.14.2-airflow-2.9.3, and composer-2.14.2-airflow-2.10.5.

---
## 2026-09-02

### Announcement

A new Managed Service for Apache Airflow release has started on **September 02, 2026**. Get ready
for upcoming changes and features as we roll out the new release to all regions.
This release is in progress at the moment. Listed changes and features might
not be available in some regions yet.

### Feature

Managed Airflow (Gen 3) environments now provide Out-of-Memory (OOM) event logs
to help troubleshoot and diagnose memory exhaustion.

### Change

Improved Airflow task resilience against transient Kubernetes pod connection
issues.

### Change

Improved Airflow web server update process during environment upgrade
operations.

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.3.1-build.2](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-2)
* [composer-3-airflow-3.2.2-build.6](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-6)
* [composer-3-airflow-2.11.1-build.19](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-19) (default)
* [composer-3-airflow-2.10.5-build.52](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-52)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.13-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-13-airflow-2-11-1) (default)
* [composer-2.17.13-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-13-airflow-2-10-5)

---
## 2026-08-28

### Feature

[Orchestration Pipelines](https://docs.cloud.google.com/composer/docs/composer-3/run-orchestration-pipelines)
are now **generally available (GA)**.

---
## 2026-08-26

### Feature

*(Airflow 3.3.1 and 3.2.2)* Environments with Airflow 3.3.1 and 3.2.2 now
support loading snapshots from environments with Airflow 2.11.1. This feature
lets you migrate from Airflow 2.11.1 environments to Airflow 3 using snapshots,
provided that your DAGs in Airflow 2.11.1 are compatible with Airflow 3.

This feature is gradually rolling out over several releases. In this release,
it's available in the following regions: europe-north1, europe-west3, us-east1,
and us-west2.

### Fixed

*(Airflow 3.3.1)* Backported
[#71091](https://github.com/apache/airflow/pull/71091) to fix a warning about
invalid characters for stats reporting generated by the DAG processor for every
file.

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.3.1-build.0](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-0)
* [composer-3-airflow-3.2.2-build.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-5)
* [composer-3-airflow-2.11.1-build.18](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-18) (default)
* [composer-3-airflow-2.10.5-build.51](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-51)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.12-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-12-airflow-2-11-1) (default)
* [composer-2.17.12-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-12-airflow-2-10-5)

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-2.9.3-build.32, composer-3-airflow-2.10.5-build.12,
composer-2.14.0-airflow-2.10.5, composer-2.14.0-airflow-2.9.3.

---
## 2026-08-25

### Feature

[Managed Airflow remote Model Context Protocol (MCP) server](https://docs.cloud.google.com/composer/docs/composer-3/use-composer-mcp)
is now generally available (GA).

### Feature

[Managed Airflow Agent](https://docs.cloud.google.com/composer/docs/composer-3/troubleshoot-tasks-and-dag-runs-with-agent)
is now available in Google Cloud Console. The agent can help you understand,
diagnose, and resolve issues with failed Airflow tasks and DAG runs, optimize
your environment's performance, identify existing or potential issues,
bottlenecks, and areas for optimization.

---
## 2026-08-20

### Announcement

A new Managed Service for Apache Airflow release has started on
**August 20, 2026**. Get ready for upcoming changes and features as we roll out
the new release to all regions. This release is in progress at the moment.
Listed changes and features might not be available in some regions yet.

### Feature

**Airflow 3.3.1** is available in Managed Airflow (Gen 3).

### Change

Airflow 3.1.8 is no longer included in Managed Airflow images and builds.

### Feature

[Composer Local Development CLI tool](https://docs.cloud.google.com/composer/docs/composer-3/run-local-airflow-environments)
now supports deployment with Podman in Linux and Windows.

### Change

*(Airflow 3.2.2, 3.1.8, and 2.11.1)*
The `apache-airflow-providers-google` package was upgraded to version 22.3.0.
For more information about changes, see the
[apache-airflow-providers-google changelog](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/changelog.html).

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.3.1-build.0](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-3-1-build-0)
* [composer-3-airflow-3.2.2-build.4](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-4)
* [composer-3-airflow-2.11.1-build.17](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-17) (default)
* [composer-3-airflow-2.10.5-build.50](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-50)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.11-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-11-airflow-2-11-1) (default)
* [composer-2.17.11-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-11-airflow-2-10-5)

---
## 2026-08-10

### Change

*(Managed Airflow Gen 3)* Adjusted the formula used to calculate the number
of Airflow web server workers based on allocated CPU and memory resources. This
update aligns with resource consumption changes in recent Airflow versions,
improving web server stability.

### Change

*(Airflow 3.2.2 and 2.11.1)* The `[api]rbac_bindings` Airflow configuration
option is blocked and it isn't possible to override its value.

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.2.2-build.2](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-2)
* [composer-3-airflow-3.1.8-build.4](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-1-8-build-4)
* [composer-3-airflow-2.11.1-build.15](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-15) (default)
* [composer-3-airflow-2.10.5-build.48](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-48)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.10-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-10-airflow-2-11-1) (default)
* [composer-2.17.10-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-10-airflow-2-10-5)

---
## 2026-08-05

### Change

*(Airflow 3.2.2, 3.1.8, and 2.11.1)*
The `google-cloud-dataproc` package was upgraded to version 5.30.0, which
includes support for Managed Service for Apache Spark
[flexible instance configurations](https://docs.cloud.google.com/managed-spark/docs/concepts/configuring-clusters/flexible-vms)
(flexible VMs).

This package was upgraded in Airflow 2.10.5 in a
[previous release](https://docs.cloud.google.com/composer/docs/release-notes#July_16_2026).

### Change

*(Airflow 3.2.2, 3.1.8, and 2.11.1)*
The `apache-airflow-providers-google` package was upgraded to version 22.2.2.
For more information about changes, see the
[apache-airflow-providers-google changelog](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/changelog.html).

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.2.2-build.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-1)
* [composer-3-airflow-3.1.8-build.3](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-1-8-build-3)
* [composer-3-airflow-2.11.1-build.14](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-14) (default)
* [composer-3-airflow-2.10.5-build.47](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-47)

These builds are versions with an extended upgrade timeline.

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.9-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-9-airflow-2-11-1) (default)
* [composer-2.17.9-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-9-airflow-2-10-5)

These images are versions with an extended upgrade timeline.

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-2.10.5-build.11, composer-3-airflow-2.9.3-build.31, composer-2.13.9-airflow-2.9.3, and composer-2.13.9-airflow-2.10.5.

---
## 2026-07-29

### Feature

**Airflow 3.2.2** is available in Managed Airflow (Gen 3).

### Change

*(Airflow 3.2.2)* The
[Multi-Team](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/multi-team.html)
Airflow feature isn't available. The `[core]multi_team` Airflow configuration
option is set to `False` and it isn't possible to override it.

### Fixed

*(Airflow 3.2.2)* Backported
[#69877](https://github.com/apache/airflow/pull/69877) to restore the ability
to deliver failure and retry alerts through a pluggable email backend
(configured through the `[email]email_backend` Airflow configuration option).

### Change

*(Managed Airflow Gen 3 with Airflow 2)* Default triggerer resources are
changing to 1 vCPU and 2 GB memory to match Airflow 3 defaults. This change is
available in the Google Cloud CLI, Terraform, and Cloud Composer API and is
gradually rolling out in the Google Cloud console.

### Fixed

A correct error message is now generated when an environment creation request
fails because of malformed network and subnetwork identifiers.

### Fixed

*(Available without upgrading)* The correct default task priority weight of `1`
is now shown for tasks in the Google Cloud console.

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.2.2-build.0](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-2-2-build-0)
* [composer-3-airflow-3.1.8-build.2](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-1-8-build-2)
* [composer-3-airflow-2.11.1-build.13](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-13) (default)
* [composer-3-airflow-2.10.5-build.46](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-46)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.8-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-8-airflow-2-11-1) (default)
* [composer-2.17.8-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-8-airflow-2-10-5)

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-2.10.5-build.10, composer-3-airflow-2.9.3-build.30,
composer-2.13.8-airflow-2.9.3, and composer-2.13.8-airflow-2.10.5.

---
## 2026-07-24

### Announcement

Starting in September, 2026, **Airflow 2.10.5 will no longer be included** in
new Managed Airflow images and builds. This change will not affect existing
images and builds.

### Announcement

Starting in September 2026, we are changing the version support policy for
Managed Airflow (Gen 2) to align it with the Managed Airflow (Gen 3) policy.
The changes will **affect Airflow 2 versions that we release**:

* In Managed Airflow (Gen 2), we will
  **release only new images with Airflow 2.11**. New Airflow 2.10.5 images
  will no longer be released.
* In Managed Airflow (Gen 3) we will keep releasing new builds of Airflow 3
  (no changes) and will release only new Airflow 2.11 builds. New
  Airflow 2.10.5 builds will no longer be released.

---
## 2026-07-16

### Feature

**Airflow 3.1.8** is available in Managed Airflow (Gen 3).

### Change

Airflow 3.1.7 is no longer included in Managed Airflow images and builds.

### Fixed

*(Airflow 3.1.8)* Backported
[#64031](https://github.com/apache/airflow/pull/64031) to fix an issue in
the Airflow UI when viewing tasks in non-terminal states (scheduled, running)
with "Show Gantt" enabled.

### Change

*(Airflow 3.1.8)* The `apache-airflow-providers-google` package was upgraded to version 22.2.0.
For more information about changes, see the
[apache-airflow-providers-google changelog](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/changelog.html).

### Change

*(Airflow 2.11.1)* The `apache-airflow-providers-google` package was upgraded to version 22.2.1.
For more information about changes, see the
[apache-airflow-providers-google changelog](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/changelog.html).

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.1.8-build.0](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-1-8-build-0)
* [composer-3-airflow-2.11.1-build.11](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-11) (default)
* [composer-3-airflow-2.10.5-build.44](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-44)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.7-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-7-airflow-2-11-1) (default)
* [composer-2.17.7-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-7-airflow-2-10-5)

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-2.10.5-build.9, composer-3-airflow-2.9.3-build.29,
composer-2.13.7-airflow-2.9.3, composer-2.13.7-airflow-2.10.5.

---
## 2026-07-13

### Issue

In Managed Airflow (Gen 3) builds with Airflow 2.11.1 starting from
[composer-3-airflow-2.11.1-build.7](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-7),
the Airflow web server requires at least 3 GB of memory (the default amount of
memory for a Small environment preset is 4 GB).

If the Airflow web server has less than 3 GB of memory, it might experience
intermittent out-of-memory (OOM) issues. To resolve these issues,
[increase the web server memory](https://docs.cloud.google.com/composer/docs/composer-3/scale-environments#web-server-parameters)
to at least 3 GB.

---
## 2026-07-07

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.1.7-build.13](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-13)
* [composer-3-airflow-2.11.1-build.9](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-9) (default)
* [composer-3-airflow-2.10.5-build.42](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-42)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.6-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-6-airflow-2-11-1) (default)
* [composer-2.17.6-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-6-airflow-2-10-5)

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-2.9.3-build.28, composer-3-airflow-2.10.5-build.0,
composer-3-airflow-2.10.5-build.2, composer-3-airflow-2.10.5-build.3,
composer-3-airflow-2.10.5-build.4, composer-3-airflow-2.10.5-build.5,
composer-3-airflow-2.10.5-build.6, composer-3-airflow-2.10.5-build.7,
composer-3-airflow-2.10.5-build.8, composer-2.13.6-airflow-2.9.3,
and composer-2.13.6-airflow-2.10.5.

---
## 2026-06-29

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.1.7-build.12](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-12)
* [composer-3-airflow-2.11.1-build.8](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-8) (default)
* [composer-3-airflow-2.10.5-build.41](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-41)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.5-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-5-airflow-2-11-1) (default)
* [composer-2.17.5-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-5-airflow-2-10-5)

---
## 2026-06-26

### Change

The `apache-airflow-providers-google` package was upgraded to version 22.1.0.
For more information about changes, see the
[apache-airflow-providers-google changelog](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/changelog.html).

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.1.7-build.11](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-11)
* [composer-3-airflow-2.11.1-build.7](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-7) (default)
* [composer-3-airflow-2.10.5-build.40](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-40)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.4-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-4-airflow-2-11-1) (default)
* [composer-2.17.4-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-4-airflow-2-10-5)

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-2.9.3-build.25, composer-3-airflow-2.9.3-build.26,
composer-3-airflow-2.9.3-build.27, composer-2.13.3-airflow-2.9.3,
composer-2.13.4-airflow-2.9.3, composer-2.13.5-airflow-2.9.3,
composer-2.13.3-airflow-2.10.5, composer-2.13.4-airflow-2.10.5,
composer-2.13.5-airflow-2.10.5.

---
## 2026-06-12

### Feature

New Managed Airflow (Gen 2) environments created while the Restrict Endpoint
Usage organization policy is active now use regional endpoints for services
like Cloud Storage, Cloud Logging, Pub/Sub, and Data Lineage. For more
information, see
[Configure environments with Restrict Endpoint Usage policy](https://docs.cloud.google.com/composer/docs/composer-2/configure-restrict-endpoint-usage-environments).

---
## 2026-06-08

### Change

Several API dependencies that aren't required by Managed Airflow (Gen 3) are
now phased out and must be enabled separately if you want to create
Managed Airflow (Gen 2) environments in a new project. This change was
[announced previously](https://docs.cloud.google.com/composer/docs/release-notes#June_16_2025).

The following API dependencies were phased out:

* artifactregistry.googleapis.com
* cloudbuild.googleapis.com
* container.googleapis.com
* pubsub.googleapis.com

The following API dependencies aren't phased out yet and are scheduled to be
detached from the Cloud Composer API in the future:

* sqladmin.googleapis.com

Existing Managed Airflow (Gen 3) and Managed Airflow (Gen 2) environments in
projects where the Cloud Composer API is already enabled aren't impacted.

You can do the following:

* If your project has only Managed Airflow (Gen 3) environments, then you can
  manually disable the listed APIs that were phased out.
* If your project has Managed Airflow (Gen 2) environments, then we recommend
  to keep these APIs enabled because disabling them might lead to environment's malfunction.
* If you want to create Managed Airflow (Gen 2) environments in a new project,
  you can enable the listed APIs manually or using a Google Cloud CLI
  command. For more information, see
  [Enable Managed Airflow (Gen 2) dependencies](https://docs.cloud.google.com/composer/docs/composer-2/enable-composer-service#enable-gen-2-dependencies).
* If you use automation scripts to provision Managed Airflow (Gen 2)
  environments, then make sure that the listed APIs are enabled in addition
  to the Cloud Composer API.

---
## 2026-06-02

### Feature

*(Managed Airflow Gen 3)* You can now
[access Cloud Run endpoints restricted to internal ingress traffic](https://docs.cloud.google.com/composer/docs/composer-3/connect-vpc-network#cloud-run-traffic)
through your environment's network attachment. This feature is available
through gcloud CLI beta commands and beta Cloud Composer API in all Managed
Airflow (Gen 3) versions.

---
## 2026-05-27

### Feature

Managed Service for Apache Airflow now
[supports Google Cloud tags](https://docs.cloud.google.com/composer/docs/composer-3/create-and-manage-tags)
for environments.

[Tags](https://docs.cloud.google.com/resource-manager/docs/tags/tags-overview)
provide a way to create annotations for resources, and conditionally allow or
deny policies based on whether a resource has a specific tag.

### Feature

In Managed Airflow (Gen 3), it is now possible to
create Kubernetes Secrets with the `kubernetes.io/dockerconfigjson`
[secret type](https://kubernetes.io/docs/concepts/configuration/secret/#secret-types)
through the beta Cloud Composer API, in addition to the default
`Opaque` secret type. For more information, see [Manage Kubernetes Secrets](https://docs.cloud.google.com/composer/docs/composer-3/use-kubernetes-pod-operator#api).

### Fixed

(Airflow 3) The INFO log level filter in Airflow UI now correctly displays log
messages with this logging level.

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.1.7-build.10](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-10)
* [composer-3-airflow-2.11.1-build.6](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-6) (default)
* [composer-3-airflow-2.10.5-build.39](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-39)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.3-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-3-airflow-2-11-1) (default)
* [composer-2.17.3-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-3-airflow-2-10-5)

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-2.9.3-build.24, composer-2.13.2-airflow-2.9.3,
composer-2.13.2-airflow-2.10.5.

---
## 2026-05-14

### Change

The `[scheduler]print_stats_interval` Airflow configuration option can now be
overridden in environments with Airflow 2.10.5 and later. This option
previously was blocked.

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.1.7-build.9](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-9)
* [composer-3-airflow-2.11.1-build.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-5) (default)
* [composer-3-airflow-2.10.5-build.38](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-38)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.2-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-2-airflow-2-11-1) (default)
* [composer-2.17.2-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-2-airflow-2-10-5)

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-2.9.3-build.23, composer-3-airflow-2.10.5-build.3, and composer-2.13.1-airflow-\*.

### Issue

The `google-api-core` preinstalled package versions from 2.28.0 to 2.30.2 might
cause degraded environment performance, which can result in longer times to
execute a task and longer times to move a task from the queued to the executing
state.

Affected Managed Airflow (Gen 3) builds:

* composer-3-airflow-3.1.7-build.0 to composer-3-airflow-3.1.7-build.5
* composer-3-airflow-3.1.0-build.5 to composer-3-airflow-3.1.0-build.10
* composer-3-airflow-2.11.1-build.0
* composer-3-airflow-2.10.5-build.22 to composer-3-airflow-2.10.5-build.33
* composer-3-airflow-2.9.3-build.42 to composer-3-airflow-2.9.3-build.53

Affected Managed Airflow (Gen 2) builds:

* composer-2.16.10-airflow-2.11.1
* composer-2.16.0-airflow-2.10.5 to composer-2.16.10-airflow-2.10.5
* composer-2.16.0-airflow-2.9.3 to composer-2.16.10-airflow-2.9.3

We recommend to upgrade your environment to the following versions, which
contain a version of the package where the problem is fixed or isn't present:

* composer-3-airflow-3.1.7-build.7 and later
* composer-3-airflow-2.11.1-build.3 and later
* composer-3-airflow-2.10.5-build.36 and later
* composer-3-airflow-2.9.3-build.54 (contains 2.27.0)
* composer-2.17.0-airflow-2.11.1 and later
* composer-2.17.0-airflow-2.10.5 and later
* composer-2.16.11-airflow-2.11.1 (contains 2.27.0)
* composer-2.16.11-airflow-2.10.5 (contains 2.27.0)
* composer-2.16.11-airflow-2.9.3 (contains 2.27.0)

As a workaround, you can manually install a later version of the
`google-api-core` package to an affected environment by specifying `>=2.30.3`
as the required version.

---
## 2026-05-11

### Change

New [Airflow builds](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-3)
are available in Managed Airflow (Gen 3):

* [composer-3-airflow-3.1.7-build.8](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-3-1-7-build-8)
* [composer-3-airflow-2.11.1-build.4](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-11-1-build-4) (default)
* [composer-3-airflow-2.10.5-build.37](https://docs.cloud.google.com/composer/docs/versions-packages#composer-3-airflow-2-10-5-build-37)

### Change

New [images](https://docs.cloud.google.com/composer/docs/composer-versions#images-composer-2)
are available in Managed Airflow (Gen 2):

* [composer-2.17.1-airflow-2.11.1](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-1-airflow-2-11-1) (default)
* [composer-2.17.1-airflow-2.10.5](https://docs.cloud.google.com/composer/docs/versions-packages#composer-2-17-1-airflow-2-10-5)

### Deprecated

The following Managed Airflow versions and builds have reached their
[end of support period](https://docs.cloud.google.com/composer/docs/composer-versioning-overview#version-deprecation-and-support):
composer-3-airflow-2.9.3-build.22 and composer-2.13.0-airflow-\*.

---
