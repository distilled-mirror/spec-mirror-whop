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

# Sell a Product

> Take a one-time payment with the Whop API.

Create a product and a price, send the buyer to a Whop checkout, and fulfill the order when Whop tells your server the payment succeeded.

Pick this if you sell something with a single price: a download, a course, a ticket, a credit pack, or a lifetime license. If you bill on a schedule, [sell a subscription](https://docs.whop.com/developer/payments/sell-a-subscription.md) instead.

## Before you begin

* **A Whop account.** Build against the [sandbox](https://docs.whop.com/developer/guides/sandbox.md) first. It has its own dashboard, API keys, and test cards.
* **An API key.** Create one in your dashboard's developer settings. Keep it on your server.
* **A public webhook URL.** Whop rejects `localhost`, so use a tunnel in development. See [Webhooks](https://docs.whop.com/developer/guides/webhooks.md).

> [!NOTE]
>
> The examples use the field names from API version `2026-10-27-2` and later, such as `billing_type` and `variant_id`. Earlier versions call them `plan_type` and `plan_id`. See [Versioning](https://docs.whop.com/developer/api/versioning.md).

## Sell your first product

**1. Create a product**

A product is what the customer buys. It needs only a title.

```bash cURL theme={null}
curl -X POST https://sandbox-api.whop.com/api/v1/products \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxx",
    "title": "Interior Deep Clean Guide"
  }'
```

```typescript TypeScript theme={null}
import { WhopClient, WhopEnvironment } from "@whop/sdk";

const client = new WhopClient({
  token: process.env.WHOP_API_KEY,
  environment: WhopEnvironment.Sandbox,
});

const product = await client.products.create({
  account_id: "biz_xxxxxxxxxxxxx",
  title: "Interior Deep Clean Guide",
});
```

```python Python theme={null}
import os
from whop_sdk import Whop, WhopEnvironment

client = Whop(
    token=os.environ["WHOP_API_KEY"],
    environment=WhopEnvironment.SANDBOX,
)

product = client.products.create(
    account_id="biz_xxxxxxxxxxxxx",
    title="Interior Deep Clean Guide",
)
```

Keep the product's `id`. It starts with `prod_`.

**2. Set the price**

A variant is one way to buy the product: its price and how it bills. For a single charge, set `billing_type` to `one_time`.

```bash cURL theme={null}
curl -X POST https://sandbox-api.whop.com/api/v1/variants \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxx",
    "product_id": "prod_xxxxxxxxxxxxx",
    "billing_type": "one_time",
    "initial_price": 49.00,
    "currency": "usd"
  }'
```

```typescript TypeScript theme={null}
const variant = await client.variants.create({
  account_id: "biz_xxxxxxxxxxxxx",
  product_id: "prod_xxxxxxxxxxxxx",
  billing_type: "one_time",
  initial_price: 49.0,
  currency: "usd",
});
```

```python Python theme={null}
variant = client.variants.create(
    account_id="biz_xxxxxxxxxxxxx",
    product_id="prod_xxxxxxxxxxxxx",
    billing_type="one_time",
    initial_price=49.0,
    currency="usd",
)
```

The response includes the variant's `id`, which starts with `plan_`, and a `purchase_url`:

```json theme={null}
{
  "id": "plan_xxxxxxxxxxxxxx",
  "billing_type": "one_time",
  "initial_price": 49.0,
  "currency": "usd",
  "purchase_url": "https://whop.com/checkout/plan_xxxxxxxxxxxxxx"
}
```

`initial_price` is in the variant's currency, so `49.00` with `usd` charges \$49. A paid variant charges at least 1.00.

**3. Send the buyer to checkout**

The variant's `purchase_url` is a hosted checkout. Link to it when you don't need to know which order a payment belongs to. To match each payment to one of your orders, create a checkout configuration for the order and attach `metadata`. Whop copies the metadata to the payment and to every webhook about the payment.

```bash cURL theme={null}
curl -X POST https://sandbox-api.whop.com/api/v1/checkout_configurations \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxx",
    "variant_id": "plan_xxxxxxxxxxxxx",
    "metadata": { "order_id": "1042" },
    "redirect_url": "https://yoursite.com/thanks"
  }'
```

```typescript TypeScript theme={null}
const checkout = await client.checkoutConfigurations.create({
  account_id: "biz_xxxxxxxxxxxxx",
  variant_id: "plan_xxxxxxxxxxxxx",
  metadata: { order_id: "1042" },
  redirect_url: "https://yoursite.com/thanks",
});
```

```python Python theme={null}
checkout = client.checkout_configurations.create(
    account_id="biz_xxxxxxxxxxxxx",
    variant_id="plan_xxxxxxxxxxxxx",
    metadata={"order_id": "1042"},
    redirect_url="https://yoursite.com/thanks",
)
```

The response has an `id` that starts with `ch_` and its own `purchase_url`. Redirect the buyer there.

For a wire-only checkout in USD, [enable both US and international bank wires](https://docs.whop.com/api-reference/checkout-configurations/checkout-configuration#accept-us-and-international-bank-wires) so buyers outside the US can pay.

To keep the buyer on your own page, pass the same `ch_` ID to the [Checkout element](https://docs.whop.com/developer/guides/embed-checkout.md). [Choose your checkout](https://docs.whop.com/developer/payments/overview.md#choose-your-checkout) compares every option.

**4. Fulfill the order from a webhook**

Deliver the product when your server receives `payment.succeeded`. Never fulfill from the page the buyer lands on, because anyone can open that URL.

```typescript theme={null}
import { unwrapWebhook } from "@whop/sdk/helpers";
import type { Whop } from "@whop/sdk";

export async function POST(request: Request): Promise<Response> {
  const payload = await request.text();
  const headers = Object.fromEntries(request.headers);

  const event = unwrapWebhook<{ type: string; data: Whop.Payment }>(payload, {
    headers,
    key: process.env.WHOP_WEBHOOK_SECRET!,
  });

  if (event.type === "payment.succeeded") {
    await fulfillOrder(event.data.metadata?.order_id, event.data.id);
  }

  return new Response("OK", { status: 200 });
}
```

[Webhooks](https://docs.whop.com/developer/guides/webhooks.md) has the Python and Go versions, and the rules for signatures, retries, and duplicate deliveries.

**5. Show the buyer the result**

After checkout, Whop sends the buyer to your `redirect_url`. On that page, show the order's state from your own database, which your webhook handler updated.

With the Checkout element, the buyer returns to your `returnUrl` after a success or a failure. [Add checkout to your site](https://docs.whop.com/developer/guides/embed-checkout.md) shows how to read the result.

## Test it in the sandbox

Run the whole flow against `https://sandbox-api.whop.com/api/v1` with the [sandbox test cards](https://docs.whop.com/developer/guides/sandbox.md#test-cards). Try a card that succeeds, a card that's declined, and a card that asks for 3D Secure. Apple Pay, Google Pay, and bank debits don't work in the sandbox.

Check each of these before you go live:

* A successful payment reaches your webhook with your `metadata`, and the order is fulfilled once.
* A declined payment fulfills nothing.
* The same webhook delivered twice doesn't fulfill the order twice.

Then follow [Go live with payments](https://docs.whop.com/developer/payments/go-live-with-payments.md).

## Common errors

| What you see | Why | Fix |
| - | - | - |
| The API rejects `billing_type` or `variant_id` | Your API key or request is pinned to a version before `2026-10-27-2`. | Send `Api-Version-Date` with a later version, or use `plan_type` and `plan_id`. |
| The buyer paid but nothing was fulfilled | You fulfill from the redirect page, or the webhook isn't reaching you. | Fulfill from `payment.succeeded`. Check the webhook's deliveries in the dashboard. |
| The payment failed | The card was declined. | Read `failure_message` and `decline_code` on the payment. See [Common payment errors](https://docs.whop.com/developer/payments/common-payment-errors.md). |
| The thank-you page shows for a failed payment | The return page didn't check `status`. | Branch on `status` and read the order from your database. |

For webhook signature failures and duplicate deliveries, see [Troubleshoot webhook delivery](https://docs.whop.com/developer/troubleshooting.md#webhook-delivery).

## Next steps

> [card] [Add checkout to your site](https://docs.whop.com/developer/guides/embed-checkout.md)
>
> Keep the buyer on your own page with the Checkout element.

> [card] [Handle refunds and disputes](https://docs.whop.com/developer/guides/refunds-and-disputes.md)
>
> Refund a payment and respond when a buyer disputes one.

> [card] [Sell a subscription](https://docs.whop.com/developer/payments/sell-a-subscription.md)
>
> Bill the customer on a schedule instead of once.


## Related topics

- [Sell a Subscription](https://docs.whop.com/developer/payments/sell-a-subscription.md)
- [Sell Software with License Keys](https://docs.whop.com/developer/payments/sell-software-with-license-keys.md)
- [Sell Multiple Items in One Checkout](https://docs.whop.com/developer/payments/sell-multiple-items.md)
