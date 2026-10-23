# AstroLumina Helm — Wiki

One chart, one release per environment. The AstroLumina platform (frontend,
astrology, booking and payment APIs) is described once in
`charts/astrolumina/values.yaml`; everything that differs between development,
staging and production lives in the per-environment values files.

The chart is a deliberate re-packaging of the Kustomize manifests in
`AstroLumina-Kubernetes`, kept in parity. `AstroLumina-ArgoCD` can sync either
path, but only one per environment.

## Pages

| Page | What it covers |
|---|---|
| [Chart-Reference](Chart-Reference) | Values schema, templates, helpers, rendered objects |
| [Environments](Environments) | development / staging / production values and upgrade commands |
| [RBAC](RBAC) | The optional developer/tester roles and their gating |
| [Blue-Green](Blue-Green) | `liveColors`, per-color image tags, promotion and rollback |
| [Troubleshooting](Troubleshooting) | Symptom → check → fix, including chart-specific failures |

## Layout

```text
charts/astrolumina/
  Chart.yaml                  # version (release), appVersion (default images)
  values.yaml                 # service catalog, resource budgets, env wiring
  values-development.yaml     # NodePort, no Traefik, rbac on, no blue-green
  values-staging.yaml         # blue/green, HTTP Traefik, rbac read-only
  values-production.yaml      # blue/green, HTTPS + dashboard auth, no rbac
  templates/
    namespace.yaml
    doppler-secrets.yaml      # DopplerSecret objects only — no Secret values
    deployments.yaml          # one per service, blue+green on staging/prod
    services.yaml             # NodePort on dev, *-live ClusterIP otherwise
    hpa.yaml                  # CPU + optional memory + request-rate metrics
    networkpolicy.yaml        # permissive on dev, strict otherwise
    rbac.yaml                 # optional namespaced Role/RoleBinding
    middlewares.yaml          # staging/production only
    ingressroute.yaml         # staging/production only
    NOTES.txt                 # post-install hints
```

## Quick start

```bash
helm install astrolumina-development ./charts/astrolumina \
  -f charts/astrolumina/values-development.yaml

helm install astrolumina-staging ./charts/astrolumina \
  -f charts/astrolumina/values-staging.yaml

helm install astrolumina-production ./charts/astrolumina \
  -f charts/astrolumina/values-production.yaml
```

Render without touching the cluster:

```bash
helm template release ./charts/astrolumina \
  -f charts/astrolumina/values-staging.yaml --namespace astrolumina-staging
```

## Environments at a glance

| Aspect | development | staging | production |
|---|---|---|---|
| Namespace | `astrolumina-development` | `astrolumina-staging` | `astrolumina-production` |
| Replicas | 1 | 1 | 3 |
| Colors | none | blue + green | blue + green |
| Live color | — | blue (per service) | blue (per service) |
| Exposure | NodePort 30080 / 30301 / 30302 / 30303 | Traefik `IngressRoute`, HTTP | Traefik `IngressRoute`, HTTPS |
| HPA | 1 → 3, CPU + frontend memory | 1 → 3, CPU + 20 req/min | 3 → 5, CPU + 20 req/min |
| RBAC | enabled, developers write | enabled, read-only | disabled |
| Doppler config | `dev` | `stg` | `prd` |

## What the chart does not manage

These are imperative, once per cluster rebuild, and never in git:

| Object | Why |
|---|---|
| `doppler-token-dev` / `-stg` / `-prd` in `doppler-operator-system` | The operator needs the token before it can sync anything |
| `ghcr-secret` docker-registry Secret | A pull secret must be `kubernetes.io/dockerconfigjson`; the operator syncs `Opaque` only |
| `traefik-dashboard-auth` (production) | htpasswd line, supplied from Doppler |
| Traefik `HelmChartConfig` with the `letsencrypt` resolver | Cluster-level prerequisite, owned by cluster-admin |
| Doppler operator, Traefik CRDs, metrics-server, prometheus-adapter | Platform prerequisites |

The chart ships **no Secret objects with values at all** — only `DopplerSecret`
CRs. On first boot pods wait for the operator and then start; that is expected,
not a broken install.

## Chart releases (OCI)

Every merge to `main` touching `charts/**` packages the chart and pushes it to
GHCR as an OCI artifact:

```bash
helm pull oci://ghcr.io/astrolumina-rise-n-shine/charts/astrolumina --version 1.1.0
```

Release discipline:

- Bump `version:` in `Chart.yaml` to cut a release. OCI tags are immutable;
  re-pushing an existing version fails — bump instead of retrying.
- `appVersion` tracks the default application images; real pins live in the
  values files, not in the release.
- ArgoCD consumes the git path (`charts/astrolumina` + values files). The OCI
  artifact is for portability and inspection, not a second source of truth.

## Related repositories

- `AstroLumina-Kubernetes` — the Kustomize originals and the day-1 runbooks.
- `AstroLumina-ArgoCD` — ApplicationSets (Helm and Kustomize) with manual sync.
- `AstroLumina-Monitoring` — Prometheus, ServiceMonitors, dashboards and the
  `prometheus-adapter` rules that back the request-rate metrics.
