---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/getting_started/openshift-cli
source: sources/en-documentation-openshift_container_platform-417-html-getting_started-openshift.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:17



## Overview

This page is a hands-on tutorial for creating, building, and deploying applications on OpenShift Container Platform 4.17 using the `oc` CLI. It walks through the complete lifecycle: logging in, creating a project, deploying a container image, building an app from source (S2I), connecting to a MongoDB database, and managing the application with scaling, labels, probes, and resource limits.

## Key Concepts

- **Projects** are OpenShift extensions to Kubernetes namespaces with additional features like user self-provisioning, policies, constraints, and service accounts
- **`oc new-app`** can deploy from an existing container image OR build from source using Source-to-Image (S2I) with the `builder~git-url` syntax
- **Source-to-Image (S2I)** builds: using `python~https://github.com/...` triggers a source build that creates a BuildConfig, ImageStream, Deployment, and Service automatically
- **Routes** expose services externally; `oc create route edge` creates a TLS-terminated route using the default HAProxy router
- **Pods** are the smallest deployable units — one or more containers on one host
- **Deployments** manage pod replicas; scaling is done via `oc scale`
- **Labels** are key-value pairs used to organize, select, and group resources (e.g., `app=national-parks-app`, `role=frontend`)
- **Service accounts** — the `default` SA is auto-created per project and injected into every pod
- **Secrets** store sensitive data (e.g., database credentials) and can be created from literal values and attached to deployments via `oc set env`
- **Health probes** — liveness and readiness probes can be set on deployments using `oc set probe`
- **Resource limits** can be managed via `LimitRange` objects (per-project default CPU/memory) and per-container resource requests

## Commands and Syntax

```bash
# Login
oc login -u=<username> -p=<password> --server=<server> --insecure-skip-tls-verify
oc login <url> --token=<tokenID>
oc login <cluster_url> --web

# Project management
oc new-project user-getting-started --display-name="Getting Started with OpenShift"

# Grant view permissions to default SA
oc adm policy add-role-to-user view -z default -n user-getting-started

# Deploy from container image
oc new-app quay.io/openshiftroadshow/parksmap:latest --name=parksmap \
  -l 'app=national-parks-app,component=parksmap,role=frontend,app.kubernetes.io/part-of=national-parks-app'

# Create edge-terminated route
oc create route edge parksmap --service=parksmap

# Inspect resources
oc get pods
oc describe pods
oc get service
oc get route

# Scale deployment
oc scale --current-replicas=1 --replicas=2 deployment/parksmap

# S2I build from source
oc new-app python~https://github.com/openshift-roadshow/nationalparks-py.git \
  --name nationalparks -l 'app=national-parks-app,component=nationalparks,role=backend,...'

# Watch build logs
oc get builds
oc logs -f builds/nationalparks-1

# Deploy MongoDB from template with env vars
oc new-app quay.io/centos7/mongodb-36-centos7 --name mongodb-nationalparks \
  -e MONGODB_USER=mongodb -e MONGODB_PASSWORD=mongodb -e MONGODB_DATABASE=mongodb ...

# Create secret and attach to deployment
oc create secret generic nationalparks-mongodb-parameters \
  --from-literal=DATABASE_SERVICE_NAME=mongodb-nationalparks ...
oc set env --from=secret/nationalparks-mongodb-parameters deploy/nationalparks

# Labels
oc label route nationalparks type=parksmap-backend

# Liveness/readiness probes
oc set probe deployment/parksmap --liveness --get-url=http://:8080/ws/healthz/ --initial-delay-seconds=30
oc set probe deployment/parksmap --readiness --get-url=http://:8080/ws/healthz/ --initial-delay-seconds=30

# Resource limits via LimitRange
oc create -f <limitrange.yaml>    # sets default CPU/memory per container
```

## Relationships

- **CLI Tools** — this tutorial relies on the `oc` CLI; references `oc login`, `oc new-app`, `oc new-project`, `oc create route`, `oc scale`, `oc set probe`, etc.
- **Authentication & Authorization** — granting roles (`oc adm policy add-role-to-user`) connects to RBAC; the `-z` flag targets service accounts
- **Builds** — S2I builds connect to BuildConfig and ImageStream concepts
- **Networking/Routes** — route creation ties to the HAProxy Ingress Controller and TLS termination concepts
- **Storage/Secrets** — secrets for DB credentials connect to the Secrets and ConfigMaps topic
- **Monitoring/Health** — liveness and readiness probes connect to pod lifecycle and self-healing
- **Resource Management** — LimitRange objects connect to quota and resource management topics
- **Web Console** — a parallel "Getting Started" guide covers the same workflow via the web console

## Exam-Relevant Points

- **`oc new-app` creates multiple resources automatically**: ImageStream, Deployment, Service (and BuildConfig for S2I builds) — know what it creates vs. what you must create separately (routes)
- **Routes must be created separately** — `oc new-app` does NOT create routes; use `oc create route edge`
- **S2I syntax**: `builder~git-url` (e.g., `python~https://github.com/...`) triggers a source build
- **`oc adm policy add-role-to-user view -z default`** — the `-z` flag specifies a service account (not a user)
- **`oc scale` syntax**: `oc scale --replicas=N deployment/<name>`
- **Probes syntax**: `oc set probe deployment/<name> --liveness --get-url=http://:port/path --initial-delay-seconds=N`
- **Secrets**: `oc create secret generic <name> --from-literal=KEY=VALUE` then `oc set env --from=secret/<name> deploy/<name>`
- **Labels for service discovery**: backend services use `type=parksmap-backend` label so the frontend can discover them
- **LimitRange** sets default resource requests/limits per container in a project — know the difference between LimitRange (per-pod defaults) and ResourceQuota (project-wide totals)
- **`oc get builds` and `oc logs -f builds/<name>`** for monitoring build progress
- **Edge routes** provide TLS termination at the router level

