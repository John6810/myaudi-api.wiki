# Roadmap

State of the project as of the wiki's first publication.

## Done in the recent hardening session

18 PRs landed between #15 and #32, transforming the project from a working-but-rough client into something operable on a homelab Kubernetes cluster:

- **CI** gated behind pytest, PR builds (no GHCR push), Trivy step removed after the version pin broke (#20, #21).
- **REST API authentication** via `X-API-Key` (#22), interactive setup uses `getpass` (#22).
- **Idempotent-only retry policy** on writes (#23): `lock`, `stop_climatisation`, `stop_preheater` retry; `unlock`, `start_climatisation`, `start_preheater` do not.
- **Defence-in-depth logging**: `RedactingFilter` for tokens/OAuth/emails, optional HMAC-SHA256 webhook signing (#24).
- **Cleanup, perf, correctness**: dead code removal, O(1) indexed `get_field`/`get_state`, `_confirm_action` lock, dropped `obj_parser` (#25).
- **Observability** stack: `/metrics` (Prometheus), `/ready`, `X-Request-ID` middleware, single-replica banners, multi-stage Dockerfile with HEALTHCHECK (#26).
- **Architectural refactor**: `endpoints.py` extraction, frozen `OAuthState` dataclass, `api.py` → `server.py` rename (#27).
- **Dependency refresh**: certifi, python-dotenv, beautifulsoup4, uvicorn, **tenacity 8 → 9** (#15-19, #17).
- **Docs**: README/CLAUDE/CONTRIBUTING sync, CHANGELOG, SECURITY, `.env.example` template, `docs/` technical reference with Mermaid diagrams, this wiki (#28-30, #32).
- **`refresh_tokens()` wired** into `AudiClient.ensure_auth()` for ~70% fewer upstream calls per refresh window (#31).

Full per-PR record in [`CHANGELOG.md`](https://github.com/John6810/myaudi-api/blob/main/CHANGELOG.md).

## Active follow-ups

Roughly ordered by value × ease.

### Cluster-side (blocked: cluster currently off)

- **`argocd-apps` PR** — wire `livenessProbe`/`readinessProbe`/`startupProbe` on the deployment, add the `ServiceMonitor` for kube-prometheus-stack, ensure the Service port is named `http`. Sketch in [`docs/deployment.md`](https://github.com/John6810/myaudi-api/blob/main/docs/deployment.md). Without this, `/ready` and `/metrics` exist in the image but the cluster doesn't use them.
- **`AUDI_API_KEY` propagation** to all consumers (n8n, Home Assistant, Jordan-bot) once the cluster is back up. Without it, those clients get `401` post-deploy.

### Code

- **VIN redaction in `RedactingFilter`** — VINs aren't currently masked in logs. They are not strict secrets but they uniquely identify a vehicle. Decision pending: redact (defence in depth) or leave (debuggability).
- **Trivy re-wiring** with a real action version (e.g. `aquasecurity/trivy-action@0.24.0`). Removed in PR #21 because the version I pinned didn't exist; needs a working version pin and report-only mode (don't fail the build on findings yet).
- **Property proxies cleanup** on `AudiAuth` — `vw_token`, `audi_token`, `mbb_oauth_token`, `xclient_id` are kept as backwards-compat read-only proxies pointing at `_state` after PR #27. Remove them once it's confirmed no external reader depends on them.

### CI

- **GitHub Actions Node 24 bump** before the deadline (June 2026). Affected: `actions/checkout`, `actions/setup-python`, `docker/login-action`, `docker/metadata-action`, `docker/build-push-action`. Single-commit upgrade once the new versions are released.
- **`paths-ignore` for docs-only PRs** — currently the `build` job runs even on PRs that only touch `.md` files. Adding `paths-ignore: ['**/*.md', 'docs/**']` to the workflow would skip the redundant build. Minor optimisation.

## Known limitations (deliberate, not bugs)

- **Single-replica only** — see [`docs/architecture.md` § Design constraints](https://github.com/John6810/myaudi-api/blob/main/docs/architecture.md#design-constraints) and [[FAQ]] § "Why is the server single-replica?".
- **No auth between cluster components** — `X-API-Key` is the only auth layer on the REST API. Inside the cluster, nothing prevents a compromised n8n pod from calling `/{vin}/unlock`. Acceptable for a homelab; would need mTLS or a service mesh for stricter contexts.
- **Lock/unlock idempotence is imperfect** — the transport-layer retry (3 attempts on transport-only errors in `audi_connect/api.py`) is still active for non-idempotent actions. The metier-layer retry was removed in PR #23 to cap the worst case at 3 sends instead of 9. A fully write-once design would need a `retry_safe=False` flag at the transport layer; out of scope.

## Out of scope

- **Multi-tenant / multi-account.** This codebase assumes one Audi account per process. Two households → two instances on different ports.
- **Cluster Redis backend** for the cache and slowapi limiter. The single-replica design is deliberate; if HA becomes necessary, the right move is a fork rather than retrofitting.
- **Universal model coverage.** Audi has dozens of chassis with subtle differences in which endpoints respond. We accept "best-effort with quirks" rather than maintaining an exhaustive compat matrix. New quirks discovered → [[Audi-API-Quirks]].
