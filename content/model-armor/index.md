# Model Armor

## 2026-12-07

### Feature

Data residency enforcement in project-level floor settings is generally
available ([GA](https://cloud.google.com/products#product-launch-stages)). By
default, Model Armor enforces strict in-jurisdiction processing
for regional and multi-regional traffic, and this setting enforces templates
created or updated in the project to maintain data residency as well.

To allow cross-jurisdictional routing when configured filters aren't locally
available, you can disable data residency enforcement in floor settings. For
more information, see [Configure data residency in floor
settings](https://docs.cloud.google.com/model-armor/configure-data-residency#configure-floor-settings) and
[Data residency for Model Armor integrations using floor
settings](https://docs.cloud.google.com/model-armor/data-residency#integrations-drz-floor-settings).

---
## 2026-11-17

### Feature

You can use custom organization policies to ensure that updated
Model Armor `FloorSetting` resources enforce required filters, such as
responsible AI or prompt injection and jailbreak detection. This feature is
generally available
([GA](https://cloud.google.com/products#product-launch-stages)). For more
information, see [Use custom organization
policies](https://docs.cloud.google.com/model-armor/access-control/custom-constraints).

---
## 2026-11-12

### Feature

Filter version `v4` under the `Latest` alias includes an updated [prompt
injection and jailbreak detection](https://docs.cloud.google.com/model-armor/overview#ma-prompt-injection)
filter with the following improvements:

* Higher recall for indirect prompt injection (IPI) and tool calls.
* Higher recall for conversational inputs at a lower false positive rate.
* Higher recall for jailbreak attacks.

For more information, see [Filter version history](https://docs.cloud.google.com/model-armor/version-history#release-history).

---
## 2026-11-10

### Feature

Model Armor image screening is [generally available
(GA)](https://cloud.google.com/products#product-launch-stages).

You can extract and screen images embedded within supported rich text documents
(PDF, Word, Excel, and PowerPoint). Pricing for image screening is in effect and
converts processed images into tokens based on image size. For more information,
see [Screen images](https://docs.cloud.google.com/model-armor/screen-images),
[Pricing](https://docs.cloud.google.com/model-armor/overview#pricing), and [Token calculation and pricing for
images](https://docs.cloud.google.com/model-armor/screen-images#tokens).

---
## 2026-11-05

### Feature

You can enable or disable the child sexual abuse material (CSAM) filter in
Model Armor templates and floor settings, and configure granular
confidence levels (`High`, `Medium and above`, and `Low and above`).

For more information, see [Model Armor
filters](https://docs.cloud.google.com/model-armor/overview#ma-csam-detection) and [Create and manage
templates](https://docs.cloud.google.com/model-armor/manage-templates#configure-detections).

---
## 2026-11-02

### Feature

Support for template-specific exclusion rules in streaming sanitization
(`StreamSanitizeUserPrompt` and `StreamSanitizeModelResponse`) is available in
[Preview](https://cloud.google.com/products#product-launch-stages). You can use
dictionary and regular expression exclusion rules in buffered mode
(`STREAMING_MODE_BUFFERED`) with partial or full matching, and in real-time mode
(`STREAMING_MODE_REALTIME`) with partial matching, to mitigate false-positive
detections for prompt injection and jailbreak detection and responsible AI
filters.

For more information, see [Exclusion rules in streaming
sanitization](https://docs.cloud.google.com/model-armor/configure-exclusion-rules#exclusion-rules-streaming).

---
## 2026-10-29

### Feature

Model Armor is available in Brazil (`southamerica-east1`). This region
provides data residency compliance for at-rest, in-use, and in-transit data with
[limited feature support](https://docs.cloud.google.com/model-armor/feature-availability-by-region#limited-support).

The `southamerica-east1` region supports the following filters:

* Prompt injection and jailbreak detection
* Responsible AI
* Sensitive Data Protection

For more information, see [Locations](https://docs.cloud.google.com/model-armor/locations),
[Data residency and endpoints](https://docs.cloud.google.com/model-armor/data-residency), and
[Supported features by region](https://docs.cloud.google.com/model-armor/feature-availability-by-region#supported-by-region).

---
## 2026-10-27

### Feature

You can test Model Armor templates in the Google Cloud console by using
custom sample prompts to verify which safety and security filters the prompts
trigger and how Sensitive Data Protection redacts sensitive data. Testing
templates helps you evaluate template behavior and fine-tune filter
configurations. This feature is generally available
([GA](https://cloud.google.com/products#product-launch-stages)).

For more information, see [Test a Model Armor
template](https://docs.cloud.google.com/model-armor/manage-templates#test-ma-template).

---
## 2026-10-26

### Feature

Model Armor enforces the
`constraints/modelarmor.managed.requireTemplateDataResidencyCompliance` managed
Organization Policy Service constraint by default. When you create or update a template,
this constraint prevents you from setting `data_residency_compliant` to `false`
or clearing the **Enforce data residency** option unless an Organization Policy
Administrator disables the constraint. This feature is generally available
([GA](https://cloud.google.com/products#product-launch-stages)). For more
information, see
[Disable the organization policy constraint for data
residency](https://docs.cloud.google.com/model-armor/manage-templates#disable-data-residency-constraint).

---
## 2026-10-21

### Feature

You can use custom organization policies to ensure that all new or updated
Model Armor `Template` resources enforce required filters, like
responsible AI or prompt injection and jailbreak detection. This feature is
generally available ([GA](https://cloud.google.com/products#product-launch-stages)).
For more information, see [Use custom organization
policies](https://docs.cloud.google.com/model-armor/access-control/custom-constraints).

---
## 2026-10-09

### Feature

Model Armor includes enhanced prompt injection and jailbreak
protection for Workspace data. This capability improves detection accuracy and
minimizes false positives when screening Workspace content, such
as emails, documents, and files.

This capability is available on multi-region endpoints in the US (`us`) and EU
(`eu`) for templates and floor setting configured with
[filter version](https://docs.cloud.google.com/model-armor/set-filter-version) `v3` or later, including the
`Stable` and `Latest` aliases.

---
## 2026-09-28

### Feature

Template-specific exclusion rules are available in
[Preview](https://cloud.google.com/products#product-launch-stages). This
feature lets you configure dictionary (word and phrase lists) and regular
expression rules to mitigate false-positive detections for prompt injection and
jailbreak detection and responsible AI filters.

For more information, see [Configure template-specific exclusion
rules](https://docs.cloud.google.com/model-armor/configure-exclusion-rules).

---
## 2026-09-24

### Feature

You can use the following filters in Melbourne (`australia-southeast2`)
with [data residency enforcement enabled](https://docs.cloud.google.com/model-armor/manage-templates#set-data-residency-compliance):

* Prompt injection and jailbreak detection
* Responsible AI

For information about available Model Armor features for each
region, see [Supported features by
region](https://docs.cloud.google.com/model-armor/feature-availability-by-region#supported-by-region).

---
## 2026-09-18

### Feature

Filter version `v4` is available and set as the default for the `Latest` alias.
Filter version `v3` is promoted to the `Stable` alias in all supported regions
except the following:

* In `asia-northeast3`, `v1` remains the `Stable` version.
* In `australia-southeast2`, `v3` becomes the `Stable` version on
  September 25, 2026.

If your templates use the `Stable` alias, they automatically upgrade to `v3`
when `v3` becomes `Stable` in that region.

Filter versions `v1` (except in `asia-northeast3`, and starting
September 25, 2026 in `australia-southeast2`) and `v2` transition to `Legacy`
status and retire on December 17, 2026. If your templates are explicitly
configured with `v1` or `v2` in regions where those versions are in `Legacy`
status, you must migrate them to `v3` or the `Stable` alias before December 17,
2026.

For more information, see [Version release
timeline](https://docs.cloud.google.com/model-armor/set-filter-version#release-timeline) and
[Model Armor filter version
history](https://docs.cloud.google.com/model-armor/version-history#release-history).

---
## 2026-09-04

### Feature

**Clarification: August 5, 2026 release note for Melbourne and Seoul**

In Melbourne (`australia-southeast2`) and Seoul (`asia-northeast3`), only the
Sensitive Data Protection filter is supported when data residency is
enforced. To use other Model Armor features in these regions,
[disable data residency enforcement in the
template](https://docs.cloud.google.com/model-armor/manage-templates#set-data-residency-compliance).

For information about available Model Armor features for each
region, see [Supported features by
region](https://docs.cloud.google.com/model-armor/feature-availability-by-region#supported-by-region).

---
## 2026-09-02

### Feature

Filter version `v3` will be promoted to the `Stable` alias on or before
September 25, 2026. On the same date, filter versions `v1` and `v2` transition
to `Legacy` status and retire on November 29, 2026.

If your templates use the `Stable` alias, they will automatically upgrade to
`v3` when it is promoted. If your templates use explicit version numbers (`v1`
or `v2`), migrate them to `v3` or the `Stable` alias before November 29, 2026.

For more information, see [Set the filter version for a
template](https://docs.cloud.google.com/model-armor/set-filter-version#release-timeline).

---
## 2026-08-27

### Feature

You can disable data residency enforcement for in-use and in-transit data in
Model Armor templates. Disabling data residency enforcement
allows cross-jurisdictional routing to enable Model Armor
features that are otherwise unavailable in [limited-support
regions](https://docs.cloud.google.com/model-armor/feature-availability-by-region#limited-support). Data at
rest remains compliant with data residency requirements.

For more information, see [Set data residency
compliance](https://docs.cloud.google.com/model-armor/manage-templates#set-data-residency-compliance) and
[Data residency and endpoints](https://docs.cloud.google.com/model-armor/data-residency).

---
## 2026-08-25

### Feature

Model Armor supports screening prompts and responses up to
65,536 tokens (262,144 characters) for prompt injection and
jailbreak detection, responsible AI, and child sexual abuse material (CSAM)
filters. Model Armor scans only the first 256 URLs found in prompts
and responses.

For more information, see [Token system limits](https://docs.cloud.google.com/model-armor/quotas#token-limits).

---
## 2026-01-30

### Change

The [prompt injection and jailbreak detection](https://docs.cloud.google.com/model-armor/overview#ma-prompt-injection)
filter for the Mumbai (`asia-south1`) and Singapore (`asia-southeast1`) regions
is upgraded to improve detection accuracy and reduce the rate of false positives.

---
## 2025-09-16

### Feature

Model Armor is integrated with Google Agentspace to provide greater insights and enhanced security of your agent interactions by default. For more information, see [Integration with Google Agentspace](https://cloud.google.com/security-command-center/docs/model-armor-agentspace-integration).

---
## 2025-09-15

### Feature

[Model Armor integration with Google Kubernetes Engine](https://cloud.google.com/security-command-center/docs/model-armor-gke-integration) is available in [General Availability](https://cloud.google.com/products#product-launch-stages).

---
## 2025-09-08

### Feature

The Model Armor monitoring dashboard provides a centralized view to track interactions and violations within your projects. This feature is available in [Preview](https://cloud.google.com/products#product-launch-stages). For more information, see [View the monitoring dashboard](https://cloud.google.com/security-command-center/docs/model-armor-monitoring-dashboard).

---
## 2025-08-04

### Changed

Model Armor supports the `asia-southeast1` location. For information about supported locations, see [Locations for the Model Armor API](https://cloud.google.com/security-command-center/docs/regional-endpoints#locations-model-armor).

---
## 2025-07-29

### Feature

You can use Terraform to manage Model Armor floor settings and templates. This helps reduce manual overhead with Model Armor deployments. For more information, see [Terraform resources for Security Command Center](https://cloud.google.com/security-command-center/docs/terraform#resources).

---
