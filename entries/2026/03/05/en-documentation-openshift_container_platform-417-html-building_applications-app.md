---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/application-health
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-app.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:32



## Overview

This page covers how to monitor application health in OpenShift Container Platform 4.17 using health check probes. It explains the three types of probes (readiness, liveness, and startup), the three test mechanisms (HTTP GET, container command, TCP socket), configurable probe parameters, and how to set up and manage health checks via both the CLI and the Developer perspective in the web console.

## Key Concepts

- **Readiness probe** — determines if a container is ready to accept service requests. On failure, the kubelet removes the pod from available service endpoints; on recovery, it re-adds it.
- **Liveness probe** — determines if a container is still running. On failure, the kubelet kills the container; the pod then responds based on its `restartPolicy` (`Always` or `OnFailure` → restart).
- **Startup probe** — indicates whether the application within a container has started. All other probes are disabled until the startup probe succeeds. If it doesn't succeed in time, the container is killed per `restartPolicy`.
- **Probe test types:**
  - **HTTP GET** — succeeds if HTTP response code is between 200–399. Supports `scheme` (HTTP/HTTPS), `path`, `port`, `httpHeaders`.
  - **Container Command (`exec`)** — succeeds if the command exits with status `0`.
  - **TCP Socket** — succeeds if a TCP connection can be established on the specified port.
- **Probe parameters and defaults:**
  - `initialDelaySeconds` — delay before first probe (default: `0`)
  - `periodSeconds` — interval between probes (default: `10`; must be > `timeoutSeconds`)
  - `timeoutSeconds` — probe timeout (default: `1`; must be < `periodSeconds`)
  - `successThreshold` — consecutive successes to reset status (default: `1`; **must be `1` for liveness probes**)
  - `failureThreshold` — allowed failures before action (default: `3`)
- **Failure consequences by probe type:**
  - Liveness → container is restarted
  - Readiness → pod is marked `Unready`
  - Startup → container is killed, subject to `restartPolicy`
- You **cannot** use the CLI to add or edit health checks for an existing pod — you must edit the `DeploymentConfig` object or use the Developer web console.

## Commands and Syntax

**Creating a pod with health checks:**
```bash
oc create -f <file-name>.yaml
```

**Verifying health check status:**
```bash
oc describe pod my-application
```

**Combined probe example (all three probe types on one container):**
```yaml
spec:
  containers:
  - name: my-container
    image: registry.k8s.io/goproxy:0.1
    livenessProbe:
      tcpSocket:
        port: 8080
      initialDelaySeconds: 15
      periodSeconds: 20
      timeoutSeconds: 10
    readinessProbe:
      httpGet:
        host: my-host
        scheme: HTTPS
        path: /healthz
        port: 8080
    startupProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      failureThreshold: 30
      periodSeconds: 20
      timeoutSeconds: 10
```

**Startup probe to delay liveness probe (slow-starting apps):**
```yaml
startupProbe:
  httpGet:
    path: /healthz
    port: 8080
  failureThreshold: 30
  periodSeconds: 10
# Max startup time: 30 × 10s = 300s (5 minutes)
```

## Relationships

- **Pods and Deployments** — probes are defined in pod specs within Deployments or DeploymentConfigs.
- **Services and Endpoints** — readiness probes directly affect whether a pod receives traffic via Services (kubelet manages endpoint list).
- **Restart Policies** — liveness and startup probe failures interact with `restartPolicy` (`Always`, `OnFailure`, `Never`).
- **Developer Perspective / Topology View** — the web console provides GUI-based probe management and health check failure monitoring under the Observe tab.
- **Scheduling and Resource Management** — probes inform the platform about container health, which affects rolling deployments, scaling decisions, and self-healing behavior.

## Exam-Relevant Points

- Know the three probe types and their distinct behaviors: readiness (removes from endpoints), liveness (kills/restarts container), startup (gates other probes).
- Know the three test mechanisms: HTTP GET (200–399 = success), exec command (exit 0 = success), TCP socket (connection = success).
- `timeoutSeconds` must be **lower** than `periodSeconds`.
- `successThreshold` **must be 1** for liveness probes.
- Default values: `initialDelaySeconds=0`, `periodSeconds=10`, `timeoutSeconds=1`, `successThreshold=1`, `failureThreshold=3`.
- Startup probe formula: `failureThreshold × periodSeconds` = maximum startup time allowed.
- You cannot add health checks to an existing pod via CLI — must edit the DeploymentConfig or use the web console.
- HTTP GET probe default scheme is `HTTP`; when `host` is not defined, `PodIP` is used.
- If `initialDelaySeconds` < `periodSeconds`, the first readiness probe may fire at an unpredictable time between the two values.

