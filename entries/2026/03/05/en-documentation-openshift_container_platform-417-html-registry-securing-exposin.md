---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/registry/securing-exposing-registry
source: sources/en-documentation-openshift_container_platform-417-html-registry-securing-exposin.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:36

## Overview
By default, the OpenShift image registry is secured with TLS and is not exposed outside the cluster. To access it externally, administrators must explicitly expose it via a route — either using the built-in `defaultRoute` parameter or by configuring custom routes with optional custom TLS certificates.

## Key Concepts
- The OpenShift image registry serves traffic over TLS by default
- The registry is **not** exposed outside the cluster at installation time (change from previous OCP versions)
- External access requires creating a **route** to the registry
- Two methods to expose: **defaultRoute** (automatic) or **custom routes** (manual)
- The registry operator resource is `configs.imageregistry.operator.openshift.io/cluster`
- The default route is created in the `openshift-image-registry` namespace
- Custom routes allow specifying a custom hostname and TLS certificate
- `--tls-verify=false` can be used with podman if the cluster's default route certificate is untrusted

## Commands and Syntax

**Enable default route:**
```bash
oc patch configs.imageregistry.operator.openshift.io/cluster --patch '{"spec":{"defaultRoute":true}}' --type=merge
```

**Get the route hostname:**
```bash
HOST=$(oc get route default-route -n openshift-image-registry --template='{{ .spec.host }}')
```

**Extract Ingress Operator certificate:**
```bash
oc extract secret/$(oc get ingresscontroller -n openshift-ingress-operator default -o json | jq '.spec.defaultCertificate.name // "router-certs-default"' -r) -n openshift-ingress --confirm
```

**Trust the certificate (RHEL):**
```bash
sudo mv tls.crt /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust enable
```

**Login with podman:**
```bash
podman login -u kubeadmin -p $(oc whoami -t) $HOST
```

**Create custom route TLS secret:**
```bash
oc create secret tls public-route-tls -n openshift-image-registry --cert=</path/to/tls.crt> --key=</path/to/tls.key>
```

**Custom route configuration in operator CR:**
```yaml
spec:
  routes:
    - name: public-routes
      hostname: myregistry.mycorp.organization
      secretName: public-route-tls
```

## Relationships
- **Registry Operator** — manages the image registry; must be deployed first
- **Ingress Operator** — provides the router and default certificates for routes; must be deployed first
- **Routes** — the mechanism used to expose internal services externally
- **Ingress Controller** — holds the default certificate used by routes (`router-certs-default` secret in `openshift-ingress` namespace)
- **Image Registry** — the backing service being exposed (topic: registry configuration, storage backends)
- **RBAC** — requires `cluster-admin` role to expose the registry

## Exam-Relevant Points
- The registry is **not exposed by default** — this is a key difference from earlier OCP versions
- The resource to patch is `configs.imageregistry.operator.openshift.io/cluster`
- Setting `spec.defaultRoute: true` creates a route named `default-route` in `openshift-image-registry`
- The default route uses the Ingress Operator's certificate (not a registry-specific cert)
- Custom routes require editing the operator CR's `spec.routes` array with `name`, `hostname`, and optionally `secretName`
- `secretName` should only be set when providing custom TLS — otherwise the Ingress Operator default cert is used
- Authentication to the exposed registry uses `oc whoami -t` to get the OAuth token
- The trusted CA path on RHEL is `/etc/pki/ca-trust/source/anchors/`

