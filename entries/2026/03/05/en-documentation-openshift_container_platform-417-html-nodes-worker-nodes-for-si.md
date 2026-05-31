---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/worker-nodes-for-single-node-openshift-clusters
source: sources/en-documentation-openshift_container_platform-417-html-nodes-worker-nodes-for-si.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:57

## Overview
This page covers adding worker nodes to single-node OpenShift (SNO) clusters. SNO clusters are designed for constrained or edge deployments with a single control-plane node, but worker nodes can be added for additional capacity. Workers can be added via the OpenShift Cluster Manager web console (Assisted Installer), or programmatically via the Assisted Installer REST API.

## Key Concepts
- **Single-node OpenShift (SNO)** reduces deployment prerequisites to a single host, useful for edge and constrained environments
- **Adding workers does NOT expand the control plane** — the cluster remains single-node from a control-plane perspective
- **High availability is NOT provided** by adding workers; HA for SNO is handled by failing over to another site
- **Tested maximum of 2 worker nodes** is recommended; exceeding this may cause performance degradation or cluster failure
- **All ingress traffic routes to the single control-plane node by default**, even after adding workers
- **CSRs must be approved** during worker node installation — pending certificate signing requests are generated and must be manually approved
- **New worker nodes are encrypted using the same method as the original cluster**
- Adding workers to SNO is only supported for clusters running **OCP 4.11 and later**
- **Not supported** when using the Agent-based installer in disconnected environments

## Commands and Syntax

### Worker Node Minimum Requirements
| Resource | Minimum |
|----------|---------|
| vCPU | 2 cores |
| Memory | 8 GB RAM |
| Storage | 100 GB |

### Required DNS Records
| Usage | FQDN |
|-------|------|
| Kubernetes API | `api.<cluster_name>.<base_domain>` |
| Internal API | `api-int.<cluster_name>.<base_domain>` |
| Ingress route | `*.apps.<cluster_name>.<base_domain>` |

### Assisted Installer REST API Authentication
```bash
# Set offline token from OpenShift Cluster Manager
export OFFLINE_TOKEN=<copied_api_token>

# Exchange for JWT (valid 15 minutes only)
export JWT_TOKEN=$(curl --silent \
  --header "Accept: application/json" \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=refresh_token" \
  --data-urlencode "client_id=cloud-services" \
  --data-urlencode "refresh_token=${OFFLINE_TOKEN}" \
  "https://sso.redhat.com/auth/realms/redhat-external/protocol/openid-connect/token" \
  | jq --raw-output ".access_token")
```

### API-Based Worker Addition Flow
1. Get cluster ID: `oc get clusterversion -o jsonpath='{.items[].spec.clusterID}'`
2. Import cluster via `POST /api/assisted-install/v2/clusters/import`
3. Create InfraEnv via `POST /api/assisted-install/v2/infra-envs` (specifying pull secret, SSH key, image type: `full-iso` or `minimal-iso`)
4. Download discovery ISO from the InfraEnv's `download_url`
5. Boot worker from ISO, wait for host discovery
6. Check host readiness (validations: NTP sync, DNS resolution for api/api-int/apps domains)
7. Trigger install via `POST /api/assisted-install/v2/infra-envs/{infra_env_id}/hosts/{host_id}/actions/install`
8. Approve pending CSRs to complete installation

## Relationships
- **Assisted Installer**: Primary tool for adding workers to SNO clusters (both UI and API)
- **OpenShift Cluster Manager (OCM)**: Required for access; provides API tokens
- **CSR Approval**: Ties into cluster certificate management and node authorization
- **SNO Installation**: This is a Day 2 operation extending a Day 1 SNO deployment
- **Edge/Telco deployments**: Primary use case for SNO with workers
- **DNS Configuration**: Same DNS requirements as standard OCP clusters (api, api-int, *.apps)
- **BMC (Baseboard Management Controller)**: Required when booting with virtual media

## Exam-Relevant Points
- SNO supports a **maximum of 2 worker nodes** (tested limit)
- Adding workers does **NOT** provide HA or expand the control plane
- **Ingress traffic still routes to the control-plane node** by default after adding workers
- Worker node minimum: **2 vCPU, 8 GB RAM, 100 GB storage**
- **CSR approval is mandatory** to complete worker node installation
- JWT tokens for the Assisted Installer API are **valid for 15 minutes only**
- SNO worker node addition requires **OCP 4.11+**
- Three DNS records required: `api.`, `api-int.`, and `*.apps.` under `<cluster_name>.<base_domain>`
- Without persistent IP addresses, **apiserver-to-etcd communication may fail**
- The **Agent-based installer in disconnected environments** does not support adding workers to SNO

