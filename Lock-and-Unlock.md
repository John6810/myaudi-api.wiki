# Lock & Unlock

Remote lock/unlock has **two backends**. `AUDI_API_LEVEL` selects which one `AudiVehicleActions.set_vehicle_lock()` uses.

## api_level 1 — CARIAD (default, required for Q4 e-tron)

```
POST https://emea.bff.cariad.digital/vehicle/v1/vehicles/{VIN}/access/lock
POST https://emea.bff.cariad.digital/vehicle/v1/vehicles/{VIN}/access/unlock
Authorization: Bearer <IDK access_token>     # same token as the climatisation call
Content-Type: application/json
Body: {"spin": "<plaintext S-PIN>"}
```

- **Plaintext S-PIN in the JSON body** — no hash, no rolesrights challenge, no separate security-token exchange.
- Uses the **IDK/CARIAD bearer token** (not the MBB/VW token).
- Success = **HTTP 200** with a CARIAD envelope carrying an async `requestID`. `?confirm=true` re-reads `selectivestatus` and checks the `access` domain.

This is the endpoint the **official myAudi app** uses. Reverse-engineered from [`tillsteinbach/CarConnectivity-connector-volkswagen`](https://github.com/tillsteinbach/CarConnectivity-connector-volkswagen) (same `emea.bff.cariad.digital/vehicle/v1` host as our working climatisation call).

### Pre-check the S-PIN without acting

```
POST https://emea.bff.cariad.digital/vehicle/v1/spin/verify
Body: {"spin": "1234"}     # → 204 No Content when valid
```

Handy to confirm a PIN before firing a real lock (a wrong PIN counts against the try budget — see below).

## api_level 0 — legacy MBB `rlu_v1`

The old flow: rolesrights `security-pin-auth-requested` challenge → **SHA-512 hashed** S-PIN → `x-securityToken` header → XML POST to `{homeRegion}/api/bs/rlu/v1/vehicles/{VIN}/lock`. Still used for non-CARIAD vehicles.

## Why the Q4 needs CARIAD

On a Q4 e-tron the **`rlu_v1` service is not provisioned**. The legacy flow returns **403 Forbidden** at the rolesrights step:

```
403 Forbidden
.../services/rlu_v1/operations/LOCK/security-pin-auth-requested
```

This is the "remote lock/unlock not available for Q4" symptom reported in issue #48 — it's the wrong *endpoint*, not a missing feature. Routing through CARIAD (`api_level=1`) fixes it. Confirmed live: lock → `200 confirmed`, car locked. Support appears to be **model-year 2025+** for the Cariad EVs.

## The S-PIN

The **S-PIN** is the 4-digit **security PIN** you set in the myAudi app for remote actions — *not* your login password, *not* the car's start PIN. Configure it as `AUDI_SPIN`.

⚠️ **Lockout**: a wrong S-PIN returns `spin_error`, and after enough wrong tries the PIN **locks**:

```json
{"errorType":"spin_error","remainingTries":0,"spinState":"LOCKED","spinLockedWaitingTime":1}
```

Once `spinState: LOCKED`, even the correct PIN fails until the lockout clears (~1 h). Resetting the S-PIN in the myAudi app also clears it. The classic trap is leaving the setup **placeholder `1234`** in `AUDI_SPIN` — it burns the try budget and locks the real PIN out. Use `spin/verify` (→ 204) to confirm before acting.

## Idempotency / retry policy

Only **idempotent** actions get the business-level retry (`lock`, `stop_climatisation`, `stop_preheater`). `unlock`, `start_climatisation`, `start_preheater` are **not** retried — a duplicate could re-fire notifications, extend a timer, or waste a call against the ~6 req/h budget. See [[FAQ]].
