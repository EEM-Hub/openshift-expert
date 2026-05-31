---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_apis/certificatesigningrequest-certificates-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-security_apis-certificate.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:48



## Overview

The CertificateSigningRequest (CSR) API (`certificates.k8s.io/v1`) provides a mechanism for requesting x509 certificates within an OpenShift/Kubernetes cluster. Clients submit a certificate signing request, which is then asynchronously approved (or denied) and issued by a signer. This is the primary way kubelets obtain client and serving certificates.

## Key Concepts

- **CertificateSigningRequest** is a cluster-scoped API object (not namespaced) of type `object` with a required `spec` field
- **Asynchronous workflow**: CSRs are submitted, then separately approved/denied, then signed — three distinct steps
- **signerName** (required): A qualified name identifying which signer should process the request
- **Three well-known Kubernetes signers**:
  - `kubernetes.io/kube-apiserver-client` — client certs for authenticating to kube-apiserver; **never auto-approved**
  - `kubernetes.io/kube-apiserver-client-kubelet` — client certs for kubelet-to-apiserver auth; **can be auto-approved** by `csrapproving` controller
  - `kubernetes.io/kubelet-serving` — serving certs for kubelet TLS endpoints; **never auto-approved**
- **request** (required): PEM-encoded "CERTIFICATE REQUEST" block (base64-encoded when serialized as JSON/YAML)
- **expirationSeconds**: Requested validity duration; minimum 600 seconds (10 minutes); signer may override
- **Status conditions**: `Approved`, `Denied`, `Failed` — mutually exclusive (Approved/Denied), immutable once added
- **certificate** field in status: Populated by signer after approval; PEM-encoded, immutable once set
- **User metadata** (`username`, `groups`, `uid`, `extra`): Populated by API server on creation, immutable

## Commands and Syntax

**API Group**: `certificates.k8s.io/v1`

**Base endpoint**: `/apis/certificates.k8s.io/v1/certificatesigningrequests`

| Subresource | Path | Purpose |
|---|---|---|
| main | `…/certificatesigningrequests/{name}` | CRUD on the CSR object |
| status | `…/certificatesigningrequests/{name}/status` | Read/update issued certificate and conditions |
| approval | `…/certificatesigningrequests/{name}/approval` | Approve or deny the CSR |

**Supported operations**: GET, POST, PUT, PATCH, DELETE (+ collection DELETE and watch)

**Key parameters**:
- `dryRun=All` — validate without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fail on unknown/duplicate fields)
- `spec.signerName=NAME` fieldSelector for list/watch filtering

## Relationships

- **Kubelet authentication**: Kubelets use CSRs to bootstrap and rotate their client and serving certificates
- **kube-controller-manager**: The `csrapproving` controller handles auto-approval; the `csrsigning` controller issues certificates
- **RBAC**: Approving/denying CSRs requires permission on the `approval` subresource; creating CSRs requires permission on the main resource
- **Custom signers**: Non-Kubernetes signers can be used via custom `signerName` values, defining their own trust distribution, allowed subjects, extensions, key usages, and expiration policies
- **TLS infrastructure**: Underpins cluster TLS — node-to-API-server communication and kubelet serving endpoints

## Exam-Relevant Points

- Know the three well-known signer names and which can be auto-approved (only `kube-apiserver-client-kubelet`)
- CSR approval and certificate issuance are **separate steps** handled via **separate subresources** (`/approval` and `/status`)
- `Approved` and `Denied` conditions are **mutually exclusive** and **cannot be removed** once added
- The `request` field must be a PEM-encoded CERTIFICATE REQUEST; the `certificate` field is PEM-encoded CERTIFICATE(s)
- Minimum `expirationSeconds` is **600** (10 minutes)
- User identity fields (`username`, `groups`, `uid`, `extra`) are set by the API server and are **immutable**
- The `certificate` field is set via the `/status` subresource and is **immutable** once populated
- CSRs are **cluster-scoped** — no namespace required

