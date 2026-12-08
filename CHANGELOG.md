# Changelog

## 1.2.0 — 2026-12-08

Listing package for the unified Grok marketplace submission (Grok Bot, Cursor, and Grok).

- Storefront copy across the README, docs, and skills.
- Square listing logo on a Field & Glass plate: `assets/logo-plate.png` (512×512) and `assets/logo-plate.svg`. The mark is the official ArcasyaAI icon, in white, on navy `#060D1A`. The transparent mark stays at `assets/logo.svg`. Manifest `logo` fields point at the plate.
- Default public scopes match the platform grant, including `agents:write`, `research:read`, `research:run`, and `social:write`.
- Research tools and agent-management tools are documented.
- Social Toolkit posting and media upload (`social_media_upload_init`, `social_media_upload_complete`, `social_media_import_url`) are on the default grant for every connected user.
- The server card lists the public scope set only.
- `rooms:read` and `rooms:write` are removed. They are no longer on the platform.
- API keys are created in Settings → MCP: `https://secure.arcasya.ai/launchpad?settings=mcp`.
- Submission points at `https://grok.com/marketplace/submit-a-plugin`.
- Reviewer guide: `docs/TESTING.md`. Test access is provided on the submission form.

## 1.1.0

- Public scope snapshot for agents, runs, chat, memory, matrix, read-only CRM, and read-only social.
- Launchpad skills for handing off work and reading approval holds.

## 1.0.1

- OAuth-only marketplace `mcp.json` (URL only, no empty Authorization header).

## 1.0.0

- First public connector package for the hosted ArcasyaAI MCP server.
