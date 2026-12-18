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

# Advertise with Whop Ads

> Buy ads on external ad networks from your Whop account.

Advertising lets you buy ads on external ad networks from your Whop account. You create a campaign through the API, and Whop reviews it, runs it wherever it will get results across the internet, including ad networks, and handles billing. You don't connect an ad account or social profile of your own.

## What you can build

* **Run campaigns** with an objective, a budget, and a schedule.
* **Target an audience** by location, demographics, devices, languages, and keywords, or upload a customer list as an [audience](https://docs.whop.com/api-reference/audiences/audience).
* **Generate creatives** as AI images or video from a prompt, or supply your own assets.
* **Read attributed performance**: spend, results, cost per result, and return on ad spend, on the campaign object.

## Countries you cannot target

Whop doesn't allow campaigns to target these countries:

| Country | Country code |
| - | - |
| Sudan | `SD` |
| Russia | `RU` |
| Cuba | `CU` |
| Iran | `IR` |
| North Korea | `KP` |

Whop rejects a request that creates an ad group or changes its countries when the request includes one of these codes. Remove the code and send the request again.

## Before you spend

A live ad needs two things. You set up each one once.

* **A payment method**, either your Whop balance or a card. Connect it in the dashboard or with `ads_payment_methods` on `PATCH /accounts/{account_id}/preferences`. Drafts work without one.
* **The Whop Pixel** on your landing page. A whop.com store page needs no setup. Any other page needs [the pixel](https://docs.whop.com/developer/ads/pixel.md) first.

[Launch your first ad campaign](https://docs.whop.com/developer/ads/launch-your-first-campaign.md#set-up-your-account) walks through both. The [Ads API overview](https://docs.whop.com/api-reference/ads/overview.md) lists the scopes each call needs and the error you get when a setup step is missing.

## Core objects

Advertising has one hierarchy. A campaign holds ad groups, and an ad group holds ads. [Core Concepts](https://docs.whop.com/developer/concepts.md) defines each object.

**ad campaign** `adcamp_`

Holds the objective and the budget strategy. See [Ad Campaigns](https://docs.whop.com/api-reference/ad-campaigns/ad-campaign).

**ad group** `adgrp_`

Holds targeting, the conversion event, the schedule, and its own budget by default. See [Ad Groups](https://docs.whop.com/api-reference/ad-groups/ad-group).

**ad** `ad_`

Holds the creatives, the copy variants, the call to action, and the destination URL. See [Ads](https://docs.whop.com/api-reference/ads/ad).

[`POST /ads`](https://docs.whop.com/api-reference/ads/create-an-ad) accepts an inline `ad_group`, and that ad group accepts an inline `ad_campaign`. One request then creates all three in a single transaction. To attach the ad to an existing ad group, pass `ad_group_id` instead.

To launch later, set `status` to `draft` on the inline `ad_campaign`, then activate it with [`PATCH /ad_campaigns/{id}`](https://docs.whop.com/api-reference/ad-campaigns/update-an-ad-campaign).

A budget lives at one level. By default, each ad group has its own budget. To put one budget on the campaign instead, set `budget_optimization` to `ad_campaign`.

## How results are counted

Whop reports the results that the **Whop Pixel** attributed, not the ad network's own counts.

`result_event` names the conversion event a campaign is judged on. `results` is the pixel-attributed count of that event, and `cost_per_result` is spend divided by `results`.

Two cases return `null`:

* **The ad groups optimize toward different goals.** `result_event` is `null`, and `results` is the sum of each ad group's own attributed results.
* **Nothing Whop can attribute is being optimized for.** Both fields are `null`, not zero.

## Desired cost per result

A campaign's `desired_cost_per_result` is the cost per result, in USD, that you want. It's a target. It isn't a cost cap or a bid cap, and it doesn't change how the campaign's ads bid. Affiliates running the campaign see it as the cost per result to aim for. Set it to `null` to clear the target.

An ad group's `desired_cost_per_result` is a different setting. With a `bid_type` of `average_target` or `maximum_target`, it's the ad group's cost cap or bid cap.

## Paying for ads

Spend accrues as ads deliver, and Whop charges it afterward. **Billing belongs to the account, not to a campaign.** Each collection combines the account's eligible unpaid spend into one payment on the account's ads payment methods. You don't set a payment method or request a retry for each campaign. A campaign's `spend` is the amount charged to you, in `spend_currency`.

When Whop collects depends on accrued spend and billing thresholds, so an account can have more than one payment in a day.

AI creative generation has its own charge, taken from your balance. A request with too little balance returns a `402` with a `deposit_url`.

### Card holds for new accounts

A new account that pays by card can get a temporary hold on the card for its next stretch of spend.

* **Amount.** One day of budget across the account's live campaigns, at least $15 and at most $250.
* **Capture.** Once spend reaches the hold, Whop captures it in full. Whop releases a hold that isn't used up and charges what the account owes, so you pay only for spend that happened.
* **Credits.** An account with Whop credits gets no hold until it has spent them.
* **At launch.** Launching or resuming a campaign opens a hold when none is open. A declined hold refuses the request.
* **Later declines.** When the next hold is declined, delivery stops before more spend. The campaign shows the same `payment_failed` state as a failed payment.

### When a payment fails

An account payment failure blocks delivery across its billable campaigns. Each affected campaign reports `delivery_status: "payment_failed"`, while its configured `status` stays `active` or `paused`. Read `delivery_status` to see whether a campaign can deliver, and `issues` for the failure reason.

The account can't activate campaigns while it has unresolved payment failures. You can still pause a campaign to keep it off after payment recovery. Whop also schedules automatic retries. You can request a retry after fixing the payment method.

### Retry a payment

1. In your account's Ads dashboard, select **Update payment method** in the failed-payment banner, or open Ads settings and select **Billing**. Update the account's card or fund the balance it uses.
2. Select **Retry payment** once for the account. From code, call [Retry Failed Ads Payments](https://docs.whop.com/api-reference/accounts/retry-failed-ads-payments.md) with the account's `biz_` ID and `ad_campaign:update` permission.
3. Wait for the background attempt. A `202` response with `queued: true` confirms the job was accepted, **not that the payment succeeded**. Read the account's [ad campaigns](https://docs.whop.com/api-reference/ad-campaigns/list-ad-campaigns.md) for the outcome.
4. After the payment settles, the block clears. Delivery can show `processing` while Whop recalculates it. Campaigns configured as active can resume if their other delivery requirements are met. Campaigns configured as paused stay paused.

```bash theme={null}
curl -X POST "https://api.whop.com/api/v1/accounts/biz_YOUR_ACCOUNT/retry_ads_payment" \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-09-22"
```

```json theme={null}
{ "account_id": "biz_YOUR_ACCOUNT", "queued": true }
```

Repeated requests while an account retry is queued or running return an error asking you to wait. If the payment fails again, delivery stays blocked. Check the failure reason and fix the payment method before you try again. Don't loop over campaigns to retry each one.

An older campaign whose `status` was already `payment_failed` returns to `paused` after a successful retry, because Whop didn't keep its earlier setting.

## Why a campaign isn't delivering

`delivery_status` is the first field to read when a campaign exists but nothing is happening. [Why a campaign isn't delivering](https://docs.whop.com/developer/ads/why-a-campaign-isnt-delivering.md) lists each value that stops delivery, its cause, and its fix. It also covers refused launches and failed payments.

Ads and ad groups carry their own `delivery_status` with different values. A new ad passes through `in_review` before it delivers.

## Where to go next

> [card] [Launch your first ad campaign](https://docs.whop.com/developer/ads/launch-your-first-campaign.md)
>
> Campaign, ad group, ad, and launch, step by step.

> [card] [Install the pixel](https://docs.whop.com/developer/ads/pixel.md)
>
> Install it so Whop can count your results.

> [card] [Build an audience](https://docs.whop.com/api-reference/audiences/create-audience.md)
>
> Upload a customer list to target or exclude.

> [card] [Ads reference](https://docs.whop.com/api-reference/ad-campaigns/ad-campaign)
>
> Every advertising endpoint, with a playground.


## Related topics

- [Grow Sales with Whop](https://docs.whop.com/developer/growth/overview.md)
- [Launch Your First Ad Campaign](https://docs.whop.com/developer/ads/launch-your-first-campaign.md)
- [Why a Campaign Isn't Delivering](https://docs.whop.com/developer/ads/why-a-campaign-isnt-delivering.md)
