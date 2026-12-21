# PLC Connection Manager – Fleet deployment

Independent Quarkus backend for editing namespaced PLCConnection custom resources.

## Promotion requirements

1. Merge platform feature only after the backend + UI tests pass.
2. Confirm `manager-image` published `harbor.lab.harald-hiergeist.de/industrial-quarkus/plc-connection-manager:<CI_COMMIT_SHA>`.
3. Replace the placeholder tag in `overlays/dev/kustomization.yaml`, or let `manager-update-infra` update it **after** the infra directory is in GitLab main.
4. Configure DNS `plc-api-quarkus.lab.harald-hiergeist.de` to the Traefik ingress address.
5. The common API Ingress is under `api/plc-query-service/base/ingress.yaml` and routes the existing Query API and the new Manager API.
6. Ensure CRD `plcconnections.plc.hiergeist.de` supports `spec.active` before using the active switch.
7. Make sure Keycloak realm `industrial` issues `admin` realm roles as expected.

No changes to the Operator's Deployment or the existing Query API hostname are needed.
**Do not merge the placeholder deployment into Fleet before the image is published.**
