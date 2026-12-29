# NIM on OpenShift with Argo CD, Vault, and ESO

This folder uses the **unmodified NIM Helm chart `2.5.2`** from the F5 Helm repository. Argo CD runs Kustomize, which renders the chart with [`deploy/values.yaml`](deploy/values.yaml) and removes the chart-generated `nms-auth` Secret. The API gateway still mounts `nms-auth` at its stock path. ESO creates that Secret using the hash from Vault. The `!` in the Helm values is just a locked-password marker that satisfies the chart's required-value check.

| File | Purpose |
| --- | --- |
| [`deploy/values.yaml`](deploy/values.yaml) | OpenShift, NIM images, TLS Secret references, and the render-only marker |
| [`deploy/kustomization.yaml`](deploy/kustomization.yaml) | Pins and renders the stock chart; removes only `Secret/nms-auth` |
| [`deploy/external-secret.yaml`](deploy/external-secret.yaml) | Tells ESO to create and own `nms-auth` with the `auth` key |
| [`argocd/application.yaml.example`](argocd/application.yaml.example) | Manual-sync Argo CD Application pointing at `nim-eso-gitops-repo/deploy` |

## Prerequisites

- The `nim-gitops` namespace and a working ESO installation. Provide a `SecretStore` named `nim-vault` in that namespace, pointing to Vault KV v2 at the `secret` mount. The existing lab store can be reused. For a fresh cluster, configure the store and its Vault auth first, and scope its read access to `secret/data/nim-gitops/admin`.
- In Vault, store the NIM admin **hash only** in `adminPasswordHash` at the logical KV path `secret/nim-gitops/admin`. For example, generate a SHA-512 crypt hash with `openssl passwd -6`, which prompts for the password. ESO adds the `admin:` prefix. Keep the real hash out of Git and Helm values.
- Pre-provision the registry Secret `regcred` and the TLS Secrets `nim-apigw-tls`, `nms-ca`, `nms-core-certs`, `nms-dpm-certs`, `nms-ingestion-certs`, `nms-integrations-certs`, `nms-secmon-certs`, and `nms-apigw-client-certs` in `nim-gitops`. The existing lab already uses these names. On a new cluster, provision the TLS material with the chart's expected keys before syncing. The database/metrics deployment via ClickHouse is disabled in these lab values.

## Render locally

From this folder, with `kubectl` and Helm installed:

```sh
kubectl kustomize deploy --enable-helm
```

The output should contain the `nim-admin-stock` ExternalSecret and the gateway Deployment referencing `nms-auth`. It should not contain a `Secret/nms-auth` resource. The downloaded chart cache (`deploy/charts/`) is ignored by Git.

## Use with Argo CD

1. Configure your Argo CD Kustomize build options to include `--enable-helm`, preserving any existing flags. The repo-server needs access to `helm.nginx.com` to fetch the chart.
2. Review `argocd/application.yaml.example`. It points at `nim-eso-gitops-repo/deploy` on `app5-nim-stock-eso`. Update the URL or revision if you move or merge the folder. The example leaves automated sync disabled.
3. To stage the credential before the first manual sync, apply the ExternalSecret and wait for it to become ready:

   ```sh
   oc apply -f deploy/external-secret.yaml
   oc -n nim-gitops wait --for=condition=Ready externalsecret/nim-admin-stock --timeout=120s
   ```

4. Preview the Argo CD diff and sync. To migrate the existing `app5-nim` in `nim-gitops`, update that Application's source in place rather than adding a second Application to the same namespace. Verify `nms-auth` is ESO-owned before switching, and leave pruning off for the first sync. If the old app already manages a live `nms-auth`, resolve that ownership first. Kustomize only filters rendered YAML; it does not delete live resources on its own.

For password rotation, update the Vault hash, wait for ESO to update `nms-auth`, then run `oc -n nim-gitops rollout restart deployment/apigw`. The `.htpasswd` file is mounted with `subPath`, so a running gateway does not pick up the Secret update automatically.
