---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/cloudcredential-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-cloudcreden.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:04



## Overview

The `CloudCredential` resource (`operator.openshift.io/v1`) configures the Cloud Credential Operator (CCO) to manage `CredentialsRequests` in an OpenShift cluster. It controls how the cluster obtains and manages cloud provider credentials, with support for different credential modes depending on the cloud platform (AWS, Azure, GCP, or others). This is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **CloudCredential** is a cluster-scoped operator configuration resource under the `operator.openshift.io/v1` API group
- **Cloud Credential Operator (CCO)** manages `CredentialsRequests` — it provisions and rotates cloud credentials for other operators/components
- **`credentialsMode`** controls how CCO obtains cloud credentials, with four possible values on AWS/Azure/GCP:
  - `""` (Default) — CCO dynamically probes the root credential's capabilities
  - `"Mint"` — CCO creates new credentials (sub-accounts/service accounts) from root credentials
  - `"Passthrough"` — CCO passes the root credential through to components as-is
  - `"Manual"` — CCO does not manage credentials; an admin or external tool provisions them
- **Non-AWS/Azure/GCP platforms** only support `"Passthrough"` mode — do not set `credentialsMode` on these
- **`managementState`** controls whether the operator actively manages its component
- **`unsupportedConfigOverrides`** is unsupported by Red Hat and blocks cluster upgrades — must be removed before upgrading
- **Log levels**: `Normal`, `Debug`, `Trace`, `TraceAll` — available for both the operator (`operatorLogLevel`) and its operands (`logLevel`)

## Commands and Syntax

```yaml
apiVersion: operator.openshift.io/v1
kind: CloudCredential
metadata:
  name: cluster
spec:
  credentialsMode: "Mint"    # or "", "Passthrough", "Manual"
  logLevel: "Normal"
  operatorLogLevel: "Normal"
  managementState: "Managed"
```

**API Endpoints:**
- `GET /apis/operator.openshift.io/v1/cloudcredentials` — list all CloudCredential objects
- `GET /apis/operator.openshift.io/v1/cloudcredentials/{name}` — read a specific CloudCredential
- `PATCH /apis/operator.openshift.io/v1/cloudcredentials/{name}` — partial update
- `GET /apis/operator.openshift.io/v1/cloudcredentials/{name}/status` — read status

## Relationships

- **CredentialsRequests**: CCO processes these to provision cloud-specific credentials for operators (e.g., the image registry operator needs S3 access on AWS)
- **Cloud Providers (AWS/Azure/GCP)**: The credential mode determines how CCO interacts with the cloud IAM system
- **Manual mode** connects to external credential management tools like **STS (AWS)**, **Workload Identity (GCP)**, or **Managed Identity (Azure)**
- **Cluster installation**: The credentials mode is typically set during install and affects the overall security posture
- Standard operator status patterns (`.status.conditions`, `.status.generations`) are shared across all OpenShift operator APIs

## Exam-Relevant Points

- **Know the four `credentialsMode` values**: Default (`""`), Mint, Passthrough, Manual — and when to use each
- **Default mode** dynamically probes credentials — only on supported clouds (AWS/Azure/GCP)
- **Non-AWS/Azure/GCP platforms only support Passthrough** — setting other modes is invalid
- **Manual mode** is required for short-lived token approaches (STS, Workload Identity) and means CCO does not manage credentials itself
- **`unsupportedConfigOverrides` blocks cluster upgrades** — must be removed before upgrading
- The resource is **cluster-scoped** (not namespaced) and typically named `cluster`
- **Compatibility Level 1** = stable API guaranteed for 12 months or 3 minor releases

