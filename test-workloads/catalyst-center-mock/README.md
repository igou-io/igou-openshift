# catalyst-center-mock

Static mock of the Cisco Catalyst Center API calls made by
`cisco.catalystcenter.inventory_playbook_config_generator`. It backs the
igou-ansible example `playbooks/examples/inventory_playbook_config_generator.yml`.

| Request | Response |
| --- | --- |
| `POST /dna/system/api/v1/auth/token` | A fixed token, for user `mock` with any password |
| `GET /dna/intent/api/v1/network-device` | `files/network-device.json`, when the token is sent |
| Anything else | 404 |

It keeps no state, ignores query parameters (the module filters client-side) and
cannot test modules that create or change objects. All data and credentials are
invented.

This is a manually deployed test workload, outside ArgoCD, served at
<https://catalyst-center-mock.apps.ocp.igou.systems>. AAP job pods must use the
Route: the `ansible-automation-platform` egress policy blocks Service addresses.

```bash
oc apply -k test-workloads/catalyst-center-mock
oc delete -k test-workloads/catalyst-center-mock
```
