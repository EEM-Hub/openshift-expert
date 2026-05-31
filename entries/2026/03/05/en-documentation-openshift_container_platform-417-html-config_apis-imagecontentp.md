---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/imagecontentpolicy-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-imagecontentp.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:50



## Overview
ImageContentPolicy is a cluster-scoped OpenShift configuration resource (`config.openshift.io/v1`) that defines cluster-wide rules for registry mirror handling. It allows administrators to configure alternative mirror repositories from which container images can be pulled, enabling faster image retrieval by redirecting digest-based image pulls to preferred mirror locations.

## Key Concepts
- **ImageContentPolicy** is a cluster-wide (not namespaced) resource — it affects all image pulls across the cluster
- **repositoryDigestMirrors** is the core spec field — it maps source repositories to alternative mirror repositories
- By default, mirrors only work for images referenced by **digest**, not by tag — this prevents tag mutability issues where different registries could serve different images for the same tag
- **allowMirrorByTags** (boolean, default `false`) can be set to `true` to also allow tag-based pulls from mirrors, but this introduces the risk of inconsistent images
- **source** (required) identifies the original repository users reference in image pull specs
- **mirrors** is an ordered list of alternative repositories; order represents priority preference but is not guaranteed
- When multiple ImageContentPolicy objects define mirrors for the same source, mirror lists are **merged** preserving relative order where possible
- If mirror orderings conflict (e.g., `a, b` vs `b, a`), the config is accepted but resulting order is **unspecified**
- Source repository is always considered **lower priority** than all listed mirrors
- Compatibility level 1: Stable within a major release for minimum 12 months or 3 minor releases

## Commands and Syntax
```yaml
apiVersion: config.openshift.io/v1
kind: ImageContentPolicy
metadata:
  name: example-mirror-policy
spec:
  repositoryDigestMirrors:
  - source: registry.example.com/my-repo
    mirrors:
    - mirror1.example.com/my-repo
    - mirror2.example.com/my-repo
    allowMirrorByTags: false
```

**API Endpoints:**
- `GET/POST/DELETE /apis/config.openshift.io/v1/imagecontentpolicies` — list, create, delete collection
- `GET/PUT/PATCH/DELETE /apis/config.openshift.io/v1/imagecontentpolicies/{name}` — CRUD on specific policy
- `GET/PUT/PATCH /apis/config.openshift.io/v1/imagecontentpolicies/{name}/status` — status subresource

## Relationships
- Related to **ImageDigestMirrorSet** (IDMS) and **ImageTagMirrorSet** (ITMS), which are the newer replacements introduced in OCP 4.13+
- Interacts with the **Machine Config Operator (MCO)** which applies registry mirror configuration to nodes via `/etc/containers/registries.conf`
- Connected to **disconnected/air-gapped cluster** workflows where mirrors are essential for pulling images from local registries
- Related to **ImageContentSourcePolicy** (ICSP), the predecessor resource (deprecated in favor of IDMS/ITMS)

## Exam-Relevant Points
- ImageContentPolicy mirrors work with **digests only** by default; `allowMirrorByTags: true` is needed for tag-based mirroring
- The **source** field is required; **mirrors** is optional (no mirrors = pull from original source)
- Multiple policies for the same source are **merged**, not rejected — order conflicts result in unspecified behavior, not errors
- This is a **cluster-scoped** resource (no namespace)
- The API group is `config.openshift.io/v1`
- Understanding the difference between digest-based and tag-based image references is critical for understanding why digest-only mirroring is the safe default

