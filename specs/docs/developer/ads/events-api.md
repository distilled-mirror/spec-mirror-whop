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

# Send Server-Side Events

> Send conversion events from your server and tie them to the visitor the Whop Pixel already tracks.

The Events API is the server-side counterpart to the [Whop Pixel](https://docs.whop.com/developer/ads/pixel.md). [`POST /events`](https://docs.whop.com/api-reference/events/create-event) accepts the same events the pixel sends from the browser, so you can report conversions that happen where no pixel runs. That covers a sale closed in your CRM, a payment on your own backend, a webhook from a form or booking tool, or a call a rep marks as booked.

> [!NOTE]
>
> **Before you start**, you need three things:
>
> * The [Whop Pixel](https://docs.whop.com/developer/ads/pixel.md) installed on every page of your funnel. It creates the visitor ID this guide passes along.
> * An API key. [Create one](https://whop.com/dashboard/developer) under **Account API Keys**, and keep it on your server. Never put it in browser code.
> * Your account ID, the part of your dashboard URL after `dashboard/` that starts with `biz_`.

## When to use the Events API

Most integrations don't need this. The pixel already reports everything that happens in the browser, and Whop reads the visitor's IP address and location from the pixel's own requests. Use the Events API only when your server is the only place that knows a conversion happened. If a `whop.track` call can fire where the action happens, use that instead.

## Send a server event

### 1. Read the visitor ID in the browser

The pixel stores each visitor's ID in a first-party cookie named `_wuid` on your domain, and mirrors it to `localStorage` under the same key. The value looks like `wuid_k3j9x2m1p8q4r7s0t5u6`. Read it at the moment the visitor takes the action you'll later report, not at page load. The cookie exists only after the pixel snippet has run on the page.

```html Read the visitor ID theme={null}
<script>
  function whopVisitorId() {
    const match = document.cookie.match(/(?:^|;\s*)_wuid=([^;]*)/);
    if (match) return match[1];
    try {
      return localStorage.getItem("_wuid") || undefined;
    } catch {
      return undefined;
    }
  }
</script>
```

Each subdomain gets its own `_wuid`. The pixel links them to one person, so read whichever cookie is on the page where the handoff happens.

### 2. Send it to your server with the action

Attach the visitor ID to whatever request already carries the action to your backend: a form post, a checkout call, a signup request. Capture the page URL at the same time. It carries the UTMs and click IDs that your server can't see otherwise.

```html Hidden form fields theme={null}
<form id="quote-form" action="/api/quotes" method="post">
  <input type="email" name="email" required />
  <input type="hidden" name="whop_visitor_id" />
  <input type="hidden" name="whop_page_url" />
  <button type="submit">Get a quote</button>
</form>

<script>
  document.getElementById("quote-form").addEventListener("submit", (e) => {
    e.target.whop_visitor_id.value = whopVisitorId() || "";
    e.target.whop_page_url.value = location.href;
  });
</script>
```

```html JSON request theme={null}
<script>
  async function submitQuote(email) {
    await fetch("/api/quotes", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        email,
        whop_visitor_id: whopVisitorId(),
        whop_page_url: location.href,
      }),
    });
  }
</script>
```

```javascript Same-host backend (Node) theme={null}
app.post("/api/quotes", (req, res) => {
  const lead = {
    email: req.body.email,
    whop_visitor_id: req.cookies._wuid,
    whop_page_url: req.body.whop_page_url,
  };
  // Store the lead, then respond.
});
```

If your backend answers on the same host as the page, the `_wuid` cookie arrives on the request by itself. Read it there instead of sending it from the browser. The cookie is set for that host only, so a request from `example.com` to `api.example.com` doesn't carry it.

Your server also sees the visitor's user agent on that request. Keep it.

### 3. Store it on the customer record

Save the visitor ID, page URL, and user agent on the lead, customer, or order. The conversion you report might happen days after the visit. A deal your sales team closes next week still needs the visitor ID from the original visit to attribute. Whop accepts events up to 28 days old.

### 4. Send the event

Post the event from your server with your API key. The example reports a lead from a visitor who arrived from an ad, filled out a quote form, and was then qualified in a CRM.

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/events \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxx",
    "type": "submit",
    "name": "lead",
    "deduplication_key": "lead_8f21c0",
    "occurred_at": "2026-09-03T14:32:11Z",
    "actor": {
      "anonymous_id": "wuid_k3j9x2m1p8q4r7s0t5u6",
      "email": "amara@example.com",
      "phone": "+15125550137",
      "first_name": "Amara",
      "last_name": "Okafor",
      "identifiers": {
        "external_id": "crm_8842",
        "fbp": "fb.1.1738368000.1094857623"
      }
    },
    "page": {
      "url": "https://example.com/quote?utm_meta_ad_id=120215678901234567&utm_meta_adset_id=120215678901234566&utm_meta_campaign_id=120215678901234565&utm_source=fb&utm_placement=Facebook_Mobile_Feed&utm_medium=paid_social&utm_content=Ceramic%20coating%20reel&utm_adset=Austin%20SUV%20owners&wacid=adcamp_xxxxxxxxxx&wasid=adgrp_xxxxxxxxxxx&waid=ad_xxxxxxxxxxxxx&fbclid=IwAR0example"
    },
    "device": {
      "user_agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 17_5 like Mac OS X) AppleWebKit/605.1.15"
    }
  }'
```

```typescript TypeScript theme={null}
import { WhopClient } from "@whop/sdk";

const client = new WhopClient({ token: process.env.WHOP_API_KEY });

await client.events.create({
  account_id: "biz_xxxxxxxxxxxxx",
  type: "submit",
  name: "lead",
  deduplication_key: "lead_8f21c0",
  occurred_at: "2026-09-03T14:32:11Z",
  actor: {
    anonymous_id: "wuid_k3j9x2m1p8q4r7s0t5u6",
    email: "amara@example.com",
    phone: "+15125550137",
    first_name: "Amara",
    last_name: "Okafor",
    identifiers: {
      external_id: "crm_8842",
      fbp: "fb.1.1738368000.1094857623",
    },
  },
  page: {
    url: "https://example.com/quote?utm_meta_ad_id=120215678901234567&utm_meta_adset_id=120215678901234566&utm_meta_campaign_id=120215678901234565&utm_source=fb&utm_placement=Facebook_Mobile_Feed&utm_medium=paid_social&utm_content=Ceramic%20coating%20reel&utm_adset=Austin%20SUV%20owners&wacid=adcamp_xxxxxxxxxx&wasid=adgrp_xxxxxxxxxxx&waid=ad_xxxxxxxxxxxxx&fbclid=IwAR0example",
  },
  device: {
    user_agent: "Mozilla/5.0 (iPhone; CPU iPhone OS 17_5 like Mac OS X) AppleWebKit/605.1.15",
  },
});
```

```python Python theme={null}
import os
from whop_sdk import Whop

client = Whop(token=os.environ["WHOP_API_KEY"])

client.events.create(
    account_id="biz_xxxxxxxxxxxxx",
    type="submit",
    name="lead",
    deduplication_key="lead_8f21c0",
    occurred_at="2026-09-03T14:32:11Z",
    actor={
        "anonymous_id": "wuid_k3j9x2m1p8q4r7s0t5u6",
        "email": "amara@example.com",
        "phone": "+15125550137",
        "first_name": "Amara",
        "last_name": "Okafor",
        "identifiers": {
            "external_id": "crm_8842",
            "fbp": "fb.1.1738368000.1094857623",
        },
    },
    page={
        "url": "https://example.com/quote?utm_meta_ad_id=120215678901234567&utm_meta_adset_id=120215678901234566&utm_meta_campaign_id=120215678901234565&utm_source=fb&utm_placement=Facebook_Mobile_Feed&utm_medium=paid_social&utm_content=Ceramic%20coating%20reel&utm_adset=Austin%20SUV%20owners&wacid=adcamp_xxxxxxxxxx&wasid=adgrp_xxxxxxxxxxx&waid=ad_xxxxxxxxxxxxx&fbclid=IwAR0example",
    },
    device={
        "user_agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 17_5 like Mac OS X) AppleWebKit/605.1.15",
    },
)
```

The `page.url` in the example is what a visitor lands on after tapping a Whop ad on Meta. `utm_meta_ad_id`, `utm_meta_adset_id`, and `utm_meta_campaign_id` are the network's IDs. `wacid`, `wasid`, and `waid` are the Whop campaign, ad group, and ad IDs. `utm_source` names the surface (`fb`, `ig`, `msg`, or `an`), `utm_placement` the placement, `utm_content` and `utm_adset` the ad and ad group names, and `fbclid` is the tag the network appends itself. Whop resolves which ad drove the visit from these, so store the URL whole rather than picking parameters out of it. Whop reads UTM parameters and the IDs that ad networks add to links only from `page.url`.

The response returns the ID of the event:

```json theme={null}
{ "id": "evnt_0193a1b2c3d47e5f8a9b0c1d2e3f4a5b" }
```

To send several events in one request, put up to 100 of them in `events`, with up to 1,000 `items` in all. Whop accepts every event or none, and the response lists their IDs in the same order:

```json theme={null}
{ "events": [{ "id": "evnt_0193a1b2c3d47e5f8a9b0c1d2e3f4a5b" }, { "id": "evnt_0193a1b2c3d47e5f8a9b0c1d2e3f4a5c" }] }
```

### 5. Confirm it landed on the right person

[List Events](https://docs.whop.com/api-reference/events/list-events.md) accepts a visitor ID as the `identifier`, so you can read the whole journey the event joined. The request needs a key with a read permission such as `company:basic:read`.

```bash cURL theme={null}
curl "https://api.whop.com/api/v1/events?identifier=wuid_k3j9x2m1p8q4r7s0t5u6" \
  -H "Authorization: Bearer $WHOP_API_KEY"
```

Your server event appears next to the pixel's page views with the same `person_id`. If the page views are there but your event isn't, the visitor ID didn't match. See [Troubleshooting](#troubleshooting). The event also shows up on the [Events page](https://whop.com/dashboard/events) in your dashboard.

## Parameters that decide attribution

Only `account_id` and `type` are required. The rest of the event is what makes it attributable, so treat these fields as required too.

| Field | What to send |
| - | - |
| `actor.anonymous_id` | The visitor ID from the `_wuid` cookie. This is the one field that ties a server event to the browser session that came from the ad. Without it, Whop can only match on email or phone. |
| `actor.email`, `actor.phone` | Plain text, exactly as the customer entered them. Whop matches on these when the pixel captured them earlier. |
| `actor.first_name`, `actor.last_name` | Whatever else you know about the customer. |
| `actor.identifiers` | Other IDs of the customer, keyed by kind. Put your own customer ID in `external_id`, and the Meta `_fbp` and `_fbc` cookie values in `fbp` and `fbc`. |
| `deduplication_key` | A stable ID for this one action: your order number, deal ID, or form submission ID. Whop merges the events of an account that have the same key. See [Avoid duplicate events](#avoid-duplicate-events). |
| `occurred_at` | When the action happened, as an ISO 8601 timestamp. Whop uses the time it received the event when you leave it out. Whop rejects events that are more than 5 minutes old. Send the real time, not the time your job ran. |
| `value` | What the event is worth. For money, send `kind` as `currency`, the `amount` in major units, and the ISO 4217 code as `unit`, such as `USD`. Optional on most events. Required and greater than zero on `purchase`. |
| `page.url` | The page the visitor was on when the action started, including its query string. Whop reads the UTM parameters, the IDs that ad networks add to links, and the IDs of the Whop campaign, ad group, and ad from it. |
| `device.user_agent` | The visitor's user agent, copied from their original browser request. |

Whop sets the IP address and the location of an event from the request that carried it. A request from your server carries no visitor IP address, so Whop sets none, and refuses an event that names one.

When a visitor allows location access, send the position that their device reported in `device.location`. Whop keeps it apart from the location of the IP address.

The full request schema is on the [Create Event](https://docs.whop.com/api-reference/events/create-event.md) reference page.

## Name the event

Each event has a `type`, which says what the visitor did, and a `name`, which says what the event means. Use the same names as the pixel. A `lead` you report from your server lands as the same event as a `lead` the pixel reports, so it counts toward the results of a campaign judged on leads.

| `name` | `type` | When to send it |
| - | - | - |
| `lead` | `submit` | A visitor submits contact info or an opt-in form |
| `schedule` | `create` | A visitor books a call or appointment |
| `submit_application` | `submit` | A visitor submits an application |
| `contact` | `submit` | A visitor starts a conversation or contact request |
| `complete_registration` | `create` | A signup or registration finishes |
| `view_content` | `view` | A visitor views a key page or piece of content |
| `add_to_cart` | `create` | A visitor adds an item to a cart |
| `initiate_checkout` | `view` | A visitor reaches checkout |
| `purchase` | `create` | A sale completes on your own checkout. `value` is required |

Any other `name` becomes a custom event under that name. Keep names short, stable, and in snake\_case, and reuse a small set.

```json Custom event theme={null}
{ "account_id": "biz_xxxxxxxxxxxxx", "type": "update", "name": "deal_closed", "value": { "kind": "currency", "amount": 2400, "unit": "USD" } }
```

> [!WARNING]
>
> Never send `purchase` for a sale that Whop processed. Whop records every checkout, purchase, subscription, and trial on its own checkout automatically and reports it to the ad network. Only send events Whop can't see.

## Avoid duplicate events

If the same conversion can reach Whop from both the browser and your server, send it from both with the same `deduplication_key`. Whop merges the two events into one. This is the safest setup when a form reports a lead on submit and your backend reports the same lead again after validating it.

The `deduplication_key` identifies one action, not the type of action. Every lead needs its own. A value made up at send time is new every time, so it stops nothing. Use an ID your system already has for that one action.

## Troubleshooting

**The event is stored but not attributed to an ad.** The event carried no `actor.anonymous_id`, or a value the pixel never used. The usual causes are reading the cookie before the pixel snippet ran, reading it on a domain without the pixel, or storing the visitor ID on the wrong record. Confirm the fix by listing events for that visitor ID. The pixel's page views must show up under the same `identifier` as your event.

**`400` with a message about `occurred_at`.** The timestamp is more than 5 minutes old. Send the event when it happens.

**`400` on a `purchase` event.** `value` is missing, isn't a currency, or isn't greater than zero. Ad networks can't optimize toward a sale with no amount, so Whop rejects it.

**`400` that names an unsupported field.** The event has a field that Whop sets itself, such as `network.ip_address`, or a field from the previous format, such as `context`. Remove it.

**`401`.** Whop doesn't recognize the API key. Production keys use `https://api.whop.com/api/v1`.


## Related topics

- [Track Visitors](https://docs.whop.com/developer/websites/tracking.md)
- [Send and Read Messages from Your Server](https://docs.whop.com/developer/guides/chat.md)
- [Install the Whop Pixel with Calendly](https://docs.whop.com/developer/ads/platforms/calendly.md)
