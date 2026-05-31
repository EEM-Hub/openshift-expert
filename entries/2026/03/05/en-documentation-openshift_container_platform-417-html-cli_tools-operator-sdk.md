---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cli_tools/operator-sdk
source: sources/en-documentation-openshift_container_platform-417-html-cli_tools-operator-sdk.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:41

## Overview
This page covers the Operator SDK CLI, a development kit for building, testing, and deploying Kubernetes Operators on OpenShift Container Platform. It details installation procedures for Linux and macOS, and provides a full CLI reference for all commands and subcommands. Notably, the Red Hat-supported version of the Operator SDK CLI is **deprecated** as of OCP 4.17 and planned for removal in a future release.

## Key Concepts
- The Operator SDK CLI enables Operator development based on **Go, Ansible, Java, or Helm**
- **Kubebuilder** is embedded as the scaffolding solution for Go-based Operators; existing Kubebuilder projects work as-is
- OCP 4.17 supports **Operator SDK v1.36.1**
- The Red Hat-supported Operator SDK CLI is **deprecated** — not recommended for new projects, only for maintaining existing ones
- Base images for **Ansible-based** and **Helm-based** Operator projects are **not deprecated** — still supported for bug fixes and CVEs
- The community-maintained version lives at sdk.operatorframework.io
- Prerequisites: Go v1.19+, and docker v17.03+ / podman v1.9.3+ / buildah v1.7+

## Commands and Syntax

| Command | Purpose |
|---------|---------|
| `operator-sdk init` | Initialize/scaffold a new Operator project |
| `operator-sdk create api` | Scaffold a Kubernetes API (must run after `init`) |
| `operator-sdk generate bundle` | Generate bundle manifests, metadata, and `bundle.Dockerfile` |
| `operator-sdk generate kustomize manifests` | Generate Kustomize bases for bundle manifests |
| `operator-sdk bundle validate` | Validate an Operator bundle |
| `operator-sdk run bundle` | Deploy an Operator bundle via OLM |
| `operator-sdk run bundle-upgrade` | Upgrade a previously deployed bundle via OLM |
| `operator-sdk cleanup` | Remove resources created by `run` |
| `operator-sdk scorecard` | Validate a bundle and suggest improvements |
| `operator-sdk completion bash/zsh` | Generate shell completions |

**Installation (Linux/macOS):**
```bash
tar xvf operator-sdk-v1.36.1-ocp-linux-x86_64.tar.gz
chmod +x operator-sdk
sudo mv ./operator-sdk /usr/local/bin/operator-sdk
operator-sdk version
```

**Key flags:**
- `run bundle --install-mode`: `AllNamespaces` or `SingleNamespace`
- `run bundle --security-context-config`: `restricted` or `legacy` (default: `legacy`; `restricted` incompatible with `default` namespace)
- `scorecard --output`: `text` (default) or `json`
- `init --plugins`: `ansible.sdk.operatorframework.io/v1`, `go.kubebuilder.io/v2`, `go.kubebuilder.io/v3`, `helm.sdk.operatorframework.io/v1`

**Typical bundle workflow:**
```bash
operator-sdk generate kustomize manifests  # generates Kustomize bases
operator-sdk generate bundle               # generates bundle from bases
# or simply: make bundle (runs both in sequence)
```

## Relationships
- **OLM (Operator Lifecycle Manager):** `run bundle` and `run bundle-upgrade` deploy/upgrade Operators via OLM
- **Kustomize:** Used for generating and customizing bundle manifests (`config/manifests` directory)
- **Scorecard tool:** Validates Operator bundles post-build
- **Pod Security Admission:** The `--security-context-config` flag on `run bundle`, `run bundle-upgrade`, and `scorecard` relates to pod security contexts (`restricted` vs `legacy`)
- **OperatorGroups:** Install modes (`AllNamespaces`, `SingleNamespace`) tie to OperatorGroup membership concepts

## Exam-Relevant Points
- The Operator SDK CLI is **deprecated** in OCP 4.17 — know this status distinction
- Supported Operator types: **Go, Ansible, Helm, Java**
- OCP 4.17 ships Operator SDK **v1.36.1**
- `make bundle` automates running `generate kustomize manifests` followed by `generate bundle`
- The `init` command creates: license file, `PROJECT`, `Makefile`, `go.mod`, `kustomization.yaml`, patch files, and `main.go`
- Default scorecard config path: `bundle/tests/scorecard/config.yaml`
- The `restricted` security context is **not compatible** with the `default` namespace
- Bundle images require the `--index-image` flag (defaults to `quay.io/operator-framework/upstream-opm-builder:latest`)
- Ansible and Helm base images remain supported even though the SDK CLI itself is deprecated

