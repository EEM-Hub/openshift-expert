---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operators/developing-operators
source: sources/en-documentation-openshift_container_platform-417-html-operators-developing-oper.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:20

## Overview

This page covers the Operator SDK, a component of the Operator Framework, used to develop, build, test, and deploy Kubernetes Operators on OpenShift Container Platform. It details the SDK's purpose, installation on Linux/macOS, and provides quickstart and tutorial walkthroughs for building Go-based Operators. Notably, the Red Hat-supported version of the Operator SDK CLI is **deprecated** in OCP 4.17 and planned for removal in a future release.

## Key Concepts

- **Operators** are Kubernetes-native applications that automate management of complex, stateful applications (provisioning, scaling, backup/restore)
- **Operator Framework** is the open source toolkit; **Operator SDK** is its CLI component for building Operators
- The Operator SDK uses the **controller-runtime** library under the hood
- **Kubebuilder** is embedded into the Operator SDK as the scaffolding solution for Go-based Operators — existing Kubebuilder projects work as-is
- Operator types supported: **Go**, **Ansible**, **Helm**, and **Java**
- The **Manager** (`main.go`) registers schemes for all CR API definitions, sets up controllers and webhooks
- Manager namespace watching options: single namespace (default — where Operator runs), all namespaces (`Namespace: ""`), or specific set via `MultiNamespacedCacheBuilder`
- **OCP 4.17 supports Operator SDK v1.36.1**
- The `PROJECT` file (Kubebuilder format) tracks project metadata (domain, layout, repo, plugins)
- Base images for Ansible-based and Helm-based Operator projects are **NOT deprecated** — runtime functionality and config APIs remain supported

## Commands and Syntax

```bash
# Install Operator SDK (Linux)
tar xvf operator-sdk-v1.36.1-ocp-linux-x86_64.tar.gz
chmod +x operator-sdk
sudo mv ./operator-sdk /usr/local/bin/operator-sdk
operator-sdk version

# Initialize a Go-based Operator project
operator-sdk init --domain=example.com --repo=github.com/example-inc/memcached-operator

# Create an API (CRD + controller)
operator-sdk create api --resource=true --controller=true --group cache --version v1 --kind Memcached

# Build and push Operator image
make docker-build docker-push IMG=<registry>/<user>/<image_name>:<tag>

# Install CRD and deploy
make install
make deploy IMG=<registry>/<user>/<image_name>:<tag>

# Apply sample CR
oc apply -f config/samples/cache_v1_memcached.yaml -n memcached-operator-system

# View Operator logs
oc logs deployment.apps/memcached-operator-controller-manager -c manager -n memcached-operator-system

# Cleanup
oc delete -f config/samples/cache_v1_memcached.yaml -n memcached-operator-system
make undeploy
```

**Manager namespace configuration (Go):**
```go
// Watch single namespace (default)
mgr, err := ctrl.NewManager(cfg, manager.Options{Namespace: namespace})

// Watch all namespaces
mgr, err := ctrl.NewManager(cfg, manager.Options{Namespace: ""})

// Watch specific namespaces
mgr, err := ctrl.NewManager(cfg, manager.Options{
   NewCache: cache.MultiNamespacedCacheBuilder(namespaces),
})
```

## Relationships

- **Operator Lifecycle Manager (OLM)**: Handles installation, upgrade, and RBAC of Operators on-cluster; SDK integrates with OLM for packaging
- **Custom Resource Definitions (CRDs)**: Operators define new APIs via CRDs; the SDK scaffolds these
- **controller-runtime**: The underlying library the SDK builds upon
- **Kubebuilder**: Embedded scaffolding tool for Go-based Operators
- **Prometheus Operator**: Metrics are automatically set up in Go-based Operators for clusters with Prometheus deployed
- **Go modules**: Required (`GO111MODULE=on`); `--repo` flag needed when creating projects outside `$GOPATH/src/`

## Exam-Relevant Points

- **Operator SDK CLI is deprecated** in OCP 4.17 — not recommended for new projects, but existing projects can still use it
- **Ansible and Helm base images are NOT deprecated** — only the SDK CLI tooling is
- OCP 4.17 supports **Operator SDK v1.36.1**
- Operator SDK supports four languages: **Go, Ansible, Helm, Java**
- The development workflow: create project → define CRD APIs → specify watched resources → implement reconciliation logic → build/deploy
- `operator-sdk init` uses the **Go plugin by default**
- `--repo` flag is **required** when creating a project outside `$GOPATH/src/`
- Prerequisites include **cluster-admin permissions** and Go 1.21+
- Manager default behavior watches **only the namespace where the Operator runs**
- To watch all namespaces, set `Namespace: ""` in Manager options
- The Operator is deployed to namespace `<project>-system` (e.g., `memcached-operator-system`)

