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

# Payments

> Accept one-time and recurring payments, manage subscriptions, and handle refunds and disputes.

Use Whop to charge customers once or on a schedule. Whop runs the checkout, the billing, and the payment methods.

## Get started

If you're new to Whop payments, build in the [sandbox](https://docs.whop.com/developer/guides/sandbox.md) first. It has its own dashboard, API keys, and test cards. To get one payment working in five minutes, [take your first payment](https://docs.whop.com/developer/guides/accept-payments.md).

### Most popular

> [card] [Sell a product](https://docs.whop.com/developer/payments/sell-a-product.md)
>
> Charge a customer once and fulfill the order from a webhook.

> [card] [Sell a subscription](https://docs.whop.com/developer/payments/sell-a-subscription.md)
>
> Bill on a schedule and update access when billing changes.

## Choose your checkout

Pick by how much of the checkout you want to own. Every option on your own site runs on [Whop Elements](https://docs.whop.com/elements/latest/getting-started.md).

| | Checkout link | [Checkout element](https://docs.whop.com/developer/guides/embed-checkout.md) | [Payment elements](https://docs.whop.com/developer/guides/payment-elements.md) | [Express checkout](https://docs.whop.com/developer/guides/express-checkout.md) | [Payment request](https://docs.whop.com/developer/guides/payment-request.md) |
| - | - | - | - | - | - |
| **What you get** | A Whop-hosted checkout page | Whop's whole checkout on your page | PCI-isolated fields for a form you design | [Whop Pay](https://docs.whop.com/developer/guides/whop-pay-button.md), Apple Pay, Google Pay, and PayPal buttons | The wallet sheet behind your own button |
| **Effort** | Low | Low | High | Low | High |
| **Customization** | Branding | Theme and layout | Your own form and pay button | Wallets and layout | Everything but the sheet |
| **Price** | From the variant | From one or more variants | From one or more variants, or an amount you pass | From one or more variants | An amount you pass |
| **Server code in the purchase path** | No | No | Yes, to charge the confirmation token | No | Yes, to charge the confirmation token |
| **Off-site steps** | Handled | Handled, returns to `returnUrl` | You run `handleNextAction` | Handled, returns to `returnUrl` | You run `handleNextAction` |
| **Best for** | Sharing a link, quick setup | A product page or cart in your own design | A checkout you design end to end | One-press purchase of a variant | A cart or total you compute yourself |

Two rules hold for every option. Fulfill from the [`payment.succeeded` webhook](https://docs.whop.com/developer/guides/webhooks), never from the browser. Where an option takes a `returnUrl`, the buyer lands there after an off-site step, even when the payment failed. Whop appends `payment` and `status` (`succeeded`, `failed`, or `canceled`), so the page at `returnUrl` must read `status` before it shows a thank-you.

## Payment options

### Checkout on your site

> [card] [Add checkout to your site](https://docs.whop.com/developer/guides/embed-checkout.md)
>
> Whop's whole checkout on your page, with no server code in the purchase path.

> [card] [Build your own checkout](https://docs.whop.com/developer/guides/payment-elements.md)
>
> Design the form yourself and charge from your server.

> [card] [Whop Pay and Buyer Recognition](https://docs.whop.com/developer/guides/whop-pay.md)
>
> Whop can fill the checkout form on the first visit to your store.

> [card] [Add Apple Pay and Google Pay buttons](https://docs.whop.com/developer/guides/express-checkout.md)
>
> One-press wallet buttons for a product page.

> [card] [Build a custom wallet button](https://docs.whop.com/developer/guides/payment-request.md)
>
> Render the button yourself and set the total yourself.

> [card] [Enable Apple Pay and Google Pay](https://docs.whop.com/payments/apple-pay.md)
>
> Get your domain ready for both wallets.

### Subscriptions

> [card] [Sell a subscription](https://docs.whop.com/developer/payments/sell-a-subscription.md)
>
> Recurring prices, free trials, and failed renewals.

> [card] [Pause, cancel, or change a subscription](https://docs.whop.com/developer/guides/memberships.md)
>
> Pause, cancel, restore, add free days, or move the renewal date.

### Invoices

> [card] [Send an invoice](https://docs.whop.com/developer/guides/invoices.md)
>
> Bill one customer for an agreed price and collect payment.

> [card] [Migrate from legacy invoices](https://docs.whop.com/developer/guides/migrate-from-legacy-invoices.md)
>
> Move existing code to the current invoice API.

### Software and apps

> [card] [Sell software with license keys](https://docs.whop.com/developer/payments/sell-software-with-license-keys.md)
>
> Give each buyer a key and check it before your software runs.

> [card] [Sell in an iOS app](https://docs.whop.com/elements/latest/payments/payment.md#swift)
>
> Build a payment form in SwiftUI with Whop Elements for Swift.

### Saved cards

> [card] [Save a card and charge it later](https://docs.whop.com/developer/guides/save-payment-methods.md)
>
> Save a card once, then charge it from your server.

> [card] [Send card details directly](https://docs.whop.com/developer/guides/card-details.md)
>
> Charge card details your own PCI-compliant systems hold.

## After the payment

> [card] [Refunds and disputes](https://docs.whop.com/developer/guides/refunds-and-disputes.md)
>
> Refund a payment and answer a dispute with evidence.

> [card] [Block risky payments](https://docs.whop.com/developer/guides/manage-fraud.md)
>
> Block, challenge, or review checkouts with your own rules.

## Test and launch

> [card] [Common payment errors](https://docs.whop.com/developer/payments/common-payment-errors.md)
>
> Why a payment failed and what to do about it.

> [card] [Go live with payments](https://docs.whop.com/developer/payments/go-live-with-payments.md)
>
> Move from the sandbox to production.

## More guides

* [Webhooks](https://docs.whop.com/developer/guides/webhooks.md)
* [Sandbox and test cards](https://docs.whop.com/developer/guides/sandbox.md)
* [Format tax IDs](https://docs.whop.com/developer/guides/tax-ids.md)
* [Core concepts](https://docs.whop.com/developer/concepts.md): product, variant, checkout configuration, payment, and membership
* [Payments API reference](https://docs.whop.com/api-reference/payments/payment)


## Related topics

- [Payments](https://docs.whop.com/elements/latest/payments/overview.md)
- [Payments API](https://docs.whop.com/api-reference/payments/payment.md)
- [Void Payment](https://docs.whop.com/api-reference/payments/void-payment.md)
