---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/dnsrecord-ingress-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-dnsrecord-i.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:07



## Overview

The DNSRecord resource (`ingress.operator.openshift.io/v1`) is an internal OpenShift API used by operators to manage DNS records within the public and private zones defined by `dns.config.openshift.io/cluster`. This is **not intended for cluster admin manipulation** — it exists solely for internal operator communication. When `dnsManagementPolicy` is set to "Unmanaged", the ingress operator will not manage DNS records on the cloud provider.

## Key Concepts

- **Internal-only resource**: DNSRecord is explicitly not supported for cluster admin manipulation; it is for inter-operator communication only
- **Compatibility Level 1**: Stable within a major release for a minimum of 12 months or 3 minor releases
- **DNS zones**: Records are managed in zones defined by `dns.config.openshift.io/cluster` under `.spec.publicZone` and `.spec.privateZone`
- **dnsManagementPolicy**: Two valid values — `Managed` (default) and `Unmanaged`. When "Unmanaged", the operator ignores the record and sets the "Published" condition to "Unknown"
- **recordType**: Standard DNS record types such as `A` or `CNAME`
- **recordTTL**: TTL in seconds; defaults to 30 if set to zero. On AWS, TTL is not used for Alias targets but is used for CNAME targets
- **Status tracking per zone**: Each zone has its own status with conditions; the "Published" condition is set to "True" on success, "False" on failure
- **observedGeneration**: Tracks the most recently observed generation so the controller knows which zones need retry on failure
- **Zone identification**: `dnsZone.id` maps to cloud-specific zone identifiers (AWS Route53 hosted zone ID, Azure DNS zone name, GCP managed zone name)
- **Zone tags**: Used on AWS with `resourcegroupstaggingapi` to query DNS hosted zones via tag filters

## Commands and Syntax

**API Group**: `ingress.operator.openshift.io/v1`

**Required spec fields**: `dnsManagementPolicy`, `dnsName`, `recordTTL`, `recordType`, `targets`

**API Endpoints**:
```
# List all DNSRecords (cluster-wide)
GET /apis/ingress.operator.openshift.io/v1/dnsrecords

# Namespaced CRUD
GET    /apis/ingress.operator.openshift.io/v1/namespaces/{namespace}/dnsrecords
POST   /apis/ingress.operator.openshift.io/v1/namespaces/{namespace}/dnsrecords
DELETE /apis/ingress.operator.openshift.io/v1/namespaces/{namespace}/dnsrecords

# Single resource operations
GET    /apis/ingress.operator.openshift.io/v1/namespaces/{namespace}/dnsrecords/{name}
PUT    /apis/ingress.operator.openshift.io/v1/namespaces/{namespace}/dnsrecords/{name}
PATCH  /apis/ingress.operator.openshift.io/v1/namespaces/{namespace}/dnsrecords/{name}
DELETE /apis/ingress.operator.openshift.io/v1/namespaces/{namespace}/dnsrecords/{name}

# Status subresource
GET    /apis/…/dnsrecords/{name}/status
PUT    /apis/…/dnsrecords/{name}/status
PATCH  /apis/…/dnsrecords/{name}/status
```

## Relationships

- **dns.config.openshift.io/cluster**: The cluster DNS configuration that defines the public and private zones where DNSRecords are published
- **Ingress Operator**: The primary consumer/controller of DNSRecord resources; manages the lifecycle of DNS entries on cloud providers
- **IngressController / Routes**: DNSRecords are created by the ingress operator to publish DNS entries for routes and ingress endpoints
- **Cloud provider DNS services**: AWS Route53, Azure DNS, GCP Cloud DNS — the actual DNS services where records are materialized

## Exam-Relevant Points

- DNSRecord is an **internal operator resource** — cluster admins should not directly manipulate it
- The `dnsManagementPolicy` field controls whether the ingress operator manages DNS records; valid values are `Managed` and `Unmanaged`
- Default TTL is **30 seconds** when `recordTTL` is set to zero
- On **AWS**, TTL is ignored for Alias targets but applies to CNAME targets
- The resource is **namespaced**, not cluster-scoped
- The "Published" status condition indicates whether the DNS record was successfully created in a given zone
- When policy is "Unmanaged", existing cloud provider DNS records can be deleted at the cluster admin's discretion

