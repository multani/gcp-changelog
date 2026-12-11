# Google Cloud Marketplace Partners

## 2026-11-08

### Feature

You can now create reseller private offer plans to amend existing public orders
and existing private offers created through the [private offer flow](https://docs.cloud.google.com/marketplace/docs/partners/offers).

For more information, see
[reseller private offer plans](https://docs.cloud.google.com/marketplace/docs/partners/resell/reseller-private-offer-plans).

---
## 2026-07-30

### Change

We've added the `city` field to Customer Insights reports and Detailed
Disbursements reports.

For more information, see
[Customer Insights report fields](https://docs.cloud.google.com/marketplace/docs/partners/reports/report-customer-insight#report_fields)
and
[Detailed Disbursements report fields](https://docs.cloud.google.com/marketplace/docs/partners/reports/report-detailed-disbursement#report_fields).

---
## 2026-07-24

### Feature

You can now use the Cloud Commerce Producer API to programmatically create,
manage, and publish private offers. The API lets you automate your
private offer workflows, including configuring custom pricing models,
attaching EULA or SOW documents, and determining which active offer to amend.

For more information, see
[Create and manage private offers using the API](https://docs.cloud.google.com/marketplace/docs/partners/offers/commerce-producer-api)
and
[Determine which offer to amend](https://docs.cloud.google.com/marketplace/docs/partners/offers/commerce-producer-api#determine-which-offer-to-amend).

---
## 2026-05-27

### Change

We've reduced the processing and delivery delay for Google Cloud Marketplace
partner reports from 2 days (D+2) to 1 day (D+1), accelerating by one day the
delivery of the
[Customer Insights reports](https://docs.cloud.google.com/marketplace/docs/partners/reports/report-customer-insight)
to Cloud Marketplace partners.

For information about processing times, see
[Customer Insights report frequency](https://docs.cloud.google.com/marketplace/docs/partners/reports/report-customer-insight#report_frequency)

---
## 2025-12-04

### Feature

You can now offer Terraform Kubernetes apps through Google Cloud Marketplace
with usage-based pricing, in which customers pay for your app based on their
usage of Google Kubernetes Engine resources, such as vCPUs, GPUs, TPUs, or memory. To set up
usage-based pricing for your Terraform Kubernetes apps, see
[Pricing models for Terraform Kubernetes apps](https://docs.cloud.google.com/marketplace/docs/partners/terraform-kubernetes#pricing).
For information about how pricing works for Google Kubernetes Engine resources, see
[Google Kubernetes Engine pricing](https://cloud.google.com/kubernetes-engine/pricing?e=13802955).

---
## 2025-11-06

### Changed

You can now offer Terraform Kubernetes apps through Google Cloud Marketplace with
usage-based pricing, in which customers pay for your app based on measurements
that you choose, called *metrics*, such as the number of containers or storage
time. For more information, see
[Pricing models for Terraform Kubernetes apps](https://docs.cloud.google.com/marketplace/docs/partners/terraform-kubernetes#pricing).

---
## 2025-10-06

### Changed

We've updated the Cloud Commerce Procurement API's `GET Account` resource to
provide the reseller parent Cloud Billing account ID for transactions
associated with resold Cloud Billing accounts. For transactions on
direct Cloud Billing accounts, no value is returned for the reseller
parent Cloud Billing account id. For details, see the
[Cloud Commerce Procurement API documentation](https://docs.cloud.google.com/marketplace/docs/partners/commerce-procurement-api/reference/rest/v1/providers.accounts/get).

---
## 2025-07-17

### Feature

The [Detailed Disbursements](https://cloud.google.com/marketplace/docs/partners/reports/report-detailed-disbursement) and [Customer Incremental Insights](https://cloud.google.com/marketplace/docs/partners/reports/report-customer-insight#turn-on-customer-incremental-insights) ISV reports are now available in BigQuery. These reports leverage BigQuery's [out-of-the-box connectors](https://cloud.google.com/integration-connectors/docs/connectors/bigquery/configure) to aggregate your Google Cloud Marketplace data with other data sources for your analysis, reporting, and data visualization needs.

[Learn how to enable these new reports from the Producer Portal](https://cloud.google.com/marketplace/docs/partners/reports/set-up-reports).

---
