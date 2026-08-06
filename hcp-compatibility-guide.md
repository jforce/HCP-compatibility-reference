# HCP (Hosted Control Planes) Compatibility Guide

## Table of Contents

- [Resource Compatibility Matrix](#resource-compatibility-matrix)
- [Audit Commands](#audit-commands)
- [Approach: Fitting HCP Clusters Into This Repo Layout](#approach-fitting-hcp-clusters-into-this-repo-layout)
- [References](#references)

---

## Resource Compatibility Matrix

### Resources That Do Not Exist in HCP

| Resource | HCP Equivalent | Notes |
|---|---|---|
| **MachineConfigPool** | `NodePool` | MachineConfigPool CR does not exist in HCP. NodePool replaces it entirely |
| **Machine Config Operator (MCO)** | N/A | MCO does not run inside HCP clusters |
| **MachineSets** | `NodePool` | Worker scaling is managed through NodePool on the management cluster |

### Resources That Must Be Handled Differently (via NodePool + ConfigMap)

| Resource | Standalone OCP | HCP Equivalent |
|---|---|---|
| **KubeletConfig** | Applied directly as a cluster-scoped resource via MachineConfigPoolSelector | Must be wrapped in a ConfigMap and referenced in `NodePool.spec.config` on the management cluster |
| **MachineConfig** | Applied directly, targeted via MachineConfigPool | Must be wrapped in a ConfigMap and referenced in `NodePool.spec.config` |
| **ContainerRuntimeConfig** | Applied directly as a cluster-scoped resource | Must be wrapped in a ConfigMap and referenced in `NodePool.spec.config` |
| **ImageContentSourcePolicy (ICSP)** | Applied as a standalone cluster-scoped CR | Managed via `HostedCluster.spec.imageContentSources`, not as a standalone CR |
| **ImageDigestMirrorSet (IDMS)** | Applied as a standalone cluster-scoped CR | Managed via `HostedCluster.spec.imageContentSources` |
| **ImageTagMirrorSet** | Applied as a standalone cluster-scoped CR | Managed via `HostedCluster.spec.imageContentSources` |
| **Performance Profiles / Tuned** | Applied directly inside the cluster | Must be wrapped in ConfigMap and referenced in `NodePool.spec.config` |
| **CatalogSource** | Applied directly inside the cluster | May need to be handled via HostedCluster spec in disconnected environments |

### Resources With Different Update/Management Model

| Resource | Standalone OCP | HCP Difference |
|---|---|---|
| **ClusterVersion** | Used to manage cluster updates | Updates managed via `HostedCluster` CR, not ClusterVersion directly |
| **Provisioning** | Applied inside the cluster | Only relevant on the management cluster, not inside HCP |
| **NodeHealthCheck** | Full functionality | Cannot detect CVO status in HCP clusters |

### Resources That Work Normally in HCP

Namespace, ConfigMap, Secret, NetworkAttachmentDefinition, OAuth, IngressController, RBAC (ClusterRole, ClusterRoleBinding, Role, RoleBinding), Subscriptions, OperatorPolicy, MetalLB, NMState NNCPs, NetworkAttachmentDefinition, Certificates, ServiceAccounts, Routes, and standard Kubernetes resources all apply within the hosted cluster data plane the same way.

---

## Audit Commands

Run these in the root of any GitOps repo to identify HCP-incompatible resources.

### List All Unique Resource Kinds and Their Files

```bash
grep -rn "^kind:" --include="*.yaml" --include="*.yml" | \
  awk -F: '{print $3 "  " $1}' | \
  sed 's/^ *//' | \
  sort | \
  uniq
```

### Summary Count of All Kinds

```bash
grep -rh "^kind:" --include="*.yaml" --include="*.yml" | \
  sort | uniq -c | sort -rn
```

### Find HCP-Incompatible Resources

```bash
echo "=== KubeletConfig ==="
grep -rln "kind: KubeletConfig" --include="*.yaml" --include="*.yml"

echo "=== MachineConfig ==="
grep -rln "kind: MachineConfig" --include="*.yaml" --include="*.yml"

echo "=== MachineConfigPool ==="
grep -rln "kind: MachineConfigPool" --include="*.yaml" --include="*.yml"

echo "=== ContainerRuntimeConfig ==="
grep -rln "kind: ContainerRuntimeConfig" --include="*.yaml" --include="*.yml"

echo "=== ImageContentSourcePolicy ==="
grep -rln "kind: ImageContentSourcePolicy" --include="*.yaml" --include="*.yml"

echo "=== ImageDigestMirrorSet ==="
grep -rln "kind: ImageDigestMirrorSet" --include="*.yaml" --include="*.yml"

echo "=== ImageTagMirrorSet ==="
grep -rln "kind: ImageTagMirrorSet" --include="*.yaml" --include="*.yml"

echo "=== ClusterVersion ==="
grep -rln "kind: ClusterVersion" --include="*.yaml" --include="*.yml"

echo "=== Provisioning ==="
grep -rln "kind: Provisioning" --include="*.yaml" --include="*.yml"

echo "=== CatalogSource ==="
grep -rln "kind: CatalogSource" --include="*.yaml" --include="*.yml"

echo "=== Tuned / PerformanceProfile ==="
grep -rln "kind: Tuned\|kind: PerformanceProfile" --include="*.yaml" --include="*.yml"

echo "=== NodeHealthCheck ==="
grep -rln "kind: NodeHealthCheck" --include="*.yaml" --include="*.yml"
```

### Find References to machineConfigPoolSelector (Does Not Work in HCP)

```bash
grep -rn "machineConfigPoolSelector" --include="*.yaml" --include="*.yml"
```

### Find All Resources Using the machineconfiguration.openshift.io API Group

```bash
grep -rn "machineconfiguration.openshift.io" --include="*.yaml" --include="*.yml"
```

### Check Helm Templates for Incompatible Resources

```bash
grep -rn "kind:.*MachineConfig\|kind:.*KubeletConfig\|kind:.*ImageContentSourcePolicy\|kind:.*ContainerRuntimeConfig\|kind:.*MachineConfigPool" \
  --include="*.yaml" --include="*.yml" --include="*.tpl"
```

---

## Approach: Fitting HCP Clusters Into This Repo Layout

### A. Add a Cluster Type Distinction in Groups

```
groups/
  all/                          # all clusters (keep as-is)
  prod/                         # standalone prod clusters (keep as-is)
  hcp/                          # NEW - shared config for all HCP clusters
    overlays/
      openshift-config/
      nmstate-configuration/
```

`groups/hcp/` holds configs that are safe for HCP clusters. It excludes anything that depends on MCO/MachineConfigPool.

### B. Add HCP Cluster Entries

```
clusters/
  hub/                          # management cluster (keep as-is)
    overlays/
      cluster-etl4/             # existing standalone provisioning
      cluster-etl6/             # existing standalone provisioning
      cluster-hcp1/             # NEW - HCP cluster provisioning
        hostedcluster.yaml      # HostedCluster CR
        nodepool.yaml           # NodePool CR (references ConfigMaps)
        nodepool-configs/       # ConfigMaps wrapping MachineConfig/KubeletConfig
          kubelet-config-cm.yaml
        kustomization.yaml
  hcp1/                         # NEW - resources applied TO the hosted cluster
    overlays/
      openshift-config/
      nmstate-configuration/
      metallb-configuration/
```

The split is critical:

- `clusters/hub/overlays/cluster-hcp1/` - resources that live on the **management cluster** (HostedCluster, NodePool, ConfigMaps with machine configs)
- `clusters/hcp1/` - resources applied **inside** the hosted cluster (operators, networking, RBAC, etc.)

### C. Refactor Components Into HCP-Compatible vs Not

```
components/
  openshift-virtualization-instance/
    hyper-converged.yaml              # works in HCP
    kubelet-config.yaml               # standalone only
    kubelet-config-nodepool-cm.yaml   # NEW - same config wrapped for NodePool
    service-account-patch.yaml        # works in HCP
```

For each incompatible resource, create an HCP-equivalent variant. Use Kustomize overlays to pick the right one:

```yaml
# groups/hcp/overlays/openshift-virtualization/kustomization.yaml
resources:
  - ../../../../components/openshift-virtualization-instance/hyper-converged.yaml
  # kubelet-config is NOT listed here - it's in the hub's NodePool configs
```

### D. NodePool ConfigMap Pattern

Standalone KubeletConfig becomes a ConfigMap on the hub for HCP:

```yaml
# clusters/hub/overlays/cluster-hcp1/nodepool-configs/kubelet-config-cm.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: hcp1-kubelet-config
  namespace: clusters       # namespace where HostedCluster lives
data:
  config: |
    apiVersion: machineconfiguration.openshift.io/v1
    kind: KubeletConfig
    metadata:
      name: set-virt-values
    spec:
      kubeletConfig:
        autoSizingReserved: true
        maxPods: 500
        nodeStatusMaxImages: -1
        kubeAPIBurst: 200
        kubeAPIQPS: 100
```

Then reference it in the NodePool:

```yaml
# clusters/hub/overlays/cluster-hcp1/nodepool.yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: NodePool
metadata:
  name: hcp1-workers
  namespace: clusters
spec:
  clusterName: hcp1
  replicas: 3
  platform:
    type: Agent
    agent:
      agentLabelSelector:
        matchLabels:
          cluster: hcp1
  config:
    - name: hcp1-kubelet-config
```

### E. ACM Placement Labels

Add a label to distinguish cluster types in Placement/PlacementBinding resources:

```yaml
# On your ManagedCluster for HCP
metadata:
  labels:
    gitops: deploy
    cluster-type: hcp
```

Then ACM policies can target or exclude HCP clusters:

```yaml
# Placement that excludes HCP
predicates:
  - requiredClusterSelector:
      labelSelector:
        matchExpressions:
          - key: cluster-type
            operator: NotIn
            values: ["hcp"]
```

### F. Architecture Summary

```
                    +-----------------------------+
                    |       Hub Cluster           |
                    |                             |
                    |  HostedCluster CR           |
                    |  NodePool CR --> ConfigMaps |
                    |   (kubelet, machineconfig)  |
                    |                             |
                    |  ACM Policies               |
                    |   +- standalone placement   |
                    |   +- hcp placement          |
                    +-------------+---------------+
                                  |
              +-------------------+------------------+
              |                   |                  |
         +----+----+       +-----+----+       +-----+----+
         |  etl4   |       |  etl6    |       |   hcp1   |
         |standalone|      |standalone|       |  hosted  |
         |         |       |          |       |          |
         | groups/ |       | groups/  |       | groups/  |
         |  prod/  |       |  prod/   |       |  hcp/    |
         +---------+       +----------+       +----------+
```

The guiding principle: anything that touches `machineconfiguration.openshift.io` lives on the hub side as a NodePool ConfigMap, everything else goes into the hosted cluster directly. Use `groups/hcp/` to share data-plane-safe configs across HCP clusters, and ACM placement labels to route policies to the right cluster type.

---

## References

- [Handling machine configuration for HCP (OCP 4.16)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html/hosted_control_planes/handling-a-machine-configuration-for-hosted-control-planes)
- [Configuring Machines in HyperShift](https://hypershift.pages.dev/how-to/automated-machine-management/configure-machines/)
- [HCP Disconnected Environment Known Issues](https://hypershift.pages.dev/how-to/disconnected/known-issues/)
- [HCP Overview (OCP 4.18)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/hosted_control_planes/hosted-control-planes-overview)
- [Demystify HCP Terminology (Red Hat Developer)](https://developers.redhat.com/articles/2026/07/01/demystify-terminology-openshift-hosted-control-planes)
