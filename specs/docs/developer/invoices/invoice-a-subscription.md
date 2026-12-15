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

# Invoice a Subscription

> Start a subscription from an invoice with the Whop API.

Put a recurring variant on an invoice to start a subscription when the customer pays it. Whop then renews the subscription once per billing period. The examples use the client and API version from [Send an invoice](https://docs.whop.com/developer/guides/invoices.md#before-you-begin).

## How the invoice bills and renews

1. **The invoice bills the first period and any upfront fee.** A recurring item must belong to a product and has a quantity of 1. From API version `2026-11-11`, its first invoice bills `initial_price` plus `renewal_price`. Paying starts the first paid billing period immediately, unless the variant has a [free trial](#start-with-a-free-trial). In the dashboard, a custom recurring item has an optional **Upfront fee** field. The line item's `initial_price` states that one-time part of `unit_amount`, and the invoice page, email, and PDF list it on its own **Upfront fee** line.
2. **Paying the invoice starts the subscription,** whether Whop charges the saved payment method on issue or the customer pays through the `checkout_link`. The checkout states the renewal amount, including the invoice's buyer fee, and how often it renews.
3. **Each renewal is collected the way you chose when you issued or sent the invoice.** A renewal bills only the recurring items, with the invoice's buyer fee, at each variant's renewal price when you issued the invoice. That price differs from the price saved on the draft if the variant's price changed after you saved the items.

Pass `collection_method` to [Issue Invoice](https://docs.whop.com/api-reference/invoices/issue-invoice.md) or [Send Invoice](https://docs.whop.com/api-reference/invoices/send-invoice.md). A scheduled send applies the `collection_method` you scheduled it with. The draft shows that value as `scheduled_collection_method`.

| `collection_method` | Each renewal |
| - | - |
| `charge_automatically` | Charges the payment method that paid the invoice: the draft's `payment_method_id`, or the one the customer pays the invoice link with. The default. |
| `send_invoice` | Issues a new numbered invoice due on the renewal date, and emails it with its payment link and reminders to the latest invoice's `recipient_emails` |

`send_invoice` needs at least one `recipient_emails` address and isn't available for invoices billed to a business. While it applies, the invoice's last recipient can't be removed. An invoice with no recurring item refuses `collection_method`. Paying the first invoice by card keeps `send_invoice`.

Each renewal is its own payment, with its own `pay_` ID and `payment.*` webhooks. A `charge_automatically` renewal isn't a numbered invoice, so it doesn't appear in List Invoices. A `send_invoice` renewal does appear there, and Whop doesn't charge it automatically. Until the customer pays through that invoice's `checkout_link`, the subscription stays `past_due` and the customer keeps access.

To stop renewals, [cancel the membership](https://docs.whop.com/api-reference/memberships/cancel-membership.md). An open renewal invoice's `checkout_link` then stops working.

To find the subscription, [retrieve the invoice as a payment](https://docs.whop.com/api-reference/payments/retrieve-payment.md) and read its `membership_id`, which needs `member:basic:read`.

### Start with a free trial

An invoice honors a recurring variant's `trial_period_days`, as checkout does. The first invoice bills only the variant's `initial_price`. Paying it starts the trial, and the first renewal bills `renewal_price` when the trial ends. Invoices created before 2026-11-16 17:00 UTC bill the first period and skip the trial.

* A customer who already had a subscription to the variant gets no trial. Their first invoice bills `initial_price` plus `renewal_price`. Renewal invoices never start a trial.
* To give a returning customer the variant's trial, send them a [checkout link](https://docs.whop.com/api-reference/checkout-configurations/checkout-configuration) created with `trial_eligibility` set to `always`.
* For a custom recurring item, set `variant.trial_period_days`. An item-level `trial_period_days` is refused.
* Every recurring item on the invoice needs the same trial length.
* When the invoice charges nothing, issue or send it with a `payment_method_id` to start the trial right away, or with `collection_method: "send_invoice"`.
* In the dashboard, a custom recurring item has a **Free trial days** field. A product's billing plan shows its own trial.

### Stop after a set number of payments

To bill a fixed payment plan, such as six monthly payments, set `split_pay_required_payments` on the recurring variant, from 2 to 115. The invoice is the first payment, including any upfront fee. For example, a $75 upfront fee with three $40 installments bills $115, then $40, then \$40. Whop stops renewing after that many payments, and the membership stays active. Before then, you can cancel the subscription but the customer can't. Leave `split_pay_required_payments` unset to renew until the subscription is canceled.

## Next steps

> [card] [Send an invoice](https://docs.whop.com/developer/guides/invoices.md)
>
> Create a draft, issue it, and collect payment.

> [card] [Email and schedule an invoice](https://docs.whop.com/developer/invoices/email-and-schedule-an-invoice.md)
>
> Email an invoice now or later, and send reminders.

> [card] [Track and manage invoices](https://docs.whop.com/developer/invoices/track-and-manage-invoices.md)
>
> Statuses, webhooks, PDFs, and voiding or deleting an invoice.

> [card] [Invoices API reference](https://docs.whop.com/api-reference/invoices/create-invoice.md)
>
> Every invoice endpoint, parameter, and response field.


## Related topics

- [Send an Invoice](https://docs.whop.com/developer/guides/invoices.md)
- [Migrate from Legacy Invoices](https://docs.whop.com/developer/guides/migrate-from-legacy-invoices.md)
- [Track and Manage Invoices](https://docs.whop.com/developer/invoices/track-and-manage-invoices.md)
