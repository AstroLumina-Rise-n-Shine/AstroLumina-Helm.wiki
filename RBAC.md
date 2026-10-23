# RBAC

The chart can render the same human roles as `AstroLumina-Kubernetes`, behind a
single switch. It is off by default, so a release that does not opt in renders
exactly as before — no `Role`, no `RoleBinding`, no `ServiceAccount`.

```mermaid
flowchart LR
    V["rbac.enabled"] -->|false| N["no RBAC objects<br/>(byte-identical release)"]
    V -->|true| G["require groups.developers / groups.testers"]
    G --> R1["Role astrolumina-developer<br/>+ RoleBinding to the group"]
    G --> R2["Role astrolumina-tester<br/>+ RoleBinding to the group"]
    W["rbac.developerWrite"] -->|true| R1W["developer role gains<br/>create/update/patch/delete"]
    W -->|false| R1R["developer role stays read-only"]
```

## Values

| Key | Default | development | staging | production |
|---|---|---|---|---|
| `rbac.enabled` | `false` | `true` | `true` | **`false`** |
| `rbac.developerWrite` | `false` | `true` | `false` | (n/a) |
| `rbac.groups.developers` | `astrolumina:developers` | inherited | inherited | (n/a) |
| `rbac.groups.testers` | `astrolumina:testers` | inherited | inherited | (n/a) |

The group values are consumed with Helm's `required`, so enabling RBAC without
group names fails the render instead of producing a binding with an empty
subject.

```yaml
rbac:
  enabled: true
  developerWrite: false
  groups:
    developers: astrolumina:developers
    testers: astrolumina:testers
```

## Rendered roles

| Role | Namespace | Read | Write |
|---|---|---|---|
| `astrolumina-developer` | `.Values.namespace` | pods, `pods/log`, services, endpoints, configmaps, events, deployments, replicasets, HPA, NetworkPolicies | only when `developerWrite: true`: create/update/patch/delete on deployments, services, configmaps, HPA, NetworkPolicies |
| `astrolumina-tester` | `.Values.namespace` | pods, `pods/log`, services, endpoints, events, deployments, replicasets, HPA, NetworkPolicies | none, on every environment |

Both bindings target an OIDC **group**, never a user:

```yaml
subjects:
  - apiGroup: rbac.authorization.k8s.io
    kind: Group
    name: astrolumina:developers
```

## Permission matrix

`R` = `get`, `list`, `watch` · `W` = `create`, `update`, `patch`, `delete` ·
`PF` = `create` on `pods/portforward` · `—` = no access.

| Resource | dev developer | dev tester | stg developer | stg tester | production |
|---|---|---|---|---|---|
| `pods`, `services`, `endpoints`, `events` | R | R | R | R | — |
| `configmaps` | R + W | — | — | — | — |
| `pods/log` | R | R | R | R | — |
| `pods/portforward` | PF | PF | PF | PF | — |
| `deployments`, `replicasets` | R + W | R | R | R | — |
| `horizontalpodautoscalers` | R + W | R | R | R | — |
| `networkpolicies` | R + W | R | R | R | — |
| `secrets` | — | — | — | — | — |
| `pods/exec` | — | — | — | — | — |
| Cluster-scoped resources | — | — | — | — | — |

Deliberate omissions, identical to the plain manifests:

- **No Secrets**, read or write. Application config comes from the Doppler sync.
- **No `pods/exec`**, so a shell is never available through RBAC.
- **No pod deletion**, even for developers: a deleted pod cannot be recovered by
  its owner, and a restart is a rollout (`kubectl rollout restart` patches the
  Deployment, which the developer role may do in development).
- **No ClusterRole/ClusterRoleBinding**, so the roles cannot reach another
  namespace or cluster-scoped objects.
- **Production**: `rbac.enabled: false`, no binding. Do not flip it.

## Cluster prerequisite (OIDC)

The roles are inert until the API server authenticates users through OIDC and
maps group claims. That setup is not part of this chart:

| Requirement | Owner |
|---|---|
| IdP groups `astrolumina:developers`, `astrolumina:testers` and a `groups` claim | IdP admin |
| `--oidc-issuer-url`, `--oidc-client-id`, `--oidc-username-claim`, `--oidc-groups-claim`, `--oidc-groups-prefix` on the API server | **cluster-admin** |
| `kubectl oidc-login` (kubelogin) on the user's workstation | user |
| `kubectl` context and cluster CA | platform |

No static, long-lived token is issued. The `kubectl` client presents a
short-lived OIDC ID token; group membership changes take effect when a new token
is issued. The full flow, flags and kubeconfig example live in the Kustomize
wiki page `RBAC-and-Access` — the mechanism is identical because the group names
are identical.

## Verification

```bash
# Rendered roles per environment
helm template release ./charts/astrolumina -f charts/astrolumina/values-development.yaml \
  | grep -E "^kind: (Role|RoleBinding)" -A2

# Disabled means disabled
helm template release ./charts/astrolumina -f charts/astrolumina/values-production.yaml \
  | grep -c "kind: Role"        # expect 0

# Server-side check once applied
kubectl auth can-i --list -n astrolumina-development \
  --as=dev@example.com --as-group=astrolumina:developers

kubectl auth can-i create pods/exec -n astrolumina-development \
  --as=dev@example.com --as-group=astrolumina:developers    # must be "no"

kubectl auth can-i get pods -n astrolumina-production \
  --as=dev@example.com --as-group=astrolumina:developers    # must be "no"
```

## Things that go wrong

| Symptom | Cause |
|---|---|
| Render fails with `rbac.groups.developers is required` | `rbac.enabled=true` but the group map was overridden with empty values |
| Users authenticate but every request is `Forbidden` | `--oidc-groups-prefix` is set, so the group arrives as `oidc:astrolumina:developers` and matches no binding |
| A group has cluster-wide access | Someone added a ClusterRoleBinding outside this chart — audit, do not patch the chart |
| Production suddenly has a RoleBinding | `rbac.enabled` was flipped in `values-production.yaml`; revert and treat it as an incident |
