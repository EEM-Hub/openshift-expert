---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/image-image-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-image-image-op.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:31



## Overview

The Image resource (`image.openshift.io/v1`) is an immutable, content-addressable representation of a container image and its metadata in OpenShift. Images are named by hashing their contents, so any change produces a new name. This is a cluster-level resource primarily used by administrators and integrations (like the internal registry); end users access images indirectly through ImageStreamTags or ImageStreamImages.

## Key Concepts

- **Immutable and content-addressable**: Image names are derived from a hash of their contents (metadata + layers). Any change results in a new Image object.
- **Cluster-scoped resource**: Images are not namespaced — they exist at the cluster level.
- **API group**: `image.openshift.io/v1`
- **End users should not interact directly** with Image objects; they use `ImageStreamTags` or `ImageStreamImages` instead.
- **Manifest list support**: An Image can represent a manifest list (multi-arch), in which case `dockerImageManifests` is populated and `dockerImageLayers` is empty.
- **Image layers** (`dockerImageLayers[]`): Each layer has a `name`, `size` (bytes), and `mediaType`. Required fields.
- **Image manifests** (`dockerImageManifests[]`): Sub-manifests for multi-arch images, with required fields: `digest`, `mediaType`, `manifestSize`, `architecture`, `os`. Optional `variant` field (e.g., ARM v6).
- **Image signatures** (`signatures[]`): Used to verify image identity and enforce cluster-wide policy on runnable images. Required fields: `type` and `content`.
- **Signature conditions**: Track signature verification state — types are `Complete` or `Failed`, status is `True`/`False`/`Unknown`.
- **Compatibility level 1**: Stable within a major release for 12 months or 3 minor releases.
- **dockerImageConfig**: JSON blob for container runtime setup (manifest schema v2 only; absent for manifest lists).

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/image.openshift.io/v1/images` | GET (list), POST (create), DELETE (delete collection) |
| `/apis/image.openshift.io/v1/images/{name}` | GET (read), PUT (replace), PATCH (update), DELETE (delete) |
| `/apis/image.openshift.io/v1/watch/images` | GET (watch list — deprecated) |
| `/apis/image.openshift.io/v1/watch/images/{name}` | GET (watch single — deprecated) |

**Common parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — `Ignore` (default pre-v1.23), `Warn` (default v1.23+), or `Strict` (reject unknown/duplicate fields)

**Watch deprecation note**: Dedicated `/watch/` endpoints are deprecated; use the `watch` query parameter on list operations instead.

## Relationships

- **ImageStream / ImageStreamTag / ImageStreamImage**: End-user-facing abstractions that reference Image objects. Users work with these, not raw Images.
- **Internal container image registry**: The primary integration that creates and manages Image objects.
- **Image signatures → cluster policy**: Signatures enable policy enforcement restricting which images can run.
- **SignatureIssuer / SignatureSubject**: Track who signed the image and with what key (`publicKeyID` — at least 64 lowest bits of fingerprint).
- **Manifest lists**: Link to multiple platform-specific Image objects via the `digest` field in `dockerImageManifests[]`.

## Exam-Relevant Points

- Images are **immutable** and **content-addressable** (named by hash).
- Images are a **cluster-scoped** resource (no namespace).
- End users access images via **ImageStreamTags** or **ImageStreamImages**, not the Image resource directly.
- An Image with `dockerImageManifests` represents a **manifest list** (multi-arch); `dockerImageLayers` should not be set in this case.
- Image signatures can enforce **cluster-wide image policy** restricting which images are allowed to run.
- The `mediaType` values for manifests include: `application/vnd.oci.image.manifest.v1+json`, `application/vnd.docker.distribution.manifest.v2+json`, and `application/vnd.docker.distribution.manifest.v1+json`.
- Signature condition types are **Complete** or **Failed**.
- The API group is `image.openshift.io/v1`, not core Kubernetes.

