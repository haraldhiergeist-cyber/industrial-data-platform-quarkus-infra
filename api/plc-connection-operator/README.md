# PLC Connection Operator RBAC – synchronization note

This directory stages the RBAC update for the PLC Connection Operator.
The active Fleet deployment currently resides in the **internal GitLab** version
of the `industrial-data-platform-quarkus-infra` repository. The public GitHub
repository does not yet include its operator Deployment manifests or Fleet bundle.
**Merging this GitHub change alone does not update the running cluster.**

## Apply in the active GitLab infrastructure repository

1. **Replace/extend the existing** `plc-connection-operator` Role's rules
   with the contents of `base/rbac.yaml` here. Keep the existing
   ClusterRole, ClusterRoleBinding and RoleBinding names. Avoid adding a
   second Role/RoleBinding for the same operator.
2. Ensure the existing operator base `kustomization.yaml` includes the RBAC
   file under `resources`, using the relative filename of the live RBAC file.
3. Preserve the running operator Deployment's working values for
   `PLC_WORKER_IMAGE` (the *Go collector* Harbor image reference, **not** the
   Quarkus operator image) and `PLC_WORKER_PULL_SECRET`. The latter should
   refer to the pull secret in `industrial-quarkus`, e.g. `harbor-regcred`.
   Do not copy a sample hostname into the real Deployment.
4. Commit/merge the change in the internal GitLab infra repository and let
   Fleet reconcile it. Ensure that no other Fleet bundle manages these exact
   RBAC objects.

## Verify the service account's permissions

```bash
SA=system:serviceaccount:industrial-quarkus:plc-connection-operator
kubectl auth can-i list configmaps -n industrial-quarkus --as="$SA"
kubectl auth can-i watch deployments.apps -n industrial-quarkus --as="$SA"
kubectl auth can-i create deployments.apps -n industrial-quarkus --as="$SA"
kubectl -n industrial-quarkus get deployment plc-connection-operator -o yaml
```

The ConfigMap and Deployment managed dependents require namespace-scoped
read/watch and write operations. The existing CRD-reader role is intentionally
unchanged. Only the **operator** needs these permissions; generated collector
pods do not need them.
