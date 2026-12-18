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

# Launch Your First Ad Campaign

> Create and launch an ad campaign with the Whop Ads API.

Running an ad takes two stages. First you set up your account: a payment method, the Whop Pixel, and a creative. Then you launch with four API calls. You create a campaign, add an ad group that holds the targeting and budget, add an ad that holds the creative, then launch. Whop reviews the ad, runs it on external ad networks, and bills your account for the spend.

Pick this if you want to run ads for your own business from code. To learn how campaigns, billing, and results work first, read [Advertise with Whop Ads](https://docs.whop.com/developer/ads/overview.md).

## Before you begin

* **An API key with the ads permissions.** It needs `ad_campaign:create`, `ad_campaign:update`, and `ad_campaign:basic:read`. See [Permissions](https://docs.whop.com/developer/guides/permissions.md).
* **Your account ID.** It starts with `biz_` and follows `dashboard/` in your dashboard URL.
* **A landing page you can edit**, or a whop.com store page.
* **An image or video** for the ad.

## Set up your account

Do these once per account. Skip any step you've already done.

**1. Connect a payment method**

Ads bill to your Whop balance or a card. An API key can connect the Whop balance. It needs `ad_campaign:create`.

```bash cURL theme={null}
curl -X PATCH https://api.whop.com/api/v1/accounts/biz_xxxxxxxxxxxxx/preferences \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "ads_payment_methods": {
      "primary": { "type": "platform_balance" }
    }
  }'
```

```typescript TypeScript theme={null}
import { WhopClient } from "@whop/sdk";

const client = new WhopClient({ token: process.env.WHOP_API_KEY });

await client.accounts.preferences.update({
  account_id: "biz_xxxxxxxxxxxxx",
  ads_payment_methods: { primary: { type: "platform_balance" } },
});
```

```python Python theme={null}
import os
from whop_sdk import Whop

client = Whop(token=os.environ["WHOP_API_KEY"])

client.accounts.preferences.update(
    "biz_xxxxxxxxxxxxx",
    ads_payment_methods={"primary": {"type": "platform_balance"}},
)
```

With no `id`, Whop uses the account's default balance. To pay by card, add the card in your dashboard's Ads settings. An API key can't connect a card, because a card needs a signed-in user.

You can build a draft without a payment method, but you can't launch.

**2. Add a logo and a banner image**

When your key has `company:update`, launching needs both on your account. Set them in the dashboard or with [`PATCH /accounts/{id}`](https://docs.whop.com/api-reference/accounts/update-account).

**3. Install the Whop Pixel**

The pixel counts results, and Whop rejects an ad whose landing page doesn't have it. A whop.com store page needs no setup.

On your own site, paste this inside the `<head>` of every page in your funnel. Replace `biz_xxxxxxxxxxxxx` with your account ID.

```html Pixel snippet theme={null}
<script>
!function(w,d,s,u,n,a,b){if(w[n])return;a=w[n]={q:[],t:+new Date,s:[],o:u,track:function(){a.q.push([+new Date].concat([].slice.call(arguments)))},setScope:function(){a.s=[].slice.call(arguments).filter(function(x){return typeof x==="string"});a.q.push([+new Date,"setScope"].concat(a.s))},scope:function(){var c=[].slice.call(arguments);return{track:function(){a.q.push([+new Date].concat([].slice.call(arguments)).concat([{__scope:c}]))}}}};b=d.createElement(s);b.async=1;b.src=u+"/s.js";d.getElementsByTagName(s)[0].parentNode.insertBefore(b,d.getElementsByTagName(s)[0])}(window,document,"script","https://t.whop.tw","whop");
whop.setScope("biz_xxxxxxxxxxxxx");
whop.track("page");
</script>
```

For steps outside Whop checkout, such as a lead form or your own checkout, add a `whop.track` call. [Install the Whop Pixel](https://docs.whop.com/developer/ads/pixel.md) covers events and site builders such as Shopify and WordPress.

**4. Upload a creative**

Create a file record, then `PUT` the image or video to the `upload_url` it returns.

```typescript TypeScript theme={null}
import { readFile } from "node:fs/promises";

const file = await client.files.create({ filename: "showroom.jpg" });

await fetch(file.upload_url!, {
  method: "PUT",
  headers: file.upload_headers as Record<string, string>,
  body: await readFile("./showroom.jpg"),
});
```

```python Python theme={null}
import requests

file = client.files.create(filename="showroom.jpg")

with open("./showroom.jpg", "rb") as contents:
    requests.put(file.upload_url, headers=file.upload_headers or {}, data=contents)
```

Keep the file's `id`, which starts with `file_`. The file is usable once its `upload_status` is `ready`. [Upload files](https://docs.whop.com/developer/guides/upload-files.md#confirm-the-upload-finished) shows how to wait for that.

To generate a creative instead, call [`POST /media/generate`](https://docs.whop.com/api-reference/media/generate-media-asset).

> [!NOTE]
>
> Budgets and costs are in USD. To state a budget in your account's ads reporting currency instead, send `budget_amount_local` in place of `budget_amount`.

## Launch a campaign

**1. Create the campaign**

A campaign sets the objective: `awareness`, `traffic`, `leads`, or `sales`. You can't change the objective later. `title` and `objective` are the only required fields.

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/ad_campaigns \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxx",
    "title": "Ceramic coating spring launch",
    "objective": "sales"
  }'
```

```typescript TypeScript theme={null}
const campaign = await client.adCampaigns.create({
  account_id: "biz_xxxxxxxxxxxxx",
  title: "Ceramic coating spring launch",
  objective: "sales",
});
```

```python Python theme={null}
campaign = client.ad_campaigns.create(
    account_id="biz_xxxxxxxxxxxxx",
    title="Ceramic coating spring launch",
    objective="sales",
)
```

The campaign starts with `status: "draft"`. Nothing runs and Whop bills nothing until you launch it. Keep its `id`, which starts with `adcamp_`.

**2. Create the ad group**

An ad group holds the targeting, the budget, and the conversion event the ads optimize for.

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/ad_groups \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "ad_campaign_id": "adcamp_xxxxxxxxxxxxx",
    "title": "US buyers",
    "budget_amount": 25,
    "conversion_event": "purchase",
    "desired_cost_per_result": 15,
    "regions": { "include": { "countries": ["US"] } }
  }'
```

```typescript TypeScript theme={null}
const adGroup = await client.adGroups.create({
  ad_campaign_id: "adcamp_xxxxxxxxxxxxx",
  title: "US buyers",
  budget_amount: 25,
  conversion_event: "purchase",
  desired_cost_per_result: 15,
  regions: { include: { countries: ["US"] } },
});
```

```python Python theme={null}
ad_group = client.ad_groups.create(
    ad_campaign_id="adcamp_xxxxxxxxxxxxx",
    title="US buyers",
    budget_amount=25,
    conversion_event="purchase",
    desired_cost_per_result=15,
    regions={"include": {"countries": ["US"]}},
)
```

| Field | What to send |
| - | - |
| `budget_amount` | The daily budget in USD, at least \$5. |
| `conversion_event` | The pixel event to optimize for, such as `purchase` or `lead`. A `sales` or `leads` campaign needs one before it launches. |
| `desired_cost_per_result` | The cost per result you want, in USD. Launching needs one on each ad group or on the campaign. |
| `regions` | Where to deliver. Use ISO 3166 codes: countries such as `US`, and US states such as `US-CA`. |

Leave out `demographics` and `devices` to reach every age, gender, and device. Some [countries can't be targeted](https://docs.whop.com/developer/ads/overview.md#countries-you-cannot-target).

Keep the ad group's `id`, which starts with `adgrp_`.

**3. Create the ad**

The ad holds what people see: the creative, the copy, the button, and the page it links to.

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/ads \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "ad_group_id": "adgrp_xxxxxxxxxxxxx",
    "title": "Showroom shine",
    "primary_texts": [{ "text": "Three-year ceramic coating, booked online in under a minute." }],
    "headlines": [{ "text": "Showroom shine, guaranteed" }],
    "call_to_action": "book_now",
    "url": "https://yoursite.com/ceramic-coating",
    "creatives": [{ "id": "file_xxxxxxxxxxxxx" }]
  }'
```

```typescript TypeScript theme={null}
const ad = await client.ads.create({
  ad_group_id: "adgrp_xxxxxxxxxxxxx",
  title: "Showroom shine",
  primary_texts: [{ text: "Three-year ceramic coating, booked online in under a minute." }],
  headlines: [{ text: "Showroom shine, guaranteed" }],
  call_to_action: "book_now",
  url: "https://yoursite.com/ceramic-coating",
  creatives: [{ id: "file_xxxxxxxxxxxxx" }],
});
```

```python Python theme={null}
ad = client.ads.create(
    ad_group_id="adgrp_xxxxxxxxxxxxx",
    title="Showroom shine",
    primary_texts=[{"text": "Three-year ceramic coating, booked online in under a minute."}],
    headlines=[{"text": "Showroom shine, guaranteed"}],
    call_to_action="book_now",
    url="https://yoursite.com/ceramic-coating",
    creatives=[{"id": "file_xxxxxxxxxxxxx"}],
)
```

Each entry in `primary_texts` and `headlines` is an object with a `text` field. Send several entries to give the ad text variations. A creative entry with no `format` is the original asset, and every ad needs one.

If Whop can't find the pixel on `url`, the request fails with a `400` that names the page. [Install the pixel](#set-up-your-account) there and send the request again.

**4. Launch the campaign**

Set the campaign's `status` to `active`.

```bash cURL theme={null}
curl -X PATCH https://api.whop.com/api/v1/ad_campaigns/adcamp_xxxxxxxxxxxxx \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "status": "active" }'
```

```typescript TypeScript theme={null}
const launched = await client.adCampaigns.update({
  id: "adcamp_xxxxxxxxxxxxx",
  status: "active",
});

console.log(launched.status, launched.delivery_status);
```

```python Python theme={null}
launched = client.ad_campaigns.update(
    "adcamp_xxxxxxxxxxxxx",
    status="active",
)

print(launched.status, launched.delivery_status)
```

Whop checks the campaign before it accepts the launch. If something is missing, you get a `400` whose message says what to fix, and the campaign stays a draft. [Why a campaign isn't delivering](https://docs.whop.com/developer/ads/why-a-campaign-isnt-delivering.md) lists the messages and their fixes.

After a launch, `status` is `active` and `delivery_status` shows whether ads are delivering. A new ad passes through `in_review` while Whop reviews its content, so expect a wait before it delivers.

> [!WARNING]
>
> Launching spends real money. A new account that pays by card can get a temporary hold on the card at launch. See [Paying for ads](https://docs.whop.com/developer/ads/overview.md#paying-for-ads).

**5. Read the results**

Retrieve the campaign. Pass `stats_from` and `stats_to` to choose the window the numbers cover.

```bash cURL theme={null}
curl "https://api.whop.com/api/v1/ad_campaigns/adcamp_xxxxxxxxxxxxx?stats_from=2026-12-01&stats_to=2026-12-07" \
  -H "Authorization: Bearer $WHOP_API_KEY"
```

```typescript TypeScript theme={null}
const results = await client.adCampaigns.retrieve({
  id: "adcamp_xxxxxxxxxxxxx",
  stats_from: "2026-12-01",
  stats_to: "2026-12-07",
});

console.log(results.delivery_status, results.spend, results.results, results.cost_per_result);
```

```python Python theme={null}
results = client.ad_campaigns.retrieve(
    "adcamp_xxxxxxxxxxxxx",
    stats_from="2026-12-01",
    stats_to="2026-12-07",
)

print(results.delivery_status, results.spend, results.results, results.cost_per_result)
```

| Field | What it tells you |
| - | - |
| `delivery_status` | Whether the campaign is delivering right now, and if not, why. |
| `spend` | The amount charged to you, in `spend_currency`. |
| `result_event` | The pixel event the campaign is judged on, such as `purchase`. |
| `results` | How many of those events the Whop Pixel attributed to the campaign. |
| `cost_per_result` | `spend` divided by `results`. |
| `return_on_ad_spend` | Purchase value divided by spend. |

[Ad groups](https://docs.whop.com/api-reference/ad-groups/retrieve-an-ad-group.md) and [ads](https://docs.whop.com/api-reference/ads/retrieve-an-ad.md) carry the same fields, so you can see which one performs.

## Pause and resume

To stop spending, call [`POST /ad_campaigns/{id}/pause`](https://docs.whop.com/api-reference/ad-campaigns/pause-an-ad-campaign). To start again, call [`POST /ad_campaigns/{id}/unpause`](https://docs.whop.com/api-reference/ad-campaigns/unpause-an-ad-campaign). Ad groups and ads have the same two actions.

> [!TIP]
>
> [`POST /ads`](https://docs.whop.com/api-reference/ads/create-an-ad) also accepts an inline `ad_group` with an inline `ad_campaign`. That one request creates all three and launches them. The [Ads API overview](https://docs.whop.com/api-reference/ads/overview.md) shows that request.

## Next steps

> [card] [Why a campaign isn't delivering](https://docs.whop.com/developer/ads/why-a-campaign-isnt-delivering.md)
>
> Find the cause when a launched campaign shows no spend.

> [card] [Install the Whop Pixel](https://docs.whop.com/developer/ads/pixel.md)
>
> Track leads, bookings, and sales so your results are counted.

> [card] [Send server-side events](https://docs.whop.com/developer/ads/events-api.md)
>
> Report conversions that happen where no pixel runs.

> [card] [Ads API reference](https://docs.whop.com/api-reference/ad-campaigns/ad-campaign)
>
> Every field on campaigns, ad groups, and ads.


## Related topics

- [Why a Campaign Isn't Delivering](https://docs.whop.com/developer/ads/why-a-campaign-isnt-delivering.md)
- [Grow Sales with Whop](https://docs.whop.com/developer/growth/overview.md)
- [Advertise with Whop Ads](https://docs.whop.com/developer/ads/overview.md)
