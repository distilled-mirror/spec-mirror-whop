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

# Pull Your Revenue Numbers

> Get revenue, MRR, and refunds for a date range.

The Stats API returns an account's revenue as a time series. One request returns last month's revenue, and a second parameter splits it by product.

Pick this if you're building a revenue dashboard, a monthly report, or a sync to your own database. To list each payment instead of a total, use [List Payments](https://docs.whop.com/api-reference/payments/list-payments.md).

## Before you begin

* **An API key with `stats:read`.** See [Permissions](https://docs.whop.com/developer/guides/permissions.md).
* **Your account ID.** It starts with `biz_` and follows `dashboard/` in your dashboard URL.

## Get one month of revenue

Request the `gross_revenue` metric for the month, with one point for the whole month.

```bash cURL theme={null}
curl --get "https://api.whop.com/api/v1/stats/time_series/gross_revenue" \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  --data-urlencode "account_id=biz_xxxxxxxxxxxxx" \
  --data-urlencode "from=2026-11-01" \
  --data-urlencode "to=2026-11-30" \
  --data-urlencode "interval=month" \
  --data-urlencode "convert_to=usd"
```

```typescript TypeScript theme={null}
import { WhopClient } from "@whop/sdk";

const client = new WhopClient({ token: process.env.WHOP_API_KEY });

const revenue = await client.stats.timeSeries.retrieve({
	metric: "gross_revenue",
	account_id: "biz_xxxxxxxxxxxxx",
	from: "2026-11-01",
	to: "2026-11-30",
	interval: "month",
	convert_to: "usd",
});

console.log(revenue.data.points);
```

```python Python theme={null}
import os
from whop_sdk import Whop

client = Whop(token=os.environ["WHOP_API_KEY"])

revenue = client.stats.time_series.retrieve(
    "gross_revenue",
    account_id="biz_xxxxxxxxxxxxx",
    from_="2026-11-01",
    to="2026-11-30",
    interval="month",
    convert_to="usd",
)

print(revenue.data.points)
```

```json Response theme={null}
{
	"data": {
		"points": [{ "timestamp": 1793491200, "value": 1240.5 }],
		"currency": "usd"
	}
}
```

`data.points` holds one entry for each period, with a Unix `timestamp` in seconds and a `value`. For a chart, set `interval` to `day` or `week`.

Amounts come back in the currency you name in `convert_to`, which defaults to `usd`. Periods follow `time_zone`, which defaults to `UTC`. Set it to match your books, for example `America/New_York`.

## Choose the right number

"Revenue" means different things in different reports. Swap the metric key in the URL.

| You want | Metric | What it counts |
| - | - | - |
| Sales before anything comes out | `gross_revenue` | Earnings from sales and platform income before refunds or fees. |
| What you kept | `net_revenue` | Earnings after refunds, disputes, and all fees. |
| Sales minus Whop's fees | `net_volume` | Gross earnings minus Whop fees. Refunds and other deductions aren't taken out. |
| Total order value | `gross_transaction_value` | The value of completed sales before refunds or fees. |
| Money returned to buyers | `total_refunded` | The total amount refunded. |
| Subscription run rate | `monthly_recurring_revenue` | Monthly recurring revenue from active subscriptions. |
| The same, annualized | `annual_recurring_revenue` | Monthly recurring revenue times twelve. |
| Fees, itemized | `fees` | All fees charged. Break down by `fee_type`. |

The [metrics glossary](https://docs.whop.com/api-reference/stats/stats#metrics-glossary) lists every metric, its unit, and the properties it supports.

## Split revenue by product

Add `breakdown_by` to split each point by one property.

```bash cURL theme={null}
curl --get "https://api.whop.com/api/v1/stats/time_series/gross_revenue" \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  --data-urlencode "account_id=biz_xxxxxxxxxxxxx" \
  --data-urlencode "from=2026-11-01" \
  --data-urlencode "to=2026-11-30" \
  --data-urlencode "interval=month" \
  --data-urlencode "breakdown_by=product"
```

```typescript TypeScript theme={null}
const byProduct = await client.stats.timeSeries.retrieve({
	metric: "gross_revenue",
	account_id: "biz_xxxxxxxxxxxxx",
	from: "2026-11-01",
	to: "2026-11-30",
	interval: "month",
	breakdown_by: "product",
});
```

```python Python theme={null}
by_product = client.stats.time_series.retrieve(
    "gross_revenue",
    account_id="biz_xxxxxxxxxxxxx",
    from_="2026-11-01",
    to="2026-11-30",
    interval="month",
    breakdown_by="product",
)
```

Each point then carries a `breakdown` array of `{ name, value }` entries. `gross_revenue` also breaks down by `payment_method` and `currency`.

To filter instead of split, pass the property as its own parameter, such as `payment_method=card`.

## Track subscriptions

| You want | Metric |
| - | - |
| Paying members right now | `paid_active_members` |
| Share of paying members who canceled | `churn_rate` |
| Memberships canceled in the period | `cancellations` |
| Money due to renew, by day | `upcoming_renewal_revenue` |
| Renewal money that may not arrive | `at_risk_renewal_revenue` |

The renewal metrics count each plan at its renewal price before discounts, and their `from` and `to` can be in the future.

## Avoid wrong totals

* **Treat a missing point as zero.** A period with no activity can return no point, so `points` can be empty.
* **Use `data.totals` when the response has it.** A sum of daily unique counts, or an average of daily rates, doesn't equal the figure for the whole range.
* **Read a `percent` value as it is.** `1.6` means 1.6%.
* **Expect original currencies when you filter or break down by `currency`.** The API then ignores `convert_to`.
* **Use only the properties a metric lists.** An unsupported property returns a `400` that names the properties you can use. An unknown metric key returns a `404`.

## Next steps

> [card] [Track sales and traffic](https://docs.whop.com/developer/guides/stats.md)
>
> How metric keys, filters, and breakdowns work.

> [card] [See which ad or link drove a sale](https://docs.whop.com/developer/growth/see-what-drove-a-sale.md)
>
> Credit each sale to a campaign or a link.

> [card] [Stats API reference](https://docs.whop.com/api-reference/stats/stats)
>
> Every metric, unit, and query parameter.

> [card] [List payments](https://docs.whop.com/api-reference/payments/list-payments.md)
>
> Read each payment behind a total.


## Related topics

- [Grow Sales with Whop](https://docs.whop.com/developer/growth/overview.md)
- [See Which Ad or Link Drove a Sale](https://docs.whop.com/developer/growth/see-what-drove-a-sale.md)
- [Whop Trends: Revenue & Growth Data on What Sells Online](https://docs.whop.com/developer/guides/trends.md)
