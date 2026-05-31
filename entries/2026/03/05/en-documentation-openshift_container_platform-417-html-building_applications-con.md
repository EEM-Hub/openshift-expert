---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/config-maps
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-con.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:33

## Overview
ConfigMaps in OpenShift Container Platform provide a mechanism to decouple configuration data from container images, keeping applications portable. They store key-value pairs that can be consumed by pods as environment variables, command-line arguments, or mounted configuration files in volumes.

## Key Concepts
- **ConfigMap** is a Kubernetes/OpenShift object that holds key-value pairs of configuration data
- Supports both text data (`data` field) and binary data (`binaryData` field, Base64-encoded)
- Similar to Secrets, but designed for non-sensitive string data
- Three consumption methods: environment variables, command-line arguments, volume mounts
- ConfigMaps are **namespace-scoped** — they can only be referenced by pods in the same project
- ConfigMaps **must be created before** pods that reference them (unless marked optional)
- Only pods created via the API server (CLI, replication controllers) can use ConfigMaps — not pods from `--manifest-url`, `--config` flag, or node REST API

## Commands and Syntax

**Creating a ConfigMap (YAML):**
```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: example-config
  namespace: my-namespace
data:
  key1: value1
  key2: value2
binaryData:
  bar: L3Jvb3QvMTAw    # Base64-encoded binary data
```

**Consuming as environment variables (individual keys):**
```yaml
env:
  - name: SPECIAL_LEVEL_KEY
    valueFrom:
      configMapKeyRef:
        name: special-config
        key: special.how
        optional: true          # pod starts even if key/configmap missing
```

**Consuming all keys as environment variables:**
```yaml
envFrom:
  - configMapRef:
      name: env-config
```

**Using in command-line arguments** (via Kubernetes substitution syntax):
```yaml
command: [ "/bin/sh", "-c", "echo $(SPECIAL_LEVEL_KEY) $(SPECIAL_TYPE_KEY)" ]
```

**Mounting as a volume (all keys become files):**
```yaml
volumes:
  - name: config-volume
    configMap:
      name: special-config
```

**Mounting with custom paths:**
```yaml
volumes:
  - name: config-volume
    configMap:
      name: special-config
      items:
        - key: special.how
          path: path/to/special-key
```

## Relationships
- **Secrets**: ConfigMaps are analogous but for non-sensitive data; Secrets handle sensitive data with additional protections
- **Pods/Containers**: ConfigMaps are consumed by pods through env vars, args, or volume mounts
- **Volumes**: ConfigMap data can be projected into volumes as files
- **Projects/Namespaces**: ConfigMaps are scoped to a namespace and cannot be shared across projects
- **Replication Controllers/Deployments**: Pods created by controllers can consume ConfigMaps

## Exam-Relevant Points
- ConfigMaps **must exist before** the pod starts (unless `optional: true` is set)
- ConfigMaps are **project/namespace-scoped** — cannot be referenced cross-namespace
- `env` + `configMapKeyRef` injects individual keys; `envFrom` + `configMapRef` injects all keys
- `optional: true` on a `configMapKeyRef` allows the pod to start even if the ConfigMap or key doesn't exist
- When mounted as a volume, each key becomes a filename and each value becomes file content
- The `items` field in a volume's `configMap` spec controls which keys are projected and their file paths
- `binaryData` field is used for non-UTF8 content (e.g., binary files), stored as Base64
- ConfigMaps differ from Secrets in that they are designed for non-sensitive configuration data

