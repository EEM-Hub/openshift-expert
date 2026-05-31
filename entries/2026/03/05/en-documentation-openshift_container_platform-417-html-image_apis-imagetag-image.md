---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/imagetag-image-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-imagetag-image.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:34



## Overview

The ImageTag resource (`image.openshift.io/v1`) represents a single tag within an image stream, providing a unified view of the tag's spec, status history, and currently referenced image. It replaces the older ImageStreamTag resource by offering a complete view of tag data. ImageTags are returned for every spec or status tag present on an image stream; if no tag exists, the API returns a not-found error.

## Key Concepts

- **ImageTag** is a full replacement for **ImageStreamTag**, providing both spec and status in a single object
- Required fields: `spec`, `status`, `image`
- **Image** objects are immutable — named by a hash of their contents; any change produces a new name
- Images are primarily for cluster admins and integrations (e.g., cluster image registry); end users access images via `ImageStreamTags` or `ImageStreamImages`
- **Create** succeeds only if no spec tag already exists and the spec field is set
- **Delete** removes both spec and status elements from the image stream
- Compatibility level 1: stable within a major release for 12 months or 3 minor releases
- **TagReferencePolicy** controls pull-spec generation with two modes:
  - `Source` (default): uses the original image location
  - `Local`: points to the integrated registry, enabling credential management at the namespace level and layer mirroring for offline resilience
- **ImportPolicy** supports `scheduled` (periodic re-import), `insecure` (bypass cert verification), and `importMode`
- **`reference: true`** on a tag spec means the tag will NOT be imported
- The `generation` field on spec tags tracks mutations; the image importer uses generation mismatches to trigger imports

## Commands and Syntax

**API Group:** `image.openshift.io/v1`

**Endpoints:**

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/apis/image.openshift.io/v1/imagetags` | List all ImageTags (cluster-wide) |
| `GET` | `/apis/image.openshift.io/v1/namespaces/{namespace}/imagetags` | List ImageTags in a namespace |
| `POST` | `/apis/image.openshift.io/v1/namespaces/{namespace}/imagetags` | Create an ImageTag |
| `GET` | `/apis/image.openshift.io/v1/namespaces/{namespace}/imagetags/{name}` | Read a specific ImageTag |
| `PUT` | `.../imagetags/{name}` | Replace an ImageTag |
| `PATCH` | `.../imagetags/{name}` | Partially update an ImageTag |
| `DELETE` | `.../imagetags/{name}` | Delete an ImageTag |

**Query parameters:** `dryRun` (skip persistence), `fieldValidation` (`Ignore`, `Warn`, `Strict`)

## Relationships

- **ImageStream** — ImageTags exist within an image stream; each tag in the stream produces an ImageTag
- **ImageStreamTag** (legacy) — ImageTag is the newer, more complete replacement
- **ImageStreamImage** — another way end users access images
- **Image** — the immutable image object referenced by `.image`; named by content hash
- **ImageSignature** — signatures attached to images for identity verification and policy enforcement
- **DeploymentConfig / Build triggers** — TagReferencePolicy (`Source` vs `Local`) affects how image change triggers resolve pull specs
- **Integrated container image registry** — `Local` reference policy proxies pulls through the internal registry

## Exam-Relevant Points

- ImageTag replaces ImageStreamTag and includes spec + status + image in one object
- `spec.reference: true` prevents tag import (default is `false`, meaning import happens)
- `spec.referencePolicy.type` values: **Source** (default, use original location) vs **Local** (use integrated registry, enables namespace-scoped credentials and layer mirroring)
- `spec.importPolicy.scheduled: true` enables periodic re-checking of external tags
- Deleting an ImageTag removes **both** spec and status from the image stream
- Creating an ImageTag only succeeds if no spec tag already exists
- Image objects are **immutable** and named by content hash
- The `generation` field mechanism triggers automatic re-import when spec is updated
- Setting generation to zero resets it to the latest stream generation, triggering a fresh import
- `spec.from` can reference `ImageStreamTag` (same stream only), `ImageStreamImage`, or `DockerImage`

