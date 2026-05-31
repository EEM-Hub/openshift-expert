---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/authorization_apis/tokenreview-authentication-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-authorization_apis-tokenr.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:26



## Overview
The TokenReview resource (`authentication.k8s.io/v1`) is a Kubernetes API object used to authenticate a bearer token and resolve it to a known user. OpenShift exposes TokenReview through both the standard Kubernetes endpoint and an OpenShift-specific OAuth endpoint. TokenReview requests may be cached by the webhook token authenticator plugin in the kube-apiserver.

## Key Concepts
- **TokenReview** is a `POST`-only API — it validates a token and returns user identity information; it does not create persistent resources.
- The `spec` field is **required** and contains the opaque bearer token to validate.
- **Audiences**: Both `spec` and `status` carry an `audiences` field. The spec declares which audiences the token should be valid for; the status returns the intersection of requested and actual audiences.
- If no audiences are specified in the spec, the default audience is the Kubernetes API server itself.
- The `status.authenticated` boolean indicates whether the token mapped to a known user.
- `status.user` returns resolved identity: `username`, `uid`, `groups`, and optional `extra` key-value pairs.
- A `uid` uniquely identifies a user across time — if a user is deleted and recreated with the same name, the UID will differ.

## Commands and Syntax
**API Endpoints (POST only):**
- `/apis/authentication.k8s.io/v1/tokenreviews` — standard Kubernetes endpoint
- `/apis/oauth.openshift.io/v1/tokenreviews` — OpenShift OAuth endpoint

**Query Parameters:**
- `dryRun=All` — process all stages without persisting (though TokenReview is non-mutating anyway)
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict`

**Response Codes:** 200 OK, 201 Created, 202 Accepted, 401 Unauthorized

**Example spec structure:**
```yaml
apiVersion: authentication.k8s.io/v1
kind: TokenReview
spec:
  token: "<bearer-token>"
  audiences:
    - "https://kubernetes.default.svc"
```

## Relationships
- **Authentication & Authorization chain**: TokenReview is the programmatic way to verify tokens, used by webhook token authenticators and API server authentication plugins.
- **OAuth tokens**: The OpenShift-specific endpoint (`oauth.openshift.io/v1`) ties into OpenShift's OAuth server and OAuth access tokens.
- **ServiceAccount tokens**: Projected service account tokens can be validated via TokenReview with audience restrictions.
- **RBAC**: After TokenReview resolves identity, authorization decisions (via SubjectAccessReview, Roles, ClusterRoles) use the returned user/group info.
- Related APIs: **SubjectAccessReview** (authorization check), **SelfSubjectAccessReview**, **OAuthAccessToken**.

## Exam-Relevant Points
- TokenReview has **two endpoints** in OpenShift: the Kubernetes-native one and the OpenShift OAuth one.
- The `spec` field is the only **required** field on the TokenReview object.
- `status.authenticated = true` with an empty `status.audiences` means the token is valid for the Kubernetes API server audience specifically.
- Audience-aware clients **must** validate that a compatible audience is returned in `status.audiences`.
- TokenReview results **may be cached** by the webhook token authenticator — this is a performance and security consideration.
- The API group is `authentication.k8s.io/v1` (Kubernetes-native) or `oauth.openshift.io/v1` (OpenShift).

