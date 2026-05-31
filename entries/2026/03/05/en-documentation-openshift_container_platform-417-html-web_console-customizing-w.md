---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/customizing-web-console
source: sources/en-documentation-openshift_container_platform-417-html-web_console-customizing-w.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:25

## Overview
This page covers how to customize the OpenShift Container Platform web console, including setting custom logos, product names, links, notification banners, CLI download links, login pages, console routes, external log links, YAML examples, and user perspective visibility. These customizations help tailor the console for corporate or government branding and access control requirements.

## Key Concepts
- Web console customization is managed through the **Console Operator** (`consoles.operator.openshift.io cluster`) and various **console CRDs**
- Custom branding (logo + product name) are independent settings — you can set one without the other
- Logo constraints: max-height 60px, max size 1 MB (ConfigMap size limit), any common image format (GIF, JPG, PNG, SVG)
- Custom logos are stored in a **ConfigMap** in the `openshift-config` namespace
- **ConsoleLink** CRD supports four locations: `HelpMenu`, `UserMenu`, `ApplicationMenu`, `NamespaceDashboard`
- **ConsoleNotification** CRD supports three banner locations: `BannerTop`, `BannerBottom`, `BannerTopBottom`
- Console route customization uses the **Ingress config** (`ingress.config.openshift.io`), not the deprecated console-operator config
- Two default perspectives: **Administrator** and **Developer** (plugins may add more)
- Perspective visibility can be controlled globally or via **RBAC-based access reviews**
- Login page customization uses the **OAuth** cluster resource with three templates: login, provider selection, and error
- Custom error templates only work with redirect-based IDPs (request header, OIDC), not direct auth (LDAP, htpasswd)

## Commands and Syntax

**Custom logo:**
```bash
oc create configmap console-custom-logo --from-file /path/to/console-custom-logo.png -n openshift-config
oc edit consoles.operator.openshift.io cluster
```
```yaml
spec:
  customization:
    customLogoFile:
      key: console-custom-logo.png
      name: console-custom-logo
    customProductName: My Console
```

**Custom console route:**
```bash
oc edit ingress.config.openshift.io cluster
```
```yaml
spec:
  componentRoutes:
    - name: console          # or "downloads"
      namespace: openshift-console
      hostname: <custom_hostname>
      servingCertKeyPairSecret:
        name: <secret_name>  # in openshift-config namespace
```

**Custom login page templates:**
```bash
oc adm create-login-template > login.html
oc adm create-provider-selection-template > providers.html
oc adm create-error-template > errors.html
oc create secret generic login-template --from-file=login.html -n openshift-config
oc edit oauths cluster
```

**ConsoleLink (custom links):**
```yaml
apiVersion: console.openshift.io/v1
kind: ConsoleLink
metadata:
  name: example
spec:
  href: 'https://www.example.com'
  location: HelpMenu  # HelpMenu | UserMenu | ApplicationMenu | NamespaceDashboard
  text: Link 1
```

**ConsoleNotification (banners):**
```yaml
apiVersion: console.openshift.io/v1
kind: ConsoleNotification
metadata:
  name: example
spec:
  text: Notification message
  location: BannerTop  # BannerTop | BannerBottom | BannerTopBottom
  color: '#fff'
  backgroundColor: '#0088ce'
```

**Perspective customization with RBAC:**
```yaml
spec:
  customization:
    perspectives:
      - id: admin
        visibility:
          state: AccessReview  # Enabled | Disabled | AccessReview
          accessReview:
            required:
              - resource: namespaces
                verb: list
```

**Console CRDs:** `ConsoleLink`, `ConsoleNotification`, `ConsoleExternalLogLink`, `ConsoleCLIDownload`, `ConsoleYAMLSample`

## Relationships
- **Ingress configuration** — console/download route customization uses `ingress.config.openshift.io`
- **OAuth configuration** — login page templates are set via `oauths.config.openshift.io`
- **RBAC** — perspective visibility can be tied to access review checks on specific resources/verbs
- **Console Operator** (`operator.openshift.io/v1 Console`) — central resource for branding and perspective customization
- **ConfigMaps and Secrets** in `openshift-config` namespace — store logos, TLS certs, and login templates
- **Identity Providers** — custom error templates only apply to redirect-based IDPs

## Exam-Relevant Points
- Custom logo goes in a **ConfigMap** in `openshift-config` namespace (not a Secret)
- Login templates go in **Secrets** in `openshift-config` namespace (not ConfigMaps)
- The resource to edit for branding is `consoles.operator.openshift.io cluster`
- The resource to edit for custom routes is `ingress.config.openshift.io cluster` (not the console operator — that method is deprecated)
- Console route TLS secret is optional if custom hostname suffix matches the cluster domain suffix
- ConsoleLink `location` valid values: `HelpMenu`, `UserMenu`, `ApplicationMenu`, `NamespaceDashboard`
- ConsoleNotification `location` valid values: `BannerTop`, `BannerBottom`, `BannerTopBottom`
- Perspective IDs: `admin` and `dev`
- Perspective visibility states: `Enabled`, `Disabled`, `AccessReview`
- `ConsoleYAMLSample` uses `spec.snippet: true` to indicate a fragment rather than full resource definition
- Check console operator health: `oc get clusteroperator console -o yaml` — look for `Degraded` status or `CustomLogoDegraded`
- `oc explain oauths.spec.templates` shows available login template options
- DNS records must be manually added for custom console/download routes pointing to the application ingress load balancer

