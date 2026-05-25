# bulbasaur-infra

Kubernetes manifests for the self-hosted k3s cluster on `bulbasaur`. Sibling to `portfolio-infra/` (which is the AWS Pulumi platform).

## What's here

- `platform/` — cluster-wide platform pieces (Postgres via CloudNativePG, future: cert-manager `ClusterIssuer`, monitoring, etc.)
- `ci/` — CI/CD scaffolding (`github-deployer` ServiceAccount + `app-deployer` ClusterRole + per-namespace RoleBindings)

## Apply

```bash
kubectl apply -f platform/platform-pg.yaml
kubectl apply -f ci/github-deployer.yaml

# TLS issuer (needs the Cloudflare API token Secret first — not in repo):
kubectl create secret generic cloudflare-api-token \
  --namespace cert-manager \
  --from-literal=api-token='<CLOUDFLARE_API_TOKEN>'
kubectl apply -f platform/letsencrypt-clusterissuer.yaml
```

These manifests are idempotent — re-applying is safe. The Cloudflare token (scoped to
cwnel.com: Zone:DNS:Edit + Zone:Zone:Read) is created imperatively and never committed;
`platform/cloudflare-api-token.secret.example.yaml` is a template only.

## Cluster details

See `~/Dev/portfolio/CLAUDE.md` for the broader picture: server config, migration architecture, app inventory, gotchas.
