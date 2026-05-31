---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/imagestreamimport-image-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-imagestreamimp.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:33



## Overview

The ImageStreamImport resource (`image.openshift.io/v1`) provides a mechanism for users to discover and import container images from external registries into OpenShift's internal image stream system. It supports importing individual images or entire repositories, and allows previewing image metadata before committing the import. This is a Compatibility Level 1 API (stable for 12+ months or 3 minor releases).

## Key Concepts

- **ImageStreamImport** is a cluster-side API object with required `spec` and `status` fields
- Supports two import modes: **individual images** (`spec.images[]`) and **entire repositories** (`spec.repository`)
- The `spec.import` boolean controls whether the import actually happens or is just a dry-run/preview
- **TagImportPolicy** controls import behavior per-tag:
  - `importMode` — how to import the manifest
  - `insecure` — bypass certificate verification or use HTTP
  - `scheduled` — enable periodic re-import to keep tags current
- **TagReferencePolicy** controls how pull-specs are generated, with two modes:
  - `Source` (default) — use the original external registry location
  - `Local` — point to the integrated registry, which proxies pulls upstream; enables namespace-scoped credential management and local layer mirroring for offline resilience
- **Image** objects are immutable, named by content hash; any change produces a new Image
- End users access images via `imagestreamtags` or `imagestreamimages`, not the `images` resource directly
- Image signatures (`ImageSignature`) can verify identity and enforce cluster-wide policy on runnable images
- Manifest lists are supported — `dockerImageManifests[]` holds sub-manifests with architecture/OS metadata

## Commands and Syntax

```bash
# Import a single image into an image stream (CLI equivalent)
oc import-image mystream:latest --from=docker.io/library/nginx:latest --confirm

# Import an entire repository
oc import-image mystream --from=docker.io/library/nginx --all --confirm

# Dry-run / preview import (don't set spec.import=true)
oc import-image mystream:latest --from=docker.io/library/nginx:latest
```

API object structure (key fields):
```yaml
apiVersion: image.openshift.io/v1
kind: ImageStreamImport
metadata:
  name: mystream
  namespace: myproject
spec:
  import: true  # false = preview only
  images:
  - from:
      kind: DockerImage
      name: docker.io/library/nginx:latest
    to:
      name: latest
    importPolicy:
      scheduled: true
      insecure: false
    referencePolicy:
      type: Local
```

## Relationships

- **ImageStream** — the target that receives imported image references; ImageStreamImport creates/updates tags in an ImageStream
- **ImageStreamTag / ImageStreamImage** — end-user resources for accessing images within a stream
- **Builds & DeploymentConfigs** — consume image stream tags via image change triggers; referencePolicy affects how pull-specs resolve
- **Integrated Container Registry** — when `referencePolicy.type=Local`, the registry proxies and caches layers
- **Pull Secrets** — credentials in the namespace are used to authenticate against external registries during import
- **Image Signatures** — imported images may carry signatures used for cluster-wide admission policy

## Exam-Relevant Points

- `spec.import: true` triggers actual import; `false` is a metadata preview only
- Only `kind: DockerImage` is allowed as the `from` source
- `referencePolicy.type: Local` enables credential isolation (namespace-scoped secrets) and offline resilience (local layer mirroring) — know both benefits
- `scheduled: true` in `importPolicy` enables automatic periodic re-import of tags
- Images are immutable and content-addressed (named by hash)
- End users should use `imagestreamtags`/`imagestreamimages`, not the `images` resource
- `insecure: true` allows HTTP or skipping TLS verification during import
- Manifest lists support multi-architecture images with per-manifest `architecture` and `os` fields
- The `oc import-image` command is the CLI interface to this API
- Compatibility Level 1 guarantees stability within a major release

