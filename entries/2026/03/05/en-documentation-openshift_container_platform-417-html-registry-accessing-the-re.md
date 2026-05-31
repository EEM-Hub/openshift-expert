---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/registry/accessing-the-registry
source: sources/en-documentation-openshift_container_platform-417-html-registry-accessing-the-re.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:35



## Overview

This page covers how to access the OpenShift Container Platform integrated image registry, including authenticating, pushing/pulling images, checking registry pod status, viewing logs, and accessing Prometheus metrics. It describes both direct cluster access and the roles required for registry operations.

## Key Concepts

- The integrated registry runs in the `openshift-image-registry` namespace
- Internal registry service endpoint: `image-registry.openshift-image-registry.svc:5000`
- Authentication uses OpenShift tokens (`oc whoami -t`) — the username passed to `podman login` is mostly arbitrary (token carries all auth info), but **usernames containing colons cause login failure**
- Registry roles control access:
  - `registry-viewer` — required to pull images
  - `registry-editor` — required to push images
  - `system:image-builder` — required to push images to a specific project
  - `system:registry` — limits user to pushing only within their own project
- Repository names in the internal registry **must** use `<project>/<name>` format — multiple levels cause authentication errors
- The Image Registry Operator creates routes like `default-route-openshift-image-registry.<cluster_name>`
- Registry metrics are exposed at `/extensions/v2/metrics` (Prometheus format)
- Registry pods include `image-registry` (the registry itself) and `node-ca` pods (one per node)

## Commands and Syntax

**Grant registry roles:**
```bash
oc policy add-role-to-user registry-viewer <user_name>
oc policy add-role-to-user registry-editor <user_name>
```

**Access registry from within the cluster:**
```bash
oc debug nodes/<node_name>
chroot /host
oc login -u kubeadmin -p <password> https://api-int.<cluster>.<domain>:6443
podman login -u kubeadmin -p $(oc whoami -t) image-registry.openshift-image-registry.svc:5000
```

**Push/pull images:**
```bash
podman pull <name.io>/<image>
podman tag <name.io>/<image> image-registry.openshift-image-registry.svc:5000/<project>/<image>
podman push image-registry.openshift-image-registry.svc:5000/<project>/<image>
```

**Check registry pod status:**
```bash
oc get pods -n openshift-image-registry
```

**View registry logs:**
```bash
oc logs deployments/image-registry -n openshift-image-registry
```

**Access metrics (requires ClusterRole):**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus-scraper
rules:
- apiGroups: ["image.openshift.io"]
  resources: ["registry/metrics"]
  verbs: ["get"]
```
```bash
oc adm policy add-cluster-role-to-user prometheus-scraper <username>
curl --insecure -s -u <user>:$(oc whoami -t) \
  https://image-registry.openshift-image-registry.svc:5000/extensions/v2/metrics
```

## Relationships

- **Authentication & Authorization** — requires configured identity provider (IDP); ties into RBAC roles
- **Image Registry Operator** — manages the registry deployment and creates routes
- **Prometheus Monitoring** — registry exposes metrics consumable by the cluster monitoring stack
- **Projects/Namespaces** — images are scoped to projects; push spec must include project name
- **Image Pull Secrets** — related topic for cross-project image references
- **Node Access** — `oc debug nodes/` used to access registry from within the cluster

## Exam-Relevant Points

- The internal registry service address is `image-registry.openshift-image-registry.svc:5000`
- `registry-viewer` = pull, `registry-editor` = push — know which role is needed for which operation
- Push repository format **must** be `<project>/<name>` — not deeper paths
- Registry pods live in the `openshift-image-registry` namespace
- Use `oc logs deployments/image-registry -n openshift-image-registry` to view registry logs
- Metrics endpoint path: `/extensions/v2/metrics`
- The `prometheus-scraper` ClusterRole needs `get` on `registry/metrics` in the `image.openshift.io` API group
- An IDP must be configured before accessing the registry
- `cluster-admin` role is required as a prerequisite for administrative registry tasks
- When using `podman login`, the token is what matters — username is largely irrelevant (but avoid colons)

