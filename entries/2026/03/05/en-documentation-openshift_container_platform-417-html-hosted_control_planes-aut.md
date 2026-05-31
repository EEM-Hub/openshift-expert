---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/authentication-and-authorization-for-hosted-control-planes
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-aut.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:23

## Overview
This page covers authentication and authorization for hosted control planes (HCP) in OpenShift Container Platform 4.17. It explains how to configure the built-in OAuth server on a hosted cluster using identity providers, how the Cloud Credential Operator (CCO) works with AWS STS in hosted clusters, and how Operator authors can enable CCO-based workflows with STS.

## Key Concepts
- Hosted clusters include a **built-in OAuth server** for authentication; identity providers are configured post-cluster-creation
- OAuth configuration is done by editing the **`HostedCluster` custom resource** under `spec.configuration.oauth.identityProviders`
- **Supported identity providers**: `oidc`, `htpasswd`, `keystone`, `ldap`, `basic-authentication`, `request-header`, `github`, `gitlab`, `google`
- **Adding any identity provider removes the default `kubeadmin` user provider**
- Most identity providers require **at least one `NodePool` replica** configured in advance (DNS traffic routes through worker nodes); exceptions: `htpasswd` and `request-header`
- The **Cloud Credential Operator (CCO)** runs in the hosted control plane and supports **manual mode only** for hosted clusters on AWS
- The management cluster may use CCO modes other than manual, but hosted clusters default to manual
- Operator pods mount a `serviceAccountToken` volume by default for STS credential references
- The `CredentialsRequest` object workflow enables Operators to obtain short-term, limited-privilege AWS credentials via STS

## Commands and Syntax

**Edit HostedCluster for OAuth configuration:**
```shell
oc edit hostedcluster <hosted_cluster_name> -n <hosted_cluster_namespace>
```

**OAuth configuration in HostedCluster CR (OpenID example):**
```yaml
apiVersion: hypershift.openshift.io/v1alpha1
kind: HostedCluster
metadata:
  name: <hosted_cluster_name>
  namespace: <hosted_cluster_namespace>
spec:
  configuration:
    oauth:
      identityProviders:
      - openID:
          claims:
            email:
              - <email_address>
            name:
              - <display_name>
            preferredUsername:
              - <preferred_username>
          clientID: <client_id>
          clientSecret:
            name: <client_id_secret_name>
          issuer: https://example.com/identity
        mappingMethod: lookup
        name: IAM
        type: OpenID
```

**Verify CCO is in manual mode:**
```shell
oc get cloudcredentials <hosted_cluster_name> \
  -n <hosted_cluster_namespace> \
  -o=jsonpath={.spec.credentialsMode}
# Expected output: Manual
```

**Verify serviceAccountIssuer is set:**
```shell
oc get authentication cluster --kubeconfig <hosted_cluster_name>.kubeconfig \
  -o jsonpath --template '{.spec.serviceAccountIssuer }'
```

**CSV annotation for CCO/STS support:**
```yaml
metadata:
  annotations:
    features.operators.openshift.io/token-auth-aws: "true"
```

**RBAC for CredentialsRequest in CSV:**
```yaml
install:
  spec:
    clusterPermissions:
    - rules:
      - apiGroups:
        - "cloudcredential.openshift.io"
        resources:
        - credentialsrequests
        verbs:
        - create
        - delete
        - get
        - list
        - patch
        - update
        - watch
```

## Relationships
- **OAuth / Identity Providers**: Same identity provider types as standalone OCP, but configured through the `HostedCluster` CR rather than the cluster's OAuth CR directly
- **Cloud Credential Operator (CCO)**: Runs in the hosted control plane; integrates with AWS STS for short-term credentials
- **CredentialsRequest / Secret workflow**: CCO detects `CredentialsRequest` objects and generates `Secret` objects containing AWS credentials
- **Operator Lifecycle Manager (OLM)**: Operator authors must add CSV annotations and RBAC to support CCO/STS workflows
- **NodePool**: Required for DNS resolution by most identity providers (worker node dependency)
- **Web console**: Alternative path to configure OAuth via API Explorer > HostedCluster > Edit YAML

## Exam-Relevant Points
- The **only CCO mode supported for hosted clusters on AWS is manual** — this is the default
- Adding **any** identity provider to OAuth config **removes the default `kubeadmin` provider**
- `htpasswd` and `request-header` are the only identity providers that do **not** require `NodePool` replicas configured in advance
- OAuth is configured in `spec.configuration.oauth` of the **`HostedCluster` CR** (not a separate OAuth CR)
- The OpenID `issuer` field must use **`https` without query or fragment components**
- The OpenID `clientID` must allow redirect to `https://oauth-openshift.apps.<cluster_name>.<cluster_domain>/oauth2callback/<idp_provider_name>`
- The `mappingMethod` controls how provider identities map to `User` objects
- The annotation `features.operators.openshift.io/token-auth-aws: "true"` declares Operator support for CCO/STS
- The web identity token path for STS is `/var/run/secrets/openshift/serviceaccount/token`
- `CredentialsRequest` objects are created in the `openshift-cloud-credential-operator` namespace

