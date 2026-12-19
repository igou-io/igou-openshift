# ups-shutdown

Powers each OpenShift node off when its UPS has been on battery for that
node's delay. The PDU nodes watch the CyberPower (which also feeds TrueNAS)
and leave after 30 s; casval is on the APC and leaves after 15 s. Once the
CyberPower nodes are gone, the upsmonitor Pi forces TrueNAS down and
power-cycles the CyberPower outlets. Image and behaviour:
`igou-containers/apps/ups-shutdown`. Design and evidence: igou-docs
`reference/2026-12-19 Power Outage Resilience Review.md`.

`DRY_RUN` is `true` until the FSD drill passes; pod logs then show
`would power off` instead of a power-off. Per-node delays and UPS
overrides live in `ups-shutdown-delays-configmap.yaml`.
