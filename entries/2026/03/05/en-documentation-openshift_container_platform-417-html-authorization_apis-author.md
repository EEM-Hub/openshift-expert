---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/authorization_apis/authorization-apis
source: sources/en-documentation-openshift_container_platform-417-html-authorization_apis-author.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:24

## Overview
This page catalogs the Authorization API resources available in OpenShift Container Platform 4.17. These APIs span two API groups — the OpenShift-native `authorization.openshift.io/v1` and the upstream Kubernetes `authorization.k8s.io/v1` and `authentication.k8s.io/v1` — and provide mechanisms for checking user/group permissions, requesting tokens, and reviewing authentication status.

## Key Concepts
- **Two parallel API groups** exist for authorization: OpenShift's `authorization.openshift.io/v1` (6 resources) and Kubernetes' `authorization.k8s.io/v1` (4 resources). Both provide similar access review capabilities.
- **AccessReview resources** answer "can user X do action Y?" — they are the mechanism for programmatic authorization checks.
- **Local vs. cluster-scoped**: Resources prefixed with "Local" (e.g., `LocalSubjectAccessReview`, `LocalResourceAccessReview`) are namespace-scoped; non-local variants operate cluster-wide.
- **ResourceAccessReview** returns *which* users/groups can perform an action (OpenShift-only, no Kubernetes equivalent listed).
- **SubjectAccessReview** checks whether a *specific* user/group can perform an action.
- **SelfSubjectAccessReview / SelfSubjectRulesReview** let the *current* user check their own permissions.
- **SelfSubjectRulesReview** (k8s) explicitly warns: should be used for UI show/hide only, **NOT** for driving external authorization decisions (confused deputy / cache concerns).
- **SubjectRulesReview** (OpenShift) lets you check what *another* user can do in a namespace.
- **TokenRequest** requests a token for a service account.
- **TokenReview** authenticates a bearer token to a known user; results may be cached by the webhook token authenticator.
- **SelfSubjectReview** (authentication) returns the user info the API server has about the requesting user; respects impersonation.
- All OpenShift authorization resources are **Compatibility level 1** — stable within a major release for ≥12 months or 3 minor releases.

## Commands and Syntax
No specific CLI commands are shown on this reference page, but these APIs are typically consumed via:
```bash
# Check if you can perform an action
oc auth can-i <verb> <resource> [-n <namespace>]

# Check if another user can perform an action
oc auth can-i <verb> <resource> --as=<user>

# List your permissions in a namespace
oc auth can-i --list [-n <namespace>]

# Create a TokenRequest for a service account
oc create token <service-account-name>
```
Programmatically, these are `POST`-based resources (you create a review object and the API server responds with the result).

## Relationships
- **RBAC**: These APIs *query* the RBAC system (Roles, ClusterRoles, RoleBindings, ClusterRoleBindings) — they don't define policy, they evaluate it.
- **Authentication APIs**: `TokenRequest`, `TokenReview`, and `SelfSubjectReview` bridge authentication and authorization — establishing identity before checking permissions.
- **Service Accounts**: `TokenRequest` ties directly to service account token management (bound tokens with audience/expiry).
- **Impersonation**: `SelfSubjectReview` reflects impersonated identity, connecting to the `--as` / impersonation header mechanism.
- **OAuth / Identity Providers**: These APIs operate downstream of authentication — once identity is established by OAuth or other providers, these APIs evaluate what that identity can do.

## Exam-Relevant Points
- Know the difference between **OpenShift** (`authorization.openshift.io`) and **Kubernetes** (`authorization.k8s.io`) authorization API groups — OpenShift has `ResourceAccessReview` and `SubjectRulesReview` which Kubernetes does not.
- **`SelfSubjectRulesReview`** should NOT be used for external authorization decisions — only for UI hints. `SubjectAccessReview` is the correct API for authorization decisions.
- **`LocalSubjectAccessReview`** is namespace-scoped, making it easier to grant namespace-scoped permissions that include the ability to check permissions.
- **`TokenReview`** responses may be **cached** by the webhook authenticator — important for understanding token revocation behavior.
- `oc auth can-i` is the CLI equivalent of creating SubjectAccessReview / SelfSubjectAccessReview resources.
- All listed OpenShift authorization resources are type `object` with **Compatibility level 1** stability guarantees.

