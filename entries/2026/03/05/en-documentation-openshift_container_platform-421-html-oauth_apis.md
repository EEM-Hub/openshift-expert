---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/oauth_apis
source: sources/en-documentation-openshift_container_platform-421-html-oauth_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:51

## Overview
This is the landing page for the OAuth APIs reference guide in OpenShift Container Platform 4.21. It serves as an index to the OAuth-related API objects and their specifications. The page itself contains no substantive technical content — it is a table-of-contents entry point.

## Key Concepts
- **OAuth APIs** are a distinct API group in OpenShift Container Platform, separate from core Kubernetes APIs
- OpenShift provides OAuth as a built-in platform capability (not an add-on)
- OAuth API objects have formal specifications documented in the API reference

## Commands and Syntax
No commands or syntax are provided on this index page. The actual OAuth API object definitions (e.g., `OAuthClient`, `OAuthAuthorizeToken`, `OAuthAccessToken`, `UserOAuthAccessToken`, `OAuthClientAuthorization`) would be found in the sub-pages.

## Relationships
- **Authentication & Authorization**: OAuth APIs underpin OpenShift's authentication system, connecting to identity providers, user/group management, and RBAC
- **API Server**: OAuth tokens are issued by the built-in OAuth server integrated into the OpenShift API server
- **Identity Providers**: OAuth configuration determines how users authenticate (LDAP, HTPasswd, OpenID Connect, etc.)
- **Routes**: The OAuth server is exposed via a route (`oauth-openshift`) in the `openshift-authentication` namespace

## Exam-Relevant Points
- OpenShift has a **built-in OAuth server** — this distinguishes it from upstream Kubernetes which has no native OAuth
- OAuth API objects are OpenShift-specific custom resources, not part of standard Kubernetes
- Understanding the OAuth token lifecycle (authorize → access token → use → expiry) is fundamental to OpenShift security topics

