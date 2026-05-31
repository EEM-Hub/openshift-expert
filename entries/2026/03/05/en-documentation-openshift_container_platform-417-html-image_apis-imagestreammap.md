---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/imagestreammapping-image-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-imagestreammap.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:33

## Overview

ImageStreamMapping is an OpenShift API resource (`image.openshift.io/v1`) used by privileged integrators to associate a container image with an image stream tag. It creates an Image resource and links it to an image stream's status tags. This is a low-level, internal-facing API — the only supported operation is `create`, and it should only be used when the caller has verified the user has direct access to the image contents.

## Key Concepts

- **ImageStreamMapping** maps a single image stream tag to a container image and records which image stream it came from
- Only the **create** operation is supported — no get, list, update, or delete
- The `metadata.name` and `metadata.namespace` must be set to the image stream being updated
- Required fields: `image` (the Image object) and `tag` (the tag string within the stream)
- **Image** objects are immutable, named by a content hash — any change produces a new image name
- Images are primarily for cluster admins and integrations (e.g., internal registry); end users access images via `ImageStreamTag` or `ImageStreamImage` resources
- **Image layers** (`dockerImageLayers[]`) require `name`, `size`, and `mediaType`
- **Manifest lists** use `dockerImageManifests[]` instead of `dockerImageLayers[]` — the two are mutually exclusive
- **ImageSignature** enables verification of image identity and enforcement of cluster-wide image policies; requires `type` and `content`
- Compatibility level 1: stable within a major release for 12+ months or 3+ minor releases

## Commands and Syntax

**API Endpoint:**
```
POST /apis/image.openshift.io/v1/namespaces/{namespace}/imagestreammappings
```

**Query Parameters:**
- `dryRun` — set to `All` to validate without persisting
- `fieldValidation` — `Ignore` (default pre-v1.23), `Warn` (default v1.23+), or `Strict`

**Response Codes:** 200 OK, 201 Created, 202 Accepted, 401 Unauthorized

**Minimal resource structure:**
```yaml
apiVersion: image.openshift.io/v1
kind: ImageStreamMapping
metadata:
  name: <imagestream-name>
  namespace: <namespace>
image:
  dockerImageReference: "registry.example.com/repo/image@sha256:..."
  # ... image metadata
tag: "latest"
```

## Relationships

- **ImageStream** — ImageStreamMapping updates the status tags of an ImageStream
- **ImageStreamTag / ImageStreamImage** — end-user-facing resources for accessing images; ImageStreamMapping populates the backing data
- **Image** — the immutable image object created by this mapping
- **Internal Registry** — integrations implementing the container image registry API use this resource to register images
- **Image Signatures** — linked via `image.signatures[]`, enabling policy-based image verification
- **Manifest Lists** — multi-arch support via `dockerImageManifests[]`, each digest pointing to a regular Image object

## Exam-Relevant Points

- ImageStreamMapping only supports **create** — no other CRUD operations
- It is used by **privileged integrators**, not end users
- Creating a mapping grants **view access** to the image for anyone who can view the image stream — security implication
- `metadata.name` must match the **target image stream name**
- Image objects are **immutable** and **content-addressed** (named by hash)
- End users access images through `ImageStreamTag` and `ImageStreamImage`, not directly through Image resources
- `dockerImageManifests[]` and `dockerImageLayers[]` are **mutually exclusive** (manifest list vs. single image)
- `fieldValidation=Strict` rejects unknown or duplicate fields with a BadRequest error
- The API group is `image.openshift.io/v1`

