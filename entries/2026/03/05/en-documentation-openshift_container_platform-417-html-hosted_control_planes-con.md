---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/configuring-certificates-for-hosted-control-planes
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-con.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:24

## Overview
This page covers how to configure custom TLS certificates for the Kubernetes API server in hosted control planes (HCP) environments. It describes creating and applying custom API server certificates, customizing the Kubernetes API server DNS name, and troubleshooting certificate-related issues — all of which differ from standalone OpenShift certificate configuration.

## Key Concepts
- **Hosted control planes** use a different certificate configuration workflow than standalone OpenShift clusters
- Custom API server certificates are specified in `spec.configuration.apiServer.servingCerts.namedCertificates` of the `HostedCluster` resource
- The certificate must be stored as a Kubernetes TLS secret (keys: `tls.crt`, `tls.key`) in the **management cluster**
- **Service publishing strategy is immutable** after hosted cluster creation — you must know the API server hostname upfront
- SAN (Subject Alternative Name) conflicts with the internal API endpoint (`api-int`) must be avoided, **except** on AWS with `Private` or `PublicAndPrivate` configurations where the platform handles this
- Setting `kubeAPIServerDNSName` causes the HyperShift Operator to generate a new `kubeconfig` secret named `<cluster_name>-custom-admin-kubeconfig`
- Custom certificates can be configured during **day-1 or day-2** operations

## Commands and Syntax

**Create a TLS secret for the custom certificate:**
```bash
oc create secret tls sample-hosted-kas-custom-cert \
  --cert=path/to/cert.crt \
  --key=path/to/key.key \
  -n <hosted_cluster_namespace>
```

**HostedCluster spec with custom cert and custom DNS:**
```yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: HostedCluster
metadata:
  name: <hosted_cluster_name>
  namespace: <hosted_cluster_namespace>
spec:
  configuration:
    apiServer:
      servingCerts:
        namedCertificates:
        - names:
          - api-custom-cert-sample-hosted.sample-hosted.example.com
          servingCertificate:
            name: sample-hosted-kas-custom-cert
  kubeAPIServerDNSName: api-custom-cert-sample-hosted.sample-hosted.example.com
```

**Retrieve custom admin kubeconfig:**
```bash
kubectl get secret <hosted_cluster_name>-custom-admin-kubeconfig \
  -n <cluster_namespace> \
  -o jsonpath='{.data.kubeconfig}' | base64 -d
```

**Verify TLS certificate SANs:**
```bash
oc get secret -n clusters <serving_certificate_name> \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -text -noout -
```

**Check kube-apiserver logs:**
```bash
oc logs -n <hosted_control_plane_namespace> \
  -l app=kube-apiserver -f -c kube-apiserver
```

## Relationships
- **HyperShift Operator**: Generates the custom `kubeconfig` secret when `kubeAPIServerDNSName` is set
- **HostedCluster resource**: Central configuration point; certificate config lives under `spec.configuration.apiServer`
- **Service publishing strategy**: Immutable after creation; determines how the API server is exposed and affects SAN requirements
- **AWS platform specifics**: `Private`/`PublicAndPrivate` modes have special SAN conflict handling
- **Management cluster vs hosted cluster**: The TLS secret is created on the management cluster, not within the hosted cluster itself

## Exam-Relevant Points
- Custom API server certificates go in `spec.configuration.apiServer.servingCerts.namedCertificates` — not the same path as standalone OpenShift
- The service publishing strategy is **immutable** after cluster creation
- SAN must not conflict with `api-int` (internal API endpoint), except on AWS Private/PublicAndPrivate
- The secret key names must be `tls.crt` and `tls.key`
- The custom kubeconfig secret is automatically named `<cluster_name>-custom-admin-kubeconfig`
- The `names` field in `namedCertificates` cannot match names in `spec.servicePublishingStrategy.*hostname`
- The "show login command" option in the console **cannot** be used with the custom kubeconfig
- Certificate validity period should align with the cluster's expected lifecycle
- Custom DNS domain must be **unique across hosted clusters**
- Troubleshooting order: DNS resolution → TLS certificate validity/SANs → network connectivity → HostedCluster status → kube-apiserver logs

