---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/oauth_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-oauth_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:00

## Overview
This is the landing page for the OAuth APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the OAuth-related API objects and their specifications. The page itself contains no substantive technical content — it is a table-of-contents entry point.

## Key Concepts
- **OAuth APIs** are a distinct API group in OpenShift Container Platform, separate from core Kubernetes APIs
- OpenShift provides OAuth-based authentication as a platform-level feature (not available in upstream Kubernetes)
- The OAuth API group includes objects for managing OAuth clients, OAuth access tokens, OAuth authorize tokens, and OAuth client authorizations
- These are **API objects** — they can be created, listed, updated, and deleted via the OpenShift API server

## Commands and Syntax
No commands or syntax are provided on this index page. The detailed API object specifications are in sub-pages.

## Relationships
- **OAuth server**: OpenShift includes a built-in OAuth server; these APIs define the objects that server manages
- **Authentication operator**: Configures and manages the OAuth server and its behavior
- **Identity providers**: OAuth APIs work in conjunction with configured identity providers (LDAP, HTPasswd, OpenID Connect, etc.)
- **RBAC**: OAuth tokens grant access scoped by the roles and permissions of the authenticated user
- **API server**: OAuth API objects are served by the OpenShift API server alongside other OpenShift-specific API groups

## Exam-Relevant Points
- OpenShift has a **built-in OAuth server** — this is a key differentiator from vanilla Kubernetes
- OAuth API objects include: `OAuthClient`, `OAuthAccessToken`, `OAuthAuthorizeToken`, `OAuthClientAuthorization`
- These objects are part of the `oauth.openshift.io/v1` API group
- Understanding that OAuth tokens (not just kubeconfig/service account tokens) are a primary authentication mechanism in OpenShift

