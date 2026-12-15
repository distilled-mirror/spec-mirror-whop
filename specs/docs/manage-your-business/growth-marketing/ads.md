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

# Whop Ads

> Create ad campaigns in your Whop dashboard, run them wherever they'll get results, and measure results with first-party attribution from real buyer data

Whop Ads lets creators and businesses advertise across the internet from one dashboard inside Whop. You create a campaign, and Whop reviews it and runs it wherever it will get results across the internet, including ad networks. Whop's first-party attribution pixel ([the Whop Pixel](#whop-attribution-pixel)) measures the results. **No setup fees, no monthly fees, no minimum spend.**

You bring the strategy, creative, targeting, and budget. Whop Ads isn't a managed service.

## How it works

1. **You create a campaign** in the **Ads** tab: its objective, budget, targeting, and ads.
2. **Whop reviews it.** Whop checks that your creative and copy meet its policy before your campaign runs.
3. **Whop runs it** wherever it will get results across the internet, including ad networks.
4. **You see results and pay for spend in Whop.** Spend and any ad rejections show in your dashboard, and the Whop Pixel attributes your conversions.

You don't connect a social profile or an ad account of your own.

## Pricing

It's free to use Whop Ads. There are no platform, setup, or monthly fees when you run ads through the Whop dashboard — you only pay for ad spend, and you can fund it three ways:

| Funding method | Processing fee | Rewards |
| - | - | - |
| **Credit card** | None | Earn your card's normal points/rewards |
| **Whop Card** | None | Spend directly from your Whop balance |
| **Pending Whop balance** | None | Spend unsettled revenue same-day instead of waiting 4–5 days |

## Get started

### 1. Open the Ads tab

Open the **Ads** tab in your Whop business dashboard. There's no application or waitlist — every business can launch ads today.

### 2. Set up billing

Add a payment method in Ads settings. You need one to launch a campaign, but you can build drafts without it. If Whop asks you to sign the Whop Ads agreement, sign it before you launch.

### 3. Install the Whop Pixel (if you use your own site)

Whop tracks purchases on a Whop checkout automatically. If your ads send people to a page outside whop.com, [install the Whop Pixel](https://docs.whop.com/developer/ads/pixel.md) there first.

### 4. Import custom audiences (optional)

Bring your custom audiences over from your existing ad account into your Whop ad account.

### 5. Create and launch your campaign

Choose a campaign type, objective, budget, targeting, and ads, then launch. Your ads start delivering once Whop's review passes.

> [!TIP]
>
> Invite your media buyer or team with the **Advertiser** role on Whop. They get access to the Ads dashboard only — not your analytics, payouts, or business settings.

## Whop attribution pixel

The Whop Pixel is Whop's first-party attribution pixel. Whop owns the underlying payments stack, so the pixel attributes conversions from real payment data instead of browser signals. This keeps attribution accurate as third-party cookies disappear.

[Install the Whop Pixel on your site](https://docs.whop.com/developer/ads/pixel.md) to start tracking conversions.

**Official integrations:**

* Everflow
* Triple Whale
* Cometly
* Trackbee
* Cortana
* Omni
* Hyros
* WeTracked

**Send conversions in and out:**

* Whop forwards your conversions to the ad networks your campaigns run on.
* Any platform that can fire events to an endpoint can report conversions to Whop through the [Events API](https://docs.whop.com/api-reference/events/create-event.md). Examples include sales platforms, funnel builders, form builders, and custom backends.

## Lookalike audiences

> [!NOTE]
>
> Lookalike audiences built from Whop's first-party buyer data are coming soon.

## Fund ad campaigns with Whop

Fund campaigns the same day from your **pending Whop balance** instead of waiting the usual 4–5 days for revenue to settle. This is especially useful when you're scaling fast and don't want cash flow to gate ad spend.

The **Whop Card** draws from your Whop balance, so you can put the revenue you earn on Whop directly toward ad spend.

You don't need a Whop Card to start — a regular credit card works on day one. [Learn more about Whop Cards](https://docs.whop.com/whop-finance/cards.md).

## Where your ads run

Whop runs your campaigns wherever they'll get results across the internet, including ad networks. If an ad gets rejected, the rejection shows on the ad as an issue so you know what to change.

> [!NOTE]
>
> Manage campaigns inside the Whop dashboard, not in an ad network's own ads manager. Reporting, the Whop Pixel, and billing live in the Whop UI, wherever your ads run.

## Who can advertise

Whop Ads supports legitimate ("white hat") businesses across most categories. Before you launch a campaign, Whop Ads runs **built-in compliance checks** to make sure your creatives and copy meet ad network requirements.

| Allowed | Not allowed |
| - | - |
| Trading and finance education | Fake or unverifiable income claims |
| Sports picks and handicapping | Fake testimonials |
| E-commerce | Lewd or adult content |
| Business opportunity and coaching | Scam-style or deceptive offers |
| Most information products | |

## Limits to know about

* A daily budget is at least \$5
* No credit lines — fund ad spend through a credit card, Whop Card, or pending Whop balance

## Next steps

> [card] [Tracking links](https://docs.whop.com/manage-your-business/growth-marketing/tracking-links.md)
>
> Build branded links to attribute traffic and conversions across channels.

> [card] [Promo codes](https://docs.whop.com/manage-your-business/growth-marketing/promo-codes.md)
>
> Run discounts and trials to convert paid traffic into paying members.

> [card] [Whop Cards](https://docs.whop.com/whop-finance/cards.md)
>
> Fund ad spend straight from your Whop balance and reinvest into your business.


## Related topics

- [Whop Partner Program Guide](https://docs.whop.com/partners.md)
- [Tracking Integrations](https://docs.whop.com/manage-your-business/growth-marketing/tracking-integrations.md)
- [Create a Whop](https://docs.whop.com/payments/create-a-whop.md)
