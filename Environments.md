# Environments

One release per environment. `values.yaml` holds everything identical; the three
`values-<env>.yaml` files hold the differences. ArgoCD passes `values.yaml`
first and the environment file second, so the environment always wins.

## Difference matrix

| Key | development | staging | production |
|---|---|---|---|
| `environment` | `development` | `staging` | `production` |
| `namespace` | `astrolumina-development` | `astrolumina-staging` | `astrolumina-production` |
| `replicas` | 1 | 1 | 3 |
| `blueGreen.enabled` | `false` | `true` | `true` |
| `blueGreen.liveColors` | present (unused) | all `blue` | all `blue` |
| `blueGreen.nodeNames` | `{}` | blue → worker-01, green → worker-02 | same |
| `imageTags` / `devTags` | `devTags` per service | `imageTags.blue/green` | `imageTags.blue/green` |
| `probes.frontend` | 15 / 10 | 10 / 5 | 10 / 5 |
| `probes.api` | 15 / 10 | 15 / 10 | 40 / 30 |
| `hpa.min/max` | 1 / 3 | 1 / 3 | 3 / 5 |
| HPA metrics | CPU + frontend memory 75 % | CPU + 20 req/min per pod | CPU + 20 req/min per pod |
| `frontendMetrics.enabled` | `false` | `true` | `true` |
| `exposure` | `NodePort` | `live` | `live` |
| `traefik.enabled` | `false` | `true` | `true` |
| `traefik.tls` / `redirectHttp` | false / false | false / false | **true / true** |
| `traefik.dashboardAuth` | false | false | **true** |
| `traefik.host` | — | `staging.k8s.astrolumina.ro` | `production.k8s.astrolumina.ro` |
| `networkPolicy.strict` | `false` | `true` | `true` |
| `rbac.enabled` | `true` | `true` | **`false`** |
| `rbac.developerWrite` | `true` | `false` | n/a |
| `doppler.config` / `tokenSecret` | `dev` / `doppler-token-dev` | `stg` / `doppler-token-stg` | `prd` / `doppler-token-prd` |

Probe values are `livenessDelay / readinessDelay` (`initialDelaySeconds` only;
the rest of the timing is fixed in the template).

## development

- Four Deployments (no colors), one replica each, NodePort Services.
- No Traefik objects: the chart renders no Middlewares and no IngressRoutes.
- Permissive `default-deny` NetworkPolicy that additionally accepts
  `0.0.0.0/0` on the four application ports — the point is to reach pods from
  the LAN.
- HPA scales on CPU and on frontend **memory** (75 %). `requestsPerMinute` is
  `null` here on purpose: the development cluster runs ArgoCD only, with no
  `prometheus-adapter`, so a request-rate metric would stay permanently unknown.
- RBAC enabled with developer write verbs — the only environment where humans
  mutate workload objects.

## staging

- Blue + green, one replica each, pinned to worker-01 and worker-02.
- Traefik on plain HTTP. The dashboard route is served on HTTP without
  authentication.
- Strict NetworkPolicy: same namespace, `kube-system` (Traefik) and `monitoring`
  (Prometheus) on ingress; same namespace, CoreDNS and public HTTP(S) on egress.
- Frontend sidecar enabled, so the `frontend-live` Service also exposes port 9113
  for the ServiceMonitor.
- RBAC enabled, **read-only** for both groups.

## production

- Blue + green, three replicas each.
- HTTPS only: the IngressRoute declares the `websecure` entry point and a
  `letsencrypt` certResolver block. The `to-https` middleware renders because
  `redirectHttp: true`, but it is attached to no router — production serves no
  HTTP router at all.
- Dashboard on HTTPS with `basicAuth` backed by the imperative
  `traefik-dashboard-auth` Secret.
- Slower probe delays (API 40 / 30 s) to tolerate a heavier start on the live
  cluster.
- RBAC disabled: no human RoleBinding exists in this namespace. Production
  changes go through GitOps with an admin/DevOps identity.

## Install and upgrade

```bash
# first install
helm install astrolumina-staging ./charts/astrolumina \
  -f charts/astrolumina/values-staging.yaml

# upgrade after a values/template change
helm upgrade astrolumina-staging ./charts/astrolumina \
  -f charts/astrolumina/values-staging.yaml

# what would change
helm diff upgrade astrolumina-staging ./charts/astrolumina \
  -f charts/astrolumina/values-staging.yaml

# release history and rollback (only when Helm manages the release directly)
helm history astrolumina-staging
helm rollback astrolumina-staging 3
```

Under ArgoCD the release is rendered from git; `helm rollback` is then not the
rollback mechanism — a commit revert is. Do not mix the two on the same
namespace.

## Promoting images

```bash
# staging: bump the idle color, then flip that one service
helm upgrade astrolumina-staging ./charts/astrolumina \
  -f charts/astrolumina/values-staging.yaml \
  --set imageTags.green.frontend=2.0.19 \
  --set blueGreen.liveColors.frontend=green
```

The `--set` form is for an inspection or a one-off; the lasting change belongs in
`values-staging.yaml`, so git stays the source of truth and the next sync does not
revert the cluster.

The manual `deploy.yml` workflow does the same edit and opens a PR: it reads the
live color per service from `blueGreen.liveColors`, bumps `imageTags.<idle>.<svc>`,
and rewrites the `liveColors` entry in the same commit, preserving the `# LIVE`
comment.

## First boot on an empty cluster

1. Install the release. Pods stay pending or in `CreateContainerConfigError`
   until the Doppler operator syncs; no Secret values ship in the chart.
2. Create the token Secret (`doppler-token-dev|stg|prd`) in
   `doppler-operator-system` and the `ghcr-secret` pull secret in the namespace.
3. Verify the sync, then confirm pods reach `Running` and `Ready`.
4. Production only: the Traefik `letsencrypt` resolver and the dashboard Secret
   must exist **before** the first install, otherwise TLS stays on the default
   certificate and the dashboard route fails to authenticate.

## Parity with the Kustomize manifests

The chart is expected to render the same platform as `AstroLumina-Kubernetes`:
same objects, replicas, images, env wiring, probes, resources, affinity,
selectors, Service ports, HPA bounds and metrics, NetworkPolicy peers and routes.
The comparison is made by rendering both and diffing field by field; it is a
review discipline, not a CI job. Known, documented divergence: the Kustomize
frontend uses an `init-frontend-html` init container with a read-only root
filesystem; the chart does not.

## Notes and gotchas

- HPA metrics report `<unknown>` until metrics-server is installed; the
  request-rate metric additionally needs `prometheus-adapter` and Prometheus.
- The frontend HPA counter includes kubelet probes, so the floor is roughly
  6 requests/min per pod regardless of user traffic.
- The metric `api_requests_per_minute` excludes `/health`; probe traffic does not
  inflate API scaling.
- `helm upgrade` with no value change is a no-op, but it still bumps the release
  revision — harmless, and not a deployment.
