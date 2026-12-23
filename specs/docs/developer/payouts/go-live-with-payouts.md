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

# Go Live with Payouts

> Checklist to move payouts from sandbox to production.

Sandbox and production are separate. Nothing you made in one exists in the other. Do the steps below in order.

Pick this if you've finished [Pay contractors and prize winners](https://docs.whop.com/developer/payouts/pay-contractors-and-prize-winners.md) or [Pay out sellers](https://docs.whop.com/developer/platforms/manual-payouts.md) and you're ready to move real money.

## What changes between sandbox and production

| | Sandbox | Production |
| - | - | - |
| Dashboard | `https://sandbox.whop.com` | `https://whop.com` |
| API | `https://sandbox-api.whop.com/api/v1` | `https://api.whop.com/api/v1` |
| API keys | Sandbox keys | New keys |
| Subaccounts and webhooks | Sandbox copies | Created again |
| Payouts | Not available | Available |
| Crypto deposits and on-chain transfers | Not available | Available |

## Go live

**1. Finish your production account**

Sign in at [whop.com](https://whop.com) and complete your business's verification in the dashboard. The account that sends a transfer must complete Know Your Customer (KYC) verification.

**2. Create production API keys**

Create a new key in the production dashboard's developer settings. Store it as a secret on your server and keep the sandbox key for testing. Give the key only the permissions your integration uses, such as `company:create_child`, `payout:transfer_funds`, and `payout:withdraw_funds`.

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

**4. Recreate your recipients' accounts**

Create each subaccount again in production and send each recipient a new onboarding link. Replace every sandbox `biz_` ID in your records. Pass the same `external_id` you used in the sandbox to find each production account by your own ID.

**5. Recreate your webhook**

Create the webhook again in production. Point it at your production server, not at a local tunnel. Subscribe it to the same events. Store the new `ws_` signing secret, because the sandbox secret won't verify production events.

**6. Pin your API version**

Send `Api-Version-Date`, or confirm the key's pin, so production behaves like the version you tested. API version `2026-11-03` and later requires a quote before every payout. See [Versioning](https://docs.whop.com/developer/api/versioning.md).

**7. Fund your production balance**

Add money by saved card, bank transfer, or crypto with [Create Deposit](https://docs.whop.com/api-reference/deposits/create-deposit.md). [Add funds to your balance](https://docs.whop.com/developer/platforms/add-funds-to-your-balance.md) walks through a card top up. Whop holds a balance for each currency, so fund the currency you pay out in.

**8. Send one real payout**

Payouts aren't available in the sandbox, so this is the first time the withdrawal step runs. Pay a small amount to an account you control. Confirm the transfer webhook arrives, the money shows in the recipient's balance, the recipient can add a payout method, and the payout reaches `completed`.

## Check before launch

* **Payments are confirmed from webhooks.** Your code waits for `transfer.completed` and doesn't treat a `processing` transfer as delivered.
* **The webhook handler follows the [delivery rules](https://docs.whop.com/developer/guides/webhooks.md#delivery)**: it verifies the signature, answers with a `2xx` in less than 5 seconds, and ignores repeats.
* **Every transfer sends an `idempotence_key`** built from something stable in your own system, so a retry after a timeout can't pay someone twice.
* **Every payout and quote request sends an `Idempotency-Key`**, and a retry of a payout reuses the original `quote_token`. See [Idempotency](https://docs.whop.com/developer/api/idempotency.md).
* **Failed money movements have a path**: your code handles `transfer.failed`, a payout that moves to `failed`, and `payout.reversed` after a payout was `completed`.
* **Recipients who can't verify have a path**: your code handles `identity_profile.updated` and the `action_required` and `rejected` statuses.
* **Access tokens for elements are scoped.** A token created without `scoped_actions` inherits every permission of your API key.
* **No secret is in client code.** The API key and the webhook secret stay on your server.
* **Fees are set on purpose.** Decide whether you or the recipient pays payout fees. See [Take a platform fee](https://docs.whop.com/developer/platforms/fee-markups.md).

## Watch on launch day

* **Webhook deliveries.** Whop keeps each delivery for 30 days in the dashboard, with the response your server gave. An endpoint whose deliveries keep failing for 72 hours, with 10 or more failed, is turned off. Events sent while it's off aren't resent.
* **Your balance.** A transfer or payout is refused when the balance doesn't cover it. Top up before each payout run.
* **Failed and reversed payouts.** Read `failure.next_step` on each one to see whether the recipient has to fix a payout method, finish verification, or try again. See [Common payout and verification errors](https://docs.whop.com/developer/payouts/common-payout-and-verification-errors.md).
* **Verifications that need action.** A recipient whose verification is `action_required` can't withdraw until every requested item is answered.
* **Sending limits.** Sending can be temporarily restricted for a new business. A `transfer_unavailable` error says how much you can send now and when to try again.

## Common errors

| What you see | Why | Fix |
| - | - | - |
| Authentication fails on every request | A sandbox key sent to production, or the reverse. | Use the key from the environment you're calling. |
| An account isn't found | The `biz_` ID is from the sandbox. | Use the IDs you created in production. |
| No webhooks arrive | The webhook exists only in the sandbox, or points at a tunnel. | Create it in production with your production URL. |
| Every webhook fails verification | The handler still has the sandbox signing secret. | Store the production `ws_` secret. |
| `400` when you create a transfer right after launch | Your production account isn't verified, or its balance is empty. | Finish verification and add funds. |
| `400` with `transfer_unavailable` | Sending is temporarily restricted for a new business. | Read the message for the amount you can send and when to try again. |
| A payout is rejected for a missing quote | The production key uses API version `2026-11-03` or later. | Create a quote first and submit its `quote_token`. |

## Next steps

> [card] [Common payout and verification errors](https://docs.whop.com/developer/payouts/common-payout-and-verification-errors.md)
>
> Why a payout failed and what to do about it.

> [card] [Take a platform fee](https://docs.whop.com/developer/platforms/fee-markups.md)
>
> Set markups and cover payout fees for your recipients.

> [card] [Answer a verification request](https://docs.whop.com/developer/verification/rfis.md)
>
> Respond when Whop needs more information from a recipient.

> [card] [Webhooks](https://docs.whop.com/developer/guides/webhooks.md)
>
> Delivery rules, retries, and testing your endpoint.


## Related topics

- [Marketplace or Payouts Platform](https://docs.whop.com/developer/payouts/marketplace-or-payouts-platform.md)
- [Common Payout and Verification Errors](https://docs.whop.com/developer/payouts/common-payout-and-verification-errors.md)
- [Pay Contractors and Prize Winners](https://docs.whop.com/developer/payouts/pay-contractors-and-prize-winners.md)
