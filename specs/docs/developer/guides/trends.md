> ## Documentation Index
> Fetch the complete documentation index at: https://docs.whop.com/llms.txt
> Use this file to discover all available pages before exploring further.

> ## Agent Instructions
> Treat these docs and the Whop MCP server as the source of truth for Whop API behavior. Don't infer endpoint behavior from marketing pages.
> MCP server: connect https://mcp.whop.com/mcp (streamable HTTP, browser sign-in, no API key in the client config) to search these docs and read or change live Whop data. Setup: https://docs.whop.com/developer/guides/ai_and_mcp.md
> Whop CLI: install with `curl -fsSL https://whop.com/install.sh | sh` to scaffold, run, and deploy Whop apps and websites. It acts on production, not the sandbox. Overview: https://docs.whop.com/cli/overview.md Agent mode: https://docs.whop.com/cli/agent-mode.md
> Hosting: Whop serves a site or app from the build `whop apps deploy` uploads, with rollbacks, secrets, and server logs. Guide: https://docs.whop.com/developer/websites/hosting.md
> Plugins: in Claude Code, run `/plugin marketplace add whopio/plugins`, then `/plugin install whop@whop`. Guide: https://docs.whop.com/developer/guides/plugins/claude-code.md Every agent tool: https://docs.whop.com/developer/ai/overview.md
> Environments: build and test in the sandbox (API `https://sandbox-api.whop.com/api/v1`, keys at https://sandbox.whop.com/dashboard/developer, SDK environment `Sandbox`; no real money). Production (API `https://api.whop.com/api/v1`, keys at https://whop.com/dashboard/developer, SDK environment `Production`, the SDK default) moves real money, so use it only at launch. The two share no accounts, keys, products, or webhooks, and their keys look identical: never mix them. Sandbox guide: https://docs.whop.com/developer/guides/sandbox.md Comparison: https://docs.whop.com/developer/quickstart.md
> API: send `Authorization: Bearer <API_KEY>` from your server only, and pin a dated version with the `Api-Version-Date` header. OpenAPI spec: https://api.whop.com/api/v1/openapi.json
> Which API: build on the Current API, whose pages live under https://docs.whop.com/api-reference/ (start at https://docs.whop.com/api-reference/overview.md). Pages under /api-reference/legacy/ are the Legacy API. Use one only when https://docs.whop.com/api-reference/stability.md lists the resource as Legacy-only.

# Whop Trends: Industry Revenue and Growth Data API

> Creator economy statistics from Whop Trends: industry revenue, growth, average order value, and customers, free through the API, CLI, and MCP server.

Whop Trends is live revenue and growth data for online businesses, drawn from payments across Whop. It covers about 1,000 industries and thousands of product categories across seven business models: services, ecommerce, education, software, platform, events, and brick and mortar. Browse it at [whop.com/trends](https://whop.com/trends/), or pull the same figures into your own tools, spreadsheets, and AI agents.

Use it to see which markets are growing, how much businesses in a niche earn, and what customers pay.

## Browse Whop Trends on whop.com

Each business model, industry, and product category has its own page:

| Page | What it shows |
| - | - |
| [Trends home](https://whop.com/trends/) | Revenue and growth across Whop |
| [Services](https://whop.com/trends/services/) | Every services industry, ranked by revenue |
| [Education](https://whop.com/trends/education/) | Every education industry, ranked by revenue |
| [Career coaching](https://whop.com/trends/education/career_coaching/) | Revenue, growth, and average order value for one industry |
| [Fastest-growing markets](https://whop.com/trends/leaderboard/) | The fastest-growing and highest-earning markets |

## Metrics and definitions

Every figure comes from completed payments to businesses on Whop. You can read each metric over any time window and compare it with the period before.

| Metric | Key | Definition |
| - | - | - |
| Gross revenue | `gross_revenue` | Total payments in the window |
| Businesses | `businesses` | Businesses that made a sale |
| Payments | `payments` | Number of payments |
| Average order value | `aov` | Gross revenue divided by payments |
| Customers | `customers` | Unique paying customers |
| Repeat rate | `repeat_rate` | Share of customers who paid more than once |
| New businesses and customers | `new_businesses`, `new_customers` | First-time sellers and buyers |
| Median business revenue | `median_gross_revenue` | The middle business's gross revenue |
| Average ages | `avg_business_age`, `avg_owner_age`, `avg_customer_age` | Months for businesses, years for owners and customers |

### Windows and growth

Pick up to four windows per request: `1d`, `7d`, `30d`, `90d`, `365d`, `mtd`, `qtd`, `ytd`, `all_time`, or a custom range like `2026-09-01..2026-10-01`. Prefix any window with `prev:` for the equal-length period before it. Request `30d,prev:30d` and compare the two to get growth.

### Slices

Split the report with `breakdown_by`:

* `business_type`: services, ecommerce, education, software, platform, events, or brick and mortar
* `industry_type`: for example `career_coaching` or `womens_clothing`
* `product_category`: the kind of product sold
* `account_country`: where the business is located
* `customer_country`: where the customer is located

Filter with the same names, such as `business_type=education` or `account_country=US`. Whop Trends reports aggregates only and never names a business. An industry lists its top five product categories only once it has at least three.

## Get Whop Trends data from the API

[Retrieve platform trends](https://docs.whop.com/api-reference/stats/retrieve-platform-trends.md) needs no API key. A company API key gets a 403 on it: send the request with no key, or use the CLI or MCP server. This request ranks industries by revenue over the last 30 days and the 30 days before:

```bash theme={null}
curl --get "https://api.whop.com/api/v1/stats/reports/platform_trends" \
  --data-urlencode "breakdown_by=industry_type" \
  --data-urlencode "columns=industry_type,business_type,gross_revenue,businesses,aov" \
  --data-urlencode "windows=30d,prev:30d" \
  --data-urlencode "order=gross_revenue" \
  --data-urlencode "first=2"
```

The response holds one entry in `reports` per window, each with ranked `rows`:

```json theme={null}
{
  "data": {
    "report": "platform_trends",
    "breakdown_by": "industry_type",
    "reports": [
      {
        "window": { "key": "30d", "from": "2026-10-30T00:00:00Z", "to": "2026-11-29T00:00:00Z" },
        "rows": [
          {
            "industry_type": { "id": "womens_clothing", "name": "Women's clothing" },
            "business_type": { "id": "ecommerce", "name": "Ecommerce" },
            "gross_revenue": { "currency": "usd", "amount": "34337048.56" },
            "businesses": 1159,
            "aov": { "currency": "usd", "amount": "72.80" }
          }
        ]
      },
      { "window": { "key": "prev:30d" }, "rows": ["..."] }
    ],
    "data_as_of": "2026-11-29T00:23:20Z"
  },
  "page_info": { "end_cursor": "Mg", "has_next_page": true }
}
```

Money values are decimal strings in `amount`. Pass `convert_to` to change the currency, and `after` with `page_info.end_cursor` to fetch the next page.

> [!NOTE]
>
> Use `mode=public` to read the same figures Trends shows on whop.com. It's the default for requests without an API key. `mode=global` is for credentials that read stats on Whop.

## Use Whop Trends from the CLI

With the [Whop CLI](https://docs.whop.com/cli/overview.md) installed and signed in:

```bash theme={null}
whop stats reports platform_trends --breakdown_by industry_type --windows 30d,prev:30d --order gross_revenue
```

See [CLI commands](https://docs.whop.com/cli/commands.md) for the full list of `stats` commands.

## Use Whop Trends with AI agents

Connect your AI agent to the [Whop MCP server](https://docs.whop.com/developer/guides/ai_and_mcp.md) at `https://mcp.whop.com/mcp`. Then ask in plain words, for example "Which industries on Whop grew fastest in the last 30 days?"

Agents find the report by searching operations for `platform trends`, then run `get_platform_trends_report` with `call_read_operation`:

```json theme={null}
{
  "operation": "get_platform_trends_report",
  "arguments": {
    "breakdown_by": "industry_type",
    "windows": "30d,prev:30d",
    "columns": "industry_type,gross_revenue,businesses",
    "first": 20
  }
}
```

## Example use cases

* **Find the fastest-growing industries.** Request `windows=30d,prev:30d` with `breakdown_by=industry_type`, then compare each industry's `gross_revenue` across the two windows.
* **Research a niche before you start.** Filter to one `industry_type` and read `businesses`, `median_gross_revenue`, and `repeat_rate` to see how crowded it's and what a typical business earns.
* **Compare average order value.** Break down by `business_type` or `product_category` with the `aov` column to price a product against its market.
* **Find where customers are.** Break down by `customer_country` to see which countries spend the most in your industry.

## Frequently asked questions

> [accordion] What's Whop Trends?
>
> Whop Trends is live revenue, growth, and customer data for online businesses on Whop. It's grouped by business model, industry, product category, and country.

> [accordion] Is Whop Trends free?
>
> Yes. The pages on [whop.com/trends](https://whop.com/trends/) and the API need no payment, and the API needs no API key.

> [accordion] Does Whop Trends show individual businesses?
>
> No. Every figure is an aggregate across businesses, so you can research a market without seeing who sells in it.

> [accordion] Where do the numbers come from?
>
> From completed payments across Whop. They describe businesses that sell on Whop, not the whole internet.

## Next steps

> [card] [Retrieve platform trends](https://docs.whop.com/api-reference/stats/retrieve-platform-trends.md)
>
> Every parameter and the full response schema.

> [card] [Stats API](https://docs.whop.com/developer/guides/stats.md)
>
> Chart your own account's revenue over time.

> [card] [AI and MCP](https://docs.whop.com/developer/guides/ai_and_mcp.md)
>
> Connect an AI agent to Whop.

> [card] [Whop CLI](https://docs.whop.com/cli/overview.md)
>
> Run reports from your terminal.


## Related topics

- [Retrieve Platform Trends](https://docs.whop.com/api-reference/stats/retrieve-platform-trends.md)
- [Stats API](https://docs.whop.com/developer/guides/stats.md)
- [Whop API Overview](https://docs.whop.com/api-reference/overview.md)
