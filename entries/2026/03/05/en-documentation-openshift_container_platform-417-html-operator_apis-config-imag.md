---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/config-imageregistry-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-config-imag.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:05

## Overview
The `Config` resource (`imageregistry.operator.openshift.io/v1`) is the primary configuration object for the OpenShift internal image registry, managed by the Image Registry Operator. It is a cluster-scoped, singleton resource that controls all aspects of the registry deployment including storage backends, replicas, routing, scheduling, and operational state.

## Key Concepts

- **Singleton Config object**: One `Config` resource per cluster controls the internal image registry instance
- **managementState**: Controls whether the operator actively manages the registry — values include `Managed`, `Unmanaged`, and `Removed`
- **replicas** (required): Number of registry pod instances to run
- **defaultRoute**: Boolean that creates an externally accessible route using the default hostname
- **disableRedirect**: When true, all image data flows through the registry rather than redirecting clients directly to the storage backend (e.g., S3)
- **readOnly**: Prevents pushing new images or deleting existing ones when set to true
- **httpSecret**: Auto-generated secret used by the registry to secure uploads
- **rolloutStrategy**: Controls how registry deployment updates are rolled out
- **logLevel**: Valid values are `Normal`, `Debug`, `Trace`, `TraceAll` (default: `Normal`)
- **Storage backends** (`.spec.storage`): Supports S3, Azure Blob, GCS, OpenStack Swift, PVC, and IBM COS with emptyDir for non-production
- **unsupportedConfigOverrides**: Overrides computed config — **blocks cluster upgrades** and is unsupported by Red Hat
- **Compatibility Level 1**: Stable within a major release for minimum 12 months or 3 minor releases

### Storage Types (`.spec.storage`)
- **s3**: bucket, region, regionEndpoint, virtualHostedStyle, encrypt, keyID, cloudFront settings, trustedCA
- **azure**: accountName, container, cloudName (AzureGermanCloud, AzureChinaCloud, AzureUSGovernmentCloud, etc.)
- **gcs**: bucket, region, projectID, keyID
- **pvc**: claim name (cannot be updated once bound)
- **swift**: authURL, container, domain, domainID, tenant, tenantID, regionName
- **ibmcos**: bucket, location, resourceGroupName, resourceKeyCRN, serviceInstanceCRN
- **emptyDir**: Non-production only; data lost on pod restart

### Status Fields
- **conditions**: Array of operator conditions (type, status, reason, message, lastTransitionTime)
- **generations**: Tracks resource generation for change detection
- **storage**: Reports actual storage configuration in use (may differ from spec during migration)
- **readyReplicas** / **replicas**: Actual vs. desired replica count

## Commands and Syntax

```bash
# View current image registry config
oc get configs.imageregistry.operator.openshift.io cluster -o yaml

# Edit the registry config
oc edit configs.imageregistry.operator.openshift.io cluster

# Patch to expose default route
oc patch configs.imageregistry.operator.openshift.io cluster \
  --type merge --patch '{"spec":{"defaultRoute":true}}'

# Set management state to Managed
oc patch configs.imageregistry.operator.openshift.io cluster \
  --type merge --patch '{"spec":{"managementState":"Managed"}}'

# Set storage to PVC
oc patch configs.imageregistry.operator.openshift.io cluster \
  --type merge --patch '{"spec":{"storage":{"pvc":{"claim":"image-registry-pvc"}}}}'

# Set storage to emptyDir (non-production only)
oc patch configs.imageregistry.operator.openshift.io cluster \
  --type merge --patch '{"spec":{"storage":{"emptyDir":{}}}}'

# Scale replicas
oc patch configs.imageregistry.operator.openshift.io cluster \
  --type merge --patch '{"spec":{"replicas":2}}'
```

## Relationships

- **Image Registry Operator**: The operator watches this Config resource and reconciles the registry deployment accordingly
- **Storage / PVCs**: Storage backend config ties into cluster storage classes and persistent volume infrastructure
- **Routes**: `defaultRoute` and custom `routes[]` connect to the OpenShift Router/Ingress for external access
- **Node scheduling**: `nodeSelector`, `tolerations`, `affinity`, and `topologySpreadConstraints` tie into Kubernetes scheduling
- **Proxy configuration**: `.spec.proxy` settings affect how the registry reaches upstream registries and the API server
- **Cluster upgrades**: `unsupportedConfigOverrides` blocks upgrades if set
- **S3 cloudFront**: Can configure CloudFront CDN distribution with keypair-based signed URLs for image pulls

## Exam-Relevant Points

- The Config resource name is always `cluster` — it is a singleton
- API group is `imageregistry.operator.openshift.io/v1`
- `replicas` is the only **required** field in `.spec`
- `managementState: Removed` removes the registry; `Unmanaged` stops the operator from making changes
- `defaultRoute: true` is how you expose the internal registry externally
- `disableRedirect: true` forces all data through the registry (important for storage backends that aren't directly accessible to clients)
- `readOnly: true` prevents image pushes and deletions
- **emptyDir storage is not production-grade** — data is lost when the pod restarts
- PVC `claim` cannot be changed once set — you must delete and recreate
- `unsupportedConfigOverrides` **blocks cluster upgrades** and is explicitly unsupported
- Storage can be configured for S3, Azure, GCS, Swift, PVC, IBM COS, or emptyDir
- The `logging` field is deprecated in favor of `logLevel`
- Custom routes can be defined with hostname and secretName for TLS

