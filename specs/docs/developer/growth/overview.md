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

# Grow Sales with Whop

> Run ads, earn as a partner, and measure sales on Whop.

Use Whop to bring in more buyers and see what brought them.

## Get started

### Most popular

> [card] [Launch your first ad campaign](https://docs.whop.com/developer/ads/launch-your-first-campaign.md)
>
> Create a campaign with a budget, an audience, and a creative.

> [card] [Become a partner](https://docs.whop.com/developer/partners/become-a-partner.md)
>
> Enroll, get your referral link, and earn on the businesses you refer.

## Run ad campaigns

Buy ads from your Whop account. Whop bills the account.

> [card] [Advertise with Whop Ads](https://docs.whop.com/developer/ads/overview.md)
>
> What you can build: campaigns, audiences, creatives, and performance.

> [card] [Launch your first ad campaign](https://docs.whop.com/developer/ads/launch-your-first-campaign.md)
>
> Create a campaign, an ad group, and an ad, then launch.

> [card] [Install the Whop Pixel](https://docs.whop.com/developer/ads/pixel.md)
>
> Count the leads and sales your ads bring in.

> [card] [Why a campaign isn't delivering](https://docs.whop.com/developer/ads/why-a-campaign-isnt-delivering.md)
>
> Find the cause when a launched campaign shows no spend.

## Refer businesses as a partner

Refer businesses to Whop and earn on their activity for as long as the referral lasts.

> [card] [Become a partner](https://docs.whop.com/developer/partners/become-a-partner.md)
>
> Enroll and read your tier and payout rates.

> [card] [Refer businesses as a partner](https://docs.whop.com/developer/partners/overview.md)
>
> How the Partners program works and what the API covers.

> [card] [Refer a business](https://docs.whop.com/developer/partners/refer-a-business.md)
>
> Create a referral link and get credited for the business.

> [card] [Read partner earnings](https://docs.whop.com/developer/partners/read-partner-earnings.md)
>
> See what each referral earned you.

## Measure and convert

### Track sales

> [card] [Pull your revenue numbers](https://docs.whop.com/developer/growth/pull-revenue-numbers.md)
>
> Revenue, MRR, and refunds by month and by product.

> [card] [See which ad or link drove a sale](https://docs.whop.com/developer/growth/see-what-drove-a-sale.md)
>
> Record UTMs on the checkout and read the source of each sale.

> [card] [Track sales and traffic](https://docs.whop.com/developer/guides/stats.md)
>
> Query an account's metrics over time with the Stats API.

> [card] [Send server-side events](https://docs.whop.com/developer/ads/events-api.md)
>
> Send conversions from your server and tie them to the pixel's visitor.

### The pixel on other platforms

Install the Whop Pixel on the platform that hosts your funnel.

* Stores: [Shopify](https://docs.whop.com/developer/ads/platforms/shopify.md) and [WooCommerce](https://docs.whop.com/developer/ads/platforms/woocommerce.md)
* Sites and funnels: [WordPress](https://docs.whop.com/developer/ads/platforms/wordpress.md), [ClickFunnels](https://docs.whop.com/developer/ads/platforms/clickfunnels.md), [GoHighLevel](https://docs.whop.com/developer/ads/platforms/gohighlevel.md), and [Kajabi](https://docs.whop.com/developer/ads/platforms/kajabi.md)
* Booking and webinars: [Calendly](https://docs.whop.com/developer/ads/platforms/calendly.md), [iClosed](https://docs.whop.com/developer/ads/platforms/iclosed.md), and [WebinarJam](https://docs.whop.com/developer/ads/platforms/webinarjam.md)

### Sales and accounting tools

> [card] [HubSpot](https://docs.whop.com/third-party-integrations/hubspot.md)
>
> Sync payments and subscriptions, and send checkout links from deals.

> [card] [GoHighLevel](https://docs.whop.com/third-party-integrations/gohighlevel.md)
>
> Use Whop as the payment provider for links, invoices, and subscriptions.

> [card] [QuickBooks](https://docs.whop.com/third-party-integrations/quickbooks.md)
>
> Record sales, refunds, and payouts in QuickBooks Online.

> [card] [Xero](https://docs.whop.com/third-party-integrations/xero.md)
>
> Send sales, fees, refunds, and payouts to Xero.

> [card] [Zapier](https://docs.whop.com/third-party-integrations/zapier.md)
>
> Start Zaps from Whop events and act on Whop from other apps.

## More ways to grow

> [card] [Run affiliate commissions](https://docs.whop.com/developer/guides/affiliates.md)
>
> Pay people a commission on the sales they refer.


## Related topics

- [Read Partner Earnings](https://docs.whop.com/developer/partners/read-partner-earnings.md)
- [Install the Whop Pixel](https://docs.whop.com/developer/ads/pixel.md)
- [Track Sales and Traffic](https://docs.whop.com/developer/guides/stats.md)
