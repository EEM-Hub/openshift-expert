---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/dns-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-dns-config-op.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:48



## Overview
The DNS custom resource (`config.openshift.io/v1`) is a cluster-scoped configuration object that holds cluster-wide DNS settings in OpenShift Container Platform. The canonical name is always `cluster`. It defines the base domain for the cluster and references public and private DNS hosted zones used for DNS record management. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts
- **Singleton resource**: The DNS config object is always named `cluster` — there is only one per cluster.
- **`baseDomain`**: The base domain for the cluster (e.g., `openshift.example.com`). All managed DNS records are sub-domains of this. Immutable once set.
- **`privateZone`**: References the DNS hosted zone for records only accessible within the cluster. Immutable once set. If nil, no private records are created.
- **`publicZone`**: References the DNS hosted zone for records accessible from the internet. Immutable once set. If nil, no public records are created.
- **Zone identification**: Both `privateZone` and `publicZone` support `id` (zone identifier) and `tags` (for tag-based lookup, primarily on AWS).
- **Platform-specific config** (`spec.platform`): Currently only supports `AWS` as a named platform type. The `aws` sub-field allows specifying a `privateZoneIAMRole` ARN for assuming an IAM role when managing the private hosted zone.
- **Immutability**: `baseDomain`, `privateZone`, and `publicZone` cannot be changed after initial creation.
- **Compatibility Level 1**: Stable API guaranteed for 12 months or 3 minor releases.

## Commands and Syntax
```bash
# Read the cluster DNS configuration
oc get dns.config.openshift.io cluster -o yaml

# API endpoint to read DNS config
GET /apis/config.openshift.io/v1/dnses/cluster
```

Example resource structure:
```yaml
apiVersion: config.openshift.io/v1
kind: DNS
metadata:
  name: cluster
spec:
  baseDomain: openshift.example.com
  publicZone:
    id: Z2ABCDEF123456
  privateZone:
    id: Z9GHIJKL789012
  platform:
    type: AWS
    aws:
      privateZoneIAMRole: "arn:aws:iam::123456789:role/dns-role"
```

## Relationships
- **Ingress / Routes**: The base domain feeds into default ingress domain (`apps.<baseDomain>`) and API server DNS (`api.<baseDomain>`).
- **Infrastructure resource** (`infrastructures.config.openshift.io`): The platform type in the DNS config aligns with the cluster's infrastructure provider.
- **Cloud provider integration**: Zone IDs map to AWS Route 53 hosted zones, Azure DNS zones, or GCP managed zones.
- **Cluster installation**: The DNS config is typically set during install and is immutable afterward — the installer populates `baseDomain`, `publicZone`, and `privateZone`.

## Exam-Relevant Points
- The DNS config resource is **always named `cluster`** — this is the canonical name.
- `baseDomain`, `publicZone`, and `privateZone` are **immutable after creation**.
- If `publicZone` is nil, **no public DNS records are created** (relevant for private/disconnected clusters).
- If `privateZone` is nil, **no private DNS records are created**.
- The API group is `config.openshift.io/v1`, not `operator.openshift.io` — distinguish between the DNS *config* object and the DNS *operator* object.
- Platform-specific DNS config currently only supports `AWS` with `privateZoneIAMRole` for cross-account DNS management.
- Zone lookup supports both `id` (direct identifier) and `tags` (AWS resource group tagging API).

