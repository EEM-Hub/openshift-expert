---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/oauth_apis/oauthaccesstoken-oauth-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-oauth_apis-oauthaccesstok.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:01

## Overview
The OAuthAccessToken resource (`oauth.openshift.io/v1`) represents an OAuth access token in OpenShift. It is a cluster-scoped object that stores token metadata including the associated user, client, scopes, expiration, and inactivity timeout. Token names are SHA-256 hashes of the actual token value, encoded in URL-safe unpadded base64 (RFC 4648), prefixed with `sha256~`.

## Key Concepts
- **Token naming**: The resource name is derived by SHA-256 hashing the raw token, then base64url-encoding the result with a `sha256~` prefix. Names must be at least 32 characters, and cannot contain `/` or `%`.
- **Compatibility level 1**: Stable within a major release for at least 12 months or 3 minor releases.
- **Key fields**:
  - `authorizeToken` — the OAuthAuthorizeToken that authorized this access token
  - `clientName` — references the OAuthClient that created the token
  - `expiresIn` — seconds from creation until expiration
  - `inactivityTimeoutSeconds` — idle timeout; automatically incremented on token use
  - `scopes` — array of requested OAuth scopes
  - `userName` / `userUID` — the identity associated with the token
  - `redirectURI` — the redirect URI associated with the token
  - `refreshToken` — optional value for token renewal

## Commands and Syntax
```bash
# List all OAuth access tokens
oc get oauthaccesstokens

# Delete a specific token (revoke access)
oc delete oauthaccesstoken sha256~<encoded-hash>

# Delete all tokens for cleanup
oc delete oauthaccesstokens --all
```

**API endpoints**:
| Endpoint | Methods |
|----------|---------|
| `/apis/oauth.openshift.io/v1/oauthaccesstokens` | GET (list), POST (create), DELETE (collection) |
| `/apis/oauth.openshift.io/v1/oauthaccesstokens/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/oauth.openshift.io/v1/watch/oauthaccesstokens` | GET (deprecated — use `watch` param instead) |

**Supported parameters**: `dryRun` (for write operations), `fieldValidation` (Ignore/Warn/Strict for unknown/duplicate fields).

## Relationships
- **OAuthAuthorizeToken** — the `authorizeToken` field links back to the authorization code that produced this access token (OAuth authorization code flow).
- **OAuthClient** — `clientName` references the registered OAuth client.
- **OAuthClientAuthorization** — tracks user-level grants to clients; access tokens are issued based on these authorizations.
- **OAuth server / identity providers** — tokens are issued by the built-in OpenShift OAuth server after authentication against configured identity providers.
- **User/Identity resources** — `userName` and `userUID` tie the token to a specific OpenShift user.

## Exam-Relevant Points
- Token names use `sha256~` prefix — this is how tokens appear when listed via `oc get oauthaccesstokens`.
- `inactivityTimeoutSeconds` is automatically incremented on use — this implements sliding session expiry, not fixed expiry.
- `expiresIn` is measured in seconds from `CreationTimestamp` — it defines the absolute maximum token lifetime.
- Deleting an OAuthAccessToken object effectively revokes that user's session/token.
- The API group is `oauth.openshift.io/v1` — this is an OpenShift-specific API, not upstream Kubernetes.
- The watch endpoints are deprecated; use the `watch` query parameter on list operations instead.
- `fieldValidation` default changed at Kubernetes v1.23: before v1.23 it was `Ignore`, from v1.23+ it is `Warn`.

