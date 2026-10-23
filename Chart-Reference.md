# Chart Reference

## Chart metadata

| Field | Value |
|---|---|
| `name` | `astrolumina` |
| `type` | `application` |
| `version` | `1.1.0` (the release; bump to publish) |
| `appVersion` | `latest` (tracks the default images; real pins are in values) |
| `apiVersion` | `v2` |

## Templates

| Template | Renders | Condition |
|---|---|---|
| `namespace.yaml` | the environment `Namespace` | always |
| `doppler-secrets.yaml` | one `DopplerSecret` per service in `doppler-operator-system` | always |
| `deployments.yaml` | one Deployment per service, two on staging/production | always |
| `services.yaml` | NodePort per service, or one `*-live` ClusterIP per service | `exposure` |
| `hpa.yaml` | one HPA per Deployment | always |
| `networkpolicy.yaml` | one NetworkPolicy | always (strict or permissive) |
| `rbac.yaml` | developer + tester Role/RoleBinding | `rbac.enabled` |
| `middlewares.yaml` | Traefik Middlewares | `traefik.enabled` |
| `ingressroute.yaml` | app route + dashboard route | `traefik.enabled` |

Helpers in `_helpers.tpl`:

| Helper | Output |
|---|---|
| `astrolumina.workloadName` | `<service>` on development, `<service>-<color>` otherwise |
| `astrolumina.labels` | full label set, including `variant` when a color is given |
| `astrolumina.selector` | `matchLabels` / pod labels (name, component, variant) |
| `astrolumina.secretName` | `env-<service>-secrets` |

## Service catalog (`values.yaml`)

The catalog is shared by all environments. Resource budgets are sized for 2 GB
lab workers: the comment records actual usage of roughly 100Mi per API pod and
about 5Mi for nginx, so limits sit just above reality.

| Service | Image | containerPort | servicePort | nodePort | probe path | CPU req / limit | Mem req / limit |
|---|---|---|---|---|---|---|---|
| `frontend` | `astrolumina-frontend` | 8080 | 80 | 30080 | `/` | 25m / 200m | 16Mi / 64Mi |
| `astrology-api` | `astrolumina-astrologyapi` | 3031 | 3031 | 30301 | `/health` | 50m / 300m | 64Mi / 128Mi |
| `booking-api` | `astrolumina-bookingapi` | 3033 | 3033 | 30303 | `/health` | 50m / 300m | 64Mi / 128Mi |
| `payment-api` | `astrolumina-paymentapi` | 3032 | 3032 | 30302 | `/health` | 50m / 300m | 64Mi / 128Mi |

Additional containers:

| Container | Where | CPU req / limit | Mem req / limit |
|---|---|---|---|
| `nginx-metrics` sidecar | frontend, when `frontendMetrics.enabled` | 10m / 50m | 16Mi / 32Mi |

The chart has **no init container**. The Kustomize frontend seeds a writable
`emptyDir` from the image with `init-frontend-html` and runs with a read-only
root filesystem; the chart mounts scratch volumes but leaves the frontend root
filesystem writable. Same application behaviour, different pod composition — a
known divergence to reconcile (see the Kustomize wiki page
`Helm-vs-Kustomize`).

## Values reference

### Top level

| Key | Default | Meaning |
|---|---|---|
| `namespace` | `astrolumina` | Target namespace (each env overrides) |
| `environment` | `development` | Used in labels |
| `valuesFile` | set per env | Values file name, used only by `NOTES.txt` upgrade hints |
| `replicas` | set per env | Replicas per Deployment per color |
| `exposure` | `NodePort` | `NodePort` (dev) or `live` (staging/prod) |
| `image.registry` | `ghcr.io/astrolumina-rise-n-shine` | Image registry |
| `image.tag` | `latest` | Fallback tag when no per-service tag exists |
| `image.pullPolicy` | `Always` | Pull policy |
| `image.pullSecret` | `ghcr-secret` | Imperative pull secret name |

### Tag resolution

Precedence, per service:

1. `imageTags.<color>.<service>` — when the release has colors (staging/production).
2. `devTags.<service>` — development only.
3. `image.tag` — final fallback (`latest`).

### `services[]`

| Key | Purpose |
|---|---|
| `name`, `component`, `image` | Identity and image name |
| `containerPort`, `servicePort`, `nodePort` | Ports |
| `probePath` | HTTP path for liveness and readiness |
| `requests.cpu`, `requests.memory`, `limits.cpu`, `limits.memory` | Resource budget |
| `env[]` (`name`, `key`, `optional`) | `secretKeyRef` wiring into `env-<name>-secrets` |
| `dopplerSync[]` | Exact key list the `DopplerSecret` syncs |
| `dopplerExtraKeys[]` | Extra keys, unused today |

Env wiring is deliberately explicit: the APIs validate their full set at startup
and `exit 1` on a missing key, so a name/key mismatch is a `CrashLoopBackOff`,
never a silent default. The frontend maps the app-facing `*_API_URL` names from
the `*_API_K8S_URL` secret keys; `VITE_*` names are not read by the image.

### `blueGreen`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `false` | Render two colors |
| `colors` | `[blue, green]` | Color list |
| `liveColors.<service>` | `{}` | Which color each `*-live` Service selects (**required** when `exposure: live`) |
| `nodeNames.<color>` | `{}` | `nodeAffinity` hostname per color |

### `imageTags` / `devTags`

```yaml
imageTags:
  blue:  { frontend: 2.0.18, astrology-api: 2.0.18, booking-api: 2.0.13, payment-api: 2.0.13 }
  green: { frontend: 2.0.18, astrology-api: 2.0.18, booking-api: 2.0.13, payment-api: 2.0.13 }

devTags:
  frontend: 2.0.18
  astrology-api: 2.0.18
  booking-api: 2.0.13
  payment-api: 2.0.13
```

Tags are pinned in git and mirror the Compose `versions.env` files.

### `probes`

| Key | Meaning |
|---|---|
| `probes.frontend.livenessDelay` / `readinessDelay` | `initialDelaySeconds` |
| `probes.api.livenessDelay` / `readinessDelay` | `initialDelaySeconds` |

`periodSeconds`, `timeoutSeconds` and `failureThreshold` are hard-coded in
`deployments.yaml`: liveness 30 / 10 / 3, readiness 15 / 5 / 2. No
`startupProbe` is rendered for any workload.

### `hpa`

| Key | Default | Meaning |
|---|---|---|
| `minReplicas` / `maxReplicas` | 1 / 3 | Per Deployment, per color |
| `cpuUtilization` | 70 | Percent of the CPU request |
| `memoryUtilization.<service>` | `{}` | Optional memory metric; development uses 75 for the frontend |
| `requestsPerMinute.<service>` | APIs 20 | Pods metric from `prometheus-adapter`; `null` disables it on development |

Metric names: `api_requests_per_minute` (APIs, excludes `/health`) and
`frontend_requests_per_minute` (frontend, all nginx requests, probes included).

### `frontendMetrics`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `false` | Adds the `nginx-prometheus-exporter` sidecar and the `metrics` Service port |
| `port` | 9113 | Exporter port |
| requests / limits | 10m/16Mi, 50m/32Mi | Sidecar budget |

Enabled on staging and production (where Prometheus runs), disabled on
development.

### `traefik`

| Key | Meaning |
|---|---|
| `enabled` | Render Middlewares and IngressRoutes |
| `host`, `dashboardHost` | Route hosts |
| `tls` | `websecure` entry point + `certResolver` block |
| `redirectHttp` | Render the `to-https` middleware (defined, not attached) |
| `dashboardAuth` | Render `dashboard-auth` on the dashboard route |
| `certResolver` | `letsencrypt` |
| `tlsDomain` | Domain for the certificate block |

### `networkPolicy`, `doppler`, `rbac`

| Key | Meaning |
|---|---|
| `networkPolicy.strict` | Strict namespace-scoped policy vs permissive policy that also accepts `0.0.0.0/0` on the application ports |
| `doppler.config` | `dev` / `stg` / `prd` |
| `doppler.tokenSecret` | `doppler-token-dev` / `-stg` / `-prd` |
| `doppler.namePrefix` | Prefix of the `DopplerSecret` object names |
| `rbac.enabled` | Render the human roles |
| `rbac.developerWrite` | Add write verbs (development only) |
| `rbac.groups.developers` / `.testers` | Group claim values |

## Rendered inventory

| Object | development | staging | production |
|---|---|---|---|
| `Namespace` | 1 | 1 | 1 |
| `DopplerSecret` | 4 | 4 | 4 |
| `Deployment` | 4 | 8 | 8 |
| `Service` | 4 NodePort | 4 `*-live` ClusterIP | 4 `*-live` ClusterIP |
| `HorizontalPodAutoscaler` | 4 | 8 | 8 |
| `NetworkPolicy` | 1 (permissive) | 1 (strict) | 1 (strict) |
| `Middleware` | — | 6 | 8 (`+to-https`, `+dashboard-auth`) |
| `IngressRoute` | — | 2 | 2 |
| `Role` / `RoleBinding` | 2 + 2 | 2 + 2 | — |
| `Secret` with values | — | — | — |

## Validation performed by CI

`helm lint` and `helm template` per environment, `kubeconform` on the rendered
output (CRDs skipped: no public schema for `DopplerSecret`, `IngressRoute`,
`Middleware`), `kube-linter` with documented exclusions, Trivy config scan
(gating on HIGH/CRITICAL), `gitleaks` full-history secret scan.

`helm lint` with no values file also works: `values.yaml` carries defaults
(`exposure: NodePort`, `blueGreen.enabled: false`) so a bare render succeeds.
