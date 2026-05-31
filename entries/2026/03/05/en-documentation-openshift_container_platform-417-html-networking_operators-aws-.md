---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators/aws-load-balancer-operator-1
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators-aws-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:43

## Overview
The AWS Load Balancer Operator deploys and manages the AWS Load Balancer Controller in OpenShift Container Platform. It integrates AWS Application Load Balancers (ALB) and Network Load Balancers (NLB) into cluster infrastructure, automatically discovering VPC and subnet information. The Operator is installed via OperatorHub and supports STS-based authentication using the Cloud Credential Operator. It provisions both ALB (via Ingress) and NLB (via Service type LoadBalancer) resources.

## Key Concepts
- **AWS Load Balancer Operator** manages the lifecycle of the **AWS Load Balancer Controller** — they are separate components (Operator deploys/configures the Controller)
- Only supported on **x86_64** architecture; does **not** support AWS GovCloud
- IP traffic mode is **disabled** (only works on EKS, not OCP) — consequently, pod readiness gates are unavailable
- Service type must be **NodePort** (not LoadBalancer or ClusterIP) when used with the controller
- NLB support uses **instance** target type only
- Operator auto-tags public subnets with `kubernetes.io/role/elb` if the tag is missing
- Operator auto-discovers **VPC ID** and **public/private subnets**
- Annotations `kubernetes.io/ingress.class` and `alb.ingress.kubernetes.io/group.name` are **not allowed** (disabled by Operator flags)
- Latest version: **1.2.0** (supports AWS Load Balancer Controller **v2.8.2**)
- Version 1.x.x **cannot auto-upgrade** from Tech Preview 0.x.x — must uninstall operands and delete namespace first
- Platform tags from the `Infrastructure` resource are applied to all AWS objects created by the controller (as of 1.2.0)
- **STS clusters** require two IAM roles: one for the Operator, one for the Controller
- Uses **OIDC** identity provider for STS-based web identity federation
- Supports AWS Outposts for ALB only (NLB **not supported** on Outposts)
- FIPS-compliant clusters require TLS 1.2 minimum (fixed in 1.1.0)

## Commands and Syntax

**Check infrastructure ID:**
```bash
oc get infrastructure cluster -o=jsonpath="{.status.infrastructureName}"
```

**Get OIDC DNS info:**
```bash
oc get authentication.config cluster -o=jsonpath="{.spec.serviceAccountIssuer}"
```

**Deploy Operator — check subscription install plan:**
```bash
oc -n aws-load-balancer-operator get sub aws-load-balancer-operator --template='{{.status.installplan.name}}{{"\n"}}'
oc -n aws-load-balancer-operator get ip <install_plan_name> --template='{{.status.phase}}{{"\n"}}'
```

**Verify deployment:**
```bash
oc get -n aws-load-balancer-operator deployment/aws-load-balancer-operator-controller-manager
```

**STS setup with ccoctl:**
```bash
curl --create-dirs -o <dir>/operator.yaml https://raw.githubusercontent.com/openshift/aws-load-balancer-operator/main/hack/operator-credentials-request.yaml

ccoctl aws create-iam-roles \
    --name <name> \
    --region=<aws_region> \
    --credentials-requests-dir=<dir> \
    --identity-provider-arn <oidc_arn>
```
Note: IAM role name must be **≤ 12 characters**.

**Subscription with ROLEARN for STS:**
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: aws-load-balancer-operator
  namespace: aws-load-balancer-operator
spec:
  channel: stable-v1
  name: aws-load-balancer-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  config:
    env:
    - name: ROLEARN
      value: "<albo_role_arn>"
```

**Ingress with ALB (including Outpost subnet):**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <app>
  annotations:
    alb.ingress.kubernetes.io/subnets: <subnet_id>
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /
            pathType: Exact
            backend:
              service:
                name: <app>
                port:
                  number: 80
```

**AWS CLI method — create trust policy and IAM role:**
```bash
aws iam create-role --role-name albo-operator --assume-role-policy-document file://albo-operator-trust-policy.json
aws iam put-role-policy --role-name albo-operator --policy-name perms-policy-albo-operator --policy-document file://albo-operator-permission-policy.json
```

## Relationships
- **Cloud Credential Operator (CCO)** — used via `ccoctl` to create IAM roles for STS clusters
- **OperatorHub / OLM** — installation via Subscription and OperatorGroup
- **Ingress Controller** — ALB Operator provides an alternative ingress path using AWS ALB (ingressClassName: alb)
- **AWS Outposts** — ALB supported, NLB not supported
- **Infrastructure resource** — Operator reads platform tags and cluster metadata
- **OIDC / STS** — federated identity for secure credential provisioning
- **VPC / Subnets** — Operator auto-discovers and tags network resources

## Exam-Relevant Points
- The Operator requires service type **NodePort** — not LoadBalancer or ClusterIP
- IP traffic mode is **disabled** on OCP (only works on EKS)
- Only **x86_64** architecture is supported; **no AWS GovCloud** support
- NLB uses **instance** target type only
- Two separate IAM roles needed for STS: one for the **Operator**, one for the **Controller**
- IAM role name limit: **≤ 12 characters** when using ccoctl
- The `ROLEARN` environment variable is set in the **Subscription** spec to configure STS
- Operator namespace: `aws-load-balancer-operator`
- Operator auto-tags public subnets with `kubernetes.io/role/elb`
- Cannot upgrade from 0.x.x to 1.x.x automatically — must uninstall and delete namespace
- Outposts: ALB yes, NLB no; must annotate Ingress with subnet (Outpost OR VPC, not both)
- Annotations `kubernetes.io/ingress.class` and `alb.ingress.kubernetes.io/group.name` are **disabled**
- Operator waits for secrets to be created before reaching `Available` status on STS clusters

