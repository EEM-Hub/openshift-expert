---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/deployments
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-dep.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:34

## Overview
This page covers the Deployment and DeploymentConfig API objects in OpenShift Container Platform, which provide fine-grained management of application lifecycle. It explains their building blocks (ReplicaSets, ReplicationControllers, Pods), compares the two approaches, describes deployment strategies (Rolling, Recreate, Custom), lifecycle hooks, and operational procedures for managing deployments via the `oc` CLI.

## Key Concepts

- **Deployment** (Kubernetes-native, `apps/v1`) uses **ReplicaSets** as building blocks; **DeploymentConfig** (OpenShift-specific, `apps.openshift.io/v1`) uses **ReplicationControllers**
- **DeploymentConfig is deprecated as of OCP 4.14** — still supported but not recommended; only security/critical fixes
- **Use Deployment objects unless you need a specific DeploymentConfig feature** (triggers, lifecycle hooks, custom strategies, automatic rollbacks)
- **CAP theorem trade-off**: DeploymentConfig prefers **consistency** (deployer pod won't be replaced if node goes down); Deployment prefers **availability** (controller manager with leader election)
- **ReplicaSet** supports set-based selectors (`matchExpressions`); **ReplicationController** supports only equality-based selectors
- **Deployment rollover** is faster — can have many active ReplicaSets; DeploymentConfig limited to two active ReplicationControllers at a time
- **Proportional scaling** works during Deployment rollouts but not during DeploymentConfig rollouts
- **Deployments can be paused mid-rollout**; DeploymentConfig deployer pods cannot be paused
- **DeploymentConfig-only features**: automatic rollbacks, ImageChange triggers, lifecycle hooks (pre/mid/post), custom deployment strategies

### Deployment Strategies
- **Rolling** (default): gradually replaces old pods; supports `maxSurge` and `maxUnavailable` parameters; canary deployments possible; pre/post lifecycle hooks
- **Recreate**: scales down old version to zero, then scales up new version; has downtime; supports pre/mid/post lifecycle hooks (mid-hook runs between scale-down and scale-up)
- **Custom**: user-provided image handles deployment logic; receives `OPENSHIFT_DEPLOYMENT_NAME` and `OPENSHIFT_DEPLOYMENT_NAMESPACE` env vars

### Lifecycle Hooks
- **Hook types**: `execNewPod` (runs command in a new pod) and `tagImages` (tags image into ImageStream)
- **Failure policies**: `Abort` (fail deployment), `Retry` (retry until success), `Ignore` (ignore failure and continue)
- **Rolling strategy**: supports `pre` and `post` hooks
- **Recreate strategy**: supports `pre`, `mid`, and `post` hooks

### Triggers (DeploymentConfig)
- **ConfigChange**: auto-deploys when pod template changes (added by default if no triggers defined)
- **ImageChange**: auto-deploys when a new image appears in a referenced ImageStreamTag; can be set `automatic: true/false`

## Commands and Syntax

```bash
# Start a new rollout (DeploymentConfig)
oc rollout latest dc/<name>

# View deployment history
oc rollout history dc/<name>
oc rollout history dc/<name> --revision=1

# Describe deployment
oc describe dc <name>

# Retry a failed deployment
oc rollout retry dc/<name>

# Rollback
oc rollout undo dc/<name>
oc rollout undo dc/<name> --to-revision=<n>

# Re-enable image change triggers after rollback
oc set triggers dc/<name> --auto

# View logs
oc logs -f dc/<name>
oc logs --version=1 dc/<name>

# Pause/resume a Deployment
oc rollout pause deployments/<name>

# Scale
oc scale dc/<name> --replicas=<n>

# Set image change trigger
oc set triggers dc/<name> --from-image=<image>:<tag> -c <container>

# Set config change trigger
oc set triggers dc/<name> --from-config

# Remove triggers
oc set triggers dc/<name> --from-config --remove
oc set triggers dc/<name> --from-image=<image>:<tag> -c <container> --remove

# Set env vars for rolling strategy
oc set env dc/<name> ROUTE_NAME=<route> -c <container>
```

**Rolling strategy parameters** in DeploymentConfig spec:
```yaml
strategy:
  type: Rolling
  rollingParams:
    maxSurge: 25%        # max pods over desired count during rollout
    maxUnavailable: 25%  # max unavailable pods during rollout
    timeoutSeconds: 120
    pre:
      failurePolicy: Abort
      execNewPod:
        containerName: <name>
        command: ["/usr/bin/command", "arg1"]
```

**Recreate strategy** with mid-hook:
```yaml
strategy:
  type: Recreate
  recreateParams:
    mid:
      failurePolicy: Abort
      execNewPod:
        containerName: <name>
        command: ["/usr/bin/command"]
```

## Relationships

- **ReplicaSets** are managed by **Deployments**; **ReplicationControllers** are managed by **DeploymentConfigs**
- **ImageStreams/ImageStreamTags** drive ImageChange triggers on DeploymentConfigs
- **Routes and Services** integrate with deployments — pods are auto-added/removed from load balancers during rollouts
- **HPA (Horizontal Pod Autoscaler)** can be used for autoscaling; ReplicationControllers do not auto-scale on their own
- **Build configurations** feed into deployments via ImageChange triggers (S2I/BuildConfig → ImageStream → DeploymentConfig)
- **Custom deployment strategies** relate to CI/CD pipeline patterns

## Exam-Relevant Points

- **DeploymentConfig is deprecated since OCP 4.14** — use Deployment objects for new installations
- **Deployment uses ReplicaSets; DeploymentConfig uses ReplicationControllers** — know the pairing
- **CAP theorem**: Deployment favors availability; DeploymentConfig favors consistency
- **Rolling is the default strategy** for DeploymentConfig — provides zero-downtime deployments
- **Recreate strategy causes downtime** — scales old to zero before scaling new up; only strategy with a `mid` lifecycle hook
- **maxSurge** and **maxUnavailable** control rolling update behavior (can be absolute number or percentage)
- **`oc rollout undo`** reverts to last successful revision and **disables image change triggers** (must re-enable with `oc set triggers dc/<name> --auto`)
- **`oc rollout retry`** restarts a failed deployment without creating a new revision
- **If no triggers defined on DeploymentConfig**, a ConfigChange trigger is added by default; empty triggers field means manual-only deployments
- **Lifecycle hook failure policies**: Abort, Retry, Ignore
- **Deployments support**: rollover, proportional scaling, pause mid-rollout
- **DeploymentConfigs support**: automatic rollbacks, ImageChange triggers, lifecycle hooks, custom strategies — features Deployments lack
- **Pod label maximum name length**: 63 characters after parameter expansion

