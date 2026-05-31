---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_apis/security-apis
source: sources/en-documentation-openshift_container_platform-417-html-security_apis-security-ap.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:50

## Overview
This page catalogs the Security APIs available in OpenShift Container Platform 4.17. These APIs govern certificate management, cloud credentials, pod security policy reviews, security context constraints, secrets, service accounts, and range allocations — forming the foundational security primitives for cluster authentication, authorization, and workload isolation.

## Key Concepts

- **CertificateSigningRequest (CSR)** — Kubernetes-native mechanism to obtain x509 certificates asynchronously; used by kubelets for client auth and serving certificates
- **CredentialsRequest** — OpenShift-specific API (`cloudcredential.openshift.io/v1`) for managing cloud provider credentials
- **PodSecurityPolicyReview** — Checks which *service accounts* (not users) can create a given PodTemplateSpec
- **PodSecurityPolicySelfSubjectReview** — Checks if the *current* user/SA tuple can create a PodTemplateSpec
- **PodSecurityPolicySubjectReview** — Checks if a *specific* user/SA tuple can create a PodTemplateSpec
- **RangeAllocation** — Internal API for security group range allocation; **Compatibility level 4** (no stability guarantees)
- **Secret** — Core Kubernetes object holding secret data; total data must be less than `MaxSecretSize` bytes
- **SecurityContextConstraints (SCC)** — OpenShift-specific API governing security context requests for containers; **Compatibility level 1** (most stable). Historically under core K8s API group, now moving to `security.openshift.io`
- **ServiceAccount** — Binds a name, an authenticatable principal, and a set of secrets

## Commands and Syntax

No CLI commands on this page — it is an API reference index. Relevant API groups:

| Resource | API Group |
|----------|-----------|
| CertificateSigningRequest | `certificates.k8s.io/v1` |
| CredentialsRequest | `cloudcredential.openshift.io/v1` |
| PodSecurityPolicy*Review | `security.openshift.io/v1` |
| RangeAllocation | `security.openshift.io/v1` |
| Secret | `v1` (core) |
| SecurityContextConstraints | `security.openshift.io/v1` |
| ServiceAccount | `v1` (core) |

CSR signer names:
- `kubernetes.io/kube-apiserver-client-kubelet` — kubelet client certs
- `kubernetes.io/kubelet-serving` — kubelet serving TLS certs
- `kubernetes.io/kube-apiserver-client` — generic client certs to apiserver

## Relationships

- **SCCs** tie directly to **ServiceAccounts** — pods run under SAs which are granted SCCs
- **PodSecurityPolicy*Review** APIs evaluate whether an SA/user can create pods given active SCCs
- **CertificateSigningRequests** underpin kubelet-to-apiserver TLS authentication (relates to node bootstrapping and cluster certificates)
- **CredentialsRequest** connects to the **Cloud Credential Operator (CCO)** for provisioning cloud IAM credentials
- **Secrets** store credentials referenced by ServiceAccounts, CSRs, and cloud credentials

## Exam-Relevant Points

- **SCC is OpenShift-specific** (not standard Kubernetes); it is the primary mechanism for controlling pod security privileges in OpenShift
- SCC is migrating from core API group to `security.openshift.io` — the core exposure is **deprecated**
- Know the three PodSecurityPolicy review variants: general (which SAs can create), self-subject (can I create), and subject (can specific user/SA create)
- CSRs have three distinct signer names — know what each is used for (kubelet client, kubelet serving, generic client)
- **Compatibility levels matter**: SCC is level 1 (stable 12 months), PodSecurityPolicy reviews are level 2 (stable 9 months), RangeAllocation is level 4 (no guarantees)
- Secret data size is bounded by `MaxSecretSize`
- CredentialsRequest is the OpenShift-specific CRD for cloud credential management (not a Kubernetes built-in)

