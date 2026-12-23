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

# Track Sales and Traffic

> Find a metric key and query an account's metrics over time, with filters and breakdowns.

Use an account API key with [`stats:read`](https://docs.whop.com/developer/guides/permissions) to track sales or checkout views. For figures across Whop, see [Whop Trends](https://docs.whop.com/developer/guides/trends.md).

## Find a metric key

Start with [`GET /stats`](https://docs.whop.com/api-reference/stats/list-metrics). Each metric lists its key, unit, intervals, and supported properties. Use its key in [`GET /stats/{metric}/time_series`](https://docs.whop.com/api-reference/stats/build-time-series).

## Track daily sales

For daily gross merchandise value in US dollars, use `gmv`. To read August 1 through 7, set `to` to August 8. This route stops before `to`.

```bash theme={null}
curl --get "https://api.whop.com/api/v1/stats/gmv/time_series" \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-08-4" \
  --data-urlencode "account_id=YOUR_ACCOUNT_ID" \
  --data-urlencode "from=2026-08-01" \
  --data-urlencode "to=2026-08-08" \
  --data-urlencode "interval=day"
```

Read `data.periods[0].rows`. Each row gives the start of the day in `interval_start` and the dollar amount in `gmv.amount`.

## Count checkout views

The [metrics glossary](https://docs.whop.com/api-reference/stats/stats#metrics-glossary) lists additional keys. These use [`GET /stats/time_series/{metric}`](https://docs.whop.com/api-reference/stats/retrieve-metric-time-series), with the key **after** `time_series`.

Use `events` to count hosted and embedded checkout views. This route includes the `to` date, so August 7 gives you the same seven days.

```bash theme={null}
curl --get "https://api.whop.com/api/v1/stats/time_series/events" \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-08-4" \
  --data-urlencode "account_id=YOUR_ACCOUNT_ID" \
  --data-urlencode "from=2026-08-01" \
  --data-urlencode "to=2026-08-07" \
  --data-urlencode "event=page.checkout.view,page.checkout.embedded.view" \
  --data-urlencode "breakdown_by=metric"
```

Read the entry named `count` in `data.totals` for the whole week. For daily counts, look for `count` in each point's `breakdown` in `data.points`.


## Related topics

- [Grow Sales with Whop](https://docs.whop.com/developer/growth/overview.md)
- [Pull Your Revenue Numbers](https://docs.whop.com/developer/growth/pull-revenue-numbers.md)
- [Create Promo Codes](https://docs.whop.com/developer/payments/create-promo-codes.md)
