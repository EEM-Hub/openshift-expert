---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/imagecontentsourcepolicy-operator-openshift-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-imageconten.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:08



## Overview

ImageContentSourcePolicy (ICSP) is a cluster-wide OpenShift resource (`operator.openshift.io/v1alpha1`) that configures registry mirror rules, allowing images referenced by digest to be pulled from alternative mirror repositories instead of their original source registries. It is a Compatibility Level 4 API, meaning no stability guarantees are provided.

## Key Concepts

- **Digest-only mirroring**: Mirrors only apply to images pulled by digest — images referenced by tag are always pulled from the original source repository.
- **repositoryDigestMirrors**: The core spec field; an array of objects each defining a `source` repository and a list of `mirrors` that may serve the same content.
- **Mirror ordering**: The list order represents user-desired priority; the source registry is considered lower priority than all listed mirrors. Actual contact order may vary due to other cluster configuration or parallelism.
- **Multiple policy merging**: When multiple ICSP objects define mirrors for the same source, mirror lists are merged preserving relative order where possible (e.g., policy A `a,b,c` + policy B `c,d,e` → `a,b,c,d,e`). Conflicting orders are accepted but result in unspecified ordering.
- **Cluster-scoped resource**: No namespace — applies globally across the cluster.
- **Compatibility Level 4**: API can change at any point; not suitable for applications needing long-term support. This resource has been deprecated in favor of `ImageDigestMirrorSet` (IDMS) in newer OCP versions.

## Commands and Syntax

```yaml
apiVersion: operator.openshift.io/v1alpha1
kind: ImageContentSourcePolicy
metadata:
  name: example-icsp
spec:
  repositoryDigestMirrors:
  - source: registry.example.com/my-repo
    mirrors:
    - mirror1.example.com/my-repo
    - mirror2.example.com/my-repo
```

**API Endpoints:**
- `GET /apis/operator.openshift.io/v1alpha1/imagecontentsourcepolicies` — list all ICSPs
- `POST /apis/operator.openshift.io/v1alpha1/imagecontentsourcepolicies` — create an ICSP
- `GET/PUT/PATCH/DELETE .../imagecontentsourcepolicies/{name}` — CRUD on a specific ICSP
- `.../imagecontentsourcepolicies/{name}/status` — read/update status subresource

## Relationships

- **ImageDigestMirrorSet (IDMS)**: The successor to ICSP in OCP 4.13+; ICSP is deprecated in favor of IDMS which offers the same digest-based mirroring with a stable API.
- **ImageTagMirrorSet (ITMS)**: Companion resource for tag-based mirroring (ICSP does not support tag-based mirroring).
- **Machine Config Operator**: ICSP changes trigger MCO to update container runtime mirror configuration (`/etc/containers/registries.conf`) on nodes, causing node reboots.
- **Disconnected/air-gapped installs**: ICSP is essential for disconnected environments where images must be pulled from a local mirror rather than internet-facing registries.
- **oc adm catalog mirror / oc mirror**: These commands can automatically generate ICSP manifests when mirroring operator catalogs or release images.

## Exam-Relevant Points

- ICSP only works for images referenced by **digest**, not by tag.
- ICSP is a **cluster-scoped** resource (no namespace).
- The API group is `operator.openshift.io/v1alpha1` — it is an **alpha** API with no compatibility guarantees.
- When multiple ICSPs target the same source, mirrors are **merged** with order preserved where possible.
- The `source` field is **required** in each `repositoryDigestMirrors` entry; `mirrors` is optional.
- ICSP is **deprecated** starting in OCP 4.13 in favor of `ImageDigestMirrorSet` (IDMS). Know the migration path.
- Applying or modifying an ICSP triggers node updates via the Machine Config Operator, which can cause **rolling node reboots**.
- Key use case: **disconnected installations** requiring local registry mirrors.

