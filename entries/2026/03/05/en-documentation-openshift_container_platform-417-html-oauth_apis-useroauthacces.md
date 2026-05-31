---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/oauth_apis/useroauthaccesstoken-oauth-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-oauth_apis-useroauthacces.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:02

## Overview
The UserOAuthAccessToken is a virtual resource in OpenShift's OAuth API (`oauth.openshift.io/v1`) that mirrors OAuthAccessTokens to the user for whom the access token was issued. It provides a user-scoped view of OAuth access tokens, allowing users to list, read, watch, and delete their own tokens via the Kubernetes-style API.

## Key Concepts
- **Virtual resource**: UserOAuthAccessToken is not a standalone stored object — it mirrors data from OAuthAccessTokens, scoped to the requesting user
- **API group**: `oauth.openshift.io/v1`
- **Object type**: `object`
- **Token lifecycle fields**:
  - `expiresIn` — seconds from creation until token expiry
  - `inactivityTimeoutSeconds` — idle timeout that auto-increments on use
- **Token relationships**:
  - `authorizeToken` — the authorization token that granted this access token
  - `clientName` — the OAuth client that created the token
  - `refreshToken` — optional value used to renew the token
- **Scopes**: tokens carry an array of requested OAuth scopes
- **User identity**: tracked via both `userName` and `userUID`

## Commands and Syntax

**API Endpoints:**

| Method | Endpoint | Action |
|--------|----------|--------|
| `GET` | `/apis/oauth.openshift.io/v1/useroauthaccesstokens` | List/watch all user tokens |
| `GET` | `/apis/oauth.openshift.io/v1/useroauthaccesstokens/{name}` | Read a specific token |
| `DELETE` | `/apis/oauth.openshift.io/v1/useroauthaccesstokens/{name}` | Delete a specific token |

**Delete supports `dryRun` parameter** with valid value `All`.

**Deprecated watch endpoints** exist at `/apis/oauth.openshift.io/v1/watch/useroauthaccesstokens` — use the `watch` parameter on list operations instead.

## Relationships
- **OAuthAccessToken**: UserOAuthAccessToken mirrors these, filtered to the authenticated user
- **OAuthClient**: Referenced by `clientName` — the client application that requested the token
- **OAuthAuthorizeToken**: Referenced by `authorizeToken` — the authorization code flow linkage
- **OAuth identity providers**: Tokens are the end result of authentication flows configured via OAuth identity providers
- **RBAC/Scopes**: The `scopes` field determines what the token is authorized to do

## Exam-Relevant Points
- UserOAuthAccessToken is a **virtual** (not directly stored) resource — it's a user-scoped projection of OAuthAccessTokens
- Users can **delete** their own access tokens via this API (token revocation)
- Tokens have both **absolute expiry** (`expiresIn`) and **inactivity timeout** (`inactivityTimeoutSeconds`)
- The inactivity timeout **auto-increments** when the token is used
- The `/watch/` endpoints are **deprecated** — use the `watch` query parameter on list operations instead
- API group is `oauth.openshift.io/v1`, not core Kubernetes

