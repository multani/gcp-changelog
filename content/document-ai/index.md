# Document AI

## 2026-11-30

### Feature

Custom extractor offers configurable processor options for grounding in
[Preview](https://cloud.google.com/products/#product-launch-stages).

This feature lets you adjust between hard grounding, which requires an exact
match with OCR text, and OCR relaxed grounding, which allows minor discrepancies
between LLM output and OCR text.

For more information, see [Configurable processor
grounding](https://docs.cloud.google.com/document-ai/docs/ce-grounding).

---
## 2026-11-19

### Feature

[Layout parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) model
`pretrained-layout-parser-v3.5-2026-07-09` powered by Gemini 3.5 Flash
LLM is available in [General
Availability](https://cloud.google.com/products/#product-launch-stages).

This model provides hierarchy and heading detection, table and chart parsing,
and uses multimodal visual and spatial understanding to determine reading order
across multicolumn documents with magazine and newsletter style layouts. v3.5
uses Gemini 3.5 Flash to achieve high throughput and low end-to-end
response times suitable for batch processing and online document workflows.

### Feature

[Custom extractor](https://docs.cloud.google.com/document-ai/docs/ce-with-genai) model
`pretrained-foundation-model-v3.1-lite-2026-10-08` powered by Gemini 3.1
Flash Lite LLM is available in [General
Availability](https://cloud.google.com/products/#product-launch-stages).

This processor version doesn't support fine-tuning.

For more information about available models, see [Custom extractor model
versions](https://docs.cloud.google.com/document-ai/docs/ce-with-genai#models).

---
## 2026-09-21

### Feature

[Custom extractor](https://docs.cloud.google.com/document-ai/docs/ce-with-genai) model
`pretrained-foundation-model-v3.1-lite-2026-07-15` powered by Gemini 3.1
Flash Lite LLM is available in [Preview](https://cloud.google.com/products/#product-launch-stages).

This processor version supports fine-tuning and is serving multi-region locations
in the US and EU.

CMEK is not fully supported in all regions, support requires being allowlisted.
Contact your Google Cloud account team for more information.

For more information about available models, see the [custom
extractor](https://docs.cloud.google.com/document-ai/docs/custom-based-extraction) page.

### Feature

[Gemini layout parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) model
`pretrained-layout-parser-v3.1-lite-2026-08-11`is in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-07-17

### Feature

[Custom extractor](https://docs.cloud.google.com/document-ai/docs/ce-with-genai) model
`pretrained-foundation-model-v3.5-2026-05-26` powered by Gemini 3.5
Flash LLM is available in [Preview](https://cloud.google.com/products/#product-launch-stages).

This processor version has ML processing capabilities in the US and EU.

For more information about available models, see the [custom
extractor](https://docs.cloud.google.com/document-ai/docs/custom-based-extraction) page.

---
## 2026-06-04

### Feature

Custom extractor offers document validation and correction in [Preview](https://cloud.google.com/products/#product-launch-stages).

This feature allows you to enhance extraction accuracy with validation rules
and document data using Common Expression Language (CEL) dialect.

For more information, see [CEL dialect for document
validation](https://docs.cloud.google.com/document-ai/docs/ce-common-expression-validation.md).

---
## 2026-05-27

### Feature

[Layout parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) image and
table annotations is in [General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).

Layout parser can identify if there are images or tables in parsed documents.
When found, images and tables are annotated as a descriptive block of text with
the information depicted in the image and table.

---
## 2026-03-31

### Feature

Upgrading fine tuned [custom extractor](https://docs.cloud.google.com/document-ai/docs/ce-with-genai) processors
is now available in [Preview](https://cloud.google.com/products/#product-launch-stages).

The feature allows you to fine tune a new processor version with a newer base
version, while keeping the configurations of the previously fine-tuned processor
version selected. This is available through the UI in the **Deploy & use** tab
in the console.

This is currently supported for upgrading `pretrained-foundation-model-v1.4-2025-02-05`
to `pretrained-foundation-model-v1.5-2025-05-05`.

For more information, see [training overview](https://docs.cloud.google.com/document-ai/docs/training-overview#upgrade-ui).

---
## 2026-03-27

### Feature

[Custom splitter](https://docs.cloud.google.com/document-ai/docs/custom-splitter) model
`pretrained-splitter-v1.5-2025-07-14` is available in
[General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-03-23

### Feature

[Custom classifier](https://docs.cloud.google.com/document-ai/docs/custom-classifier) models
`pretrained-classifier-v1.6-2026-03-09` and `pretrained-classifier-v1.6-pro-2026-03-09`
are available in [Preivew](https://cloud.google.com/products/#product-launch-stages).

### Feature

[Custom splitter](https://docs.cloud.google.com/document-ai/docs/custom-splitter) models
`pretrained-splitter-v1.6-2026-03-09` and `pretrained-splitter-v1.6-pro-2026-03-09`
are available in [Preview](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-03-13

### Feature

[Custom splitter](https://docs.cloud.google.com/document-ai/docs/custom-splitter) model
`pretrained-splitter-v1.5-2025-07-14` is available in
[General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).

---
## 2026-03-03

### Feature

Custom classifier model `pretrained-classifier-v1.5-2025-08-05`
is available as [General Availability (GA)](https://cloud.google.com/products/#product-launch-stages).

For more information about available models, see the [custom classifier](https://docs.cloud.google.com/document-ai/docs/custom-classifier) page.

---
## 2026-02-17

### Deprecated

Document AI legacy processors will be discontinued on **June 30, 2026**. To preempt
the risk of service failure while using legacy processors, we recommend transitioning to
more stable, higher-quality processors.

The affected versions are:

| Type | Version |
| --- | --- |
| Identity parsers | `pretrained-us-passport-v1.0-2021-06-14`  `pretrained-fr-driver-license-v1.0-2021-06-14` |
| Tax and finance parsers | `pretrained-1099misc-v1.1-2021-12-10`  `pretrained-1099nec-v1.0-2021-08-11`  `pretrained-1099r-v2.0-2022-07-25`  `pretrained-1099int-v1.1-2021-12-10`  `pretrained-ssa1099-v1.0-2021-08-09`  `pretrained-1099g-v1.0-2021-05-27`  `pretrained-1099g-v1.1-2021-12-10`  `pretrained-1120-v3.0-2022-04-26`  `pretrained-w9-v1.0-2020-09-25`  `pretrained-w9-v1.1-2021-12-10`  `pretrained-w9-v1.2-2022-01-27`  `pretrained-w9-v2.0-2022-06-23` |
| Mortage and banking parsers | `pretrained-mortgage-statement-v1.0-2021-10-17` |
| Procurement | `pretrained-utility-v1.1-2021-04-09`  `pretrained-utility-v1.2-2022-12-15` |
| Splitting | `pretrained-procurement-splitter-v1.1-2021-04-09`  `pretrained-procurement-splitter-v1.2-2022-08-19`  `pretrained-lending-document-split-v1.0-2021-12-08`  `pretrained-lending-document-split-v2.0-2021-12-09` |
| Summary | `pretrained-foundation-model-v1.0-2023-08-22` |

To ensure uninterrupted service and benefit from improved extraction quality,
we recommend you migrate to the following later versions before **June 30, 2026**:

* **Enterprise Document OCR:** Migrate to [`pretrained-ocr-v2.1-2024-08-07`](https://docs.cloud.google.com/document-ai/docs/processors-list#processor_doc-ocr).
* **Expense parser:** Migrate to [`pretrained-expense-v1.3.2-2024-09-11`](https://docs.cloud.google.com/document-ai/docs/processors-list#processor_expense-parser).
* **Custom classifier:** Migrate to [`pretrained-classifier-v1.5-2025-08-05`](https://docs.cloud.google.com/document-ai/docs/processors-list#processor_CUSTOM_CLASSIFICATION_PROCESSOR).
* **Custom splitter:** Migrate to [`pretrained-splitter-v1.5-2025-07-14`](https://docs.cloud.google.com/document-ai/docs/processors-list#processor_CUSTOM_SPLITTING_PROCESSOR).
* **Invoice parser:** Migrate to [`pretrained-invoice-v2.0-2023-12-06`](https://docs.cloud.google.com/document-ai/docs/processors-list#processor_invoice-processor).
* **Pay slip parser:** Migrate to [`pretrained-paystub-v3.0-2023-12-06`](https://docs.cloud.google.com/document-ai/docs/processors-list#processor_pay-slip-parser).
* **Bank statement parser:** Migrate to [`pretrained-bankstatement-v5.0-2023-12-06`](https://docs.cloud.google.com/document-ai/docs/processors-list#processor_bank-statement-parser).

To learn more about the migration process, refer to [Manage processor versions](https://docs.cloud.google.com/document-ai/docs/manage-processor-versions).

If you have any questions or require assistance, contact us at [Google Cloud support](https://docs.cloud.google.com/support-hub).

---
## 2026-02-16

### Feature

The [layout parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) web interface is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

It supports a document view display for processed PDF files and supports
visualizing the document's parsed JSON, block layout, and
image or table annotation data in a user-friendly interface. Bounding box support
only exists for version processor `pretrained-layout-parser-v1.0-2024-06-03`.

It also supports modifying the input layout config to allow
for configuring the table and image annotation feature directly from the interface.

---
## 2026-02-09

### Feature

[Layout parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) model
`pretrained-layout-parser-v1.6-2026-01-13` powered by Gemini 3
Flash LLM is available in [Preview](https://cloud.google.com/products/#product-launch-stages).

This processor version has ML processing capabilities in the US and EU.

**Note:** This processor version uses the Vertex AI
Gemini global endpoint and is not compliant with Data Residency (DMZ)
standards. For example, requests in US and EU endpoints might route to anywhere
globally.

For more information about available models, see the [custom
extractor](https://docs.cloud.google.com/document-ai/docs/custom-based-extraction) page.

---
## 2026-01-27

### Feature

[Layout parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) model
`pretrained-layout-parser-v1.6-pro-2025-12-01` powered by Gemini 3 Pro
LLM is available in [Preview](https://cloud.google.com/products/#product-launch-stages).

This processor version has ML processing capabilities in the US and EU.

**Note:** This processor version uses the Vertex AI
Gemini global endpoint and is not compliant with Data Residency (DMZ)
standards. For example, requests in US and EU endpoints might route to anywhere
globally.

For more information about available models, see the [layout
parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) page.

### Feature

[Custom extractor](https://docs.cloud.google.com/document-ai/docs/ce-with-genai) model
`pretrained-foundation-model-v1.6-2026-01-13` powered by Gemini 3
Flash LLM is available in [Preview](https://cloud.google.com/products/#product-launch-stages).

This processor version has ML processing capabilities in the US and EU.

**Note:** This processor version uses the Vertex AI
Gemini global endpoint and is not compliant with Data Residency (DMZ)
standards. For example, requests in US and EU endpoints might route to anywhere
globally.

For more information about available models, see the [custom
extractor](https://docs.cloud.google.com/document-ai/docs/custom-based-extraction) page.

### Feature

[Custom extractor](https://docs.cloud.google.com/document-ai/docs/ce-with-genai) model
`pretrained-foundation-model-v1.6-pro-2025-12-01` powered by Gemini 3 Pro
LLM is available in [Preview](https://cloud.google.com/products/#product-launch-stages).

This processor version has ML processing capabilities in the US and EU.

**Note:** This processor version uses the Vertex AI
Gemini global endpoint and is not compliant with Data Residency (DMZ)
standards. For example, requests in US and EU endpoints might route to anywhere
globally.

For more information about available models, see the [custom
extractor](https://docs.cloud.google.com/document-ai/docs/ce-with-genai) page.

---
## 2026-01-12

### Feature

Document AI is introducing document-level prompting for custom document
processors. This feature allows you to provide an overall description of the
document to inject deep business knowledge into the model, leading to improved
extraction quality.

Document-level prompting offers improved accuracy by giving the model necessary
context for extraction at the document level. This allows for easily supplied
general information, such as geographical limitations (for example, *all the
address fields are located in the USA*), to guide the model.

For more details, refer to the documentation on custom extractor mechanisms
and [document-level prompting](https://docs.cloud.google.com/document-ai/docs/ce-mechanisms#document-level-prompts).

---
## 2025-12-15

### Feature

A monitoring dashboard web interface is available in
[Preview](https://cloud.google.com/products/#product-launch-stages) to monitor at the
project and processor level.

You can monitor a number of metrics, such as number of successfully processed
pages and sync processing latency, across fields like `location`, `processor_type`,
and `processor_id` over time.

For more information, see [monitoring
dashboard](https://docs.cloud.google.com/document-ai/docs/evaluate#monitoring_dashboard).

---
## 2025-11-12

### Feature

Automated schema extraction for custom extractor processors is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

This feature allows you to automatically extract a document schema from a test
document you supply. Then, you can approve or decline the schema and
edit it manually. This saves time and effort when defining the document schema
for your custom processor and allows you to focus on refining the schema.

When creating a custom extractor processor, find the **Generate from document**
option in the **Get started** tab of the Google Cloud console.

---
## 2025-11-07

### Feature

[Gemini layout parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) is in
[Preview](https://cloud.google.com/products/#product-launch-stages).
The Gemini layout parser gives better layout quality on table recognition,
reading order and text recognition on PDF files. You can enable the feature by
default by selecting layout parser processor version
`pretrained-layout-parser-v1.4-2024-08-25`, `pretrained-layout-parser-v1.5-2025-08-25`
or `pretrained-layout-parser-v1.5-pro-2025-08-25` for your processor.

---
## 2025-11-04

### Feature

Layout parser support for DOCX, PPTX, XLSX, and XLSM file types in Document AI
is in General Availability [(GA)](https://cloud.google.com/products/#product-launch-stages).
It makes content like paragraphs, tables, lists, and structural elements like
headings, page headers, and footers easily accessible. It also creates context-aware
chunks that facilitate information retrieval in a range of generative AI and
discovery applications.

For more information, see [Process documents with Layout
Parser](https://cloud.google.com/document-ai/docs/layout-parse-chunk).

---
## 2025-10-31

### Feature

[Custom splitter](https://docs.cloud.google.com/document-ai/docs/custom-splitter) model
`pretrained-splitter-v1.5-2025-07-14` with zero-shot splitting, classification
and confidence scores is available as Release Candidate
([Preview](https://cloud.google.com/products/#product-launch-stages)).

---
## 2025-10-27

### Feature

Automated schema extraction for custom extractor processors is in
[Preview](https://cloud.google.com/products/#product-launch-stages).

This feature allows you to automatically extract a document schema from a test
document you supply. Then, you can approve or decline the schema and
edit it manually. This saves time and effort when defining the document schema
for your custom processor and allows you to focus on refining the schema.

When creating a custom extractor processor, find the **Generate from document**
option in the **Get started** tab of the Google Cloud console.

---
## 2025-10-17

### Feature

[Layout parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) lets you parse images and
tables as annotations in [Preview](https://cloud.google.com/products/#product-launch-stages).

Layout parser can identify if there are images or tables in parsed documents.
When found, images and tables are annotated as a descriptive block of text with
the information depicted in the image and table.

---
## 2025-10-06

### Announcement

Capacity reservation is available for Document AI in
[preview](https://cloud.google.com/products/#product-launch-stages). This lets you
grant capacity to selected processors and maintain a steady real-time, high-volume
processing flow for document processing requests.

For the necessary steps, read [make a capacity reservation
request](https://cloud.google.com/document-ai/quotas#capacity-reservation).

### Feature

[Custom extractor](https://docs.cloud.google.com/document-ai/docs/ce-with-genai) model
`pretrained-foundation-model-v1.5.1-2025-08-07` with improved adaptive few-shot
learning is available as Release Candidate
([Preview](https://cloud.google.com/products/#product-launch-stages)).

---
## 2025-09-26

### Announcement

Capacity reservation is available for Document AI in
[preview](https://cloud.google.com/products/#product-launch-stages). This lets you
grant capacity to selected processors and maintain a steady real-time, high-volume
processing flow for document processing requests.

For the necessary steps, read [make a capacity reservation
request](https://cloud.google.com/document-ai/quotas#capacity-reservation).

---
## 2025-09-23

### Feature

[Custom classifier](https://cloud.google.com/document-ai/docs/custom-classifier)
model [`pretrained-classifier-v1.5-2025-08-05`](https://cloud.google.com/document-ai/docs/custom-classifier#models)
powered by Gemini 2.5 Flash is in [Preview](https://cloud.google.com/products/#product-launch-stages). It has ML processing available for US and EU regions, a
maximum page limit of [30](https://cloud.google.com/document-ai/limits#classification_processors) pages,
and processing requests of [120](https://cloud.google.com/document-ai/quotas#service_tiers) pages per minute.

Unlike the prior custom classifier, which used classical
machine learning, this version features a new platform. It accommodates:

* High accuracy immediately, based on the document classes you define.
* Few-shot learning to further improve accuracy.
* Use of descriptions when labeling for more context and insight for document classes.
* More accurate results with the same training dataset on the fine-tuned generative AI model, compared to the trained version.
* Autolabeling documents for fine-tuning and evaluation.
* Generative AI to fine-tune and heighten accuracy.

For more information on processor versions, see [Managing processor
versions](https://cloud.google.com/document-ai/docs/manage-processor-versions).

---
## 2025-09-10

### Deprecated

Custom Extractor version [`pretrained-foundation-model-v1.4-2025-02-05`](https://cloud.google.com/document-ai/docs/processors-list#processor_cde) will no longer be accessible on **February 5, 2026**.

To avoid service disruptions, migrate to a later version such as
`pretrained-foundation-model-v1.5-2025-05-05` or `pretrained-foundation-model-v1.5-pro-2025-06-20`.
To learn more about the migration process, refer to our [Manage processor
versions](https://cloud.google.com/document-ai/docs/manage-processor-versions) documentation.

---
## 2025-09-09

### Announcement

Document AI supports [two service tiers](https://cloud.google.com/document-ai/quotas#service_tiers)
and associated quotas: provisioned and best effort tiers.

The base is **provisioned tier** quota, which provides 120 pages per minute for
Gemini 2.0 and 2.5 Flash LLM and 30 pages per minute for Gemini
2.5 Pro LLM.

If you require more volume, **best effort tier** quota provides 120 pages per
minute for Gemini 2.0 2.5 Flash and 60 pages per minute for
Gemini 2.5 Pro, and is only used once the provisioned quota has been
exhausted. This applies to quotas `BestEffortOnlineProcessDocumentPagesPerMinutePerProjectUS`,
and `EU`, and `best_effort_online_process_document_pages_us` and `eu` in the console.

Best effort can get up to 240 pages per minute for [custom data extractor
models](https://cloud.google.com/document-ai/docs/ce-with-genai)
v1.4 and v1.5 with a quota increase request (QIR). You can make a QIR by
contacting your sales team representative.

There is no service level agreement [(SLA)](https://cloud.google.com/document-ai/sla)
for best effort tier.

---
## 2025-09-03

### Feature

Custom extractor model `pretrained-foundation-model-v1.5-pro-2025-06-20` is
available as General Availability ([GA](https://cloud.google.com/products/#product-launch-stages)).

For more information about available models, see the [custom
extractor](https://cloud.google.com/document-ai/docs/ce-with-genai) page.

---
## 2025-08-29

### Feature

Derived entity and signature detection are now supported in [Custom
Extractor](https://cloud.google.com/document-ai/docs/ce-with-genai) models `pretrained-foundation-model-v1.4-2025-02-05`
as General Availability [(GA)](https://cloud.google.com/products/#product-launch-stages)
and `pretrained-foundation-model-v1.5-2025-05-05`, as well as `pretrained-foundation-model-v1.5-pro-2025-06-20`
as Preview.

Signature detection lets you identify handwritten signatures by using visual
cues in the document. Derived entity detection lets you deduce entities by
inference without requiring the value to be explicitly present in the text. You
can use this feature to deduce the country in an address, counting items in a
table, or detecting if an ID is fake.

These can be enabled in the console when creating labels or by using the
[`DocumentSchema.EntityType`](https://cloud.google.com/document-ai/docs/reference/rpc/google.cloud.documentai.v1#entitytype)
resource in the API.

For more information, read [Custom extractor with derived
fields](https://cloud.google.com/document-ai/docs/ce-derived-signature) and [choose label
attributes](https://cloud.google.com/document-ai/docs/create-dataset#choose_label_attributes).

---
## 2025-07-22

### Feature

[Custom extractor](https://cloud.google.com/document-ai/docs/ce-with-genai) model [`pretrained-foundation-model-v1.5-pro-2025-06-20`](https://cloud.google.com/document-ai/docs/processors-list#processor_cde) powered by Gemini 2.5 Pro is in [Public Preview](https://cloud.google.com/products/#product-launch-stages). It has ML processing available for US and EU regions, and 30 page per minute processing requests.

For more information, see [Managing processor versions](https://cloud.google.com/document-ai/docs/manage-processor-versions#import).

---
## 2025-07-04

### Feature

Document AI now supports [Identity and Access Management](https://cloud.google.com/iam/docs/overview) (IAM) deny policies. These policies allow you to define deny rules that prevent certain principals from using certain permissions to access Google Cloud resources, regardless of the roles they're granted.

For more information, read [Deny policy](https://cloud.google.com/iam/docs/deny-overview) overview and [Document AI security and compliance](https://cloud.google.com/document-ai/docs/security).

### Feature

Document AI [VPC service controls](https://cloud.google.com/vpc-service-controls/docs/overview) (VPC-SC) integration now supports identity groups.

For more information on setting up VPC-SC identity groups, read [Configure identity groups and third-party identities in ingress and egress rules](https://cloud.google.com/vpc-service-controls/docs/configure-identity-groups).

---
## 2025-07-03

### Feature

The Document AI CDE processor now supports merging the child entities of nested entities that extend across several pages. This is supported in custom extractor model [`pretrained-foundation-model-v1.5-2025-05-05`](https://cloud.google.com/document-ai/docs/processors-list#processor_cde).

This change is automatically present in existing and newly created processors.

For customers with existing v1.5 processors to make use of this feature, you must relabel the nested entities in different pages.

To learn more about the labeling process, refer to our [Label documents](https://cloud.google.com/document-ai/docs/label-documents) documentation.

---
## 2025-06-30

### Feature

[Custom Extractor](https://cloud.google.com/document-ai/docs/ce-with-genai) model [`pretrained-foundation-model-v1.5-2025-05-05`](https://cloud.google.com/document-ai/docs/processors-list#processor_cde) is in General Availability ([GA](https://cloud.google.com/products/#product-launch-stages)) and has fine-tuning available for the US and EU.

From version v1.4 and later, we will use a new quota for online processing called [`Number of online process document pages per minute per processor type and model version`](https://cloud.google.com/document-ai/quotas#quotas_list). This quota will be enforced at a per-page and per-foundation model level. There will be no change to the batch processing quota.

These can be enabled in the console when creating labels and by using the [`DocumentSchema.EntityType`](https://cloud.google.com/document-ai/docs/reference/rpc/google.cloud.documentai.v1#entitytype).

For more information, read [Managing processor versions](https://cloud.google.com/document-ai/docs/manage-processor-versions#import).

---
## 2025-06-19

### Feature

We've increased the maximum file size for [online processing](https://cloud.google.com/document-ai/docs/reference/rest/v1/projects.locations.processors/process) requests from 20 MB to 40 MB. This applies to all types of processors.

For more information, see the Document AI [limits](https://cloud.google.com/document-ai/limits#content_limits) page.

---
