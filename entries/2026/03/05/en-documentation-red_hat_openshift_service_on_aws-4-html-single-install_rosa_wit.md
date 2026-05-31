---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws/4/html-single/install_rosa_with_hcp_clusters/index
source: sources/en-documentation-red_hat_openshift_service_on_aws-4-html-single-install_rosa_wit.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:43

## Overview
This page covers the end-to-end process of installing Red Hat OpenShift Service on AWS (ROSA) clusters using hosted control planes (HCP). It walks through environment setup, VPC creation, cluster creation, identity provider configuration, user access management, application deployment, and cluster deletion using the ROSA CLI.

## Key Concepts
- **ROSA HCP** uses hosted control planes — the control plane runs in Red Hat's AWS account, not the customer's
- **AWS STS (Security Token Service)** is used for short-lived, least-privilege credentials via IAM roles
- **Three CLI tools required**: `aws` CLI, `rosa` CLI, and `oc` (OpenShift client)
- **VPC is a prerequisite** — must be created before the cluster, via ROSA CLI (`rosa create network`), Terraform, or manually
- **Subnet tagging is mandatory**: public subnets need `kubernetes.io/role/elb`, private subnets need `kubernetes.io/role/internal-elb`
- **Default IAM role prefix**: `HCP-ROSA`
- **Default compute nodes**: 2x `m5.xlarge` (4 vCPU, 16 GiB RAM), no autoscaling
- **Default storage**: AWS EBS GP3, 300 GiB node volumes; `gp3-csi` StorageClass with `ebs.csi.aws.com` provisioner
- **CIDR defaults**: Machine `10.0.0.0/16`, Service `172.30.0.0/16`, Pod `10.128.0.0/14`, Host prefix `/23`
- **Reserved IP**: `172.20.0.1` for internal Kubernetes API — CIDRs must not conflict
- **OIDC provider** and **Operator roles** are created automatically in `auto` mode
- **Single availability zone** is the default for the data plane
- **Cluster update strategy**: individual updates with 1-hour node drain grace period

## Commands and Syntax

**Environment Setup:**
```bash
aws sts get-caller-identity --output text    # Verify AWS CLI
rosa login                                    # Log in with offline token
rosa whoami                                   # Verify ROSA credentials
rosa download openshift-client                # Download oc CLI
rosa verify openshift-client                  # Verify oc installation
```

**VPC Creation (ROSA CLI — uses CloudFormation):**
```bash
rosa create network
rosa create network --param Region=us-east-2 --param Name=quickstart-stack \
  --param AvailabilityZoneCount=3 --param VpcCidr=10.0.0.0/16
```

**VPC Creation (Terraform):**
```bash
git clone https://github.com/openshift-cs/terraform-vpc-example
cd terraform-vpc-example
terraform init
terraform plan -out rosa.tfplan -var region=<region>
terraform apply rosa.tfplan
export SUBNET_IDS=$(terraform output -raw cluster-subnets-string)
```

**Subnet Tagging:**
```bash
aws ec2 create-tags --resources <public-subnet-id> --region <region> \
  --tags Key=kubernetes.io/role/elb,Value=1
aws ec2 create-tags --resources <private-subnet-id> --region <region> \
  --tags Key=kubernetes.io/role/internal-elb,Value=1
```

**Cluster Creation:**
```bash
rosa create cluster --cluster-name=<name> --subnet-ids=<private>,<public> \
  --hosted-cp --sts --mode auto
```

**Account Roles (prerequisite):**
```bash
rosa create account-roles --hosted-cp --mode auto
```

## Relationships
- **AWS IAM / STS**: ROSA HCP uses STS for all credential management; account-wide roles and per-cluster operator roles are required
- **AWS VPC / Networking**: Cluster requires a pre-existing VPC with properly tagged subnets, NAT gateways, and route tables
- **AWS CloudFormation**: `rosa create network` wraps CloudFormation for infrastructure provisioning
- **OpenShift CLI (`oc`)**: Used post-install for cluster interaction; downloaded via `rosa download openshift-client`
- **OCM (OpenShift Cluster Manager)**: ROSA login authenticates against `api.openshift.com`; admin-privileged `ocm-role` needed for console-based installs
- **ELB**: Requires `AWSServiceRoleForElasticLoadBalancing` service-linked role
- **Route53**: Custom DNS resolvers must properly resolve private hosted zones
- **DHCP Options**: Domain name must have no spaces or capitals; affects cluster DNS

## Exam-Relevant Points
- Default compute instance type is **m5.xlarge** (4 vCPU, 16 GiB)
- Default node count is **2**, autoscaling **not enabled** by default
- Machine CIDR default: **10.0.0.0/16**; Pod CIDR: **10.128.0.0/14**; Service CIDR: **172.30.0.0/16**; Host prefix: **/23**
- **172.20.0.1** is reserved for internal Kubernetes API
- Public subnets tagged with `kubernetes.io/role/elb`, private with `kubernetes.io/role/internal-elb`
- Default storage class is **gp3-csi** with **ebs.csi.aws.com** provisioner
- Node volume default: **300 GiB GP3** (adjustable at creation)
- `rosa create network` requires ROSA CLI **v1.2.48+**
- Operator roles created with prefix `<cluster_name>-<4_digit_random>` in auto mode
- VPC requirements for manual creation: DNS hostname/resolution enabled, CIDR matching machine CIDR, correct AZ count
- Three VPC creation methods: ROSA CLI, Terraform, manual AWS console
- Cluster defaults to **public** networking, **single zone**, no cluster admin role

