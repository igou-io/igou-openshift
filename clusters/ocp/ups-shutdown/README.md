# ups-shutdown

Powers each OpenShift node off when the CyberPower UPS (which feeds TrueNAS
and the PDU) has been on battery for that node's delay: casval after 15 s,
every other node after 30 s. Compute leaves first; the upsmonitor Pi then
forces TrueNAS down and power-cycles the UPS outlets. Image and behaviour:
`igou-containers/apps/ups-shutdown`. Design and evidence: igou-docs
`reference/2026-12-19 Power Outage Resilience Review.md`.

`DRY_RUN` is `true` until the FSD drill passes; pod logs then show
`would power off` instead of a power-off. Per-node delays live in
`ups-shutdown-delays-configmap.yaml`.
