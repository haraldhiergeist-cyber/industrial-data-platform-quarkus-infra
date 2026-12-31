# Monitoring on sharvester / RKE2 Main Cluster

This Rancher Fleet bundle installs the community `kube-prometheus-stack` in the
`monitoring` namespace: Prometheus, Grafana, Alertmanager, Prometheus Operator,
`kube-state-metrics`, and `node-exporter`. The Helm chart is pinned to version
`96.9.5` (minimum supported Kubernetes version: 1.25). The chart also installs
the required Kubernetes CRDs and cluster-scoped monitoring permissions.

## Storage

| Component | StorageClass | Requested capacity |
| --- | --- | ---: |
| Prometheus | `main-longhorn` (3 replicas) | 50 GiB |
| Grafana | `main-longhorn` (3 replicas) | 10 GiB |
| Alertmanager | `main-longhorn` (3 replicas) | 2 GiB |

This amounts to **62 GiB of logical storage** and approximately **186 GiB of
physical storage** at a Longhorn replication factor of three, before overhead
and snapshots. Check free space in the Main cluster before deployment.

Prometheus retains data for 15 days, subject to an additional approximate size
limit of 40 GB. Longhorn replication is not a substitute for backups.

## Integrating with the existing GitOps setup

1. Place `monitoring/kube-prometheus-stack/` in the **internal infrastructure
   GitLab repository** (`industrial-data-platform-quarkus-infra`). Do not commit
   secrets.
2. Check whether the existing Fleet `GitRepo` already includes this directory
   through a parent path. If not, add `monitoring/kube-prometheus-stack` to
   `spec.paths`. Target **only the Main cluster**. Installing a Helm stack with
   CRDs requires sufficient cluster-level permissions for Fleet.
3. Review the changes, then push them to `origin`. Update `public` separately
   if you also want to publish them on GitHub.
4. Fleet installs the chart. Helm may download chart dependencies from public
   OCI registries, including `ghcr.io`, so the relevant Fleet controller or Helm
   job needs network access.

The bundle does not automatically create or modify the Fleet `GitRepo`
resource: its name, namespace, and cluster target depend on the existing
Main-cluster setup. Adding the files to Git alone does not deploy the chart.

## Pre-installation checks

```bash
kubectl config current-context
kubectl version --client
kubectl get nodes -o wide
kubectl get storageclass main-longhorn
kubectl get pods -A | grep -Ei 'prometheus|grafana|alertmanager' || true
```

Check the actual Kubernetes server version:

```bash
kubectl version
```

The chart requires Kubernetes 1.25 or newer. Fleet can create the default
namespace if necessary. To create it explicitly:

```bash
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -
```

## Verifying the Fleet deployment

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get pvc
kubectl -n monitoring get prometheus,alertmanager
kubectl -n monitoring get servicemonitor,podmonitor
kubectl -n monitoring get svc | grep -E 'grafana|prometheus'
kubectl -n monitoring get ingress
kubectl -n monitoring get certificate
```

All persistent volume claims should be `Bound` and use the `main-longhorn`
StorageClass.

### Grafana access

The current `values.yaml` enables a Grafana HTTPS Ingress through Traefik and
cert-manager:

- URL: `https://grafana.lab.harald-hiergeist.de/`
- Ingress class: `traefik`
- Cluster issuer: `letsencrypt-production`
- TLS secret: `grafana-tls`

DNS must point to the cluster's existing ingress endpoint. The Grafana login
still needs to be secured separately; HTTPS alone does not authenticate users.

For access without relying on DNS or the Ingress, use local port forwarding:

```bash
kubectl -n monitoring port-forward svc/kube-prometheus-stack-grafana 3000:80
```

Open `http://localhost:3000`. The initial username is `admin`; the password
is stored in a Kubernetes Secret created during installation:

```bash
kubectl -n monitoring get secret kube-prometheus-stack-grafana \
  -o jsonpath='{.data.admin-password}' | base64 --decode
```

Do not publish this password in Git, logs, or screenshots. Replace the initial
credentials with a properly managed administrator credential and consider
Keycloak OIDC before exposing Grafana beyond a trusted network.

### Prometheus access

Prometheus has **no external Ingress**. Use port forwarding for diagnostics:

```bash
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090:9090
```

Then open `http://localhost:9090/targets`.

The `kubeControllerManager`, `kubeScheduler`, `kubeEtcd`, and `kubeProxy`
monitoring components are intentionally disabled for the initial RKE2 setup.
They can be enabled later after checking the relevant metrics endpoints.

The selectors permit ServiceMonitors and PodMonitors from other namespaces.
The Go PLC collector does **not yet expose a `/metrics` endpoint** in the
referenced implementation. Add that endpoint and a PodMonitor before expecting
PLC connection status in Prometheus or the Angular UI.

## Security and operations

- Grafana is exposed through HTTPS; Prometheus and Alertmanager remain internal.
- Do not store Grafana administrator credentials in Git. For ongoing operations,
  use an externally managed Kubernetes Secret and consider Keycloak OIDC.
- Alertmanager is installed, but external notification channels have not been
  configured yet.
- Longhorn volumes may need additional capacity for snapshots and storage
  overhead, depending on node utilization.
- Helm upgrades can require separate CRD upgrade procedures. Do not upgrade
  the pinned chart version without reviewing compatibility and CRD changes.
- Monitoring the full Main cluster adds CPU, memory, and storage usage. Review
  measured consumption and adjust `values.yaml` if needed.

## Uninstalling or rolling back

Removing the Fleet path or Helm release can delete monitoring resources.
Check the reclaim and retention lifecycle of persistent volume claims and
volumes separately. **Do not delete persistent storage without accounting for
the resulting data loss.**
