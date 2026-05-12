# bulbasaur-infra

Kubernetes manifests for the self-hosted k3s cluster on `bulbasaur`. Sibling to `portfolio-infra/` (which is the AWS Pulumi platform).

## What's here

- `platform/` — cluster-wide platform pieces (Postgres via CloudNativePG, future: cert-manager `ClusterIssuer`, monitoring, etc.)
- `ci/` — CI/CD scaffolding (`github-deployer` ServiceAccount + `app-deployer` ClusterRole + per-namespace RoleBindings)

## Apply

```bash
kubectl apply -f platform/platform-pg.yaml
kubectl apply -f ci/github-deployer.yaml
```

These manifests are idempotent — re-applying is safe.

## Cluster details

See `~/Dev/portfolio/CLAUDE.md` for the broader picture: server config, migration architecture, app inventory, gotchas.
