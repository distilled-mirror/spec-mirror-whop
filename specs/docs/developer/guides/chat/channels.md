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

# Create Community Channels

> A room for everyone who bought a product.

Community channels provide shared chat rooms for many users. Use them for communities, cohorts, event rooms, member-only announcements, or any conversation where access should follow a product membership.

A Chat experience powers each channel. Customers can access the channel when they have access to a product that contains that experience.

Use a channel for a room that belongs to a product, not a private conversation between a few users. [Compare the chat types](https://docs.whop.com/developer/communities/overview.md#compare-the-chat-types) shows how it differs from a private channel and a support channel.

Community channels have moderation controls for media, links, reactions, blocked words, who can post, and posting cooldowns. Limit posting to admins to make a channel read-only.

## Access model

Community channels are usually membership-gated:

1. Create a community channel on a product.
2. Give users access to the product through checkout or a free membership.
3. Render the channel with the `ChatElement` using the channel ID.

> [!NOTE]
>
> Channel IDs start with `chat_feed_`. You can also retrieve a channel by the Chat experience ID, which starts with `exp_`.

## Set up a channel

**1. Create or choose a product**

Create the product that should grant access to the channel. Users get access to channel experiences through products and memberships.

**2. Create the channel**

Call [Create Channel](https://docs.whop.com/api-reference/channels/create-channel.md) with `kind` set to `community`, your `account_id`, and the `product_id`. Whop creates the Chat experience and attaches it to the product in one call. The credential needs the `experience:create` and `experience:attach` permissions. In the dashboard, this is the Chat app you add to a product.

**3. Grant users access**

Let users buy the product through checkout, or [invite them to a membership](https://docs.whop.com/api-reference/memberships/invite-to-a-membership.md) if you are giving access through a free variant.

**4. Render the channel**

Pass the channel ID to the [Chat element](https://docs.whop.com/developer/guides/chat/chat-element.md). If you only have the experience ID, pass it to [Retrieve Channel](https://docs.whop.com/api-reference/channels/retrieve-channel.md) to get the channel.

The [Chat element](https://docs.whop.com/developer/guides/chat/chat-element.md) page has the render code for React, plain HTML, and Swift.

## Manage community channels

Community channels support moderation tools for controlling who can participate and what members can post. For example, you can make an announcements channel where only admins can send messages, limit media or links, block words, or slow down noisy conversations with posting cooldowns.

See the `moderation` field of [Update Channel](https://docs.whop.com/api-reference/channels/update-channel.md) for the full list of moderation options. Changing them needs the `chat:moderate` permission.

## Next steps

> [card] [Chat element](https://docs.whop.com/developer/guides/chat/chat-element.md)
>
> Render a community, private, or support channel in your app.

> [card] [Authentication](https://docs.whop.com/developer/guides/chat/authentication.md)
>
> Mint tokens with the scopes needed to read and send channel messages.


## Related topics

- [Create Channel](https://docs.whop.com/api-reference/channels/create-channel.md)
- [Add Private Channels](https://docs.whop.com/developer/guides/chat/direct-messages.md)
- [Update Channel](https://docs.whop.com/api-reference/channels/update-channel.md)
