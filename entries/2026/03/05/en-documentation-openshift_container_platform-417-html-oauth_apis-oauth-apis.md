---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/oauth_apis/oauth-apis
source: sources/en-documentation-openshift_container_platform-417-html-oauth_apis-oauth-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:00

## Overview
This page documents the OAuth API resources available in OpenShift Container Platform 4.17 under the `oauth.openshift.io/v1` API group. These resources manage OAuth-based authentication and authorization tokens, clients, and client authorizations within the cluster.

## Key Concepts
- **OAuthAccessToken** — Represents an OAuth access token. Token names must be prefixed with `sha256~`, cannot contain `/` or `%` characters, and must be at least 32 characters long. The name is derived by SHA-256 hashing the actual token value and encoding it with URL-safe unpadded base64 (RFC4648).
- **OAuthAuthorizeToken** — Represents an OAuth authorization token (the intermediate token in the OAuth authorization code flow).
- **OAuthClientAuthorization** — Describes an authorization grant created by an OAuth client (tracks which scopes a user has approved for a given client).
- **OAuthClient** — Describes a registered OAuth client that can request tokens.
- **UserOAuthAccessToken** — A virtual (non-persisted) resource that mirrors OAuthAccessTokens, scoped to the user the token was issued for. Allows users to view/manage their own tokens.
- All five resources are **Compatibility level 1**: stable within a major release for a minimum of 12 months or 3 minor releases.
- All resources are of type `object` and belong to API group `oauth.openshift.io/v1`.

## Commands and Syntax
```bash
# List OAuth access tokens
oc get oauthaccesstokens

# List OAuth clients
oc get oauthclients

# List OAuth client authorizations
oc get oauthclientauthorizations

# Delete a specific access token
oc delete oauthaccesstoken sha256~<token-hash>

# View a user's own tokens (virtual resource)
oc get useroauthaccesstokens
```

## Relationships
- **OAuth server** — These API objects are managed by the built-in OpenShift OAuth server (configured via the cluster `OAuth` resource).
- **Identity providers** — OAuth tokens are issued after authentication through configured identity providers (LDAP, HTPasswd, OIDC, etc.).
- **RBAC** — OAuthClient objects determine redirect URIs and grant methods; cluster admins manage these while users interact via OAuthClientAuthorization and UserOAuthAccessToken.
- **`oc login`** — The `oc login` flow creates OAuthAccessToken objects behind the scenes.
- **Token lifecycle** — OAuthAuthorizeTokens are short-lived intermediaries exchanged for OAuthAccessTokens.

## Exam-Relevant Points
- Token names use the format `sha256~<base64-hash>` — know this naming convention.
- The five OAuth API resources and their purposes (access token, authorize token, client, client authorization, user access token).
- All OAuth resources live in the `oauth.openshift.io/v1` API group.
- UserOAuthAccessToken is a **virtual resource** — it mirrors real OAuthAccessTokens but is scoped to the token's owner.
- Compatibility level 1 guarantees stability for at least 12 months or 3 minor releases.
- Understanding the distinction between OAuthClient (the registered application) and OAuthClientAuthorization (the user's grant to that application) is important.

