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

# Read Partner Earnings

> Read partner commissions, rates, and the leaderboard.

Every business you refer earns you a commission on its activity. The API reports the commission at three levels: a total for each business, one earning for each transaction, and a report across a whole partner business.

Pick this if you're building an earnings statement, a partner dashboard, or a reconciliation job. To get a business attributed to you first, see [Refer a Business to Whop](https://docs.whop.com/developer/partners/refer-a-business.md).

## Before you begin

Each read accepts different credentials. See [Permissions](https://docs.whop.com/developer/guides/permissions.md).

| Read | Credential | Permission |
| - | - | - |
| List referred businesses | OAuth token, or an account API key the owner created | `partner:basic:read` or `referral:basic:read`. With `referring_account_id` or an account API key, `company:basic:read` on that business instead |
| Retrieve a business, list its earnings | OAuth token, or an account API key the owner created | `partner:basic:read` or `referral:basic:read`. For a team referral or an account API key, `company:basic:read` |
| Revenue lines report | A caller who can read the partner business | `company:basic:read` |
| The leaderboard | None needed | `partner:basic:read` to see your own rank |

## What you earn on

A referred business carries `payout_percentages`, your rate for each income source as a fraction.

| `income_source` | Your share is of |
| - | - |
| `sales` | Whop's profit on the business's product sales |
| `ad_spend` | The business's Whop Ads spend |
| `transfer` | Whop's profit from platform balance transfers |
| `card_interchange` | Whop's profit from card interchange |
| `withdrawal` | Whop's profit from withdrawals |

Sales commission is a share of Whop's profit, not of the business's sales.

On a partner business's referral, the rate belongs to the team. `my_payout_percentages` is your own share of it, and it's `null` when you earn nothing on the business.

> [!NOTE]
>
> Rates come in two scales. `payout_percentages` on a business is a fraction, so `0.3` is 30%. `payout_rates` on your partner profile is a percentage, so `30` is 30%.

## Read your earnings

**1. List the businesses that earn for you**

[`GET /partners/businesses`](https://docs.whop.com/api-reference/partners/list-referred-businesses) lists what you referred, newest first. Filter to businesses with earnings and sort by the largest.

```typescript TypeScript theme={null}
import { WhopClient } from "@whop/sdk";

const client = new WhopClient({ token: process.env.WHOP_OAUTH_TOKEN });

const businesses = await client.partners.businesses.list({
  has_earnings: true,
  order: "earnings_usd",
});

for await (const business of businesses) {
  console.log(business.id, business.earnings_usd.total);
}
```

```python Python theme={null}
import os
from whop_sdk import Whop

client = Whop(token=os.environ["WHOP_OAUTH_TOKEN"])

businesses = client.partners.businesses.list(
    has_earnings=True,
    order="earnings_usd",
)

for business in businesses:
    print(business.id, business.earnings_usd.total)
```

Each business has a `coma_` ID, a `status` of `active` or `removed`, and two totals in USD:

```json theme={null}
{
  "id": "coma_xxxxxxxxxxxxx",
  "status": "active",
  "referral_started_at": "2026-09-01T12:00:00Z",
  "referral_expires_at": "2076-09-01T12:00:00Z",
  "earnings_usd": { "completed": "840.00", "pending": "120.50", "total": "960.50" },
  "volume_usd": {
    "attributed": "64000.00",
    "awaiting_settlement": "3200.00",
    "settled": "60800.00",
    "last_30d": "9100.00"
  }
}
```

`volume_usd` is the business's sales volume. `earnings_usd` is your commission.

To read a team's referrals instead of your own, pass the partner business as `referring_account_id`. An owner sees every referral. Anyone else sees their own and those of the people below them.

**2. Itemize one business**

[`GET /partners/businesses/{id}/earnings`](https://docs.whop.com/api-reference/partners/list-referred-business-earnings) itemizes the earnings Whop pays you for one business, most recent first.

```typescript TypeScript theme={null}
const earnings = await client.partners.businesses.earnings.list({
  id: "coma_xxxxxxxxxxxxx",
  status: "pending",
});

for await (const earning of earnings) {
  console.log(earning.income_source, earning.commission_amount_usd);
}
```

```python Python theme={null}
earnings = client.partners.businesses.earnings.list(
    id="coma_xxxxxxxxxxxxx",
    status="pending",
)

for earning in earnings:
    print(earning.income_source, earning.commission_amount_usd)
```

| Field | What it tells you |
| - | - |
| `income_source` | Which activity the commission is on. |
| `transaction_amount_usd` | The transaction the commission's income comes from. |
| `payout_percentage` | Your rate, as a fraction. `null` until the earning settles. |
| `commission_amount_usd` | What you earn. `null` until the earning settles. |
| `projected_commission_amount_usd` | An estimate while the earning awaits settlement. |
| `resource` | What generated the earning, such as a payment, transfer, or card transaction. |
| `financial_activity` | The income and cost lines behind the commission. `null` on older earnings. |

Filter with `status`, `income_source`, `created_after`, and `created_before`.

**3. Report across a partner business**

[`GET /stats/reports/partner_revenue_lines`](https://docs.whop.com/api-reference/stats/retrieve-partner-revenue-lines) totals the commission paid to a partner business. It needs `referring_account_id`. The SDKs don't include this report yet, so call it over HTTP.

```bash theme={null}
curl -G https://api.whop.com/api/v1/stats/reports/partner_revenue_lines \
  -H "Authorization: Bearer $WHOP_OAUTH_TOKEN" \
  -d referring_account_id=biz_xxxxxxxxxxxxx \
  -d breakdown_by=revenue_line \
  -d columns=commission,paid,income_source \
  -d windows=30d,prev:30d
```

`data.reports` has one entry for each window, in the order you asked. Each row names a `revenue_line` charged to the referred businesses, and the `commission` paid on it as a money object. Leave out `breakdown_by` for one total row per window.

Lines that share an income source each show that source's whole commission, so don't add rows together across one source. A window covers at most 366 days, and you can ask for four.

> [!WARNING]
>
> `commission` and `paid` are `null` on every row while a day in the window is still being read. The days fill within minutes. Read the report again instead of treating `null` as zero.

For charts over time, the [Stats API](https://docs.whop.com/api-reference/stats/stats#partners) has four partner metrics: `partner_earnings`, `partner_projected_earnings`, `partner_volume`, and `partner_payouts`.

## How and when you're paid

An earning settles before Whop pays it. Its `status` shows the stage.

| `status` | Meaning |
| - | - |
| `awaiting_settlement` | The underlying transaction hasn't settled. |
| `pending` | The transaction settled, but Whop hasn't paid the commission yet. |
| `completed` | Whop has paid the commission. |
| `canceled` | Voided before payout. Read `cancelation_reason`. |
| `reversed` | Taken back after payout. Read `cancelation_reason`. |

You earn on a business between its `referral_started_at` and `referral_expires_at`. A business with `status` `removed` earns nothing on activity after the removal, and Whop cancels its commissions that haven't settled.

Each earning's `payout_at` says when it pays out, and the list sorts by it.

## The leaderboard

[`GET /partners/leaderboard`](https://docs.whop.com/api-reference/partners/retrieve-the-leaderboard) ranks referrers by earnings. `period` takes `day`, `month`, `year`, `last_30_days`, or `all_time`, and defaults to `all_time`.

```typescript TypeScript theme={null}
const board = await client.partners.leaderboard({ period: "last_30_days" });
console.log(board.me?.rank);
```

```python Python theme={null}
board = client.partners.leaderboard(period="last_30_days")
print(board.me.rank if board.me else None)
```

* `leaders` is the top 10, best first. Each entry has `rank`, `total_earnings_usd`, and `total_volume_usd`.
* `me` is your own standing. It's `null` when you have no referral earnings or call without a token.
* `nearby` is the referrers within five places of you.

`total_earnings_usd` counts pending and completed earnings and leaves out commission advances. The API returns identity fields, such as names, on your own entry only.

## Next steps

> [card] [Refer a business](https://docs.whop.com/developer/partners/refer-a-business.md)
>
> Create referral links and attribution requests.

> [card] [Stats API reference](https://docs.whop.com/api-reference/stats/stats)
>
> Partner metrics as time series and reports.

> [card] [Whop Partner Program guide](https://docs.whop.com/partners.md)
>
> How partner commissions work.

> [card] [Grow sales with Whop](https://docs.whop.com/developer/growth/overview.md)
>
> Other ways to bring customers in.


## Related topics

- [Refer Businesses as a Partner](https://docs.whop.com/developer/partners/overview.md)
- [Become a Whop Partner](https://docs.whop.com/developer/partners/become-a-partner.md)
- [Grow Sales with Whop](https://docs.whop.com/developer/growth/overview.md)
