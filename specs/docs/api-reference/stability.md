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

# API Stability

> See whether each Whop API resource is on the Current API, the Legacy API, or both, and which one to build on.

Whop serves two API surfaces. The **Current API** is the versioned surface that new integrations should build on. The **Legacy API** predates it and stays fully supported, but new capability lands on the Current API first. Every Legacy page says "(Legacy API)" in its title. Every resource is in one of four states.

## Current (Current API only)

Build on these directly. They have no Legacy counterpart.

API Keys · API Logs · Ad Campaigns · Ad Groups · Ad Pixels · Ads · App Builds · App Installations · Audiences · Automations · Bounty Submissions · Cashback Rules · Channel Members · Channels · Confirmation Tokens · Domains · Economic Intelligence · Email Addresses · Events · Experiments · Exports · External Accounts · Feedback · Financial Activity · Financing Applications · Identity Tokens · Livestreams · Media · Partner Referral Requests · Partners · Payment Quotes · Payment Rules · People · Permissions · Product Affiliates · Review Reports · Search · Social Accounts · Swaps · Trades · Transfers · Users · Variants · Waitlist Entries

## Available on both surfaces

These exist on the Legacy API and the Current API. Build new integrations against the Current API column; existing Legacy integrations keep working.

| Legacy resource | Current API resource |
| - | - |
| [Apps](https://docs.whop.com/api-reference/legacy/apps/app.md) | [Apps](https://docs.whop.com/api-reference/apps/app) |
| [Authorized users](https://docs.whop.com/api-reference/legacy/authorized-users/authorized-user.md) | [Team members](https://docs.whop.com/api-reference/team-members/team-member) |
| [Bounties](https://docs.whop.com/api-reference/legacy/bounties/workforce-bounty.md) | [Bounties](https://docs.whop.com/api-reference/bounties/bounty) |
| [Card transactions](https://docs.whop.com/api-reference/legacy/card-transactions/card-transaction.md) | [Cards](https://docs.whop.com/api-reference/cards/card) |
| [Checkout configurations](https://docs.whop.com/api-reference/legacy/checkout-configurations/checkout-configuration.md) | [Checkout configurations](https://docs.whop.com/api-reference/checkout-configurations/checkout-configuration) |
| [Dispute alerts](https://docs.whop.com/api-reference/legacy/dispute-alerts/dispute-alert.md) | [Dispute alerts](https://docs.whop.com/api-reference/dispute-alerts/dispute-alert) |
| [Disputes](https://docs.whop.com/api-reference/legacy/disputes/dispute.md) | [Disputes](https://docs.whop.com/api-reference/disputes/dispute) |
| [Fee markups](https://docs.whop.com/api-reference/legacy/fee-markups/fee-markup.md) | [Account fees](https://docs.whop.com/api-reference/accounts/account#fee-markups) |
| [Files](https://docs.whop.com/api-reference/legacy/files/file.md) | [Files](https://docs.whop.com/api-reference/files/file) |
| [Identity profiles](https://docs.whop.com/api-reference/legacy/identity-profiles/identity-profile.md) | [Verifications](https://docs.whop.com/api-reference/verifications/verification) |
| [Invoices](https://docs.whop.com/api-reference/legacy/invoices/legacy-invoice.md) | [Invoices](https://docs.whop.com/api-reference/invoices/invoice) |
| [Ledger accounts](https://docs.whop.com/api-reference/legacy/ledger-accounts/ledger-account.md) | [Account balances](https://docs.whop.com/api-reference/accounts/account#attributes) |
| [Members](https://docs.whop.com/api-reference/legacy/members/member.md) | [Members](https://docs.whop.com/api-reference/members/member) |
| [Memberships](https://docs.whop.com/api-reference/legacy/memberships/membership.md) | [Memberships](https://docs.whop.com/api-reference/memberships/membership) |
| [Messages](https://docs.whop.com/api-reference/legacy/messages/message.md) | [Messages](https://docs.whop.com/api-reference/messages/message) |
| [Notifications](https://docs.whop.com/api-reference/legacy/notifications/create-notification.md) | [Notifications](https://docs.whop.com/api-reference/notifications/notification) |
| [Payments](https://docs.whop.com/api-reference/legacy/payments/payment.md) | [Payments](https://docs.whop.com/api-reference/payments/payment) |
| [Payout accounts](https://docs.whop.com/api-reference/legacy/payout-accounts/payout-account.md) | [Saved payout methods](https://docs.whop.com/api-reference/payouts/list-saved-payout-methods.md) |
| [Payout methods](https://docs.whop.com/api-reference/legacy/payout-methods/payout-method.md) | [Payouts](https://docs.whop.com/api-reference/payouts/payout) |
| [Products](https://docs.whop.com/api-reference/legacy/products/product.md) | [Products](https://docs.whop.com/api-reference/products/product) |
| [Promo codes](https://docs.whop.com/api-reference/legacy/promo-codes/promo-code.md) | [Promo codes](https://docs.whop.com/api-reference/promo-codes/promo-code) |
| [Refunds](https://docs.whop.com/api-reference/legacy/refunds/refund.md) | [Refunds](https://docs.whop.com/api-reference/refunds/refund) |
| [Resolution center cases](https://docs.whop.com/api-reference/legacy/resolution-center-cases/resolution-center-case.md) | [Resolution center cases](https://docs.whop.com/api-reference/resolution-center-cases/resolution-center-case) |
| [Reviews](https://docs.whop.com/api-reference/legacy/reviews/review.md) | [Reviews](https://docs.whop.com/api-reference/reviews/review) |
| [Setup intents](https://docs.whop.com/api-reference/legacy/setup-intents/setup-intent.md) | [Setup intents](https://docs.whop.com/api-reference/setup-intents/setup-intent) |
| [Shipments](https://docs.whop.com/api-reference/legacy/shipments/shipment.md) | [Shipments](https://docs.whop.com/api-reference/shipments/shipment) |
| [Verifications](https://docs.whop.com/api-reference/legacy/verifications/verification.md) | [Verifications](https://docs.whop.com/api-reference/verifications/verification) |
| [Webhooks](https://docs.whop.com/api-reference/legacy/webhooks/webhook.md) | [Webhooks](https://docs.whop.com/api-reference/webhooks/webhook) |

## Moved to the Current API

These Legacy resources no longer have Legacy reference pages. Use the Current API resource.

| Legacy resource | Current API resource |
| - | - |
| Ad reports | [Stats](https://docs.whop.com/api-reference/stats/stats) |
| Chat channels, DM channels, and support channels | [Channels](https://docs.whop.com/api-reference/channels/channel) |
| Companies | [Accounts](https://docs.whop.com/api-reference/accounts/account), same object, renamed |
| DM members | [Channel members](https://docs.whop.com/api-reference/channel-members/channel-member) |
| Entries | [Waitlist entries](https://docs.whop.com/api-reference/waitlist-entries/waitlist-entry) |
| Leads | [Members](https://docs.whop.com/api-reference/members/member) |
| Stats | [Stats](https://docs.whop.com/api-reference/stats/stats) |
| Topups | [Deposits](https://docs.whop.com/api-reference/deposits/deposit) |

## Legacy only

These have no Current API successor. Using them is fine, and they stay supported.

[Access tokens](https://docs.whop.com/api-reference/legacy/access-tokens/access-token.md) · [Account links](https://docs.whop.com/api-reference/legacy/account-links/account-link.md) · [Affiliates](https://docs.whop.com/api-reference/legacy/affiliates/affiliate.md) · [AI chats](https://docs.whop.com/api-reference/legacy/ai-chats/ai-chat.md) · [Company token transactions](https://docs.whop.com/api-reference/legacy/company-token-transactions/company-token-transaction.md) · [Course chapters](https://docs.whop.com/api-reference/legacy/course-chapters/course-chapter.md) · [Course lesson interactions](https://docs.whop.com/api-reference/legacy/course-lesson-interactions/course-lesson-interaction.md) · [Course lessons](https://docs.whop.com/api-reference/legacy/course-lessons/course-lesson.md) · [Course students](https://docs.whop.com/api-reference/legacy/course-students/course-student.md) · [Courses](https://docs.whop.com/api-reference/legacy/courses/course.md) · [Experiences](https://docs.whop.com/api-reference/legacy/experiences/experience.md) · [Forum posts](https://docs.whop.com/api-reference/legacy/forum-posts/forum-post.md) · [Forums](https://docs.whop.com/api-reference/legacy/forums/forum.md) · [Payment methods](https://docs.whop.com/api-reference/legacy/payment-methods/payment-method.md) · [Reactions](https://docs.whop.com/api-reference/legacy/reactions/reaction.md)


## Related topics

- [Affiliate (Legacy API)](https://docs.whop.com/api-reference/legacy/affiliates/affiliate.md)
- [Reaction (Legacy API)](https://docs.whop.com/api-reference/legacy/reactions/reaction.md)
- [Course (Legacy API)](https://docs.whop.com/api-reference/legacy/courses/course.md)
