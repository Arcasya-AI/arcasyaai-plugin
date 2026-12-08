# ArcasyaAI MCP

Connect Cursor, Grok, Claude, and ChatGPT to **ArcasyaAI**. One hosted MCP server runs your agents, keeps long-term memory, researches a question, and reads the workspace you connect.

```text
https://secure.arcasya.ai/api/mcp/mcp
```

Product, privacy, and docs: [arcasya.ai](https://arcasya.ai)

This repository is the installable connector: plugin manifests, skills, and `mcp.json` for that hosted server. There is no local MCP process to run. Do not commit API keys, OAuth client secrets, or customer data.

## Install

### Cursor and Grok

Submit this repository at the [unified plugin submission page](https://grok.com/marketplace/submit-a-plugin). That listing covers Grok Bot, Cursor, and Grok. Publisher terms: [cursor.com/marketplace-publisher-terms](https://cursor.com/marketplace-publisher-terms).

1. Install **ArcasyaAI** from the marketplace, or load this repo locally from `~/.cursor/plugins/local/arcasyaai` ([Cursor plugin docs](https://cursor.com/docs/plugins.md#test-plugins-locally)).
2. Connect with the **OAuth card** when the host prompts. That is the one-click path.
3. Type `@` to attach the connector and `/` to run a skill. The skill that hands work to Launchpad is `run-launchpad`.

Local load and the install deeplink: [docs/CURSOR.md](docs/CURSOR.md). Grok notes: [docs/GROK-BOT.md](docs/GROK-BOT.md).

The committed `mcp.json` is URL-only so marketplace OAuth stays free of an empty `Authorization` header. Grok Bot connects with OAuth. The Cursor manifest has no API-key setting.

Inside Grok Build: `/marketplace` → install `arcasyaai`, or connect the hosted URL. Grok discovers MCP from `mcp.json` via `.grok-plugin/plugin.json`. Connectors are account-wide. Team allow and block is Dashboard → Plugins.

On grok.com, add a custom connector at [grok.com/connectors](https://grok.com/connectors) with the hosted URL. Grok runs OAuth. Pick the workspace on the consent screen.

### Claude

- Directory (Team/Enterprise): [Claude Connectors Directory submission](https://claude.ai/admin-settings/directory/submissions/new). Guidelines: [claude.com/docs/connectors/building/submission](https://claude.com/docs/connectors/building/submission).
- Manual: add a custom connector with URL `https://secure.arcasya.ai/api/mcp/mcp` and complete OAuth.

### ChatGPT

- Submit the hosted MCP URL through the [OpenAI plugin submission portal](https://developers.openai.com/plugins/deploy/submission) (Apps dashboard: [platform.openai.com/apps-manage](https://platform.openai.com/apps-manage/)).
- Auth is OAuth 2.1 (PKCE) on `https://secure.arcasya.ai`.
- When a host cannot speak MCP, ChatGPT can use the in-app Actions schema as a fallback. Actions covers chat and memory.

Cloud Agents attach the same URL with `type: http` (the Agent Plugins file uses `streamable-http`). See [docs/CLOUD-AGENTS.md](docs/CLOUD-AGENTS.md).

### Manual MCP URL (any client)

OAuth (preferred):

```json
{
  "mcpServers": {
    "arcasyaai": {
      "url": "https://secure.arcasya.ai/api/mcp/mcp"
    }
  }
}
```

#### Advanced: API key

For clients that cannot complete OAuth. Cursor and Grok Bot connect with OAuth. A copy lives at [`docs/mcp.api-key.example.json`](docs/mcp.api-key.example.json). Do not put a real key in git.

```json
{
  "mcpServers": {
    "arcasyaai": {
      "url": "https://secure.arcasya.ai/api/mcp/mcp",
      "headers": {
        "Authorization": "Bearer ${ARCASYA_API_KEY}"
      }
    }
  }
}
```

## Authentication

### OAuth (one-click)

The hosted MCP advertises OAuth:

- Authorization server: https://secure.arcasya.ai/.well-known/oauth-authorization-server
- Protected resource: https://secure.arcasya.ai/.well-known/oauth-protected-resource/api/mcp/mcp

Clients that support MCP OAuth show a connect card. No secrets belong in this repo.

### Scopes and tools

A new public OAuth client that omits `scope` receives the default public scopes below. Public metadata advertises that public scope set: this default grant, plus the opt-in scopes later on this page. If this page and the live server disagree, the server wins. The dated list is [docs/SCOPES.md](docs/SCOPES.md).

Default public scopes:

| Scope | Typical use |
| --- | --- |
| `agents:read` | List agents and read their configuration |
| `agents:run` | Dispatch an agent |
| `agents:write` | Create and edit agents, bind skills, install, and terminate |
| `runs:read` | Poll run status |
| `research:read` | Read research runs and sources |
| `research:run` | Start, refine, or cancel a research run |
| `chat` | Chat with the master agent, and `ask_<persona>` |
| `memory:read` | Search memory |
| `memory:write` | Write or extract memories |
| `matrix:read` | Intelligence Matrix overview, search, table, and graph |
| `matrix:write` | Typed matrix context, links, and project hubs |
| `social:read` | Read social brands, posts, the board, and reports |
| `social:write` | Social Toolkit posting, and media and video upload |
| `crm:read` | Read CRM clients, contacts, notes, and issues |

`approvals:act` is not in that default. It is opt-in. An OAuth caller can reject a hold. It cannot approve one. A person approves in Launchpad. See [docs/SCOPES.md](docs/SCOPES.md).

Tools on the default grant:

- `chat`
- `ask_<persona>` (one tool per persona in the caller’s org, when `chat` is granted)
- Agents and runs: `list_agents`, `get_agent`, `run_agent`, `get_run_status`, `wait_for_run`
- Agent management: `create_agent`, `update_agent`, `install_agent`, `customize_agent`, `terminate_agent`, `agent_skills_set`, `agent_blueprint_get`, `agent_blueprint_update`, `agent_releases_list`, `agent_release_restore`, `agent_rules_update`, `agent_avatar_set`, `draft_agent_charter`, `agent_defaults_get`, `agent_defaults_set`, `agent_native_refresh`, `list_agent_tools`, `library_list`, `library_recipe_set`, `library_review`. `delete_agent` asks a person to approve. Content, rules, customize, and the workspace default need the connected person to be an owner or admin. A built-in agent is copied with `customize_agent` before it is edited. Rules can be tightened. Loosening a rule stays with a person.
- Research: `research_start`, `research_refine`, `research_cancel` (`research:run`), and `research_get_run`, `research_wait`, `research_list_runs`, `research_get_sources` (`research:read`). `research_start` returns a `run_id` at once. Start and refine use workspace credits.
- Memory: `search_memory`, `write_memory`
- Intelligence Matrix: `matrix_overview`, `matrix_search`, `matrix_get_node`, `matrix_traverse`, `matrix_list`, `matrix_write`, `matrix_update`, `matrix_link`
- `list_contacts`
- Read-only CRM
- Social Toolkit reads: `social_list_brands`, `social_list_posts`, `social_list_board`, `social_get_board_post`, `social_get_post_kit`, `social_list_graphics`

Call a persona with `chat` and `agent` (`@handle`, slug, or id), with `ask_<persona>`, or with `run_agent` and `@handle`. The platform runs it.

Matrix tools stay inside the connected org. Organization-scope writes land pending review. A new project hub is created only for an owner or admin.

`run_agent` returns a `run_id`. Poll with `get_run_status` or `wait_for_run`.

The same tools can render MCP App cards (`ui://arcasya/matrix-explorer.html`, `ui://arcasya/approval-card.html`, `ui://arcasya/run-status.html`) when the host supports `io.modelcontextprotocol/ui`. Hosts that do not still receive the normal text and structured tool result.

#### Social Toolkit posting and media

`social:write` is part of the default grant. Every connected user can post in the Social Toolkit and upload media and video.

Posting: `social_generate_variants`, `social_compose_post`, `social_regenerate_variants`, `social_update_board_post`, `social_move_post`, `social_create_post`, `social_update_post`, `social_set_status`, `social_create_brand`, `social_update_brand`, `social_create_concept`, `social_approve_concept`, `social_generate_image`, `social_import_graphic`.

Media and video upload: `social_media_upload_init`, `social_media_upload_complete`, `social_media_import_url`. `social_media_upload_init` returns a signed upload URL for an MP4, QuickTime, or WebM. `social_media_upload_complete` records that file. `social_media_import_url` fetches a public video URL. Pass the resulting asset when you create or update a post.

#### Opt-in

A public client must request these. An omitted grant does not include them.

- `approvals:act` — OAuth may reject a hold. It may not approve an action gate, and it may not approve a hold it created. A person approves in Launchpad.
- `floor:control` — a person still decides Floor cards.
- `workflows:read` and `workflows:run`
- `memory:graph`

Finance and sales scopes stay opt-in the same way. They are not part of the default marketplace grant. Use the scopes on this page.

### Advanced: mint an API key

Optional Bearer auth for clients without OAuth. Cursor and Grok Bot connect with OAuth and do not use this setting.

1. Sign in and open [Settings → MCP](https://secure.arcasya.ai/launchpad?settings=mcp). A key created there defaults to the public scopes above. Extra scopes are listed on that page and are opt-in.
2. Grant only the scopes you need.
3. Store the key in the client’s secret store. Never commit it.

Send the key as `Authorization: Bearer <key>`.

## Layout

```text
arcasyaai-plugin/
├── .cursor-plugin/plugin.json   # Cursor plugin (logo, marketplace fields). OAuth only.
├── .grok-plugin/plugin.json     # Grok catalog helper
├── plugin.json                  # Agent Plugins portable manifest
├── mcp.json                     # Hosted Streamable HTTP MCP (OAuth / URL-only)
├── assets/logo-plate.png        # Square listing logo (512×512, solid plate)
├── assets/logo-plate.svg        # Same plate as SVG
├── assets/logo.svg              # Transparent mark
├── assets/wordmark.svg          # Wordmark
├── skills/run-launchpad/SKILL.md
├── skills/launchpad-approvals/SKILL.md
├── rules/arcasya-layer.mdc
├── commands/ask-arcasya.md
├── docs/                        # Grok Bot, Cursor, Cloud Agents, scopes, testing
├── CHANGELOG.md
├── LICENSE                      # MIT
└── README.md
```

`mcp.json` is URL-only on purpose: Agent Plugins forbids secrets in headers, and an empty `Bearer ${ARCASYA_API_KEY}` header would break marketplace OAuth. The Cursor manifest has no `ARCASYA_API_KEY` setting.

## Submission

Submit this public repository at [grok.com/marketplace/submit-a-plugin](https://grok.com/marketplace/submit-a-plugin). One submission covers Grok Bot, Cursor, and Grok. Publisher terms: [cursor.com/marketplace-publisher-terms](https://cursor.com/marketplace-publisher-terms).

- Cursor and Grok: package notes in [docs/CURSOR.md](docs/CURSOR.md) and [docs/GROK-BOT.md](docs/GROK-BOT.md). Valid `.cursor-plugin/plugin.json`, committed `assets/logo-plate.png`, public repo, no secrets.
- Claude directory: [claude.ai/admin-settings/directory/submissions/new](https://claude.ai/admin-settings/directory/submissions/new). MCP URL `https://secure.arcasya.ai/api/mcp/mcp`.
- OpenAI / ChatGPT: [developers.openai.com/plugins/deploy/submission](https://developers.openai.com/plugins/deploy/submission). Universal MCP URL, OAuth, privacy policy, logo.

A reviewer testing guide is [docs/TESTING.md](docs/TESTING.md). Test access is provided on the submission form. This repository does not contain credentials.

Privacy policy: [arcasya.ai/privacy-policy](https://www.arcasya.ai/privacy-policy)
Terms: [arcasya.ai/terms](https://www.arcasya.ai/terms)

## License

MIT. Copyright (c) 2026 Arcasya AI.
