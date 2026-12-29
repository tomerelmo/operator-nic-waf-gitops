# NIM on OpenShift with Argo CD, Vault, and ESO

`root-app-of-apps` discovers [`argocd-apps/app5-nim.yaml`](../argocd-apps/app5-nim.yaml), which deploys this directory to `nim-gitops`. Kustomize renders the **unmodified F5 NIM Helm chart `2.5.2`** and removes its generated `nms-auth` Secret. ESO creates the Secret from the Vault hash, and the gateway mounts it at its stock path. The `!` in Helm values is a locked-password marker used only to satisfy the chart's required-value check.

| File | Purpose |
| --- | --- |
| [`values.yaml`](values.yaml) | OpenShift, NIM images, TLS Secret references, and the render-only marker |
| [`kustomization.yaml`](kustomization.yaml) | Pins and renders the stock chart; removes only `Secret/nms-auth` |
| [`external-secret.yaml`](external-secret.yaml) | Tells ESO to create and own `nms-auth` with the `auth` key |
| [`../argocd-apps/app5-nim.yaml`](../argocd-apps/app5-nim.yaml) | Child Application discovered by the root; workload sync is manual |

## Prerequisites

- The `nim-gitops` namespace and a working ESO installation. Provide a `SecretStore` named `nim-vault` in that namespace, pointing to Vault KV v2 at the `secret` mount. The existing lab store can be reused. For a fresh cluster, configure the store and its Vault auth first, and scope its read access to `secret/data/nim-gitops/admin`.
- In Vault, store the NIM admin **hash only** in `adminPasswordHash` at the logical KV path `secret/nim-gitops/admin`. For example, generate a SHA-512 crypt hash with `openssl passwd -6`, which prompts for the password. ESO adds the `admin:` prefix. Keep the real hash out of Git and Helm values.
- Pre-provision the registry Secret `regcred` and the TLS Secrets `nim-apigw-tls`, `nms-ca`, `nms-core-certs`, `nms-dpm-certs`, `nms-ingestion-certs`, `nms-integrations-certs`, `nms-secmon-certs`, and `nms-apigw-client-certs` in `nim-gitops`. The existing lab already uses these names. On a new cluster, provision the TLS material with the chart's expected keys before syncing. The database/metrics deployment via ClickHouse is disabled in these lab values.

## Render locally

From the repo root, with `kubectl` and Helm installed:

```sh
kubectl kustomize app5-nim --enable-helm
```

The output should contain the `nim-admin-stock` ExternalSecret and the gateway Deployment referencing `nms-auth`. It should not contain a `Secret/nms-auth` resource. The downloaded chart cache (`app5-nim/charts/`) is ignored by Git.

## Use with Argo CD

1. In OpenShift GitOps, set the ArgoCD custom resource's `spec.kustomizeBuildOptions` to include `--enable-helm`, preserving any existing flags. The repo-server needs access to `helm.nginx.com` to fetch the chart.
2. The root Application syncs `argocd-apps/`, including `app5-nim.yaml`. The child reads `app5-nim/` from the same repository. The child's workload sync is manual.
3. To stage the credential before the first manual sync, apply the ExternalSecret and wait for it to become ready:

   ```sh
   oc apply -f app5-nim/external-secret.yaml
   oc -n nim-gitops wait --for=condition=Ready externalsecret/nim-admin-stock --timeout=120s
   ```

4. Preview and sync `app5-nim`. The child manifest adopts the existing `app5-nim` Application by name. When migrating from the patched chart, confirm ESO has created `nms-auth` and leave pruning off for the first sync. If an older deployment already manages a live `nms-auth`, resolve that ownership before syncing.

For password rotation, update the Vault hash, wait for ESO to update `nms-auth`, then run `oc -n nim-gitops rollout restart deployment/apigw`. The `.htpasswd` file is mounted with `subPath`, so a running gateway does not pick up the Secret update automatically.
