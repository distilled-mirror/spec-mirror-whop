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

# In Person Payments API

> In Person Payments let a seller take a card in person by tapping it on their phone (`card_present`).

Use the In Person Payments API to [check whether an account can take in-person payments](https://docs.whop.com/api-reference/in-person-payments/retrieve-card-present-onboarding.md) with Tap to Pay. When the answer is `needs_onboarding`, set `card_present_enabled` to `true` with [Update Account Preferences](https://docs.whop.com/api-reference/accounts/update-account-preferences.md). Then [create the short-lived credentials](https://docs.whop.com/api-reference/in-person-payments/create-card-present-session.md) that a reader connects with. After the reader connects, [create a payment](https://docs.whop.com/api-reference/payments/create-payment.md) with a `card_present` payment method. To send the buyer a receipt, [attach their email](https://docs.whop.com/api-reference/payments/attach-a-buyer-to-an-in-person-payment.md).

## Endpoints

| Endpoint | Request |
| - | - |
| [Retrieve Card Present onboarding](https://docs.whop.com/api-reference/in-person-payments/retrieve-card-present-onboarding.md) | GET `/payment_method_types/card_present/onboarding` |
| [Create Card Present Session](https://docs.whop.com/api-reference/in-person-payments/create-card-present-session.md) | POST `/payment_method_types/card_present/session` |

## Credentials for a seller's device

Never ship a Whop API key in a mobile app. Keep the key on your server, and [create an access token](https://docs.whop.com/api-reference/legacy/access-tokens/create-access-token.md) for each device. Set its `account_id`, and set `scoped_actions` to `payment:charge` and `payment:basic:read`. The device sends that token to the payment endpoints it calls during a sale, and to every endpoint above.

[Turning on Tap to Pay](https://docs.whop.com/api-reference/accounts/update-account-preferences.md) with `card_present_enabled` changes how the account takes money, so it needs `payout:account:update`. Make that call from your server with the API key. You can also create a separate token for that call, with `payout:account:update` in its `scoped_actions`.


## Related topics

- [Payments API](https://docs.whop.com/api-reference/payments/payment.md)
- [Attach a Buyer to an In-person Payment](https://docs.whop.com/api-reference/payments/attach-a-buyer-to-an-in-person-payment.md)
- [Payment Rules API](https://docs.whop.com/api-reference/payment-rules/payment-rule.md)
