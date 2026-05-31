---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/imagestream-image-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-imagestream-im.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:32



## Overview

The ImageStream API resource (`image.openshift.io/v1`) stores mappings of tags to container images, with metadata overrides and optional references to external container registries. ImageStreams are a core OpenShift abstraction that allows users to track, import, and manage container images by tag, maintaining a history of image references over time. They support credential-based importing from external registries and provide namespace-scoped access control for pulling images from the integrated registry.

## Key Concepts

- **ImageStream** maps arbitrary tag names to specific image locators (by digest or reference)
- **spec.tags** defines the desired state — points to external images (DockerImage), other ImageStreamTags, or ImageStreamImages
- **status.tags** contains the historical record; the first entry in each tag's event array is the currently tagged image
- **Lookup Policy** (`spec.lookupPolicy.local`): when `true`, short image references (e.g., `mysql`) in the namespace are automatically resolved to the image stream's image ID instead of reaching out to a remote registry
- **Import Policy** (`spec.tags[].importPolicy`):
  - `scheduled: true` — periodically re-imports the tag to keep it current
  - `insecure: true` — allows HTTP or skipping certificate verification during import
  - `importMode` — controls how image manifests are imported
- **Reference Policy** (`spec.tags[].referencePolicy.type`):
  - `Source` (default) — uses the original image location
  - `Local` — points pull-spec to the integrated registry, enabling credential management at the namespace level and local layer mirroring (images remain pullable even if upstream is unavailable)
- **Tag reference** (`spec.tags[].reference: true`) means the tag will NOT be imported
- **Generation tracking**: each spec tag mutation increments the generation counter; the importer uses generation mismatch between spec and status as a trigger to re-import
- Deleting an `ImageStreamTag` resource removes both spec and status for that tag
- Image stream history is retained until an admin runs the **prune** operation
- To preserve a historical image, keep a tag in spec pointing to it by digest
- Access to pull from the integrated registry requires `get imagestreams/layers` permission
- Compatibility level 1: stable within a major release for 12 months or 3 minor releases

## Commands and Syntax

**API Group:** `image.openshift.io/v1`

**Key API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/image.openshift.io/v1/imagestreams` | GET (list/watch all) |
| `/apis/image.openshift.io/v1/namespaces/{namespace}/imagestreams` | GET, POST, DELETE |
| `/apis/image.openshift.io/v1/namespaces/{namespace}/imagestreams/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/image.openshift.io/v1/namespaces/{namespace}/imagestreams/{name}/status` | GET, PUT, PATCH |

**Spec structure:**
```yaml
apiVersion: image.openshift.io/v1
kind: ImageStream
metadata:
  name: <name>
spec:
  lookupPolicy:
    local: true|false
  tags:
  - name: <tag>
    from:
      kind: DockerImage|ImageStreamTag|ImageStreamImage
      name: <reference>
    importPolicy:
      scheduled: true|false
      insecure: true|false
      importMode: <mode>
    referencePolicy:
      type: Source|Local
    reference: true|false
    annotations:
      <key>: <value>
```

## Relationships

- **ImageStreamTag** — a sub-resource; deleting it removes both spec and status for that tag
- **ImageStreamImage** — references a specific image within a stream by digest
- **Builds and DeploymentConfigs** — use image change triggers that resolve against ImageStreams; `referencePolicy.type` controls how the pull-spec is generated
- **Integrated Registry** — ImageStreams can proxy pulls; `Local` reference policy leverages this
- **Pull Secrets** — credentials in the namespace (pull secret type) used for importing from external registries
- **Prune operations** — admin-level operation that cleans up unreferenced image history
- `spec.dockerImageRepository` is deprecated (since v3.7); replaced by per-tag `spec.tags[].from`

## Exam-Relevant Points

- **`lookupPolicy.local: true`** resolves short image names to image stream images within the namespace — no remote registry call
- **`referencePolicy.type: Local`** vs **`Source`**: `Local` points to integrated registry (enables credential isolation and layer mirroring); `Source` uses original upstream location
- **`importPolicy.scheduled: true`** enables periodic re-import of a tag to track upstream changes
- Deleting an ImageStreamTag removes both spec and status entries for that tag
- Access control: pulling from integrated registry requires **`get imagestreams/layers`** permission
- The `spec.dockerImageRepository` field is **deprecated** since v3.7
- To preserve historical images from pruning, maintain a tag in spec pointing to the image by **digest**
- ImageStreamTag `from` references can point to `DockerImage`, `ImageStreamTag` (same stream only), or `ImageStreamImage`
- Setting a tag's generation to zero triggers a fresh import
- The **first entry** in `status.tags[].items` is the currently active image for that tag

