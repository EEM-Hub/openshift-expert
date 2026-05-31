---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/apiserver-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-apiserver-con.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:45



## Overview

The `APIServer` resource (`config.openshift.io/v1`) is a cluster-scoped configuration object that holds shared settings for all API servers in an OpenShift cluster, including `kube-apiserver`, `openshift-apiserver`, and `oauth-apiserver`. The canonical instance is always named `cluster`. It controls serving certificates, client CA bundles, CORS domains, audit logging profiles, etcd encryption, and TLS security profiles.

## Key Concepts

- **Singleton resource**: The canonical name is always `cluster` — there is only one instance per cluster
- **Compatibility level 1**: Stable within a major release for at least 12 months or 3 minor releases
- **spec fields**:
  - `additionalCORSAllowedOrigins` — regex list of allowed CORS origins (needed for JS apps accessing API/OAuth server)
  - `audit` — audit logging configuration for all OpenShift API servers
  - `clientCA` — references a ConfigMap in `openshift-config` namespace with key `ca-bundle.crt` for custom client certificate signers
  - `encryption` — configures etcd-level encryption of sensitive resources
  - `servingCerts` — named TLS certificates for serving secure traffic to specific hostnames
  - `tlsSecurityProfile` — TLS profile selection (Old, Intermediate, Custom; Modern not yet supported)
- **Audit profiles**: `Default`, `WriteRequestBodies`, `AllRequestBodies`, `None`
  - `Default`: MetaData level; events not logged; oauthaccesstokens/oauthauthorizetokens logged at RequestBody level
  - `WriteRequestBodies`: adds request/response payloads for write operations
  - `AllRequestBodies`: adds request/response payloads for all operations
  - `None`: disables all audit logging (not recommended)
  - Custom rules can override the top-level profile per group membership
- **Encryption types**: When enabled, encrypts: secrets, configmaps, routes, oauthaccesstokens, oauthauthorizetokens
- **TLS profiles** follow Mozilla's Server Side TLS recommendations:
  - `Old` — minTLSVersion: TLS 1.0 (broadest compatibility)
  - `Intermediate` — minTLSVersion: TLS 1.2 (recommended)
  - `Modern` — minTLSVersion: TLS 1.3 (currently **not supported**)
  - `Custom` — user-defined ciphers and minTLSVersion
  - Maximum available minTLSVersion is `VersionTLS12`

## Commands and Syntax

```bash
# View the cluster APIServer config
oc get apiserver cluster -o yaml

# Edit the APIServer config
oc edit apiserver cluster

# Set TLS security profile to Intermediate
oc patch apiserver cluster --type merge -p '{"spec":{"tlsSecurityProfile":{"type":"Intermediate"}}}'

# Enable etcd encryption
oc patch apiserver cluster --type merge -p '{"spec":{"encryption":{"type":"aescbc"}}}'

# Set audit profile
oc patch apiserver cluster --type merge -p '{"spec":{"audit":{"profile":"WriteRequestBodies"}}}'
```

**Named serving certificate structure:**
```yaml
spec:
  servingCerts:
    namedCertificates:
    - names:
      - api.example.com
      servingCertificate:
        name: my-tls-secret  # must be in openshift-config namespace
```

**Client CA ConfigMap** must be in `openshift-config` with key `ca-bundle.crt`.

**Serving certificate Secret** must be `kubernetes.io/tls` type in `openshift-config` with keys `tls.key` and `tls.crt`.

## Relationships

- **kube-apiserver, openshift-apiserver, oauth-apiserver** — all consume this shared configuration
- **openshift-config namespace** — where referenced ConfigMaps and Secrets must reside
- **OAuth server** — CORS settings and audit logging of OAuth tokens are configured here
- **etcd** — encryption settings protect data at the etcd storage layer
- **Ingress/Routes** — named serving certificates relate to how API endpoints are exposed
- **TLS security profiles** — same profile types used by IngressController and other components

## Exam-Relevant Points

- The APIServer resource canonical name is always `cluster`
- ConfigMaps for `clientCA` must be in the `openshift-config` namespace with key `ca-bundle.crt`
- Serving certificate Secrets must be `kubernetes.io/tls` type in `openshift-config` namespace
- The `Modern` TLS profile is **not currently supported**; max minTLSVersion is `VersionTLS12`
- Four audit profiles: `Default`, `WriteRequestBodies`, `AllRequestBodies`, `None`
- Audit custom rules are evaluated top-to-bottom; first match wins
- Etcd encryption covers: secrets, configmaps, routes, oauthaccesstokens, oauthauthorizetokens
- Setting audit profile to `None` disables all audit logging — explicitly warned against
- `additionalCORSAllowedOrigins` values are Go regular expressions

