# Reverse Engineering Notes

Historical and operational context for understanding how this project came to be — and how to keep it alive when Audi inevitably changes something upstream.

## 1. Origin

This project is descended from [audiconnect/audi_connect_ha](https://github.com/audiconnect/audi_connect_ha/), a Home Assistant integration for myAudi. The original work — the OAuth flow, the X-QMAuth handling, the URL conventions — was done by that community and validated against the **myAudi Android app v4.31.0**. We took the auth/HTTP layer, ported it to a standalone async Python codebase, added a FastAPI wrapper, and hardened it for homelab use over a multi-PR session in 2025–2026.

The `User-Agent` header `Android/4.31.0 (Build 800341641.root project 'myaudi_android'.ext.buildTime) Android/13` and `X-App-Version: 4.31.0` are sent on every request to convince the upstream we are that exact app version.

## 1b. July 2026 — the attestation break (device-code migration)

The password flow described throughout this page is now **EU-historical**. In July 2026 Audi began enforcing **Play Integrity attestation** on the EU code-exchange step, which a third-party client can't satisfy — the token exchange returns `400 {"error":"invalid assertion headers"}`. The fix was to port the **device-code flow (RFC 8628)** for EU, which never touches that exchange (and sends **no X-QMAuth**). US/CA/CN still use the password flow. The `X-QMAuth` secret, the 13-step structure, and steps 5-7 HTML scraping below therefore apply **only to the password path** now. Full detail: [[Authentication-Device-Code-Flow]].

## 1c. CARIAD lock/unlock discovery

Remote lock/unlock was moved off the legacy MBB `rlu_v1` service (which 403s on Cariad EVs like the Q4) onto the CARIAD **`/vehicle/v1/vehicles/{vin}/access/{lock|unlock}`** endpoint — plaintext S-PIN in the JSON body, IDK bearer token, no rolesrights challenge, no SHA-512 hash. Reverse-engineered from [`tillsteinbach/CarConnectivity-connector-volkswagen`](https://github.com/tillsteinbach/CarConnectivity-connector-volkswagen), whose VW-brand path structure transfers 1:1 to Audi (same `emea.bff.cariad.digital/vehicle/v1` host). See [[Lock-and-Unlock]].

## 2. What was extracted from the APK

- **`X-QMAuth` HMAC secret** — a 32-byte array hard-coded in `audi_connect/oauth.py` as `xqmauth_secret`. Used to sign the timestamp on the `POST {token_endpoint}` of step 9 (see [`docs/oauth-flow.md`](https://github.com/John6810/myaudi-api/blob/main/docs/oauth-flow.md)). Stored as a list of `int` and `256 - n` literals to encode signed bytes — that's a Python idiom for the two's-complement bytes the JVM stores them as.
- **IDK client ID** — `09b6cbec-cd19-4589-82fd-363dfa8c24da@apps_vw-dilab_com`, the fallback if the per-country market config doesn't override it via `idkClientIDAndroidLive`.
- **MBB device fingerprint** — `client_name: "SM-A405FN"` (Samsung Galaxy A40), `platform: "google"`, `appId: "de.myaudi.mobile.assistant"`. Sent verbatim during step 11 to register the client.
- **Endpoint base URLs** — CARIAD (`emea.bff.cariad.digital` / `na.bff.cariad.digital`), MBB (`mbboauth-1d.prd.ece.vwg-connect.com`), VW Group identity (`identity.vwgroup.io`). All grepable from `audi_connect/oauth.py` and `audi_connect/endpoints.py`.

## 3. What is fragile

- **HTML scraping at login** — steps 5-7 of the OAuth flow scrape hidden inputs from the login page and extract a JS-embedded `hmac` value with a regex. Audi can rewrite the login UI any time; when they do, `BeautifulSoup` will either crash on a missing input or silently submit the wrong fields. Regression signal: every login flow fails at the email or password POST.
- **`X-QMAuth` secret rotation** — the secret has been stable across multiple v4.31.x releases, but Audi can rotate it in any future major version of the app. When that happens, every reverse-engineered client breaks at step 9 simultaneously. There is no workaround except extracting the new secret from a fresh APK.
- **Captcha / MFA insertion** — Audi may insert an interactive challenge after detecting suspicious behaviour. There is no programmable bypass; the user has to log in via the official app once to clear it.
- **`refresh_token` invalidation** — changing the password in the myAudi app, or revoking sessions from its "active sessions" list, immediately invalidates every cached `refresh_token`. Symptoms surface as `audi_auth_refresh_total{result="refresh_failure"}` in Prometheus and a fallback to full login (cf [`docs/auth-lifecycle.md`](https://github.com/John6810/myaudi-api/blob/main/docs/auth-lifecycle.md)).

## 4. What stays stable (in our experience)

- **Endpoint paths under CARIAD** (`/vehicle/v1/vehicles/{vin}/selectivestatus`, `/parkingposition`, `/climatisation/...`, `/auxiliaryheating/...`) have been stable across the project's lifetime. Audi versions the path itself (`v1`).
- **Response payload shapes** — `selectivestatus` is a deeply nested dict whose top-level domains (`access`, `charging`, `climatisation`, `fuelStatus`, `measurements`, `vehicleHealthInspection`, etc.) have been stable. Field renames within a domain do happen but rarely break the whole response.
- **OAuth grant types and the 13-step structure** — steps 1, 4, 8, 9, 10, 11, 12, 13 (config, PKCE, redirect chain, code-for-token, AZS, MBB register, MBB token, immediate refresh) have been the same shape for as long as the project has been forked. Steps 5-7 (login UI) are the volatile ones.

## 5. How to update when something breaks

1. **Get a fresh APK** of the myAudi Android app. APKMirror or APKPure are the usual mirrors. **Do not commit the APK to this repo.**
2. **Decompile**. `apktool d myaudi.apk` for the manifest and resources, `jadx myaudi.apk -d out/` for Java/Kotlin sources.
3. **Diff against `audi_connect/oauth.py`**. The X-QMAuth secret is typically inside an obfuscated class with a static byte-array initializer; search for `Mac.getInstance("HmacSHA256")` to find the surrounding code. The endpoint base URLs are usually in resource strings (`res/values/strings.xml`).
4. **Patch `oauth.py`** with the new secret / URLs / form fields. Keep the diff minimal — bumping a single byte-array literal is enough most of the time.
5. **Test against a real account.** Unit tests cover the helpers but not the end-to-end flow (no network in CI, see [`docs/development.md`](https://github.com/John6810/myaudi-api/blob/main/docs/development.md)). Run `python main.py status` from a clean cache and confirm vehicle data comes back.
6. **Never commit secrets.** The X-QMAuth byte array is the only secret-shaped value that legitimately ships in source. Credentials, tokens, S-PIN, and APK files stay out.

## 6. Legal note

This is a personal homelab project for **interoperability with my own Audi vehicle**. It is not affiliated with, endorsed by, or sponsored by Audi AG, Volkswagen Group, or CARIAD. Use of the Audi Connect APIs is subject to Audi AG's terms of service, which the user is responsible for reviewing.

The X-QMAuth secret literal in this codebase is the minimum required to authenticate as the Android app from the user's own device — it is not redistributed in any form that would help bypass Audi's authentication system maliciously, and the project does not redistribute the APK itself or any other extracted asset beyond the secret's byte-array.
