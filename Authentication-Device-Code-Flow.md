# Authentication — Device-Code Flow (EU)

Since **July 2026**, EU accounts authenticate with the OAuth 2.0 **Device Authorization Grant (RFC 8628)** instead of the old email/password flow. This page explains why, how it works, and what changes operationally. US/CA/CN keep the password flow.

## Why it changed

Audi/CARIAD began enforcing **Play Integrity attestation** on the EU password/code-exchange step. The old flow's token exchange (`POST {token_endpoint}` with the authorization code) now returns:

```
400 {"error":"invalid assertion headers"}
```

surfaced in the client as `KeyError: 'access_token'` (see [[Troubleshooting]]). A third-party client can't produce a valid Play Integrity attestation, so the password path is dead on EU. The **device-code grant does not hit that exchange**, so it sidesteps the attestation entirely. This mirrors upstream [audi_connect_ha#772 / #777](https://github.com/audiconnect/audi_connect_ha/issues/772).

## Region gating

`uses_device_code(country)` in `audi_connect/oauth.py` selects the path:

| Region | Flow |
|--------|------|
| Europe (DE, FR, BE, …) | **device-code** (RFC 8628) |
| US, CA, CN | password (legacy, still works) |

The rule is an inverse allowlist: everything **except** `{US, CA, CN}` uses device-code.

## The flow

`AudiOAuth` splits into two region-gated front halves that converge on a shared tail:

1. **`_fetch_login_config()`** — market config + OpenID discovery (shared).
2. **Front half (EU) — `login_device_code()`**:
   - `POST {device_authorization_endpoint}` (default `https://identity.vwgroup.io/oidc/v1/device_authorization`) with `client_id` + scope `openid mbb profile badge cars dealers vin`. **No X-QMAuth, no attestation.**
   - Response carries `device_code`, `user_code`, `verification_uri`, `verification_uri_complete`, `interval`, `expires_in`.
   - The user opens the verification URL, signs in, and approves (one time).
   - `_poll_device_token()` polls `{token_endpoint}` with `grant_type=urn:ietf:params:oauth:grant-type:device_code` until an `access_token` comes back — honouring `authorization_pending` (keep polling), `slow_down` (back off), and `expires_in` (timeout).
3. **`_finalize_session()`** — AZS (Audi) token via id_token grant, then MBB client registration + MBB token (shared tail, identical for both paths).

The `scope` keeps `mbb` because the legacy MBB endpoints (trip stats, some climate) still need it.

## The one-time approval

The first EU login is **interactive** — it prints/logs a URL:

```
https://identity.vwgroup.io/oidc/device/audi?user_code=XXXX-XXXX
```

Open it, sign in with your Audi account, approve. You have `expires_in` (~300 s) to do it.

- **CLI**: `_print_device_verification()` in `main.py` prints the prompt.
- **Server**: `server.py` logs it at **WARNING** (grep for `approval REQUIRED`).

After approval, the **refresh token is persisted** (`~/.audi_connect_tokens.json`) and every later session refreshes non-interactively. You only re-approve if the refresh token dies (password change, session revoked, or the token file is lost/older than 30 days). See [[Kubernetes-Deployment]] for surviving pod restarts.

## Verifying it works

```bash
python main.py status --brief    # first EU run prints the approval URL, then polls
```

On the server, tail the logs for the approval URL, approve, then watch for `Authenticated — N vehicle(s)`.

## Related follow-ups

Two robustness fixes landed after the initial port:
- **Refresh-on-restore** (#54): a restored session whose short-lived AZS token already died now force-refreshes instead of demanding a new device-code approval.
- **Periodic refresh** (#55): the server's 45-min refresh was silently never firing (a freshness-gate/interval mismatch); it now forces the refresh so tokens don't die at the 1 h mark.

See [[Troubleshooting]] and [[Reverse-Engineering-Notes]] for the gory details.
