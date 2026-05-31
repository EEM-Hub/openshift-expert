---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/node_apis/tuned-tuned-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-node_apis-tuned-tuned-ope.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:53



## Overview

The Tuned custom resource (`tuned.openshift.io/v1`) enables cluster-wide deployment of node-level performance tuning in OpenShift. It defines profiles containing sysctls and other tuning parameters, along with selection logic (recommend rules) that determine which profiles apply to which nodes. The containerized TuneD daemons running on each node are responsible for applying the actual tuning.

## Key Concepts

- **Tuned CR** is a namespaced resource managed by the Cluster Node Tuning Operator
- **Profiles** (`.spec.profile[]`) define the actual tuning data consumed by TuneD daemons; each requires a `name` and `data` field
- **Recommend rules** (`.spec.recommend[]`) contain selection logic that maps profiles to nodes; each requires a `priority` (integer, 0 = highest) and `profile` name
- **Match rules** (`.spec.recommend[].match[]`) select nodes/pods by label; multiple match entries are joined by logical **OR**, while nested `match` within a match entry uses logical **AND**
- Match `type` can be `node` or `pod` (defaults to `node` if omitted); matching by label value is optional — presence of the label alone can suffice
- **machineConfigLabels** on a recommend entry triggers automatic MachineConfig creation for settings that require host-level changes (e.g., kernel boot parameters)
- **managementState** supports values: `Force`, `Managed`, `Unmanaged`, `Removed`
- **Operand configuration** allows enabling debug mode and controlling `reapply_sysctl` behavior for the TuneD daemon

## Commands and Syntax

```yaml
apiVersion: tuned.openshift.io/v1
kind: Tuned
metadata:
  name: example
  namespace: openshift-cluster-node-tuning-operator
spec:
  profile:
    - name: my-profile
      data: |
        [main]
        summary=Custom tuning profile
        [sysctl]
        net.core.somaxconn=4096
  recommend:
    - profile: my-profile
      priority: 20
      match:
        - label: node-role.kubernetes.io/worker
          type: node
      machineConfigLabels:
        machineconfiguration.openshift.io/role: worker
```

**API endpoints:**
- `GET /apis/tuned.openshift.io/v1/tuneds` — list all Tuned objects cluster-wide
- `POST /apis/tuned.openshift.io/v1/namespaces/{namespace}/tuneds` — create a Tuned
- `GET|PUT|PATCH|DELETE /apis/tuned.openshift.io/v1/namespaces/{namespace}/tuneds/{name}` — CRUD on a specific Tuned

## Relationships

- **Cluster Node Tuning Operator** — manages Tuned CRs and deploys containerized TuneD daemons
- **MachineConfig / MachineConfigPool** — Tuned can auto-generate MachineConfigs via `machineConfigLabels` for kernel boot parameters; matches MachineConfigPool's `machineConfigSelector`
- **Node labels** — match rules use node/pod labels to target tuning profiles
- **Performance Addon Operator** (now merged into Node Tuning Operator) — uses Tuned under the hood for latency-sensitive workloads

## Exam-Relevant Points

- Priority `0` is the **highest** priority for Tuned profile selection
- Match rules at the same level are combined with **OR**; nested match rules use **AND**
- Match `type` defaults to **node** when omitted
- `machineConfigLabels` causes automatic **MachineConfig creation** — this is how kernel boot parameters get applied
- Tuned is a **namespaced** resource (typically in `openshift-cluster-node-tuning-operator`)
- The `data` and `name` fields are **required** in `.spec.profile[]`; `priority` and `profile` are **required** in `.spec.recommend[]`
- The `label` field is **required** in match rules; `value` is optional (label existence alone can match)

