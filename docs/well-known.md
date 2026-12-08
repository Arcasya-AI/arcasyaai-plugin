# Live well-known (hosted)

This repository is the public connector. Discovery metadata is published on the hosted MCP origin.

| Resource | Live URL |
| --- | --- |
| MCP endpoint | https://secure.arcasya.ai/api/mcp/mcp |
| OAuth authorization server | https://secure.arcasya.ai/.well-known/oauth-authorization-server |
| OAuth protected resource | https://secure.arcasya.ai/.well-known/oauth-protected-resource/api/mcp/mcp |
| Settings → MCP (API keys) | https://secure.arcasya.ai/launchpad?settings=mcp |
| Operator skill | https://secure.arcasya.ai/ai/skill/mcp-plugins |

`docs/server-card.json` is a documentation snapshot of that hosted card. It records the public scope set and the public tool list. Public metadata advertises that set: the default grant and the opt-in scopes on the card. A new public client that omits `scope` receives the default grant. If the live metadata and this snapshot disagree, the hosted files win.

Cursor, Grok Bot, and grok.com connect with OAuth to the MCP endpoint above. API keys are for clients that cannot complete OAuth, and they are created in Settings → MCP.
