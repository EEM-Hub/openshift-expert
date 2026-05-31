---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/dynamic-plugins
source: sources/en-documentation-openshift_container_platform-417-html-web_console-dynamic-plugi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:25

## Overview
Dynamic plugins in OpenShift Container Platform allow developers to extend the web console at runtime by loading custom code from remote sources. Plugins are delivered via OLM Operators or Helm charts, registered using the `ConsolePlugin` custom resource, and can add custom pages, navigation items, perspectives, and tabs to resource pages.

## Key Concepts
- **Dynamic plugins** are loaded at runtime from remote HTTP servers, not compiled into the console
- The `ConsolePlugin` custom resource registers a plugin with the console
- Plugins are delivered via an Operator that creates a Deployment + Service to host plugin assets
- A cluster administrator must explicitly enable plugins in the console Operator configuration
- Plugins must be built with **Webpack 5+** using **Node.js** and **yarn**
- **PatternFly** is the required UI component library (PF 4.x for OCP ≤4.14, PF 5.x for OCP ≥4.15)
- Avoid Bootstrap, Tailwind, or other CSS libraries — they conflict with PatternFly
- Custom plugin code is **not supported by Red Hat** — only cooperative community support
- CSS class names must be prefixed with the plugin name to avoid collisions (e.g., `my-plugin__heading`)
- Localization uses `react-i18next`; the i18n namespace must match the `ConsolePlugin` resource name (prefix: `plugin__`)

## Commands and Syntax

**Local development:**
```bash
yarn install
yarn run start          # Start plugin dev server
oc login                # Login to cluster
yarn run start-console  # Run console in container connected to cluster
```

**Build and push image:**
```bash
docker build -t quay.io/my-repository/my-plugin:latest .
docker push quay.io/my-repository/my-plugin:latest
```

**Deploy via Helm:**
```bash
helm upgrade -i my-plugin charts/openshift-console-plugin \
  -n my-plugin-namespace --create-namespace \
  --set plugin.image=my-plugin-image-location
```

**ConsolePlugin CR with service proxy:**
```yaml
apiVersion: console.openshift.io/v1
kind: ConsolePlugin
metadata:
  name: <plugin-name>
spec:
  backend:
    service:
      basePath: /
      name: <service-name>
      namespace: <service-namespace>
      port: 9001
    type: Service
  displayName: "My Plugin"
  i18n:
    loadType: Preload
  proxy:
  - alias: my-service
    authorization: UserToken    # or None
    endpoint:
      service:
        name: <service-name>
        namespace: <service-namespace>
        port: <service-port>
      type: Service
```

**Plugin metadata in `package.json`:**
```json
"consolePlugin": {
  "name": "my-plugin",
  "version": "0.0.1",
  "displayName": "My Plugin",
  "description": "Plugin description",
  "exposedModules": {
    "ExamplePage": "./components/ExamplePage"
  },
  "dependencies": {
    "@console/pluginAPI": "/*"
  }
}
```

**Extension declaration (`console-extensions.json`):**
```json
{
  "type": "console.tab/horizontalNav",
  "properties": {
    "page": { "name": "Example Tab", "href": "example" },
    "model": { "group": "core", "version": "v1", "kind": "Pod" },
    "component": { "$codeRef": "ExampleTab" }
  }
}
```

**Disabling plugins:** Use the `disable-plugins` query parameter in the console URL; leave empty to disable all.

## Relationships
- **OLM Operators**: Primary delivery mechanism for dynamic plugins
- **Helm**: Used to deploy plugin charts to the cluster
- **ConsolePlugin CR**: The API object (`console.openshift.io/v1`) that registers the plugin
- **Console Operator** (`operator.openshift.io`): Cluster admin enables/disables plugins here
- **Service CA certificates**: Proxied requests use service CA bundle by default; custom CAs supported via `caCertificate`
- **consolefetch API**: Required for making proxied HTTP requests from plugin JS code
- **PatternFly**: Mandatory UI framework for consistent look and feel
- **console-plugin-template** (GitHub): Official starting point for new plugins

## Exam-Relevant Points
- Dynamic plugins use the `ConsolePlugin` custom resource (API group: `console.openshift.io/v1`)
- Plugins are enabled/disabled via **Administration → Cluster Settings → Configuration → Console** (`operator.openshift.io`)
- Service proxy endpoint pattern: `/api/proxy/plugin/<plugin-name>/<proxy-alias>/<request-path>`
- Proxy `authorization` field values: `UserToken` (forwards user's OCP token) or `None`
- PatternFly version alignment: PF 4.x ↔ OCP ≤4.14, PF 5.x ↔ OCP ≥4.15
- Plugin assets must be served with valid JavaScript MIME types via `Content-Type` header
- The `i18n` namespace must be prefixed with `plugin__` and match the `ConsolePlugin` name
- `spec.i18n.loadType: Preload` loads all localization resources during plugin loading
- Users can disable plugins via the `disable-plugins` query parameter in the browser
- Deployment uses Helm: `helm upgrade -i` with `--set plugin.image=<location>`
- Custom plugin code has **no Red Hat support** — community support only
- On OCP 4.10+, recommended to set `--set plugin.securityContext.enabled=false`
- Apple Silicon + Podman workaround requires `qemu-user-static` for the amd64 console image

