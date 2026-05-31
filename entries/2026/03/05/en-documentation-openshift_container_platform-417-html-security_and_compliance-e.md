---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_and_compliance/encrypting-etcd
source: sources/en-documentation-openshift_container_platform-417-html-security_and_compliance-e.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:45

## Overview
OpenShift Container Platform does not encrypt etcd data by default. Administrators can enable etcd encryption to protect sensitive resources (Secrets, ConfigMaps, Routes, OAuth tokens) at rest, using either AES-CBC or AES-GCM encryption. Encryption is configured via the `APIServer` custom resource and can be enabled, changed between types, or disabled.

## Key Concepts
- **etcd data is unencrypted by default** in OpenShift — encryption is an opt-in security hardening measure
- **Only values are encrypted**, not keys — resource types, namespaces, and object names remain unencrypted
- **Encrypted resource types**: Secrets, ConfigMaps, Routes, OAuth access tokens, OAuth authorize tokens
- **Encryption keys are rotated weekly** automatically for both encryption types
- **Encryption keys are required to restore etcd backups** — if encryption is enabled during backup, keys are stored in `static_kuberesources_<datetimestamp>.tar.gz`
- The encryption key archive file should be **stored separately from the etcd snapshot** for security
- Encryption/decryption process can take **20 minutes or longer** depending on etcd database size
- Enabling encryption may affect **memory consumption**, **backup performance**, and **disk I/O**

## Commands and Syntax

**Enable encryption:**
```yaml
# oc edit apiserver
spec:
  encryption:
    type: aesgcm    # or aescbc
```

**Disable encryption:**
```yaml
# oc edit apiserver
spec:
  encryption:
    type: identity   # default, no encryption
```

**Verify encryption status (three checks required):**
```bash
# OpenShift API server (routes)
oc get openshiftapiserver -o=jsonpath='{range .items[0].status.conditions[?(@.type=="Encrypted")]}{.reason}{"\n"}{.message}{"\n"}'

# Kubernetes API server (secrets, configmaps)
oc get kubeapiserver -o=jsonpath='{range .items[0].status.conditions[?(@.type=="Encrypted")]}{.reason}{"\n"}{.message}{"\n"}'

# OAuth API server (oauth tokens)
oc get authentication.operator.openshift.io -o=jsonpath='{range .items[0].status.conditions[?(@.type=="Encrypted")]}{.reason}{"\n"}{.message}{"\n"}'
```

**Status values:** `EncryptionCompleted`, `EncryptionInProgress`, `DecryptionCompleted`, `DecryptionInProgress`

**Migrate between encryption types:** Simply change `spec.encryption.type` — migration happens automatically.

## Relationships
- **etcd backup/restore**: Encryption keys must be available for restore; backup file includes keys when encryption is enabled
- **APIServer CR**: Central configuration point for enabling/disabling encryption
- **Three API servers involved**: OpenShift API server, Kubernetes API server, OpenShift OAuth API server — each encrypts different resource types and must be verified independently
- **RBAC**: Requires `cluster-admin` role to configure
- **Security and compliance**: Part of the broader security hardening strategy for clusters

## Exam-Relevant Points
- etcd encryption is **not enabled by default**
- Encryption is configured on the `APIServer` object, not on etcd directly
- Three encryption types: `aesgcm` (AES-GCM), `aescbc` (AES-CBC), `identity` (no encryption/default)
- **Do not take etcd backups while encryption is in progress** — backup may be partially encrypted
- You must verify encryption completion on **three separate API servers** (openshiftapiserver, kubeapiserver, authentication.operator.openshift.io)
- Encryption keys rotate **weekly**
- Keys use **32-byte key** for both AES-GCM and AES-CBC
- The `identity` type means no encryption (used to disable)
- Switching encryption types triggers **automatic migration**

