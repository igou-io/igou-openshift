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
