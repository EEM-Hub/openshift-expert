---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/image-apis
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-image-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:31

## Overview
This page documents the Image APIs in OpenShift Container Platform 4.17, all under the `image.openshift.io/v1` API group. These APIs manage container images, image streams, image metadata, signatures, and tagging within an OpenShift cluster. Image streams are the central abstraction OpenShift uses to manage container images, providing indirection between image consumers and registries.

## Key Concepts

- **Image** — Immutable representation of a container image + metadata, named by content hash. Primarily for cluster admins and integrations (e.g., internal registry), not end users directly.
- **ImageStream** — Maps tags to images, with metadata overrides. Users update `spec.tags` to point to external or internal images. History is visible in `status.tags`.
- **ImageStreamTag** — Retrieves an image by tag name from an ImageStream. Represents the most recently successfully tagged/imported/pushed image. Deleting it clears both spec and status.
- **ImageStreamImage** — Retrieves an image by digest from an ImageStream. Name format: `<STREAM>@<DIGEST>`. Read-only (only GET supported). This is how end users access image metadata.
- **ImageStreamImport** — Allows users to find and import images from external registries. Can import individual images or entire repositories. Lets users preview metadata before importing.
- **ImageStreamLayers** — Describes layer information for images referenced in an image stream.
- **ImageStreamMapping** — Used by privileged integrators to associate an image with an image stream's status tags. Only `create` is supported.
- **ImageTag** — Full view replacing ImageStreamTag; includes spec, status history, and current image reference.
- **ImageSignature** — Holds a signature for verifying image identity; enables cluster-wide policy enforcement on runnable images.
- **SecretList** — List of secrets (used for pull secrets to access external registries).
- All resources are **Compatibility level 1**: stable within a major release for 12 months or 3 minor releases.

## Commands and Syntax

- Image stream image naming: `<STREAM>@<DIGEST>` (e.g., `mystream@sha256:abc123...`)
- Pull access to integrated registry requires `get imagestreams/layers` permission on the image stream
- External images are imported using **pull secret type** credentials in the namespace
- Tags can be removed by deleting the `imagestreamtag` resource
- Historical images are preserved by maintaining a tag in spec pointing to the image by digest
- Pruning (admin operation) removes references no longer in use

## Relationships

- **Image ↔ ImageStream**: Images are stored independently; ImageStreams reference them via tags
- **ImageStreamTag / ImageTag**: Two ways to access tagged images; ImageTag is the newer, fuller replacement
- **ImageStreamImage**: Access images by digest rather than tag
- **ImageStreamImport → ImageStream**: Import creates/updates tags in the target ImageStream
- **ImageStreamMapping**: Privileged bridge between raw image resources and ImageStream status
- **ImageSignature → Image**: Signatures attach to images for verification and policy enforcement
- **Pull Secrets (SecretList)**: Required for importing from external registries
- Related to: integrated container registry, RBAC (imagestreams/layers permission), image pruning, deployment triggers

## Exam-Relevant Points

- End users access images via **ImageStreamTag** or **ImageStreamImage**, NOT the Image resource directly
- ImageStreamImage name format is `<STREAM>@<DIGEST>`
- Pulling from the integrated registry requires `get imagestreams/layers` permission
- Deleting an ImageStreamTag removes **both** spec and status for that tag
- Image pruning must be run by an administrator; it removes unreferenced images
- To preserve a historical image, keep a spec tag pointing to it **by digest**
- ImageStreamImport allows previewing image metadata before actually tagging it
- ImageStreamMapping is for **privileged integrators only** — creating a mapping exposes the image to anyone who can view the stream
- All Image APIs are in the `image.openshift.io/v1` API group

