---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/oauth_apis/oauthclientauthorization-oauth-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-oauth_apis-oauthclientaut.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:02



## Overview
OAuthClientAuthorization is an OpenShift API resource (`oauth.openshift.io/v1`) that represents an authorization grant created by an OAuth client for a specific user. It records which user authorized which OAuth client and what scopes were granted, serving as the link between users and the OAuth clients they have approved.

## Key Concepts
- **OAuthClientAuthorization** describes an authorization created by an OAuth client — it is the record that user X granted OAuth client Y specific permissions
- Compatibility level 1: stable within a major release for minimum 12 months or 3 minor releases
- The resource is **cluster-scoped** (no namespace in the API path)
- Key fields:
  - `clientName` — references the OAuthClient that created the authorization
  - `userName` — the user who authorized the client
  - `userUID` — unique UID for the user; **both userName and userUID must match** for the authorization to be valid
  - `scopes` — array of granted scope strings
- The `watch` endpoints are **deprecated** — use the `watch` query parameter with list operations instead

## Commands and Syntax
```bash
# List all OAuthClientAuthorizations
oc get oauthclientauthorizations

# API endpoints
GET    /apis/oauth.openshift.io/v1/oauthclientauthorizations
POST   /apis/oauth.openshift.io/v1/oauthclientauthorizations
DELETE /apis/oauth.openshift.io/v1/oauthclientauthorizations

# Single resource operations
GET    /apis/oauth.openshift.io/v1/oauthclientauthorizations/{name}
PUT    /apis/oauth.openshift.io/v1/oauthclientauthorizations/{name}
PATCH  /apis/oauth.openshift.io/v1/oauthclientauthorizations/{name}
DELETE /apis/oauth.openshift.io/v1/oauthclientauthorizations/{name}
```

- Supports `dryRun=All` parameter on mutating operations
- Supports `fieldValidation` (Ignore/Warn/Strict) on create, update, and patch operations

## Relationships
- **OAuthClient** — the `clientName` field references an OAuthClient resource; the authorization is meaningless without a corresponding client
- **OAuthAccessToken / OAuthAuthorizeToken** — authorizations enable the issuance of access and authorize tokens
- **User/Identity** — `userName` and `userUID` tie the authorization to the OpenShift user system
- Part of the broader **OpenShift OAuth server** subsystem that handles authentication and token management

## Exam-Relevant Points
- OAuthClientAuthorization is cluster-scoped, not namespaced
- Both `userName` AND `userUID` must match for an authorization to be valid — knowing just the username is insufficient
- The `scopes` field is an array of strings representing granted permissions
- The API group is `oauth.openshift.io/v1`
- Deleting an OAuthClientAuthorization effectively revokes the user's authorization for that OAuth client
- The dedicated watch endpoints are deprecated in favor of the `watch` query parameter on list operations

