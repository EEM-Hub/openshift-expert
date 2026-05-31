---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/authentication-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-authenticatio.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:46



## Overview

The `Authentication` resource (`config.openshift.io/v1`) is a cluster-scoped configuration object that defines cluster-wide authentication settings in OpenShift. The canonical instance is named `cluster`. It controls the authentication mode (defaulting to `IntegratedOAuth`), OAuth metadata discovery, service account token issuer configuration, and optional webhook token authenticator integration for external authentication services.

## Key Concepts

- **Singleton resource**: The canonical name is always `cluster` — there is only one Authentication config per cluster.
- **Compatibility level 1**: Stable within a major release for a minimum of 12 months or 3 minor releases.
- **`spec.type`**: Identifies the cluster-managed authentication mode. Default is `IntegratedOAuth`. Can be set to `None` to use external authentication via webhooks.
- **`spec.oauthMetadata`**: References a ConfigMap in the `openshift-config` namespace containing OAuth 2.0 Authorization Server Metadata for an **external** OAuth server. Takes precedence over `status.integratedOAuthMetadata`.
- **`spec.serviceAccountIssuer`**: Identifier for bound service account tokens. Default is `https://kubernetes.default.svc`. Changing this does **not** immediately invalidate existing tokens — a 24h grace period allows internal components to transition.
- **`spec.webhookTokenAuthenticator`**: Configures a remote token reviewer via `tokenreviews.authentication.k8s.io`. Can **only** be set when `type` is `None`. References a Secret in `openshift-config` namespace with key `kubeConfig`.
- **`spec.webhookTokenAuthenticators`** (plural): **DEPRECATED** — setting it has no effect.
- **`status.integratedOAuthMetadata`**: Observed OAuth metadata from the in-cluster OAuth server, stored in a ConfigMap in `openshift-config-managed`. Only meaningful when `spec.type` is `IntegratedOAuth`.

## Commands and Syntax

```bash
# View OAuth discovery metadata
oc get --raw '/.well-known/oauth-authorization-server'

# Read the Authentication cluster config
oc get authentication cluster -o yaml

# Edit the Authentication config
oc edit authentication cluster
```

**API endpoints:**
| Endpoint | Methods |
|---|---|
| `/apis/config.openshift.io/v1/authentications` | GET, POST, DELETE |
| `/apis/config.openshift.io/v1/authentications/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/config.openshift.io/v1/authentications/{name}/status` | GET, PUT, PATCH |

## Relationships

- **OAuth / Identity Providers**: This resource controls which OAuth server is used; identity provider configuration is done via the `OAuth` resource (`oauth.config.openshift.io`).
- **ConfigMaps & Secrets**: OAuth metadata is stored in ConfigMaps (`openshift-config` or `openshift-config-managed`); webhook kubeconfig is stored in Secrets (`openshift-config`).
- **Service Account Tokens**: The `serviceAccountIssuer` field directly affects bound service account token validation across the cluster.
- **Webhook Token Authentication**: Connects to Kubernetes `tokenreviews.authentication.k8s.io` API for external bearer token validation.

## Exam-Relevant Points

- The canonical instance name is **`cluster`** — this is a cluster-scoped singleton.
- Default authentication type is **`IntegratedOAuth`**.
- Webhook token authenticator can **only** be configured when `type` is set to **`None`**.
- The `webhookTokenAuthenticators` (plural) field is **deprecated and has no effect**.
- Changing `serviceAccountIssuer` has a **24-hour grace period** before old tokens stop being trusted.
- OAuth metadata ConfigMap for external OAuth lives in **`openshift-config`**; the integrated OAuth metadata ConfigMap is in **`openshift-config-managed`**.
- The key used in the ConfigMap for OAuth metadata is **`oauthMetadata`**; the key in the Secret for webhook config is **`kubeConfig`**.
- `spec.oauthMetadata` takes **precedence** over `status.integratedOAuthMetadata`.

