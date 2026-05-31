---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_apis/securitycontextconstraints-security-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-security_apis-securitycon.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:51



## Overview

SecurityContextConstraints (SCCs) are an OpenShift-specific API resource (`security.openshift.io/v1`) that govern what security-sensitive settings a pod or container may request. They control access to host resources (network, PID, IPC, ports, directories), privilege escalation, capabilities, volumes, SELinux contexts, seccomp profiles, and user/group ID strategies. SCCs are the OpenShift equivalent (and superset) of Kubernetes PodSecurityPolicies.

## Key Concepts

- **SCC is an OpenShift extension** — API group is `security.openshift.io/v1`. Historical exposure under the core Kubernetes API group is deprecated.
- **Required boolean fields**: `allowHostDirVolumePlugin`, `allowHostIPC`, `allowHostNetwork`, `allowHostPID`, `allowHostPorts`, `allowPrivilegedContainer`, `readOnlyRootFilesystem` — these must always be specified.
- **Capabilities management** uses three fields:
  - `allowedCapabilities` — caps a pod author may optionally add
  - `defaultAddCapabilities` — caps added automatically unless pod drops them
  - `requiredDropCapabilities` — caps that are always dropped and cannot be added
  - A capability must not appear in both `allowedCapabilities` and `requiredDropCapabilities`
- **`allowPrivilegeEscalation`** — controls whether a process can gain more privileges than its parent; defaults to `true` if unset.
- **Priority field** — integer that influences SCC evaluation order. Higher value = tried first. Equal-priority SCCs are sorted most-restrictive-first, then by name.
- **Users and Groups fields** — determine which users/groups may use a given SCC.
- **Strategy fields**: `runAsUser`, `fsGroup`, `supplementalGroups`, `seLinuxContext` — each defines a strategy for how the corresponding security context property is determined.
- **Volume control**: `volumes` is a whitelist of allowed volume plugin types. Use `"*"` to allow all, `["none"]` to allow none.
- **Sysctl control**: `allowedUnsafeSysctls` and `forbiddenSysctls` support exact names and prefix matching with `*`.
- **Seccomp**: `seccompProfiles` lists allowed profiles; first non-wildcard profile is used as default when generating pod values.

## Commands and Syntax

**API Endpoints:**

```
# List / create / delete collection
GET/POST/DELETE /apis/security.openshift.io/v1/securitycontextconstraints

# Read / update / delete a specific SCC
GET/PUT/PATCH/DELETE /apis/security.openshift.io/v1/securitycontextconstraints/{name}
```

**Common CLI equivalents:**
```bash
oc get scc
oc describe scc <name>
oc edit scc <name>
oc adm policy add-scc-to-user <scc-name> -z <service-account>
```

**Create/update parameters:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict` (fail on unknown/duplicate fields)

## Relationships

- **Pod admission**: SCCs are evaluated during pod admission — the admission controller selects the most appropriate SCC the requesting user/service account has access to.
- **RBAC**: Access to SCCs is granted via RBAC (ClusterRoles/RoleBindings or `oc adm policy` commands).
- **Replaces PSP**: SCCs serve a similar role to the deprecated Kubernetes PodSecurityPolicy, but are OpenShift-specific and more feature-rich.
- **SecurityContext**: SCCs constrain what values are valid in a pod's `securityContext` and container-level `securityContext`.
- **Service Accounts**: Pods run under service accounts; the SCC available to a pod depends on the service account's SCC grants.

## Exam-Relevant Points

- SCCs are **cluster-scoped** resources (not namespaced).
- The API group is `security.openshift.io/v1` — the old core API group exposure is **deprecated**.
- **Priority determines evaluation order** — higher priority SCCs are tried first; ties broken by restrictiveness, then name.
- `requiredDropCapabilities` **cannot** be re-added — they are always dropped.
- `allowPrivilegeEscalation` defaults to **true** if unset.
- `readOnlyRootFilesystem: true` **forces** read-only root filesystem; the SCC will deny pods requesting a writable root FS.
- The seven required boolean fields must be understood — they are the core security controls for host resource access and privilege.
- Volume whitelisting uses `"*"` for all and `["none"]` for none.
- SCCs are granted to users/groups/service accounts — know how to bind them (`oc adm policy add-scc-to-user`).

