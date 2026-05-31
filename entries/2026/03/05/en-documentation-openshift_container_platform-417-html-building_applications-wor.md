---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/working-with-helm-charts
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-wor.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:37

## Overview
This page covers working with Helm charts in OpenShift Container Platform 4.17, including understanding Helm concepts, installing the Helm CLI, configuring custom chart repositories (both cluster-scoped and namespace-scoped), installing charts, creating custom charts, and managing credentials/certificates for private repositories.

## Key Concepts
- **Helm** is a software package manager for deploying applications to OpenShift/Kubernetes clusters
- **Chart**: a packaging format — a collection of files describing OpenShift/Kubernetes resources
- **Release**: a running instance of a chart in a cluster
- **Revision**: an incremental snapshot created each time a chart is installed, upgraded, or rolled back
- **HelmChartRepository** (cluster-scoped CR): `helm.openshift.io/v1beta1` kind that cluster admins use to add chart repos visible across the cluster
- **ProjectHelmChartRepository** (namespace-scoped CR): `helm.openshift.io/v1beta1` kind that project members with appropriate RBAC can use to add repos scoped to their namespace
- Users with namespace-scoped repos can see charts from **both** cluster-scoped and namespace-scoped repos
- Red Hat provides a default chart repository at `https://charts.openshift.io/`
- Helm charts can be **Red Hat Certified** — an automated workflow ensures security compliance and platform integration
- If all chart repositories are removed (cluster or namespace level), the Helm option disappears from the Developer Console UI
- The Developer Catalog in the web console displays available Helm charts
- Chart.yaml `apiVersion` should be `v2` for Helm 3 charts; chart versions follow SemVer 2.0.0

## Commands and Syntax

**Install Helm CLI (Linux amd64):**
```bash
curl -L https://mirror.openshift.com/pub/openshift-v4/clients/helm/latest/helm-linux-amd64 -o /usr/local/bin/helm
chmod +x /usr/local/bin/helm
helm version
```

**Add and use a chart repo:**
```bash
helm repo add openshift-helm-charts https://charts.openshift.io/
helm repo update
helm install example-vault openshift-helm-charts/hashicorp-vault
helm list
```

**Create a custom chart:**
```bash
helm lint          # validate chart formatting
helm install nodejs-chart nodejs-ex-k
```

**Add cluster-scoped Helm chart repository CR:**
```yaml
apiVersion: helm.openshift.io/v1beta1
kind: HelmChartRepository
metadata:
  name: <name>
spec:
  connectionConfig:
    url: <helm-chart-repository-url>
```

**Add namespace-scoped Helm chart repository CR:**
```yaml
apiVersion: helm.openshift.io/v1beta1
kind: ProjectHelmChartRepository
metadata:
  name: <name>
spec:
  name: <chart-repo-display-name>
  description: <description>
  connectionConfig:
    url: <helm-chart-repository-url>
```

**Configure credentials and CA certs for private repos:**
```bash
# Create CA cert ConfigMap in openshift-config namespace
oc create configmap helm-ca-cert \
  --from-file=ca-bundle.crt=/path/to/certs/ca.crt \
  -n openshift-config
```

**List namespace-scoped repos:**
```bash
oc get projecthelmchartrepositories --namespace my-namespace
```

## Relationships
- **Developer Console**: Helm charts appear in the Developer Catalog; releases appear in Topology view and Helm Releases page
- **RBAC**: Cluster admins manage cluster-scoped repos; project members with appropriate roles manage namespace-scoped repos
- **Workload types**: Helm charts can create DaemonSet, CronJob, Pod, Deployment, and DeploymentConfig resources
- **Web Terminal**: Helm CLI is available through the web terminal in Developer perspective
- **Operators/Marketplace**: Helm charts are also available via Red Hat Marketplace
- **ConfigMaps and Secrets**: Used in `openshift-config` namespace to store CA certs and credentials for private chart repos

## Exam-Relevant Points
- Helm uses **charts** (package format), **releases** (running instance), and **revisions** (incremental updates)
- Chart.yaml API version must be `v2` for Helm 3
- Default Red Hat chart repo URL: `https://charts.openshift.io/`
- Two CRD kinds for chart repos: **HelmChartRepository** (cluster-scoped) and **ProjectHelmChartRepository** (namespace-scoped)
- Both CRDs use API group `helm.openshift.io/v1beta1`
- `helm lint` validates chart formatting before installation
- `helm repo add`, `helm repo update`, `helm install`, `helm list` are the core CLI workflow
- Namespace-scoped repos require appropriate RBAC permissions but not cluster-admin
- Admins can limit users from creating namespace-scoped repos via namespace roles
- Removing all chart repos hides the Helm option from the Developer Console UI
- CA certificates for private repos are stored as ConfigMaps in the `openshift-config` namespace with key `ca-bundle.crt`

