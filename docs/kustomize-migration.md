# Production Kustomize migration

Render with `kubectl kustomize k8s/overlays/prd` and `kubectl kustomize k8s/shared/edge`.

1. Manually provision `prd-platform-secrets` and `prd-keycloak-secrets` in namespace `prd` using your server-side Secret manifest. Create the namespace first if provisioning before the initial Argo CD sync. Restart the affected workloads after rotating credentials supplied through environment variables.
2. Prepare `/mnt/data/prd/images` with appropriate permissions on the storage node and migrate the image data from `/mnt/data/images`. The new PV and PVC are pre-bound and use a separate path. Retain the single-node setup or ensure the workload is scheduled on the storage node. Coordinate any final copy with writes to the old workload.

When adding dev, reuse the base and supply dev hostnames, CORS and JWT settings, service endpoints, Secret references, and storage. Configure DNS and TLS coverage for `api.dev.nzhussup.dev` before exposing it.
