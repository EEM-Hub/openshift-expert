---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/imagestreamtag-image-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-imagestreamtag.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:34



## Overview

ImageStreamTag (`image.openshift.io/v1`) is an OpenShift API resource that represents an image retrieved by tag name from an ImageStream. It provides the primary interface for interacting with tags and images within an image stream, showing the most recently successfully tagged, imported, or pushed image. Deleting an ImageStreamTag clears both the status and spec fields of the associated image stream tag.

## Key Concepts

- **ImageStreamTag** is the recommended way for end users to access images (not the Image resource directly, which is for cluster admins and integrations)
- The image shown is the **most recently successfully** tagged, imported, or pushed image; if an import is in progress or failed, the previous image is shown
- **Compatibility level 1**: Stable within a major release for minimum 12 months or 3 minor releases
- Required fields: `tag`, `generation`, `lookupPolicy`, `image`
- **Image objects are immutable** — named by a hash of their contents; any change produces a new name
- **lookupPolicy.local**: When true, replaces docker short image references (e.g., "mysql") with the image ID from the image stream, avoiding remote registry lookups; only works within the current namespace
- **tag.referencePolicy.type**: Controls pull-spec generation — `Source` (default, uses original location) or `Local` (points to integrated registry, enables credential management at namespace level and layer mirroring)
- **tag.importPolicy.scheduled**: Enables periodic re-import to keep the tag up to date
- **tag.importPolicy.insecure**: Allows bypassing certificate verification or using HTTP for import
- **tag.reference**: When true, the tag will NOT be imported (default is false = will be imported)
- **generation** tracking: When tag spec generation differs from status generation, an import is in progress

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/image.openshift.io/v1/imagestreamtags` | GET (list all) |
| `/apis/image.openshift.io/v1/namespaces/{namespace}/imagestreamtags` | GET (list), POST (create) |
| `/apis/image.openshift.io/v1/namespaces/{namespace}/imagestreamtags/{name}` | GET, PUT, PATCH, DELETE |

**Common `oc` equivalents:**
```bash
oc get imagestreamtag -n <namespace>
oc describe istag <imagestream>:<tag> -n <namespace>
oc delete istag <imagestream>:<tag> -n <namespace>
oc tag <source> <imagestream>:<tag>
```

**Query parameters for write operations:** `dryRun` (set to `All` for dry run), `fieldValidation` (`Ignore`, `Warn`, `Strict`)

## Relationships

- **ImageStream**: Parent resource; ImageStreamTag retrieves a single tag's image from it
- **ImageStreamImage**: Alternative accessor — retrieves image by digest rather than tag
- **Image**: The underlying immutable image object (cluster-scoped, admin-level resource)
- **ImageSignature**: Nested within Image; enables image verification and cluster-wide policy enforcement
- **DeploymentConfig / Build triggers**: `referencePolicy` controls how image pull specs are resolved in triggers
- **Integrated container image registry**: `Local` reference policy proxies pulls through the internal registry
- **TagImportPolicy**: Controls scheduled imports and insecure connections to external registries

## Exam-Relevant Points

- **Deleting an ImageStreamTag clears both status and spec** — it does not just remove the status
- **lookupPolicy.local=true** enables local image resolution without contacting external registries; scoped to the current namespace only
- **referencePolicy type `Local`** allows namespace-level credential management and enables image layer mirroring so images remain available if the upstream registry goes down
- **tag.reference=true** means the tag is NOT imported (it's a reference-only pointer)
- **scheduled import** (`importPolicy.scheduled: true`) enables periodic checking and re-import of external tags
- The **generation** field mechanism: user changes increment generation; the importer detects generation mismatch to trigger imports; setting generation to 0 forces a re-import
- Image manifests support **manifest lists** (multi-architecture) with per-manifest architecture and OS fields
- API group is `image.openshift.io/v1`, not core Kubernetes — this is OpenShift-specific

