---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/imagesignature-image-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-imagesignature.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:31

## Overview
The ImageSignature resource (`image.openshift.io/v1`) holds a cryptographic signature for a container image in OpenShift. It enables verification of image identity and claims, supporting cluster-wide policies that restrict which images are allowed to run. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts
- **ImageSignature** is an opaque binary blob (`content`) paired with a `type` descriptor — both are required fields.
- The signature can embed **signed claims** (key-value string pairs) and an **imageIdentity** (human-readable string like a pull spec, e.g. `registry.access.redhat.com/rhel7/rhel:7.2`).
- **SignatureCondition** tracks the state of a signature with `type` (Complete or Failed) and `status` (True, False, Unknown).
- **issuedBy** (SignatureIssuer) identifies who issued the signing certificate/key (commonName, organization).
- **issuedTo** (SignatureSubject) identifies who created the signature; requires `publicKeyID` — at least 64 lowest bits of the public key fingerprint (e.g. `0x685ebe62bf278440`).
- Server-side parses informative fields from the signature content; mandatory fields (`type`, `content`) must be parsed by clients doing verification.

## Commands and Syntax

**API Endpoints:**

| Method | Endpoint | Action |
|--------|----------|--------|
| `POST` | `/apis/image.openshift.io/v1/imagesignatures` | Create an ImageSignature |
| `DELETE` | `/apis/image.openshift.io/v1/imagesignatures/{name}` | Delete an ImageSignature |

**Query Parameters:**
- `dryRun=All` — process all dry-run stages without persisting changes.
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (default pre-v1.23), `Warn` (default v1.23+), `Strict` (reject with BadRequest).

**Response Codes (POST):** 200 OK, 201 Created, 202 Accepted, 401 Unauthorized.
**Response Codes (DELETE):** 200 OK, 202 Accepted, 401 Unauthorized.

## Relationships
- Part of the **Image APIs** group under `image.openshift.io/v1`, alongside Image, ImageStream, and ImageStreamTag resources.
- Directly supports **cluster-wide image policy** enforcement — signatures are checked to determine whether images meet trust requirements.
- Relates to **image content trust** and **container image signing** workflows (e.g., signing images with GPG keys and verifying them before deployment).
- Connects to **ImageStream** resources, which reference images that may carry signatures.

## Exam-Relevant Points
- Required fields are `type` and `content`; `issuedTo` also requires `publicKeyID`.
- The API group is `image.openshift.io/v1` — an OpenShift-specific extension, not upstream Kubernetes.
- Only two operations are exposed: **POST** (create) and **DELETE** — there is no PATCH/PUT (signatures are immutable once created).
- Signature conditions have exactly two types: **Complete** and **Failed**.
- `fieldValidation` default changed at Kubernetes v1.23 from `Ignore` to `Warn`.
- Image signatures enable enforcing that only **signed, trusted images** run in a cluster — a key security control.

