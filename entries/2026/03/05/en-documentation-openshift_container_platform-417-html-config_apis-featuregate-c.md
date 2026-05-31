---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/featuregate-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-featuregate-c.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:49



## Overview

The FeatureGate resource (`config.openshift.io/v1`) is a cluster-scoped API object that controls the enablement and disablement of feature gates across an OpenShift cluster. The canonical instance is named `cluster`. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **FeatureGate** is a cluster-wide singleton (named `cluster`) that controls which features are enabled or disabled.
- **`.spec.featureSet`** — Controls which predefined set of feature gates is active. The default is empty (standard feature set). Changing this can cause **irreversible changes** to the cluster.
- **`CustomNoUpgrade`** — A special featureSet value that allows enabling/disabling arbitrary features. Using it is **unsupported, cannot be undone, and prevents upgrades**. Typos or invalid combinations can break the cluster irrecoverably.
- **`.spec.customNoUpgrade`** — Only usable when `featureSet` is set to `"CustomNoUpgrade"`. Allows granular control of individual feature gates.
- **`.status.featureGates`** — Lists enabled and disabled feature gates keyed by payload version. Operators (other than CVO and cluster-config-operator) must read this to determine which features to activate for the version they manage.
- **`.status.conditions`** — Known condition type: `DeterminationDegraded`.
- Feature gate lists in status may **change during the cluster's lifetime** as `.spec.featureSet` values change.
- Only feature gates with a `.version` matching `ClusterVersion.status` will appear in `.status.featureGates`.

## Commands and Syntax

```bash
# Read the cluster FeatureGate
oc get featuregate cluster -o yaml

# API endpoint to read
GET /apis/config.openshift.io/v1/featuregates/cluster

# API endpoint to read status
GET /apis/config.openshift.io/v1/featuregates/cluster/status

# Patch the FeatureGate (use with extreme caution)
PATCH /apis/config.openshift.io/v1/featuregates/cluster
```

**API Endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/config.openshift.io/v1/featuregates` | DELETE (collection), GET (list), POST (create) |
| `/apis/config.openshift.io/v1/featuregates/{name}` | DELETE, GET, PATCH, PUT |
| `/apis/config.openshift.io/v1/featuregates/{name}/status` | GET, PATCH, PUT |

## Relationships

- **ClusterVersion** — Feature gate status entries reference versions from `ClusterVersion.status`.
- **CVO (Cluster Version Operator)** and **cluster-config-operator** — These operators are the primary managers of feature gate state; other operators consume `.status.featureGates`.
- **All cluster operators** — Must read `.status.featureGates`, find their managed version, and reconcile enabled/disabled features in their operands.
- **Cluster upgrades** — The `CustomNoUpgrade` featureSet directly blocks cluster upgrades.

## Exam-Relevant Points

- The canonical FeatureGate resource name is always `cluster`.
- Setting `featureSet` to `CustomNoUpgrade` is **unsupported, irreversible, and blocks upgrades** — this is a critical warning to remember.
- Operators must read `.status.featureGates` (not `.spec`) to determine which features are active for their version.
- The default `featureSet` is empty (no value), which applies the standard feature set.
- FeatureGate is a **cluster-scoped** resource under `config.openshift.io/v1` — it is not namespaced.
- Compatibility Level 1: stable for 12 months or 3 minor releases within a major release.

