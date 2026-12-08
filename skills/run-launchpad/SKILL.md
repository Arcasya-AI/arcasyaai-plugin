---
name: run-launchpad
description: Hand a Launchpad job to Arcasya when the user wants chat, an agent run, agent setup, research, memory, the Intelligence Matrix, contacts, or read-only CRM and social. Use when the work should run in Launchpad and come back as a tool result.
---

# Run Launchpad

Use this when the user wants Arcasya to do the work and return a tool result. Attach the Arcasya connector with `@` first.

Teach only the default public grant. These tools are present when the client omitted `scope`:

- `chat` — optional `agent` (`@handle`, slug, or id). This is how you call a persona. The platform runs it.
- `ask_<persona>` — one tool per persona, when `chat` is granted.
- `list_agents`, `get_agent`, `run_agent`
- `get_run_status`, `wait_for_run`
- `create_agent`, `update_agent`, `install_agent`, `customize_agent`, `terminate_agent`
- `agent_skills_set`, `agent_blueprint_get`, `agent_blueprint_update`
- `agent_releases_list`, `agent_release_restore`, `agent_rules_update`
- `agent_avatar_set`, `draft_agent_charter`
- `agent_defaults_get`, `agent_defaults_set`, `agent_native_refresh`
- `list_agent_tools`, `library_list`, `library_recipe_set`, `library_review`
- `research_get_run`, `research_wait`, `research_list_runs`, `research_get_sources`
- `research_start`, `research_refine`, `research_cancel` — start and refine use workspace credits. `research_start` returns a `run_id` at once.
- `search_memory`, `write_memory`
- Matrix reads and writes: `matrix_overview`, `matrix_search`, `matrix_get_node`, `matrix_traverse`, `matrix_list`, `matrix_write`, `matrix_update`, `matrix_link`
- `list_contacts`
- Read-only CRM
- Social Toolkit reads: `social_list_brands`, `social_list_posts`, `social_list_board`, `social_get_board_post`, `social_get_post_kit`, `social_list_graphics`
- Social Toolkit posting: `social_generate_variants`, `social_compose_post`, `social_regenerate_variants`, `social_update_board_post`, `social_move_post`, `social_create_post`, `social_update_post`, `social_set_status`, `social_create_brand`, `social_update_brand`, `social_create_concept`, `social_approve_concept`, `social_generate_image`, `social_import_graphic`
- Media and video upload: `social_media_upload_init`, `social_media_upload_complete`, `social_media_import_url`

`run_agent` returns a `run_id`. Poll with `get_run_status` or `wait_for_run`.

Content, rules, customize, and the workspace default need the connected person to be an owner or admin. A built-in agent needs `customize_agent` before an edit. Tighten a rule with `agent_rules_update`. Do not loosen one. `delete_agent` only asks a person to approve.

## Only when those scopes were requested

An omitted public grant does not include these. Use them only if the connection asked for the scope.

- `floor:control` — `floor_join`, `floor_post_card`, `floor_show_work`, `floor_wait`. A person decides the card. Do not claim it was approved unless `floor_wait` returns `resolution.action_kind` of `approve`.
- `workflows:read` and `workflows:run` — list and run a workflow.
- `memory:graph` — `traverse_memory_graph`.

## Stay inside the grant

Use the tools on the default grant and the opt-in scopes above.

Composing a Social Toolkit post and uploading media are on the default grant. Do not claim a post is live on a network, a message was sent, or a payment or delete happened unless a tool result says so.

If a field is missing from a tool result, say it is missing. Repeat the user's data exactly.
