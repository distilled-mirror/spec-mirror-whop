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

# Add Support Channels

> A help inbox for your team.

Support channels are one-on-one conversations between a customer and your account. Use them when the conversation is official support, needs to be visible to team members, or should have an open/resolved workflow.

Unlike private channels, support channels organize conversations around a customer support relationship with your account. They're best for customer service, not peer-to-peer messaging.

Use a support channel when your team answers a customer as the account. [Compare the chat types](https://docs.whop.com/developer/communities/overview.md#compare-the-chat-types) shows how it differs from a channel and a private channel.

Team members can list, sort, and filter support channels by customer and status. Your team doesn't see them in the channel list, so build an inbox with [List Channels](https://docs.whop.com/api-reference/channels/list-channels.md).

## Access model

A support channel belongs to an account and a customer. Team members with support access can list and respond to support channels for the account. The customer can render and participate in their own support channel when authenticated with the required support scopes.

If someone on your team should help manage support channels without getting full admin access, add them as a team member with the moderator role. Moderators can help handle customer conversations while restricting access to broader account settings.

> [!NOTE]
>
> Support channel IDs start with `feed_`.

## Set up a support channel

**1. Sync or identify the customer**

You need the customer's Whop user ID, which starts with `user_`. If your app has its own user system, map users first with [Sync your users](https://docs.whop.com/developer/guides/chat/sync-users.md).

**2. Create the support channel**

Use [Create Channel](https://docs.whop.com/api-reference/channels/create-channel.md) with `kind` set to `support`, your `account_id`, and the customer's `customer_user_id`. The credential needs the `support_chat:create` permission. Whop returns the existing support channel if one already exists for that customer.

**3. Render the conversation**

Pass the returned support channel ID to the [Chat element](https://docs.whop.com/developer/guides/chat/chat-element.md).

**4. List support channels for your team**

Use [List Channels](https://docs.whop.com/api-reference/channels/list-channels.md) with `kind` set to `support`, `support_role` set to `staff`, and your `account_id` to build an inbox for your team.

The [Chat element](https://docs.whop.com/developer/guides/chat/chat-element.md) page has the render code for React, plain HTML, and Swift.

## Manage support channels

Use [Create Channel](https://docs.whop.com/api-reference/channels/create-channel.md), [List Channels](https://docs.whop.com/api-reference/channels/list-channels.md), and [Retrieve Channel](https://docs.whop.com/api-reference/channels/retrieve-channel.md) to manage support channels. Use [Resolve Support Channel](https://docs.whop.com/api-reference/channels/resolve-support-channel.md) and [Reopen Support Channel](https://docs.whop.com/api-reference/channels/reopen-support-channel.md) to track whether a conversation is done.

Support channels also support inbox-style workflows. You can build views for open conversations, resolved conversations, customer-visible conversations, and team/admin views. See [List Channels](https://docs.whop.com/api-reference/channels/list-channels.md) for the available filters, such as `status` and `awaiting_reply`.

## Next steps

> [card] [Chat element](https://docs.whop.com/developer/guides/chat/chat-element.md)
>
> Render a support channel after you create or retrieve it.

> [card] [Authentication](https://docs.whop.com/developer/guides/chat/authentication.md)
>
> Add support channel scopes to your token endpoint.


## Related topics

- [Add Channel Member](https://docs.whop.com/api-reference/channel-members/add-channel-member.md)
- [Add Private Channels](https://docs.whop.com/developer/guides/chat/direct-messages.md)
- [Resolve Support Channel](https://docs.whop.com/api-reference/channels/resolve-support-channel.md)
