# Reviewer testing

Dated 2026-12-08. For the person reviewing the marketplace submission. This repository does not contain credentials, API keys, or OAuth client secrets. Test access is provided on the submission form.

Hosted server:

```text
https://secure.arcasya.ai/api/mcp/mcp
```

## 1. Install

Cursor or Grok:

1. Install **ArcasyaAI** from the marketplace listing, or copy this repo to `~/.cursor/plugins/local/arcasyaai` and reload.
2. Confirm the connector appears. The Cursor server name is `plugin-arcasyaai-arcasyaai`.
3. Confirm `mcp.json` points at the hosted URL and has no `Authorization` header.

Any other MCP client: add the URL above as a remote Streamable HTTP server.

## 2. Connect with OAuth

1. Start the connect flow from the host's OAuth card.
2. Sign in on `https://secure.arcasya.ai` with the test account from the submission form.
3. Approve the consent screen. Leave `scope` empty so the client receives the default public grant.
4. Return to the host. The connector should show as connected. No key is pasted into the plugin.

The default grant includes `agents:read`, `agents:run`, `agents:write`, `runs:read`, `research:read`, `research:run`, `chat`, `memory:read`, `memory:write`, `matrix:read`, `matrix:write`, `social:read`, `social:write`, and `crm:read`. Social Toolkit posting and media upload are on that grant. This pass does not call them.

## 3. Read-only sample calls

Run these after OAuth. They do not create, send, post, or delete.

1. `list_agents` — expect the workspace's agents, or an empty list. Note one `id` or `@handle` if you want to open it.
2. `search_memory` with a short query such as `workspace` — expect memories, or an empty result. Do not invent a memory that is not in the result.
3. `matrix_overview` — expect the Intelligence Matrix summary for the connected org.
4. `research_list_runs` — expect existing research runs, or an empty list. Do not call `research_start` in this pass. That call spends workspace credits.

Optional fifth read: `get_agent` with an id from step 1, or `social_list_brands` for the read-only social list.

## 4. What a pass looks like

- OAuth completes without a key in the plugin config.
- The four calls return a tool result (including a legitimate empty list).
- A missing field is reported as missing. The reviewer does not fill it in.
- Social Toolkit posting and `social_media_upload_init`, `social_media_upload_complete`, and `social_media_import_url` are present on this default connection. Leave them uncalled in this pass.

## 5. Stop here

Do not approve a hold, publish a post, send a message, or delete an agent during review. `approvals:act` is opt-in and can only reject. A person approves in Launchpad.
