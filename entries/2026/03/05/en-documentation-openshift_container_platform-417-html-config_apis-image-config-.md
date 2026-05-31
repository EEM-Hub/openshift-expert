---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/image-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-image-config-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:49



## Overview

The `Image` resource (`config.openshift.io/v1`) is a cluster-scoped configuration object that governs policies related to imagestream imports and runtime configuration for external registries. It allows cluster administrators to control which registries OpenShift can import images from, configure additional CA trust bundles, block or allow specific registries, specify insecure registries, and set external hostnames for the internal image registry. It is a Compatibility Level 1 API (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- **Cluster-wide image policy**: The `Image` config resource is a singleton that applies image-related policies across the entire cluster
- **`additionalTrustedCA`**: References a ConfigMap in the `openshift-config` namespace containing extra CA certificates trusted during imagestream import, pod image pull, build image pull, and image registry pullthrough
- **`allowedRegistriesForImport`**: Restricts which registries normal users can import images from; does **not** affect users with permission to create `Images` or `ImageStreamMappings` directly (typically admins/system integrations)
- **`registrySources`**: Controls how the container runtime treats individual registries for builds and pods:
  - **`allowedRegistries`**: Whitelist — only these registries are permitted (all others denied)
  - **`blockedRegistries`**: Blacklist — these registries are denied (all others permitted)
  - **Mutual exclusivity**: Only one of `allowedRegistries` or `blockedRegistries` may be set, never both
  - **`insecureRegistries`**: Registries that lack valid TLS certs or only support HTTP
  - **`containerRuntimeSearchRegistries`**: Registries searched for unqualified image names; works only with CRI-O, **not** with builds or imagestream imports
- **`externalRegistryHostnames`**: Hostnames for the default external image registry; the first value populates `publicDockerImageRepository` in ImageStreams; format is `hostname[:port]`
- **`status.internalRegistryHostname`**: Set by the image registry operator; gives the hostname for the internal registry

## Commands and Syntax

```yaml
apiVersion: config.openshift.io/v1
kind: Image
metadata:
  name: cluster
spec:
  additionalTrustedCA:
    name: my-ca-bundle          # ConfigMap in openshift-config namespace
  allowedRegistriesForImport:
    - domainName: registry.redhat.io
    - domainName: quay.io
    - domainName: my-registry.example.com:5000
      insecure: true
  externalRegistryHostnames:
    - registry.example.com
  registrySources:
    allowedRegistries:          # OR blockedRegistries, never both
      - registry.redhat.io
      - quay.io
      - image-registry.openshift-image-registry.svc:5000
    insecureRegistries:
      - insecure-registry.example.com
    containerRuntimeSearchRegistries:
      - registry.redhat.io
```

**API endpoints:**
- `GET /apis/config.openshift.io/v1/images` — list Image objects
- `GET /apis/config.openshift.io/v1/images/{name}` — read a specific Image
- `PATCH /apis/config.openshift.io/v1/images/{name}` — partially update
- `PUT /apis/config.openshift.io/v1/images/{name}` — replace
- `GET/PUT/PATCH .../images/{name}/status` — manage status subresource

## Relationships

- **ConfigMaps in `openshift-config`**: The `additionalTrustedCA` field references a ConfigMap there for custom CA bundles
- **ImageStreams**: `externalRegistryHostnames` populates the `publicDockerImageRepository` field
- **Image Registry Operator**: Sets `status.internalRegistryHostname`
- **CRI-O runtime**: `containerRuntimeSearchRegistries` only affects the container runtime, not builds or imagestream imports
- **Builds and Pods**: `registrySources` (allowed/blocked/insecure) affects both build and pod image pulls
- **Related config resources**: Part of the `config.openshift.io/v1` API group alongside other cluster config objects (OAuth, Proxy, DNS, etc.)

## Exam-Relevant Points

- The `Image` config resource name is typically `cluster` (singleton pattern)
- `allowedRegistries` and `blockedRegistries` are **mutually exclusive** — you cannot set both
- `additionalTrustedCA` ConfigMap must be in the **`openshift-config`** namespace
- `containerRuntimeSearchRegistries` works **only with CRI-O**, not with builds or imagestream imports
- `allowedRegistriesForImport` does **not** restrict admin users who can directly create Images or ImageStreamMappings
- The `insecure` field in `allowedRegistriesForImport` defaults to `false` (registry assumed secure)
- `status.internalRegistryHostname` is set by the operator and cannot be overridden by users
- Domain names in `allowedRegistriesForImport` support wildcards (`*`, `??`)
- When the internal registry is exposed externally, set `externalRegistryHostnames` — the first entry is used for `publicDockerImageRepository`

