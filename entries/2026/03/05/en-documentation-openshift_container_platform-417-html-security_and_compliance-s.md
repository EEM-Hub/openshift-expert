---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_and_compliance/seccomp-profiles
source: sources/en-documentation-openshift_container_platform-417-html-security_and_compliance-s.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:47



## Overview

Seccomp (secure computing mode) is a Linux kernel feature used in OpenShift Container Platform to limit the system calls a containerized process can make. In OCP 4.17, the `restricted-v2` SCC is applied to all newly created pods by default, which enforces the `runtime/default` seccomp profile. Administrators can also create and apply custom seccomp profiles using MachineConfig objects.

## Key Concepts

- **Seccomp** restricts a container's process to a subset of available Linux system calls
- Seccomp profiles are stored as **JSON files on disk** at `/var/lib/kubelet/seccomp/`
- The default seccomp profile is referenced as **`runtime/default`**
- **`restricted-v2` SCC** is the default SCC for all newly created pods in OCP 4.17
- Seccomp profiles **cannot be applied to privileged containers**
- Seccomp permissions are **broader than SELinux** — SELinux restricts operations like `write` system-wide, while seccomp filters specific syscalls
- `restricted-v2` is **more restrictive** than `restricted` — it does not allow `privilegeEscalation`
- Pod annotations for seccomp (`seccomp.security.alpha.kubernetes.io/pod`) are **deprecated** in OCP 4.17

## Commands and Syntax

**Verify SCC and seccomp on a pod:**
```bash
oc get pods -n <namespace>
oc get pod <pod-name> -n <namespace> -o yaml
```

**Grant an SCC to a service account (for workloads needing privilegeEscalation):**
```bash
oc -n <workload-namespace> adm policy add-scc-to-user <scc-name> -z <serviceaccount_name>
```

**Create custom seccomp profile via MachineConfig:**
```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: worker
  name: custom-seccomp
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      files:
      - contents:
          source: data:text/plain;charset=utf-8;base64,<hash>
        filesystem: root
        mode: 0644
        path: /var/lib/kubelet/seccomp/seccomp-nostat.json
```

**Reference custom profile in SCC:**
```yaml
seccompProfiles:
- localhost/<custom-name>.json
```

**Apply custom profile to a workload:**
```yaml
spec:
  securityContext:
    seccompProfile:
      type: Localhost
      localhostProfile: <custom-name>.json
```

## Relationships

- **Security Context Constraints (SCCs):** Seccomp profiles are enforced through SCCs; the `restricted-v2` SCC mandates `runtime/default`
- **MachineConfig:** Custom seccomp profiles are deployed to nodes via MachineConfig objects
- **Admission Controller:** Validates seccomp profiles against SCCs allowed by the user's role during deployment
- **SELinux:** Complementary security mechanism — seccomp filters syscalls while SELinux restricts operations
- **Kubelet:** Executes pods with the specified seccomp profile after SCC admission

## Exam-Relevant Points

- Default SCC for new pods in OCP 4.17 is **`restricted-v2`**, which applies `runtime/default` seccomp profile
- Seccomp **cannot** be applied to privileged containers
- Custom seccomp profiles go in **`/var/lib/kubelet/seccomp/`** and must be deployed to **all worker nodes**
- In upgraded clusters, both `restricted` and `restricted-v2` SCCs are available; `restricted-v2` takes precedence as more restrictive
- In newly installed OCP 4.11+ clusters, only `restricted-v2` is available by default — workloads requiring `privilegeEscalation: true` need explicit SCC grants
- The `seccompProfile.type: Localhost` with `localhostProfile` is the current (non-deprecated) way to apply custom profiles
- Pod annotations method for seccomp is **deprecated** in OCP 4.17

