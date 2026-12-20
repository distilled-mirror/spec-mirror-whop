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

# See Which Ad or Link Drove a Sale

> Track UTMs and sources on Whop sales.

Whop records where a buyer came from when the checkout carries campaign parameters. You tag the checkout once, then read the source of each sale from the Events API.

Pick this if you want to credit sales to a campaign, an email, or a link in your own reporting. For campaigns you run through Whop Ads, the results are already on the campaign. See [Advertise with Whop Ads](https://docs.whop.com/developer/ads/overview.md#how-results-are-counted).

## Before you begin

* **An API key** with one of `company:basic:read`, `member:basic:read`, or `member:journey:read`. See [Permissions](https://docs.whop.com/developer/guides/permissions.md).
* **Your account ID.** It starts with `biz_`.

## Tag the checkout

How you tag depends on where the buyer pays.

### A checkout link

Add the parameters to the link you share.

```text Checkout link theme={null}
https://whop.com/checkout/plan_xxxxxxxxxxxxx?utm_source=newsletter&utm_campaign=spring-launch
```

| Parameter | What it records |
| - | - |
| `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content` | The standard campaign parameters. |
| Any other `utm_*` parameter | Your own campaign fields, up to 20 of them. |
| `source` | Your own label for where the link was placed. |
| `trackingLinkId` | A [tracking link](https://docs.whop.com/manage-your-business/growth-marketing/tracking-links.md) you created in the dashboard. |
| `a` | The affiliate who referred the buyer. |

Whop keeps the first 512 characters of each value.

### Checkout element

The element doesn't read your page's URL. Pass the values in the `attribution` option when you create it.

```javascript Checkout element theme={null}
const params = new URLSearchParams(window.location.search);

const checkout = window.WhopElements().checkout.create({
	checkoutConfiguration: "ch_xxxxxxxxxxxxx",
	attribution: {
		utmSource: params.get("utm_source") ?? undefined,
		utmCampaign: params.get("utm_campaign") ?? undefined,
		source: "pricing-page",
	},
});
```

`attribution` also takes `utmMedium`, `utmTerm`, `utmContent`, `trackingLinkId`, `funnelId`, and a `utm` object for any other `utm_*` key. You can set it only when you create the element. See the [Checkout element options](https://docs.whop.com/elements/latest/checkout/overview).

### Pages before the checkout

On your own site, the [Whop Pixel](https://docs.whop.com/developer/ads/pixel.md) reads UTMs and ad click IDs from each page's URL. When you redirect a visitor from one page to the next, keep the query string.

## Read what drove each sale

List the account's purchase events for a time range.

```bash cURL theme={null}
curl --get "https://api.whop.com/api/v1/events" \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  --data-urlencode "account_id=biz_xxxxxxxxxxxxx" \
  --data-urlencode "event=payment.completed" \
  --data-urlencode "from=2026-12-01T00:00:00Z" \
  --data-urlencode "to=2026-12-08T00:00:00Z"
```

```typescript TypeScript theme={null}
import { WhopClient } from "@whop/sdk";

const client = new WhopClient({ token: process.env.WHOP_API_KEY });

const events = await client.events.list({
	account_id: "biz_xxxxxxxxxxxxx",
	event: "payment.completed",
	from: "2026-12-01T00:00:00Z",
	to: "2026-12-08T00:00:00Z",
});

for await (const event of events) {
	console.log(event.person_id, event.total_usd_amount);
}
```

```python Python theme={null}
import os
from datetime import datetime, timezone
from whop_sdk import Whop

client = Whop(token=os.environ["WHOP_API_KEY"])

events = client.events.list(
    account_id="biz_xxxxxxxxxxxxx",
    event="payment.completed",
    from_=datetime(2026, 12, 1, tzinfo=timezone.utc),
    to=datetime(2026, 12, 8, tzinfo=timezone.utc),
)

for event in events:
    print(event.person_id, event.total_usd_amount)
```

`from` and `to` are ISO 8601 timestamps with a time zone, such as `2026-12-01T00:00:00Z`. A date alone is rejected.

A `payment.completed` event doesn't carry the checkout's UTMs. They're on the buyer's page-view events. To read them, list the events again with the buyer's `person_id` as `identifier`.

An event has these fields. The `context` fields are set on page-view events.

| Field | What it tells you |
| - | - |
| `context.utm_source`, `context.utm_medium`, `context.utm_campaign`, `context.utm_term`, `context.utm_content` | The campaign parameters on the page view. |
| `context.source_type` | How the event counts as an acquisition touch, such as an ad click. |
| `context.ad_campaign_id`, `context.ad_id` | The Whop Ads campaign and ad, when an ad drove the visit. |
| `context.ad_click_type` | Which ad network's click ID identified the click, such as `fbclid` or `gclid`. |
| `referrer_url` | The page the visitor came from. |
| `total_usd_amount` | The sale's value in USD. |
| `person_id` | The buyer. Pass it as `identifier` to read that person's whole journey. |

### Filter to one source

| Parameter | What it selects |
| - | - |
| `utm_source` | Events that carried these `utm_source` values, comma-separated. |
| `source` | Sales credited to one source: `direct`, `referrer:<domain>`, `ext:meta:*` for an ad platform, or `whop:<campaign>:*` for a Whop Ads campaign. |
| `attribution_model` | Which touch gets the credit for `source`: `last_touch` (default) or `first_touch`. |

## List buyers by source

To see who a source brought in, list the account's people. Each person carries the source of their first and their last visit.

```bash cURL theme={null}
curl --get "https://api.whop.com/api/v1/people" \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  --data-urlencode "account_id=biz_xxxxxxxxxxxxx" \
  --data-urlencode "has_purchased=true" \
  --data-urlencode "source=referrer:example.com"
```

| Field | What it tells you |
| - | - |
| `first_source` | Where the person first came from, with a `type` such as `referrer` and the time it happened. |
| `last_source` | Where their most recent visit came from. |
| `purchase_count`, `ltv` | How many purchases they made and their total value in USD. |

`source` takes the same values as on events: `direct`, `referrer:<domain>`, `ext:<platform>:*`, or `whop:<campaign>:*`. It doesn't take a raw `utm_source` value. Set `attribution_model` to `first_touch` to match on the first visit instead of the last.

## Count sales by source

To get totals instead of a list, query the `events` metric of the [Stats API](https://docs.whop.com/developer/guides/stats.md). Pass `breakdown_by=metric` and `group_by=source`.

```bash cURL theme={null}
curl --get "https://api.whop.com/api/v1/stats/time_series/events" \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  --data-urlencode "account_id=biz_xxxxxxxxxxxxx" \
  --data-urlencode "from=2026-12-01" \
  --data-urlencode "to=2026-12-08" \
  --data-urlencode "event=payment.completed" \
  --data-urlencode "breakdown_by=metric" \
  --data-urlencode "group_by=source"
```

The `people` metric takes the same parameters and counts distinct buyers. `breakdown_by=source` returns a `400` on both.

> [!NOTE]
>
> The sandbox doesn't record events or people, so these calls return nothing there. Check them against a live account.

## Send the source to your own systems

The `payment.succeeded` webhook has no UTM fields. To carry a value through to the webhook, set `metadata` when you create the checkout. Whop returns it on the payment.

```javascript Checkout element theme={null}
const checkout = window.WhopElements().checkout.create({
	checkoutConfiguration: "ch_xxxxxxxxxxxxx",
	metadata: { utm_source: "newsletter", utm_campaign: "spring-launch" },
});
```

`metadata` takes up to 40 string pairs.

## Next steps

> [card] [Pull your revenue numbers](https://docs.whop.com/developer/growth/pull-revenue-numbers.md)
>
> Totals by month and by product.

> [card] [Events API reference](https://docs.whop.com/api-reference/events/event)
>
> Every field and filter on an event.

> [card] [Tracking links](https://docs.whop.com/manage-your-business/growth-marketing/tracking-links.md)
>
> Create a link for each channel in the dashboard.


## Related topics

- [Grow Sales with Whop](https://docs.whop.com/developer/growth/overview.md)
- [Pull Your Revenue Numbers](https://docs.whop.com/developer/growth/pull-revenue-numbers.md)
- [Launch Your First Ad Campaign](https://docs.whop.com/developer/ads/launch-your-first-campaign.md)
