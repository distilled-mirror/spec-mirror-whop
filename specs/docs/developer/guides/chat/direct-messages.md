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

# Add Private Channels

> Private one-on-one and group conversations.

Private channels are conversations between two or more users that only their members can see. Use them when your app already has users and you want private messaging inside your product.

For embedded chat, private channels belong to your account context by default. That means users only see conversations created for your app, not unrelated Whop messages.

Use a private channel when only the people you name should join. A private channel holds up to 50 members, and you can give it a name. [Compare the chat types](https://docs.whop.com/developer/communities/overview.md#compare-the-chat-types) shows how it differs from a channel and a support channel.

## Access model

Each private channel has members. Those members are the only users who can see and participate in the conversation.

> [!NOTE]
>
> Private channel IDs start with `feed_`.

## Set up a private channel

**1. Sync or create users**

Make sure every participant has a Whop user ID. If your app has its own users, map them to Whop users first. See [Sync your users](https://docs.whop.com/developer/guides/chat/sync-users.md).

**2. Create the private channel**

Use [Create Channel](https://docs.whop.com/api-reference/channels/create-channel.md) with `kind` set to `private` to create the conversation. List the other members in `participant_user_ids`.

Create the private channel from your server with an account API key, and pass `sender_user_id` and `account_id`. A user token can create a private channel only in an account that user administers. For a user who isn't an admin of your account, the call returns a `403`.

**3. Add more members when needed**

Use [Add Channel Member](https://docs.whop.com/api-reference/channel-members/add-channel-member.md) to add a user to an existing private channel. Use [Remove Channel Member](https://docs.whop.com/api-reference/channel-members/remove-channel-member.md) to remove one. Both calls act as a user, so they need a user token, not an account API key. Only a channel admin can add a member.

**4. Render the conversation or list**

Use the [Chat element](https://docs.whop.com/developer/guides/chat/chat-element.md) for a single private channel, or the [channel list](https://docs.whop.com/developer/guides/chat/dms-list-element.md) to let users pick from their conversations.

The [Chat element](https://docs.whop.com/developer/guides/chat/chat-element.md) page has the render code for React, plain HTML, and Swift.

## Manage private channels

Use [List Channels](https://docs.whop.com/api-reference/channels/list-channels.md) with `kind` set to `private`, [Update Channel](https://docs.whop.com/api-reference/channels/update-channel.md), and [Delete Channel](https://docs.whop.com/api-reference/channels/delete-channel.md) to manage conversations. These calls act as a user in the conversation. An account API key can create a private channel, but it can't list, update, or delete one.

Use [List Channel Members](https://docs.whop.com/api-reference/channel-members/list-channel-members.md), [Add Channel Member](https://docs.whop.com/api-reference/channel-members/add-channel-member.md), and [Remove Channel Member](https://docs.whop.com/api-reference/channel-members/remove-channel-member.md) to manage participants.

## Next steps

> [card] [Channel list](https://docs.whop.com/developer/guides/chat/dms-list-element.md)
>
> Show a user's private channels and handle channel selection.

> [card] [Sync your users](https://docs.whop.com/developer/guides/chat/sync-users.md)
>
> Create or map Whop users before creating private channels.


## Related topics

- [Add Channel Member](https://docs.whop.com/api-reference/channel-members/add-channel-member.md)
- [Add Support Channels](https://docs.whop.com/developer/guides/chat/support-chats.md)
- [Channel Members API](https://docs.whop.com/api-reference/channel-members/channel-member.md)
