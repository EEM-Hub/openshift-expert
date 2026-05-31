---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/config-apis
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-config-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:48

## Overview

The Config APIs in OpenShift Container Platform 4.17 are cluster-wide configuration resources under the `config.openshift.io/v1` API group (with some under `helm.openshift.io/v1beta1`). These custom resources define global settings for core platform subsystems—networking, authentication, image handling, ingress, builds, scheduling, and more. Most use the canonical instance name `cluster` and are singleton resources.

## Key Concepts

- **Config API group**: `config.openshift.io/v1` — contains ~21 cluster-scoped configuration resources that control platform behavior
- **Canonical name**: Most Config API resources use a single instance named `cluster` (singleton pattern)
- **Compatibility Level 1**: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer) — applies to most resources
- **Compatibility Level 2**: Stable for 9 months or 3 minor releases — applies to Helm chart repositories (`helm.openshift.io/v1beta1`)
- **All resources are of type `object`** (Kubernetes custom resources)

### Config API Resources (23 total):

| Resource | Purpose |
|----------|---------|
| **APIServer** | Serving certs, client CA, CORS domains shared by kube-apiserver and openshift-apiserver |
| **Authentication** | Cluster-wide auth settings (OAuth, webhook token authenticators) |
| **Build** | Default and override build settings for the entire cluster |
| **ClusterOperator** | Holds current state of an operator; used by operators to report status |
| **ClusterVersion** | ClusterVersionOperator config; automatic update parameters |
| **Console** | Web console config including logout URL and public URL |
| **DNS** | Cluster-wide DNS information |
| **FeatureGate** | Cluster-wide feature gate configuration |
| **HelmChartRepository** | Cluster-wide proxied Helm chart repo config (v1beta1) |
| **Image** | Imagestream import policies, external registry trust bundles, allowed/blocked registries |
| **ImageDigestMirrorSet** | Registry mirror rules using digest pull specifications |
| **ImageContentPolicy** | Registry mirror rules (general) |
| **ImageTagMirrorSet** | Registry mirror rules using tag pull specifications |
| **Infrastructure** | Cluster-wide infrastructure information |
| **Ingress** | Default ingress domain for routes |
| **Network** | IP address pools for services/pods, network plugin config |
| **Node** | Node-specific feature configuration |
| **OAuth** | Integrated OAuth server config (only honored when Authentication type is `IntegratedOAuth`) |
| **OperatorHub** | Enable/disable default hub sources for OperatorHub |
| **Project** | Cluster-wide project settings |
| **ProjectHelmChartRepository** | Namespace-scoped proxied Helm chart repo config (v1beta1) |
| **Proxy** | Cluster-wide proxy configuration |
| **Scheduler** | Kubernetes Scheduler config and placement decisions |

## Commands and Syntax

No specific CLI commands on this reference page, but these resources are accessed via:

```bash
# View a config resource
oc get <resource>.config.openshift.io cluster -o yaml

# Examples
oc get apiserver.config.openshift.io cluster -o yaml
oc get ingress.config.openshift.io cluster -o yaml
oc get network.config.openshift.io cluster -o yaml
oc get oauth.config.openshift.io cluster -o yaml
oc edit image.config.openshift.io cluster
```

## Relationships

- **Authentication ↔ OAuth**: OAuth config is only honored when Authentication has `type: IntegratedOAuth`
- **APIServer**: Shared config consumed by both kube-apiserver and openshift-apiserver
- **Image / ImageDigestMirrorSet / ImageContentPolicy / ImageTagMirrorSet**: Family of resources governing image registry behavior and mirroring
- **Network**: Configures the CNI plugin and pod/service CIDRs — relates to cluster networking operators
- **ClusterOperator ↔ ClusterVersion**: ClusterVersion drives updates; ClusterOperators report their status
- **Ingress**: Defines the default domain used by Routes
- **HelmChartRepository vs ProjectHelmChartRepository**: Cluster-scoped vs namespace-scoped Helm repo configs

## Exam-Relevant Points

- The canonical name for most Config API resources is **`cluster`** — they are singletons
- **OAuth config only takes effect when Authentication type is `IntegratedOAuth`**
- **Three image mirror resources** exist: `ImageContentPolicy` (general), `ImageDigestMirrorSet` (digest-based), `ImageTagMirrorSet` (tag-based)
- **ClusterOperator** is how operators report their state — not for configuring operators
- **ClusterVersion** controls automatic updates
- **Ingress** config holds the default ingress domain for routes
- **Network** config is where pod/service CIDR and network plugin are set
- **Build** config sets cluster-wide build defaults and overrides (can be overridden per BuildConfig)
- Compatibility Level 1 = 12 months / 3 minor releases; Level 2 = 9 months / 3 minor releases
- **Proxy** resource configures cluster-wide egress proxy settings
- **FeatureGate** enables/disables feature gates cluster-wide
- **Scheduler** influences pod placement decisions globally

