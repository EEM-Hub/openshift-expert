---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/secretlist-image-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-secretlist-ima.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:35



## Overview
This page documents the `SecretList` resource in the `image.openshift.io/v1` API group, which represents a list of secrets associated with ImageStreams in OpenShift Container Platform 4.17.

## Key Concepts
- **SecretList** is an API object of type `object` that contains a list of `Secret` resources
- It belongs to the `image.openshift.io/v1` API group, linking it to OpenShift's image management subsystem
- The `items` field is the only required property and contains an array of Secret objects
- Standard Kubernetes list metadata (`ListMeta`) is included for pagination and resource versioning

## Commands and Syntax
**API Endpoint:**
```
GET /apis/image.openshift.io/v1/namespaces/{namespace}/imagestreams/{name}/secrets
```
- Reads the secrets associated with a specific ImageStream
- Returns `200 OK` with a `SecretList` body, or `401 Unauthorized`

**Example using oc/curl:**
```bash
# Get secrets for an imagestream
oc get --raw "/apis/image.openshift.io/v1/namespaces/myproject/imagestreams/mystream/secrets"
```

## Relationships
- **ImageStreams**: SecretList is a sub-resource of ImageStream — secrets are accessed via the ImageStream endpoint path
- **Secrets (core/v1)**: The items in the list are standard Kubernetes Secret objects used for image pull/push authentication
- **Image Pull Secrets**: These secrets typically store registry credentials needed for pulling images referenced by the ImageStream

## Exam-Relevant Points
- SecretList is accessed as a **sub-resource of ImageStream**, not as a standalone resource
- The API group is `image.openshift.io/v1` (not core/v1), indicating this is an OpenShift-specific extension
- The `items` field is the only **required** field
- This endpoint is **read-only** (only `GET` is defined) — secrets are managed through the core Secret API, not through this endpoint
- Understanding that ImageStreams can have associated secrets for registry authentication is important for troubleshooting image pull failures

