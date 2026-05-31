---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/oauth_apis
source: sources/en-documentation-openshift_container_platform-417-html-oauth_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:02

## Overview
This is the landing page for the OAuth API reference in OpenShift Container Platform 4.17. It serves as an index to the detailed specifications of OAuth-related API objects. The page itself contains no substantive technical content — it is a navigation entry point to sub-pages covering individual OAuth API resources.

## Key Concepts
- **OAuth APIs** are a distinct API group in OpenShift Container Platform, separate from core Kubernetes APIs
- OpenShift provides its own OAuth server and related API objects for authentication and authorization
- The OAuth API group includes objects such as:
  - `OAuthClient` — registered OAuth clients
  - `OAuthClientAuthorization` — records of user-granted authorizations to clients
  - `OAuthAccessToken` — issued access tokens
  - `OAuthAuthorizeToken` — issued authorization codes
  - `UserOAuthAccessToken` — user-scoped view of access tokens
- These are OpenShift-specific extensions (not part of upstream Kubernetes)

## Commands and Syntax
```bash
# List OAuth API resources
oc api-resources --api-group=oauth.openshift.io

# Get OAuth clients
oc get oauthclients

# Describe a specific OAuth client
oc describe oauthclient <name>

# Delete an OAuth access token (force logout)
oc delete oauthaccesstoken <token-name>

# View user's OAuth authorizations
oc get oauthclientauthorizations
```

## Relationships
- **OAuth server** — the built-in OpenShift OAuth server creates and manages these API objects
- **Identity providers** — OAuth API objects are downstream of identity provider configuration in the cluster's OAuth custom resource
- **Authentication operator** — manages the OAuth server that populates these resources
- **RBAC** — OAuth tokens carry scopes that interact with the RBAC system
- **API server** — all API requests are authenticated using tokens managed through these OAuth objects

## Exam-Relevant Points
- OpenShift has a **built-in OAuth server**; this is a key differentiator from vanilla Kubernetes
- OAuth API objects live in the `oauth.openshift.io` API group
- Deleting an `OAuthAccessToken` effectively revokes a user's session
- `OAuthClient` objects define redirect URIs, grant methods, and scopes for API consumers
- Understanding the OAuth token lifecycle (authorize → access token → API access) is fundamental to OpenShift authentication troubleshooting

