---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators/external-dns-operator-1
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators-exte.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:46

## Overview

The External DNS Operator deploys and manages ExternalDNS to provide automated DNS name resolution for OpenShift Container Platform services and routes by synchronizing cluster resources with external DNS providers. It supports AWS, Azure, Google Cloud (GCP), and Infoblox, and is installed via OperatorHub or CLI into the `external-dns-operator` namespace.

## Key Concepts

- **Purpose**: Automatically creates and manages DNS records on external providers so hostnames resolve directly to OCP resources (services and routes)
- **Architecture**: x86_64 only — no other architectures are supported
- **API Group**: `externaldns.olm.openshift.io/v1beta1`
- **Source types**: `Service` (LoadBalancer, ClusterIP, NodePort, ExternalName) or `OpenShiftRoute`
- **TXT registry**: ExternalDNS uses TXT record prefixes (`external-dns-<record_type>-<domain>`) for ownership tracking, which imposes domain name length limits
- **Domain name length limits**: CNAME max 44 chars, A record max 48 chars; AzureDNS wildcard CNAME max 42, wildcard A max 46
- **Update strategy**: Changed from `Rolling` to `Recreate` in v1.2
- **Channel**: `stable-v1`
- **Catalog source**: `redhat-operators` in `openshift-marketplace`
- **AWS shared VPC**: Supported since v1.2 — allows creating DNS records in a different AWS account
- **AWS GovCloud**: Supported for general use but **not** supported on STS-enabled clusters
- **HCP (Hosted Control Plane) clusters**: Supported since v1.3

## Commands and Syntax

**Installation (CLI method)** — three resources required:
```yaml
# 1. Namespace
apiVersion: v1
kind: Namespace
metadata:
  name: external-dns-operator

# 2. OperatorGroup
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: external-dns-operator
  namespace: external-dns-operator
spec:
  upgradeStrategy: Default
  targetNamespaces:
  - external-dns-operator

# 3. Subscription
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: external-dns-operator
  namespace: external-dns-operator
spec:
  channel: stable-v1
  installPlanApproval: Automatic
  name: external-dns-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
```

**ExternalDNS CR for Route source (AWS)**:
```yaml
apiVersion: externaldns.olm.openshift.io/v1beta1
kind: ExternalDNS
metadata:
  name: sample-aws
spec:
  domains:
  - filterType: Include
    matchType: Exact
    name: testextdnsoperator.apacshift.support
  provider:
    type: AWS
  source:
    type: OpenShiftRoute
    openshiftRouteOptions:
      routerName: default
```

**ExternalDNS CR for Service source**:
```yaml
spec:
  source:
    type: Service
    service:
      serviceType:
        - LoadBalancer
        - ClusterIP
    labelFilter:
      matchLabels:
        external-dns.mydomain.org/publish: "yes"
    hostnameAnnotation: "Allow"   # or "Ignore" (default)
    fqdnTemplate:
    - "{{.Name}}.myzonedomain.com"
```

**Key verification commands**:
```bash
# Check install plan name
oc -n external-dns-operator get sub external-dns-operator --template='{{.status.installplan.name}}{{"\n"}}'

# Check install plan status
oc -n external-dns-operator get ip <install_plan_name> --template='{{.status.phase}}{{"\n"}}'

# Check operator deployment
oc get -n external-dns-operator deployment/external-dns-operator

# View operator logs
oc logs -n external-dns-operator deployment/external-dns-operator -c external-dns-operator

# Fetch AWS credentials from cluster
export AWS_ACCESS_KEY_ID=$(oc get secrets aws-creds -n kube-system --template={{.data.aws_access_key_id}} | base64 -d)
export AWS_SECRET_ACCESS_KEY=$(oc get secrets aws-creds -n kube-system --template={{.data.aws_secret_access_key}} | base64 -d)
```

## Relationships

- **OLM (Operator Lifecycle Manager)**: Manages the External DNS Operator lifecycle via Subscription/InstallPlan
- **OperatorHub**: Primary installation method via web console
- **Ingress Controller**: When using `OpenShiftRoute` source, the `routerName` references an Ingress Controller; ExternalDNS uses its canonical name as CNAME target
- **Cloud provider credentials**: Requires secrets (e.g., `aws-creds` in `kube-system` for AWS)
- **Routes and Services**: The two source types that ExternalDNS watches and creates DNS records for
- **DNS providers**: AWS Route 53, Azure DNS, Google Cloud DNS, Infoblox
- **STS (Secure Token Service)**: Interaction with AWS GovCloud is not supported when STS is enabled

## Exam-Relevant Points

- The External DNS Operator is **x86_64 only**
- Installed into the `external-dns-operator` namespace specifically
- Subscription channel is `stable-v1`, source is `redhat-operators`
- Two source types: `Service` and `OpenShiftRoute`
- `hostnameAnnotation: "Allow"` uses the `external-dns.alpha.kubernetes.io/hostname` annotation; default `"Ignore"` uses `fqdnTemplate` instead
- Domain name length limits exist due to TXT registry prefix — CNAME max 44 chars, A max 48 chars
- Domain filtering supports both `Exact` match and regex `Pattern` match
- AWS credentials come from the `aws-creds` secret in `kube-system`
- AWS GovCloud with STS-enabled clusters is **not supported**
- CLI installation requires creating three objects in order: Namespace, OperatorGroup, Subscription
- The `zones` parameter accepts zone IDs; `domains` parameter accepts domain names with filter types

