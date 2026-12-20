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

# Chat Authentication

> Choose a token type for embedded chat.

Embedded chat needs a token that says which Whop user is looking at it. You can get one two ways.

| Approach | Use it when |
| - | - |
| **[Account-scoped user tokens](#account-scoped-user-tokens)** | Your app has its own users. Your server mints a Whop token for the signed-in user, with no extra sign-in step. |
| **[OAuth](https://docs.whop.com/developer/guides/chat/oauth.md)** | Users sign in to Whop themselves. |

For every Whop credential type, see [Auth & API keys](https://docs.whop.com/developer/guides/auth-scoping.md).

## Account-scoped user tokens

Your server calls [Create Access Token](https://docs.whop.com/api-reference/legacy/access-tokens/create-access-token.md) with your API key and returns the token to the client. The API key stays on your server.

A token request needs three things:

* **`account_id`.** Your account ID, which starts with `biz_`. Find it in your dashboard URL.
* **`user_id`.** The Whop user the token is for. The user must be a member of the account, or own one of its subaccounts. See [Sync your users](https://docs.whop.com/developer/guides/chat/sync-users.md).
* **`scoped_actions`.** The permissions the token carries. Your API key must hold every action you list.

The [chat quickstart](https://docs.whop.com/developer/guides/chat/quickstart.md) has the token endpoint and the client code for Next.js, Express, React, plain HTML, and iOS. The client fetches a new token before the old one expires.

### Required scopes

List the scopes for the chat types your app renders:

| Scope | Needed for |
| - | - |
| `chat:message:create`, `chat:read` | Channels |
| `dms:read`, `dms:message:manage`, `dms:channel:manage` | Private channels |
| `support_chat:read`, `support_chat:message:create` | Support channels |
| `support_chat:create` | Opening a support channel for another user |
| `chat:moderate` | Changing a channel's moderation settings |

## OAuth

Use OAuth when users sign in to Whop themselves, or when you don't want your backend to mint user tokens. See [Chat OAuth](https://docs.whop.com/developer/guides/chat/oauth.md) for scopes, redirect URIs, the token endpoint, and sign-in on iOS.


## Related topics

- [Chat Quickstart](https://docs.whop.com/developer/guides/chat/quickstart.md)
- [Add Chat and Community to Your Product](https://docs.whop.com/developer/communities/overview.md)
- [Chat OAuth](https://docs.whop.com/developer/guides/chat/oauth.md)
