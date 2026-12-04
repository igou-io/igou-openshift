# multicluster-engine

Installs the multicluster engine for Kubernetes (MCE) operator with only its
assisted-installer side enabled (central infrastructure management). It gives
ocp the `InfraEnv`, `ClusterDeployment` and `AgentClusterInstall` resources for
building disposable single-node OpenShift clusters as KubeVirt VMs, for example
in Molecule scenarios.

## Why HyperShift is off

ocp already runs upstream Cluster API through `components/cluster-api-operator`
to join the casval burst worker. HyperShift ships its own `cluster.x-k8s.io` CRDs
and applies them with forced ownership, and the upstream CAPI controllers watch
every namespace. MCE's own webhook makes HyperShift and Cluster API mutually
exclusive. So the `MultiClusterEngine` resource disables `hypershift`,
`hypershift-local-hosting` and every MCE Cluster API component, and marks
`cluster-api` and `cluster-api-provider-metal3` as externally managed so MCE
never renders their CRDs. MCE 5.0 skips CRDs for disabled Cluster API components.

`local-cluster` is also off: it only serves HyperShift and fleet management, and
would add agents to the control plane.

## Files

| File | What |
|---|---|
| `multicluster-engine-subscription.yaml` | Operator from `redhat-operators`, channel `stable-5.0` |
| `multiclusterengine-multiclusterengine.yaml` | Lists every component explicitly, so the operator adds nothing that Argo CD would then revert |
| `agent-agentserviceconfig.yaml` | Starts assisted-service and the image service with default-StorageClass PVCs and the default RHCOS images |

When moving to MCE 5.1, drop `maestro-preview` from the component list; 5.1
removes it.

## Verify

```bash
oc get multiclusterengine multiclusterengine -o jsonpath='{.status.phase}{"\n"}'
oc get agentserviceconfig agent -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
oc get crd clusters.cluster.x-k8s.io -o jsonpath='{.metadata.labels}{"\n"}'
```

The last command should still show only the `clusterctl` and
`cluster.x-k8s.io/provider: cluster-api` labels from cluster-api-operator.
