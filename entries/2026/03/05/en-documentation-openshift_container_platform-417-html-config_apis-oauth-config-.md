---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/oauth-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-oauth-config-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:53

## Overview

This page documents the **OAuth** custom resource (`config.openshift.io/v1`), which holds cluster-wide OAuth configuration for OpenShift Container Platform 4.17. The canonical name is `cluster`, and it configures the integrated OAuth server. This configuration is only honored when the top-level Authentication config has `type` set to `IntegratedOAuth`.

## Key Concepts

- **OAuth CR** is a cluster-scoped singleton resource (named `cluster`) that configures OpenShift's integrated OAuth server
- **Identity Providers** (`spec.identityProviders`) is an ordered list — when empty, no identities are provisioned for users
- **Supported identity provider types**: HTPasswd, LDAP, BasicAuth, RequestHeader, Keystone, GitHub, GitLab, Google, OpenID Connect
- **mappingMethod** determines how identities map to users; defaults to `"claim"`
- **Provider name** must be unique, cannot be `.` or `..`, and cannot contain `/`, `%`, or `:`
- **Secrets and ConfigMaps** referenced by identity providers must reside in the `openshift-config` namespace
- **CA bundles** are stored in ConfigMaps with the key `ca.crt`
- **Client secrets** are stored in Secrets with the key `clientSecret`
- **tokenConfig** controls authorization and access token settings (e.g., `accessTokenMaxAgeSeconds`)
- **templates** allow customization of login, provider selection, and error pages
- If a referenced Secret/ConfigMap or expected key is not found, the identity provider is **not honored** (silently disabled, not errored)

## Commands and Syntax

```yaml
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
  - name: my-htpasswd
    type: HTPasswd
    mappingMethod: claim
    htpasswd:
      fileData:
        name: htpasswd-secret  # Secret in openshift-config, key "htpasswd"
  - name: my-ldap
    type: LDAP
    ldap:
      url: "ldap://host:port/basedn?attribute?scope?filter"  # RFC 2255 URL
      bindDN: "cn=admin,dc=example,dc=com"
      bindPassword:
        name: ldap-bind-secret  # key "bindPassword"
      ca:
        name: ldap-ca-configmap  # key "ca.crt"
      insecure: false
      attributes:
        id: ["dn"]
        preferredUsername: ["uid"]
        name: ["cn"]
        email: ["mail"]
  - name: my-github
    type: GitHub
    github:
      clientID: "my-client-id"
      clientSecret:
        name: github-secret  # key "clientSecret"
      organizations: ["my-org"]
      teams: ["my-org/my-team"]
      hostname: ""  # set for GitHub Enterprise
  - name: my-oidc
    type: OpenID
    openID:
      issuer: "https://idp.example.com"
      clientID: "my-client-id"
      clientSecret:
        name: oidc-secret
      claims:
        preferredUsername: ["preferred_username"]
        name: ["name"]
        email: ["email"]
        groups: ["groups"]
      extraScopes: ["profile", "email"]
  tokenConfig:
    accessTokenMaxAgeSeconds: 86400
  templates:
    login:
      name: login-template-configmap
    providerSelection:
      name: provider-selection-configmap
    error:
      name: error-template-configmap
```

**Key secret/configmap keys by provider type:**
| Provider | Resource Type | Key |
|----------|--------------|-----|
| HTPasswd | Secret | `htpasswd` |
| LDAP bind password | Secret | `bindPassword` |
| GitHub/GitLab/Google/OpenID client secret | Secret | `clientSecret` |
| TLS client cert | Secret | `tls.crt` |
| TLS client key | Secret | `tls.key` |
| CA bundle | ConfigMap | `ca.crt` |

## Relationships

- **Authentication CR** (`config.openshift.io/v1`): OAuth config is only honored when Authentication has `type: IntegratedOAuth`
- **openshift-config namespace**: All referenced Secrets and ConfigMaps must exist here
- **User and Identity objects**: Identity providers create Identity objects that map to User objects via the `mappingMethod`
- **LDAP attributes** map to OpenShift identity fields (id, preferredUsername, name, email)
- **OpenID Connect claims** map similarly (preferredUsername, name, email, groups)
- **OAuth tokens**: `tokenConfig.accessTokenMaxAgeSeconds` controls token lifetime, affecting session duration
- **Login templates**: Custom Go templates stored in ConfigMaps in `openshift-config`

## Exam-Relevant Points

- The OAuth CR canonical name is always **`cluster`** — there is only one per cluster
- OAuth config is **only active when** Authentication config type is `IntegratedOAuth`
- All secrets and configmaps for identity providers go in the **`openshift-config`** namespace
- The `mappingMethod` default is **`"claim"`**
- LDAP URL follows **RFC 2255** format: `ldap://host:port/basedn?attribute?scope?filter`
- LDAP `insecure: false` with `ldap://` upgrades to TLS via **StartTLS**; `ldaps://` always uses TLS regardless of `insecure` setting
- HTPasswd data is stored in a Secret with key **`htpasswd`**, not in a ConfigMap
- GitHub provider can restrict by **organizations** and/or **teams** (format: `<org>/<team>`)
- Google provider can restrict by **hostedDomain** (e.g., `"mycompany.com"`)
- OpenID Connect `issuer` must use **https** with no query or fragment
- If a referenced secret/configmap is missing, the provider is **silently not honored** (not an error)
- `accessTokenMaxAgeSeconds` controls OAuth access token lifetime; setting to `0` means tokens never expire
- Identity provider **name must be unique** across all configured providers

