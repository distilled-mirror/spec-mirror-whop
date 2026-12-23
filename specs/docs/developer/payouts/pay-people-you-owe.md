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

# Send Your First Payment

> Send a test payment to a contractor in the sandbox.

You pay from your own Whop balance. There's no checkout and no buyer. For verification, bank payouts, and errors, see [Pay contractors and prize winners](https://docs.whop.com/developer/payouts/pay-contractors-and-prize-winners.md).

Pick this if you owe people money and want to send it through Whop: contractors, creators, or prize winners. If buyers pay your sellers through a checkout, see [Collect payments for sellers](https://docs.whop.com/developer/platforms/collect-payments-for-subaccounts.md) instead.

> [!NOTE]
>
> The sandbox moves money between Whop balances but doesn't run payouts to a bank. In this quickstart the money lands in the recipient's Whop balance. See [Sandbox and production](https://docs.whop.com/developer/guides/sandbox.md#known-limitations).

## Send a test payment

**1. Get a sandbox API key**

Sign in at [sandbox.whop.com](https://sandbox.whop.com) and create an API key in the [developer settings](https://sandbox.whop.com/dashboard/developer). The key needs the `company:create_child`, `payout:transfer_funds`, and `payout:transfer:read` permissions. Copy your account ID from the dashboard settings. It starts with `biz_`.

```bash theme={null}
export WHOP_API_KEY="your sandbox API key"
export WHOP_ACCOUNT_ID="biz_xxxxxxxxxxxxx"
export RECIPIENT_EMAIL="the recipient's email address"
```

**2. Install the SDK**

```bash Node.js theme={null}
npm install @whop/sdk
```

```bash Python theme={null}
pip install whop-sdk
```

**3. Create the recipient's account**

Save this file and run it. It creates an account for the person you're paying, called a subaccount, and prints its ID.

```javascript recipient.mjs theme={null}
import { WhopClient, WhopEnvironment } from "@whop/sdk";

const client = new WhopClient({
  token: process.env.WHOP_API_KEY,
  environment: WhopEnvironment.Sandbox,
});

const account = await client.accounts.create({
  email: process.env.RECIPIENT_EMAIL,
  title: "Quickstart Contractor",
  external_id: "user_12345",
});

console.log(account.id);
```

```python recipient.py theme={null}
import os
from whop_sdk import Whop, WhopEnvironment

client = Whop(
    token=os.environ["WHOP_API_KEY"],
    environment=WhopEnvironment.SANDBOX,
)

account = client.accounts.create(
    email=os.environ["RECIPIENT_EMAIL"],
    title="Quickstart Contractor",
    external_id="user_12345",
)

print(account.id)
```

Run it again with the same email and you get the same account back. Change the email and the call returns a `409`, because `user_12345` already belongs to the first account. Use a new `external_id` for a new email.

```bash Node.js theme={null}
node recipient.mjs
```

```bash Python theme={null}
python recipient.py
```

Keep the account ID. It starts with `biz_`. A transfer doesn't wait for the recipient: they verify their identity later, before they withdraw.

```bash theme={null}
export RECIPIENT_ACCOUNT_ID="biz_yyyyyyyyyyyyy"
```

**4. Fund your balance**

Open the balance page of your sandbox dashboard and create a top up. Pay with the card `4242 4242 4242 4242`, any future expiry date, and any three-digit security code. Nothing is charged in the sandbox.

[Add funds to your balance](https://docs.whop.com/developer/platforms/add-funds-to-your-balance.md) shows how to top up through the API.

**5. Send the money**

Save this file and run it. It moves \$25 from your balance to the recipient's balance.

```javascript pay.mjs theme={null}
import { WhopClient, WhopEnvironment } from "@whop/sdk";

const client = new WhopClient({
  token: process.env.WHOP_API_KEY,
  environment: WhopEnvironment.Sandbox,
});

const transfer = await client.transfers.create({
  type: "balance",
  origin_id: process.env.WHOP_ACCOUNT_ID,
  destination_id: process.env.RECIPIENT_ACCOUNT_ID,
  amount: 25.0,
  currency: "usd",
  notes: "March design work",
  idempotence_key: "design-2026-03-ada",
});

console.log(transfer.id, transfer.status);
console.log(transfer.tracking_url);
```

```python pay.py theme={null}
import os
from whop_sdk import Whop, WhopEnvironment

client = Whop(
    token=os.environ["WHOP_API_KEY"],
    environment=WhopEnvironment.SANDBOX,
)

transfer = client.transfers.create(
    request={
        "type": "balance",
        "origin_id": os.environ["WHOP_ACCOUNT_ID"],
        "destination_id": os.environ["RECIPIENT_ACCOUNT_ID"],
        "amount": 25.0,
        "currency": "usd",
        "notes": "March design work",
        "idempotence_key": "design-2026-03-ada",
    },
)

print(transfer.id, transfer.status)
print(transfer.tracking_url)
```

```bash Node.js theme={null}
node pay.mjs
```

```bash Python theme={null}
python pay.py
```

**6. See the payment**

The script prints the transfer's ID, which starts with `ctt_`, and its status. `succeeded` means the recipient has the money. `processing` means the transfer isn't final yet. Most transfers settle a few seconds later.

A `400` that says "Please verify your business before transferring funds" means your own account hasn't completed verification. Finish it in your sandbox dashboard, then run the script again.

The `tracking_url` points to `whop.com`, not the sandbox. To see a sandbox transfer, call [List Transfers](https://docs.whop.com/api-reference/transfers/list-transfers.md). Your sandbox dashboard shows it too.

## What to build next

You moved money to a recipient's Whop balance. A real integration also verifies each recipient, confirms every payment from a webhook, and lets the recipient withdraw to a bank.

> [card] [Pay contractors and prize winners](https://docs.whop.com/developer/payouts/pay-contractors-and-prize-winners.md)
>
> The full flow, with verification, webhooks, and withdrawals.

> [card] [Let recipients withdraw](https://docs.whop.com/developer/platforms/render-payout-portal.md)
>
> Embed a payout portal or send recipients to the hosted one.

> [card] [Common payout and verification errors](https://docs.whop.com/developer/payouts/common-payout-and-verification-errors.md)
>
> Why a payment failed or a recipient can't verify.

> [card] [Go live with payouts](https://docs.whop.com/developer/payouts/go-live-with-payouts.md)
>
> Move from the sandbox to production.


## Related topics

- [Pay Contractors and Prize Winners](https://docs.whop.com/developer/payouts/pay-contractors-and-prize-winners.md)
- [Marketplace or Payouts Platform](https://docs.whop.com/developer/payouts/marketplace-or-payouts-platform.md)
- [Run a Marketplace That Takes a Cut](https://docs.whop.com/developer/platforms/quickstart.md)
