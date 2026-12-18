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

# Add Chat and Community to Your Product

> Embed chat, and run forums and notifications from your server.

This tab covers two jobs:

* **Embed chat in your own product.** Whop hosts the messages and the UI. You create users, mint a token for each one, and render the chat element on web or iOS.
* **Act inside a Whop community from your server.** A Whop app sends messages, runs a forum, and sends push notifications to the members of a business that installed it.

## Compare the chat types

Embedded chat has three kinds of channel. All three render in the same [Chat element](https://docs.whop.com/developer/guides/chat/chat-element.md).

| | [Community](https://docs.whop.com/developer/guides/chat/channels.md) | [Private](https://docs.whop.com/developer/guides/chat/direct-messages.md) | [Support](https://docs.whop.com/developer/guides/chat/support-chats.md) |
| - | - | - | - |
| **Use it for** | A community room, a cohort, announcements | Buyer-to-seller messages, coaching, small groups | A help inbox between a customer and your team |
| **Who is in it** | Everyone with access to the product | The members you add, up to 50 | One customer and your team |
| **How access changes** | With product membership | You add or remove members | Team members and moderators answer |
| **Moderation** | Read-only mode, blocked words, cooldowns, and link and media rules | None | Each channel is `unresolved` or `resolved` |
| **In the channel list** | No | Yes | For the customer, not for your team |
| **ID starts with** | `chat_feed_` | `feed_` | `feed_` |

## Embed chat in your product

> [card] [Chat quickstart](https://docs.whop.com/developer/guides/chat/quickstart.md)
>
> Render your first chat on web or iOS.

> [card] [Chat authentication](https://docs.whop.com/developer/guides/chat/authentication.md)
>
> Choose how a user gets a chat token.

> [card] [Chat element](https://docs.whop.com/developer/guides/chat/chat-element.md)
>
> Props, events, and deep links.

> [card] [Match chat to your design](https://docs.whop.com/developer/guides/chat/theming-and-styles.md)
>
> Set the theme and message style.

## Act in a community from your server

> [card] [Messages](https://docs.whop.com/developer/guides/chat.md)
>
> Send, read, and react.

> [card] [Forums](https://docs.whop.com/developer/guides/forums.md)
>
> Create posts and comments.

> [card] [Push notifications](https://docs.whop.com/developer/guides/notifications.md)
>
> Notify members or a team.


## Related topics

- [Add Private Channels](https://docs.whop.com/developer/guides/chat/direct-messages.md)
- [Create Community Channels](https://docs.whop.com/developer/guides/chat/channels.md)
- [Chat Quickstart](https://docs.whop.com/developer/guides/chat/quickstart.md)
