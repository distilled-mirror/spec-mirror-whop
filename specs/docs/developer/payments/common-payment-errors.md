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

# Common Payment Errors

> Find out why a Whop payment failed and how to fix it.

When a payment fails, the reason is on the payment. Read it there, then find what you see in the sections below.

Pick this if a charge failed, a buyer paid but got nothing, or checkout won't load. For authentication, permissions, rate limits, and webhook delivery, see [Fix common integration errors](https://docs.whop.com/developer/troubleshooting.md).

## Find out why a payment failed

[Retrieve the payment](https://docs.whop.com/api-reference/payments/retrieve-payment.md) and read these fields. The `payment.failed` webhook carries the same object.

| Field | What it tells you |
| - | - |
| `substatus` | The payment's state in one word, such as `succeeded`, `failed`, `blocked`, `past_due`, or `canceled`. |
| `failure_message` | Why the most recent attempt failed, in plain words. |
| `decline_code` | The normalized reason from the card issuer, such as `insufficient_funds`. |
| `payments_failed` | How many charge attempts have failed on this payment. |
| `next_payment_attempt_at` | When Whop retries automatically, or `null`. |
| `retryable` | Whether you can retry it by hand. |
| `recovery_url` | A Whop page where the buyer completes 3D Secure, when the bank asked for it. |

```typescript TypeScript theme={null}
const payment = await client.payments.retrieve({ id: "pay_xxxxxxxxxxxxx" });

console.log(payment.substatus, payment.decline_code, payment.failure_message);
```

```python Python theme={null}
payment = client.payments.retrieve("pay_xxxxxxxxxxxxx")

print(payment.substatus, payment.decline_code, payment.failure_message)
```

## The card was declined

A decline comes from the buyer's bank, not from Whop. `decline_code` says which kind.

| `decline_code` | What it means | What to do |
| - | - | - |
| `insufficient_funds` | The card doesn't have the money. | Ask the buyer to use another payment method. |
| `expired_card` | The card is past its expiry date. | Ask for a current card. |
| `invalid_cvc`, `invalid_card_number`, `invalid_zip` | The buyer typed a detail wrong. | Let them try again. A failed checkout reopens with the reason shown. |
| `authentication_required` | The bank wants the buyer to verify the payment. | Send them the payment's `recovery_url`. |
| `generic_decline`, `bank_declined`, `contact_issuer` | The bank refused without a reason. | Ask the buyer to call their bank or use another card. |
| `suspected_fraud`, `high_risk` | Security checks stopped the payment. | Don't retry the same card. Ask for another method. |
| `issuer_unavailable`, `processing_error` | A temporary fault. | Try again in a few minutes. |
| `test_mode_decline` | A test card was used in production. | Use a real card, or switch to the sandbox. |

[Payment decline codes explained](https://docs.whop.com/payments-and-billing/payment-issues/payment-decline-reasons.md) lists every code with wording you can show a buyer.

## A subscription renewal failed

Whop sends `payment.failed` and moves the membership to `past_due` while it retries.

* Read `next_payment_attempt_at` to see when the next automatic retry runs.
* When `retryable` is `true`, you can retry once by hand with `POST /payments/{id}/retry`.
* Decide whether `past_due` customers keep access. The membership stays `past_due` until a retry succeeds or the membership ends.
* When the retries are used up and the membership ends, you get `membership.updated`. Remove access then.

## The bank asked the buyer to verify the payment

For a charge the buyer isn't present for, such as a renewal or a saved card you charged, the bank can ask for 3D Secure. Whop sends `payment.requires_action`.

Send the buyer `data.recovery_url`. The buyer signs in to Whop and completes the check there. Opening the link doesn't charge the buyer. Afterward you get `payment.succeeded` or `payment.failed`.

`recovery_url` is `null` when recovery isn't available or your key lacks `member:basic:read`. It's never in list responses, so retrieve the payment to read it.

## The buyer paid but got nothing

The payment is `succeeded` but your order isn't fulfilled. The webhook is almost always the cause.

| Cause | Fix |
| - | - |
| You fulfill from the page the buyer lands on. | Fulfill from the `payment.succeeded` webhook. |
| The webhook has no `metadata`, so you can't match it to an order. | Create a checkout configuration with `metadata` for each order. |
| The webhook isn't reaching you, fails its signature check, or was turned off. | See [Troubleshoot webhook delivery](https://docs.whop.com/developer/troubleshooting.md#webhook-delivery). |

If one payment was fulfilled twice, your handler ran for a repeated delivery. [Webhooks](https://docs.whop.com/developer/guides/webhooks.md#delivery) explains how to skip repeats.

## Checkout won't load or won't complete

| What you see | Why | Fix |
| - | - | - |
| The Checkout element shows nothing | It failed to load. | Attach `onError`. It gives a `message` and a `code`. |
| The element errors for a variant you passed | The variant doesn't exist, isn't active, or belongs to another account. | Check the `plan_` ID and the account it was created on. |
| The buyer lands on your return page after failing | The return page is shown for every outcome. | Read the `status` query parameter. It can be `failed` or `canceled`. |
| "This checkout is no longer open" (`session_not_open`) | The checkout was already completed or closed. | Create a new checkout. |
| "This checkout is already being completed" (`confirm_in_progress`) | Two confirmations ran at once. | Don't retry. Wait for the webhook. |
| "This saved payment method can only be charged while the buyer is present" (`saved_payment_method_buyer_present`) | You charged a saved method off-session that needs the buyer. | Send `off_session: false` with a `return_url`. |
| A message that starts "This purchase must be at least" (`purchase_amount_below_minimum`) | The amount is under the minimum charge. | Raise the price. A paid variant charges at least 1.00 in its currency. |
| Apple Pay or Google Pay doesn't appear | The domain isn't registered, or you're in the sandbox. | See [Enable Apple Pay and Google Pay](https://docs.whop.com/payments/apple-pay.md). Wallets don't work in the sandbox. |

## It works in the sandbox but not in production

Sandbox and production share nothing. Products, variants, API keys, and webhooks made in one don't exist in the other. [Go live with payments](https://docs.whop.com/developer/payments/go-live-with-payments.md) lists what to recreate.

## Reproduce a failure in the sandbox

The [sandbox test cards](https://docs.whop.com/developer/guides/sandbox.md#test-cards) include one that declines, one that saves and then fails when charged later, and one that asks for 3D Secure.

## Next steps

> [card] [Fix common integration errors](https://docs.whop.com/developer/troubleshooting.md)
>
> Authentication, permissions, rate limits, and webhook delivery.

> [card] [Handle refunds and disputes](https://docs.whop.com/developer/guides/refunds-and-disputes.md)
>
> Refund a payment and answer a dispute.

> [card] [Block risky payments](https://docs.whop.com/developer/guides/manage-fraud.md)
>
> Stop fraudulent checkouts with your own payment rules.

> [card] [Payments API](https://docs.whop.com/api-reference/payments/payment)
>
> Every field on the payment object.


## Related topics

- [Payments](https://docs.whop.com/developer/payments/overview.md)
- [Go Live with Payments](https://docs.whop.com/developer/payments/go-live-with-payments.md)
- [Sell a Product](https://docs.whop.com/developer/payments/sell-a-product.md)
