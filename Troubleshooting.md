# Troubleshooting

Work from the symptom to the layer: chart render → release state → Kubernetes
objects → application. Most incidents are in the last two, but the first two
produce confusing errors that look like application failures.

```bash
NS=astrolumina-staging
REL=astrolumina-staging
CHART=./charts/astrolumina
```

## Triage table

| Symptom | First check | Usual cause |
|---|---|---|
| `helm template` fails with `required ... liveColors` | `blueGreen.liveColors` in the values file | Service added to the catalog without a live color |
| `helm template` fails with `required ... rbac.groups` | `rbac.enabled` true but groups empty | Overridden group map |
| `helm template` fails with `index of untyped nil` | `imageTags.<color>.<service>` | A color or service missing from `imageTags` |
| Render looks like development (NodePort, namespace `astrolumina`) | `-f values-<env>.yaml` present? | Forgot the values file; defaults applied |
| `release: not found` | `helm list -A` | Wrong release name or namespace |
| `another operation (install/upgrade/rollback) is in progress` | `helm history $REL` | Stale pending release; see below |
| `rendered manifests contain a resource that already exists` | `kubectl get ... -o yaml` annotations | Another controller (the Kustomize ApplicationSet) owns the object |
| Pods `ImagePullBackOff` | `kubectl describe pod` | Missing `ghcr-secret`, expired PAT, wrong tag |
| Pods `CreateContainerConfigError` | `kubectl describe pod` | Doppler has not synced; Secret or key missing |
| `CrashLoopBackOff`, logs empty | `kubectl logs --previous` | Missing env → zod validation, `exit 1` |
| `READY 0/1` but running | `kubectl describe pod` | Readiness probe failing |
| `OOMKilled`, exit 137 | `lastState.terminated.reason` | Limit too low — see the Kustomize wiki `OOMKill` |
| Timeouts with modest CPU usage | CFS throttling metrics | Limit too low for bursts — see `CPU-Throttling` |
| 404 on every route | `kubectl get ingressroute -n $NS` | Missing ingress class, wrong host, no Traefik |
| Certificate warning in production | Traefik `HelmChartConfig`, DNS | No `letsencrypt` resolver, or no public DNS for `httpChallenge` |
| HPA `<unknown>` | `kubectl top pods`, adapter | metrics-server (and `prometheus-adapter` for request-rate) missing |

## Render problems

```bash
helm lint $CHART -f charts/astrolumina/values-staging.yaml
helm template $REL $CHART -f charts/astrolumina/values-staging.yaml --namespace $NS > /tmp/render.yaml
kubectl apply --dry-run=client -f /tmp/render.yaml
```

- **Always pass the values file.** A bare `helm template $CHART` renders the
  defaults: namespace `astrolumina`, `exposure: NodePort`, no Traefik, no
  blue-green. It succeeds and looks plausible, which is why it is dangerous.
- **`--set` beats `-f`.** A stale `--set` from a previous command can silently
  override the values file. Print the merged result with
  `helm get values $REL` (deployed) or `helm template --debug`.
- **Indentation in `templates/`** is Go templating, not YAML; `yamllint` skips
  that directory deliberately. The render + `kubeconform` is the real check.

## Release state

```bash
helm list -A
helm status $REL -n $NS
helm history $REL -n $NS
```

| State | Meaning | Action |
|---|---|---|
| `deployed` | Last operation succeeded | — |
| `pending-install` / `pending-upgrade` | Operation did not finish (timeout, CI killed) | Inspect the cluster; if nothing is running, `helm rollback $REL <rev>`; if the release is unrecoverable, reinstall after approval |
| `failed` | Operation failed; previous revision may still be live | `helm history`, then roll back to the last good revision |
| `superseded` | Old revision | Normal |

`helm rollback` only makes sense when Helm is the owner. With ArgoCD, revert the
commit — a rollback writes a revision the controller never reads, and the next
sync undoes it.

## Ownership conflicts

Both `AstroLumina-Kubernetes` and `AstroLumina-Helm` ship an ApplicationSet that
targets the same three namespaces. Symptoms:

- objects flip labels or Service selectors every few minutes;
- `helm upgrade` fails with "resource already exists";
- ArgoCD shows two applications for one namespace, both `OutOfSync`.

Fix: keep exactly one source of truth per environment, remove or disable the
other ApplicationSet, then reconcile. Do not "fix" it by adding `--force` or
`--take-ownership`; the fight simply continues on the next reconcile.

## Pods and configuration

```bash
kubectl get pods -n $NS -o wide
kubectl describe pod -n $NS -l app.kubernetes.io/name=frontend
kubectl get events -n $NS --sort-by=.lastTimestamp | tail -20
kubectl logs -n $NS deploy/frontend-blue --previous --tail=100
```

| State | Check | Fix |
|---|---|---|
| `ImagePullBackOff` | `kubectl get secret ghcr-secret -n $NS` | Recreate the pull secret from Doppler (`GITHUB_USER`, `GITHUB_TOKEN`, `GITHUB_EMAIL`), then `kubectl rollout restart` |
| `ErrImagePull: manifest unknown` | image tag in `imageTags` / `devTags` | The tag does not exist on GHCR; correct the values |
| `CreateContainerConfigError` | `kubectl describe pod` → which Secret/key | Sync Doppler (`kubectl describe dopplersecret -n doppler-operator-system`), then the pod restarts automatically |
| `CrashLoopBackOff` + `exit 1` | `kubectl logs --previous` | A required variable is missing from the Doppler config for this environment |
| `Running` but `0/1` | `kubectl describe pod` probe failures | Check the probe path; a slow start may need a startup probe (see the Kustomize wiki `Probes`) |
| `Pending` | `kubectl describe pod` → events | Node affinity (blue worker-01 / green worker-02) or insufficient requests |

The chart creates **no Secret values**. Seeing `env-*` Secrets missing is
expected until the Doppler operator has both its token Secret and a reachable
Doppler config.

## Doppler sync

```bash
kubectl get dopplersecrets -n doppler-operator-system
kubectl describe dopplersecret astrolumina-staging-payment-api -n doppler-operator-system
kubectl get secret env-payment-api-secrets -n $NS -o jsonpath='{.data.REVOLUT_PAY_SECRET_KEY}' | base64 -d | cut -c1-8
```

| Observation | Cause |
|---|---|
| No `DopplerSecret` objects at all | The operator or its CRD is missing (installed once per cluster rebuild) |
| `DopplerSecret` present but `managedSecret` absent | Token Secret missing or misnamed, or wrong `project`/`config` |
| Secret present, pod still failing | The synced key set lacks a key the Deployment references — compare with `dopplerSync` |
| Production shows `sk_test_` | The release is pointing at the `stg` config; fix `doppler.config` and re-sync |
| Pods restart on their own | `secrets.doppler.com/reload` reacting to a synced value change — expected |

Never paste a decoded value into a ticket, chat or commit; the first eight
characters are enough to verify which config was synced.

## Routing and TLS

```bash
kubectl get ingressroute,middleware -n $NS
kubectl get svc -n $NS
kubectl get nodes -o wide
```

| Symptom | Cause |
|---|---|
| 404 with a correct host | The route is ignored without `kubernetes.io/ingress.class: traefik` (the CRD has no `ingressClassName` field in this cluster) |
| 404 on `/api/*` only | Prefix middleware missing, or the route's Service port is wrong |
| 503 from Traefik | The `*-live` Service has no ready endpoints (wrong color, unready pods) |
| Dashboard 401 in production | `traefik-dashboard-auth` Secret missing or not an htpasswd `users` line |
| Staging dashboard reachable without auth | Expected; authentication exists only in production |
| Self-signed certificate | No `letsencrypt` resolver in the RKE2 `HelmChartConfig`, or no public DNS |
| Host resolves nowhere | `/etc/hosts` points at a node IP that is not the Traefik ServiceLB IP |

## Scaling and resources

```bash
kubectl top pods -n $NS --containers
kubectl get hpa -n $NS
kubectl describe hpa frontend-blue-hpa -n $NS
```

- `<unknown>` metrics: metrics-server is not installed (RKE2 does not bundle it).
- Request-rate metric missing: `prometheus-adapter` or Prometheus is absent, or
  `hpa.requestsPerMinute` was set while no adapter exists (development sets it to
  `null` for this reason).
- HPA at `maxReplicas` and pods still slow: the per-container limit is the
  constraint, not the replica count.
- A frontend HPA that scales on a seemingly idle pod: the nginx request counter
  includes kubelet probes (~6/min floor).

## Chart distribution

| Symptom | Cause |
|---|---|
| `helm pull oci://...` → `unauthorized` | `helm registry login ghcr.io` first |
| Push fails: tag already exists | OCI tags are immutable; bump `version:` in `Chart.yaml` |
| `chart requires kubeVersion` / API mismatch | Chart and cluster versions differ; check `helm version` and the cluster minor |
| ArgoCD renders different objects than local | The Application passes `values.yaml` then the env file; confirm both are in `valueFiles` and that no `--set` lingers |

## Escalation

Collect before asking for help: `helm history`, the rendered manifest, the pod
`describe`, the last 100 log lines from the previous container, the relevant
events, and the HPA state. That set answers most of the questions a second pair
of eyes would ask.
