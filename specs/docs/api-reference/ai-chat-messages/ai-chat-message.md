---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.whop.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.whop.com/llms.txt
> Use this file to discover all available pages before exploring further.

> ## Agent Instructions
> Treat these docs and the Whop MCP server as the source of truth for Whop API behavior. Don't infer endpoint behavior from marketing pages.
> MCP server: connect https://mcp.whop.com/mcp (streamable HTTP, browser sign-in, no API key in the client config) to search these docs and read or change live Whop data. Setup: https://docs.whop.com/developer/guides/ai_and_mcp.md
> Whop CLI: install with `curl -fsSL https://whop.com/install.sh | sh` to scaffold, run, and deploy Whop apps and websites. It acts on production, not the sandbox. Overview: https://docs.whop.com/cli/overview.md Agent mode: https://docs.whop.com/cli/agent-mode.md
> Whop Trends: market data across Whop (revenue, growth, average order value, and customers by industry, product category, and country). Read it with no API key at `GET https://api.whop.com/api/v1/stats/reports/platform_trends`, or through the MCP server operation `get_platform_trends_report`. Guide and use cases: https://docs.whop.com/developer/guides/trends.md
> Hosting: Whop serves a site or app from the build `whop apps deploy` uploads, with rollbacks, secrets, and server logs. Guide: https://docs.whop.com/developer/websites/hosting.md
> Plugins: in Claude Code, run `/plugin marketplace add whopio/plugins`, then `/plugin install whop@whop`. Guide: https://docs.whop.com/developer/guides/plugins/claude-code.md Every agent tool: https://docs.whop.com/developer/ai/overview.md
> Environments: build and test in the sandbox (API `https://sandbox-api.whop.com/api/v1`, keys at https://sandbox.whop.com/dashboard/developer, SDK environment `Sandbox`; no real money). Production (API `https://api.whop.com/api/v1`, keys at https://whop.com/dashboard/developer, SDK environment `Production`, the SDK default) moves real money, so use it only at launch. The two share no accounts, keys, products, or webhooks, and their keys look identical: never mix them. Sandbox guide: https://docs.whop.com/developer/guides/sandbox.md Comparison: https://docs.whop.com/developer/quickstart.md
> API: send `Authorization: Bearer <API_KEY>` from your server only, and pin a dated version with the `Api-Version-Date` header. OpenAPI spec: https://api.whop.com/api/v1/openapi.json
> Which API: build on the Current API, whose pages live under https://docs.whop.com/api-reference/ (start at https://docs.whop.com/api-reference/overview.md). Pages under /api-reference/legacy/ are the Legacy API. Use one only when https://docs.whop.com/api-reference/stability.md lists the resource as Legacy-only.

# AI Chat Messages API

> An AI Chat Message is one user or assistant message in a Whop AI chat. Each message includes its sender role, timestamp, and text content.

Use the AI Chat Messages API to [list messages](https://docs.whop.com/api-reference/ai-chat-messages/list-ai-chat-messages.md) in a chat and [send a message](https://docs.whop.com/api-reference/ai-chat-messages/create-ai-chat-message.md) to start an agent reply.

## Endpoints

| Endpoint | Request |
| - | - |
| [List AI Chat Messages](https://docs.whop.com/api-reference/ai-chat-messages/list-ai-chat-messages.md) | GET `/ai_chat_messages` |
| [Create AI Chat Message](https://docs.whop.com/api-reference/ai-chat-messages/create-ai-chat-message.md) | POST `/ai_chat_messages` |

## Attributes

**id** `string` *required*

ID of the message, prefixed `msg_`.

**ai\_chat\_id** `string` *required*

ID of the AI chat that the message belongs to, prefixed `aich_`.

**created\_at** `string` *required*

When the message was sent, as an ISO 8601 timestamp.

**role** `string` *required*

Who sent the message.

Available options: `user`, `assistant`

**text** `string | null` *required*

Text of the message. `null` when the message has no text.

```json AiChatMessage theme={null}
{
	"id": "msg_xxxxxxxxxxxxxx",
	"ai_chat_id": "aich_xxxxxxxxxxxxxx",
	"role": "user",
	"created_at": "2026-08-14T15:05:00.000Z",
	"text": "Can you check my payout status?"
}
```


## Related topics

- [List AI Chat Messages](https://docs.whop.com/api-reference/ai-chat-messages/list-ai-chat-messages.md)
- [Create AI Chat Message](https://docs.whop.com/api-reference/ai-chat-messages/create-ai-chat-message.md)
- [Create AI Chat (Legacy API)](https://docs.whop.com/api-reference/legacy/ai-chats/create-ai-chat.md)
