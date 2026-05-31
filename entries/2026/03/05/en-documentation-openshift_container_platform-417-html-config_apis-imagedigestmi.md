---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/imagedigestmirrorset-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-imagedigestmi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:50



## Overview

ImageDigestMirrorSet (IDMS) is a cluster-wide OpenShift configuration resource (`config.openshift.io/v1`) that defines registry mirror rules for images pulled **by digest**. It allows administrators to redirect image pulls from a source registry to one or more mirror registries, enabling faster pulls or disconnected/air-gapped environments. It is a Compatibility Level 1 API (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- **Digest-only mirroring**: IDMS only applies to images referenced by digest (e.g., `@sha256:...`). For tag-based mirroring, use **ImageTagMirrorSet** (ITMS) instead.
- **Source**: The original registry/repository that image pull specs are matched against. Supports formats: `host[:port]`, `host[:port]/namespace[/namespace…]`, `host[:port]/namespace[/namespace…]/repo`, and wildcard `[*.]host`.
- **Mirrors**: Alternative locations containing the same images. The mirrored location is constructed by replacing the matching `source` portion of the pull spec with the mirror entry.
- **Most-specific match wins**: If multiple IDMS objects match (e.g., `quay.io/libpod` and `quay.io/libpod/busybox`), only the most specific namespace match applies.
- **Mirror ordering**: Mirrors are tried in listed order (user's desired priority). Source registry is lower priority than all mirrors by default.
- **Mirror merging**: When multiple policies define mirrors for the same source, mirror lists are merged preserving relative order. Conflicting orders are accepted but result in unspecified ordering.
- **mirrorSourcePolicy**: Controls fallback behavior if all mirrors fail. If unset, falls back to the original source. Can be set to explicitly prohibit pulling from the source.
- **Cluster-scoped resource**: No namespace — applies cluster-wide.

## Commands and Syntax

```yaml
apiVersion: config.openshift.io/v1
kind: ImageDigestMirrorSet
metadata:
  name: example-idms
spec:
  imageDigestMirrors:
  - source: registry.redhat.io
    mirrors:
    - mirror.local/redhat
    mirrorSourcePolicy: NeverContactSource  # optional
```

**API Endpoints:**
- `GET/POST/DELETE /apis/config.openshift.io/v1/imagedigestmirrorsets` — list, create, delete collection
- `GET/PUT/PATCH/DELETE /apis/config.openshift.io/v1/imagedigestmirrorsets/{name}` — CRUD on specific IDMS
- `GET/PUT/PATCH /apis/config.openshift.io/v1/imagedigestmirrorsets/{name}/status` — status subresource

## Relationships

- **ImageTagMirrorSet (ITMS)**: Companion resource for tag-based image mirroring; IDMS handles digest-based only.
- **ImageContentSourcePolicy (ICSP)**: Deprecated predecessor to IDMS (pre-4.13). IDMS is the replacement.
- **Disconnected/air-gapped clusters**: IDMS is essential for mirroring images in environments without direct internet access.
- **Machine Config Operator**: IDMS changes result in updates to `/etc/containers/registries.conf` on nodes via MCO, which may trigger node reboots.
- **oc-mirror plugin**: Generates IDMS manifests when mirroring content to a local registry.

## Exam-Relevant Points

- IDMS applies **only to digest-based pulls**; use ITMS for tag-based pulls — this distinction is a common exam topic.
- The `source` field is **required**; `mirrors` is optional (no mirrors configured if omitted).
- Most-specific source match wins when multiple IDMS objects overlap.
- `mirrorSourcePolicy` can block fallback to the original source (`NeverContactSource`), critical for fully disconnected environments.
- IDMS is a **cluster-scoped** resource (no namespace).
- API group is `config.openshift.io/v1`.
- IDMS replaced the deprecated **ImageContentSourcePolicy** starting in OpenShift 4.13+.
- Mirror order is a **preference**, not a guarantee — other cluster config may affect actual contact order.

