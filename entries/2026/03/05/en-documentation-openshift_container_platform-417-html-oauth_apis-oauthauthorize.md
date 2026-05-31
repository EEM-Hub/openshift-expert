---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/oauth_apis/oauthauthorizetoken-oauth-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-oauth_apis-oauthauthorize.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:01



## Overview
The OAuthAuthorizeToken resource (`oauth.openshift.io/v1`) represents an OAuth authorization token in OpenShift. It is part of the OAuth authorization code flow, serving as the intermediate authorization code that a client exchanges for an access token. It tracks the client, user, scopes, redirect URI, expiration, and supports PKCE (RFC 7636) via code challenge fields.

## Key Concepts
- **API Group/Version**: `oauth.openshift.io/v1` — OpenShift-specific OAuth API, not upstream Kubernetes
- **Compatibility Level 1**: Stable within a major release for minimum 12 months or 3 minor releases
- **Resource type**: `OAuthAuthorizeToken` (object)
- **Purpose**: Represents the authorization code in an OAuth 2.0 authorization code grant flow
- **Key fields**:
  - `clientName` — references the OAuthClient that initiated the authorization
  - `userName` / `userUID` — identifies the user; **both must match** for the token to be valid
  - `scopes` — array of requested OAuth scopes
  - `redirectURI` — the redirect URI associated with this authorization
  - `expiresIn` — seconds from creation until expiration
  - `state` — state parameter from the original OAuth request
- **PKCE support**: `codeChallenge` and `codeChallengeMethod` fields implement RFC 7636

## Commands and Syntax
```bash
# List all authorize tokens
GET /apis/oauth.openshift.io/v1/oauthauthorizetokens

# Create an authorize token
POST /apis/oauth.openshift.io/v1/oauthauthorizetokens

# Delete collection
DELETE /apis/oauth.openshift.io/v1/oauthauthorizetokens

# Read a specific token
GET /apis/oauth.openshift.io/v1/oauthauthorizetokens/{name}

# Update a specific token (full replace)
PUT /apis/oauth.openshift.io/v1/oauthauthorizetokens/{name}

# Partial update
PATCH /apis/oauth.openshift.io/v1/oauthauthorizetokens/{name}

# Delete a specific token
DELETE /apis/oauth.openshift.io/v1/oauthauthorizetokens/{name}
```

- **dryRun** parameter: Valid value is `All` — processes all dry run stages without persisting
- **fieldValidation** parameter: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fails on unknown/duplicate fields)
- Watch endpoints exist but are **deprecated** — use the `watch` parameter on list operations instead

## Relationships
- **OAuthClient** (`oauth.openshift.io/v1`): `clientName` field references the client that created this token
- **OAuthAccessToken**: The authorize token is exchanged for an access token in the OAuth code flow
- **OAuthClientAuthorization**: Tracks user-granted permissions to OAuth clients
- **OpenShift OAuth server**: Built-in OAuth server manages the lifecycle of these tokens
- **Identity providers**: Users authenticated via identity providers receive these tokens during OAuth flows

## Exam-Relevant Points
- OAuthAuthorizeToken is an **OpenShift-specific** resource (not standard Kubernetes)
- Both `userName` and `userUID` must match for token validity — dual verification
- PKCE (RFC 7636) is supported via `codeChallenge` and `codeChallengeMethod`
- The `/watch/` endpoints are **deprecated** — use `?watch=true` query parameter on list endpoints instead
- `expiresIn` is measured in **seconds from creation time**, not an absolute timestamp
- The `scopes` field is an array of strings defining what the token authorizes
- This is a **cluster-scoped** resource (no namespace in the API path)

