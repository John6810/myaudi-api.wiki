# Kubernetes Deployment

How myaudi-api runs in the homelab cluster (GitOps via ArgoCD, `argocd-apps/apps/myaudi-api/`). Manifests: `deployment.yaml`, `service.yaml`, `pvc.yaml`.

## Topology

- **Namespace**: `myaudi-api`. **Replicas: 1** (`strategy: Recreate`). The in-process cache, slowapi limiter, watcher, and token store all assume a single replica — **do not scale beyond 1** without redesigning persistence.
- **Service**: `ClusterIP` only — **no IngressRoute**. The API is reachable only inside the cluster (Home Assistant calls it cluster-side). This is a deliberate security posture; see [[FAQ]].
- **Image**: `ghcr.io/john6810/myaudi-api:<sha>`, bumped by CI on every push to `main`, synced by ArgoCD.

## Token persistence (PVC) — the "approve once" guarantee

The EU device-code flow persists a **refresh token** in `~/.audi_connect_tokens.json`. Without a volume that survives restarts, every pod restart would demand a new manual approval. So:

- A **100 Mi PVC** (`myaudi-api-tokens`, `csi-rawfile-default`) is mounted at `/data`.
- `HOME=/data` so `Path.home()` resolves the token file onto the volume.
- `securityContext: { fsGroup: 1000 }` so the non-root container (UID 1000) can write it.

Result: approve once at first boot; every later restart restores + refreshes silently. The token store keeps the file for **30 days** (not 1 h) precisely so a restart after downtime doesn't force re-approval.

### Node pinning caveat

`csi-rawfile` volumes are **node-local**, and on this cluster the pool on **kame02 reports 0 capacity** (the PVC stays `Pending` if scheduled there). The deployment pins the pod with `nodeSelector: kubernetes.io/hostname: kame01` so it follows its volume. (Fixing kame02's rawfile pool is an open infra to-do.)

## Non-blocking startup + readiness

The initial login runs as a **background task** (via `ensure_auth`, lock-safe against the watcher), so a device-code approval that takes minutes can't freeze the ASGI app and trip probes:

- **`readinessProbe` → `/ready`**: returns 503 until authenticated, so traffic is held back while an approval is pending.
- **`livenessProbe` → `/health`**: always 200 if the process is alive — the pod is *not* killed while waiting for approval.

On first boot after a deploy, grab the approval URL from the logs:

```bash
kubectl -n myaudi-api logs -l app=myaudi-api | grep -i approval
```

## Secrets

`AUDI_*` come from the `audi-credentials` Secret (`envFrom.secretRef`). Keys: `AUDI_USERNAME`, `AUDI_PASSWORD`, `AUDI_COUNTRY`, `AUDI_SPIN`, `AUDI_API_LEVEL`, `AUDI_API_KEY`.

- `AUDI_API_KEY` gates every endpoint except `/health`, `/ready`, `/metrics` (fail-closed 503 if unset).
- `AUDI_SPIN` must be the **real myAudi security PIN**, not the setup placeholder `1234` (which locks the PIN out — see [[Lock-and-Unlock]]).
- The Secret is currently applied **out of GitOps** (not in the repo). Reproducible-secret management (Sealed-Secrets / SOPS) is an open hardening item.

## Deploy env vars (non-secret)

Set in the deployment `env`:

- `HOME=/data` (token persistence, above)
- `AUDI_WATCH_INTERVAL=900` — watcher poll interval (min 15 min for the Audi budget)
- `AUDI_WEBHOOK_URL=http://home-assistant.home-assistant/api/webhook/myaudi-state` — real-time push to HA

## Forcing a sync

ArgoCD auto-syncs, but polls every ~3 min, so several rapid image bumps can leave it briefly behind. To nudge:

```bash
kubectl -n argocd annotate app myaudi-api argocd.argoproj.io/refresh=hard --overwrite
```
