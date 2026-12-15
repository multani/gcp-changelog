# Sensitive Data Protection

## 2026-12-14

### Feature

When you activate Security Command Center Premium at the organization level,
Sensitive Data Protection automatically enables sensitive data discovery
across supported resources by creating Security Command Center-managed discovery scan
configurations. You can convert and edit these configurations to customize
inspection templates, schedules, filters, or post-scan actions. For more
information, see [Enable sensitive data
discovery](https://docs.cloud.google.com/security-command-center/docs/activate-sensitive-data-discovery).

---
## 2026-11-17

### Feature

The following infoType detectors are available in all regions. For more
information about all built-in infoTypes, see [InfoType detector
reference](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

* `DOCUMENT_TYPE/R&D/SOURCE_CODE/AWK`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/COBOL`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/DART`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/DOCKERFILE`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/FORTRAN`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/GROOVY`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/HCL`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/KOTLIN`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/LUA`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/OBJECTIVE_C`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/PERL`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/PROTO`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/R`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/RUBY`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/SCALA`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/SWIFT`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/TOML`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/VBA`

### Feature

The following infoType detectors are available in all regions. For more
information about all built-in infoTypes, see [InfoType detector
reference](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

* `DOCUMENT_TYPE/R&D/SOURCE_CODE/CONFIG_AND_DATA`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/DOCUMENT`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/EXECUTABLE`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/MARKDOWN`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/WEB_FRONTEND`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/XML`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/YAML`

---
## 2026-11-10

### Feature

The `ENCODED_BLOCK` infoType detector is generally available (GA) in
all regions. For more information about built-in infoTypes, see the
[InfoType detector reference](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2026-11-03

### Change

Sensitive Data Protection now records the [last generated
timestamp](https://docs.cloud.google.com/sensitive-data-protection/docs/metrics-reference) for [data
profiles](https://docs.cloud.google.com/sensitive-data-protection/docs/data-profiles) with improved precision, close to
the time when the resource data is read.

---
## 2026-11-02

### Feature

Sensitive Data Protection can inspect TIFF images for sensitive data,
including multi-page TIFF images with up to 50 pages. TIFF images are supported
in [content
inspection](https://docs.cloud.google.com/sensitive-data-protection/docs/inspecting-images), [inspection jobs for
Cloud Storage](https://docs.cloud.google.com/sensitive-data-protection/docs/inspecting-storage#inspecting-gcs), and
[discovery](https://docs.cloud.google.com/sensitive-data-protection/docs/supported-file-types#file_clusters).

For more information, see [Supported file types and scanning
modes](https://docs.cloud.google.com/sensitive-data-protection/docs/supported-file-types).

---
## 2026-10-09

### Change

If you set `InfoType.version` to `legacy` when including the `MEDICAL_ID` infoType in your `InspectConfig`, Sensitive Data Protection now includes `MEDICAL_RECORD_NUMBER` findings as type `MEDICAL_ID` in the scan results.

---
## 2026-10-03

### Change

A new version with an updated name dictionary is available for the `PERSON_NAME` [infoType](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference) detector. You can try it out by setting `InfoType.version` to `latest` when including the `PERSON_NAME` infoType in your `InspectConfig`.

You can still use the previous functionality by setting `InfoType.version` to `stable` or leaving it unset when using the `PERSON_NAME` infoType. In 30 days, the new version will be promoted to `stable`.

---
## 2026-08-31

### Feature

Sensitive Data Protection content policies are in [General
Availability](https://cloud.google.com/products#product-launch-stages). You can
use content policies to evaluate content and return an `ALLOW` or `BLOCK`
verdict based on data sensitivity.

For more information about content policies, see the following:

* [Overview of content policies](https://docs.cloud.google.com/sensitive-data-protection/docs/content-policy)
* [Create and manage content
  policies](https://docs.cloud.google.com/sensitive-data-protection/docs/manage-content-policies)

Sensitive Data Protection content policies are integrated with
Gemini Enterprise. For more information, see the following:

* [Protect sensitive data in
  sources](https://docs.cloud.google.com/gemini/enterprise/docs/protect-sensitive-data)
* [Protect sensitive data in Gemini Notebook Enterprise
  sources](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/protect-sensitive-data)

---
## 2026-08-20

### Change

Image scanning is available in the following regions:

* `europe-north1`
* `us-central1`

For more information, see [Locations that support image scanning](https://docs.cloud.google.com/sensitive-data-protection/docs/locations#image-limitations).

---
## 2026-08-13

### Feature

The `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, and `OPENAI_API_KEY` infoType detectors are available in all regions. For more information about all built-in infoTypes, see the [InfoType detector reference](https://cloud.google.com/dlp/docs/infotypes-reference).

---
## 2026-07-14

### Feature

The `CRIME_STATUS` infoType detector is available in all regions. For more information about all built-in infoTypes, see the [InfoType detector reference](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2026-07-13

### Change

If you leave `InfoType.version` unset
or set it to `stable` when setting the `MEDICAL_ID`
infoType in your `InspectConfig`,
Sensitive Data Protection includes `MEDICAL_RECORD_NUMBER`
findings as type `MEDICAL_ID` in the scan results.

You can still use the old functionality by setting
`InfoType.version` to `legacy` for the next 90 days.

---
## 2026-07-09

### Feature

The `SWITZERLAND_PASSPORT` infoType detector is available in all regions. For more information about all built-in infoTypes, see the [InfoType detector reference](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2026-06-29

### Feature

You can configure Sensitive Data Protection to detect specific file labels,
which can represent Google Drive labels or Microsoft sensitivity labels. For
more information, see [Create a custom metadata label
detector](https://docs.cloud.google.com/sensitive-data-protection/docs/create-custom-infotypes-metadata-labels).

---
## 2026-06-23

### Feature

[Image safety classification infoTypes](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference#image-context) are now supported in `ExcludeByImageFindings` and `AdjustByImageFindings` detection rules.

For information about configuring these rules, see [Modifying infoType detectors
to refine scan results](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-custom-infotypes-rules).

---
## 2026-06-22

### Change

Image scanning is available in the following cloud regions:

* `asia-southeast1`
* `us-east4`
* `us-west1`

For more information, see [Locations that support image scanning](https://cloud.google.com/sensitive-data-protection/docs/locations#image-limitations).

### Fixed

Between July 2025 and June 2026, some [table data
profiles](https://docs.cloud.google.com/sensitive-data-protection/docs/metrics-reference#table-data-profile) saved to BigQuery contained an incorrect
`1970-01-01` timestamp instead of `NULL` in [`expiration_time`](https://docs.cloud.google.com/sensitive-data-protection/docs/reference/rest/v2/organizations.locations.tableDataProfiles#TableDataProfile.FIELDS.expiration_time)
for tables that don't expire. This issue has been fixed. New exports of table
data profiles show the correct expiration timestamps.

---
## 2026-06-12

### Feature

Added support for inspecting and de-identifying batched content. You can now include a `BatchContentItem` in your `ContentItem` requests.

---
## 2026-06-08

### Feature

The `OBJECT_TYPE/PERSON/SIGNATURE` infoType detector is available in `global` and the `asia`, `europe`, and `us` multi-regions. For more information about all infoTypes, see [InfoType detector reference](https://cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2026-06-03

### Feature

Added support for inspecting and de-identifying conversational content. You can now include a `Conversation` in your `ContentItem` requests.

---
## 2026-05-11

### Change

If you set `InfoType.version` to `latest` when including the `MEDICAL_ID` infoType in your `InspectConfig`, Sensitive Data Protection will now include `MEDICAL_RECORD_NUMBER` findings as type `MEDICAL_ID` in the scan results.

You can still use the old functionality by setting `InfoType.version` to `stable`. In 30 days, the new functionality will be promoted to `stable`.

---
## 2026-03-28

### Feature

You can configure Sensitive Data Protection to detect specific
client-provided metadata. For more information, see [Create a custom metadata
label detector](https://docs.cloud.google.com/sensitive-data-protection/docs/create-custom-infotypes-metadata-labels).

---
## 2026-03-13

### Feature

The `USER_NAME` infoType detector is available in all regions. For more information about all built-in infoTypes, see the [InfoType detector reference](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2026-03-11

### Feature

The `CRIME_STATUS` infoType detector is available in [Preview](https://cloud.google.com/products#product-launch-stages). For more information about all infoTypes, see [InfoType detector reference](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2026-03-07

### Feature

You can configure Sensitive Data Protection to detect specific metadata
labels in your content. For more information, see [Create a custom metadata
label detector](https://docs.cloud.google.com/sensitive-data-protection/docs/create-custom-infotypes-metadata-labels).

---
## 2026-02-23

### Feature

Sensitive Data Protection can discover and profile Vertex AI tuning
jobs. For more information, see [Sensitive data discovery for Vertex
AI](https://docs.cloud.google.com/sensitive-data-protection/docs/discovery-for-vertex-ai).

### Feature

The following features are in [General
Availability](https://cloud.google.com/products#product-launch-stages):

* [Adjustment
  rules](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-custom-infotypes-rules#adjustment-rules),
  which let you customize the likelihood of findings based on their context.
  Adjustment rules support text-based and image-based operations.
* [Image-based exclusion
  rules](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-custom-infotypes-rules#exclusion-rules),
  which let you refine your image inspection results by excluding findings
  based on their spatial relationships with other findings.
* [Enhanced rule
  ordering](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-custom-infotypes-rules#rule-order),
  which lets you chain rules based on the order you specify them in the
  ruleset.

For information about configuring these rules, see [Modifying infoType detectors
to refine scan results](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-custom-infotypes-rules).

### Feature

The `KOREA_BRN` infoType detector is available in all regions. For more information about all built-in infoTypes, see the [InfoType detector reference](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2026-01-20

### Feature

Sensitive Data Protection is available in the `asia-southeast3` (Bangkok) region. For more information, see [Sensitive Data Protection locations](https://docs.cloud.google.com/sensitive-data-protection/docs/locations).

---
## 2026-01-16

### Feature

The following infoType detectors are available in `global` and the `asia`,
`europe`, and `us` multi-regions:

* `IMAGE_TYPE/CONTEXT/VIOLENCE`
* `IMAGE_TYPE/CONTEXT/SEXUALLY_EXPLICIT`
* `IMAGE_TYPE/CONTEXT/SEXUALLY_SUGGESTIVE`

For more information about all infoTypes, see [InfoType
detector reference](https://cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2026-01-05

### Feature

General infoType functionality and the following infoTypes are now available in all regions:

* `CREDIT_CARD_DATA`
* `DEMOGRAPHIC_DATA`
* `DRIVERS_LICENSE_NUMBER`
* `FINANCIAL_ID`
* `GEOGRAPHIC_DATA`
* `GOVERNMENT_ID`
* `MEDICAL_DATA`
* `MEDICAL_ID`
* `SECURITY_DATA`
* `TECHNICAL_ID`

For more information about all built-in infoTypes, see the [InfoType detector reference](https://docs.cloud.google.com/dlp/docs/infotypes-reference).

---
## 2025-12-15

### Feature

The `OBJECT_TYPE/PERSON/FACE` infoType detector is available in [Preview](https://cloud.google.com/products#product-launch-stages) in `global` and the `asia`, `europe`, and `us` multi-regions. For more information about all infoTypes, see [InfoType detector reference](https://cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2025-11-23

### Feature

The `KOREA_NHI_NUMBER` infoType detector is available in all regions. For more information about all built-in infoTypes, see the [InfoType detector reference](https://cloud.google.com/dlp/docs/infotypes-reference).

---
## 2025-11-07

### Feature

The following infoType detectors are available in `global` and the `europe` and
`us` multi-regions:

* `DOCUMENT_TYPE/CONTEXT/FINANCE`
* `DOCUMENT_TYPE/CONTEXT/HEALTH`
* `DOCUMENT_TYPE/CONTEXT/LEGAL`
* `DOCUMENT_TYPE/CONTEXT/OBSCENE`
* `DOCUMENT_TYPE/CONTEXT/OFFENSIVE`
* `DOCUMENT_TYPE/CONTEXT/POLITICS`
* `DOCUMENT_TYPE/CONTEXT/RELIGION`
* `DOCUMENT_TYPE/CONTEXT/SEXUAL`

For more information about all infoTypes, see [InfoType
detector reference](https://cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2025-11-03

### Feature

The `OBJECT_TYPE/PERSON/PASSPORT` and `OBJECT_TYPE/PERSON/PHOTO_ID_CARD` infoType detectors are available in `global` and the `asia`, `europe`, and `us` multi-regions. For more information about all infoTypes, see [InfoType detector reference](https://cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2025-10-27

### Feature

The `NEW_ZEALAND_DRIVERS_LICENSE_NUMBER` infoType detector is available in all regions. For more information about all built-in infoTypes, see the [InfoType detector reference](https://cloud.google.com/dlp/docs/infotypes-reference).

---
## 2025-10-17

### Feature

Customers with an organization-level activation of Security Command Center
Premium have an organization-level discovery subscription
at no charge from Sensitive Data Protection. For more information, see
[Sensitive data discovery in Security Command Center
Premium](https://docs.cloud.google.com/security-command-center/docs/activate-sensitive-data-discovery#sensitive-data-discovery-scc-premium).

---
## 2025-10-10

### Feature

The `BRAZIL_RG_NUMBER` infoType detector is available in all regions. For more information about all built-in infoTypes, see the [InfoType detector reference](https://cloud.google.com/dlp/docs/infotypes-reference).

---
## 2025-10-02

### Breaking

This is an addition to the May 1 release note announcing the deprecation of the
ability to send inspection and discovery results from Sensitive Data Protection
to Data Catalog.

If you have workflows that create inspection jobs or job triggers and set the
deprecated
[`PublishFindingsToCloudDataCatalog`](https://cloud.google.com/sensitive-data-protection/docs/reference/rest/v2/Action#publishfindingstoclouddatacatalog)
action, you must update those workflows by January 30, 2026. On or after this
date, new jobs and job triggers that are created by those workflows will fail.

---
## 2025-09-22

### Feature

The `DOCUMENT_TYPE/FINANCE/INVOICE` and `DOCUMENT_TYPE/MEDICAL/RECORD` infoType detectors are available in `global` and the `asia`, `europe`, and `us` multi-regions. For more information about all infoTypes, see [InfoType detector reference](https://cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2025-09-19

### Feature

When you inspect a BigQuery table for sensitive data, you can send the inspection findings to Dataplex Universal Catalog. For more information, see [Send inspection results to Dataplex Universal Catalog as aspects](https://cloud.google.com/sensitive-data-protection/docs/add-aspects-inspection-job).

---
## 2025-09-08

### Fixed

Fixed the issue preventing Sensitive Data Protection from detecting sensitive data in the headers and footers of certain rich document types.

---
## 2025-09-02

### Feature

When configuring schedules for Cloud Storage data discovery, you can select data based on specific tags. For more information, see [Profile Cloud Storage data in an organization or folder](https://cloud.google.com/sensitive-data-protection/docs/profile-org-folder-cloud-storage) or [Profile Cloud Storage data in a single project](https://cloud.google.com/sensitive-data-protection/docs/profile-project-cloud-storage).

---
## 2025-08-29

### Announcement

The August 25 release note announcing the release of the `DOCUMENT_TYPE/FINANCE/INVOICE` and `DOCUMENT_TYPE/MEDICAL/RECORD` infoType detectors was published in error. These infotypes are not available.

---
## 2025-08-25

### Feature

The `DOCUMENT_TYPE/FINANCE/INVOICE` and `DOCUMENT_TYPE/MEDICAL/RECORD` infoType detectors are available in `global` and the `asia`, `europe`, and `us` multi-regions. For more information about all infoTypes, see [InfoType detector reference](https://cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

---
## 2025-08-15

### Feature

The `AUSTRIA_SOCIAL_SECURITY_NUMBER` infoType detector is available in all regions. For more information about all built-in infoTypes, see the [InfoType detector reference](https://cloud.google.com/dlp/docs/infotypes-reference).

### Feature

During discovery operations, Sensitive Data Protection scans the contents of various archive files. For a list of supported file types, see [Supported file clusters in discovery operations](https://cloud.google.com/sensitive-data-protection/docs/supported-file-types#file_clusters).

---
## 2025-08-13

### Feature

You can configure Sensitive Data Protection to save the findings from an inspection job to a Cloud Storage bucket or folder. For more information, see [Save findings to Cloud Storage](https://cloud.google.com/sensitive-data-protection/docs/concepts-actions#save-findings-cloud-storage).

---
## 2025-08-04

### Feature

Sensitive Data Protection provides recommendations to optimize your infoType selections. In the Google Cloud console, if you select a specific infoType that is covered by a general infoType, Sensitive Data Protection recommends general infoTypes that you can use instead.

For information about the benefits of using general infoTypes, see [General and specific infoType detectors](https://cloud.google.com/sensitive-data-protection/docs/concepts-infotypes#general-specific-infotypes).

---
## 2025-08-01

### Feature

The following infoType detectors are available in all regions. For more information about all built-in infoTypes, see [InfoType detector reference](https://cloud.google.com/sensitive-data-protection/docs/infotypes-reference).

* `DOCUMENT_TYPE/R&D/SOURCE_CODE/C`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/CPP`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/CS`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/GO`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/HTML`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/JAVA`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/JAVASCRIPT`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/JSON`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/PHP`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/POWERSHELL`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/PYTHON`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/RUST`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/SHELL`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/SQL`
* `DOCUMENT_TYPE/R&D/SOURCE_CODE/TYPESCRIPT`

---
## 2025-07-04

### Feature

Sensitive Data Protection can detect and redact the following object infoTypes in images:

* `OBJECT_TYPE/BARCODE`
* `OBJECT_TYPE/LICENSE_PLATE`
* `OBJECT_TYPE/PERSON`
* `OBJECT_TYPE/WHITEBOARD`

For more information, see the following:

* [Inspect an image for sensitive objects](https://cloud.google.com/sensitive-data-protection/docs/inspecting-images#inspect_an_image_for_sensitive_objects)
* [Object redaction](https://cloud.google.com/sensitive-data-protection/docs/redacting-sensitive-data-images#object-redaction)

---
## 2025-06-25

### Feature

The `CZECHIA_PERSONAL_ID_NUMBER` infoType detector is available in all regions. For more information about all built-in infoTypes, see [InfoType detector reference](https://cloud.google.com/dlp/docs/infotypes-reference).

---
