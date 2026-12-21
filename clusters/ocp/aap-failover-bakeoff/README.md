# AAP failover bake-off

Shared platform objects for the AAP failover architecture bake-off, a
time-limited test programme. Plan, status and the list of what is on the
cluster for it are in igou-docs:

- `ansible-aap/AAP Failover Architecture Bake-off - Programme Plan.md`
- `ansible-aap/AAP Failover Bake-off - Status and Resume Guide.md`

Everything here is removed when the programme ends.

## What is here

| Object | Purpose |
|---|---|
| ClusterResourceQuota `aapfo-storage` | Storage budget across every namespace labelled `aapfo.igou.systems/programme: bakeoff`. Only the TrueNAS `fast` pool is allowed; the `ssd` classes, including the default class, are zero because production AAP's database is on that pool |
| Namespaces in `namespaces/` | The fixed list: `aapfo-conductor` (harness and queue runner) and, for each of A to F, two sites `aapfo-<team>-dc1` and `-dc2` and a front door `aapfo-<team>-front`. All are pinned to casval by namespace node selector and default toleration. Nothing in the programme creates or deletes namespaces |
| OperatorGroups and Subscriptions in `operators/` | The AAP operator in each site namespace of A, B, C, E and F (D is containerized AAP on virtual machines and has none). One install per site, as a real site would have, each limited to its own namespace and pinned to production's build `aap-operator.v2.7.0-0.1797550173` with manual approval. Approve only the first InstallPlan in each namespace; a later one would move the cluster-wide custom resource definitions that production shares |
| ServiceAccount `aapfo-conductor` with ClusterRole `aapfo-conductor-cluster-read` and a binding to `cluster-monitoring-view`, in `conductor/` | The measurement harness's identity and its read-only view of the cluster: nodes, volumes, storage classes, and metrics through the Thanos querier (node clock offsets recorded with every run). No write access outside the programme namespaces; its namespaced Roles are applied by the harness until the queue runner is built |
| ClusterRole and binding `aapfo-conductor-site-label`, ValidatingAdmissionPolicy and binding `aapfo-conductor-namespace-writes`, in `conductor/` | The harness's one write outside namespaced objects: setting and clearing the site-kill label on the twelve site namespaces. The role names the namespaces; the admission policy refuses any other change to a namespace by that ServiceAccount (other labels, annotations, spec) and any value but `true` |
| PersistentVolumes `aapfo-golden-ro-f-dc2` and `aapfo-golden-15-file-f-dc2`, their claims in `aapfo-f-dc2`, and Job `aapfo-golden-15-file-mkdir` in `aap-scale-shared`, in `golden/` | Access to the golden image store (PVC `golden` in `aap-scale-shared`, from the restore scale study) for the golden image builds. One view is read-only over the whole store; the other is writable and limited to the new set's directory `15-file`, so the earlier images cannot be overwritten. The Job creates that directory once. The claims have no storage class and are outside the quota |
| AdminNetworkPolicy `aapfo-site-dead` | Site kill. Dormant until a namespace carries the programme label and `aapfo.igou.systems/dead: 'true'`; then all traffic in, out and inside it is denied |
| ValidatingAdmissionPolicy and binding `aapfo-namespace-labels` | Allows the `dead` label only on `aapfo-<a to f>-dc1` and `-dc2`, and the programme label only on `aapfo-*` namespaces, so a mistyped label cannot cut off or cap anything else |
| NetworkPolicy `allow-aapfo-instances` in `cloudnative-pg` | Lets the CloudNativePG operator reach database instances in programme namespaces (its namespace is default-deny) |
| Namespace `aapfo-store` | The programme's own object store |
| Deployment, Service, PVC `rustfs` | RustFS on a 300Gi `freenas-nvmeof-fast-csi` volume, S3 API at `http://rustfs.aapfo-store.svc:9000`, console off. Nothing of the programme goes on the shared RustFS instances on TrueNAS |
| ExternalSecret `rustfs-credentials` | Root keys from 1Password `lab_s3/rustfs-aapfo-admin` |
| NetworkPolicies | Default deny; the S3 port is open only to namespaces with the programme label |

## Rules

- A programme namespace must carry the label `aapfo.igou.systems/programme: bakeoff` and
  must name a `fast` storage class on every volume claim. A claim without a
  class falls on the default (`ssd`) class and is refused by the quota.
- RustFS is pinned by digest for the length of the programme. Do not update
  it while runs are being recorded.
- RustFS runs on casval. When casval is scaled down the object store is down
  and its data stays on the volume.
