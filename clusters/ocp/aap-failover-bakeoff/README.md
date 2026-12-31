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
| ClusterResourceQuota `aapfo-storage` | Storage budget across every namespace labelled `aapfo.igou.systems/programme: bakeoff`. Only the TrueNAS `fast` pool is allowed; every other class on the cluster is zero: the `ssd` classes (including the default) because production AAP's database is on that pool, the `cold` classes because the golden store is there, the `lvms` classes because they are node disks. A class added to the cluster later is unlimited until it is listed |
| ResourceQuota `aapfo-objects` in each of the twenty programme namespaces, in `quotas/` | Object counts only (pods, Jobs, Secrets, ConfigMaps, claims, volume snapshots, DataVolumes, Services, Routes; no LoadBalancer or NodePort Services), several times the highest use seen, to stop a runaway loop before it loads TrueNAS, casval or etcd. No CPU, memory or ephemeral-storage keys and no LimitRange: they would put requests and limits on every pod and change what the programme measures. Per namespace, not in the cluster quota, so a loop in one namespace cannot block the others or the harness. Values and the peaks they come from are in `quotas/base/` |
| ValidatingAdmissionPolicy and binding `aapfo-deny-external-secrets` | In programme namespaces, External Secrets objects (`external-secrets.io` and `generators.external-secrets.io`, create, update and delete) come from Git only. Every ClusterSecretStore serves every namespace, so anyone else could read or overwrite any 1Password vault the cluster reaches |
| ValidatingAdmissionPolicy and binding `aapfo-olm-freeze` | In programme namespaces, Subscriptions, InstallPlans, CSVs, OperatorGroups and CatalogSources are changed only through Git or by a cluster administrator (create, update and delete). A changed Subscription would let OLM replace the custom resource definitions production shares |
| ServiceAccounts `aapfo-builder-a` to `-f` in `aapfo-conductor`, ClusterRoles `aapfo-builder` and `aapfo-builder-rbac`, RoleBindings `aapfo-builder-<team>-<dc1, dc2, front>`, in `builders/` | One identity per team for building its design: ClusterRole `edit` plus Roles and RoleBindings in its team's two sites, ClusterRole `view` on its front namespace (lead decision L2), nothing cluster-scoped, no OLM or External Secrets writes (the two policies above). No token Secret |
| Namespaces in `namespaces/` | The fixed list: `aapfo-conductor` (harness and queue runner) and, for each of A to F, two sites `aapfo-<team>-dc1` and `-dc2` and a front door `aapfo-<team>-front`. All are pinned to casval by namespace node selector and default toleration. Nothing in the programme creates or deletes namespaces |
| OperatorGroups and Subscriptions in `operators/` | The AAP operator in each site namespace of A, B, C, E and F (D is containerized AAP on virtual machines and has none). One install per site, as a real site would have, each limited to its own namespace and pinned to production's build `aap-operator.v2.7.0-0.1797550173` with manual approval. Approve only the first InstallPlan in each namespace; a later one would move the cluster-wide custom resource definitions that production shares |
| ServiceAccount `aapfo-conductor` with ClusterRole `aapfo-conductor-cluster-read` and a binding to `cluster-monitoring-view`, in `conductor/` | The measurement harness's identity and its read-only view of the cluster: nodes, volumes, storage classes, custom resource definitions and Subscriptions (the platform pins checked before every run), and metrics through the Thanos querier (node clock offsets recorded with every run). Role `aapfo-conductor-operator-logs` in `cloudnative-pg` lets it read the database operator's log there. No write access outside the programme namespaces; its namespaced Roles are applied by the harness until the queue runner is built |
| ClusterRole and binding `aapfo-conductor-site-label`, ValidatingAdmissionPolicy and binding `aapfo-conductor-namespace-writes`, in `conductor/` | The harness's one write outside namespaced objects: setting and clearing the site-kill label on the twelve site namespaces. The role names the namespaces; the admission policy refuses any other change to a namespace by that ServiceAccount (other labels, annotations, spec, owner references, finalizers) and any value but `true` |
| RoleBinding `aapfo-conductor-golden-reset` (ClusterRole `edit`), Roles and RoleBindings `aapfo-golden-reset-olm-read`, `-snap` and `-sweep` in both sites of A, B, C and E, `aapfo-golden-reset-keep-<team>` in `aapfo-conductor`, in `conductor/golden-reset/` | Lets the harness empty a team's site and restore the golden copy before a slot. `-sweep` is a wildcard with `list` alone: it returns the values of Secrets too, which `edit` does as well; the two go together. The site locks and the keeper Secrets are made by the harness and are not in Git, because it writes to them |
| PersistentVolumes `aapfo-golden-ro-<team>-<site>` and claims `golden-ro` in both sites of A, B, C and E, in `golden/` | Read-only view of the golden image store, from which the harness resets a team's site. The images hold copies of the test platforms' own Secrets |
| PersistentVolumes `aapfo-golden-ro-f-dc2` and `aapfo-golden-15-file-f-dc2`, their claims in `aapfo-f-dc2`, and Job `aapfo-golden-15-file-mkdir` in `aap-scale-shared`, in `golden/` | Access to the golden image store (PVC `golden` in `aap-scale-shared`, from the restore scale study) for the golden image builds. One view is read-only over the whole store; the other is writable and limited to the new set's directory `15-file`, so the earlier images cannot be overwritten. The Job creates that directory once. The claims have no storage class and are outside the quota |
| AdminNetworkPolicy `aapfo-site-dead` | Site kill. Dormant until a namespace carries the programme label and `aapfo.igou.systems/dead: 'true'`; then all traffic in, out and inside it is denied |
| ValidatingAdmissionPolicy and binding `aapfo-dead-site-writes` | Site kill: while a site namespace carries the `dead` label, every namespaced create, update, delete and exec or attach in it is refused (the rule is scoped to namespaced kinds, so no cluster-scoped write reaches it), except for the harness, the kubelets and `kube-system` controllers, Argo CD, OLM and cluster administrators. Events are left out. Reads cannot be refused; the harness empties the team runner's binding at the kill |
| ValidatingAdmissionPolicy and binding `aapfo-service-account-tokens` | In a team namespace a ServiceAccount token is minted only by a kubelet for a running pod, so no token outlives its pod or a site kill. In `aapfo-conductor` a token for an `aapfo-builder-*` account comes only from a cluster administrator. Legacy token Secrets are refused the same way. Exempt: kubelets, `kube-system` and `openshift-infra` controllers (the registry's pull-secret controller mints image pull tokens), the controller manager and cluster administrators. **The binding audits and warns only** (lead decision L45): see "Token policy in audit" below; until it refuses, no one may claim a token cannot be minted in a team namespace |
| ValidatingAdmissionPolicy and binding `aapfo-runner-binding-subjects` | A RoleBinding named `aapfo-runner-*` in a team namespace names only that team's runner, whoever writes it. The harness empties and refills the binding at a site kill and cannot add itself or anyone else |
| ValidatingAdmissionPolicy and binding `aapfo-rolebinding-subjects` | Any other RoleBinding in a programme namespace names only ServiceAccounts of that namespace, unless Argo CD, OLM, a cluster controller or a cluster administrator writes it. A builder cannot grant its rights to `system:unauthenticated`, to another namespace's account or to the harness |
| ValidatingAdmissionPolicy and binding `aapfo-pod-service-accounts` | No pod in a programme namespace runs as `pipeline`, `deployer` or `aapfo-builder-*`, nor as `builder` in a team namespace. Whoever creates a Job or Deployment could otherwise run it as `pipeline` and use its `edit`, or as a builder |
| ValidatingAdmissionPolicy and binding `aapfo-deny-cluster-issuers` | No Certificate, CertificateRequest, ACME Order or Challenge on a ClusterIssuer in programme namespaces: the ACME rate limit of the owner's domain is shared with production |
| AdminNetworkPolicies `aapfo-team-a` to `-f` | Each team's three namespaces take no traffic from another team's namespaces and send none to production AAP. Priorities 21 to 26, below `aapfo-site-dead` |
| Roles and RoleBindings in `teams/`, ValidatingAdmissionPolicy and binding `aapfo-a-automation-jobs` | In-site rights from the team designs (lead decisions L16, L39), never `edit`: team A's Role `aapfo-a-automation` (its design's rules), with a policy that holds A's Jobs to A's own account and Secrets and keeps A's account from changing a CronJob's job template; team E's runner on the Barman Cloud plugin's ObjectStores (ClusterRole `barman-plugin-objectstore-editor-role`) and Role `aapfo-e-hub-mirror` (get and list on AnsibleAutomationPlatforms, for the mirror's own account); team B's ServiceAccounts `aapfo-b-guard` (get and patch on AnsibleAutomationPlatform `aap`, get and update on its own ConfigMap), `aapfo-b-pipeline` (get and update on ConfigMap `aapfo-b-applied`) and `aapfo-b-apply` (no Role, no token in its pods) |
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
- The two policies `aapfo-deny-external-secrets` and `aapfo-olm-freeze` refuse a write
  unless it comes from Argo CD's application controller, OLM (operator objects),
  the External Secrets controller (External Secrets objects), the garbage
  collector, the namespace controller, or an identity allowed to delete the
  policy's binding, who could switch the rule off anyway (cluster
  administrators). Every team, harness, builder and `pipeline` identity is
  refused, and so is any identity a RoleBinding in a programme namespace
  might add later. A new External Secrets or OLM object in a programme
  namespace is a pull request here.
- A team builder works only as its `aapfo-builder-<team>` ServiceAccount, with a token
  the programme lead mints for the session, for example
  `oc create token aapfo-builder-a -n aapfo-conductor --duration=8h`. No team step
  runs as a cluster administrator. No pod runs as a builder and no one else
  mints its token (`aapfo-pod-service-accounts`, `aapfo-service-account-tokens`).
  A builder token is not minted while a recorded run holds a site: the
  builder's binding stays during a site kill, so it could read the dead site.
- No builder token is minted at all before both of these hold (lead decision
  L47, platform re-check C1 and C2): this directory's policies on rights and
  tokens are live (pull request 1465 Synced; before it a builder can bind any
  subject, run pods as `pipeline` and mint tokens), and the conductor's
  `admin` bindings (`aapfo-conductor-admin`) are replaced by the harness
  branch's Roles (with `admin` in `aapfo-conductor` the conductor can
  impersonate every builder without a token). Check the second with
  `oc auth can-i impersonate serviceaccounts/aapfo-builder-a -n aapfo-conductor --as=system:serviceaccount:aapfo-conductor:aapfo-conductor`:
  it must answer `no`.
- A team's in-site automation gets a narrow Role from Git, listed rule by rule in
  the team's design (L16), never `edit`. A new or wider rule is a pull request here.
- The token policy `aapfo-service-account-tokens` is in audit (see below).
- RustFS is pinned by digest for the length of the programme. Do not update
  it while runs are being recorded.
- RustFS runs on casval. When casval is scaled down the object store is down
  and its data stays on the volume.

## Token policy in audit

Binding `aapfo-service-account-tokens` has `validationActions` `Audit` and `Warn`
(L45). The AAP operator's Roles and Role `aap-controller` hold
`serviceaccounts/token: create`; when AAP uses it is not known. After one AAP
deploy or restore and one controller job in a container group in a programme
namespace, read the API server audit log for requests the policy would have
refused. The audit annotation key is
`validation.policy.admission.k8s.io/validation_failure`; its value names the
policy and binding:

```bash
oc adm node-logs --role=master --path=kube-apiserver/audit.log |
  grep '"validation.policy.admission.k8s.io/validation_failure"' |
  grep aapfo-service-account-tokens |
  jq -r '[.requestReceivedTimestamp, .user.username, .objectRef.namespace, .objectRef.name, .objectRef.subresource] | @tsv'
```

(`oc adm node-logs --role=master --path=kube-apiserver/` lists the rotated files
to read as well.) No hit from an AAP account: switch the binding to `Deny` in a
pull request. A hit: first add a named exemption to the policy (a token bound
to a pod, `object.spec.boundObjectRef.kind == 'Pod'`, still dies with the pod),
then switch.

## Removal

Everything in this directory goes at programme end. Argo CD does not prune
this application, so take each object out of Git and then delete it. Order:

| Objects | Remove |
|---|---|
| RoleBindings in `builders/` and `teams/`, the builder ServiceAccounts `aapfo-builder-a` to `-f` | First, so no team identity keeps rights while the rest goes |
| ValidatingAdmissionPolicyBindings `aapfo-dead-site-writes`, `aapfo-service-account-tokens`, `aapfo-runner-binding-subjects`, `aapfo-rolebinding-subjects`, `aapfo-pod-service-accounts`, `aapfo-deny-cluster-issuers`, `aapfo-a-automation-jobs`, `aapfo-deny-external-secrets`, `aapfo-olm-freeze`, `aapfo-namespace-labels`, `aapfo-conductor-namespace-writes` | Before their policies, and before the namespaces so that teardown is not refused anywhere |
| ValidatingAdmissionPolicies of the same names | After their bindings |
| AdminNetworkPolicies `aapfo-team-a` to `-f` and `aapfo-site-dead` | With the namespaces |
| Roles `aapfo-a-automation`, `aapfo-b-guard`, `aapfo-b-pipeline` and `aapfo-e-hub-mirror`, the Roles and RoleBindings in `conductor/golden-reset/`, ClusterRoles `aapfo-builder`, `aapfo-builder-rbac`, `aapfo-conductor-cluster-read`, `aapfo-conductor-site-label` and their cluster bindings, Role and RoleBinding `aapfo-conductor-operator-logs` in `cloudnative-pg` | After the bindings above |
| ResourceQuotas `aapfo-objects` (twenty), ClusterResourceQuota `aapfo-storage` | Last, with the namespaces (the quotas go with their namespaces) |
