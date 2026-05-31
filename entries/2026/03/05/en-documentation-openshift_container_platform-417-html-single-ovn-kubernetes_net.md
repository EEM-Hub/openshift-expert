---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html-single/ovn-kubernetes_network_plugin/
source: sources/en-documentation-openshift_container_platform-417-html-single-ovn-kubernetes_net.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:53

## Overview

OVN-Kubernetes is the default Container Network Interface (CNI) plugin for OpenShift Container Platform, providing overlay-based networking built on Open Virtual Network (OVN) and Open vSwitch (OVS). It translates virtual network configurations into OpenFlow rules to manage pod and service network traffic, supporting features like egress IPs, IPsec encryption, network policy, dual-stack networking, hardware offloading, and hybrid (Linux/Windows) clusters.

## Key Concepts

- **OVN-Kubernetes** is based on OVN (Open Virtual Network) and runs OVS on each node; OVN configures OVS via OpenFlow rules
- **Geneve protocol** (not VXLAN) is used to create the overlay network between nodes
- **OVN Northbound Database (nbdb)** — stores the logical network configuration (desired state: logical ports, switches, routers)
- **OVN Southbound Database (sbdb)** — stores physical and logical network state, binding tables, chassis info, and all logic flows
- **ovn-northd (northd container)** — translates logical config from nbdb into logical datapath flows in sbdb
- **ovn-controller** — reads logical flows from sbdb, converts them to OpenFlow rules, and programs the local OVS daemon
- **ovnkube-controller** — watches Kubernetes API objects (pods, services, endpoints, network policies, egress IPs, egress firewalls) and allocates pod IPs from the node's subnet pool
- **ovnkube-cluster-manager** — runs in `ovnkube-control-plane` pods; allocates pod subnets, transit switch subnets, and join switch subnet IPs to each node
- All OVN databases (nbdb, sbdb) and northd run **on each node** (not centralized), processing mostly local information
- Two `ovnkube-control-plane` pods run on separate control plane nodes; one is the active leader at any time
- **Session affinity** stickiness timeout is calculated from the **last packet**, not the first — continuous traffic keeps the session alive indefinitely

## Commands and Syntax

```bash
# List all resources in the OVN-Kubernetes namespace
oc get all,ep,cm -n openshift-ovn-kubernetes

# List containers in an ovnkube-node pod
oc get pods <ovnkube-node-pod> -o jsonpath='{.spec.containers[*].name}' -n openshift-ovn-kubernetes
# Output: ovn-controller ovn-acl-logging kube-rbac-proxy-node kube-rbac-proxy-ovn-metrics northd nbdb sbdb ovnkube-controller

# List containers in an ovnkube-control-plane pod
oc get pods <ovnkube-control-plane-pod> -o jsonpath='{.spec.containers[*].name}' -n openshift-ovn-kubernetes
# Output: kube-rbac-proxy ovnkube-cluster-manager

# List pods with node placement info
oc get pods -n openshift-ovn-kubernetes -owide

# Access northbound database (remote shell into nbdb container)
oc rsh -c nbdb -n openshift-ovn-kubernetes <ovnkube-node-pod>
ovn-nbctl show

# Access southbound database
oc rsh -c sbdb -n openshift-ovn-kubernetes <ovnkube-node-pod>
ovn-sbctl show
```

## Relationships

- **Cluster Network Operator** — manages the OVN-Kubernetes deployment; Network Operator goes Degraded if IPv6 is disabled
- **Network Policy** — OVN-Kubernetes implements Kubernetes NetworkPolicy with ingress/egress rules and logging
- **Egress features** — supports egress IPs, egress firewalls, and egress routers (redirect mode only)
- **IPsec** — OVN-Kubernetes can encrypt intracluster communications via IPsec
- **Multicast** — can be enabled per project
- **NodeNetworkConfigurationPolicy (NNCP)** — used to define secondary OVN `localnet` topology networks
- **NetworkAttachmentDefinition (NAD)** — defines additional VLANs via `vlanID` parameter; `br-ex` bridge maps to physical interface as trunk port
- **NMState Operator** — configuring bonding on the primary interface with OVS/OVN bridges is **not supported**

## Exam-Relevant Points

- OVN-Kubernetes is the **default** network plugin for OpenShift 4.x and single-node OpenShift
- Uses **Geneve** encapsulation (not VXLAN)
- The namespace is `openshift-ovn-kubernetes`
- `ovnkube-node` pods run as a **DaemonSet** (one per node, 8 containers each)
- `ovnkube-control-plane` runs as a **Deployment** (2 replicas on separate control plane nodes, leader election)
- **Dual-stack limitation**: both IPv4 and IPv6 must use the **same default gateway interface**; violation causes `CrashLoopBackOff` in `ovnkube-node` pods
- **Dual-stack limitation**: both IPv4 and IPv6 routing tables must contain the default gateway
- **Do not** set `ipv6.disable=1` in kernel arguments — causes `CrashLoopBackOff` and blocks cluster upgrades
- **Not supported post-install**: configuring primary network interface, creating VLANs on primary interface, creating sub-interfaces on OVS/`br-ex` bridge
- **Supported post-install**: creating VLANs from base physical interface when primary was already a VLAN sub-interface; creating `localnet` secondary networks via NNCP; defining additional VLANs in NAD
- Session affinity timeout counts from the **last packet received**, not the first
- Key containers to know: `nbdb`, `sbdb`, `northd`, `ovn-controller`, `ovnkube-controller`, `ovnkube-cluster-manager`

