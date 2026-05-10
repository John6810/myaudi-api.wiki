# Troubleshooting

Format: **symptom** → likely cause → resolution.

## `429 Too Many Requests` from Audi

**Likely cause**: you exceeded the ~6 req/h Audi rate budget. Possible offenders: a watch interval below 15 min, two instances polling the same account, or the official myAudi app polling concurrently while you're hammering the API.

**Resolution**: stop all clients for ~1 hour. Verify `AUDI_WATCH_INTERVAL` (env or `--interval` flag) is at least 900. Confirm no other instance shares the same `AUDI_USERNAME`. Once the lockout window clears, restart with conservative defaults.

## `401 Unauthorized` on REST endpoints

**Likely cause**: the `X-API-Key` header is missing or doesn't match the server's `AUDI_API_KEY`.

**Resolution**: pass the header on every protected call: `curl -H "X-API-Key: $AUDI_API_KEY" http://localhost:8000/brief`. The unauth body is `{"detail": "Invalid or missing X-API-Key"}`.

## REST endpoints return `503 API key not configured on server`

**Likely cause**: `AUDI_API_KEY` is not set in the server's environment. The fail-closed behaviour was introduced in PR #22 to prevent an accidentally open API on a misconfigured deploy.

**Resolution**: add `AUDI_API_KEY=...` to the `.env` (or to the K8s sealed-secret), then restart the server. Generate a value with `python -c "import secrets; print(secrets.token_urlsafe(32))"`.

## `403 Forbidden` on trip data for Q4 e-tron

**Likely cause**: the legacy MBB trip endpoint is disabled by Audi for some EV chassis (Q4 e-tron is the known case). This is upstream behaviour, not a bug in the client.

**Resolution**: nothing to fix locally — the codebase already handles the 403 gracefully and returns the rest of the dashboard without trip stats. See [[Audi-API-Quirks]] for the running list.

## `refresh_failure` count rising in Prometheus

**Likely cause**: the MBB or IDK refresh tokens are being rejected. Most often: the password was changed in the myAudi app, or a session was revoked from the app's "active sessions" list.

**Resolution**: delete the local token cache and re-login.

```bash
rm -f ~/.audi_connect_tokens.json
python main.py status   # forces a full login
```

For the K8s deployment, exec into the pod and remove the file from the container's home, or just bounce the pod after rotating credentials.

## OAuth flow fails with `BeautifulSoup` parse error or `KeyError` on a hidden input

**Likely cause**: Audi changed the structure of one of the login HTML pages (most commonly the email or password form). Rare but it does happen.

**Resolution**: open a GitHub issue with the offending HTML excerpt (redact your email, hidden CSRF tokens, etc.). Patching `oauth.py` requires testing against a real account — see [[Reverse-Engineering-Notes]] for the workflow.

## Captcha or MFA challenge stalls login

**Likely cause**: Audi inserted an interactive challenge after detecting suspicious login behaviour (rapid retries, unusual IP, new region). There is no programmable bypass.

**Resolution**: log in once via the official myAudi mobile app from the same network. After completing the challenge there, the API client login should resume working. If the challenge sticks, slow down — repeated machine-style logins make it worse.

## Token cache permission error on Linux

**Likely cause**: `~/.audi_connect_tokens.json` exists but is not mode `0o600`, and a security-conscious tool (auditd, lockfile lint) flags it.

**Resolution**:

```bash
chmod 600 ~/.audi_connect_tokens.json
```

`TokenStore.save()` sets the mode itself, but a cache written before this behaviour shipped, or copied across machines, may have looser perms.

## K8s pod stuck `Pending` on `/ready`

**Likely cause**: the first OAuth login takes 30–60 seconds, during which `/ready` returns 503. Without a generous `startupProbe`, the kubelet kills the pod before login completes.

**Resolution**: ensure the deployment has `startupProbe` with `failureThreshold: 12` (~2 min budget) on `/health`, plus `readinessProbe` on `/ready`. Manifest sketch in [`docs/deployment.md` § Probes](https://github.com/John6810/myaudi-api/blob/main/docs/deployment.md#probes--status-pending). If the probes aren't wired in `argocd-apps` yet, this is expected — see [[Roadmap]].

## All requests return 500 with `Cannot connect to Audi Connect`

**Likely cause**: `AudiClient.ensure_auth()` cannot complete. Either the network is down, Audi is degraded, or the credentials in the env are wrong.

**Resolution**: check `/health` — `authenticated: false` confirms the auth side. Tail the server logs (lines starting `[ERROR] Authentication failed:`) to find the underlying exception. Most common: typo in `AUDI_PASSWORD`, expired password, or `AUDI_COUNTRY` not in Audi's market list.

## Watch mode silently misses state changes

**Likely cause**: `diff_states()` ignores some keys by design (`vehicle`, `maps`) — the watch loop reports differences only on functional fields. If you expected an entry every poll regardless of change, that's not how it works.

**Resolution**: this is intended — only state transitions are reported. To verify the watcher is alive, watch for `[INFO] Background watcher started` at server boot, then `Tokens refreshed (no full re-login)` every 45 min in the server logs.

## Climate command sent but `?confirm=true` returns `pending` not `confirmed`

**Likely cause**: the action was sent but Audi hasn't reflected the new state in the next status fetch within the 5-second confirm window. Climate updates can take 10–30s upstream.

**Resolution**: re-fetch the status manually after a minute (`GET /status`) — the cache is invalidated after every action, so the next read sees fresh data. The `pending` status is informational, not a failure.
