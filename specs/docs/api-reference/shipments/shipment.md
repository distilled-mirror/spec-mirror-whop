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

# Shipments API

> A Shipment is one parcel with a carrier tracking number. It carries line items from the payments of one order.

It follows the package from label creation to delivery, with the delivery status and a tracking URL for the customer.

Use the Shipments API to list an account's shipments and retrieve one by its ID or by a payment it carries. You can also ship line items with a tracking number, and change a shipment's tracking number or contents.

## Endpoints

| Endpoint | Request |
| - | - |
| [List Shipments](https://docs.whop.com/api-reference/shipments/list-shipments.md) | GET `/shipments` |
| [Retrieve Shipment](https://docs.whop.com/api-reference/shipments/retrieve-shipment.md) | GET `/shipments/{id}` |
| [Create Shipment](https://docs.whop.com/api-reference/shipments/create-shipment.md) | POST `/shipments` |
| [Look Up Shipment](https://docs.whop.com/api-reference/shipments/look-up-shipment.md) | POST `/shipments/lookup` |
| [Update Shipment](https://docs.whop.com/api-reference/shipments/update-shipment.md) | PATCH `/shipments/{id}` |

## Attributes

**id** `string` *required*

Shipment ID, prefixed `ship_`.

**account\_id** `string` *required*

The account that owns this shipment, prefixed `biz_`.

**carrier** `string | null` *required*

The shipping carrier detected for this shipment. Null until a tracking update
identifies it.

**checkpoints** `object[]` *required*

Carrier scan history for this shipment, oldest scan first. Empty until the carrier reports its first scan.

> [accordion] Properties
>
> **location** `string | null` *required*
>
> Where the carrier recorded the scan, such as `PHILADELPHIA, PA`. Null when the
> carrier sent none.
>
> **message** `string | null` *required*
>
> Carrier's description of the scan, such as `Departed USPS Regional Facility`.
> Null when the carrier sent none.
>
> **status** `string` *required*
>
> Delivery status this carrier scan maps to.
>
> Available options: `unknown`, `pre_transit`, `in_transit`, `out_for_delivery`, `delivered`, `available_for_pickup`, `return_to_sender`, `failure`, `cancelled`, `error`
>
> **timestamp** `string | null` *required*
>
> When the carrier recorded the scan, as an ISO 8601 timestamp. Null when the carrier sent no scan time.

**created\_at** `string` *required*

The datetime the shipment was created (ISO 8601).

**line\_items** `object[]` *required*

The items this parcel carries, with the units of each. Empty for a shipment that carries no recorded items.

> [accordion] Properties
>
> **id** `string` *required*
>
> Shipment line item ID, prefixed `li_`.
>
> **label** `string | null` *required*
>
> The item's name as shown at checkout.
>
> **product\_id** `string | null` *required*
>
> The product the variant belongs to, prefixed `prod_`. Null for a variant with
> no product.
>
> **product\_title** `string | null` *required*
>
> The product's current title, or `null` when the item has no product.
>
> **quantity** `number` *required*
>
> How many units of the line this parcel carries.
>
> **variant\_id** `string | null` *required*
>
> The variant this parcel carries, prefixed `plan_`. It names the line of the
> shipment's payment that this parcel fulfills. Null when the variant has since
> been deleted.
>
> **variant\_title** `string | null` *required*
>
> The variant's current title, or `null` when the variant has been deleted or has no title.

**membership\_id** `string | null` *required*

The membership of the order this parcel ships, prefixed `mem_`. `null` when
the payment has no membership.

**payment\_ids** `string[]` *required*

Every payment this parcel carries, each prefixed `pay_`. The first is the
payment the parcel was created on, and the rest follow oldest first.

**product** `object | null` *required*

The product bought with the payment this shipment fulfills. `null` when the payment has no product.

> [accordion] Properties
>
> **id** `string` *required*
>
> Product ID, prefixed `prod_`.
>
> **image\_url** `string | null` *required*
>
> The image of the variant that was bought, or the first image in the product's
> gallery. `null` when neither has an image.
>
> **title** `string` *required*
>
> Product display name.

**status** `string` *required*

The current delivery status of this shipment.

Available options: `unknown`, `pre_transit`, `in_transit`, `out_for_delivery`, `delivered`, `available_for_pickup`, `return_to_sender`, `failure`, `cancelled`, `error`

**tracking\_number** `string` *required*

The carrier-assigned tracking number used to look up shipment progress.

**tracking\_url** `string` *required*

A customer-facing URL to track this shipment's progress.

**updated\_at** `string` *required*

The datetime the shipment was last updated (ISO 8601).

```json Shipment theme={null}
{
	"id": "ship_xxxxxxxxxxxxxx",
	"account_id": "biz_xxxxxxxxxxxxxx",
	"membership_id": "mem_xxxxxxxxxxxxxx",
	"payment_ids": ["pay_xxxxxxxxxxxxxx"],
	"product": {
		"id": "prod_xxxxxxxxxxxxxx",
		"title": "Ceramic Coating Package",
		"image_url": "https://img.whop.com/ceramic-coating-package.png"
	},
	"line_items": [
		{
			"id": "li_xxxxxxxxxxxxxx",
			"variant_id": "plan_xxxxxxxxxxxxx",
			"variant_title": "Monthly",
			"product_id": "prod_xxxxxxxxxxxxx",
			"product_title": "Ceramic Coating Package",
			"label": "Ceramic Coating Package",
			"quantity": 1
		}
	],
	"carrier": "ups",
	"tracking_number": "1Z999AA10123456784",
	"tracking_url": "https://track.aftership.com/xxxxxxxxxxxxxxxxxx",
	"status": "in_transit",
	"checkpoints": [
		{
			"status": "in_transit",
			"message": "Picked up",
			"location": "PHILADELPHIA, PA",
			"timestamp": "2026-09-15T16:42:00.000Z"
		}
	],
	"created_at": "2026-09-15T14:30:00.000Z",
	"updated_at": "2026-09-15T16:45:10.000Z"
}
```


## Related topics

- [Shipment (Legacy API)](https://docs.whop.com/api-reference/legacy/shipments/shipment.md)
- [Shipment Created (Legacy API)](https://docs.whop.com/api-reference/legacy/shipments/shipment-created.md)
- [Shipment Updated (Legacy API)](https://docs.whop.com/api-reference/legacy/shipments/shipment-updated.md)
