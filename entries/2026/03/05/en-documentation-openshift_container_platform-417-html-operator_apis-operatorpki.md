---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/operatorpki-network-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-operatorpki.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:15



## Overview

OperatorPKI is an internal custom resource (API group `network.operator.openshift.io/v1`) used by the Cluster Network Operator (CNO) to manage a simple certificate authority (CA) and signed certificates within OpenShift. It is not intended for external/user use — it exists solely to support the CNO's internal PKI needs, generating CA and target certificates with both ClientAuth and ServerAuth extended key usages.

## Key Concepts

- **Internal-only CA**: OperatorPKI is a simple CA managed by the CNO, not meant for external consumption.
- **Managed resources** — given an OperatorPKI named `<name>`, the CNO creates:
  - **Secret `<name>-ca`**: contains `tls.key` (private key) and `tls.crt` (CA certificate)
  - **ConfigMap `<name>-ca`**: contains `cabundle.crt` (CA certificate bundle)
  - **Secret `<name>-cert`**: contains `tls.key` (private key) and `tls.crt` (certificate signed by the CA)
- **CA certificate validity**: 10 years, rotated after 9 years.
- **Target certificate validity**: 6 months, rotated after 3 months.
- **CA CommonName format**: `<namespace>_<name>-ca@<timestamp>` where `<timestamp>` is the last rotation time.
- **Extended key usages**: Target certificate has both **ClientAuth** and **ServerAuth** enabled.
- **Required spec field**: `spec.targetCert.commonName` — sets the CN of the signed certificate.
- **Status**: `.status` is defined but **not implemented**.

## Commands and Syntax

**API Group/Version**: `network.operator.openshift.io/v1`

**API Endpoints**:
- `GET /apis/network.operator.openshift.io/v1/operatorpkis` — list all (cluster-wide)
- `GET|POST|DELETE /apis/network.operator.openshift.io/v1/namespaces/{namespace}/operatorpkis` — namespaced list/create/delete-collection
- `GET|PUT|PATCH|DELETE /apis/network.operator.openshift.io/v1/namespaces/{namespace}/operatorpkis/{name}` — single resource CRUD

**Minimal spec structure**:
```yaml
apiVersion: network.operator.openshift.io/v1
kind: OperatorPKI
metadata:
  name: example
  namespace: openshift-network-operator
spec:
  targetCert:
    commonName: "my-service"
```

## Relationships

- **Cluster Network Operator (CNO)**: The sole consumer/manager of OperatorPKI resources; it reconciles the CA and cert Secrets/ConfigMaps.
- **Secrets and ConfigMaps**: OperatorPKI drives creation of specific Secrets and ConfigMaps used for internal network operator TLS.
- **OpenShift PKI/Certificate Management**: Part of the broader certificate lifecycle in OpenShift, alongside other certificate rotation mechanisms (e.g., service-ca operator, kubelet certs).
- **Network Operator API group**: Shares the `network.operator.openshift.io` API group with other CNO-managed resources like `Network.operator` and `EgressRouter`.

## Exam-Relevant Points

- OperatorPKI is **internal to the CNO** — not for user-facing certificate management.
- CA validity is **10 years** (rotated at 9); target cert validity is **6 months** (rotated at 3).
- The target cert has **both ClientAuth and ServerAuth** extended key usages.
- The CNO manages **three resources** per OperatorPKI: two Secrets (`-ca` and `-cert`) and one ConfigMap (`-ca`).
- The only required spec field is `spec.targetCert.commonName`.
- The `.status` field exists but is **not implemented**.

