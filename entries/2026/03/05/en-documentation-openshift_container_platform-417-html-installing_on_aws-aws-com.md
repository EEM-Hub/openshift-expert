---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_aws/aws-compute-edge-zone-tasks
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_aws-aws-com.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:43

## Overview
This page covers post-installation tasks for extending an existing OpenShift Container Platform 4.17 cluster on AWS to use Local Zones and Wavelength Zones. It details networking configuration (especially MTU changes), subnet creation, IAM permissions, edge compute pools, MachineSet manifests, and security group management needed to run workloads at edge locations closer to end users.

## Key Concepts
- **AWS Local Zones**: AWS infrastructure deployments closer to end users for lower latency; require `ec2:ModifyAvailabilityZoneGroup` IAM permission
- **AWS Wavelength Zones**: AWS infrastructure embedded in telecom carrier networks; require additional `ec2:CreateCarrierGateway` and `ec2:DeleteCarrierGateway` IAM permissions
- **Edge Compute Pool**: A compute pool type (introduced in OCP 4.12) specifically designed for remote/edge zones; uses different defaults than standard compute pools
- **Default EBS type** for Local/Wavelength Zones is `gp2` (differs from non-edge compute pools)
- **MTU constraint**: MTU between Local/Wavelength Zone EC2 instances and Region instances is typically **1300**; cluster network MTU must be lower (e.g., 1200 for OVN-Kubernetes with 100-byte overhead)
- **Edge nodes are tainted** with `NoSchedule` by default — workloads require explicit tolerations
- **Carrier Gateway**: Required for Wavelength Zones only; provides connectivity between Wavelength Zone and carrier network, performs NAT
- Existing VPC must have available CIDR blocks before extending to Local/Wavelength Zones
- **Zone opt-in**: Each zone group must be opted into separately via `aws ec2 modify-availability-zone-group`

## Commands and Syntax

**Check current cluster MTU:**
```shell
oc describe network.config cluster
```

**Begin MTU migration:**
```shell
oc patch Network.operator.openshift.io cluster --type=merge --patch \
  '{"spec": { "migration": { "mtu": { "network": { "from": <overlay_from>, "to": <overlay_to> } , "machine": { "to" : <machine_to> } } } } }'
```

**Finalize MTU migration (OVN-Kubernetes):**
```shell
oc patch Network.operator.openshift.io cluster --type=merge --patch \
  '{"spec": { "migration": null, "defaultNetwork":{ "ovnKubernetesConfig": { "mtu": <mtu> }}}}'
```

**Check MachineConfigPool status:**
```shell
oc get machineconfigpools
# Success: UPDATED=true, UPDATING=false, DEGRADED=false
```

**List available Local Zones:**
```shell
aws --region "<region>" ec2 describe-availability-zones \
    --query 'AvailabilityZones[].[{ZoneName: ZoneName, GroupName: GroupName, Status: OptInStatus}]' \
    --filters Name=zone-type,Values=local-zone \
    --all-availability-zones
```

**Opt in to a zone group:**
```shell
aws ec2 modify-availability-zone-group \
    --group-name "<GroupName>" \
    --opt-in-status opted-in
```

**Verify machine configuration:**
```shell
oc describe node | egrep "hostname|machineconfig"
```

**Edge compute pool labels:**
- `node-role.kubernetes.io/edge=''`
- `machine.openshift.io/zone-type=local-zone` (Local Zones)
- `machine.openshift.io/zone-type=wavelength-zone` (Wavelength Zones)
- `machine.openshift.io/zone-group=$ZONE_GROUP_NAME`

## Relationships
- **OVN-Kubernetes network plugin**: Only plugin that supports MTU changes; has 100-byte overhead
- **Machine Config Operator (MCO)**: Performs rolling reboots during MTU migration
- **Cluster Network Operator (CNO)**: Validates and applies MTU migration configuration
- **Machine API / MachineSets**: Used to create compute nodes in Local/Wavelength Zone subnets
- **CloudFormation**: Templates used to create VPC subnets, carrier gateways, and route tables
- **IAM policies**: Must be extended with zone-specific permissions before extending cluster
- **NAT Gateways**: Not supported in Wavelength Zones — private subnets must route through a Region NAT Gateway

## Exam-Relevant Points
- MTU between Local/Wavelength Zone and Region is typically **1300**; OVN-Kubernetes overhead is **100 bytes**, so cluster network MTU should be **1200** or less
- MTU migration requires **at least two rolling reboots** and is **disruptive**
- You **cannot roll back MTU during migration**, only after completion
- Edge compute pool nodes have a **`NoSchedule` taint** by default
- Local Zones need **2 subnets** (public + private); Wavelength Zones also need a **carrier gateway** and **carrier route table**
- Default EBS for edge zones is **gp2**
- Each zone group must be **opted into separately**
- Local Zones require IAM permission: `ec2:ModifyAvailabilityZoneGroup`
- Wavelength Zones require three IAM permissions: `ec2:ModifyAvailabilityZoneGroup`, `ec2:CreateCarrierGateway`, `ec2:DeleteCarrierGateway`
- Only **OVN-Kubernetes** supports changing the MTU value
- MTU value selection: subtract overlay overhead from the **lowest** hardware MTU across all nodes

