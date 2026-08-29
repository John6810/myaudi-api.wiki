# Home Assistant Integration

A thin-client integration: Home Assistant never talks to Audi — it talks to **myaudi-api**, which owns all the auth, caching, and rate-limit budget. This keeps the ~6 req/h Audi budget under one roof and keeps the API `ClusterIP`-internal (HA reaches it cluster-side).

## Architecture

```
Home Assistant ──X-API-Key──▶ myaudi-api ──device-code + refresh──▶ Audi/CARIAD
   (polls /brief + /status)      (4h cache, watcher)
myaudi-api watcher ──webhook──▶ HA  (instant push on state change)
```

- HA polls `/brief` (and `/status` for the access object) every 5 min — served from the API's **4 h cache**, so it never costs an Audi call.
- The API's background **watcher** (`AUDI_WATCH_INTERVAL=900`, 15 min) is the only thing that actually hits Audi, and it **pushes** changes to HA via webhook for real-time updates.

## Sensors

From `/brief`:

| Entity | Source |
|--------|--------|
| `sensor.audi_q4_verrouillage` | `locked` (legacy combined value) |
| `sensor.audi_q4_batterie` | `battery` (%) |
| `sensor.audi_q4_autonomie` | `range` (km) |
| `sensor.audi_q4_position` | `lat, lon` |
| `sensor.audi_q4_localisation` | template exposing `latitude`/`longitude` attributes for the **Map card** |

From `/status` (the structured `access` object, added by PR #49):

| Entity | Meaning |
|--------|---------|
| `binary_sensor.audi_q4_securisee` | `device_class: safety`, **on = problem** (not secure) |
| `sensor.audi_q4_ouvrants` | human summary of what's open (or "tout fermé") |
| `sensor.audi_q4_etat_acces` | `access.state` (locked / unlocked / open / unknown) |

## The "secure" sensor — a pragmatic computation

The API's strict `access.secure` is `true` only when the car is locked **and every glazing state is explicitly closed**. On the Q4 it's **always `null`**, because the car never reports `sunroof_open` (it has none / Audi doesn't expose it), and the strict rule can't confirm "all glazing closed".

So the binary sensor computes a **pragmatic** secure in HA instead: **not secure** if the car is `open`/`unlocked`, a window is open, or the sunroof is *explicitly* open — treating an *unknown* sunroof as "not open". Only genuinely unknown door/lock state marks it unavailable.

## Actions

`rest_command` entries call the API's action endpoints (VIN hardcoded, API key from HA `secrets.yaml`):

- `rest_command.audi_lock` / `audi_unlock`
- `rest_command.audi_climate_start` / `audi_climate_stop`

Lock/unlock require a valid `AUDI_SPIN` on the API side — see [[Lock-and-Unlock]].

## Real-time webhook

The API's watcher POSTs every state change to `http://home-assistant.home-assistant/api/webhook/myaudi-state` (cluster-internal). The `myaudi_state_webhook` automation refreshes the sensors instantly and raises a notification on lock-state changes. Two more automations alert (2-min debounced) when the car becomes **not secure** and clear it when secure again.

> HA returns **200 for unknown webhook ids** as an anti-probing measure — don't treat the status code as proof the automation fired; check the sensor refresh instead.

## Gotchas learned

- **`json_attributes` is rejected on a `rest` binary_sensor**, and that error fails setup for the **entire `rest` platform** (all sensors go down). Expose detail via plain sensors, not attributes.
- **Config lives in a ConfigMap** with `subPath` mounts → HA needs a **restart** to reload, and ArgoCD sync lags the git push by 1–3 min. Restart HA only *after* confirming the change is in the live ConfigMap.
- **`/status` carries `access`, `/brief` does not** — the secure sensor must poll `/status`.

## Prerequisite for NFC / iOS Shortcuts (issue #10)

The API is `ClusterIP`-only, so a phone can't reach it directly. The clean path is to route NFC/Shortcut actions **through Home Assistant** (already exposed at `home.neko-it.be`, and its iOS app integrates natively with Apple Shortcuts): `NFC tag → Shortcut → HA "Call Service" rest_command.audi_lock`. No new exposure, reuses the existing `rest_command`s.
