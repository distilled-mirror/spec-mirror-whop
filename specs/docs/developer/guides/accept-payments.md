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

# Take Your First Payment

> Take a test payment in the Whop sandbox in five minutes.

✨ Build this with AI

Copy and paste our templates using your favorite editor

Claude
Cursor
Codex
Lovable

* more

[Open](https://whop.com/network/examples?filter=checkouts)

A script creates a \$10 product and a link to a Whop-hosted checkout. You pay the link with a test card, and the payment appears in your sandbox dashboard. Nothing is charged.

Pick this if you want the shortest path to a working payment. To put the checkout on your own page, [choose your checkout](https://docs.whop.com/developer/payments/overview.md#choose-your-checkout). For an iOS app, use [Whop Elements for Swift](https://docs.whop.com/elements/latest/payments/payment.md#swift).

## Take a test payment

**1. Get a sandbox API key**

Sign in at [sandbox.whop.com](https://sandbox.whop.com) and create an API key in the [developer settings](https://sandbox.whop.com/dashboard/developer). Copy your account ID from the dashboard settings. It starts with `biz_`.

```bash theme={null}
export WHOP_API_KEY="your sandbox API key"
export WHOP_ACCOUNT_ID="biz_xxxxxxxxxxxxx"
```

**2. Install the SDK**

```bash Node.js theme={null}
npm install @whop/sdk
```

```bash Python theme={null}
pip install whop-sdk
```

```bash Ruby theme={null}
gem install whop_sdk
```

**3. Create a product, a price, and a checkout**

Save this file and run it. It creates a demo product with a \$10 one-time price, then a checkout that returns the buyer to `redirect_url`. It prints the checkout link.

```javascript quickstart.mjs theme={null}
import { WhopClient, WhopEnvironment } from "@whop/sdk";

const client = new WhopClient({
  token: process.env.WHOP_API_KEY,
  environment: WhopEnvironment.Sandbox,
});

const product = await client.products.create({
  account_id: process.env.WHOP_ACCOUNT_ID,
  title: "Quickstart Demo",
});

const variant = await client.variants.create({
  account_id: process.env.WHOP_ACCOUNT_ID,
  product_id: product.id,
  billing_type: "one_time",
  initial_price: 10.0,
  currency: "usd",
});

const checkout = await client.checkoutConfigurations.create({
  account_id: process.env.WHOP_ACCOUNT_ID,
  variant_id: variant.id,
  redirect_url: "https://example.com/thanks",
});

console.log(checkout.purchase_url);
```

```python quickstart.py theme={null}
import os
from whop_sdk import Whop, WhopEnvironment

client = Whop(
    token=os.environ["WHOP_API_KEY"],
    environment=WhopEnvironment.SANDBOX,
)

product = client.products.create(
    account_id=os.environ["WHOP_ACCOUNT_ID"],
    title="Quickstart Demo",
)

variant = client.variants.create(
    account_id=os.environ["WHOP_ACCOUNT_ID"],
    product_id=product.id,
    billing_type="one_time",
    initial_price=10.0,
    currency="usd",
)

checkout = client.checkout_configurations.create(
    account_id=os.environ["WHOP_ACCOUNT_ID"],
    variant_id=variant.id,
    redirect_url="https://example.com/thanks",
)

print(checkout.purchase_url)
```

```ruby quickstart.rb theme={null}
require "whop_sdk"

client = Whop_sdk::Client.new(
  token: ENV.fetch("WHOP_API_KEY"),
  environment: Whop_sdk::Environment::SANDBOX,
)

product = client.products.create(
  account_id: ENV.fetch("WHOP_ACCOUNT_ID"),
  title: "Quickstart Demo",
)

variant = client.variants.create(
  account_id: ENV.fetch("WHOP_ACCOUNT_ID"),
  product_id: product.id,
  billing_type: "one_time",
  initial_price: 10,
  currency: "usd",
)

checkout = client.checkout_configurations.create(
  account_id: ENV.fetch("WHOP_ACCOUNT_ID"),
  variant_id: variant.id,
  redirect_url: "https://example.com/thanks",
)

puts checkout.purchase_url
```

```bash Node.js theme={null}
node quickstart.mjs
```

```bash Python theme={null}
python quickstart.py
```

```bash Ruby theme={null}
ruby quickstart.rb
```

**4. Pay with a test card**

Open the link the script printed and pay with a test card. Use any future expiry date and any three-digit security code.

| Scenario | Card number |
| - | - |
| Payment succeeds | `4242 4242 4242 4242` |
| Payment needs 3D Secure | `5385 3083 6013 5181`. Enter `Checkout1!` on the 3D Secure screen. |
| Payment is declined | `4000 0000 0000 0002` |

After a successful payment, Whop sends you to the `redirect_url`.

**5. See the payment**

Open your sandbox dashboard. The payment is in the payments list.

![Sandbox dashboard Payments page showing the payments list](https://mintcdn.com/whop/jU1qiugUa1yCR1I4/images/sandbox-payments-dashboard.png?fit=max\&auto=format\&n=jU1qiugUa1yCR1I4\&q=85\&s=0dac30d4936ad5a412f1ceb5d54d056b)

> [!TIP]
>
> To skip the code, create the link in your dashboard under [**Checkout links**](https://whop.com/dashboard/links/checkout): select a product, set the price, and share the link.

## Fulfill the order

This page stops at the payment. A real integration delivers the order from your server when Whop sends the `payment.succeeded` webhook. [Sell a product](https://docs.whop.com/developer/payments/sell-a-product.md) adds that step.

## Next steps

> [card] [Sell a subscription](https://docs.whop.com/developer/payments/sell-a-subscription.md)
>
> Bill on a schedule and update access when billing changes.

> [card] [Add checkout to your site](https://docs.whop.com/developer/guides/embed-checkout.md)
>
> Show the same checkout inside your own page.

> [card] [Refunds and disputes](https://docs.whop.com/developer/guides/refunds-and-disputes.md)
>
> Refund a payment and answer a dispute.

> [card] [Go live with payments](https://docs.whop.com/developer/payments/go-live-with-payments.md)
>
> Move from the sandbox to production.


## Related topics

- [Start with Tap to Pay](https://docs.whop.com/tap-to-pay/getting-started.md)
- [Payments](https://docs.whop.com/developer/payments/overview.md)
- [What You Can Build with Whop](https://docs.whop.com/developer/start.md)
