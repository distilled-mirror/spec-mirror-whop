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

# Why a Campaign Isn't Delivering

> Fix a Whop Ads campaign that shows no spend.

A campaign reports why it isn't delivering in its `delivery_status` and `issues` fields. Read them, then find the cause on this page.

Pick this if a launch request failed, or a launched campaign shows no impressions or spend. To build a campaign, see [Launch your first ad campaign](https://docs.whop.com/developer/ads/launch-your-first-campaign.md).

## Read the campaign's status

[Retrieve the campaign](https://docs.whop.com/api-reference/ad-campaigns/retrieve-an-ad-campaign.md) and read these fields.

| Field | What it tells you |
| - | - |
| `status` | What you configured, such as `draft`, `active`, or `paused`. |
| `delivery_status` | Whether ads are delivering right now, and if not, why. Read this first. |
| `issues` | Open problems. Each has a `message` that says how to fix it and the `resource_id` it's attached to. |

```bash cURL theme={null}
curl https://api.whop.com/api/v1/ad_campaigns/adcamp_xxxxxxxxxxxxx \
  -H "Authorization: Bearer $WHOP_API_KEY"
```

```typescript TypeScript theme={null}
const campaign = await client.adCampaigns.retrieve({ id: "adcamp_xxxxxxxxxxxxx" });

console.log(campaign.status, campaign.delivery_status, campaign.issues);
```

```python Python theme={null}
campaign = client.ad_campaigns.retrieve("adcamp_xxxxxxxxxxxxx")

print(campaign.status, campaign.delivery_status, campaign.issues)
```

Several states can be true at once, and `delivery_status` reports only the highest-ranked one:

1. `payment_failed` always wins.
2. `completed` comes next when the campaign has ended or spent its lifetime budget, even if it has open issues.
3. `rejected`, then `draft`, then `paused`.
4. `issues`, then `scheduled`, then `active`.

`in_review`, `off_schedule`, and `learning` replace `active` when they apply, and `revise_content` replaces `processing`.

Ad groups and ads carry their own `delivery_status` and `issues`. When the campaign's value doesn't explain the problem, [list its ads](https://docs.whop.com/api-reference/ads/list-ads.md) and read theirs.

## The launch request failed

Setting `status` to `active` returns a `400` when something is missing, and the campaign stays a draft. Each refusal below carries an `error.code`: branch on it, not on the message, whose wording can change. A `400` with no code isn't in this table, and its message says what to fix.

| `error.code` | Message contains | Fix |
| - | - | - |
| `campaign_launch_ad_group_required` | `Add at least one ad group before launching` | Create an ad group, and an ad in each one. |
| `campaign_launch_ads_required` | `Add at least one ad to these ad groups before launching` | Create an ad in each ad group the message names. |
| `campaign_launch_creative_required` | `Add a creative to these ads` | Set `creatives` on each ad named. |
| `destination_url_required`, `search_url_required` | `Add a destination URL to these ads` | Set `url` on each ad named. |
| `campaign_launch_destination_url_invalid` | `Fix the destination URL on these ads before launching` | Correct `url` on each ad the message names. |
| `campaign_launch_conversion_event_required` | `Choose a conversion event for these ad groups` | Set `conversion_event` on each ad group named. |
| `campaign_launch_budget_required` | `Add a budget to these ad groups` | Set `budget_amount` on each ad group named. |
| `cost_per_result_required` | `Add a desired cost per result to these ad groups` | Set `desired_cost_per_result` on each ad group named. |
| `budget_fix_required` | `Fix these budgets before launching` | Follow the message. A daily budget is at least \$5. |
| `company_branding_required` | `to your business before launching a campaign` | Add the missing `logo` or `banner_image` with [`PATCH /accounts/{id}`](https://docs.whop.com/api-reference/accounts/update-account). |
| `campaign_launch_requires_draft` | `Only draft campaigns can be launched` | The campaign was already launched. Unpause it instead. |
| `ads_launch_needs_agreement` | `Accept the Whop Ads services agreement before launching` | Accept the agreement in your dashboard's Ads settings. |
| `ads_launch_needs_payment_method` | `Account must have an ads payment method configured` | Connect a card or your Whop balance in your dashboard's Ads settings, or set `ads_payment_methods` with `PATCH /accounts/{account_id}/preferences`. |
| `ads_launch_balance_short` | `Your Whop balance or platform credits must cover one day of ad budget` | Add funds, or lower the budgets. |
| `ads_payment_method_unusable` | `Your ads payment method is no longer usable` | Connect a different payment method. |
| `ads_unpaid_campaign` | `paused due to a failed payment` | Another campaign has an unpaid balance. See [The payment failed](#the-payment-failed). |
| `ads_payment_method_unverified` | `We couldn't verify your payment method` | Whop couldn't authorize your card. Update it in the dashboard. |

Creating an ad fails with `The Whop pixel was not detected on <url>` when the landing page has no pixel. [Install the pixel](https://docs.whop.com/developer/ads/pixel.md) there, or link to your whop.com store page.

## The campaign is waiting

Every state here except `draft` ends without action from you. A review can end in `rejected` or `revise_content`, which the next section covers.

| `delivery_status` | What it means |
| - | - |
| `draft` | You haven't launched the campaign. Set `status` to `active`. |
| `in_review` | Whop is reviewing an ad's content. Every new ad passes through this. |
| `processing` | The campaign hasn't reached the ad network yet, or it's being recalculated after a payment retry. |
| `scheduled` | The start is in the future. Read `starts_at` on the campaign and its ad groups. |
| `off_schedule` | The current hour is outside the `delivery_schedule`. Read `next_schedule_change_at` for when it turns on. API versions before `2026-12-04-1` report `scheduled` instead. |

## Content review stopped the ads

| `delivery_status` | What it means | Fix |
| - | - | - |
| `rejected` | Every ad in the campaign was rejected. | Read each ad's `issues` and `content_review`, then change the ad. |
| `revise_content` | Content review keeps every waiting ad off at least one ad network. | Read each ad's `content_review`. |
| `issues` | The campaign has open issues, every ad has one, or an ad group was rejected and nothing else is delivering. | Read the `issues` array and follow each `message`. |

On an ad, `content_review.tags` lists each rule the review found. A tag with `blocking: true` stops the ad until you fix it with [`PATCH /ads/{id}`](https://docs.whop.com/api-reference/ads/update-an-ad).

When `content_review.blocked_by_website` is `true`, the problem is on the landing page. Fix the page, then [appeal the ad](https://docs.whop.com/api-reference/ads/appeal-an-ad.md) with `type: "website"`. You can appeal an ad once an hour.

## The payment failed

`delivery_status` is `payment_failed`, while `status` stays `active` or `paused`. Billing belongs to the account, so one failed payment blocks every billable campaign on it, and you can't launch another.

Fix the payment method, then retry the payment once for the account. [Retry a payment](https://docs.whop.com/developer/ads/overview.md#retry-a-payment) has the steps. After the payment settles, active campaigns can resume and paused campaigns stay paused.

A new account that pays by card also stops here when a card hold is declined. See [Paying for ads](https://docs.whop.com/developer/ads/overview.md#paying-for-ads).

## The campaign is paused or completed

| `delivery_status` | Why | Fix |
| - | - | - |
| `paused` | You paused the campaign or every ad group in it, or you deleted its last ad or ad group. | Add an ad if none is left, then call [Unpause an Ad Campaign](https://docs.whop.com/api-reference/ad-campaigns/unpause-an-ad-campaign.md). At least one ad group must be active. |
| `completed` | The campaign's end time has passed. A campaign with no end never completes. | Create a new campaign to keep advertising. |

## A country was rejected

Whop doesn't allow ads to target Sudan (`SD`), Russia (`RU`), Cuba (`CU`), Iran (`IR`), or North Korea (`KP`). A request that creates an ad group or changes its countries fails when it includes one. Remove the code from `regions` and send the request again.

## Next steps

> [card] [Launch your first ad campaign](https://docs.whop.com/developer/ads/launch-your-first-campaign.md)
>
> Create a campaign, an ad group, and an ad, then launch.

> [card] [Advertise with Whop Ads](https://docs.whop.com/developer/ads/overview.md)
>
> How billing, card holds, and results work.

> [card] [Install the Whop Pixel](https://docs.whop.com/developer/ads/pixel.md)
>
> Whop counts results only after you install it.

> [card] [Ad Campaigns API](https://docs.whop.com/api-reference/ad-campaigns/ad-campaign)
>
> Every field on the campaign object.


## Related topics

- [Advertise with Whop Ads](https://docs.whop.com/developer/ads/overview.md)
- [Launch Your First Ad Campaign](https://docs.whop.com/developer/ads/launch-your-first-campaign.md)
- [Grow Sales with Whop](https://docs.whop.com/developer/growth/overview.md)
