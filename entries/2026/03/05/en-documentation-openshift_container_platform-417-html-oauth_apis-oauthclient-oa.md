---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/oauth_apis/oauthclient-oauth-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-oauth_apis-oauthclient-oa.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:01

## Overview
The OAuthClient resource (`oauth.openshift.io/v1`) defines an OAuth client registration in OpenShift. It controls how external and internal applications authenticate users via OAuth, specifying client secrets, redirect URIs, grant approval methods, token lifetimes, and scope restrictions.

## Key Concepts
- **OAuthClient** is a cluster-scoped resource (no namespace) that represents a registered OAuth client
- **Compatibility Level 1**: Stable within a major release for minimum 12 months or 3 minor releases
- **grantMethod** (required behavior): `auto` (auto-approve, for trusted clients) or `prompt` (ask user, for third-party clients)
- **secret**: The primary client secret; **additionalSecrets** allows rotation by supporting multiple valid secrets simultaneously
- **redirectURIs**: Whitelisted callback URIs the client may redirect to after authentication
- **respondWithChallenges**: When true, returns WWW-Authenticate challenges instead of redirects (useful for CLI/non-browser clients)
- **scopeRestrictions**: Controls which OAuth scopes the client may request; if any restriction matches a scope, it's allowed; if none match, it's denied
- **ClusterRoleScopeRestriction**: Restricts scopes to specific cluster roles and namespaces, with `allowEscalation` controlling whether escalating resources are permitted
- **accessTokenMaxAgeSeconds**: Overrides default token lifetime; `0` means no expiration
- **accessTokenInactivityTimeoutSeconds**: Overrides default inactivity timeout; `0` means never timeout; minimum non-zero value is 300 (5 minutes). Changing this does **not** retroactively affect existing tokens

## Commands and Syntax
```bash
# List all OAuthClients
oc get oauthclients

# Create an OAuthClient via API
# POST /apis/oauth.openshift.io/v1/oauthclients

# Get a specific OAuthClient
# GET /apis/oauth.openshift.io/v1/oauthclients/{name}

# Update (replace) an OAuthClient
# PUT /apis/oauth.openshift.io/v1/oauthclients/{name}

# Partially update
# PATCH /apis/oauth.openshift.io/v1/oauthclients/{name}

# Delete
# DELETE /apis/oauth.openshift.io/v1/oauthclients/{name}

# Delete collection
# DELETE /apis/oauth.openshift.io/v1/oauthclients
```

**API endpoints summary:**
| Endpoint | Methods |
|----------|---------|
| `/apis/oauth.openshift.io/v1/oauthclients` | GET, POST, DELETE |
| `/apis/oauth.openshift.io/v1/oauthclients/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/oauth.openshift.io/v1/watch/oauthclients` | GET (deprecated) |

**fieldValidation parameter values:** `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fail on unknown/duplicate fields)

## Relationships
- **OAuthAuthorizeToken / OAuthAccessToken**: Tokens issued to clients registered as OAuthClient resources
- **OAuth server configuration**: `accessTokenInactivityTimeoutSeconds` and `accessTokenMaxAgeSeconds` on OAuthClient override cluster-level defaults set in the OAuth server config
- **Cluster Roles / RBAC**: `scopeRestrictions[].clusterRole` ties OAuth scopes to specific ClusterRoles and namespaces
- **Identity Providers**: OAuthClients work with the configured identity providers to authenticate users
- **Service Accounts as OAuth Clients**: Service accounts can act as OAuth clients (separate mechanism), but OAuthClient is the explicit registration

## Exam-Relevant Points
- **grantMethod `auto` vs `prompt`**: `auto` is for trusted clients (no user prompt), `prompt` requires user approval — know when to use each
- **Token inactivity timeout minimum is 300 seconds (5 minutes)**; setting to `0` disables inactivity timeout entirely
- **Changing `accessTokenInactivityTimeoutSeconds` does NOT affect existing tokens** — only newly issued tokens
- **Scope restriction logic**: Any matching restriction allows the scope; no match means denied (allowlist model)
- **additionalSecrets** enables secret rotation without downtime
- **OAuthClient is cluster-scoped** — accessed via the `oauth.openshift.io/v1` API group
- **redirectURIs** must be pre-registered; OAuth requests to unregistered URIs will be rejected

