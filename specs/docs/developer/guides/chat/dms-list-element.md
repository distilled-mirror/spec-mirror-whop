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

# Embed the Channel List Element

> List a user's conversations and open the one they pick.

The channel list element shows a user's private channels and support channels, and opens the one they pick. It uses the same [theme](https://docs.whop.com/developer/guides/chat/theming-and-styles.md) as the chat element.

On web, the [ChannelListElement reference](https://docs.whop.com/elements/latest/chat/channelList.md) lists every prop, event, and method. This page covers the common tasks and the Swift view, which the reference doesn't.

## Show the list next to a chat

Put both elements inside one `Chat`. When the user picks a conversation, the chat element switches to it.

> [tab] React
>
> ```tsx theme={null}
> <Chat accessToken={accessToken}>
>   <div style={{ display: "flex", height: "100dvh" }}>
>     <ChannelListElement style={{ height: "100%", width: "400px" }} />
>     <ChatElement style={{ height: "100%", flex: 1 }} />
>   </div>
> </Chat>
> ```

> [tab] Vanilla JS
>
> ```typescript theme={null}
> const chat = window.WhopElements().chat.create({ accessToken });
>
> chat.create("channelList").mount("#chat-channelList");
> chat.create("chat").mount("#chat-chat");
> ```

> [tab] Swift
>
> ```swift theme={null}
> struct MessagesView: View {
>     @State private var selectedChannel: DMChannel?
>
>     var body: some View {
>         WhopDMsListView(
>             onEvent: { event in
>                 switch event {
>                 case let .channelSelected(channel):
>                     selectedChannel = channel
>                 }
>             }
>         )
>         .navigationDestination(item: $selectedChannel) { channel in
>             WhopChatView(
>                 channelId: channel.id,
>                 style: .imessage
>             )
>             .navigationBarTitleDisplayMode(.inline)
>             .navigationTitle(channel.name)
>         }
>     }
> }
> ```

The [Chat quickstart](https://docs.whop.com/developer/guides/chat/quickstart.md) has the code that gets `accessToken` and refreshes it.

## Show only your account's conversations

Pass your account ID to show only the conversations your account owns. The list leaves out conversations from other businesses, and conversations that belong to no account. To create a private channel from your server, call [Create Channel](https://docs.whop.com/api-reference/channels/create-channel.md) with `kind` set to `private` and the other members in `participant_user_ids`. With an account API key, also pass `sender_user_id`. Pass the same account ID as `account_id` so the private channel appears in the scoped list.

> [tab] React
>
> ```tsx theme={null}
> <Chat accessToken={accessToken} accountId="biz_xxxx">
> 	{/* elements */}
> </Chat>
> ```

> [tab] Vanilla JS
>
> ```typescript theme={null}
> const chat = window.WhopElements().chat.create({
> 	accessToken,
> 	accountId: "biz_xxxx",
> });
> ```

> [tab] Swift
>
> On Swift, the parameter is `companyId`.
>
> ```swift theme={null}
> WhopDMsListView(
>     companyId: "biz_xxxx",
>     onEvent: { event in
>         switch event {
>         case let .channelSelected(channel):
>             selectedChannel = channel
>         }
>     }
> )
> ```

## Know which conversation is open

On web, `onChannelChange` on `Chat` runs when the active conversation changes. Its payload has `channelId`, and `focusMessageId` when the conversation opens at a message.

```tsx theme={null}
<Chat
	accessToken={accessToken}
	onChannelChange={({ channelId }) => {
		console.log("Channel selected:", channelId);
	}}
>
	<ChannelListElement />
</Chat>
```

On Swift, `WhopDMsListView` sends `.channelSelected` with a `DMChannel`, as in the first example.


## Related topics

- [ChannelListElement](https://docs.whop.com/elements/latest/chat/channelList.md)
- [Chat Element](https://docs.whop.com/developer/guides/chat/chat-element.md)
- [List Channels](https://docs.whop.com/api-reference/channels/list-channels.md)
