# Blue-Green

Staging and production render **both colors** for every service. Traffic is
decided by one values entry per service: `blueGreen.liveColors.<service>`. Blue
is live in both environments as committed.

## Model

```mermaid
flowchart LR
    U[Client] --> IR["IngressRoute<br/>Host + /api/&lt;svc&gt;"]
    IR --> L1["astrology-api-live"]
    IR --> L2["booking-api-live"]
    IR --> L3["payment-api-live"]
    IR --> L4["frontend-live"]

    L1 -->|"variant: blue"| B1["astrology-api-blue<br/>worker-01"]
    L2 --> B2["booking-api-blue"]
    L3 --> B3["payment-api-blue"]
    L4 --> B4["frontend-blue"]

    L1 -.->|"liveColors.astrology-api=green"| G1["astrology-api-green<br/>worker-02"]
    L2 -.-> G2["booking-api-green"]
    L3 -.-> G3["payment-api-green"]
    L4 -.-> G4["frontend-green"]

    style B1 fill:#dbeafe
    style B2 fill:#dbeafe
    style B3 fill:#dbeafe
    style B4 fill:#dbeafe
    style G1 fill:#dcfce7
    style G2 fill:#dcfce7
    style G3 fill:#dcfce7
    style G4 fill:#dcfce7
```

Each service flips independently. That mirrors the per-service `*-live`
selectors in the Kustomize manifests and the per-router `LIVE` markers in the
Compose stack.

## Values involved

```yaml
blueGreen:
  enabled: true
  colors: [blue, green]
  liveColors:
    frontend: blue      # LIVE
    astrology-api: blue # LIVE
    booking-api: blue   # LIVE
    payment-api: blue   # LIVE
  nodeNames:
    blue: rke2-worker-daniel-pirvu-01
    green: rke2-worker-daniel-pirvu-02

replicas: 1             # staging; 3 in production

imageTags:
  blue:  { frontend: 2.0.18, astrology-api: 2.0.18, booking-api: 2.0.13, payment-api: 2.0.13 }
  green: { frontend: 2.0.18, astrology-api: 2.0.18, booking-api: 2.0.13, payment-api: 2.0.13 }
```

`liveColors` is consumed with Helm's `required` when `exposure: live`, so adding
a service to the catalog without a live color fails the render instead of
silently producing a Service with no selector.

## How the switch renders

```text
Deployment  frontend-blue   labels/selector: variant=blue   replicas, image from values
Deployment  frontend-green  labels/selector: variant=green
Service     frontend-live   selector: variant=<liveColors.frontend>
```

Only the Service selector changes on a flip. Deployments, images and pods are
untouched, which is why a flip is instant and a rollback is another flip.

`sessionAffinity: ClientIP` (3600 s) is set on the live Services, matching the
Compose behaviour. A flip is not a drain: established connections keep reaching
the old pods until they close.

## Promotion

```bash
# 1. Stage the build on the idle color (or set both colors in one commit)
#    Prefer editing values-staging.yaml so git stays authoritative.
helm upgrade astrolumina-staging ./charts/astrolumina \
  -f charts/astrolumina/values-staging.yaml \
  --set imageTags.green.frontend=2.0.19

# 2. Verify the idle color before touching traffic
kubectl get pods -n astrolumina-staging -l variant=green
kubectl rollout status deploy/frontend-green -n astrolumina-staging --timeout=180s

# 3. Smoke-test it directly
kubectl port-forward -n astrolumina-staging deploy/frontend-green 8080:8080

# 4. Flip exactly one service
helm upgrade astrolumina-staging ./charts/astrolumina \
  -f charts/astrolumina/values-staging.yaml \
  --set blueGreen.liveColors.frontend=green

# 5. Verify through the ingress host, then continue with the next service
```

Rules:

1. **Idle color first, always.** A flip to an unverified color is an outage with
   extra steps.
2. **One service at a time.** The chart's `NOTES.txt` says this explicitly:
   flipping all four at once turns a single bad image into a full-stack incident.
3. **Keep the old color warm.** Both colors remain rendered; rollback needs no
   rebuild.
4. **Commit the change you applied.** A `--set`-only flip is reverted by the next
   ArgoCD sync and leaves git lying about what is live.
5. **Never flip by editing the cluster.** The Deployment/Service objects are
   owned by the release; edit values, apply, verify.

## Rollback

```bash
# flip the affected service back
helm upgrade astrolumina-staging ./charts/astrolumina \
  -f charts/astrolumina/values-staging.yaml \
  --set blueGreen.liveColors.frontend=blue
```

Two different "rollbacks" exist and they are not interchangeable:

| Mechanism | Rolls back | Use when |
|---|---|---|
| `liveColors` flip | traffic, to the previous color | the new build is bad and the old color is still healthy |
| `helm rollback <release> <rev>` | the release revision (objects, images, values) | Helm owns the release directly and there is no GitOps controller |
| `git revert` + ArgoCD sync | everything, from the source of truth | ArgoCD owns the namespace (normal case here) |

Under ArgoCD, `helm rollback` writes state the controller does not read: the next
sync restores the git version. Revert the commit instead.

## Promotion through CI

`.github/workflows/deploy.yml` (workflow dispatch, environment plus optional
per-service versions) performs the same edit on a branch and opens a PR:

1. reads the live color per service from `blueGreen.liveColors`;
2. writes the new tag into `imageTags.<idle>.<service>` — never into the live
   color;
3. rewrites the `liveColors` entry to the idle color **in the same commit**,
   preserving the `# LIVE` comment;
4. validates the version shape (`X.Y.Z` or `latest`) and that at least one
   service was specified.

Development is handled separately: no colors, the workflow writes `devTags`.

## Kustomize vs Helm

| | Kustomize | Helm |
|---|---|---|
| Switch location | `53-live-services.yaml` (4 literal selectors) | `blueGreen.liveColors` (4 values entries) |
| Rendered by | `kustomize build <env>` | `helm template` with `-f values-<env>.yaml` |
| Flip granularity | one selector line per service | one values entry per service |
| Pairing image + flip | same commit, two files per service (idle Deployment + live Service) | same commit, one values file (`imageTags` + `liveColors`) |
| Rollback | selector edit + apply | values edit + upgrade/sync |
| Risk of divergence | selectors are easy to eyeball | `required` guard catches a missing live color |

Both render the same two Deployments per service and one `*-live` Service per
service, so a flip has identical semantics in either pipeline.

## Preconditions

- [ ] `helm template` / `helm diff` shows only the intended selector and tag.
- [ ] Idle color `Ready`, correct tag, no `CrashLoopBackOff`.
- [ ] Doppler config for the environment synced (no stale env).
- [ ] Smoke test passed against the idle color.
- [ ] The flip commit is the one that will be synced (no out-of-band edits).
- [ ] Someone watching the error rate for the length of the verification window.
