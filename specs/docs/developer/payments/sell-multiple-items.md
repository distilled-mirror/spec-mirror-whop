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

# Sell Multiple Items in One Checkout

> Build a cart checkout with line items.

Let a buyer pay for several products in one checkout. You send Whop a list of variants and quantities, Whop prices the list as one charge, and the payment comes back with one line item for each variant.

Pick this if you run a store with a cart. If each purchase is a single item, [sell a product](https://docs.whop.com/developer/payments/sell-a-product.md) instead.

## Before you begin

You need:

* A product and a variant for everything you sell. [Sell a product](https://docs.whop.com/developer/payments/sell-a-product.md) shows how to create both.
* An API key with `payment:charge` if your server prices or charges the cart.
* Your site, where the cart checkout runs. A Whop checkout link sells one variant, so a cart uses the Checkout element or your own checkout.

## Choose how to check out

| | Checkout element | Your own checkout |
| - | - | - |
| Who draws the checkout | Whop | You |
| Where the cart goes | `items` on the element | `line_items` on the API |
| Who charges | Whop | Your server, with `POST /payments` |
| Pick it when | You want the fastest path | You need your own cart page, totals, and button |

The two paths name the same thing differently. The element takes `items`, and each entry has a `plan`. The API takes `line_items`, and each entry has a `variant_id`. Both hold a variant ID, which starts with `plan_`.

## Check out with the Checkout element

Pass the cart as `items`. Whop validates the whole cart, prices it, and collects the payment.

```html theme={null}
<script src="https://cdn.whop.com/elements/amber/elements.js" data-whop-elements></script>
<script type="module">
  const checkout = window.WhopElements().checkout.create({
    items: [
      { plan: "plan_xxxxxxxxxxxxx", quantity: 2 },
      { plan: "plan_yyyyyyyyyyyyy" },
    ],
  });
</script>
```

`quantity` defaults to 1. The cart is fixed when the element is created. To change it, create the element again with the new `items`.

[Add checkout to your site](https://docs.whop.com/developer/guides/embed-checkout.md) shows how to mount the element, and the [Checkout element reference](https://docs.whop.com/elements/latest/checkout/overview) lists every option.

## Price and charge the cart yourself

Use this path when you draw your own checkout.

**1. Quote the cart**

Send the cart to `POST /payment_quotes`. The quote returns the subtotal, tax, and total for each line and for the whole cart.

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/payment_quotes \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxx",
    "line_items": [
      { "variant_id": "plan_xxxxxxxxxxxxx", "quantity": 2 },
      { "variant_id": "plan_yyyyyyyyyyyyy" }
    ],
    "shipping_address": { "country": "US", "state": "CA", "postal_code": "94107" }
  }'
```

```typescript TypeScript theme={null}
import { WhopClient } from "@whop/sdk";

const client = new WhopClient({ token: process.env.WHOP_API_KEY });

const quote = await client.paymentQuotes.create({
  account_id: "biz_xxxxxxxxxxxxx",
  line_items: [
    { variant_id: "plan_xxxxxxxxxxxxx", quantity: 2 },
    { variant_id: "plan_yyyyyyyyyyyyy" },
  ],
  shipping_address: { country: "US", state: "CA", postal_code: "94107" },
});

console.log(quote.id, quote.total);
```

```python Python theme={null}
import os
from whop_sdk import Whop

client = Whop(token=os.environ["WHOP_API_KEY"])

quote = client.payment_quotes.create(
    account_id="biz_xxxxxxxxxxxxx",
    line_items=[
        {"variant_id": "plan_xxxxxxxxxxxxx", "quantity": 2},
        {"variant_id": "plan_yyyyyyyyyyyyy"},
    ],
    shipping_address={"country": "US", "state": "CA", "postal_code": "94107"},
)

print(quote.id, quote.total)
```

```json Response theme={null}
{
  "id": "pq_xxxxxxxxxxxxx",
  "currency": "usd",
  "subtotal": { "currency": "usd", "amount": "29.00" },
  "tax_amount": { "currency": "usd", "amount": "0.00" },
  "total": { "currency": "usd", "amount": "29.00" },
  "tax_status": "calculated",
  "located_by": "shipping_address",
  "expires_at": "2026-12-11T18:45:19.792Z",
  "line_items": [
    { "variant_id": "plan_xxxxxxxxxxxxx", "quantity": 2, "total": { "currency": "usd", "amount": "20.00" } },
    { "variant_id": "plan_yyyyyyyyyyyyy", "quantity": 1, "total": { "currency": "usd", "amount": "9.00" } }
  ]
}
```

Send `shipping_address` for physical goods, because that's where tax is calculated. For digital goods, send the billing `address` instead. If you collect tax and send neither, the quote fails with `quote_location_required`. Add `promo_code` to apply a code the buyer typed.

Show the buyer `line_items`, `tax_amount`, and `total` from the response. Keep the quote's `id`, which starts with `pq_`. A quote can be charged once, before its `expires_at`, which is 30 minutes after you create it.

**2. Charge the quote**

Create the payment with the quote's `id` and the buyer's payment details. The payment charges exactly what the quote priced, so you don't send the cart again.

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/payments \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxx",
    "quote_id": "pq_xxxxxxxxxxxxx",
    "confirmation_token": "ctok_xxxxxxxxxxxxxx",
    "shipping_address": {
      "name": "Ada Lovelace",
      "line1": "1 Market St",
      "city": "San Francisco",
      "state": "CA",
      "postal_code": "94107",
      "country": "US"
    },
    "metadata": { "order_id": "order_1042" }
  }'
```

```typescript TypeScript theme={null}
const payment = await client.payments.create(
  {
    account_id: "biz_xxxxxxxxxxxxx",
    quote_id: "pq_xxxxxxxxxxxxx",
    confirmation_token: "ctok_xxxxxxxxxxxxxx",
    shipping_address: {
      name: "Ada Lovelace",
      line1: "1 Market St",
      city: "San Francisco",
      state: "CA",
      postal_code: "94107",
      country: "US",
    },
    metadata: { order_id: "order_1042" },
  },
  { idempotencyKey: crypto.randomUUID() },
);
```

```python Python theme={null}
import uuid

payment = client.payments.create(
    account_id="biz_xxxxxxxxxxxxx",
    quote_id="pq_xxxxxxxxxxxxx",
    confirmation_token="ctok_xxxxxxxxxxxxxx",
    shipping_address={
        "name": "Ada Lovelace",
        "line1": "1 Market St",
        "city": "San Francisco",
        "state": "CA",
        "postal_code": "94107",
        "country": "US",
    },
    metadata={"order_id": "order_1042"},
    request_options={"additional_headers": {"Idempotency-Key": str(uuid.uuid4())}},
)
```

The payment must ship to the same country, state, and postal code as the quote. [Build your own checkout](https://docs.whop.com/developer/guides/payment-elements.md) shows how to collect the payment details and get a confirmation token.

The response is the payment as created, not its outcome. Wait for the webhook before you fulfill.

## Fulfill each line item

Fulfill when your server receives `payment.succeeded`. A cart is one payment, and its `line_items` list what the buyer bought.

```typescript theme={null}
if (event.type === "payment.succeeded") {
  for (const item of event.data.line_items) {
    await fulfillItem({
      orderId: event.data.metadata?.order_id,
      variantId: item.variant_id,
      quantity: item.quantity,
    });
  }
}
```

| Field | What it tells you |
| - | - |
| `id` | The line item's ID, which starts with `li_`. You need it to ship or refund the item. |
| `variant_id`, `product_id` | What was bought. |
| `sku` | The variant's stock keeping unit, if you set one. |
| `quantity` | How many units were bought. |
| `subtotal` | The price for the full quantity. Discounts and tax aren't included. |
| `shippable_quantity` | How many units are left to ship. |

[Sell a product](https://docs.whop.com/developer/payments/sell-a-product.md#sell-your-first-product) has the full webhook handler.

## What can share a cart

Whop checks the whole cart and refuses it with a `400` if the items can't be charged together. The error's `message` starts with the code shown here, such as `multi_item_currency_mismatch: every item must use the same currency`.

A cart can mix one-time and recurring variants, and paid and free ones.

| Rule | Message starts with |
| - | - |
| At most 50 different variants. | `multi_item_limit_exceeded` |
| Each variant appears once. Use `quantity` for more units. | `duplicate_cart_item` |
| A quantity above 1 needs a variant that allows multiple quantities. | `You can only purchase one per order` |
| Every variant belongs to a product. | `multi_item_access_pass_required` |
| Every variant belongs to the same account. | `multi_item_seller_mismatch` |
| Every variant uses the same currency. | `multi_item_currency_mismatch` |
| Recurring variants share one billing period. | `multi_item_billing_period_mismatch` |
| Recurring variants share one trial length. | `multi_item_trial_period_mismatch` |
| Every variant grants access for the same length of time. | `multi_item_expiration_mismatch` |
| Every variant uses the same tax treatment. | `multi_item_tax_mismatch` |
| A cart that collects tax uses Whop Tax. | `multi_item_tax_unsupported` |
| The variants share at least one payment method. | `multi_item_payment_methods_disjoint` |
| Every product has enough inventory. | `multi_item_inventory_unavailable` |
| At least one variant has a price. | `multi_item_free_unsupported` |

These variants can't go in a cart at all: waitlist variants, installment variants, variants with a start date, invoice variants, and variants with custom fields or a password.

## Test it in the sandbox

Run the flow against `https://sandbox-api.whop.com/api/v1` with the [sandbox test cards](https://docs.whop.com/developer/guides/sandbox.md#test-cards).

Check each of these before you go live:

* A cart with two variants produces one payment with two line items.
* The total the buyer saw matches the payment's total, with tax.
* Every line item is fulfilled once, even when the webhook arrives twice.
* A cart that breaks a rule shows the buyer a clear message.

## Next steps

> [card] [Add checkout to your site](https://docs.whop.com/developer/guides/embed-checkout.md)
>
> Mount the Checkout element on your page.

> [card] [Build your own checkout](https://docs.whop.com/developer/guides/payment-elements.md)
>
> Collect payment details and charge from your server.

> [card] [Create promo codes](https://docs.whop.com/developer/payments/create-promo-codes.md)
>
> Discount a cart at checkout.

> [card] [Handle refunds and disputes](https://docs.whop.com/developer/guides/refunds-and-disputes.md)
>
> Refund a payment after the sale.


## Related topics

- [Sell a Product](https://docs.whop.com/developer/payments/sell-a-product.md)
- [Checkout](https://docs.whop.com/elements/latest/checkout/overview.md)
- [Create Promo Codes](https://docs.whop.com/developer/payments/create-promo-codes.md)
