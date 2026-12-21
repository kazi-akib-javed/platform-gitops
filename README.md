# platform-gitops

Desired state of the k8s-platform-lab cluster (own lab, GKE). Argo CD watches this
repo and applies it. Nobody runs `kubectl apply` by hand, and CI never gets
cluster credentials.

## Layout

| Path | What | Argo CD sync |
|---|---|---|
| `platform/` | Namespaces with Pod Security `restricted`, developer RBAC | auto |
| `apps/podinfo/base/` | podinfo rendered from its Helm chart + NetworkPolicies | only via overlays |
| `apps/podinfo/overlays/staging/` | namespace, replicas, UI message, image tag | auto-sync + self-heal |
| `apps/podinfo/overlays/prod/` | same for prod | manual |

## How a change reaches prod

1. CI tests, builds and scans the image and tags it with the commit SHA.
2. CI sets that tag in `overlays/staging` (`kustomize edit set image`), Argo CD deploys it.
3. Promotion is a pull request that sets the same tag in `overlays/prod`.

## Why the Helm chart is rendered into plain YAML

`apps/podinfo/base/podinfo.yaml` is generated, not written by hand:

```bash
helm template podinfo oci://ghcr.io/stefanprodan/charts/podinfo --version 7.0.0 \
  -f apps/podinfo/base/values.yaml --skip-tests > apps/podinfo/base/podinfo.yaml
```

- Git shows exactly what runs in the cluster; a chart upgrade is a reviewable diff.
- Argo CD only needs Kustomize, no Helm support switched on.
- To upgrade: change `--version` or `values.yaml`, re-run the command, open a PR.

## Check locally

```bash
kustomize build apps/podinfo/overlays/staging
diff <(kustomize build apps/podinfo/overlays/staging) <(kustomize build apps/podinfo/overlays/prod)
```
