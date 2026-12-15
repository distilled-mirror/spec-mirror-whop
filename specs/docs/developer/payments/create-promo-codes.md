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

# Create Promo Codes

> Create discount codes with the Whop API.

A promo code is a discount a buyer enters at checkout. You create one for an account, choose what it takes off and who can redeem it, then put it on a checkout link or the Checkout element.

Pick this if you run discounts from your own code: a launch offer, a code per creator, or a win-back offer for past customers. To create codes by hand, use the [dashboard](https://docs.whop.com/manage-your-business/growth-marketing/promo-codes.md) instead.

## Before you begin

* **An API key** with the permissions for the calls you make: `promo_code:create`, `promo_code:basic:read`, `promo_code:update`, and `promo_code:delete`. See [Permissions](https://docs.whop.com/developer/guides/permissions.md).
* **A product and a variant** to discount. [Sell a product](https://docs.whop.com/developer/payments/sell-a-product.md) creates both.

> [!NOTE]
>
> The examples use `variant_ids`, the field name from API version `2026-10-27-2` and later. Earlier versions call it `plan_ids`. See [Versioning](https://docs.whop.com/developer/api/versioning.md).

## Create a discount

Send `code`, `promo_type`, and `amount_off`. Then set a use limit: pass `stock`, or set `unlimited_stock` to `true`. The API rejects a code with neither.

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/promo_codes \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxx",
    "code": "SUMMER25",
    "promo_type": "percentage",
    "amount_off": 25,
    "promo_duration_months": 3,
    "product_id": "prod_xxxxxxxxxxxxx",
    "stock": 200,
    "one_per_customer": true,
    "new_users_only": true,
    "expires_at": "2026-12-31T23:59:59.000Z"
  }'
```

```typescript TypeScript theme={null}
import { WhopClient } from "@whop/sdk";

const client = new WhopClient({ token: process.env.WHOP_API_KEY });

const promoCode = await client.promoCodes.create({
  account_id: "biz_xxxxxxxxxxxxx",
  code: "SUMMER25",
  promo_type: "percentage",
  amount_off: 25,
  base_currency: "usd",
  promo_duration_months: 3,
  product_id: "prod_xxxxxxxxxxxxx",
  stock: 200,
  one_per_customer: true,
  new_users_only: true,
  expires_at: "2026-12-31T23:59:59.000Z",
});
```

```python Python theme={null}
import os
from whop_sdk import Whop

client = Whop(token=os.environ["WHOP_API_KEY"])

promo_code = client.promo_codes.create(
    account_id="biz_xxxxxxxxxxxxx",
    code="SUMMER25",
    promo_type="percentage",
    amount_off=25,
    base_currency="usd",
    promo_duration_months=3,
    product_id="prod_xxxxxxxxxxxxx",
    stock=200,
    one_per_customer=True,
    new_users_only=True,
    expires_at="2026-12-31T23:59:59.000Z",
)
```

The response is the promo code. Its `id` starts with `promo_`, and its `status` is `active`, so buyers can redeem it immediately. Whop stores `code` in lowercase and matches what a buyer types regardless of case. The API refuses a code that matches another active code on the account.

### Choose the discount

| `promo_type` | `amount_off` | Example |
| - | - | - |
| `percentage` | A number from 1 to 100 | `25` takes 25% off |
| `flat_amount` | An amount in `base_currency` | `5` with `usd` takes \$5.00 off |

`base_currency` defaults to the currency of the account's country, or `usd`. The API accepts a request without `base_currency`, `new_users_only`, or `promo_duration_months`, but the TypeScript and Python SDKs require all three, so pass them in SDK calls.

> [!WARNING]
>
> You send a percentage as a whole number and read it back as a fraction. A code created with `amount_off: 25` returns `amount_off: 0.25`.

### Choose how long it lasts

`promo_duration_months` sets how many billing cycles get the discount. The response reports the result as `duration`.

| `promo_duration_months` | `duration` | What the buyer gets |
| - | - | - |
| `0` (default) | `forever` | The discount on every payment |
| `1` | `once` | The discount on the first payment only |
| Any higher number | `repeating` | The discount on that many payments |

### Limit where and who

Every field here is optional, except that a code needs `stock` or `unlimited_stock`.

| Field | What it does |
| - | - |
| `product_id` | Restricts the code to one product. |
| `variant_ids` | Restricts the code to these variants. With `product_id`, each variant must belong to that product. |
| `stock` | How many times the code can be used. |
| `unlimited_stock` | Removes the use limit. |
| `one_per_customer` | Lets each customer redeem the code once. |
| `new_users_only` | Restricts the code to buyers with no earlier membership on the account. |
| `churned_users_only` | Restricts the code to customers whose earlier membership was canceled or expired. |
| `existing_memberships_only` | Reserves the code for cancelation discounts. A buyer can't redeem it at checkout, and Apply promo code to membership refuses it. |
| `expires_at` | An ISO 8601 timestamp. The code stops working after it. |

## Apply the code at checkout

A buyer can type the code into the promo field at checkout. To apply it for them, pass it one of these ways.

| Where | How |
| - | - |
| A checkout link | Add `promoCode` to the URL: `https://whop.com/checkout/plan_xxxxxxxxxxxxx?promoCode=SUMMER25`. |
| The Checkout element | Pass the `promoCode` option. |
| A charge from your server | Send `promo_code` or `promo_code_id` on [Create payment](https://docs.whop.com/api-reference/payments/create-payment.md), not both. |
| A membership that already exists | Call [Apply promo code to membership](https://docs.whop.com/api-reference/memberships/apply-promo-code-to-membership.md). |

A checkout configuration has no promo code field. To use a code with one, pass `promoCode` to the Checkout element beside `checkoutConfiguration`:

```tsx theme={null}
<Checkout
  checkoutConfiguration="ch_xxxxxxxxxxxxx"
  promoCode="SUMMER25"
  returnUrl="https://yoursite.com/checkout/return"
>
  <CheckoutElement />
</Checkout>
```

The element shows the discounted price from the start, and the buyer can still change or remove the code. A code that's expired or invalid opens the checkout at full price and shows the reason on the promo row. See the [Checkout element options](https://docs.whop.com/elements/latest/checkout/overview).

A server-side charge with a code the purchase can't use fails with the error code `promo_invalid`, and the message says why. A `promo_code_id` that doesn't exist or isn't active returns a `404`.

To discount a subscriber who already pays, apply the code to their membership. The call needs the `member:manage` permission:

```bash theme={null}
curl -X POST https://api.whop.com/api/v1/memberships/mem_xxxxxxxxxxxxx/apply_promo_code \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "promo_code": "SUMMER25" }'
```

The membership must be `active` or `trialing`, have no promo code yet, and have one recurring item. The discount applies to the next invoice.

## List your codes

List an account's codes, newest first. Filter with `status`, `product_ids`, `variant_ids`, `created_after`, and `created_before`.

```typescript TypeScript theme={null}
const promoCodes = await client.promoCodes.list({
  account_id: "biz_xxxxxxxxxxxxx",
  status: "active",
});

for await (const promoCode of promoCodes) {
  console.log(promoCode.code, promoCode.uses);
}
```

```python Python theme={null}
for promo_code in client.promo_codes.list(
    account_id="biz_xxxxxxxxxxxxx",
    status="active",
):
    print(promo_code.code, promo_code.uses)
```

`status` takes `active`, `inactive`, `archived`, or `expired`. The `expired` filter returns inactive and archived codes together.

## Pause or archive a code

Deactivate a code to stop redemptions for now, and activate it to turn it back on. Delete a code to archive it permanently.

```typescript TypeScript theme={null}
await client.promoCodes.deactivate({ id: "promo_xxxxxxxxxxxxx" });
await client.promoCodes.activate({ id: "promo_xxxxxxxxxxxxx" });

await client.promoCodes.delete({ id: "promo_xxxxxxxxxxxxx" });
```

```python Python theme={null}
client.promo_codes.deactivate("promo_xxxxxxxxxxxxx")
client.promo_codes.activate("promo_xxxxxxxxxxxxx")

client.promo_codes.delete("promo_xxxxxxxxxxxxx")
```

Deleting returns `{ "id": "promo_xxxxxxxxxxxxx", "deleted": true }` and sets the code's `status` to `archived`. You can't activate an archived code, so create a new one to run the offer again.

## See how a code performed

Each promo code has `uses`, the number of memberships that used it. To find those memberships, pass the code's ID as `promo_code_ids` to [List memberships](https://docs.whop.com/api-reference/memberships/list-memberships.md). Every payment and membership also carries the `promo_code_id` that discounted it, so you can add up a code's sales from your payments.

## Next steps

> [card] [Add checkout to your site](https://docs.whop.com/developer/guides/embed-checkout.md)
>
> Mount the Checkout element that takes your promo code.

> [card] [Track sales and traffic](https://docs.whop.com/developer/guides/stats.md)
>
> Query revenue over time with the Stats API.

> [card] [Promo Codes API reference](https://docs.whop.com/api-reference/promo-codes/promo-code)
>
> Every field and endpoint for promo codes.

> [card] [Sell a product](https://docs.whop.com/developer/payments/sell-a-product.md)
>
> Create the product and variant a code discounts.


## Related topics

- [Create Promo Code](https://docs.whop.com/api-reference/promo-codes/create-promo-code.md)
- [Create Promo Code (Legacy API)](https://docs.whop.com/api-reference/legacy/promo-codes/create-promo-code.md)
- [Promo Codes API](https://docs.whop.com/api-reference/promo-codes/promo-code.md)
