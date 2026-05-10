# FAQ

Recurring questions about design choices and defaults. Each answer is short — for the full reasoning, follow the link to `docs/`.

## Why is the server single-replica?

Four pieces of in-process state cannot be split safely: the 4-hour vehicle data cache, the slowapi rate limiter (in-memory backend), the background watcher loop, and the filesystem token store. Two replicas would hit Audi independently and trip the ~6 req/h budget, plus race on the same `~/.audi_connect_tokens.json` if mounted on a shared volume. The constraint is documented in headers of `server.py` and `audi_connect/token_store.py`. See [`docs/architecture.md` § Design constraints](https://github.com/John6810/myaudi-api/blob/main/docs/architecture.md#design-constraints).

## Why is the cache TTL 4 hours by default?

Audi's API is rate-limited to roughly 6 requests per hour per account. A 4-hour cache means at most one full vehicle status fetch every 4h from idle clients, leaving headroom for explicit `?force=true` calls and on-demand actions. Lowering it without understanding the math (e.g. via a higher `AUDI_CACHE_TTL` env var) trades freshness for lockout risk. The default lives in `server.py` (`DATA_CACHE_TTL`).

## Why is the minimum watch interval 15 minutes?

Same reason. The CLI `python main.py watch --interval N` and the API server's `AUDI_WATCH_INTERVAL` both clamp at 900 seconds (15 min). At 15 min the watcher fires 4 times per hour, each call costing 3 upstream requests (status + position + trips), totalling ~12 req/h — already over budget. The clamp is conservative; in practice 30+ min is safer if you're not actively driving.

## What happens if I exceed Audi's rate limit?

Audi returns `429 Too Many Requests` and may temporarily lock the account. If the lockout is wide enough, even the official myAudi mobile app fails to log in until the window resets (~1h typically). Symptoms: every request returns 429 or every login flow fails at the IDK stage. See [[Troubleshooting]].

## Can I use this without a S-PIN?

Yes for read endpoints (status, position, vehicles, brief). No for `lock`, `unlock`, and any other action requiring the security-pin authentication step. If `AUDI_SPIN` is unset, those routes return `400 SpinRequiredError` from the underlying `AudiVehicleActions` call. Climate and heater do not require the S-PIN.

## Does this work with all Audi models?

It works with every model the myAudi app supports, with quirks per model. EVs (Q4 e-tron, e-tron GT) often hit `403` on the legacy MBB trip endpoint — handled gracefully. ICE models that are old enough may need `AUDI_API_LEVEL=0` (legacy MBB) instead of the default `1` (CARIAD). See [[Audi-API-Quirks]] for the running list.

## Can I run this on Windows / WSL?

Yes. The CLI runs on native Windows and WSL2. The token store skips the `chmod 600` on Windows (the file mode bits don't map cleanly), so the cache file is readable by any process running as the same user — acceptable for a single-user dev box but not for shared machines. The Dockerfile assumes a Linux runtime.

## Why two API levels (api_level=0 vs api_level=1)?

Audi runs two backends in parallel. `api_level=1` (CARIAD, default) is the modern stack used by recent myAudi app versions. `api_level=0` (legacy MBB / VW Group) is older, with broader model coverage and historically more endpoints (trip data, lock/unlock on some chassis). The codebase keeps both because no single one covers every model on its own. See [`docs/architecture.md`](https://github.com/John6810/myaudi-api/blob/main/docs/architecture.md).

## Why is the OAuth flow 13 steps and not just OAuth2 standard?

Because Audi piles three things on top of standard OAuth2: PKCE (steps 4-9), an HMAC `X-QMAuth` header on token exchanges (step 9), and three separate token domains (IDK, AZS, MBB) that each need their own exchange. The myAudi mobile app does exactly the same dance; we mirror it. Full breakdown in [`docs/oauth-flow.md`](https://github.com/John6810/myaudi-api/blob/main/docs/oauth-flow.md).

## Is the X-QMAuth secret going to break one day?

Probably yes, eventually. The secret is a 32-byte array extracted from the myAudi Android APK v4.31.0. Audi can rotate it in any future release of the app, at which point every reverse-engineered client (including this one) breaks until the new secret is extracted from a fresh APK. There is no signal in advance. See [[Reverse-Engineering-Notes]] for the recovery process.

## Can I share my deployment with multiple users / households?

No, not with this codebase. The single-replica design and the in-memory token state assume one Audi account per process. Running multiple accounts would need a multi-tenant rework — out of scope (cf [[Roadmap]]). For two households, run two instances on different ports with different `AUDI_*` env vars.

## Will lock/unlock retries double-fire?

No, because of the idempotent-only retry policy from PR #23. `unlock`, `start_climatisation`, and `start_preheater` are NOT retried at the metier layer — a network failure surfaces immediately as 500 instead of risking a duplicate action. `lock`, `stop_climatisation`, and `stop_preheater` keep their retries because they are idempotent (locking a locked car is a no-op; same for stopping). The transport layer (`audi_connect/api.py`) still retries 3× on transport-only errors — accepted residual risk for a homelab. See [`docs/architecture.md`](https://github.com/John6810/myaudi-api/blob/main/docs/architecture.md).
