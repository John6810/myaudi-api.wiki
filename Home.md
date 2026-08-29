# myaudi-api Wiki

Welcome to the **myaudi-api** wiki — a standalone Python client and FastAPI server for the Audi Connect (myAudi) service, reverse-engineered from the Android myAudi app.

## Where to look

- **Quickstart and overview** → [main README](https://github.com/John6810/myaudi-api/blob/main/README.md)
- **Formal technical reference** (architecture, OAuth flow, API spec, deployment) → [docs/](https://github.com/John6810/myaudi-api/tree/main/docs)
- **This wiki** → guides, FAQ, troubleshooting, API quirks, reverse-engineering notes, glossary

> **Source of truth.** If you find a contradiction between this wiki and `docs/`, `docs/` wins. The wiki is updated by hand and may lag behind code changes; `docs/` is reviewed in PRs alongside the code.

## Pages

- [[Getting-Started]] — first-time setup, from credentials to first vehicle status

**Guides**
- [[Authentication-Device-Code-Flow]] — the EU device-code login (RFC 8628) and the July 2026 attestation break
- [[Lock-and-Unlock]] — CARIAD vs legacy `rlu_v1`, the S-PIN, and why the Q4 needs `api_level=1`
- [[Home-Assistant-Integration]] — sensors, the pragmatic "secure" binary sensor, actions, and the real-time webhook
- [[Kubernetes-Deployment]] — single-replica, token-persistence PVC, non-blocking startup, node pinning

**Reference**
- [[FAQ]] — common questions (single-replica, rate limits, caching defaults)
- [[Troubleshooting]] — error patterns and how to recover
- [[Audi-API-Quirks]] — model- and region-specific behaviors
- [[Reverse-Engineering-Notes]] — historical context, X-QMAuth, APK extraction
- [[Roadmap]] — known issues and pending follow-ups
- [[Glossary]] — IDK, AZS, MBB, S-PIN, CARIAD, etc.

## Project status

Active personal homelab project. Single-maintainer. PRs welcome for fixes and new vehicle compatibility reports, but expect response times in days, not hours.
