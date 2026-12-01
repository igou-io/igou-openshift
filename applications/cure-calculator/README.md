# Cure Calculator

A single static page for working out how much Prague Powder #1, salt and sugar a
cure needs, and the minimum cure time:

https://cure-calculator.apps.ocp.igou.systems

## What it calculates

- **Wet cure:** PP#1 (g) = (liters of liquid + kg of meat) × ppm ÷ 1000 ÷ 0.0625
  (Prof. Blonder's AmazingRibs wet-curing calculator v4).
- **Dry (equilibrium) cure:** PP#1 (g) = kg of meat × ppm ÷ 1000 ÷ 0.0625. This
  mode is a local extension; the source article recommends wet cures only.
- **Cure time:** 1.25 × thickness² days (inches); half for a tube or cone.
- **Salt and sugar:** Meathead's turkey-leg recipe per lb of meat: ½ tbsp Morton
  coarse kosher salt (7.2 g), 1½ tbsp packed dark brown sugar (20.6 g), and
  ½ cup water for wet cures.

## Deployment

- `index.html` becomes the `cure-calculator-html` ConfigMap through
  `configMapGenerator`. Its content hash is in the name, so editing the page
  rolls the pod.
- Image: `docker.io/nginxinc/nginx-unprivileged` (stable, digest-pinned), port
  `8080`, read-only root filesystem with an `emptyDir` at `/tmp`.
- Runs under `restricted-v2` with an OpenShift-assigned UID and no service-account token.
- Network policy: default-deny ingress and egress; only the OpenShift router may
  reach TCP/8080. The page has no external dependencies.

Old hashed ConfigMaps are not pruned automatically (app-of-apps disables
auto-prune); delete stale ones by hand if they accumulate.

## Local check

```bash
kustomize build --enable-helm applications/cure-calculator
```
