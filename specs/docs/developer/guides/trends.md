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

# Whop Trends: Revenue & Growth Data on What Sells Online

> Economic data from payments across Whop: industry revenue, growth, average order value, and customers, free through the API, CLI, and MCP server.

<video controls autoPlay muted loop playsInline poster="/images/trends-launch-poster.jpg" src="https://mintcdn.com/whop/PGw4prn7WBst9ISn/how-to-videos/trends-launch.mp4?fit=max&auto=format&n=PGw4prn7WBst9ISn&q=85&s=ef30ae99fb9534600aff7d0e6681d319" alt="Whop Trends launch video: trending industries, market maps, and an industry page" />

Whop Trends covers about 1,000 industries and thousands of product categories across seven business models. Use it to see which markets are growing, how much businesses in a niche earn, and what customers pay. Browse it at [whop.com/trends](https://whop.com/trends/), or follow this guide to pull the same figures into an AI agent, your own code, or your terminal.

## Get your first answer

You'll ask one question three ways: which industries on Whop made the most money in the last 30 days, compared with the 30 days before.

**1. Choose a way in**

> [tab] AI agent
>
> Add the [Whop MCP server](https://docs.whop.com/developer/guides/ai_and_mcp.md) to an AI client such as Claude or Cursor. Your browser opens Whop's sign-in screen the first time you use it:
>
> ```text theme={null}
> https://mcp.whop.com/mcp
> ```

> [tab] API
>
> Nothing to set up. [Retrieve platform trends](https://docs.whop.com/api-reference/stats/retrieve-platform-trends.md) needs no API key. A company API key gets a 403 on it, so send the request with no key.

> [tab] CLI
>
> Install the [Whop CLI](https://docs.whop.com/cli/overview.md) and sign in through your browser:
>
> ```bash theme={null}
> npm install -g @whop/cli
> whop login
> ```

**2. Ask what's growing**

> [tab] AI agent
>
> Paste this prompt:
>
> ```text theme={null}
> Using Whop Trends, which industries grew the most in the last 30 days
> compared with the 30 days before? Show gross revenue for both periods.
> ```
>
> If the agent can't find Trends, tell it to search operations for `platform trends`. The operation is `get_platform_trends_report`.

> [tab] API
>
> ```bash theme={null}
> curl --get "https://api.whop.com/api/v1/stats/reports/platform_trends" \
>   --data-urlencode "breakdown_by=industry_type" \
>   --data-urlencode "columns=business_type,gross_revenue,businesses" \
>   --data-urlencode "windows=30d,prev:30d" \
>   --data-urlencode "first=10"
> ```
>
> The response has one entry in `data.reports` per window, each with ranked `rows`. Rows line up across windows, so you compare `gross_revenue` in the first entry with the second to get growth.

> [tab] CLI
>
> Pass `platform` as the account to chart a metric across Whop. This returns weekly gross revenue, split by business model:
>
> ```bash theme={null}
> whop stats time-series get gross_revenue \
>   --account_id platform \
>   --breakdown_by business_type \
>   --from 2026-09-01 \
>   --to 2026-11-30 \
>   --interval week
> ```

That's the whole loop. Every recipe below is the same request with a different breakdown, filter, or set of columns. [Trends metrics and definitions](https://docs.whop.com/developer/guides/trends-metrics.md) lists every one.

## Recipes

Each recipe shows a prompt for an AI agent, an API request, and a CLI command where one exists. Select the run button under a recipe to see its live result on this page.

### Find a growing industry

Rank industries by revenue against the period before, and count the businesses that started selling in each one. Rising `new_businesses` beside rising revenue marks a niche that's still opening up.

> [tab] AI agent
>
> ```text theme={null}
> Using Whop Trends, which industries grew the most in the last 30 days
> compared with the 30 days before? Show gross revenue for both periods.
> ```

> [tab] API
>
> ```bash theme={null}
> curl --get "https://api.whop.com/api/v1/stats/reports/platform_trends" \
>   --data-urlencode "breakdown_by=industry_type" \
>   --data-urlencode "columns=business_type,gross_revenue,businesses,new_businesses" \
>   --data-urlencode "windows=30d,prev:30d" \
>   --data-urlencode "first=10"
> ```

> [tab] CLI
>
> Chart weekly gross revenue for one industry:
>
> ```bash theme={null}
> whop stats time-series get gross_revenue \
>   --account_id platform \
>   --industry_type options_trading \
>   --from 2026-09-01 \
>   --to 2026-11-30 \
>   --interval week
> ```

### Price your product

Filter to your industry and leave out `breakdown_by` to get one row for the whole niche. `repeat_rate` is a fraction, so `0.4` means 40% of customers paid more than once.

> [tab] AI agent
>
> ```text theme={null}
> Using Whop Trends, what's the average order value and repeat rate for
> options trading businesses over the last 90 days?
> ```

> [tab] API
>
> ```bash theme={null}
> curl --get "https://api.whop.com/api/v1/stats/reports/platform_trends" \
>   --data-urlencode "industry_type=options_trading" \
>   --data-urlencode "columns=aov,median_gross_revenue,repeat_rate,businesses" \
>   --data-urlencode "windows=90d"
> ```

### Find where the buyers are

Break down by the customer's country, filtered to the kind of business you run. Swap `customer_country` for `account_country` to see where the sellers are instead.

> [tab] AI agent
>
> ```text theme={null}
> Using Whop Trends, which countries spend the most on education products?
> ```

> [tab] API
>
> ```bash theme={null}
> curl --get "https://api.whop.com/api/v1/stats/reports/platform_trends" \
>   --data-urlencode "breakdown_by=customer_country" \
>   --data-urlencode "business_type=education" \
>   --data-urlencode "columns=gross_revenue,customers,aov" \
>   --data-urlencode "first=10"
> ```

> [tab] CLI
>
> Break daily sales volume for education businesses down by customer country:
>
> ```bash theme={null}
> whop stats time-series get gmv_usd \
>   --account_id platform \
>   --business_type education \
>   --breakdown_by customer_country \
>   --from 2026-11-01 \
>   --to 2026-11-07
> ```

### Check how crowded a niche is

Count the businesses selling in an industry and how fast new ones arrive.

> [tab] AI agent
>
> ```text theme={null}
> Using Whop Trends, how many businesses sell in options trading, and how
> many of them are new in the last 30 days?
> ```

> [tab] API
>
> ```bash theme={null}
> curl --get "https://api.whop.com/api/v1/stats/reports/platform_trends" \
>   --data-urlencode "industry_type=options_trading" \
>   --data-urlencode "columns=businesses,new_businesses,median_gross_revenue" \
>   --data-urlencode "windows=30d,prev:30d"
> ```

> [tab] CLI
>
> Chart the new businesses in one industry, day by day:
>
> ```bash theme={null}
> whop stats time-series get new_businesses \
>   --account_id platform \
>   --industry_type options_trading \
>   --from 2026-11-01 \
>   --to 2026-11-30
> ```

### Compare business models over time

See where the platform is heading by comparing the seven business models side by side.

> [tab] AI agent
>
> ```text theme={null}
> Using Whop Trends, compare gross revenue by business type for the last
> 30 days against the 30 days before.
> ```

> [tab] API
>
> ```bash theme={null}
> curl --get "https://api.whop.com/api/v1/stats/reports/platform_trends" \
>   --data-urlencode "breakdown_by=business_type" \
>   --data-urlencode "columns=gross_revenue,businesses,aov" \
>   --data-urlencode "windows=30d,prev:30d"
> ```

> [tab] CLI
>
> Chart weekly gross revenue split by business model:
>
> ```bash theme={null}
> whop stats time-series get gross_revenue \
>   --account_id platform \
>   --breakdown_by business_type \
>   --from 2026-11-01 \
>   --to 2026-11-30 \
>   --interval week
> ```

## Troubleshooting

| What you see | Why | Fix |
| - | - | - |
| `403` from the API | You sent a company API key. | Send the request with no key. |
| A row or a number is missing | Trends reports aggregates only and leaves out figures with too few businesses behind them. | Widen the time window or remove a filter. |
| The agent says it has no Trends tool | The report isn't one of the agent's listed tools. | Ask it to search operations for `platform trends`. |

## Next steps

> [card] [Trends metrics and definitions](https://docs.whop.com/developer/guides/trends-metrics.md)
>
> What each metric means, plus windows, growth, and slices.

> [card] [Retrieve platform trends](https://docs.whop.com/api-reference/stats/retrieve-platform-trends.md)
>
> Every parameter and the full response schema.

> [card] [AI and MCP](https://docs.whop.com/developer/guides/ai_and_mcp.md)
>
> Connect an AI agent to Whop.

> [card] [Stats API](https://docs.whop.com/developer/guides/stats.md)
>
> Chart your own account's revenue over time.


## Related topics

- [Whop Trends Metrics and Definitions](https://docs.whop.com/developer/guides/trends-metrics.md)
- [HubSpot](https://docs.whop.com/third-party-integrations/hubspot.md)
- [Retrieve Platform Trends](https://docs.whop.com/api-reference/stats/retrieve-platform-trends.md)
