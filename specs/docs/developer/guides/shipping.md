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

# Whop Shipping

> Buy shipping labels for physical orders, compare carrier rates, and track every parcel from the dashboard, the API, the MCP server, or the CLI.

Sell a physical product on Whop and ship it without leaving Whop: compare carrier rates for the order, buy a printable label, and follow the parcel until it's delivered. Your customer gets a tracking link on their order.

Everything you can do in the dashboard also works through the [Shipments API](https://docs.whop.com/api-reference/shipments/shipment) and the [Whop MCP server](https://docs.whop.com/developer/guides/ai_and_mcp.md), so you can buy labels from your own fulfillment tools. You can also let an agent ship orders for you. The [Whop CLI](https://docs.whop.com/cli/overview.md) adds tracking numbers and follows deliveries, and buys labels from version 1.8.0.

> [!NOTE]
>
> Labels ship from a US address to a US address, and the order must be paid in USD. You can still add an external tracking number to any order.

## What you can do

| | Whop label | External tracking number |
| - | - | - |
| **Source** | A label you buy through Whop at the quoted rate | A label you bought elsewhere |
| **Rates** | Quoted per parcel, with the carrier, service and estimated days | Not applicable |
| **Label file** | Printable 4x6 label (`label_url`) | None |
| **Tracking** | Carrier scans in `checkpoints` and a customer tracking link | Carrier scans in `checkpoints` and a customer tracking link |
| **Void** | Void a label before the carrier scans it and get the payment refunded | Not applicable |

## Ship from the dashboard

**1. Open the order**

In your dashboard, open a paid order with a physical product.

**2. Get rates**

Select **Buy label**, enter the address you ship from and the package size and weight, then select **Get rates**.

**3. Buy and print**

Pick a shipping service, pay for the label, then select **Print label**. The order shows the tracking number and delivery status from then on.

## Ship through the API

Four calls take an order from paid to tracked. Each needs an API key with the `shipment:create` permission, and reads need `shipment:basic:read`. Pin `Api-Version-Date` to `2026-12-13-1` or later.

| Step | Endpoint |
| - | - |
| Get rates for the parcel | [`POST /shipments/quotes`](https://docs.whop.com/api-reference/shipments/create-shipment-quote) |
| Create the shipment with a rate | [`POST /shipments`](https://docs.whop.com/api-reference/shipments/create-shipment) |
| Pay for the label | Create a checkout session with `label.checkout_configuration_id` |
| Track it | [`GET /shipments/{id}`](https://docs.whop.com/api-reference/shipments/retrieve-shipment) and [`GET /shipments`](https://docs.whop.com/api-reference/shipments/list-shipments) |

**1. Quote rates**

Pass the order's line items, the parcel, and the address you ship from. The parcel goes to the shipping address on the order.

```bash theme={null}
curl https://api.whop.com/api/v1/shipments/quotes \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-13-1" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxxx",
    "line_items": [{ "line_item_id": "li_xxxxxxxxxxxxxx" }],
    "parcel": {
      "weight": 16, "weight_unit": "oz",
      "length": 6, "width": 6, "height": 4, "dimension_unit": "in"
    },
    "ship_from": {
      "name": "Shop", "line1": "1 Market St", "city": "San Francisco",
      "state": "CA", "postal_code": "94105", "country": "US"
    }
  }'
```

```json Response theme={null}
{
  "data": [
    {
      "id": "rate_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
      "name": "USPS Ground Advantage",
      "carrier": "USPS",
      "service": "GroundAdvantage",
      "estimated_days": 3,
      "amount": { "amount": "5.90", "currency": "usd", "decimals": 2, "display_decimals": 2 }
    }
  ]
}
```

The `amount` is what you pay for the label, postage included. A rate expires after 30 minutes.

**2. Create the shipment**

Pass the rate's `id` as `label.rate_id` with the same line items you quoted.

```bash theme={null}
curl https://api.whop.com/api/v1/shipments \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-13-1" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxxx",
    "line_items": [{ "line_item_id": "li_xxxxxxxxxxxxxx" }],
    "label": { "rate_id": "rate_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" }
  }'
```

The shipment comes back with `label.status` set to `awaiting_payment`, and holds the items for an hour while you pay.

**3. Pay for the label**

Create a checkout session with `label.checkout_configuration_id`, or render the payment element with `label.variant_id` and `label.seller_account_id`. Once paid, `label.status` moves to `purchased`, and `label.label_url` returns the printable label.

**4. Track it**

Retrieve the shipment by its `ship_` ID or by the order's `pay_` ID. `status` follows the parcel from `pre_transit` to `delivered`, `checkpoints` lists every carrier scan, and `label.tracking_url` is the link your customer sees. Subscribe to the `shipment.created` and `shipment.updated` [webhooks](https://docs.whop.com/developer/guides/webhooks.md) to skip polling.

If you already have a label, create the shipment with `label.tracking_number` instead of `label.rate_id`, and Whop tracks it the same way. To cancel a Whop label the carrier hasn't scanned yet, call [`POST /shipments/{id}/void_label`](https://docs.whop.com/api-reference/shipments/void-shipment-label). `label.status` shows `voiding` until the carrier confirms, then `voided` once Whop refunds the label payment.

### Requirements

* The order is paid in USD and isn't fully refunded or reversed.
* The order's shipping address and your `ship_from` address are both in the US.
* `ship_from` has a name, street, city, state, ZIP code, and country. UPS and FedEx rates also need a 10-digit US phone number on `ship_from`.
* The parcel has a positive weight, length, and width, and a height unless `package_type` is `poly_mailer`. Weight takes `oz`, `lb`, `g` or `kg`, and dimensions take `in` or `cm`.
* All line items in one shipment come from one order.

## Ship with an agent

The [Whop MCP server](https://docs.whop.com/developer/guides/ai_and_mcp.md) has every shipments endpoint, so an agent connected to `https://mcp.whop.com/mcp` can quote rates, buy labels, and track parcels for you. Ask it to ship an order and it finds these operations itself. Voiding a label asks you to approve it first. The ChatGPT and Gemini apps don't buy labels yet. When you connect, grant the `shipment:basic:read` and `shipment:create` scopes.

| Operation | Does |
| - | - |
| `shipments_quotes` | Quote rates for a parcel |
| `shipments_create` | Create a shipment with a rate or a tracking number |
| `shipments_update` | Change a shipment's tracking number, items, or label |
| `shipments_void_label` | Void a Whop label the carrier hasn't scanned and refund it |
| `shipments_get` | Retrieve a shipment by `ship_` or `pay_` ID |
| `shipments_list` | List an account's shipments |
| `shipments_lookup` | Find a customer's delivery by order or tracking number and email |

## Track from the CLI

The [Whop CLI](https://docs.whop.com/cli/overview.md) adds tracking numbers and follows deliveries under `whop shipments`. Run `whop shipments <command> --help` for each command's flags.

| Command | Does |
| - | - |
| `whop shipments create` | Create a shipment with a tracking number |
| `whop shipments update` | Change a shipment's tracking number or items |
| `whop shipments get` | Retrieve a shipment by `ship_` or `pay_` ID |
| `whop shipments list` | List an account's shipments |
| `whop shipments lookup` | Find a customer's delivery by order or tracking number and email |

> [tab] CLI 1.8.0 and later
>
> Version 1.8.0 adds `whop shipments quotes` and `whop shipments void_label`. `create` and `update` take the tracking number or the rate in `--label`.
>
> ```bash theme={null}
> whop shipments quotes --account_id biz_xxxxxxxxxxxxxx \
>   --line_items '[{"line_item_id":"li_xxxxxxxxxxxxxx"}]' \
>   --parcel '{"weight":16,"weight_unit":"oz","length":6,"width":6,"height":4,"dimension_unit":"in"}' \
>   --ship_from '{"name":"Shop","line1":"1 Market St","city":"San Francisco","state":"CA","postal_code":"94105","country":"US"}'
> whop shipments create --account_id biz_xxxxxxxxxxxxxx \
>   --line_items '[{"line_item_id":"li_xxxxxxxxxxxxxx"}]' \
>   --label '{"rate_id":"rate_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"}'
> whop shipments get ship_xxxxxxxxxxxxxx
> ```

> [tab] CLI 1.7.0
>
> Version 1.7.0 takes the tracking number in `--tracking_number`.
>
> ```bash theme={null}
> whop shipments create --account_id biz_xxxxxxxxxxxxxx \
>   --line_items '[{"line_item_id":"li_xxxxxxxxxxxxxx"}]' \
>   --tracking_number 1Z999AA10123456784
> whop shipments get ship_xxxxxxxxxxxxxx
> ```

## Next steps

> [card] [Shipments API](https://docs.whop.com/api-reference/shipments/shipment)
>
> Every field on a shipment, its label, and its tracking.

> [card] [Webhooks](https://docs.whop.com/developer/guides/webhooks.md)
>
> Get `shipment.created` and `shipment.updated` events as parcels move.

> [card] [MCP server](https://docs.whop.com/developer/guides/ai_and_mcp.md)
>
> Connect an agent to your Whop account.

> [card] [Whop CLI](https://docs.whop.com/cli/overview.md)
>
> Install the CLI and sign in.


## Related topics

- [Shipping address changed](https://docs.whop.com/api-reference/payments/shipping-address-changed.md)
- [Whop Pay and Buyer Recognition](https://docs.whop.com/developer/guides/whop-pay.md)
- [PaymentRequest](https://docs.whop.com/elements/latest/payments/paymentRequest.md)
