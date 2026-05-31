---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_and_compliance/cert-manager-operator-for-red-hat-openshift
source: sources/en-documentation-openshift_container_platform-417-html-security_and_compliance-c.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:44

## Overview
The cert-manager Operator for Red Hat OpenShift is a cluster-wide service that provides application certificate lifecycle management. It integrates with external certificate authorities to provision, renew, and retire TLS certificates automatically. Built on the upstream cert-manager project, it introduces certificate authorities and certificates as Kubernetes API resource types, enabling developers to self-serve certificates within OpenShift clusters.

## Key Concepts
- **Cluster-wide service** — cert-manager Operator operates at the cluster scope, not per-namespace
- **Do NOT mix community and Red Hat cert-manager operators** — never run both simultaneously, and never install the Red Hat operator in multiple namespaces
- **Issuer types supported**: ACME, CA, Self-signed, Vault, Venafi, Nokia NetGuard Certificate Manager (NCM), Google Cloud Certificate Authority Service (Google CAS)
  - ACME, CA, Self-signed, Vault are **fully tested**
  - Venafi, NCM, Google CAS are **partially tested**
- **Two certificate request methods**:
  1. `CertificateRequest` object — requires admin approval/denial before certificate is issued
  2. `Certificate` object — developer creates it with a valid `issuerRef` and gets certificate from the referenced Secret automatically
- **FIPS compliance** — supported from version 1.14.0+; uses RHEL cryptographic libraries on x86_64, ppc64le, s390X; requires cluster installed in FIPS mode
- **Istio-CSR integration** — Technology Preview in 1.15.1, Generally Available in 1.18.0; enables cert-manager to issue/sign/renew certificates for mTLS in OpenShift Service Mesh / Istio
- **Disconnected environment support** — verified from 1.16.0; validated with ACME (private/self-hosted), CA, Self-signed, and Vault issuers
- **NetworkPolicy hardening** — available from 1.18.0; disabled by default, must be explicitly enabled in the `CertManager` CR
- **Read-only root filesystem** — from 1.18.0, `readOnlyRootFilesystem` is `true` by default for all operator containers
- **Replica count configuration** — from 1.18.0, override default replicas for controller, webhook, and cainjector via `overrideReplicas` in the `CertManager` CR
- **Streaming Lists / WatchListClient** — from 1.16.0, reduces API server load and optimizes memory on OCP 4.14+
- **Metrics** — webhook and cainjector expose Prometheus metrics on port 9402 via `/metrics` (from 1.16.0)
- **ubi9-minimal base images** — used from 1.18.1

## Commands and Syntax
No direct CLI commands are documented on this page. Key configuration is done through Custom Resources:

```yaml
# CertManager CR fields (examples from release notes)
spec:
  overrideReplicas:       # Configure HA for controller, webhook, cainjector (1.18.0+)
  controllerConfig:
    overrideArgs:
      - --acme-http01-solver-resource-limits-cpu=...
      - --acme-http01-solver-resource-limits-memory=...
      - --acme-http01-solver-resource-request-cpu=...
      - --acme-http01-solver-resource-request-memory=...
```

Certificate request methods:
```yaml
# Method 1: CertificateRequest (requires admin approval)
apiVersion: cert-manager.io/v1
kind: CertificateRequest
spec:
  issuerRef: ...   # points to a configured Issuer/ClusterIssuer

# Method 2: Certificate (automatic)
apiVersion: cert-manager.io/v1
kind: Certificate
spec:
  issuerRef: ...   # points to a configured Issuer/ClusterIssuer
  secretName: ...  # Secret where the cert will be stored
```

## Relationships
- **OpenShift Service Mesh / Istio** — Istio-CSR integration enables cert-manager to manage mTLS certificates
- **Prometheus / OpenShift Monitoring** — cert-manager operands expose metrics; enable user workload monitoring to collect them
- **Vault / Venafi / ACME / Google CAS** — external CA integrations for certificate issuance
- **NetworkPolicy** — cert-manager can create predefined NetworkPolicy resources for its components
- **Disconnected environments** — works with oc-mirror plugin for image mirroring
- **FIPS mode** — ties into cluster-level FIPS installation configuration
- **RBAC** — operator requires specific permissions (e.g., `serviceaccounts/token` create for the `cert-manager-tokenrequest` role)

## Exam-Relevant Points
- cert-manager Operator is a **cluster-wide** service — do not install in multiple namespaces
- Never run both the community cert-manager and Red Hat cert-manager Operator simultaneously
- Two certificate request methods: `CertificateRequest` (requires approval) vs `Certificate` (automatic from Secret)
- Seven issuer types: ACME, CA, Self-signed, Vault, Venafi, NCM, Google CAS
- FIPS compliance requires: version 1.14.0+, cluster in FIPS mode, supported architectures (x86_64, ppc64le, s390X)
- Disconnected environment support is validated for ACME (private), CA, Self-signed, and Vault issuers
- Istio-CSR integration was Tech Preview in 1.15.1, GA in 1.18.0
- NetworkPolicy hardening is **disabled by default** — must be explicitly enabled
- ACME HTTP-01 challenge known issue: `ACMEHTTP01IngressPathTypeExact` feature gate disabled by default in 1.18.0 due to OpenShift Route API incompatibility with `Exact` path type
- Metrics exposed on port **9402** at `/metrics` endpoint
- `readOnlyRootFilesystem` set to `true` by default from 1.18.0

