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

# Run a Marketplace That Takes a Cut

> Charge a buyer for a seller and keep a fee.

A script creates a seller account and a \$10 checkout on it, with a \$1 fee for you. You pay the checkout with a test card. The seller gets the sale and the fee lands in your balance. Nothing is charged.

Pick this if buyers pay sellers on your platform and you keep a share. If you pay people with no checkout, [send your first payment](https://docs.whop.com/developer/payouts/pay-people-you-owe.md) instead.

## Take a cut of a test sale

**1. Get a sandbox API key**

Sign in at [sandbox.whop.com](https://sandbox.whop.com) and create an API key in the [developer settings](https://sandbox.whop.com/dashboard/developer). The key needs the `company:create_child`, `checkout_configuration:create`, `plan:create`, and `company:balance:read` permissions. Copy your account ID from the dashboard settings. It starts with `biz_`.

```bash theme={null}
export WHOP_API_KEY="your sandbox API key"
export WHOP_ACCOUNT_ID="biz_xxxxxxxxxxxxx"
export SELLER_EMAIL="the seller's email address"
```

**2. Install the SDK**

```bash Node.js theme={null}
npm install @whop/sdk
```

```bash Python theme={null}
pip install whop-sdk
```

**3. Create a seller and a checkout with your fee**

Save this file and run it. It creates an account for the seller, called a subaccount. Then it creates a \$10 checkout on that account with a \$1 `application_fee_amount`, and prints the checkout link.

```javascript marketplace.mjs theme={null}
import { WhopClient, WhopEnvironment } from "@whop/sdk";

const client = new WhopClient({
  token: process.env.WHOP_API_KEY,
  environment: WhopEnvironment.Sandbox,
});

const seller = await client.accounts.create({
  email: process.env.SELLER_EMAIL,
  title: "Quickstart Seller",
  external_id: "seller_12345",
});

const checkout = await client.checkoutConfigurations.create({
  account_id: seller.id,
  variant: {
    billing_type: "one_time",
    initial_price: 10.0,
    currency: "usd",
    application_fee_amount: 1.0,
  },
  redirect_url: "https://example.com/thanks",
});

console.log(seller.id);
console.log(checkout.purchase_url);
```

```python marketplace.py theme={null}
import os
from whop_sdk import Whop, WhopEnvironment

client = Whop(
    token=os.environ["WHOP_API_KEY"],
    environment=WhopEnvironment.SANDBOX,
)

seller = client.accounts.create(
    email=os.environ["SELLER_EMAIL"],
    title="Quickstart Seller",
    external_id="seller_12345",
)

checkout = client.checkout_configurations.create(
    account_id=seller.id,
    variant={
        "billing_type": "one_time",
        "initial_price": 10.0,
        "currency": "usd",
        "application_fee_amount": 1.0,
    },
    redirect_url="https://example.com/thanks",
)

print(seller.id)
print(checkout.purchase_url)
```

Run it again with the same email and you get the same account back. Change the email and the call returns a `409`, because `seller_12345` already belongs to the first account. Use a new `external_id` for a new email.

```bash Node.js theme={null}
node marketplace.mjs
```

```bash Python theme={null}
python marketplace.py
```

The charge is made on the seller's account, because `account_id` is the seller's ID. The fee must be less than the price.

**4. Pay as the buyer**

Open the printed link. Pay with the card `4242 4242 4242 4242`, any future expiry date, and any three-digit security code. The checkout sends you to `redirect_url` when the payment succeeds.

**5. See your cut**

Save this file and run it. It lists the application fees paid into your balance.

```javascript cut.mjs theme={null}
import { WhopClient, WhopEnvironment } from "@whop/sdk";

const client = new WhopClient({
  token: process.env.WHOP_API_KEY,
  environment: WhopEnvironment.Sandbox,
});

const activity = await client.financialActivity.list({
  account_id: process.env.WHOP_ACCOUNT_ID,
  line_types: "application_fee_payout",
});

for (const line of activity.data) {
  console.log(line.line_type, line.usd_amount, line.posted_at);
}
```

```python cut.py theme={null}
import os
from whop_sdk import Whop, WhopEnvironment

client = Whop(
    token=os.environ["WHOP_API_KEY"],
    environment=WhopEnvironment.SANDBOX,
)

activity = client.financial_activity.list(
    account_id=os.environ["WHOP_ACCOUNT_ID"],
    line_types="application_fee_payout",
)

for line in activity.data:
    print(line.line_type, line.usd_amount, line.posted_at)
```

Each `application_fee_payout` line is a fee from a seller's sale. The sale itself appears in the seller's payments, not yours.

## What to build next

You charged a buyer on a seller's account and kept a fee. A real marketplace also verifies each seller, confirms every sale from a webhook, and pays sellers out to a bank.

> [card] [Onboard sellers as subaccounts](https://docs.whop.com/developer/platforms/enroll-subaccounts.md)
>
> Create an account for each seller and send them through verification.

> [card] [Collect payments for sellers](https://docs.whop.com/developer/platforms/collect-payments-for-subaccounts.md)
>
> Choose between a charge on the seller's account and a transfer from yours.

> [card] [Let sellers manage their own payouts](https://docs.whop.com/developer/platforms/render-payout-portal.md)
>
> Embed a payout portal or send sellers to the hosted one.

> [card] [Build a marketplace with Next.js](https://docs.whop.com/developer/guides/example-integration.md)
>
> Checkout, subaccounts, and payouts in one example app.


## Related topics

- [Marketplace or Payouts Platform](https://docs.whop.com/developer/payouts/marketplace-or-payouts-platform.md)
- [Take a Platform Fee](https://docs.whop.com/developer/platforms/fee-markups.md)
- [Collect Payments for Sellers](https://docs.whop.com/developer/platforms/collect-payments-for-subaccounts.md)
