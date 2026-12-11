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

# Affiliate (Legacy API)

> An affiliate tracks a user's referral performance and commission earnings for a company, including retention rates, revenue metrics, and payout configurations.

> [!NOTE]
>
> This page documents the Legacy API, which is still supported. Before you start
> a new integration, check [API Stability](https://docs.whop.com/api-reference/stability.md) to see
> whether a newer version of this resource exists.

```json Example theme={null}
{
	"active_members_count": 42,
	"company": {
		"id": "biz_xxxxxxxxxxxxxx",
		"title": "<string>"
	},
	"created_at": "2023-12-01T05:00:00.401Z",
	"customer_retention_rate": "<string>",
	"customer_retention_rate_ninety_days": "<string>",
	"id": "aff_xxxxxxxxxxxxxx",
	"monthly_recurring_revenue_usd": "<string>",
	"status": "active",
	"total_overrides_count": 42,
	"total_referral_earnings_usd": "<string>",
	"total_referrals_count": 42,
	"total_revenue_usd": "<string>",
	"updated_at": "2023-12-01T05:00:00.401Z",
	"user": {
		"id": "user_xxxxxxxxxxxxx",
		"name": "Dana Whitfield",
		"username": "danawhitfield"
	}
}
```

**active\_members\_count** `integer` *required*

The total active members of the affiliate

Example: `42`

**company** `object` *required*

The company attached to this affiliate

**child attributes**

**id** `string` *required*

The unique identifier for the company.

Example: `biz_xxxxxxxxxxxxxx`

**title** `string` *required*

The written name of the company.

**created\_at** `string\<date-time\>` *required*

The datetime the affiliate was created.

Example: `2023-12-01T05:00:00.401Z`

**customer\_retention\_rate** `string` *required*

The percentage of referred customers who are still active members

**customer\_retention\_rate\_ninety\_days** `string` *required*

The percentage of referred customers who remained active over the last 90 days

**id** `string` *required*

The unique identifier for the affiliate.

Example: `aff_xxxxxxxxxxxxxx`

**monthly\_recurring\_revenue\_usd** `string` *required*

The monthly recurring revenue generated by this affiliate's referrals,
formatted as a USD currency string

**status** `Status | null` *required*

The status of the affiliate

Available options: `active`, `archived`, `deleted`

**total\_overrides\_count** `integer` *required*

The total count of all overrides for this affiliate

Example: `42`

**total\_referral\_earnings\_usd** `string` *required*

The total commission earnings paid to this affiliate, formatted as a USD
currency string

**total\_referrals\_count** `integer` *required*

The total referrals of the affiliate

Example: `42`

**total\_revenue\_usd** `string` *required*

The total revenue generated from this affiliate's referrals, formatted as a
USD currency string

**updated\_at** `string\<date-time\>` *required*

The datetime the affiliate was last updated.

Example: `2023-12-01T05:00:00.401Z`

**user** `object` *required*

The user attached to this affiliate

**child attributes**

**id** `string` *required*

The unique identifier for the user.

Example: `user_xxxxxxxxxxxxx`

**name** `string | null` *required*

The display name set on the user's Whop profile. Null if the user has not set a name.

Example: `Dana Whitfield`

**username** `string | null` *required*

The unique username chosen by the user for their Whop profile. Null if the user has not set a username.

Example: `danawhitfield`


## Related topics

- [Create Affiliate (Legacy API)](https://docs.whop.com/api-reference/legacy/affiliates/create-affiliate.md)
- [Archive Affiliate (Legacy API)](https://docs.whop.com/api-reference/legacy/affiliates/archive-affiliate.md)
- [Unarchive Affiliate (Legacy API)](https://docs.whop.com/api-reference/legacy/affiliates/unarchive-affiliate.md)
