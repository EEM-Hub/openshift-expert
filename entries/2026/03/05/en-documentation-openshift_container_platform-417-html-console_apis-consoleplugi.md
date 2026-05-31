---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/console_apis/consoleplugin-console-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-console_apis-consoleplugi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:57



## Overview
The ConsolePlugin resource (`console.openshift.io/v1`) allows dynamic customization of the OpenShift web console by loading code from another service running on the cluster. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases. Plugins are served via HTTPS-enabled Kubernetes Services and proxied through the console backend.

## Key Concepts
- **ConsolePlugin** is a cluster-scoped custom resource that extends the OpenShift web console with dynamic plugins
- Plugins load code from a backend service running in the cluster — they do not run standalone
- The backend service **must use HTTPS** with service serving certificates; the console backend proxies plugin assets using the service CA bundle
- The primary plugin asset is `plugin-manifest.json`, a JSON manifest containing metadata and extension declarations
- **Backend type**: currently only `"Service"` is supported as a backend type
- **Proxy support**: plugins can define proxies to connect to other in-cluster services, each identified by a unique alias
- **i18n/localization**: plugins support `Preload` (fetch all at load) or `Lazy` (fetch on demand) localization loading strategies
- Proxy endpoint pattern: `/api/proxy/plugin/<plugin-name>/<proxy-alias>/<request-path>?<optional-query-parameters>`

## Commands and Syntax

**Spec structure (required fields)**:
```yaml
apiVersion: console.openshift.io/v1
kind: ConsolePlugin
metadata:
  name: my-plugin
spec:
  displayName: "My Plugin"      # required, 1-128 characters
  backend:
    type: Service               # required, only "Service" supported
    service:
      name: my-plugin-service   # required
      namespace: my-namespace   # required
      port: 9443                # required
      basePath: /               # optional, path to plugin assets
  i18n:                         # optional
    loadType: Preload           # Preload | Lazy | ""
  proxy:                        # optional
    - alias: my-backend         # unique per plugin
      endpoint:
        type: Service
        service:
          name: backend-svc
          namespace: my-namespace
          port: 8443
      authorization: Bearer     # optional
      caCertificate: |          # optional, overrides service-ca bundle
        -----BEGIN CERTIFICATE-----
        ...
```

**API Endpoints**:
- `GET /apis/console.openshift.io/v1/consoleplugins` — list all plugins
- `POST /apis/console.openshift.io/v1/consoleplugins` — create a plugin
- `DELETE /apis/console.openshift.io/v1/consoleplugins` — delete collection
- `GET /apis/console.openshift.io/v1/consoleplugins/{name}` — read specific plugin
- `PUT /apis/console.openshift.io/v1/consoleplugins/{name}` — replace plugin
- `PATCH /apis/console.openshift.io/v1/consoleplugins/{name}` — partial update
- `DELETE /apis/console.openshift.io/v1/consoleplugins/{name}` — delete specific plugin

## Relationships
- **Web Console**: ConsolePlugin extends the OpenShift web console; plugins must be enabled in the console operator configuration
- **Services**: Plugin backends and proxy targets are standard Kubernetes Services (must use HTTPS)
- **Service CA Operator** (`service-ca`): provides the default CA bundle used to verify plugin service certificates; custom CA can be specified via `caCertificate`
- **Console Operator**: controls which plugins are enabled on the cluster
- **Other Console APIs**: related to ConsoleLink, ConsoleNotification, ConsoleExternalLogLink, and other `console.openshift.io` resources

## Exam-Relevant Points
- ConsolePlugin API group is `console.openshift.io/v1` — cluster-scoped (no namespace in the resource itself, but the backend service has a namespace)
- Backend services **must use HTTPS** with service serving certificates
- Only `"Service"` backend type is currently supported
- `displayName` is required and must be 1-128 characters
- Backend service requires three fields: `name`, `namespace`, and `port`
- Proxy aliases must be unique per plugin
- The proxy URL pattern is `/api/proxy/plugin/<plugin-name>/<proxy-alias>/<request-path>`
- Localization `loadType` values: `Preload`, `Lazy`, or empty string (defaults to `Lazy`)
- Compatibility Level 1: stable for at least 12 months or 3 minor releases

