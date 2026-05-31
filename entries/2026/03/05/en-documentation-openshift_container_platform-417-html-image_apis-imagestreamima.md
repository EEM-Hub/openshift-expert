---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/imagestreamimage-image-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-imagestreamima.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:32

## Overview

ImageStreamImage is an OpenShift API resource (`image.openshift.io/v1`) that provides read-only access to image metadata within an ImageStream. It serves as the primary way for end users and UIs to retrieve detailed metadata about a specific image referenced by tag history in an ImageStream, since the underlying `Image` resources are not directly accessible to end users.

## Key Concepts

- **ImageStreamImage** is a virtual resource that combines an ImageStream reference with a specific image digest
- Name format is `<STREAM>@<DIGEST>` where digest is a content-addressable identifier (e.g., `sha256:xxxxx...`)
- **Read-only resource** — the only supported operation is `GET` (retrieval)
- Images are **immutable** — any change in format, content, or metadata produces a new image with a new name/digest
- Images are created when:
  - Spec tags are set referencing an external registry image
  - Pushing to the integrated OpenShift registry
  - Tagging an existing image from one ImageStream to another
- Can be used as `from.kind` in an ImageStream spec tag to reference an image exactly (by digest)
- The embedded `.image` object contains Docker/OCI image metadata: layers, manifests, signatures, config
- **Compatibility level 1**: Stable within a major release for minimum 12 months or 3 minor releases

## Commands and Syntax

**API Endpoint:**
```
GET /apis/image.openshift.io/v1/namespaces/{namespace}/imagestreamimages/{name}
```

**Name format:**
```
<imagestreamname>@sha256:<digest>
```

**Response codes:**
- `200 OK` — returns ImageStreamImage object
- `401 Unauthorized` — empty response

## Relationships

- **ImageStream** — parent resource; ImageStreamImage retrieves a specific image from an ImageStream's history
- **ImageStreamTag** — another way to access images (by tag name rather than digest); both serve as user-facing proxies to Image resources
- **Image** (`image.openshift.io/v1`) — the underlying immutable image object; not directly accessible to end users, accessed via ImageStreamImage or ImageStreamTag
- **Integrated Registry** — pushing images here creates Image resources automatically
- **ImageSignature** — embedded in the image object; used for image verification and cluster-wide policy enforcement
- **Manifest Lists** — supported via `dockerImageManifests`, enabling multi-architecture images (amd64, ppc64le, etc.)

## Exam-Relevant Points

- ImageStreamImage name format is `<STREAM>@<DIGEST>` — not a tag, but a content-addressable digest reference
- It is **read-only** — only GET is supported, no create/update/delete
- End users access image metadata through ImageStreamImage or ImageStreamTag, **not** through Image resources directly
- Use ImageStreamImage as `from.kind` in a spec tag to pin to an exact image (immutable reference)
- A "not found" error is returned if no such image is referenced by any tag in the ImageStream
- Image layers have required fields: `name`, `size`, `mediaType`
- Manifest list entries require: `digest`, `mediaType`, `manifestSize`, `architecture`, `os`
- Image signatures require: `type` and `content` fields; conditions can be `Complete` or `Failed`
- `dockerImageConfig` is part of manifest schema v2 and will not be set for manifest lists

