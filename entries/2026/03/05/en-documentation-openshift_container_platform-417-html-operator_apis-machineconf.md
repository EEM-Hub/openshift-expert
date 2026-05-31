---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/machineconfiguration-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-machineconf.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:12



## Overview

The MachineConfiguration resource (`operator.openshift.io/v1`) configures the Machine Config Operator (MCO) in OpenShift. It controls how machine configurations are applied to cluster nodes, including boot image management, node disruption policies for minimizing downtime during updates, and operator logging. It is a Compatibility Level 1 API (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- **MachineConfiguration** is a singleton cluster-scoped resource that governs MCO behavior
- **managedBootImages**: Controls automatic boot image updates for machine resources during cluster upgrades, ensuring new machines boot with current cluster version images. When omitted, no boot images are updated.
- **nodeDisruptionPolicy**: Allows admins to define granular node disruption actions (drain, reload, restart, reboot) for MachineConfig-based updates, reducing unnecessary downtime. Does **not** affect cluster upgrades, which still disrupt nodes as needed.
- **Node disruption action types**: `Reboot`, `Drain`, `Reload`, `Restart`, `DaemonReload`, `None`
  - `Reboot` and `None` cannot be combined with other actions
  - `Reload`/`Restart` require a `serviceName` target
  - Actions are applied in order; a reboot from other incoming changes supersedes these actions
- **managementState**: Controls whether the operator manages the component
- **logLevel** / **operatorLogLevel**: Coarse-grained logging — valid values: `Normal`, `Debug`, `Trace`, `TraceAll`
- **unsupportedConfigOverrides**: Overrides final operator config — unsupported by Red Hat, blocks cluster upgrades, must be removed before upgrading
- **forceRedeploymentReason**: Mechanism to force redeployment of a previously failed deployment with a unique string explaining why it should now succeed
- **failedRevisionLimit** / **succeededRevisionLimit**: Control how many static pod installer revisions to retain (-1 = unlimited, 0/unset = 5)

## Commands and Syntax

**Boot image management — update all MachineSets:**
```yaml
spec:
  managedBootImages:
    machineManagers:
    - apiGroup: machine.openshift.io
      resource: machinesets
      selection:
        mode: All
```

**Boot image management — partial (label-selected) MachineSets:**
```yaml
spec:
  managedBootImages:
    machineManagers:
    - apiGroup: machine.openshift.io
      resource: machinesets
      selection:
        mode: Partial
        partial:
          machineResourceSelector:
            matchLabels:
              environment: production
```

**Node disruption policy — reload a service on file change:**
```yaml
spec:
  nodeDisruptionPolicy:
    files:
    - path: /etc/my-config.conf
      actions:
      - type: Reload
        reload:
          serviceName: my-service.service
    units:
    - name: my-custom.service
      actions:
      - type: Restart
        restart:
          serviceName: my-custom.service
    sshkey:
      actions:
      - type: None
```

**Service name format**: `${NAME}${SERVICETYPE}` (max 255 chars). Valid service types: `.service`, `.socket`, `.device`, `.mount`, `.automount`, `.swap`, `.target`, `.path`, `.timer`, `.snapshot`, `.slice`, `.scope`.

## Relationships

- **Machine Config Operator (MCO)**: This resource configures the MCO, which manages node-level configuration via MachineConfig objects
- **MachineConfig**: The nodeDisruptionPolicy references files and units defined in MachineConfig resources
- **MachineSets** (`machine.openshift.io`): The managedBootImages feature targets MachineSets for boot image updates
- **Ignition**: SSH key policy maps to `ignition.sshkeys` in MachineConfig
- **Cluster upgrades**: nodeDisruptionPolicy only affects day-2 MachineConfig changes, not upgrade-driven changes
- **Status conditions**: Uses standard Kubernetes condition types — `Available`, `Progressing`, `Degraded`

## Exam-Relevant Points

- The `nodeDisruptionPolicy` reduces downtime for **MachineConfig-based updates only** — it has **no effect on cluster upgrades**
- Valid disruption action types: `Reboot`, `Drain`, `Reload`, `Restart`, `DaemonReload`, `None` — know that `Reboot` and `None` are mutually exclusive with other actions
- `managedBootImages` must be explicitly configured — when omitted, boot images are **not** updated during upgrades
- The only valid `apiGroup` for machineManagers is `machine.openshift.io`; the only valid `resource` is `machinesets`
- `unsupportedConfigOverrides` **blocks cluster upgrades** and must be removed before upgrading
- Selection modes for boot images: `All` (every MachineSet) vs `Partial` (label-selector filtered)
- Maximum limits: 50 file entries, 50 unit entries, 10 actions per entry
- Default revision limits (failed/succeeded) are 5 when set to 0 or unset

