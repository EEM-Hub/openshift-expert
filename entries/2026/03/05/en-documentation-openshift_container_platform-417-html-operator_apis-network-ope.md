---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/network-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-network-ope.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:13

## Overview
The `Network` resource (`operator.openshift.io/v1`) defines the cluster's desired network configuration and is consumed by the Cluster Network Operator (CNO). It is a Compatibility Level 1 API (stable within a major release for 12+ months or 3 minor releases). This resource controls the default pod network, additional networks, service network CIDRs, cluster network CIDRs, network flow export, IPsec, kube-proxy deployment, and network migration settings.

## Key Concepts

- **defaultNetwork**: The primary network all pods receive. Configured via `.spec.defaultNetwork.type` with plugin-specific config (OVN-Kubernetes or the deprecated OpenShift SDN).
- **OVN-Kubernetes** is the current default network plugin; **OpenShift SDN is deprecated and no longer supported** as of OCP 4.17.
- **clusterNetwork**: IP address pool(s) for pod IPs (equivalent to `cluster-cidr`). Each entry has a `cidr` and `hostPrefix`. Not all providers support multiple entries.
- **serviceNetwork**: IP pool for Service IPs. Currently only a single value is supported, but the field is an array for future growth.
- **additionalNetworks**: Extra networks available to pods via Multus CNI. Pods must request them by name. Types: `NetworkTypeRaw` (raw CNI JSON) and `NetworkTypeSimpleMacvlan`.
- **disableMultiNetwork**: Defaults to `false`; set to `true` to disable multiple pod network support.
- **useMultiNetworkPolicy**: Enables `MultiNetworkPolicy` objects on secondary interfaces (requires Multus). Ignored if `disableMultiNetwork` is `true`.
- **deployKubeProxy**: Defaults to `false` for OVN-Kubernetes, `true` otherwise. Controls whether a standalone kube-proxy is deployed.
- **exportNetworkFlows**: Enables NetFlow, SFlow, or IPFIX export from the pod network. Only supported on OVN-Kubernetes.
- **IPsec modes** (`.spec.defaultNetwork.ovnKubernetesConfig.ipsecConfig.mode`): `Disabled`, `External` (node-level, user-configured via k8s-nmstate), `Full` (inter-pod encryption within the cluster).
- **IP forwarding** (`.gatewayConfig.ipForwarding`): `Restricted` (default, only Kubernetes traffic) or `Global` (all traffic forwarded on OVN-managed interfaces).
- **routingViaHost**: When `true`, pod egress exits via `ovn-k8s-mp0` into the host stack before leaving the node. Disables hardware offload. Default is `false`.
- **Network diagnostics** (`disableNetworkDiagnostics`): Controls `PodNetworkConnectivityCheck` CRs. Defaults to `false` (enabled).
- **migration**: Enables cluster network migration for changes that cannot be applied instantly. Supports `networkType` changes and `features.egressIP`/`egressFirewall`/`multicast` toggles.
- **logLevel** values: `Normal`, `Debug`, `Trace`, `TraceAll`.
- **unsupportedConfigOverrides**: Overrides final computed config — **unsupported by Red Hat**, blocks cluster upgrades.

## Commands and Syntax

No CLI commands are defined directly by this API page, but the resource is managed via:

```yaml
apiVersion: operator.openshift.io/v1
kind: Network
metadata:
  name: cluster
spec:
  clusterNetwork:
    - cidr: 10.128.0.0/14
      hostPrefix: 23
  serviceNetwork:
    - 172.30.0.0/16
  defaultNetwork:
    type: OVNKubernetes
    ovnKubernetesConfig:
      mtu: 1400
      genevePort: 6081
      ipsecConfig:
        mode: Full
      gatewayConfig:
        routingViaHost: false
        ipForwarding: Restricted
      policyAuditConfig:
        rateLimit: 20
        maxFileSize: 50
        maxLogFiles: 5
        destination: "null"
        syslogFacility: local0
  additionalNetworks:
    - name: my-macvlan
      namespace: my-namespace
      type: SimpleMacvlan
      simpleMacvlanConfig:
        master: eth0
        mode: bridge
        ipamConfig:
          type: Static
          staticIPAMConfig:
            addresses:
              - address: 192.168.1.10/24
                gateway: 192.168.1.1
  exportNetworkFlows:
    netFlow:
      collectors:
        - 192.168.1.99:2055
```

Key OVN-Kubernetes defaults:
| Setting | Default |
|---------|---------|
| Geneve port | 6081 |
| MTU | 1400 |
| v4InternalSubnet | 100.64.0.0/16 |
| v6InternalSubnet | fd98::/48 |
| IPv4 internalTransitSwitchSubnet | 100.88.0.0/16 |
| IPv6 internalTransitSwitchSubnet | fd97::/64 |
| IPv4 internalMasqueradeSubnet | 169.254.169.0/29 |
| IPv6 internalMasqueradeSubnet | fd69::/125 |
| EgressIP reachabilityTotalTimeout | 1 second |

## Relationships

- **Cluster Network Operator (CNO)**: Consumes this resource to reconcile the cluster network state.
- **OVN-Kubernetes**: The primary supported network plugin configured here.
- **Multus CNI**: Provides the multi-network capability controlled by `disableMultiNetwork` and `additionalNetworks`.
- **MultiNetworkPolicy**: Extends NetworkPolicy to secondary interfaces; controlled by `useMultiNetworkPolicy`.
- **k8s-nmstate operator**: Used to configure IPsec in `External` mode.
- **Network flow collectors**: External NetFlow/SFlow/IPFIX collectors configured via `exportNetworkFlows`.
- **kube-proxy**: Optionally deployed as standalone; OVN-Kubernetes includes its own proxy implementation.
- **EgressIP / EgressFirewall / Multicast**: Features toggled during network migration.
- **ClusterOperator `network`**: The `status` of this resource is distilled up to the `network` ClusterOperator object.
- **Hybrid overlay**: Supports Windows nodes or other non-OVN peers via `hybridOverlayConfig`.

## Exam-Relevant Points

- **OpenShift SDN is deprecated** — OVN-Kubernetes is the only actively supported default network plugin.
- The `Network` resource name is always `cluster` — there is exactly one per cluster.
- **clusterNetwork** = pod CIDR; **serviceNetwork** = service CIDR. Know the distinction.
- OVN-Kubernetes tunnel encapsulation uses **Geneve** (not VXLAN), default port **6081**. OVN MTU must be **100 bytes smaller** than uplink MTU (default 1400).
- IPsec has three modes: **Disabled**, **External**, **Full**. `Full` encrypts inter-pod traffic within the cluster.
- `routingViaHost: true` disables hardware offload.
- `ipForwarding: Restricted` (default) only forwards Kubernetes traffic; `Global` forwards all traffic.
- `v4InternalSubnet` and `v6InternalSubnet` **cannot be changed after installation**.
- `internalTransitSwitchSubnet` is used by OVN Interconnect architecture for east-west traffic between cluster routers — also **immutable post-install**.
- `internalMasqueradeSubnet` (host-to-service traffic) **can** be changed after installation. Must accommodate at least 6 IPs (/29 for IPv4, /125 for IPv6).
- Network flow export (NetFlow/SFlow/IPFIX) is **only supported on OVN-Kubernetes**.
- `unsupportedConfigOverrides` **blocks cluster upgrades** and must be removed before upgrading.
- Additional networks use either `rawCNIConfig` (raw JSON) or `simpleMacvlanConfig`. Macvlan modes: bridge, private, vepa, passthru (default: bridge).
- IPAM types for macvlan: `DHCP` or `Static`.
- `disableNetworkDiagnostics: true` reduces pod load from connectivity checks.
- EgressIP reachability timeout default is **1 second**; setting to 0 disables the check entirely.

