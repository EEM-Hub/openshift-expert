---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/image_apis
source: sources/en-documentation-openshift_container_platform-421-html-image_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:41

## Overview
This is the landing page for the Image APIs reference in OpenShift Container Platform 4.21. It serves as an index to the detailed API object specifications for image-related resources. The page itself contains no substantive technical content beyond identifying the section.

## Key Concepts
- **Image APIs** are a distinct API group in OpenShift Container Platform (not present in upstream Kubernetes)
- OpenShift extends Kubernetes with image-related API objects for managing container images, image streams, and image metadata
- The key Image API resources (documented in sub-pages) typically include:
  - **Image** — represents a container image metadata object stored in the integrated registry
  - **ImageStream** — provides an abstraction over container image repositories, enabling tag-based references and automatic updates
  - **ImageStreamTag** — a named pointer to a specific image within an ImageStream
  - **ImageStreamImage** — references a specific image by digest within an ImageStream
  - **ImageStreamImport** — allows importing images from external registries into an ImageStream
  - **ImageStreamMapping** — (legacy) maps image metadata to an ImageStream
  - **ImageTag** — represents a tag in an image stream (newer API)

## Commands and Syntax
No commands or syntax are provided on this landing page. Sub-pages would contain the full API object schemas and `oc` CLI equivalents such as:
```bash
oc get imagestreams -n <namespace>
oc describe imagestream <name>
oc tag <source> <destination>
oc import-image <imagestream>
```

## Relationships
- **Builds** — BuildConfigs reference ImageStreams as inputs and outputs
- **Deployments** — DeploymentConfigs can trigger on ImageStream tag changes
- **Internal Registry** — Image APIs interact with the OpenShift integrated container registry
- **RBAC** — Image API access is governed by OpenShift roles and cluster roles
- **Pruning** — Image resources are subject to image pruning policies

## Exam-Relevant Points
- Image APIs are **OpenShift-specific extensions** — they do not exist in vanilla Kubernetes
- **ImageStreams** are a core differentiator of OpenShift vs. Kubernetes and are frequently tested
- Understanding the distinction between ImageStreamTag (by tag name) and ImageStreamImage (by digest) is important
- ImageStreams enable **automatic rollouts** when upstream images change — a key operational concept

