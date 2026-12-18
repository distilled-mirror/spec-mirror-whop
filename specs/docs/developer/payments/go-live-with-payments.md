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

# Go Live with Payments

> Move Whop payments from sandbox to production.

Sandbox and production are separate. Nothing you made in one exists in the other. Do the steps below in order.

Pick this if you've finished [Sell a product](https://docs.whop.com/developer/payments/sell-a-product.md) or [Sell a subscription](https://docs.whop.com/developer/payments/sell-a-subscription.md) and you're ready to take real money.

## What changes between sandbox and production

| | Sandbox | Production |
| - | - | - |
| Dashboard | `https://sandbox.whop.com` | `https://whop.com` |
| API | `https://sandbox-api.whop.com/api/v1` | `https://api.whop.com/api/v1` |
| API keys | Sandbox keys | New keys |
| Products, variants, webhooks | Sandbox copies | Created again |
| Cards | Test cards | Real cards |

## Go live

**1. Finish your production account**

Sign in at [whop.com](https://whop.com) and complete your business's verification and payout setup in the dashboard, so the money you collect can be paid out.

**2. Create production API keys**

Create a new key in the production dashboard's developer settings. Store it as a secret on your server and keep the sandbox key for testing. Give the key only the permissions your integration uses.

**3. Point your code at production**

Switch the SDK environment, or remove a sandbox base URL you set by hand.

```typescript TypeScript theme={null}
import { WhopClient, WhopEnvironment } from "@whop/sdk";

const isProduction = process.env.NODE_ENV === "production";

// Production is the default environment, so only the sandbox is named.
const client = new WhopClient({
  token: process.env.WHOP_API_KEY,
  ...(isProduction ? {} : { environment: WhopEnvironment.Sandbox }),
});
```

```python Python theme={null}
import os
from whop_sdk import Whop, WhopEnvironment

is_production = os.environ.get("APP_ENV") == "production"

# Production is the default environment, so only the sandbox is named.
client = (
    Whop(token=os.environ["WHOP_API_KEY"])
    if is_production
    else Whop(token=os.environ["WHOP_API_KEY"], environment=WhopEnvironment.SANDBOX)
)
```

Elements need the same switch. See [Elements in the sandbox](https://docs.whop.com/developer/guides/sandbox.md#elements-in-the-sandbox).

**4. Recreate your products and prices**

Create your products and variants again in production, then replace every sandbox `prod_` and `plan_` ID in your configuration. Keep IDs in environment variables so the two environments can't mix.

**5. Recreate your webhook**

Create the webhook again in production. Point it at your production server, not a local tunnel. Subscribe it to the same events. Store the new `ws_` signing secret, because the sandbox secret won't verify production events.

**6. Pin your API version**

New API keys use the latest released version. Requests without a pin on an older key use older field names. Send `Api-Version-Date`, or confirm the key's pin, so production behaves like the version you tested. See [Versioning](https://docs.whop.com/developer/api/versioning.md).

**7. Turn on what the sandbox couldn't test**

Apple Pay, Google Pay, bank debits, and some local methods can't be tested in the sandbox. If you use Elements on your own domain, [register the domain for Apple Pay and Google Pay](https://docs.whop.com/payments/apple-pay.md) and try a wallet on a real device.

**8. Make one real payment**

Buy your own product with a real card at a low price. Confirm the webhook arrives, the order is fulfilled once, and the payment shows in your dashboard. Then [refund it](https://docs.whop.com/developer/guides/refunds-and-disputes.md).

## Check before launch

* **Fulfillment runs from `payment.succeeded`**, never from the page the buyer lands on.
* **The webhook handler follows the [delivery rules](https://docs.whop.com/developer/guides/webhooks.md#delivery)**: it verifies the signature, answers with a `2xx` in less than 5 seconds, and ignores repeats.
* **Requests that create or charge send an `Idempotency-Key`**, so a retry after a timeout can't charge twice. See [Idempotency](https://docs.whop.com/developer/api/idempotency.md).
* **The return page reads `status`** and handles `failed` and `canceled`.
* **Failed payments have a path**: your code handles `payment.failed`, and `payment.requires_action` for subscriptions.
* **No secret is in client code.** The API key and the webhook secret stay on your server.
* **Tax is set on purpose.** See [Sales tax and VAT](https://docs.whop.com/payments-and-billing/fees/taxes.md).

## Watch on launch day

* **Webhook deliveries.** Whop keeps each delivery for 30 days in the dashboard, with the response your server gave. An endpoint whose deliveries keep failing for 72 hours, with 10 or more failed, is turned off. Events sent while it's off aren't resent.
* **Failed payments.** Read `decline_code` on failures to see whether they come from buyers' banks or from your integration. See [Common payment errors](https://docs.whop.com/developer/payments/common-payment-errors.md).
* **Disputes.** Subscribe to `dispute.created` so you can respond in time.

## Common errors

| What you see | Why | Fix |
| - | - | - |
| Authentication fails on every request | A sandbox key sent to production, or the reverse. | Use the key from the environment you're calling. |
| `404` for a product or variant | The ID is from the sandbox. | Use the IDs you created in production. |
| No webhooks arrive | The webhook exists only in the sandbox, or points at a tunnel. | Create it in production with your production URL. |
| Every webhook fails verification | The handler still has the sandbox signing secret. | Store the production `ws_` secret. |
| A real card is declined with `test_mode_decline` | A test card number was used in production. | Use a real card. |
| The API rejects field names that worked in the sandbox | The production key is pinned to a different API version. | Send the same `Api-Version-Date` you tested with. |

## Next steps

> [card] [Common payment errors](https://docs.whop.com/developer/payments/common-payment-errors.md)
>
> Why a payment failed and what to do about it.

> [card] [Block risky payments](https://docs.whop.com/developer/guides/manage-fraud.md)
>
> Add your own rules on top of Whop's fraud controls.

> [card] [Handle refunds and disputes](https://docs.whop.com/developer/guides/refunds-and-disputes.md)
>
> Refund a payment and answer a dispute.

> [card] [Webhooks](https://docs.whop.com/developer/guides/webhooks.md)
>
> Delivery rules, retries, and testing your endpoint.


## Related topics

- [Payments](https://docs.whop.com/developer/payments/overview.md)
- [Common Payment Errors](https://docs.whop.com/developer/payments/common-payment-errors.md)
- [Take Your First Payment](https://docs.whop.com/developer/guides/accept-payments.md)
