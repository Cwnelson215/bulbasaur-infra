# bulbasaur-infra

Declarative Kubernetes platform for a **self-hosted, single-node [k3s](https://k3s.io/) cluster**
(`bulbasaur`) that hosts my portfolio apps. It's the home-lab counterpart to my AWS platform
(`portfolio-infra`, Pulumi): same goal — give independent apps a shared, repeatable place to run —
but on hardware I own instead of managed cloud.

Everything here is plain, version-controlled YAML applied with `kubectl`/`kustomize`. No click-ops.

## Stack

| Concern | Choice |
|---|---|
| Orchestration | k3s (single node: control-plane + worker) |
| Ingress | Traefik (k3s-bundled) |
| TLS | cert-manager + Let's Encrypt, **DNS-01** challenge via Cloudflare |
| Database | PostgreSQL via the **CloudNativePG** operator (one cluster, per-app DBs/roles) |
| Storage | `local-path` (default k3s StorageClass) |
| Registry | GitHub Container Registry (GHCR), public images |
| CI/CD | GitHub Actions → build → push to GHCR → `kubectl apply -k` over a private tailnet |
| Config | Raw YAML + kustomize (`base/` + `overlays/prod/` per app) |

## Layout

```
platform/   Cluster-wide pieces
            ├─ platform-pg.yaml                  CloudNativePG Postgres cluster
            ├─ letsencrypt-clusterissuer.yaml    ACME issuers (staging + prod, DNS-01)
            └─ cloudflare-api-token.secret.example.yaml   template only — real token never committed
ci/         github-deployer ServiceAccount + least-privilege app-deployer ClusterRole
            and per-namespace RoleBindings used by GitHub Actions to deploy
```

## Design decisions

These are the trade-offs worth calling out — the *why*, not just the *what*:

- **CloudNativePG over Bitnami/Helm Postgres.** Gets Kubernetes-native operations — declarative
  `Cluster`/`Database` CRDs, automatic failover, WAL archiving, point-in-time recovery — and sidesteps
  the 2025 Bitnami catalog licensing change. One Postgres instance backs many apps via separate
  databases and roles, mirroring the shared-RDS pattern from the AWS side.
- **DNS-01 over HTTP-01 for TLS.** A home connection's inbound HTTP path is unreliable (router/port
  situation out of my control), and DNS-01 doesn't need one — cert-manager proves domain control by
  writing a Cloudflare DNS record. Bonus: it supports wildcard certs.
- **GHCR with public images.** No `imagePullSecret` plumbing in every app namespace. Each app's
  `.dockerignore` is audited so build context never ships `.env*` or key material.
- **Imperative secrets (`kubectl create secret`) over SOPS/sealed-secrets.** App secrets are created
  by each app's deploy workflow from GitHub repo secrets; platform secrets (DB creds, CA/TLS, the
  Cloudflare token) are provisioned once and left alone. Avoids a sealed-secrets master-key backup
  burden for a single-operator cluster.
- **Least-privilege CI.** The `github-deployer` ServiceAccount can write Deployments/Services/
  ConfigMaps/Secrets/Ingresses/Certificates in app namespaces and only *read* pods/logs — no
  cluster-admin token handed to CI.

## Apply

Manifests are idempotent — re-applying is safe.

```bash
kubectl apply -f platform/platform-pg.yaml
kubectl apply -f ci/github-deployer.yaml

# TLS issuers need the Cloudflare API token Secret first (created out-of-band, never committed):
kubectl create secret generic cloudflare-api-token \
  --namespace cert-manager \
  --from-literal=api-token='<CLOUDFLARE_API_TOKEN>'
kubectl apply -f platform/letsencrypt-clusterissuer.yaml
```

The Cloudflare token is scoped narrowly to the `cwnel.com` zone (`Zone:DNS:Edit` + `Zone:Zone:Read`)
and is created imperatively — it never lands in git.

## Status

Platform foundation is in place (k3s, cert-manager, CloudNativePG, CI deployer RBAC). Per-app
manifests and GitHub Actions deploy workflows are being added app by app as they migrate over from
AWS; the AWS stacks stay authoritative for each app until its k3s deployment is verified.
