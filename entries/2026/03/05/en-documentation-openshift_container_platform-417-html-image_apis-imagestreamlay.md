---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/imagestreamlayers-image-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-imagestreamlay.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:33

## Overview
ImageStreamLayers is a read-only API resource (`image.openshift.io/v1`) that describes metadata about the container image layers referenced by images within an ImageStream. It provides a consolidated view of blob (layer) data and image-to-layer mappings, useful for understanding image composition and storage.

## Key Concepts
- **ImageStreamLayers** is a Compatibility Level 1 resource — stable within a major release for at least 12 months or 3 minor releases
- **blobs**: A map from blob name to `ImageLayerData`, containing `mediaType` (string, required) and `size` (integer in bytes, required)
- **images**: A map from image name to `ImageBlobReferences`, describing which blobs and config compose each image
- **imageMissing**: Boolean flag indicating the image object was deleted by an admin but is still referenced by the ImageStream — layers/config may be empty
- **layers**: Ordered list of blob references from base layer to top layer; all referenced blobs exist in the blobs map
- **manifests**: For multi-arch images, lists digests of single-architecture images (which themselves have no layers or config)
- **config**: Optional blob reference containing the image config; some images have no separate config blob
- Required fields on the resource: `blobs` and `images`

## Commands and Syntax
```
# API endpoint (GET only, read-only resource)
GET /apis/image.openshift.io/v1/namespaces/{namespace}/imagestreams/{name}/layers

# Returns: ImageStreamLayers object (200 OK) or 401 Unauthorized
```

No `oc` CLI command is documented specifically for this subresource; it is accessed via the REST API as a subresource of an ImageStream.

## Relationships
- **ImageStream**: ImageStreamLayers is a subresource of ImageStream, accessed via the `/layers` endpoint
- **Image**: Each entry in the `images` map corresponds to an Image object; if the Image was deleted, `imageMissing` is set to true
- **Container Registry / Blobs**: The blobs map relates to the underlying container registry storage layer (OCI/Docker media types and sizes)
- **Multi-arch images**: The `manifests` field connects a manifest list image to its constituent single-architecture image digests

## Exam-Relevant Points
- ImageStreamLayers is **read-only** (only GET is supported)
- It is a **subresource** of ImageStream, not a standalone resource
- The `imageMissing` field signals administrative deletion of an image — callers should treat such images as unavailable
- Layers are ordered **base to top**; all referenced layers are guaranteed to exist in the blobs map
- Multi-arch images use `manifests` (list of digests) instead of `layers`/`config`
- API group: `image.openshift.io/v1`

