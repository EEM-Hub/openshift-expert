---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/console-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-console-confi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:48



## Overview
The Console resource (`config.openshift.io/v1`) is a cluster-scoped configuration object that holds cluster-wide settings for the OpenShift web console. It controls the logout URL, reports the public console URL, and supports authentication-related configuration such as SSO logout redirects. The canonical name for this singleton resource is `cluster`. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts
- **Singleton resource**: The Console config object has a canonical name of `cluster` — there is only one per cluster.
- **Spec vs Status split**: `spec` holds user-settable configuration; `status` holds observed values from the cluster that cannot be overridden.
- **`spec.authentication.logoutRedirect`**: An optional absolute URL to redirect browsers to after logout. Required when using SSO identity providers (OpenID/Keycloak/Azure, RequestHeader/GSSAPI/SSPI/SAML, OAuth/GitHub/GitLab/Google) to enable single logout (SLO).
- **`status.consoleURL`**: The public URL of the console, derived from the console route's host. This is cluster-reported, not user-set.
- **Compatibility Level 1**: Stable API guaranteed for 12 months or 3 minor releases within a major release.

## Commands and Syntax
```bash
# Read the console configuration
oc get console.config.openshift.io cluster -o yaml

# Set a logout redirect URL (for SSO)
oc patch console.config.openshift.io cluster --type merge \
  -p '{"spec":{"authentication":{"logoutRedirect":"https://idp.example.com/logout"}}}'

# Get the console URL
oc get console.config.openshift.io cluster -o jsonpath='{.status.consoleURL}'
```

**API endpoints:**
- `GET /apis/config.openshift.io/v1/consoles` — list Console objects
- `GET /apis/config.openshift.io/v1/consoles/{name}` — read a specific Console
- `PATCH /apis/config.openshift.io/v1/consoles/{name}` — partially update
- `GET /apis/config.openshift.io/v1/consoles/{name}/status` — read status subresource

## Relationships
- **Identity Providers / OAuth**: The `logoutRedirect` field directly relates to SSO identity provider configuration. When using external IdPs, this field enables proper single logout.
- **Routes**: The `status.consoleURL` is derived from the console's Route object, connecting this config to the Ingress/Router subsystem.
- **Other `config.openshift.io/v1` resources**: Part of the cluster-wide config API group alongside OAuth, Infrastructure, Ingress, etc.
- **Web Console Operator**: The console operator watches this resource to configure the deployed web console.

## Exam-Relevant Points
- The canonical name is always `cluster` — this is a singleton resource.
- `logoutRedirect` is **required** when using SSO identity providers (OpenID, RequestHeader, OAuth) to properly destroy SSO sessions on logout.
- The console URL is found in `status.consoleURL` and is derived from the console route — it is not user-configurable.
- The API group is `config.openshift.io/v1`, not `console.openshift.io`.
- Logging out of the console destroys the user's token; `logoutRedirect` additionally enables single logout (SLO) through the IdP.

