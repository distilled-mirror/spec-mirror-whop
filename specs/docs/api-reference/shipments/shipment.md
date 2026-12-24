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

> A Shipment is one parcel with an external tracking number or a Whop label. It carries line items from the payments of one order.

It follows the package from label creation to delivery, with the delivery status and a tracking URL for the customer.

Use the Shipments API to list an account's shipments and retrieve one by its ID or by a payment it carries. You can also quote rates, buy a label and change a shipment's tracking number or contents.

## Endpoints

| Endpoint | Request |
| - | - |
| [List Shipments](https://docs.whop.com/api-reference/shipments/list-shipments.md) | GET `/shipments` |
| [Retrieve Shipment](https://docs.whop.com/api-reference/shipments/retrieve-shipment.md) | GET `/shipments/{id}` |
| [Create Shipment](https://docs.whop.com/api-reference/shipments/create-shipment.md) | POST `/shipments` |
| [Void Shipment Label](https://docs.whop.com/api-reference/shipments/void-shipment-label.md) | POST `/shipments/{id}/void_label` |
| [Look Up Shipment](https://docs.whop.com/api-reference/shipments/look-up-shipment.md) | POST `/shipments/lookup` |
| [Create Shipment Quote](https://docs.whop.com/api-reference/shipments/create-shipment-quote.md) | POST `/shipments/quotes` |
| [Update Shipment](https://docs.whop.com/api-reference/shipments/update-shipment.md) | PATCH `/shipments/{id}` |

## Attributes

**id** `string` *required*

Shipment ID, prefixed `ship_`.

**account\_id** `string` *required*

The account that owns this shipment, prefixed `biz_`.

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

**label** `object | null` *required*

The shipment's label with its tracking number, carrier and tracking URL, whether it was bought through Whop or added with a tracking number. `null` for a shipment with no label.

> [accordion] Properties
>
> **amount** `object | null` *required*
>
> Price of the label, including postage and the label fee. `null` for external labels and buyers.
>
> > [accordion] Properties
> >
> > **amount** `string` *required*
> >
> > The amount in major units, as an exact decimal string. For example, `"10.00"`
> > is ten dollars. It is a string so that no float rounds it in transit.
> >
> > **currency** `string` *required*
> >
> > Three-letter ISO 4217 currency code, lowercase.
> >
> > **decimals** `integer` *required*
> >
> > How many decimal places the amount carries. This is the precision the charge
> > itself runs at.
> >
> > **display\_decimals** `integer` *required*
> >
> > How many decimal places to SHOW. Usually equal to `decimals`, and deliberately not always: COP is charged in centavos but written in whole pesos, so it is `2` and `0`. Format the number in your own locale using this.
>
> **carrier** `string | null` *required*
>
> Carrier for the selected rate or external tracking number. `null` until a
> tracking update identifies the external carrier.
>
> **checkout\_configuration\_id** `string | null` *required*
>
> Checkout configuration ID, prefixed `ch_`. Pass it as `checkout_configuration`
> to create a checkout session. `null` unless the label awaits payment and you
> have `shipment:create`.
>
> **label\_format** `string | null` *required*
>
> The file format of the label at `label_url`. `null` for an external label and until purchased.
>
> Available options: `pdf`, `png`
>
> **label\_url** `string | null` *required*
>
> A URL to download the 4x6 label. `null` for an external label and until
> purchased.
>
> **payment\_id** `string | null` *required*
>
> Payment ID for the label, prefixed `pay_`. `null` before payment, for external
> labels and for buyers.
>
> **purchased\_at** `string | null` *required*
>
> The datetime the label was purchased (ISO 8601). `null` for an external label
> and until purchased.
>
> **seller\_account\_id** `string | null` *required*
>
> Whop Shipping account ID for the payment element, prefixed `biz_`. `null`
> unless the label awaits payment and you have `shipment:create`.
>
> **service** `string | null` *required*
>
> Carrier service for the selected rate. `null` for external labels and buyers.
>
> **ship\_from** `object | null` *required*
>
> The address the parcel ships from. `null` for an external label.
>
> > [accordion] Properties
> >
> > **city** `string` *required*
> >
> > The city.
> >
> > **country** `string` *required*
> >
> > The two-letter country code. Only `US` is supported.
> >
> > Available options: `US`
> >
> > **line1** `string` *required*
> >
> > The street address.
> >
> > **line2** `string | null` *required*
> >
> > The apartment, suite or unit.
> >
> > **name** `string` *required*
> >
> > The sender's name or business name.
> >
> > **phone** `string | null` *required*
> >
> > The phone number the carrier can reach.
> >
> > **postal\_code** `string` *required*
> >
> > The ZIP code.
> >
> > **state** `string` *required*
> >
> > The two-letter state code.
>
> **source** `string` *required*
>
> `whop` for a label bought through Whop, `external` for a tracking number added directly.
>
> Available options: `whop`, `external`
>
> **status** `string` *required*
>
> `awaiting_payment` until you pay for the label. `purchasing` while Whop buys the label. `purchased` once the label exists, and always for an external label. `voiding` while Whop waits for the carrier to refund a void. `voided` after a refund.
>
> Available options: `awaiting_payment`, `purchasing`, `purchased`, `voiding`, `voided`
>
> **tracking\_number** `string | null` *required*
>
> The carrier-assigned tracking number used to look up shipment progress. `null`
> while a label is still being purchased.
>
> **tracking\_url** `string | null` *required*
>
> A customer-facing URL to track this shipment's progress. `null` while a label
> is still being purchased.
>
> **variant\_id** `string | null` *required*
>
> Variant ID for the selected price, prefixed `plan_`. Use it to render the payment element. `null` unless the label awaits payment and you have `shipment:create`.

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

**parcel** `object | null` *required*

The parcel the shipment was packed in. `null` for a shipment with no Whop label.

> [accordion] Properties
>
> **dimension\_unit** `string` *required*
>
> The unit of `length`, `width` and `height`.
>
> Available options: `in`, `cm`
>
> **height** `number` *required*
>
> The parcel's height.
>
> **length** `number` *required*
>
> The parcel's length.
>
> **package\_type** `string` *required*
>
> How the parcel is packed. A `poly_mailer` sent without a `height` is rated at the carriers' minimum height.
>
> Available options: `box`, `poly_mailer`
>
> **weight** `number` *required*
>
> The parcel's weight.
>
> **weight\_unit** `string` *required*
>
> The unit of `weight`.
>
> Available options: `oz`, `lb`, `g`, `kg`
>
> **width** `number` *required*
>
> The parcel's width.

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
	"status": "in_transit",
	"checkpoints": [
		{
			"status": "in_transit",
			"message": "Picked up",
			"location": "PHILADELPHIA, PA",
			"timestamp": "2026-09-15T16:42:00.000Z"
		}
	],
	"parcel": null,
	"label": {
		"source": "external",
		"status": "purchased",
		"tracking_number": "1Z999AA10123456784",
		"tracking_url": "https://track.aftership.com/xxxxxxxxxxxxxxxxxx",
		"carrier": "ups",
		"service": null,
		"checkout_configuration_id": null,
		"variant_id": null,
		"seller_account_id": null,
		"payment_id": null,
		"amount": null,
		"ship_from": null,
		"label_url": null,
		"label_format": null,
		"purchased_at": null
	},
	"created_at": "2026-09-15T14:30:00.000Z",
	"updated_at": "2026-09-15T16:45:10.000Z"
}
```


## Related topics

- [Shipment (Legacy API)](https://docs.whop.com/api-reference/legacy/shipments/shipment.md)
- [Shipment Created (Legacy API)](https://docs.whop.com/api-reference/legacy/shipments/shipment-created.md)
- [Shipment Updated (Legacy API)](https://docs.whop.com/api-reference/legacy/shipments/shipment-updated.md)
