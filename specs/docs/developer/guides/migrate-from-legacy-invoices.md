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

# Migrate from Legacy Invoices

> Move from the legacy invoice API to native invoices: switch the API version, rebuild requests around items, and map fields, statuses, and webhooks.

Requests to `/invoices` reach native invoices when they send `Api-Version-Date: 2026-10-24` or later. Without the header, your credential's version pin decides. With no pin, they reach the [legacy invoice API](https://docs.whop.com/api-reference/legacy/invoices/legacy-invoice.md).

The native API doesn't list or retrieve legacy `inv_` invoices. Read them with an earlier version. A native invoice is a separate bill. It doesn't convert or replace a legacy one.

Issue, send, cancel a scheduled send, and generate a PDF exist only in the native API, so they reach native invoices on any version. Paths that both APIs have, such as `GET /invoices` and `GET /invoices/{id}`, follow the version. A date that isn't a released version returns a `400`.

Send the header on every request instead of relying on a key's pin. Then changing keys never moves you between the two APIs.

## Pick a version

| Version | Invoice change |
| - | - |
| `2026-10-24` | `/invoices` serves native invoices. |
| `2026-10-27-2` | `items` take `variant_id` and `variant`, not `plan_id` and `plan`. An inline `variant` takes `billing_type`, not `plan_type`. `line_items` return `variant_id`. |
| `2026-11-02-1` | Update Invoice can't change the customer. |
| `2026-11-11` | The first invoice for a recurring variant charges `initial_price` plus `renewal_price`. |

The examples below need `2026-10-27-2` or later. [API versions](https://docs.whop.com/developer/api/versioning.md) explains version pins.

## What changes

| | Legacy | Native |
| - | - | - |
| **ID** | `inv_` | `pay_`, the same ID as the invoice's payment |
| **What you bill** | One `plan`, optionally split into `line_items` | 1 to 50 `items`, each an existing or inline variant |
| **Create** | Finalizes, unless `save_as_draft` or `automatically_finalizes_at` is set | Saves a draft. You then issue or send it. |
| **Payment page** | `pay_online_url` | `checkout_link` |
| **Past due** | `status: past_due` | `overdue: true` |
| **Webhooks** | `invoice.*` | `payment.*` for the invoice's `pay_` ID |
| **Invoice email** | Whop emails the invoice and sends reminders | Sent when you call Send Invoice, with reminders after `due_at` |
| **Dashboard** | **Legacy invoices** tab | **Invoices** tab: listed, created, and sent |

## Endpoints

| Legacy | Native |
| - | - |
| `GET /invoices` | [List Invoices](https://docs.whop.com/api-reference/invoices/list-invoices.md) |
| `GET /invoices/{id}` | [Retrieve Invoice](https://docs.whop.com/api-reference/invoices/retrieve-invoice.md) |
| `POST /invoices` | [Create Invoice](https://docs.whop.com/api-reference/invoices/create-invoice.md), then [Issue Invoice](https://docs.whop.com/api-reference/invoices/issue-invoice.md) or [Send Invoice](https://docs.whop.com/api-reference/invoices/send-invoice.md) |
| `PATCH /invoices/{id}` | [Update Invoice](https://docs.whop.com/api-reference/invoices/update-invoice.md). Drafts only, except `memo`, `metadata`, `bill_to_name`, `reminders_enabled` and `recipient_emails`. |
| `POST /invoices/{id}/resend` | [Send Invoice](https://docs.whop.com/api-reference/invoices/send-invoice.md) |
| `POST /invoices/{id}/void` | [Cancel Invoice](https://docs.whop.com/api-reference/invoices/cancel-invoice.md) with `cancellation_mode` set to `void` |
| `POST /invoices/{id}/mark_uncollectible` | [Cancel Invoice](https://docs.whop.com/api-reference/invoices/cancel-invoice.md) with `cancellation_mode` set to `uncollectible` |
| `DELETE /invoices/{id}` | [Delete Invoice](https://docs.whop.com/api-reference/invoices/delete-invoice.md). Draft and void invoices only. |
| `POST /invoices/{id}/mark_paid` | None |

Native only: [Cancel Scheduled Send](https://docs.whop.com/api-reference/invoices/cancel-scheduled-send.md), [Charge Invoice](https://docs.whop.com/api-reference/invoices/charge-invoice.md), [List Invoice Sends](https://docs.whop.com/api-reference/invoices/list-invoice-sends.md), and [Generate Invoice PDF](https://docs.whop.com/api-reference/invoices/generate-invoice-pdf.md).

## Create request

```json Legacy theme={null}
{
	"account_id": "biz_xxxxxxxxxxxxxx",
	"product_id": "prod_xxxxxxxxxxxxx",
	"member_id": "mber_xxxxxxxxxxxxx",
	"collection_method": "send_invoice",
	"due_date": "2026-12-01T00:00:00Z",
	"plan": {
		"plan_type": "one_time",
		"initial_price": 19.99,
		"currency": "usd"
	},
	"line_items": [
		{ "label": "Setup", "quantity": 1, "unit_price": 15 },
		{ "label": "Service fee", "quantity": 1, "unit_price": 4.99 }
	]
}
```

```json Native theme={null}
{
	"account_id": "biz_xxxxxxxxxxxxxx",
	"member_id": "mber_xxxxxxxxxxxxx",
	"due_at": "2026-12-01T00:00:00Z",
	"items": [
		{ "variant_id": "plan_xxxxxxxxxxxxx", "quantity": 1 },
		{
			"variant": {
				"title": "Service fee",
				"billing_type": "one_time",
				"initial_price": 4.99,
				"currency": "usd"
			}
		}
	]
}
```

| Legacy | Native |
| - | - |
| `plan`, `line_items` | `items`. Each takes `variant_id` or an inline `variant`, plus `quantity`. |
| `product_id`, `product` | `items[].variant.product_id` or `items[].variant.product` |
| `plan.payment_method_configuration` | `payment_method_configuration` |
| `due_date` | `due_at` |
| `collection_method` | `payment_method_id` to charge a saved method. Omit it to collect through checkout. |
| `payment_method_id`, `payment_token_id` | `payment_method_id`, prefixed `payt_` |
| `save_as_draft` | None. Create always saves a draft. |
| `automatically_finalizes_at` | `send_at` on Send Invoice |
| `charge_buyer_fee` | `buyer_fee_percentage`. Send `0` for `false` and `5` for `true`. |
| `subscription_billing_anchor_at` | `subscription_starts_at` |
| `member_id`, `email_address`, `customer_name`, `mailing_address_id`, `billing_address` | Same names. `billing_address` doesn't take `tax_id_type` or `tax_id_value`. |

* Rebuild each legacy line item as a variant. `quantity` is a whole number. Above 1 needs a variant with `allow_multiple_quantity`.
* A recurring variant needs a product. A one-time custom charge doesn't.
* A variant created for a legacy invoice can't be reused. Use another variant, or create one inline.
* `member_id` is a customer, prefixed `mber_`, not a membership (`mem_`).

## Issue, send, and charge

| To | Call |
| - | - |
| Open a draft for payment without email | `POST /invoices/{id}/issue` |
| Open a draft and email the recipients | `POST /invoices/{id}/send`. Pass `send_at` to schedule it. |
| Charge a saved method | Set `payment_method_id` on the draft, then issue or send it. Whop charges at `charge_at`, else at `due_at` while it's ahead, else right away. |
| Charge an open invoice now | `POST /invoices/{id}/charge` |

For a recurring variant, `collection_method` on Issue Invoice or Send Invoice sets how renewals are collected. It doesn't replace `payment_method_id` for the first payment.

An `open` invoice isn't paid. Fulfill from `payment.succeeded`.

## Response fields

| Legacy | Native |
| - | - |
| `id`, `payment.id` | `id`, prefixed `pay_`. [Retrieve Payment](https://docs.whop.com/api-reference/payments/retrieve-payment.md) takes the same ID. |
| `current_plan` price | `subtotal`, `buyer_fee_amount`, `tax_amount`, `total`, and `amount_due`. Each is an object with a decimal-string `amount` and a `currency`. |
| `company.id` | `account_id` |
| `member.id` | `member_id` |
| `product.id`, `current_plan.id` | `line_items[].product_id`, `line_items[].variant_id` |
| `due_date` | `due_at` |
| `automatically_finalizes_at` | `scheduled_send_at` |
| `charge_buyer_fee` | `buyer_fee_percentage`, `buyer_fee_amount` |
| `pay_online_url` | `checkout_link`, a signed token. Pass it as `link` to `POST /checkout_sessions`, or [build the hosted checkout URL](https://docs.whop.com/developer/guides/invoices.md#get-the-checkout-link). |
| `payment_processing` | `status: pending` |
| `fetch_invoice_token` | None. Use Generate Invoice PDF for the PDF. |
| `status` | `status` and `overdue` |

Customer fields need their own permissions. `member_id` and `customer_name` need `member:basic:read`. `email_address` and `recipient_emails` need `member:email:read`.

## Statuses

| Legacy | Native |
| - | - |
| `draft`, `open`, `paid`, `uncollectible`, `void` | Same |
| `past_due` | `open` or `uncollectible`, with `overdue: true` |

Native invoices can also be `authorized`, `pending`, or `unresolved`. Treat these as neither paid nor failed.

## Webhooks

| Legacy | Native |
| - | - |
| `invoice.created` | `payment.created`, when the draft is issued, not created |
| `invoice.paid` | `payment.succeeded` |
| `invoice.past_due` | None. Filter List Invoices with `overdue=true`. |
| `invoice.voided`, `invoice.marked_uncollectible` | None. Read the invoice's `status`. |

`payment.*` events also fire for payments that aren't invoices. Match `data.id` to the invoice IDs you store.

## Permissions

| Native call | Permission |
| - | - |
| List, retrieve, list sends, or generate a PDF | `payment:basic:read` |
| Create a draft | `invoice:create` or `payment:charge` |
| Update, send, or cancel the scheduled send of a draft | `invoice:update`, `invoice:create`, or `payment:charge` |
| Issue, charge, void, mark uncollectible, set `payment_method_id`, or change a scheduled draft or an issued invoice | `payment:charge` |
| Send an inline `variant` | Also `plan:create` |

## Next steps

> [card] [Invoices guide](https://docs.whop.com/developer/guides/invoices.md)
>
> Create, issue, send, and collect native invoices.

> [card] [Legacy invoice API](https://docs.whop.com/api-reference/legacy/invoices/legacy-invoice.md)
>
> The endpoints your current integration calls.


## Related topics

- [Send an Invoice](https://docs.whop.com/developer/guides/invoices.md)
- [Payments](https://docs.whop.com/developer/payments/overview.md)
- [Legacy Invoice](https://docs.whop.com/api-reference/legacy/invoices/legacy-invoice.md)
