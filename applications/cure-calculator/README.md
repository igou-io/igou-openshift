# Cure Calculator

A single static page for working out how much Prague Powder #1, salt and sugar a
cure needs, and the minimum cure time:

https://cure-calculator.apps.ocp.igou.systems

## What it calculates

Everything is by weight. Percentages are of the cure basis: meat for a dry cure,
meat + water for a wet cure, so the meat ends up at that level at equilibrium.

- **Salt level:** presets Mild 2%, Regular 3% (default), Strong 6%, or custom.
  Sugar defaults to half the salt %.
- **Prague Powder #1** (g) = basis (kg) × ppm ÷ 1000 ÷ 0.0625 (Prof. Blonder's
  AmazingRibs wet-curing calculator v4; meat-only basis for dry cures).
- **Salt to add** (g) = basis × salt% − PP#1 × 0.9375.
- **Sugar** (g) = basis × sugar%.
- **Cure time:** 1.25 × thickness² days (inches); half for a tube or cone.
- **Product presets** set the method and nitrite target and warn above the
  USDA FSIS ingoing limit (bacon brined 120 ppm, dry-cured bacon 200,
  immersion/pumped 200, comminuted 156). The page also lists nitrate limits.

## Deployment

- `index.html` becomes the `cure-calculator-html` ConfigMap through
  `configMapGenerator`. Its content hash is in the name, so editing the page
  rolls the pod.
- Image: `registry.access.redhat.com/ubi10/nginx-126` (digest-pinned), port
  `8080`, read-only root filesystem with an `emptyDir` at `/tmp`. `nginx.conf`
  (the `cure-calculator-nginx` ConfigMap) replaces the image's config: two
  workers instead of one per CPU, logs to the pod log, temp files in `/tmp`.
- Runs under `restricted-v2` with an OpenShift-assigned UID and no service-account token.
- Network policy: default-deny ingress and egress; only the OpenShift router may
  reach TCP/8080. The page has no external dependencies.

Old hashed ConfigMaps are not pruned automatically (app-of-apps disables
auto-prune). They carry `IgnoreExtraneous`, so they don't mark the app
OutOfSync; delete stale ones by hand if they accumulate.

## Local check

```bash
kustomize build --enable-helm applications/cure-calculator
```
