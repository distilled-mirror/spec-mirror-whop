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

# Refer Businesses as a Partner

> Earn by referring businesses to Whop.

Refer a business to Whop and you earn on its activity for as long as the referral lasts. The Partners API enrolls you, creates your referral links, and reports what each referred business earns you.

## What you can build

* **A referral program you run yourself**, sharing your own link with your own audience.
* **Reporting on what you referred**: which businesses are still active, and what each produces.
* **Earnings statements** itemized to the transaction and rate behind every line.
* **A public standings page** from the partner leaderboard. Other partners appear by country and city, without names.

## Core objects

The program has three objects: the partner, the referred business, and the partner earning. [Core Concepts](https://docs.whop.com/developer/concepts.md) defines each.

## Enrolling

[`POST /partners`](https://docs.whop.com/api-reference/partners/enroll-as-a-whop-partner) enrolls the calling user and makes their partner businesses eligible for earnings. [Become a Whop Partner](https://docs.whop.com/developer/partners/become-a-partner.md) walks through it.

* **Credential.** The call needs a user OAuth token with `partner:create`. An account API key can't enroll.
* **Response.** It returns `whop_partner_enabled_at` and `referral_link`, the user's partner link.
* **Credit.** Whop credits a signup only through a saved referral link. The `referral_link` you get back is one. [Create more](https://docs.whop.com/developer/partners/refer-a-business.md#share-a-referral-link) to tell campaigns apart.
* **Repeat calls.** The call is safe to repeat. Enrolling again keeps the original enrollment time.

Reading referrals and earnings needs `partner:basic:read` or `referral:basic:read`. See [Permissions](https://docs.whop.com/developer/guides/permissions.md).

## What you earn on

You earn on product sales, Whop Ads spend, balance transfers, card interchange, and withdrawals. Ad spend pays a share of the spend itself. The other four pay a share of Whop's profit.

[Read partner earnings](https://docs.whop.com/developer/partners/read-partner-earnings.md) covers the rate for each source, the status of every earning, and the leaderboard.

## Where to go next

> [card] [Become a Whop Partner](https://docs.whop.com/developer/partners/become-a-partner.md)
>
> Enroll and get your referral link.

> [card] [Refer a business](https://docs.whop.com/developer/partners/refer-a-business.md)
>
> Send a referral request or share a link, and track its status.

> [card] [Read partner earnings](https://docs.whop.com/developer/partners/read-partner-earnings.md)
>
> Your referred businesses, what each earned, and the leaderboard.

> [card] [Partners reference](https://docs.whop.com/api-reference/partners/partner)
>
> Every partner endpoint, with a playground.


## Related topics

- [Grow Sales with Whop](https://docs.whop.com/developer/growth/overview.md)
- [Become a Whop Partner](https://docs.whop.com/developer/partners/become-a-partner.md)
- [Refer a Business to Whop](https://docs.whop.com/developer/partners/refer-a-business.md)
