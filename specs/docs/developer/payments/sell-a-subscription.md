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

# Sell a Subscription

> Set up recurring billing with the Whop API.

Whop runs the renewals, the retries, and the customer's billing page. Your server handles five webhook events and grants or removes access.

Pick this if you bill monthly, yearly, or on any fixed interval: a SaaS plan, a membership, a paid newsletter. For a single charge, [sell a product](https://docs.whop.com/developer/payments/sell-a-product.md) instead.

## Before you begin

* **A Whop account.** Build against the [sandbox](https://docs.whop.com/developer/guides/sandbox.md) first.
* **An API key** kept on your server.
* **A public webhook URL** subscribed to `membership.activated`, `membership.updated`, `payment.succeeded`, `payment.failed`, and `payment.requires_action`. See [Webhooks](https://docs.whop.com/developer/guides/webhooks.md).
* **A product.** Create one in the dashboard or with [Create Product](https://docs.whop.com/api-reference/products/create-product.md).

> [!NOTE]
>
> The examples use the field names from API version `2026-10-27-2` and later, such as `billing_type` and `variant_id`. Earlier versions call them `plan_type` and `plan_id`. See [Versioning](https://docs.whop.com/developer/api/versioning.md).

## How a subscription works

Buying a recurring variant creates a **membership**. The membership is the subscription: it holds the status, the renewal date, and your metadata. Each charge is a separate **payment**.

| Membership `status` | Customer has access | What it means |
| - | - | - |
| `trialing` | Yes | In a free trial. The first charge runs when it ends. |
| `active` | Yes | Paid and renewing. |
| `past_due` | Your choice | A renewal failed and Whop is retrying it. |
| `canceled`, `expired` | No | The subscription ended. |

## Start your first subscription

**1. Create a recurring price**

Create a variant with `billing_type` set to `renewal`. Whop charges `renewal_price` every `billing_period` days.

```bash cURL theme={null}
curl -X POST https://sandbox-api.whop.com/api/v1/variants \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxx",
    "product_id": "prod_xxxxxxxxxxxxx",
    "billing_type": "renewal",
    "renewal_price": 29.00,
    "billing_period": 30,
    "trial_period_days": 7,
    "currency": "usd"
  }'
```

```typescript TypeScript theme={null}
import { WhopClient, WhopEnvironment } from "@whop/sdk";

const client = new WhopClient({
  token: process.env.WHOP_API_KEY,
  environment: WhopEnvironment.Sandbox,
});

const variant = await client.variants.create({
  account_id: "biz_xxxxxxxxxxxxx",
  product_id: "prod_xxxxxxxxxxxxx",
  billing_type: "renewal",
  renewal_price: 29.0,
  billing_period: 30,
  trial_period_days: 7,
  currency: "usd",
});
```

```python Python theme={null}
import os
from whop_sdk import Whop, WhopEnvironment

client = Whop(
    token=os.environ["WHOP_API_KEY"],
    environment=WhopEnvironment.SANDBOX,
)

variant = client.variants.create(
    account_id="biz_xxxxxxxxxxxxx",
    product_id="prod_xxxxxxxxxxxxx",
    billing_type="renewal",
    renewal_price=29.0,
    billing_period=30,
    trial_period_days=7,
    currency="usd",
)
```

| Field | What it sets |
| - | - |
| `renewal_price` | The amount charged each billing period. |
| `billing_period` | Days between charges. Use `30` for monthly and `365` for yearly. |
| `trial_period_days` | Free days before the first charge. Leave it out for no trial. |
| `initial_price` | A separate amount for the first purchase. Leave it out for a plain subscription. |

Create one variant for each plan you offer, such as monthly and yearly, on the same product.

**2. Start the subscription at checkout**

Create a checkout configuration for the buyer and attach your own user ID as `metadata`. Whop copies it to the membership and to every payment, so each webhook tells you whose subscription it is.

```bash cURL theme={null}
curl -X POST https://sandbox-api.whop.com/api/v1/checkout_configurations \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxx",
    "variant_id": "plan_xxxxxxxxxxxxx",
    "metadata": { "user_id": "u_8421" },
    "redirect_url": "https://yoursite.com/welcome"
  }'
```

```typescript TypeScript theme={null}
const checkout = await client.checkoutConfigurations.create({
  account_id: "biz_xxxxxxxxxxxxx",
  variant_id: "plan_xxxxxxxxxxxxx",
  metadata: { user_id: "u_8421" },
  redirect_url: "https://yoursite.com/welcome",
});
```

```python Python theme={null}
checkout = client.checkout_configurations.create(
    account_id="biz_xxxxxxxxxxxxx",
    variant_id="plan_xxxxxxxxxxxxx",
    metadata={"user_id": "u_8421"},
    redirect_url="https://yoursite.com/welcome",
)
```

Send the buyer to the response's `purchase_url`, or pass its `ch_` ID to the [Checkout element](https://docs.whop.com/developer/guides/embed-checkout.md) to keep them on your page.

**3. Grant access when the membership activates**

Whop sends `membership.activated` when the membership becomes valid. Store the membership's `id` against your user, then turn their access on. The `id` starts with `mem_`.

```typescript theme={null}
if (event.type === "membership.activated") {
  const membership = event.data;
  await grantAccess(membership.metadata?.user_id, membership.id);
}
```

Verify the signature first, as in [Webhooks](https://docs.whop.com/developer/guides/webhooks.md). Don't grant access from the page the buyer lands on.

**4. Update access when billing changes**

Whop charges each renewal. Handle these events:

| Event | What happened | What to do |
| - | - | - |
| `payment.succeeded` | A charge went through. `billing_reason` is `subscription_cycle` for a renewal. | Record the payment. Access continues. |
| `payment.failed` | A renewal failed. | Tell the customer. Read `decline_code` and `failure_message`. |
| `payment.requires_action` | The bank wants the buyer to verify the charge. | Send the buyer `data.recovery_url`. |
| `membership.updated` | The membership changed: it went invalid, a cancellation was scheduled or undone, or billing was edited. | Read `status` and update access. |

Don't count renewals yourself. Webhooks can arrive out of order, so trust the membership's `status`. When you're unsure, read the membership again with [Retrieve Membership](https://docs.whop.com/api-reference/memberships/retrieve-membership.md).

**5. Let the customer cancel**

Cancel at the end of the paid period so the customer keeps what they paid for:

```typescript TypeScript theme={null}
await client.memberships.update({
  id: "mem_xxxxxxxxxxxxx",
  cancel_at_period_end: true,
});
```

```python Python theme={null}
client.memberships.update(
    "mem_xxxxxxxxxxxxx",
    cancel_at_period_end=True,
)
```

Don't use `memberships.cancel` for this. It ends access immediately. To let customers manage billing themselves, link them to the membership's `manage_url`.

[Pause, cancel, or change a subscription](https://docs.whop.com/developer/guides/memberships.md) covers pausing, restoring a cancellation, adding free days, and changing the renewal date.

## Test it in the sandbox

Use the [sandbox test cards](https://docs.whop.com/developer/guides/sandbox.md#test-cards). To test a failed renewal, subscribe with `4000 0000 0000 0341`. This card saves at checkout and fails when Whop charges it later.

Check each of these before you go live:

* `membership.activated` grants access to the right user.
* A canceled membership loses access at the end of its period, not before.
* A failed renewal reaches your `payment.failed` handler and the customer is told.
* The same event delivered twice changes nothing the second time.

Then follow [Go live with payments](https://docs.whop.com/developer/payments/go-live-with-payments.md).

## Common errors

| What you see | Why | Fix |
| - | - | - |
| The API rejects `billing_type` or `variant_id` | Your API key or request is pinned to a version before `2026-10-27-2`. | Send `Api-Version-Date` with a later version, or use `plan_type` and `plan_id`. |
| A customer kept access after canceling | You only handle `membership.activated`. | Handle `membership.updated` and read `status`. |
| A customer lost access on the day they canceled | You called `memberships.cancel`, which ends access immediately. | Send `cancel_at_period_end: true` with `memberships.update`. |
| A renewal failed and nobody knew | You don't handle `payment.failed`. | Handle it and message the customer. Use `recovery_url` when it's present. |
| No event arrived after a pause or resume | Pausing and resuming don't change `status`, so no activation event fires. | Retrieve the membership after the call. |
| The webhook has no `metadata` | The buyer used the variant's link directly, not your checkout configuration. | Create a checkout configuration for each buyer. |

## Next steps

> [card] [Pause, cancel, or change a subscription](https://docs.whop.com/developer/guides/memberships.md)
>
> Every action on a running subscription.

> [card] [Save a card and charge it later](https://docs.whop.com/developer/guides/save-payment-methods.md)
>
> Charge a saved payment method from your server.

> [card] [Common payment errors](https://docs.whop.com/developer/payments/common-payment-errors.md)
>
> Why a payment failed and what to do about it.


## Related topics

- [Sell a Product](https://docs.whop.com/developer/payments/sell-a-product.md)
- [Sell Software with License Keys](https://docs.whop.com/developer/payments/sell-software-with-license-keys.md)
- [Payments](https://docs.whop.com/developer/payments/overview.md)
