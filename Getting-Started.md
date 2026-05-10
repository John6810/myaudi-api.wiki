# Getting Started

This page walks you from "I have a myAudi account" to "I'm calling the REST API from my homelab" in about 15 minutes. For the formal reference (every env var, every endpoint), see [`docs/`](https://github.com/John6810/myaudi-api/tree/main/docs).

## 1. Prerequisites

- An active myAudi account with at least one vehicle paired in the official myAudi mobile app.
- Your S-PIN if you want lock/unlock and the security-pin actions. Without it, read endpoints work but write actions that require S-PIN don't.
- Python 3.12+ (the `Dockerfile` uses `python:3.12-slim`).
- Network access to `*.audi.com`, `*.cariad.digital`, `*.vwg-connect.com`, `identity.vwgroup.io` from wherever the client runs.

## 2. Clone and install

```bash
git clone https://github.com/John6810/myaudi-api.git
cd myaudi-api
pip install -r requirements.txt
python -m pytest tests/ -v   # optional sanity check, expects 186 passing
```

## 3. Configure credentials

Copy the template and fill in your values:

```bash
cp .env.example .env
$EDITOR .env
```

The mandatory values are `AUDI_USERNAME` and `AUDI_PASSWORD`. `AUDI_API_KEY` is required only if you plan to run the REST server (the CLI does not check it). For the full list with comments, read [`.env.example`](https://github.com/John6810/myaudi-api/blob/main/.env.example) — every variable is documented inline.

## 4. First setup (interactive)

If you'd rather not edit the `.env` by hand, run:

```bash
python main.py setup
```

This prompts for each value (password and S-PIN read via `getpass`, no terminal echo, no shell history) and writes the `.env` file. It does not perform the OAuth flow yet.

The first time you actually call the API (next step), the [13-step OAuth flow](https://github.com/John6810/myaudi-api/blob/main/docs/oauth-flow.md) runs and writes the resulting tokens to `~/.audi_connect_tokens.json` (mode `0o600` on Unix, 1-hour TTL by default). Subsequent calls reuse the cache and skip the full flow.

## 5. First status query

```bash
python main.py status --brief
```

Sample output:

```
  My Audi
  Locked:   Locked
  Position: 50.123, 4.456
  Range:    180 km
  Battery:  65%
```

Use `python main.py status` (no `--brief`) for the full dashboard, or `python main.py position --open-maps` to also open Google Maps in your default browser.

## 6. Run the REST server

```bash
uvicorn server:app --host 0.0.0.0 --port 8000
```

Then call any endpoint with the `X-API-Key` header:

```bash
curl -H "X-API-Key: $AUDI_API_KEY" http://localhost:8000/brief
```

`/health`, `/ready`, `/metrics` are public (no header needed). All other endpoints return `401` without the header and `503` if the server has no `AUDI_API_KEY` configured. Full endpoint list, query parameters, response shapes, and webhook payloads in [`docs/api-reference.md`](https://github.com/John6810/myaudi-api/blob/main/docs/api-reference.md).

## 7. Deploy to Kubernetes

The repo ships a multi-stage Dockerfile and a GitHub Actions workflow that builds the image and updates the GitOps repo. The actual K8s manifests live in a separate `argocd-apps` repo. See [`docs/deployment.md`](https://github.com/John6810/myaudi-api/blob/main/docs/deployment.md) for the full pipeline (build → GHCR → ArgoCD → cluster), the sealed-secret layout, and the pending probes/ServiceMonitor work.

## 8. Hook up Home Assistant

The `ha_sensor.py` script outputs the current vehicle state as JSON to stdout, ready to wire as an HA `command_line` sensor. Sample YAML configuration and the exact field list are in [`docs/api-reference.md` § HA command_line sensor](https://github.com/John6810/myaudi-api/blob/main/docs/api-reference.md#ha-command_line-sensor).

## 9. What can go wrong

If something fails — auth, rate-limit, parsing, K8s probe — the [[Troubleshooting]] page lists the symptoms with their causes and fixes. The [[FAQ]] covers design choices that often surprise first-time readers (single-replica, 4h cache, 15-min minimum watch interval).
