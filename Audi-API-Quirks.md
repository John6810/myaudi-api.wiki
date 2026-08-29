# Audi API Quirks

Model-, region-, or backend-specific behaviours that are easier to remember in one place than to re-discover from the code each time. Only items confirmed by the codebase or by direct observation are listed — see the open section at the bottom for everything else.

## By model

### Q4 e-tron — `403 Forbidden` on legacy MBB trip endpoint

The `/api/bs/tripstatistics/v1/.../tripdata/{kind}` endpoint (legacy MBB, used by `AudiVehicleClient.get_tripdata`) returns `403` on Q4 e-tron. Audi disabled this endpoint for parts of the EV chassis fleet. The codebase swallows the 403 inside `AudiVehicle._fetch_trip()` (caught and logged at DEBUG, doesn't break the rest of `update()`), so the dashboard still renders without `trip_short`/`trip_long`. Documented in `CLAUDE.md` § Important notes.

### Q4 e-tron — remote lock/unlock only via CARIAD, not `rlu_v1`

The legacy MBB **`rlu_v1`** lock service isn't provisioned on the Q4 — its rolesrights step returns `403 Forbidden`, which looks like "remote lock unavailable on Q4". It isn't: the Q4 uses the modern **CARIAD `/vehicle/v1/vehicles/{vin}/access/{lock|unlock}`** endpoint (plaintext S-PIN in the JSON body, IDK bearer token), the same one the official app uses. Set `AUDI_API_LEVEL=1`. Confirmed working live. Appears to require **model-year 2025+**. Full detail in [[Lock-and-Unlock]].

### Q4 e-tron — `access.secure` is always `null`

The car never reports `sunroof_open` (no sunroof / not exposed), and the strict `secure` computation requires *every* glazing state to be explicitly closed — so `access.secure` stays `null` even when the car is fully locked with all windows closed. Consumers that want a usable "secure" signal should compute a pragmatic one (locked + no open windows + sunroof not *explicitly* open), as the Home Assistant integration does. See [[Home-Assistant-Integration]].

## By region

### EU vs US backend URLs

Selected automatically based on `AUDI_COUNTRY`:

| Country | CARIAD base URL | GraphQL vehicle list |
|---|---|---|
| `US` | `https://na.bff.cariad.digital` | `https://app-api.my.aoa.audi.com/vgql/v1/graphql` |
| anything else | `https://emea.bff.cariad.digital` | `https://app-api.live-my.audi.com/vgql/v1/graphql` |

Logic lives in `audi_connect/endpoints.py` (CARIAD URL builder) and `audi_connect/client.py` (`get_vehicle_list`). If you live in a country not on the official myAudi market list, step 1 of the OAuth flow rejects with `CountryNotSupportedError`.

## By API level

### `api_level=1` (CARIAD, default)

Modern stack used by recent myAudi app versions. Covers selectivestatus, parking position, climatisation start/stop, auxiliaryheating start/stop. Trip data is generally absent on this stack (handled by the legacy fallback below).

### `api_level=0` (legacy MBB / VW Group)

Older stack reachable via dynamic home-region URLs (`mal-*.prd.*.vwg-connect.com`, with `fal-*` for some lookups). Covers `/fs-car/bs/climatisation/v1/...`, `/fs-car/bs/rlu/v1/...` (lock/unlock), `/api/bs/tripstatistics/v1/...`. The home-region lookup happens once per VIN and is cached by `AudiEndpoints` ([`docs/architecture.md` § Module responsibilities](https://github.com/John6810/myaudi-api/blob/main/docs/architecture.md#module-responsibilities)).

The two levels coexist on purpose: neither covers every endpoint on every model on its own. The `actions.py` code branches on `self._api_level` for `start_climate_control` / `stop_climate_control` (CARIAD or legacy depending on the level); lock/unlock and security-pin auth always go through legacy MBB regardless.

## Open section — found a quirk?

This list is tiny on purpose: only quirks that are observable from this codebase or this project's history are documented here. If you discover a model-specific behaviour (an endpoint that 5xxs on your A6, a field that's always null on your e-tron GT, a region rule that's not captured above), please:

- Open an issue with the model + year + chassis + observed response, or
- Edit this page directly with a new sub-section.

Honesty matters more than volume here: better an empty list than fictional entries.
