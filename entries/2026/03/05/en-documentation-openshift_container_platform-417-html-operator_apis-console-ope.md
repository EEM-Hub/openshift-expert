---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/console-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-console-ope.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:06

## Overview
The Console operator (`operator.openshift.io/v1`) manages the OpenShift web console. It provides configuration for console customization (branding, logos, perspectives, developer catalog), ingress settings for clusters without route access, console plugins, service providers, and custom routing. It is a Compatibility Level 1 API, stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts
- **Console operator** is a singleton cluster-scoped resource that controls the OpenShift web console deployment and configuration
- **customization** allows branding, custom logos, perspective visibility, developer catalog filtering, quick starts, and project access role customization
- **plugins** field enables console plugins by name — this is the mechanism for extending the console UI
- **perspectives** can be enabled/disabled/access-review-gated (e.g., "dev", "admin" perspectives); visibility can depend on RBAC access review checks
- **capabilities** control UI features like the `LightspeedButton`; each can be set to "Enabled" or "Disabled"
- **ingress** field provides alternative console/downloads URLs for clusters without ingress capability (e.g., no Routes)
- **route** field (DEPRECATED) allows custom hostname and TLS certificate for the console route; secret must be in `openshift-config` namespace
- **managementState** controls whether the operator manages the console (Managed/Unmanaged/Removed)
- **logLevel** and **operatorLogLevel** accept "Normal", "Debug", "Trace", "TraceAll"
- **unsupportedConfigOverrides** blocks cluster upgrades and is not supported by Red Hat
- Custom logo is stored in a ConfigMap in `openshift-config` namespace; max 1 MB, recommended max 68px height × 200px width, SVG preferred

## Commands and Syntax
```bash
# Create a custom logo ConfigMap
oc create configmap custom-logo --from-file=/path/to/file -n openshift-config
```

```yaml
# Example Console operator spec
apiVersion: operator.openshift.io/v1
kind: Console
metadata:
  name: cluster
spec:
  managementState: Managed
  logLevel: Normal
  plugins:
    - my-console-plugin
  customization:
    brand: online
    customProductName: "My Platform"
    customLogoFile:
      name: custom-logo
      key: logo.svg
    perspectives:
      - id: dev
        visibility:
          state: Enabled
      - id: admin
        visibility:
          state: AccessReview
          accessReview:
            required:
              - resource: namespaces
                verb: list
    capabilities:
      - name: LightspeedButton
        visibility:
          state: Disabled
    developerCatalog:
      types:
        state: Enabled
        enabled:
          - Devfile
          - HelmChart
    projectAccess:
      availableClusterRoles:
        - admin
        - edit
        - view
    quickStarts:
      disabled:
        - some-quickstart
  ingress:
    consoleURL: "https://console.example.com"
    clientDownloadsURL: "https://downloads.example.com"
```

## Relationships
- **Console plugins** — the `plugins` array references `ConsolePlugin` resources that extend the UI
- **ConfigMaps in openshift-config** — custom logos reference ConfigMaps in this namespace
- **Secrets in openshift-config** — custom route TLS certs reference Secrets with `tls.crt` and `tls.key`
- **ClusterRoles** — `projectAccess.availableClusterRoles` references existing ClusterRole names
- **Ingress/Routes** — ties to cluster ingress configuration; `spec.ingress` is an alternative when Routes are unavailable
- **RBAC/SubjectAccessReview** — perspective visibility can be gated on resource access checks
- **Statuspage.io** — providers can integrate external status page via `pageID`

## Exam-Relevant Points
- The Console operator resource is a **singleton** — there is one `Console` object named `cluster`
- Custom logos go in a **ConfigMap in `openshift-config`** namespace, not in the operator spec directly
- The `spec.route` field is **DEPRECATED**; `spec.ingress` is the modern alternative for custom URLs
- `unsupportedConfigOverrides` **blocks cluster upgrades** and must be removed before upgrading
- Console plugins are enabled by adding their name to the `spec.plugins` array
- Perspective IDs include `"dev"` and `"admin"` — visibility can be `Enabled`, `Disabled`, or `AccessReview`
- Developer catalog sub-catalog types include `"Devfile"`, `"HelmChart"`, `"BuilderImage"`
- The `managementState` field controls operator behavior: Managed, Unmanaged, or Removed
- Custom route secrets require keys `tls.crt` and `tls.key`
- The `ingress.consoleURL` and `ingress.clientDownloadsURL` must use HTTPS; the operator monitors reachability

