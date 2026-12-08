# Scopes

Dated 2026-12-08. This is the default public grant for a new OAuth client that omits `scope`. Public metadata advertises this public scope set: the default grant and the opt-in scopes below. If this file and the live server disagree, the server wins.

Live metadata:

- https://secure.arcasya.ai/.well-known/oauth-authorization-server
- https://secure.arcasya.ai/.well-known/oauth-protected-resource/api/mcp/mcp

## Default public grant

- `agents:read`
- `agents:run`
- `agents:write`
- `runs:read`
- `research:read`
- `research:run`
- `chat`
- `memory:read`
- `memory:write`
- `matrix:read`
- `matrix:write`
- `social:read`
- `social:write`
- `crm:read`

### Tools

| Tool | Scope |
| --- | --- |
| `chat` | `chat`. Optional `agent` (`@handle`, slug, or id). |
| `ask_<persona>` | `chat`. One tool per persona, registered at connect. |
| `list_agents`, `get_agent` | `agents:read` |
| `run_agent` | `agents:run`. Returns a `run_id`. |
| `get_run_status`, `wait_for_run` | `runs:read` |
| `create_agent`, `update_agent`, `install_agent`, `customize_agent`, `terminate_agent`, `agent_skills_set`, `agent_blueprint_update`, `agent_release_restore`, `agent_rules_update`, `agent_avatar_set`, `draft_agent_charter`, `agent_defaults_set`, `agent_native_refresh`, `library_recipe_set`, `library_review` | `agents:write` |
| `agent_blueprint_get`, `agent_releases_list`, `agent_defaults_get`, `list_agent_tools`, `library_list` | `agents:read` |
| `delete_agent` | `agents:write`. Asks a person to approve. It does not delete on its own. |
| `research_start`, `research_refine`, `research_cancel` | `research:run`. Start and refine use workspace credits. `research_start` returns a `run_id` at once. |
| `research_get_run`, `research_wait`, `research_list_runs`, `research_get_sources` | `research:read` |
| `search_memory`, `write_memory` | `memory:read`, `memory:write` |
| `matrix_overview`, `matrix_search`, `matrix_get_node`, `matrix_traverse`, `matrix_list`, `matrix_write`, `matrix_update`, `matrix_link` | `matrix:read`, `matrix:write` |
| `list_contacts` | chat / memory |
| `social_list_brands`, `social_list_posts`, `social_list_board`, `social_get_board_post`, `social_get_post_kit`, `social_list_graphics` | `social:read` |
| `social_generate_variants`, `social_compose_post`, `social_regenerate_variants`, `social_update_board_post`, `social_move_post`, `social_create_post`, `social_update_post`, `social_set_status`, `social_create_brand`, `social_update_brand`, `social_create_concept`, `social_approve_concept`, `social_generate_image`, `social_import_graphic` | `social:write` |
| `social_media_upload_init`, `social_media_upload_complete`, `social_media_import_url` | `social:write`. Video and media upload. Init returns a signed upload URL. Complete records the file. Import fetches a public video URL. |
| Read-only CRM | `crm:read` |

Call a persona with `chat` and `agent`, `ask_<persona>`, or `run_agent` with `@handle`. The platform runs it.

Editing an agent's content, rules, or the workspace default needs the connected person to be an owner or admin. A built-in agent answers that it needs a copy: call `customize_agent`, then edit the copy. `agent_rules_update` can tighten a rule. Loosening a rule stays with a person.

`social:write` is on the default grant, so posting and media upload are available to every connected user.

## Opt-in

A public client must request these. An omitted grant does not include them.

- `approvals:act` — OAuth may reject a hold. It may not approve an action gate, and it may not approve a hold it created. A person approves in Launchpad.
- `floor:control` — a person still decides Floor cards. Tools: `floor_join`, `floor_post_card`, `floor_show_work`, `floor_wait`.
- `workflows:read` and `workflows:run` — `list_workflows`, `run_workflow`.
- `memory:graph` — `traverse_memory_graph`.

Finance and sales scopes stay opt-in the same way. They are not part of the default marketplace grant. Use the scopes on this page.
