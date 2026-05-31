---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images/overview-of-images
source: sources/en-documentation-openshift_container_platform-417-html-images-overview-of-images.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:38

## Overview
This page covers the foundational concepts of container images, image registries, image streams, and containers in OpenShift Container Platform 4.17. It explains how these components work together to package, distribute, version, and deploy containerized applications across a cluster.

## Key Concepts

- **Container images** are binaries containing all requirements to run a single container; they enable consistent deployment across multiple hosts
- **Image registry** is a content server that stores and serves container images; Red Hat provides `registry.redhat.io`, and OCP has its own integrated registry
- **Image repository** is a collection of related container images and tags (e.g., `docker.io/openshift/jenkins-2-centos7`)
- **Image tags** are mutable, human-readable labels pointing to immutable SHA digests; multiple tags can point to the same digest
- **Image IDs** are immutable SHA codes that uniquely identify an image (e.g., `@sha256:ab312bda324`)
- **Containers** are isolated running instances of images; they are the basic units of OCP applications, typically providing a single microservice
- **Image streams** are an OCP abstraction for referencing container images — they do not contain actual image data but present a virtual view of related images
- **Image stream tags** are named pointers to images within image streams
- **Image stream images** are API objects that retrieve specific images by SHA from image streams
- **Image stream triggers** fire actions (builds, deployments) when image stream tags change
- **Cluster Samples Operator** manages sample image streams and templates in the `openshift` namespace

## Commands and Syntax

- **Tagging images in image streams:** `oc tag` (operates on image streams, analogous to `podman tag` / `docker tag`)
- **Tag syntax for external registry:** `registry.access.redhat.com/openshift3/jenkins-2-rhel7:v3.11.59-2`
- **Tag syntax for local image stream:** `jenkins:latest`
- **Image ID reference syntax:** `docker.io/openshift/jenkins-2-centos7@sha256:ab312bda324`
- **Building images:** Use `podman` or `docker` CLI, or OCP builder images that add code/config to existing images

## Relationships

- **Builds and Deployments** reference image stream tags (not repositories directly); OCP resolves the tag to an exact image ID at build/deploy time
- **Image stream triggers** connect image updates to automated builds and deployments
- **Cluster Samples Operator** populates default image streams and templates at cluster startup
- **etcd** stores image stream metadata alongside other cluster information
- **OCI and Docker standards** underpin the container format; OCP orchestrates these across multi-host installations
- **Kubernetes resources** can consume image streams via special annotations

## Exam-Relevant Points

- Image streams do **not** contain actual image data — they are an abstraction layer
- Tags are **mutable** pointers; image IDs (SHA digests) are **immutable**
- Builds and deployments point to **image stream tags**, not directly to registries
- If an image stream tag is not updated, builds/deployments continue using the previous known-good image even if the registry image changes
- Image streams can source images from: the integrated registry, external registries, or other image streams
- The `oc tag` command manages tags within image streams (not local images)
- Image streams enable: automatic build/deployment triggers, rollback, periodic re-import, fine-grained access control, and cross-team image sharing
- The Cluster Samples Operator creates default samples in the `openshift` namespace during initial startup
- Containers are isolated — they only access resources defined in the image unless explicitly granted additional access
- Red Hat's container registry is `registry.redhat.io`

