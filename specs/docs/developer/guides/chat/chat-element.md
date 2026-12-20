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

# Chat Element

> Render a chat, open it at a message, and handle events.

The chat element renders one conversation: a community, private, or support channel. Its colors and message layout follow the [theme and chat style](https://docs.whop.com/developer/guides/chat/theming-and-styles.md).

On web, the [ChatElement reference](https://docs.whop.com/elements/latest/chat/chat.md) lists every prop, event, and method. This page covers the common tasks and the Swift view, which the reference doesn't.

## Render a chat

Pass the ID of the conversation as `channelId`.

> [tab] Web
>
> The [Chat quickstart](https://docs.whop.com/developer/guides/chat/quickstart.md) has the full React and HTML code, including the token refresh. The part that renders the chat is:
>
> ```tsx theme={null}
> <Chat accessToken={accessToken} channelId="chat_feed_XXXXXXXXXXXXXX">
>   <ChatElement style={{ height: "100dvh", width: "100%" }} />
> </Chat>
> ```
>
> The element fills the space you give it, so set a height.

> [tab] Swift
>
> ```swift theme={null}
> import SwiftUI
> import WhopElements
>
> struct ChatView: View {
>     var body: some View {
>         WhopChatView(
>             channelId: "chat_feed_XXXXXXXXXXXXXX",
>             style: .imessage
>         )
>     }
> }
> ```

## Open at a message

To scroll to a message and highlight it, pass its ID. Message IDs start with `post_`.

> [tab] React
>
> ```tsx theme={null}
> <ChatElement focusMessageId="post_XXXXXXXXXXXXXX" />
> ```

> [tab] Vanilla JS
>
> ```typescript theme={null}
> chat.create("chat", { focusMessageId: "post_XXXXXXXXXXXXXX" }).mount("#chat-chat");
> ```

> [tab] Swift
>
> On Swift, the parameter is `deeplinkToPostId`.
>
> ```swift theme={null}
> struct ChatView: View {
>     @State private var targetPostId: String? = nil
>
>     var body: some View {
>         WhopChatView(
>             channelId: "chat_feed_XXXXXXXXXXXXXX",
>             deeplinkToPostId: targetPostId,
>             style: .imessage
>         )
>     }
> }
> ```

## Handle events

> [tab] Web
>
> Pass a callback as a prop in React, or in the options to `chat.create("chat", ...)`. The element has `onMessageSent`, `onMessageDeleted`, `onProfileClick`, `onLinkClick`, `onExperienceMentionClick`, and `onAttachmentClick`. The [reference](https://docs.whop.com/elements/latest/chat/chat.md#events) has each payload.
>
> ```tsx theme={null}
> <ChatElement
>   onMessageSent={({ messageId, content, channelId }) => {
>     console.log("Message sent:", messageId, content, channelId);
>   }}
>   onProfileClick={({ userId }) => {
>     console.log("Profile selected:", userId);
>   }}
> />
> ```

> [tab] Swift
>
> | Event | Detail | Description |
> | - | - | - |
> | `.profileTap` | `userId: String` | Emitted when the user taps on a profile |
> | `.urlTap` | `url: URL` | Emitted when the user taps on a link |
> | `.messageSent` | `content: String, messageId: String` | Emitted when the user sends a message |
>
> `ChatEvent` also has `.experienceTap`, `.threadOpened`, `.messageDeleted`, and `.error`, so end the `switch` with `default`.
>
> ```swift theme={null}
> WhopChatView(
>     channelId: "chat_feed_XXXXXXXXXXXXXX",
>     style: .imessage,
>     onEvent: { event in
>         switch event {
>         case let .profileTap(userId):
>             print("Profile tapped: \(userId)")
>         case let .urlTap(url):
>             print("URL tapped: \(url)")
>         case let .messageSent(content, messageId):
>             print("Message sent: \(messageId) - \(content)")
>         default:
>             break
>         }
>     }
> )
> ```


## Related topics

- [Chat](https://docs.whop.com/elements/latest/chat/overview.md)
- [ChatElement](https://docs.whop.com/elements/latest/chat/chat.md)
- [Chat Quickstart](https://docs.whop.com/developer/guides/chat/quickstart.md)
