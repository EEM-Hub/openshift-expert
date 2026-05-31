---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_aws/installation-config-parameters-aws
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_aws-install.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:44

## Overview
This page documents all configuration parameters available in the `install-config.yaml` file when deploying an OpenShift Container Platform 4.17 cluster on Amazon Web Services (AWS). Parameters are organized into required, network, optional (general), and optional AWS-specific categories. These parameters cannot be changed after installation.

## Key Concepts

- **install-config.yaml** is the primary configuration file for OCP cluster deployment; current API version is `v1`
- **Parameters are immutable after installation** — networking, platform, and all other settings cannot be changed post-install
- **DNS naming convention**: cluster DNS follows `<metadata.name>.<baseDomain>` format
- **Pull secret** from Red Hat OpenShift Cluster Manager is required for downloading container images from Quay.io
- **OVNKubernetes** is the default (and only listed) CNI network plugin
- **Only IPv4 addresses are supported** for networking configuration
- **Default network CIDRs**:
  - Cluster network (pods): `10.128.0.0/14` with `/23` host prefix (510 pod IPs per node)
  - Service network: `172.30.0.0/16`
  - Machine network: `10.0.0.0/16` (most platforms)
- **Compute replicas** default to 3; minimum is 2
- **Control plane replicas**: supported values are 3 (or 1 for single-node OpenShift)
- **credentialsMode** options: `Mint` (preferred), `Passthrough`, `Manual`, or empty string — if AWS account has SCPs enabled, you must explicitly set this
- **FIPS mode** must be enabled from a RHEL machine already in FIPS mode; cannot use Azure File storage with FIPS
- **Workload partitioning** (`cpuPartitioningMode: AllNodes`) can only be enabled at install time, not after
- **User tags**: up to 25 user-defined tags allowed; 25 are reserved for OpenShift (50 total)
- **Load balancer types**: `Classic` (default) or `NLB`
- **Architecture**: `amd64` or `arm64` — all pools must use the same architecture
- **Publish mode**: `External` (default) or `Internal` (for private clusters)

## Commands and Syntax

**Minimal required parameters:**
```yaml
apiVersion: v1
baseDomain: example.com
metadata:
  name: my-cluster
platform:
  aws:
    region: us-east-1
pullSecret: '{"auths":{"cloud.openshift.com":{"auth":"...","email":"..."}}}'
```

**Network configuration:**
```yaml
networking:
  networkType: OVNKubernetes
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  serviceNetwork:
  - 172.30.0.0/16
  machineNetwork:
  - cidr: 10.0.0.0/16
```

**AWS-specific platform options:**
```yaml
platform:
  aws:
    region: us-east-1
    amiID: ami-xxxxx           # Required for custom RHCOS AMI regions
    hostedZone: Z3URY6TWQ91KVV # Existing Route 53 private hosted zone
    lbType: NLB
    subnets:                   # BYO VPC
    - subnet-xxxxx
    userTags:
      environment: production
    propagateUserTags: true
    serviceEndpoints:          # Custom endpoints (e.g., FIPS)
    - name: ec2
      url: https://ec2.custom.endpoint
```

**Machine pool configuration:**
```yaml
compute:
- name: worker
  replicas: 3
  architecture: amd64
  hyperthreading: Enabled
  platform:
    aws:
      type: m4.2xlarge
      zones:
      - us-east-1a
      - us-east-1b
      rootVolume:
        type: io1
        size: 500
        iops: 4000
        kmsKeyARN: arn:aws:kms:...
controlPlane:
  name: master
  replicas: 3
  platform:
    aws:
      type: m6i.xlarge
```

**Check instance type availability by region:**
```bash
aws ec2 describe-instance-type-offerings --filters Name=instance-type,Values=c7g.xlarge
```

## Relationships

- **Cloud Credential Operator (CCO)**: `credentialsMode` ties into authentication/authorization and determines how cloud credentials are managed
- **Cluster capabilities**: `capabilities` parameter connects to the optional operator framework for reducing cluster footprint
- **BYO VPC**: providing `subnets` requires matching `machineNetwork` CIDRs and pre-associated `hostedZone`
- **Shared VPC installs**: use `hostedZoneRole` to assume cross-account IAM roles
- **RHCOS AMI**: custom AMI IDs are required for certain AWS regions and connect to the RHCOS AMI reference table
- **Feature gates**: `featureSet: TechPreviewNoUpgrade` enables tech preview features but blocks future upgrades
- **IAM**: `iamProfile` and `iamRole` are mutually exclusive per machine pool — specify one or neither
- **Private clusters**: setting `publish: Internal` connects to network architecture decisions around VPC, subnets, and DNS

## Exam-Relevant Points

- **install-config.yaml parameters cannot be changed after installation** — this is a critical constraint
- Default cluster network is **10.128.0.0/14** with **/23 host prefix** (510 pod IPs per node)
- Default service network is **172.30.0.0/16**
- Default compute replicas: **3**; control plane replicas must be **3** (or **1** for SNO)
- **OVNKubernetes** is the default and only supported networkType; supports only a **single service network CIDR**
- With **SCPs enabled**, `credentialsMode` must be explicitly set to `Mint`, `Passthrough`, or `Manual`
- **FIPS mode** requires the installer to run from a FIPS-enabled RHEL machine
- `cpuPartitioningMode` (workload partitioning) is **install-time only** — cannot be enabled later
- `compute.platform` must match `controlPlane.platform`
- Machine pool `name` values: **worker** for compute, **master** for controlPlane
- AWS allows up to **25 user-defined tags**; 25 are reserved for OpenShift
- Load balancer default is **Classic**; explicitly set `lbType: NLB` for Network Load Balancer
- `hostedZone` (BYO DNS) requires a pre-existing VPC and the zone must already be associated with it
- `publish: Internal` creates a **private cluster** inaccessible from the internet

