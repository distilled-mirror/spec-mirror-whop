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

# Track and Manage Invoices

> Read invoice status, void or delete an invoice, and download its PDF.

The examples use the client and API version from [Send an invoice](https://docs.whop.com/developer/guides/invoices.md#before-you-begin).

## Statuses and lifecycle

| `status` | What it means | What can happen next |
| - | - | - |
| `draft` | You can still edit it. Totals are an estimate and tax isn't calculated yet. | You issue, send, schedule, void, or delete it |
| `open` | Issued. Totals and tax are final, and the invoice is waiting for payment. | The customer pays, or you void it or mark it uncollectible |
| `paid` | The customer paid. `amount_due` is zero. | Nothing |
| `uncollectible` | You marked an open invoice as one you don't expect to collect. | You void it |
| `void` | Canceled. `amount_due` is zero. | You delete it |

`status` takes its values from payments, so an invoice can also show a payment state: `authorized`, `pending`, or `unresolved`. `totals_status` is `estimated` while the invoice is a draft and `final` after you issue it. `overdue` is `true` for an `open` or `uncollectible` invoice whose `due_at` has passed.

### Void, mark uncollectible, or close

[Cancel Invoice](https://docs.whop.com/api-reference/invoices/cancel-invoice.md) cancels an invoice in the way `cancellation_mode` names:

| `cancellation_mode` | Invoices it accepts | Result |
| - | - | - |
| `void` | `draft`, `open`, or `uncollectible` | `status` becomes `void`. |
| `uncollectible` | `open` | `status` becomes `uncollectible`. The invoice has no `checkout_link` and gets no reminders. |
| `close` | `open`, with only one-time items | `status` stays `open` and the customer can still pay. Whop stops its past due reminders and automatic charges for good. |

Repeating a cancellation returns the invoice unchanged, and a paid invoice can't be canceled. `closable` is `true` when an invoice can be closed, and `closed_at` shows when it was closed.

Mark an `open` invoice uncollectible, then void it:

```typescript TypeScript theme={null}
await client.invoices.cancel(
	{ id: invoice.id, cancellation_mode: "uncollectible" },
	{ idempotencyKey: crypto.randomUUID() },
);

await client.invoices.cancel({ id: invoice.id, cancellation_mode: "void" }, { idempotencyKey: crypto.randomUUID() });
```

```python Python theme={null}
client.invoices.cancel(
    invoice.id,
    cancellation_mode="uncollectible",
    request_options={"additional_headers": {"Idempotency-Key": str(uuid.uuid4())}},
)

client.invoices.cancel(
    invoice.id,
    cancellation_mode="void",
    request_options={"additional_headers": {"Idempotency-Key": str(uuid.uuid4())}},
)
```

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/invoices/pay_xxxxxxxxxxxxx/cancel \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{ "cancellation_mode": "uncollectible" }'

curl -X POST https://api.whop.com/api/v1/invoices/pay_xxxxxxxxxxxxx/cancel \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{ "cancellation_mode": "void" }'
```

### Delete an invoice

[Delete Invoice](https://docs.whop.com/api-reference/invoices/delete-invoice.md) removes a `draft` or `void` invoice with `DELETE /invoices/{id}`. The response is `{ id, deleted: true }`. A deleted invoice no longer appears in List Invoices or List Payments, and its ID returns a `404`. You can't undo a delete.

Void an `open` invoice before you delete it. A draft with a scheduled send or charge needs [Cancel Scheduled Send](https://docs.whop.com/api-reference/invoices/cancel-scheduled-send.md) first. A draft renewal invoice can't be deleted while it bills a subscription. A void invoice that collected money or still awaits a bank wire can't be deleted, and neither can a paid, pending, or uncollectible invoice. An invoice's `deletable` field is `true` when it can be deleted.

Deleting needs `payment:charge` or `invoice:update`. A draft that was never sent also accepts `invoice:create`. The number of a deleted draft isn't reused.

```typescript TypeScript theme={null}
await client.invoices.delete({ id: invoice.id });
```

```python Python theme={null}
client.invoices.delete(invoice.id)
```

```bash cURL theme={null}
curl -X DELETE https://api.whop.com/api/v1/invoices/pay_xxxxxxxxxxxxx \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09"
```

## List and retrieve invoices

[List Invoices](https://docs.whop.com/api-reference/invoices/list-invoices.md) returns the invoices your credential can read, newest first. An API key sees its own account, and a user token sees every account the user can read payments for. Filter with these query parameters:

| Parameter | Filters to |
| - | - |
| `account_id` | One account |
| `status` | One status, such as `open`. An unknown value is a `400`. |
| `overdue` | `true` for overdue invoices, `false` for the rest |
| `scheduled` | `true` for scheduled drafts, `false` for the rest |
| `member_id` | One customer |
| `product_id` | Invoices that bill a product, prefixed `prod_` |
| `created_after`, `created_before` | A creation window, as ISO 8601 timestamps |

A scheduled draft is one with a `scheduled_send_at`. An `open` invoice is never scheduled, and neither is a draft that sends on its due date.

Sort with `order` (`created_at`, `due_at`, or `scheduled_send_at`) and `direction` (`asc` or `desc`). Sorting by `due_at` or `scheduled_send_at` puts invoices without that date last. The response is `{ data, page_info }`. While `page_info.has_next_page` is `true`, pass `page_info.end_cursor` as `after` to read the next page.

```typescript TypeScript theme={null}
const overdue = await client.invoices.list({
	account_id: "biz_xxxxxxxxxxxxx",
	overdue: true,
	order: "due_at",
	direction: "asc",
});

for await (const invoice of overdue) {
	console.log(invoice.number, invoice.due_at, invoice.amount_due.amount);
}
```

```python Python theme={null}
overdue = client.invoices.list(
    account_id="biz_xxxxxxxxxxxxx",
    overdue=True,
    order="due_at",
    direction="asc",
)

for invoice in overdue:
    print(invoice.number, invoice.due_at, invoice.amount_due.amount)
```

```bash cURL theme={null}
curl --get https://api.whop.com/api/v1/invoices \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09" \
  -d account_id=biz_xxxxxxxxxxxxx \
  -d overdue=true \
  -d order=due_at \
  -d direction=asc
```

[Retrieve Invoice](https://docs.whop.com/api-reference/invoices/retrieve-invoice.md) reads one invoice by its `pay_` ID. [List Payments](https://docs.whop.com/api-reference/payments/list-payments.md) leaves drafts out.

To export invoices as a CSV file, call [Create Export](https://docs.whop.com/api-reference/exports/create-export.md) with `resource: "receipt_invoices"`. It needs `payment:basic:read` and `payment:basic:export`. The customer columns appear only when your credential also has `member:basic:read` or `member:email:read`.

## Download a PDF

[Generate Invoice PDF](https://docs.whop.com/api-reference/invoices/generate-invoice-pdf.md) builds the invoice as a PDF at any status and returns a link to it. It needs `payment:basic:read`.

```typescript TypeScript theme={null}
const pdf = await client.invoices.generatePdf({ id: invoice.id });

console.log(pdf.url, pdf.expires_at);
```

```python Python theme={null}
pdf = client.invoices.generate_pdf(invoice.id)

print(pdf.url, pdf.expires_at)
```

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/invoices/pay_xxxxxxxxxxxxx/generate_pdf \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09"
```

The link works for 15 minutes, and anyone who has it can download the file. Generate a new link when it expires.

A draft's PDF shows estimated totals, with tax at zero until you issue it.

Some content depends on your credential's permissions:

| Permission | Adds to the PDF |
| - | - |
| `member:basic:read` | The customer's name under **Bill to**. Without it, the PDF shows only a name saved on the billing address. |
| `member:email:read` | The customer's email under **Bill to** |
| `payment:charge` | A **Pay now** link that opens the invoice's checkout, on an invoice that has a `checkout_link` |

## Webhooks

Native invoices send payment webhooks for their `pay_` ID. The `invoice.*` events belong to the legacy invoice API, and native invoices don't send them.

| Event | When |
| - | - |
| `payment.created` | You issue the invoice. Drafts send nothing. |
| `payment.succeeded` | The invoice is paid. Fulfill from this event. |

Other `payment.*` events, such as `payment.failed`, can also arrive for the invoice's `pay_` ID. Subscribe to them with the [webhooks guide](https://docs.whop.com/developer/guides/webhooks.md).

Save the invoice's `id` with the order when you create the draft. The `data` of a `payment.succeeded` event is the payment, so `data.id` is the invoice's `pay_` ID. After you [verify the event](https://docs.whop.com/developer/guides/webhooks.md#verify-and-handle-events), look up the order by that ID. In this handler, `orders` stands for your own order store:

```typescript TypeScript theme={null}
export async function handleWhopEvent(event: { type: string; data: { id: string } }) {
	if (event.type !== "payment.succeeded") return;

	const order = await orders.findByInvoiceId(event.data.id);
	if (!order || order.fulfilled) return;

	await orders.fulfill(order.id);
}
```

```python Python theme={null}
def handle_whop_event(event):
    if event["type"] != "payment.succeeded":
        return

    order = orders.find_by_invoice_id(event["data"]["id"])
    if order is None or order.fulfilled:
        return

    orders.fulfill(order.id)
```

Checking `fulfilled` keeps a redelivered event from fulfilling the order twice. Subscription renewals have their own `pay_` IDs, so they don't match an invoice.

## Payment rules on invoice payments

Your [payment rules](https://docs.whop.com/developer/guides/manage-fraud.md) run on invoice payments after Whop's own fraud screening, as they do on any checkout.

* **The automatic charge on issue is off session.** A `block` rule declines it, and an `allow` rule exempts it from your other rules. `review` and `enforce_3ds` rules are skipped.
* **A payment through the checkout link is on session.** All four actions apply, with the eligibility limits in [Manage fraud](https://docs.whop.com/developer/guides/manage-fraud.md).

On the automatic charge, card conditions read the saved payment method and billing conditions read the invoice's billing address. `customer_email` is the email on the customer's Whop account. The payment's `payment_rule_matches` lists the rule that decided it. A skipped rule isn't listed.

## Invoices in the dashboard

The **Invoices** page lists, creates, and sends native invoices. Legacy invoices are on its **Legacy invoices** tab, which [Send an Invoice](https://docs.whop.com/payments/send-an-invoice.md) covers.

## Next steps

> [card] [Send an invoice](https://docs.whop.com/developer/guides/invoices.md)
>
> Create a draft, issue it, and collect payment.

> [card] [Email and schedule an invoice](https://docs.whop.com/developer/invoices/email-and-schedule-an-invoice.md)
>
> Email an invoice now or later, and send reminders.

> [card] [Invoice errors and permissions](https://docs.whop.com/developer/invoices/invoice-errors-and-permissions.md)
>
> The fix for each error, and the permission each call needs.

> [card] [Invoices API reference](https://docs.whop.com/api-reference/invoices/create-invoice.md)
>
> Every invoice endpoint, parameter, and response field.


## Related topics

- [Invoice a Subscription](https://docs.whop.com/developer/invoices/invoice-a-subscription.md)
- [Send an Invoice](https://docs.whop.com/developer/guides/invoices.md)
- [Invoice Errors and Permissions](https://docs.whop.com/developer/invoices/invoice-errors-and-permissions.md)
