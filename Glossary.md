# Glossary

Acronyms and terms that recur throughout this codebase, the docs, and Audi's own communication. Alphabetical.

### `api_level`

Internal flag in this project (env var `AUDI_API_LEVEL`, integer 0 or 1) selecting which Audi backend the client targets. `1` is CARIAD (default, modern). `0` is legacy MBB. Some endpoints are only available on one of the two — see [[Audi-API-Quirks]].

### AZS

Audi Token Service. The authorization server proxy hosted under the CARIAD `bff.cariad.digital` domain at `/login/v1/audi`. Step 10 of the OAuth flow exchanges an IDK `id_token` for an AZS token, which is then used to call the Audi GraphQL endpoint that returns the vehicle list. See [`docs/oauth-flow.md` § Step 10](https://github.com/John6810/myaudi-api/blob/main/docs/oauth-flow.md).

### CARIAD

The software arm of Volkswagen Group. Owns the modern `bff.cariad.digital` backend used when `api_level=1`. The name appears in URLs and as a brand label; from the client's perspective it is just "the modern API".

### CARIAD bff

Backend-for-Frontend. The CARIAD-side façade endpoints (`emea.bff.cariad.digital` for EU, `na.bff.cariad.digital` for US) used by the myAudi mobile app and by this client.

### `fal-` URLs

Front-end Application Layer hosts. Derived from `mal-*` host names by replacing the prefix; used for some legacy MBB endpoint calls after a successful home-region lookup. See `audi_connect/endpoints.py` § `_fill`.

### FastAPI

The Python web framework used for `server.py`. Async-native, OpenAPI-generating, Pydantic-friendly. Not exposed as such in the API contract — clients only see standard HTTP.

### GraphQL endpoint (Audi)

`https://app-api.live-my.audi.com/vgql/v1/graphql` (EU) or `https://app-api.my.aoa.audi.com/vgql/v1/graphql` (US). Used **only** to fetch the vehicle list (VINs and basic metadata). Authenticated with the AZS token.

### IDK

Volkswagen Group **ID**entity **K**it. The central OIDC server (`identity.vwgroup.io`) where the user's email + password are validated. Step 9 of the OAuth flow exchanges the IDK authorization code for an IDK bearer token.

### `mal-` URLs

**M**obile **A**pplication **L**ayer hosts. The legacy MBB / VW Group endpoints live under `mal-*.prd.*.vwg-connect.com`. The exact host (`mal-1a`, `mal-3a`, etc.) depends on the home region returned by the per-VIN home-region lookup.

### MBB

The legacy VW Group "Mobile Backend Box" stack. Reachable via dynamic `mal-*`/`fal-*` host names with `/fs-car/bs/...` paths. Used when `api_level=0` and for endpoints that never moved to CARIAD: lock/unlock (`/fs-car/bs/rlu/v1/...`), trip statistics, security-pin authorization.

### myAudi

The official Audi smartphone app for end users (account management, vehicle status, remote actions). Available on iOS and Android. This project emulates the **Android v4.31.0** version.

### OIDC

OpenID Connect. The authentication layer Audi/VW Group uses on top of OAuth2 — adds the `id_token` and the `/openid-configuration` discovery document. Step 3 of the OAuth flow fetches that document.

### PKCE

**P**roof **K**ey for **C**ode **E**xchange (RFC 7636). An OAuth2 extension that mitigates authorization-code interception in public clients (mobile apps). Steps 4 (generate `code_verifier` + `code_challenge`) and 9 (send `code_verifier` with the token request) implement it.

### Sealed-secret

A `kubernetes-sigs/sealed-secrets` resource. An encrypted form of a `Secret` that is safe to commit to a Git repo (only the controller in the cluster can decrypt). The `audi-credentials` secret is shipped this way in `argocd-apps`. See [`docs/deployment.md`](https://github.com/John6810/myaudi-api/blob/main/docs/deployment.md).

### `sc2:fal`

OAuth scope requested in steps 12-13 (the MBB token exchange and refresh). `sc2` is "scope 2" of the MBB authorization server; `fal` is the Front-end Application Layer marker. Not a public OAuth standard — VW Group internal naming.

### S-PIN

**S**ecurity **PIN**. A 4-digit code set by the user in the myAudi app, required for security-sensitive actions (lock/unlock). The client sends the SHA-512 hash of `pin_bytes + challenge_bytes` to the security-pin authorization endpoint. Configured here via `AUDI_SPIN`.

### SHA-512 (S-PIN hash)

The hash used by Audi's security-pin authentication. See `audi_connect/actions.py` § `_generate_security_pin_hash`.

### slowapi

Python rate-limiting library used by `server.py`. In-memory backend by default (no Redis), which is one of the reasons the deployment must stay single-replica.

### `vw_token`

Internal name in this codebase for the MBB access token obtained after step 13. Confusingly, the "VW" prefix coexists with `audi_token` (AZS) and `bearer_token` (IDK) — three separate token types referenced by their backend's name.

### VIN

**V**ehicle **I**dentification **N**umber. ISO 3779. 17 alphanumeric characters. Identifies a specific vehicle uniquely. Not a strict secret but should be treated carefully when shared in logs or screenshots.

### Watcher

The background polling loop in this project. Both the CLI (`python main.py watch`) and the API server (when `AUDI_WATCH_INTERVAL > 0`) use the same `audi_connect/watcher.py` module. Detects state changes and optionally posts to a webhook.

### X-App-Version / X-App-Name

HTTP headers spoofed on every request to convince the upstream we are the Android myAudi app: `X-App-Version: 4.31.0`, `X-App-Name: myAudi`. Defined as constants in `audi_connect/api.py`.

### X-QMAuth

A custom HTTP header carrying an HMAC-SHA256 signature over a 100-second timestamp window, computed with a secret extracted from the myAudi APK. Required on token-exchange calls (step 9 of the OAuth flow). The single most fragile element of the project's compatibility surface — see [[Reverse-Engineering-Notes]] § "What is fragile".
