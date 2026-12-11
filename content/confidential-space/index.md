# Confidential Space

## 2026-11-16

### Announcement

A new Confidential Space image (261100) is available.

---
## 2026-10-28

### Announcement

A new Confidential Space image (261001) is available. This image removes
compromised CA certificates from the OS trust store. See the
[security bulletin](https://docs.cloud.google.com/confidential-computing/confidential-space/docs/security-bulletins#gcp-2026-071)
for more details.

This image also adds support for running workload containers as a non-root user.
Workload authors can require non-root execution with the
`tee.launch_policy.nonroot_container` launch policy, and workload operators can
enable it with the `tee-nonroot-container` metadata variable. For more
information, see
[Non-root container execution](https://docs.cloud.google.com/confidential-computing/confidential-space/docs/create-customize-workloads#non-root-container-execution).

---
## 2026-10-19

### Announcement

A new Confidential Space image (261000) is available.

---
## 2026-10-05

### Announcement

A new Confidential Space image (260900) is available.

---
## 2026-09-15

### Announcement

A new Confidential Space image (260800) is available. Support for Confidential
Space on H100 GPU (`a3-highgpu-1g` machine family) with Intel Trust Authority
(ITA) attestation is
[generally available](https://cloud.google.com/products#product-launch-stages).

---
## 2026-08-10

### Announcement

A new Confidential Space image (260701) is available.

---
## 2026-06-24

### Announcement

Confidential Space image 260600 is available. This image provides support
for graceful shutdown of container workloads on power button events.

---
## 2026-05-20

### Announcement

Confidential Space image 260500 is available. This image introduces support
for [Intel Trust Authority (ITA)](https://docs.trustauthority.intel.com/main/articles/articles/ita/introduction.html)
as an independent attestation verifier service for your workloads. This lets
you verify the identity, the hardware state, and the software state of the
Confidential Space environment directly using Intel's attestation service.

---
## 2026-05-04

### Issue

When running a Confidential Space workload with an NVIDIA H100 GPU attached, you
might see the following error message:

```
failed to get launchspec, make sure you're running inside
a GCE VM: GPU Driver installation is not supported.
```

This is a known issue with the Confidential Space image. To work around the
issue, restart the Confidential VM.

---
## 2026-04-29

### Announcement

A Confidential Space image (260400) is available. Support for Confidential
Space on H100 GPU (a3-highgpu-1g machine family) is
[generally available](https://cloud.google.com/products#product-launch-stages).

---
## 2026-04-03

### Announcement

A Confidential Space image (260400) is available. Support for Confidential
Space on H100 GPU (a3-highgpu-1g machine family) is
[generally available](https://cloud.google.com/products#product-launch-stages).

---
## 2026-03-24

### Announcement

A new Confidential Space image (260300) is available.

---
## 2026-02-20

### Announcement

New Confidential Space images (260100, 260200) are available.

---
## 2025-12-16

### Announcement

A new Confidential Space image (251200) is available.

---
## 2025-10-03

### Announcement

New Confidential Space images (251000 and 251001) are now available.

---
## 2025-09-02

### Changed

A new Confidential Space image (250800) is now available.

---
