---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/registry/registry-overview
source: sources/en-documentation-openshift_container_platform-417-html-registry-registry-overvie.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:36

## Overview
OpenShift Container Platform includes an integrated container image registry that runs as a standard workload on the cluster, managed by an infrastructure Operator. The platform can also work with external registries (Red Hat Quay, registry.redhat.io, third-party registries) to pull and push images, with authentication support for private repositories.

## Key Concepts
- **Integrated image registry**: Built-in registry that runs on the cluster as a standard workload, managed by the Image Registry Operator
- **Image data storage is split**: actual image data goes to configurable storage (cloud storage or filesystem volume); image metadata is stored as standard API resources (images and image streams)
- **Image notifications**: The integrated registry sends notifications to the cluster when new images are pushed, triggering build and deployment reactions
- **Third-party registries** do NOT provide the same image notification support — OCP fetches tags only at image stream creation time; must manually refresh with `oc import-image`
- **registry.redhat.io**: Authentication-required registry hosting all Red Hat container images; all OCP clusters must be configured to use it
- **Quay.io**: Public Red Hat Quay instance serving most container images and Operators to OCP clusters
- **Mirror registry**: Holds mirrors of OCP images (used for disconnected/air-gapped installs)
- **Authentication methods for registry.redhat.io**: authentication tokens (service accounts — only supported method for production) and web username/password (not supported for production)

## Commands and Syntax
```bash
# Authenticate to Red Hat registry
podman login registry.redhat.io

# Pull an image from Red Hat registry
podman pull registry.redhat.io/<repository_name>

# Refresh tags from a third-party registry
oc import-image <stream>
```

## Relationships
- **Image Registry Operator** — configures and manages the integrated registry
- **Image streams** — metadata resources that point to images; all default image streams point to registry.redhat.io using the installation pull secret
- **Cluster authentication/authorization** — the integrated registry integrates with cluster RBAC to control who can create/retrieve images
- **Builds and deployments** — react automatically to new image notifications from the integrated registry
- **Pull secrets** — installation pull secret authenticates to registry.redhat.io; credentials must exist in the `openshift` namespace (for image stream imports) and on the host (for Kubernetes image pulls)

## Exam-Relevant Points
- The integrated registry is managed by an **infrastructure Operator** (Image Registry Operator)
- Image metadata is stored as **standard API resources** (images and image streams), not in the registry storage itself
- Third-party registries require `oc import-image <stream>` to refresh tags — no automatic notifications
- **registry.redhat.io** requires authentication; **token-based auth (service accounts)** is the only production-supported method
- Credentials for registry.redhat.io must be placed in **two locations**: the `openshift` namespace and the host
- The integrated registry can be **scaled up/down** like any other cluster workload — no special infrastructure provisioning needed
- **Quay.io** is the public registry serving most OCP images and Operators

