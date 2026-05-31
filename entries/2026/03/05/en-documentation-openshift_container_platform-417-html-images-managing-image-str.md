---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images/managing-image-streams
source: sources/en-documentation-openshift_container_platform-417-html-images-managing-image-str.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:37

## Overview

Image streams in OpenShift Container Platform provide an abstraction layer for referencing and managing container images without containing actual image data. They enable version tracking, automated builds and deployments through change triggers, and fine-grained access control over images stored in the integrated registry, external registries, or other image streams within the cluster.

## Key Concepts

- **Image streams** do not contain actual image data — they present a single virtual view of related images, similar to a repository
- **Image stream tags (istag)** are named pointers to an image in an image stream, formatted as `<imagestream-name>:<tag>`
- **Image stream images** reference a specific image ID within an image stream, formatted as `<imagestream-name>@<image-id>` (delimited by `@`)
- **Image stream mapping** is an advanced feature — the integrated registry automatically creates mappings when it receives new images, providing project, name, tag, and metadata
- Tags maintain a **history stack** — new images are placed at the top, enabling easy rollback to previous versions
- **Permanent tags** point to a specific version (e.g., Python 3.5); **tracking tags** follow another image stream tag like a symlink (e.g., `latest`)
- Tracking tags are limited to a single image stream and cannot reference other image streams
- The OpenShift `latest` tag behaves differently from Docker's `latest` — it points to another istag and is NOT automatically updated when newer versions are released
- Image stream metadata is stored in **etcd**
- Images in OpenShift are **immutable**; maximum image name length is **63 characters**
- Builds and deployments reference image stream tags, not repositories directly — OpenShift resolves the tag to an exact image SHA at build/deploy time
- If the istag is not updated, builds/deployments continue using the previous known-good image even if the upstream registry image changes

## Commands and Syntax

```bash
# Get general info about an image stream
oc describe is/<image-name>

# Get detailed info about a specific image stream tag
oc describe istag/<image-stream>:<tag-name>

# Check which architectures/OS an image stream tag supports
oc get istag <image-stream-tag> -ojsonpath="{range .image.dockerImageManifests[*]}{.os}/{.architecture}{'\n'}{end}"
```

**ImageStream object definition:**
```yaml
apiVersion: image.openshift.io/v1
kind: ImageStream
metadata:
  name: origin-ruby-sample
  namespace: test
spec: {}
status:
  dockerImageRepository: 172.30.56.218:5000/test/origin-ruby-sample
  tags:
  - items:
    - created: 2017-09-02T10:15:09Z
      dockerImageReference: <registry>/<namespace>/<name>@sha256:<digest>
      generation: 2
      image: sha256:<sha>
    tag: latest
```

**ImageStreamMapping object** (advanced — auto-created by registry):
```yaml
apiVersion: image.openshift.io/v1
kind: ImageStreamMapping
metadata:
  name: origin-ruby-sample
  namespace: test
tag: latest
image:
  dockerImageLayers: [...]
  dockerImageMetadata: { Architecture, Config, ... }
  dockerImageReference: <full-reference>
```

## Relationships

- **Builds & Deployments**: Image stream change triggers automatically invoke builds and deployments when an istag is updated
- **Integrated Registry**: Pushes to the integrated registry automatically create image stream mappings
- **External Registries**: Image streams can reference images from registry.redhat.io, quay.io, or any external registry
- **RBAC/Security**: Access to images is controlled through permissions on image stream objects; users without cluster-level image list permissions can still access images tagged in their project
- **S2I (Source-to-Image)**: Image stream mappings capture S2I build metadata (commit info, source location, builder image)
- **Periodic re-import**: Tags can be configured for periodic re-import from external sources, triggering downstream builds/deployments on change

## Exam-Relevant Points

- Image streams **do not contain actual image data** — they are references/pointers
- The format for image stream tags is `<name>:<tag>` (colon-separated); for image stream images it is `<name>@<sha256>` (at-sign separated)
- OpenShift `latest` tracking tag does **not** auto-update to the newest version — it must be manually updated
- Tracking tags cannot cross image stream boundaries
- Default/highly privileged projects (`default`, `kube-public`, `kube-system`, `openshift`, `openshift-infra`, `openshift-node`) should not run workloads — admission plugins like pod security admission and image reference resolution do not work in these projects
- The API group for image streams is `image.openshift.io/v1`
- `oc describe is/<name>` shows general image stream info; `oc describe istag/<name>:<tag>` shows detailed tag info
- Image stream tags maintain a history stack enabling **rollback** to previous image versions
- When a build/deployment references an istag, OpenShift resolves it to an **exact image SHA** — providing deterministic deployments

