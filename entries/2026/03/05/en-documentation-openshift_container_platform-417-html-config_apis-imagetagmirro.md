---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/imagetagmirrorset-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-imagetagmirro.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:51



## Overview

ImageTagMirrorSet is a cluster-scoped OpenShift Config API resource (`config.openshift.io/v1`) that defines registry mirror rules for images referenced by **tags** (not digests). It allows administrators to redirect image pulls from a source registry to one or more mirror registries, enabling faster pulls or use of local mirrors. For digest-based mirroring, the companion resource `ImageDigestMirrorSet` should be used instead.

## Key Concepts

- **Tag-based mirroring only**: ImageTagMirrorSet applies to images pulled by tag. Pulling by tag from mirrors can yield different images depending on the endpoint — digest-based pulls via `ImageDigestMirrorSet` avoid this risk.
- **Source matching specificity**: When multiple ImageTagMirrorSet objects match a pull spec, only the most specific namespace match applies (e.g., `quay.io/libpod/busybox` wins over `quay.io/libpod`).
- **Mirror ordering**: Mirrors are tried in the listed order (user-defined priority). Source is lower priority than all mirrors by default. When multiple policies define mirrors for the same source, mirror lists are merged preserving relative order where possible. Conflicting orders result in unspecified ordering.
- **mirrorSourcePolicy**: Controls fallback behavior when mirror pulls fail. If unset, falls back to the original source repository. Only valid when at least one mirror is configured.
- **Independent source configs**: Configurations for different `source` repositories don't interact with each other.
- **Cluster-scoped**: No namespace — applies cluster-wide.
- **Compatibility Level 1**: Stable within a major release for minimum 12 months or 3 minor releases.

## Commands and Syntax

```yaml
apiVersion: config.openshift.io/v1
kind: ImageTagMirrorSet
metadata:
  name: example-tag-mirrors
spec:
  imageTagMirrors:
  - source: registry.redhat.io
    mirrors:
    - mirror.local/redhat
    mirrorSourcePolicy: NeverContactSource  # optional
  - source: quay.io/libpod/busybox
    mirrors:
    - internal-registry.example.com/libpod/busybox
```

**Source/mirror format options:**
- `host[:port]`
- `host[:port]/namespace[/namespace…]`
- `host[:port]/namespace[/namespace…]/repo`
- `[*.]host` (wildcard, source only)

**API endpoints:**
- `GET/POST/DELETE /apis/config.openshift.io/v1/imagetagmirrorsets`
- `GET/PUT/PATCH/DELETE /apis/config.openshift.io/v1/imagetagmirrorsets/{name}`
- `GET/PUT/PATCH /apis/config.openshift.io/v1/imagetagmirrorsets/{name}/status`

## Relationships

- **ImageDigestMirrorSet**: Companion resource for digest-based image mirroring (more secure, avoids tag mutability issues).
- **ImageContentSourcePolicy (ICSP)**: Deprecated predecessor; ImageTagMirrorSet and ImageDigestMirrorSet replace ICSP in OCP 4.x.
- **Machine Config Operator**: Mirror configuration ultimately translates to `/etc/containers/registries.conf` on nodes.
- **containers-registries.conf**: The underlying container runtime config format that these resources generate.

## Exam-Relevant Points

- ImageTagMirrorSet is for **tag-based** pulls; ImageDigestMirrorSet is for **digest-based** pulls — know which to use when.
- Tag-based mirroring carries risk of pulling different images from different mirrors; digest-based mirroring does not.
- Most specific source match wins when multiple ImageTagMirrorSet objects apply.
- `mirrorSourcePolicy` can be set to prevent fallback to the original source registry.
- The `spec.imageTagMirrors[].source` field is **required**; `mirrors` is optional (if omitted, images pull from original source).
- This is a **cluster-scoped** resource (no namespace).
- Mirror replacement works by substituting the matching source prefix with the mirror path (e.g., `registry.redhat.io/product/repo` → `mirror.local/redhat/product/repo`).

