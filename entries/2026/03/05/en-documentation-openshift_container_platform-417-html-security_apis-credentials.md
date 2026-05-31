---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_apis/credentialsrequest-cloudcredential-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-security_apis-credentials.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:48



## Overview

The CredentialsRequest resource (`cloudcredential.openshift.io/v1`) is an OpenShift API object that allows cluster components to request cloud provider credentials. It is managed by the Cloud Credential Operator (CCO) and defines what cloud credentials a component needs, where to store them (as a Secret), and supports token-based authentication methods like AWS STS and Azure federated identity.

## Key Concepts

- **CredentialsRequest** is a namespaced custom resource that declares a need for cloud provider credentials
- The **spec** field is required; it contains the desired credential configuration
- **`spec.secretRef`** (required) — points to the Secret where generated credentials will be stored (includes name, namespace, etc.)
- **`spec.providerSpec`** — cloud-provider-specific credential specification (opaque/provider-dependent)
- **`spec.cloudTokenPath`** — path to the mounted ServiceAccount JWT token; defaults to `/var/run/secrets/openshift/serviceaccount/token`. Its presence (combined with fields like `stsIAMRoleARN`) signals CCO to use token-based auth (e.g., AWS STS, Azure federated tokens)
- **`spec.serviceAccountNames`** — lists ServiceAccounts that will use these credentials; used for cloud-side access control setup, not by CCO directly
- **`status.provisioned`** (required, boolean) — `true` once credentials have been initially provisioned
- **`status.lastSyncGeneration`** (required, integer) — tracks which generation was last synced to detect drift
- **`status.conditions`** — standard conditions array with `type`, `status`, `reason`, `message`, and timestamp fields

## Commands and Syntax

**API Group:** `cloudcredential.openshift.io/v1`

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/cloudcredential.openshift.io/v1/credentialsrequests` | GET (list all) |
| `.../namespaces/{namespace}/credentialsrequests` | GET, POST, DELETE (collection) |
| `.../namespaces/{namespace}/credentialsrequests/{name}` | GET, PUT, PATCH, DELETE |
| `.../namespaces/{namespace}/credentialsrequests/{name}/status` | GET, PUT, PATCH |

**Common query parameters for write operations:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict`

## Relationships

- **Cloud Credential Operator (CCO)** — the controller that reconciles CredentialsRequest objects and provisions the actual cloud credentials
- **Secrets** — each CredentialsRequest produces a Secret (referenced by `spec.secretRef`) containing the cloud credentials
- **AWS STS / Azure Federated Identity** — `cloudTokenPath` enables token-based authentication flows instead of long-lived credentials
- **ServiceAccounts** — `serviceAccountNames` connects the credential to the workload identity for cloud IAM configuration
- **`ccoctl`** — the CCO utility tool that can generate credentials and configuration (referenced for Azure federated token file paths)

## Exam-Relevant Points

- CredentialsRequest is the mechanism by which OpenShift components request cloud credentials from the Cloud Credential Operator
- The `spec.secretRef` field is **required** — every CredentialsRequest must specify where to store the generated credentials
- The default `cloudTokenPath` is `/var/run/secrets/openshift/serviceaccount/token`
- `status.provisioned` indicates whether credentials have been successfully created
- The resource is **namespaced** (not cluster-scoped) — note the namespace parameter in all specific endpoints
- Token-based authentication (AWS STS, Azure federated) is indicated by the presence of `cloudTokenPath` combined with provider-specific fields like `stsIAMRoleARN`
- `serviceAccountNames` is informational for cloud IAM setup — CCO itself does not use it

