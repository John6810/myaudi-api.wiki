# myaudi-api Wiki

Welcome to the **myaudi-api** wiki — a standalone Python client and FastAPI server for the Audi Connect (myAudi) service, reverse-engineered from the Android myAudi app.

## Where to look

- **Quickstart and overview** → [main README](https://github.com/John6810/myaudi-api/blob/main/README.md)
- **Formal technical reference** (architecture, OAuth flow, API spec, deployment) → [docs/](https://github.com/John6810/myaudi-api/tree/main/docs)
- **This wiki** → guides, FAQ, troubleshooting, API quirks, reverse-engineering notes, glossary

> **Source of truth.** If you find a contradiction between this wiki and `docs/`, `docs/` wins. The wiki is updated by hand and may lag behind code changes; `docs/` is reviewed in PRs alongside the code.

## Pages

- [[Getting-Started]] — first-time setup, from credentials to first vehicle status
- [[FAQ]] — common questions (single-replica, rate limits, caching defaults)
- [[Troubleshooting]] — error patterns and how to recover
- [[Audi-API-Quirks]] — model- and region-specific behaviors
- [[Reverse-Engineering-Notes]] — historical context, X-QMAuth, APK extraction
- [[Roadmap]] — known issues and pending follow-ups
- [[Glossary]] — IDK, AZS, MBB, S-PIN, CARIAD, etc.

## Project status

Active personal homelab project. Single-maintainer. PRs welcome for fixes and new vehicle compatibility reports, but expect response times in days, not hours.
