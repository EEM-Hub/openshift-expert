---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images/managing-images
source: sources/en-documentation-openshift_container_platform-417-html-images-managing-images.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:38

## Overview

This page covers managing container images in OpenShift Container Platform 4.17, including image streams as an abstraction layer over container images, tagging images within image streams, configuring image pull policies, and using image pull secrets for authentication with registries. Image streams are central to OpenShift's CI/CD automation, enabling builds and deployments to watch for and react to image changes.

## Key Concepts

- **Image Streams** provide an abstraction layer over container images; builds and deployments can "watch" them and automatically trigger when images change
- **Image tags** are mutable pointers within an image stream that point to immutable SHA digests; multiple tags can point to the same digest
- **Permanent tags** point to a specific image and do not change when the source changes (default behavior of `oc tag`)
- **Tracking tags** (`--alias=true`) automatically update when the source tag changes; only work within a single image stream (cross-image-stream aliases produce an error)
- **Three image reference types:**
  - `ImageStreamTag` — mutable, human-readable: `<stream>:<tag>`
  - `ImageStreamImage` — immutable digest: `<stream>@<sha256:digest>`
  - `DockerImage` — external registry reference: `<registry>/<namespace>/<image>:<tag>`
- `ImageStreamImage` objects are created automatically on import/tag; never explicitly defined
- **imagePullPolicy values:** `Always`, `IfNotPresent`, `Never`
- **Default imagePullPolicy behavior:** `:latest` tag → `Always`; any other tag → `IfNotPresent`
- **Pull secrets** store registry credentials; Docker uses `~/.docker/config.json`, Podman uses `~/.config/containers/auth.json`
- The `system:image-puller` role grants cross-project image access
- The global cluster `pullSecret` object enables access to `quay.io` and `registry.redhat.io`
- If pulling from image streams in the same project, the pod service account already has correct permissions

## Commands and Syntax

```bash
# Tag an image (permanent tag — default)
oc tag ruby:2.0 ruby:static-2.0

# Create a tracking tag (auto-updates when source changes)
oc tag --alias=true ruby:2.0 ruby:latest

# Scheduled re-import of a tag
oc tag <source> <stream>:<tag> --scheduled=true

# Reference-only tag (not imported, points to source location)
oc tag <source> <stream>:<tag> --reference

# Skip TLS verification for insecure registries
oc tag <source> <stream>:<tag> --insecure

# Use local reference policy (pull-through integrated registry)
oc tag <source> <stream>:<tag> --reference-policy=local

# Remove a tag from an image stream
oc delete istag/ruby:latest
oc tag -d ruby:latest

# Grant cross-project image pull (specific service account)
oc policy add-role-to-user system:image-puller \
    system:serviceaccount:project-a:default --namespace=project-b

# Grant cross-project image pull (all SAs in a project)
oc policy add-role-to-group system:image-puller \
    system:serviceaccounts:project-a --namespace=project-b

# Create pull secret from Docker config
oc create secret generic <name> \
    --from-file=.dockerconfigjson=<path/.docker/config.json> \
    --type=kubernetes.io/dockerconfigjson

# Create pull secret from Podman config
oc create secret generic <name> \
    --from-file=<path/.config/containers/auth.json> \
    --type=kubernetes.io/podmanconfigjson

# Create pull secret from credentials directly
oc create secret docker-registry <name> \
    --docker-server=<server> --docker-username=<user> \
    --docker-password=<pass> --docker-email=<email>

# Link pull secret to service account
oc secrets link default <pull_secret_name> --for=pull
```

## Relationships

- **Builds & Deployments** — watch image streams and auto-trigger on tag changes
- **CI/CD Pipelines** — image streams are the primary automation mechanism
- **Image Pruning** — tag naming conventions directly affect garbage collection; overly specific tags (e.g., `v2.0.1-may-2019`) prevent pruning and can fill etcd
- **RBAC** — `system:image-puller` role controls cross-project image access
- **Internal Registry** — `--reference-policy=local` enables pull-through from the integrated registry
- **Service Accounts** — pull secrets are linked to service accounts; pods use the SA's pull secrets
- **etcd** — excessive image stream tag metadata from overly specific tags impacts etcd storage

## Exam-Relevant Points

- **Default `oc tag` behavior creates permanent tags** (pinned to image ID); use `--alias=true` for tracking tags
- **Tracking tags (`--alias=true`) only work within a single image stream** — cross-image-stream aliases error
- **Default imagePullPolicy:** `:latest` → `Always`; all other tags → `IfNotPresent`
- **Cross-project image access:** bind `system:image-puller` role to `system:serviceaccount:<project>:<sa>` in the target namespace
- **Two ways to delete image stream tags:** `oc delete istag/<name>:<tag>` or `oc tag -d <name>:<tag>`
- **Pull secret types:** `kubernetes.io/dockerconfigjson` (Docker) vs `kubernetes.io/podmanconfigjson` (Podman)
- **Link pull secrets to SA:** `oc secrets link <sa> <secret> --for=pull`
- **When no tag is specified** in a `DockerImage` reference, `:latest` is assumed
- **`--scheduled=true`** enables periodic re-import of a tag from an external registry
- **`--reference-policy=local`** forces pulls through the integrated registry and enables pulling from insecure registries without `--insecure` on the container runtime
- **Tag naming best practice:** use broad mutable tags (e.g., `v2.0`) over specific immutable ones (e.g., `v2.0.1-may-2019`) to enable proper image pruning

