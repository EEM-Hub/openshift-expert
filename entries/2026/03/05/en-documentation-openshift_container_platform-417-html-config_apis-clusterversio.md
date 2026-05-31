---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/clusterversion-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-clusterversio.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:47

## Overview

The ClusterVersion resource (`config.openshift.io/v1`) is the primary configuration object for the Cluster Version Operator (CVO). It controls automatic updates, tracks cluster version history, manages optional cluster capabilities, and reports available/conditional updates. It is a cluster-scoped, singleton resource that defines the desired cluster version and reconciles the cluster toward that state.

## Key Concepts

- **ClusterVersion** is a Compatibility Level 1 API (stable for 12+ months or 3 minor releases)
- The CVO continuously reconciles the cluster toward the version defined in `.spec.desiredUpdate`
- **clusterID** (required) is an RFC4122 UUID that uniquely identifies the cluster
- **channel** controls which update stream the cluster subscribes to (e.g., `stable-4.17`, `fast-4.17`, `candidate-4.17`); default channel contains production-appropriate stable updates
- **upstream** can override the default update server (Cincinnati/OSUS)
- **capabilities** allow enabling/disabling optional core cluster components via `baselineCapabilitySet` and `additionalEnabledCapabilities`; default baseline is `vCurrent`
- **overrides** let administrators mark CVO-managed components as `unmanaged`, preventing the operator from creating or updating those objects
- **conditionalUpdates** are updates recommended only if the cluster meets specific conditions; `availableUpdates` are unconditionally recommended
- **Conditional update risks** can use PromQL queries to evaluate whether a cluster matches a risk profile
- **Status conditions**: `Available` (desired version reached), `Progressing` (update in progress), `Degraded` (update blocked by error)
- Conditions are only valid when `metadata.generation == status.observedGeneration`
- **Update history** entries have state `Completed` or `Partial`; newest first; only limited history is preserved
- The `verified` field on history entries indicates whether the update image was properly verified before installation
- The `force` flag on `desiredUpdate` bypasses verification and upgradeable checks — use only when image authenticity is confirmed out of band

## Commands and Syntax

```bash
# View cluster version
oc get clusterversion
oc get clusterversion version -o yaml

# Trigger an upgrade by setting desiredUpdate
oc patch clusterversion version --type merge -p \
  '{"spec":{"desiredUpdate":{"version":"4.17.5"}}}'

# Upgrade using a specific image (version is ignored when image is set)
oc patch clusterversion version --type merge -p \
  '{"spec":{"desiredUpdate":{"image":"quay.io/openshift-release-dev/ocp-release@sha256:..."}}}'

# Force an update (bypasses verification)
oc patch clusterversion version --type merge -p \
  '{"spec":{"desiredUpdate":{"version":"4.17.5","force":true}}}'

# Change update channel
oc patch clusterversion version --type merge -p \
  '{"spec":{"channel":"stable-4.17"}}'

# Set architecture to Multi (single → multi only)
oc patch clusterversion version --type merge -p \
  '{"spec":{"desiredUpdate":{"version":"4.17.5","architecture":"Multi"}}}'
```

**API Endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/config.openshift.io/v1/clusterversions` | GET (list), POST (create), DELETE (delete collection) |
| `/apis/config.openshift.io/v1/clusterversions/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/config.openshift.io/v1/clusterversions/{name}/status` | GET, PUT, PATCH |

**desiredUpdate field interaction rules:**
| image | version | architecture | Result |
|-------|---------|-------------|--------|
| set | set | set | API validation error |
| set | set | unset | version ignored, image used |
| set | unset | set | API validation error |
| set | unset | unset | image used |
| unset | set | set | version + desired arch select image |
| unset | set | unset | version + current arch select image |
| unset | unset | set | API validation error |
| unset | unset | unset | API validation error |

## Relationships

- **Cluster Version Operator (CVO)** — the controller that watches this resource and drives updates
- **ClusterOperator** — CVO manages individual operators; status conditions use `ClusterOperatorStatusCondition`
- **Cincinnati / Update Service (OSUS)** — provides the graph of available updates; controlled by `upstream` and `channel`
- **Capabilities** — relates to optional operators (e.g., console, marketplace, baremetal) that can be toggled
- **Release images** — container images referenced in `desiredUpdate.image` and `status.history[].image`
- **PromQL / Monitoring** — conditional update risks use PromQL to evaluate cluster state

## Exam-Relevant Points

- `oc get clusterversion` is the primary command to check cluster version and update status
- The **channel** field determines which updates are offered; changing channel changes available updates
- Setting `desiredUpdate` triggers an upgrade; setting it back to a previous version attempts a **rollback** (not all rollbacks succeed)
- The `force` flag bypasses verification — know when and why this is dangerous
- **architecture** field only supports transitioning from single to `Multi`; cannot go back
- **baselineCapabilitySet** defaults to `vCurrent`; capabilities can be extended but understand the implications
- Status conditions: know the meaning of `Available`, `Progressing`, and `Degraded`
- `availableUpdates` = unconditionally recommended; `conditionalUpdates` = recommended only if cluster meets conditions
- History state: `Completed` = fully applied, `Partial` = not fully applied or failed
- `verified: false` in history means the cluster may not be trusted
- Overrides with `unmanaged: true` prevent CVO from managing a component — useful for troubleshooting but risky
- When `image` is specified in `desiredUpdate`, `version` is silently ignored

