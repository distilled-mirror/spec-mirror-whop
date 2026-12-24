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

# Invoice Errors and Permissions

> Fix an invoice API error and find the permission each call needs.

The invoice API refuses a call with `{ error: { type, message, code } }`.

## Errors

Every code below is a `400` unless its row says otherwise. An unknown `variant_id`, `member_id`, `mailing_address_id`, or `payment_method_id` is a `404`. A timestamp Whop can't read is a `400` with `invalid_timestamp`.

These refusals are a `400` with no `error.code`, so read `error.message` for the reason:

* An unknown top-level field.
* A `quantity` outside 1 to 999,999.
* An invalid address in `recipient_emails`, or more than 50 of them.
* A broken several-item rule, such as a billing period mismatch.
* Voiding a paid invoice.

### Create and update errors

| `error.code` | Why |
| - | - |
| `invoice_item_count_invalid`, `invoice_item_invalid` | `items` doesn't have 1 to 50 entries, or an item doesn't have exactly one of `plan_id` and `plan`. |
| `invoice_plan_account_mismatch`, `invoice_plan_duplicated`, `invoice_currency_mismatch` | A variant belongs to another account, appears twice, or uses another currency than the rest. |
| `invoice_quantity_unsupported` | `quantity` is above 1 for a variant that doesn't allow multiple quantities. |
| `invoice_plan_type_unsupported`, `invoice_legacy_plan_unsupported` | The variant isn't buy-now, or belongs to a legacy invoice. |
| `invoice_installment_count_mismatch` | Recurring items on the invoice stop after different numbers of payments. |
| `invoice_recurring_plan_product_required` | A recurring variant has no product. |
| `invoice_plan_unavailable`, `invoice_plan_archived`, `invoice_plan_currency_changed` | A variant was deleted or archived, or a saved variant changed currency. Send `items` again. |
| `invoice_customer_ambiguous`, `invoice_address_ambiguous` | You sent both `member_id` and `email_address`, or both `billing_address` and `mailing_address_id`. |
| `invoice_address_properties_invalid`, `invoice_address_incomplete`, `invoice_address_country_invalid` | `billing_address` has an unknown field, misses a required one, or has a `country` that isn't a valid code. |
| `invoice_address_member_required`, `invoice_member_mismatch`, `invoice_address_mismatch`, `invoice_payment_method_mismatch` | The address has no customer, or the member, address, or payment method belongs to someone else. |
| `invoice_payment_method_unsupported` | The saved payment method can't pay invoices. |
| `invoice_buyer_fee_invalid`, `invoice_metadata_invalid`, `invoice_recipients_invalid` | `buyer_fee_percentage` is out of range, a `metadata` value isn't a string, or `recipient_emails` isn't an array. |
| `invoice_not_editable`, `invoice_recipients_not_editable` | The invoice isn't a draft, or a `recipient_emails` change reached an invoice that isn't a draft, `open`, or `uncollectible`. |
| `invoice_scheduled_not_editable`, `invoice_scheduled_recipients_required` | The draft has a scheduled send. Cancel it before editing, or before removing the last recipient. |

### Issue errors

| `error.code` | Why |
| - | - |
| `invoice_not_issuable` | The invoice isn't a draft or `open`. |
| `invoice_recipient_required` | The invoice has no customer. |
| `invoice_account_verification_required` | Your account hasn't completed verification. |
| `invoice_account_suspended` | Your account is suspended. |
| `invoice_items_required`, `invoice_items_changed`, `invoice_plan_unavailable`, `invoice_plan_archived` | The invoice has no items, or a variant was deleted, archived, or changed account, currency, or product. Update the items. |
| `invoice_tax_address_required` | Tax applies and Whop can't tell where the customer is. Add a billing address. |
| `invoice_tax_unresolved` | Tax couldn't be calculated. |
| `invoice_changed_during_issuance`, `invoice_changed_during_calculation` | The invoice changed while tax was calculated. Issue it again. |
| `invoice_payment_method_unavailable`, `invoice_payment_method_unsupported`, `payment_method_unavailable` | The saved payment method was removed from the customer, can't pay invoices, or no longer works. |
| `out_of_stock` | Only when charging a saved payment method: a variant doesn't have enough stock for the invoiced quantity. |
| `payment_fees_unavailable` | Only when charging a saved payment method: the payment's fees couldn't be prepared. |

### Send and schedule errors

Sending a draft issues it, so a send can also be refused for any reason in [Issue errors](#issue-errors).

| `error.code` | Why |
| - | - |
| `invoice_not_sendable` | The invoice isn't a draft or `open`. |
| `invoice_send_recipients_required` | The invoice has no `recipient_emails` and nothing to charge. |
| `invoice_payment_link_unavailable` | There's no pay link to email: an `open` invoice has no `checkout_link`, or a draft without a saved payment method bills a business buyer. |
| `invoice_send_limit_reached` | A `429`: the invoice was already emailed three times in the last 24 hours. |
| `invoice_not_schedulable` | Only a draft can be scheduled. |
| `invoice_scheduled_send_in_past` | `send_at` isn't in the future. |

### Other errors

| `error.code` | Why |
| - | - |
| `invoice_not_uncollectible` | Only an `open` invoice can be marked uncollectible. |
| `invoice_not_closable` | Only an `open` invoice can be closed. |
| `invoice_recurring_not_closable` | Only an invoice whose items are all one-time can be closed. |
| `invoice_charge_in_progress` | A `409`: a payment on the invoice is in progress. Try again once it finishes. |
| `invoice_replay_permission_revoked` | A `403`: an idempotent replay would show fields your credential can no longer read. |

## Permissions

| Call | Permission |
| - | - |
| [Create](https://docs.whop.com/api-reference/invoices/create-invoice.md), [update](https://docs.whop.com/api-reference/invoices/update-invoice.md), [issue](https://docs.whop.com/api-reference/invoices/issue-invoice.md), [send](https://docs.whop.com/api-reference/invoices/send-invoice.md), [cancel a scheduled send](https://docs.whop.com/api-reference/invoices/cancel-scheduled-send.md), or [cancel](https://docs.whop.com/api-reference/invoices/cancel-invoice.md) | `payment:charge` |
| [List](https://docs.whop.com/api-reference/invoices/list-invoices.md), [retrieve](https://docs.whop.com/api-reference/invoices/retrieve-invoice.md), [list email history](https://docs.whop.com/api-reference/invoices/list-invoice-sends.md), or [generate a PDF](https://docs.whop.com/api-reference/invoices/generate-invoice-pdf.md) | `payment:basic:read` |
| [Delete](https://docs.whop.com/api-reference/invoices/delete-invoice.md) | `payment:charge` or `invoice:update`. A draft that was never sent also accepts `invoice:create`. |

Every write needs `payment:charge`, the same permission as [Create Payment](https://docs.whop.com/api-reference/payments/create-payment.md). Every read needs `payment:basic:read`. Apart from Delete, native invoices don't use the legacy API's `invoice:*` permissions. A create or update that sends an inline `variant` item also needs `plan:create`.

Some fields need a permission of their own. Without it, the field comes back `null`, and `recipient_emails` comes back empty.

| Permission | Fields it reveals |
| - | - |
| `member:basic:read` | `member_id`, `customer_name` |
| `member:email:read` | `email_address`, `recipient_emails` |
| `payment:basic:read` | `payment_method_id`, `mailing_address_id`, `billing_address` |
| `payment:charge` | `checkout_link` |

If your credential loses one of these read permissions after a `POST`, a replay with the same `Idempotency-Key` returns a `403` with `invoice_replay_permission_revoked` when the stored response shows those fields. Fetch the invoice with `GET` instead.

Add permissions from the [Permissions guide](https://docs.whop.com/developer/guides/permissions.md).

## Next steps

> [card] [Send an invoice](https://docs.whop.com/developer/guides/invoices.md)
>
> Create a draft, issue it, and collect payment.

> [card] [Track and manage invoices](https://docs.whop.com/developer/invoices/track-and-manage-invoices.md)
>
> Statuses, webhooks, PDFs, and voiding or deleting an invoice.

> [card] [Invoices API reference](https://docs.whop.com/api-reference/invoices/create-invoice.md)
>
> Every invoice endpoint, parameter, and response field.


## Related topics

- [Send an Invoice](https://docs.whop.com/developer/guides/invoices.md)
- [Track and Manage Invoices](https://docs.whop.com/developer/invoices/track-and-manage-invoices.md)
- [Email and Schedule an Invoice](https://docs.whop.com/developer/invoices/email-and-schedule-an-invoice.md)
