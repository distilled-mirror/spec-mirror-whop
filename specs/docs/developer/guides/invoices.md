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

# Send an Invoice

> Create an invoice, issue it, and collect payment with the Whop API.

Create a draft invoice for a customer, have Whop email it, and fulfill the order when the customer pays.

Pick this if you agree a price with a customer before they pay: a quote, a service, or a business order. To send an invoice from your dashboard without code, see [Create and send invoices](https://docs.whop.com/manage-your-business/manage-payments/send-invoice.md).

> [!NOTE]
>
> An API key with an older version pin, or none, reaches the legacy invoice API. If your invoice IDs start with `inv_`, see [Migrate from legacy invoices](https://docs.whop.com/developer/guides/migrate-from-legacy-invoices.md).

## Before you begin

* **A Whop account.** Build against the [sandbox](https://docs.whop.com/developer/guides/sandbox.md) first. It has its own dashboard and API keys.
* **An API key with `payment:charge`.** Create one in your dashboard's developer settings. Keep it on your server.
* **A variant to bill.** A variant is a price and billing setup, usually for a product. Its ID starts with `plan_`. [Sell a product](https://docs.whop.com/developer/payments/sell-a-product.md) creates one, or [create one inline](#add-items) on the invoice.
* **A public webhook URL.** Whop rejects `localhost`, so use a tunnel in development. See [Webhooks](https://docs.whop.com/developer/guides/webhooks.md).

> [!NOTE]
>
> The examples use the field names from API version `2026-10-27-2` and later: `variant_id`, `variant`, and `billing_type`. Earlier versions call them `plan_id`, `plan`, and `plan_type`. See [Versioning](https://docs.whop.com/developer/api/versioning.md).

The examples use the Whop SDKs. Create the client once on your server.

```typescript TypeScript theme={null}
import { WhopClient } from "@whop/sdk";

export const client = new WhopClient({ token: process.env.WHOP_API_KEY });
```

```python Python theme={null}
import os
import uuid

from whop_sdk import Whop

client = Whop(token=os.environ["WHOP_API_KEY"])
```

## Send your first invoice

**1. Create a draft**

[Create Invoice](https://docs.whop.com/api-reference/invoices/create-invoice.md) saves a draft with the customer, the items, and a due date. A draft charges nothing and emails no one.

```typescript TypeScript theme={null}
const invoice = await client.invoices.create(
	{
		account_id: "biz_xxxxxxxxxxxxx",
		email_address: "dana@shinetime.example",
		customer_name: "Dana Lee",
		items: [{ variant_id: "plan_xxxxxxxxxxxxx", quantity: 2 }],
		due_at: "2027-01-31T17:00:00Z",
		billing_address: {
			line1: "123 Main St",
			city: "New York",
			state: "NY",
			postal_code: "10001",
			country: "US",
		},
		metadata: { order_id: "ord_1042" },
	},
	{ idempotencyKey: crypto.randomUUID() },
);

console.log(invoice.id, invoice.number, invoice.status); // pay_xxxxxxxxxxxxx #00000042 draft
```

```python Python theme={null}
invoice = client.invoices.create(
    account_id="biz_xxxxxxxxxxxxx",
    email_address="dana@shinetime.example",
    customer_name="Dana Lee",
    items=[{"variant_id": "plan_xxxxxxxxxxxxx", "quantity": 2}],
    due_at="2027-01-31T17:00:00Z",
    billing_address={
        "line1": "123 Main St",
        "city": "New York",
        "state": "NY",
        "postal_code": "10001",
        "country": "US",
    },
    metadata={"order_id": "ord_1042"},
    request_options={"additional_headers": {"Idempotency-Key": str(uuid.uuid4())}},
)

print(invoice.id, invoice.number, invoice.status)  # pay_xxxxxxxxxxxxx #00000042 draft
```

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/invoices \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "biz_xxxxxxxxxxxxx",
    "email_address": "dana@shinetime.example",
    "customer_name": "Dana Lee",
    "items": [{ "variant_id": "plan_xxxxxxxxxxxxx", "quantity": 2 }],
    "due_at": "2027-01-31T17:00:00Z",
    "billing_address": { "line1": "123 Main St", "city": "New York", "state": "NY", "postal_code": "10001", "country": "US" },
    "metadata": { "order_id": "ord_1042" }
  }'
```

The response is `201 Created` with the draft. Creating a draft sends no webhook. This response shows some fields:

```json theme={null}
{
	"id": "pay_xxxxxxxxxxxxx",
	"object": "invoice",
	"number": "#00000042",
	"status": "draft",
	"totals_status": "estimated",
	"member_id": "mber_xxxxxxxxxxxxx",
	"recipient_emails": ["dana@shinetime.example"],
	"line_items": [
		{
			"id": "li_xxxxxxxxxxxxx",
			"variant_id": "plan_xxxxxxxxxxxxx",
			"product_id": "prod_xxxxxxxxxxxxx",
			"label": "Strategy workshop",
			"quantity": 2,
			"unit_amount": { "currency": "usd", "amount": "250.00", "decimals": 2, "display_decimals": 2 },
			"subtotal": { "currency": "usd", "amount": "500.00", "decimals": 2, "display_decimals": 2 }
		}
	],
	"subtotal": { "currency": "usd", "amount": "500.00", "decimals": 2, "display_decimals": 2 },
	"tax_amount": null,
	"total": { "currency": "usd", "amount": "500.00", "decimals": 2, "display_decimals": 2 },
	"amount_due": { "currency": "usd", "amount": "500.00", "decimals": 2, "display_decimals": 2 },
	"metadata": { "order_id": "ord_1042" }
}
```

Save the invoice's `id` with your order. It starts with `pay_` and stays the same after the customer pays. `account_id` is the account that issues the invoice, prefixed `biz_`. An account API key can leave it out to use its own account. [Create Invoice](https://docs.whop.com/api-reference/invoices/create-invoice.md) lists every request and response field.

**2. Send the invoice**

[Send Invoice](https://docs.whop.com/api-reference/invoices/send-invoice.md) issues the draft and emails it to the customer.

```typescript TypeScript theme={null}
const sent = await client.invoices.send({ id: invoice.id }, { idempotencyKey: crypto.randomUUID() });

console.log(sent.status, sent.totals_status); // open final
```

```python Python theme={null}
sent = client.invoices.send(invoice.id, request_options={"additional_headers": {"Idempotency-Key": str(uuid.uuid4())}})

print(sent.status, sent.totals_status)  # open final
```

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/invoices/pay_xxxxxxxxxxxxx/send \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09" \
  -H "Idempotency-Key: $(uuidgen)"
```

Whop calculates final tax, sets `status` to `open`, and fires `payment.created`. The email has a button that opens the invoice's checkout. If the invoice has a `due_at`, Whop sends reminders after it passes.

Send an [`Idempotency-Key`](https://docs.whop.com/developer/api/idempotency) on every `POST` so a retry never creates a second invoice or repeats an action. To send later or change who gets the email, see [Email and schedule an invoice](https://docs.whop.com/developer/invoices/email-and-schedule-an-invoice.md).

**3. The customer pays**

The customer opens the email and pays on Whop's hosted checkout. The checkout shows the invoice's number, due date, items, and total. Only the invoice's customer can pay, and they can't add a promo code.

You write no code for this step. To collect without the customer present, [charge a saved payment method](#charge-a-saved-payment-method). To deliver the link in your own email, see [Deliver the invoice yourself](#deliver-the-invoice-yourself).

**4. Fulfill the order from a webhook**

Deliver what the customer bought when your server receives `payment.succeeded`. The event's `data.id` is the invoice's `pay_` ID, so look up the order you saved it with.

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

`orders` stands for your own database. Checking `fulfilled` keeps a redelivered event from fulfilling the order twice. [Verify the event](https://docs.whop.com/developer/guides/webhooks.md#verify-and-handle-events) before you handle it.

**5. Follow up on an unpaid invoice**

An unpaid invoice stays `open`, and `overdue` turns `true` after `due_at`. [Track and manage invoices](https://docs.whop.com/developer/invoices/track-and-manage-invoices.md) shows how to list unpaid invoices, void one, or mark it uncollectible.

## Check before you go live

* A paid invoice reaches your webhook, and the order is fulfilled once.
* The same webhook delivered twice doesn't fulfill the order twice.
* An invoice you void can no longer be paid.

## Common errors

| What you see | Why | Fix |
| - | - | - |
| Invoice IDs start with `inv_` | Your API key's version pin reaches the legacy invoice API. | Use a current SDK, which sends a current version on every request. With cURL, send `Api-Version-Date`. |
| `invoice_recipient_required` | The draft has no customer. | Set `member_id`, or create the draft with `email_address`. |
| `invoice_tax_address_required` | Tax applies and Whop can't tell where the customer is. | Add a `billing_address` to the draft. |
| `invoice_plan_archived` | A variant on the draft was archived. | Unarchive the variant, or update `items`. |
| `429` with `invoice_send_limit_reached` | The invoice was emailed three times in the last 24 hours. | Wait, or deliver the checkout link yourself. |

[Invoice errors and permissions](https://docs.whop.com/developer/invoices/invoice-errors-and-permissions.md) lists every error code.

## Build the draft

The first step's draft has one item and one customer. These sections cover every field a draft takes.

A draft uses its number when you create it, so a discarded draft leaves a gap in your sequence. To discard a draft, [delete it](https://docs.whop.com/developer/invoices/track-and-manage-invoices.md#delete-an-invoice). To keep it in your list, [void it](https://docs.whop.com/developer/invoices/track-and-manage-invoices.md#void-mark-uncollectible-or-close).

### Add items

`items` takes 1 to 50 items. Each item takes either `variant_id` for an existing variant or `variant` to find or create one inline, plus an optional `quantity`.

An inline `variant` takes the same find-or-create input as [Create Payment](https://docs.whop.com/api-reference/payments/create-payment.md), for example `{ "variant": { "product_id": "prod_xxxxxxxxxxxxx", "billing_type": "one_time", "initial_price": 250, "currency": "usd" } }`. It needs `plan:create`. An inline `product` also needs `access_pass:create` or `access_pass:update`.

Create and update refuse items that break these rules:

* Each item is a buy-now variant of your account, with `release_method: buy_now` and not a waitlist. A variant appears once, so use `quantity` for more units. A `quantity` above 1 needs a variant with `allow_multiple_quantity` turned on.
* No variant is archived. Issuing or sending a draft checks for archived variants again. Unarchive the variant or choose another one.
* `quantity` is between 1 and 999,999, and above 1 only for a variant that allows multiple quantities. Recurring variants don't, so a recurring item's quantity is 1.
* A recurring variant must belong to a product.
* Every item uses the same currency.
* In an invoice with several items, every item that has a product must be a regular product (the standard product type), not an app. Recurring items share one billing period, free trial length, and `split_pay_required_payments`. All items need compatible payment, tax, and access settings. Variants with custom fields or a password can't be combined. Items without a product, such as a custom fee, are allowed.

Each line item's `label` is the product's title, or the variant's title when the variant has no product. The email, PDF, and checkout show the label.

The draft keeps the price each variant had when you saved its items, so a later price change on the variant doesn't change the invoice. A one-time item is billed at its price. From API version `2026-11-11`, creating or replacing a recurring item includes its `initial_price` plus `renewal_price` in the first invoice. Earlier version pins use the renewal price only.

### Set the customer and billing details

| Field | What it does |
| - | - |
| `member_id` | The customer, an existing member of the account prefixed `mber_`. |
| `email_address`, `customer_name` | The customer by email, instead of `member_id`. Whop uses the account's member with that email, then a Whop user with it, and creates a user when neither exists. `customer_name` names a new one. |
| `billing_address` | A new billing address for the customer, with `line1`, `city`, `postal_code`, and an ISO 3166-1 alpha-2 `country`, plus optional `name`, `line2`, `state`, and `phone`. |
| `mailing_address_id` | One of the customer's saved addresses instead, prefixed `ma_`. |
| `payment_method_id` | A saved payment method of the customer, prefixed `payt_`. Whop charges it after you issue or send the invoice: at `charge_at`, else on `due_at` if that's still ahead, else right away. See [Charge a saved payment method](#charge-a-saved-payment-method). |
| `due_at` | When payment is due, as an ISO 8601 timestamp. It sets `overdue`, the reminder dates, and the due date the email, PDF, and checkout show. |
| `buyer_fee_percentage` | A fee the buyer pays, as a percentage of the subtotal: 0, or from 5 to 100, with at most two decimal places. The response returns the percentage as `buyer_fee_percentage` and the fee as `buyer_fee_amount`. |
| `recipient_emails` | Up to 50 addresses that receive the invoice email, separate from the billed customer. Defaults to the customer's email when you create the draft. Saving it sends no email. See [Who gets the email](https://docs.whop.com/developer/invoices/email-and-schedule-an-invoice.md#who-gets-the-email). |
| `metadata` | Up to 50 string key-value pairs of your own. Whop copies them onto the membership it creates when you issue the invoice, and onto the automatic charge. |

Send `member_id` or `email_address`, and `billing_address` or `mailing_address_id`, never both of a pair. A billing address needs a customer. A customer is optional on a draft and required to issue it.

Whop uses the billing address to locate the customer for tax. Add a billing address whenever you collect tax. When tax applies and Whop can't locate the customer, Whop refuses the issue.

### Edit a draft

[Update Invoice](https://docs.whop.com/api-reference/invoices/update-invoice.md) changes a draft with `PATCH /invoices/{id}`. Send only the fields you're changing.

```typescript TypeScript theme={null}
const updated = await client.invoices.update({
	id: invoice.id,
	items: [
		{ variant_id: "plan_xxxxxxxxxxxxx", quantity: 3 },
		{ variant_id: "plan_yyyyyyyyyyyyy" },
	],
	buyer_fee_percentage: 5,
});
```

```python Python theme={null}
updated = client.invoices.update(
    invoice.id,
    items=[
        {"variant_id": "plan_xxxxxxxxxxxxx", "quantity": 3},
        {"variant_id": "plan_yyyyyyyyyyyyy"},
    ],
    buyer_fee_percentage=5,
)
```

```bash cURL theme={null}
curl -X PATCH https://api.whop.com/api/v1/invoices/pay_xxxxxxxxxxxxx \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      { "variant_id": "plan_xxxxxxxxxxxxx", "quantity": 3 },
      { "variant_id": "plan_yyyyyyyyyyyyy" }
    ],
    "buyer_fee_percentage": 5
  }'
```

* `items` replaces the whole list and reads each variant's current price. Leave it out to keep the saved items and prices.
* Changing `member_id` drops the saved billing address and payment method unless you send new ones. The invoice keeps its saved `recipient_emails`. Send a new list too, or the previous customer still gets the invoice email.
* Update doesn't accept `email_address` or `customer_name`. To bill someone else, send a different `member_id`.
* A draft with a [scheduled send](https://docs.whop.com/developer/invoices/email-and-schedule-an-invoice.md#schedule-a-send) accepts only a change to `recipient_emails` until you cancel the send.
* An issued invoice accepts only `recipient_emails`, sent on its own, and only while the invoice is `open` or `uncollectible`. Any other edit returns a `400`.

## Charge a saved payment method

To collect without the customer present, put a saved payment method on the draft before you issue or send it.

| | Charge a saved payment method | Customer pays through checkout |
| - | - | - |
| **Customer present** | No. Whop charges the method off session. | Yes, on Whop's hosted checkout |
| **What you need** | `payment_method_id` on the draft | The invoice's `checkout_link` |
| **3D Secure** | The charge can't complete a challenge | The customer completes it |
| **Your payment rules** | `block` and `allow` apply | All four actions apply |

An issued invoice gets a `checkout_link` even with a saved payment method, so the customer can still pay through checkout if the automatic charge fails.

Set `payment_method_id` on the draft to one of the customer's saved payment methods. [Save payment methods](https://docs.whop.com/developer/guides/save-payment-methods.md) shows how a customer saves one. [List payment methods](https://docs.whop.com/api-reference/legacy/payment-methods/list-payment-methods.md) finds the ones a member has.

When you issue or send the invoice and its total is above zero, Whop:

1. Runs the same checks [Create Payment](https://docs.whop.com/api-reference/payments/create-payment.md) runs on a saved payment method.
2. Reserves stock for the invoiced quantities and prepares the payment's fees.
3. Returns the invoice as `open` and charges the method off session. The charge runs at the `charge_at` you pass to Issue Invoice or Send Invoice. Without `charge_at`, the charge runs on `due_at` when that time is still ahead, and otherwise right away. `scheduled_charge_at` shows a charge that's still to come.

The response doesn't say whether the charge succeeded. Fulfill from the [`payment.succeeded` webhook](https://docs.whop.com/developer/invoices/track-and-manage-invoices#webhooks) for the invoice's `pay_` ID. A paid invoice completes the membership. [Payment rules on invoice payments](https://docs.whop.com/developer/invoices/track-and-manage-invoices.md#payment-rules-on-invoice-payments) covers how your payment rules screen the charge.

### If the automatic charge is declined

A declined charge leaves the invoice `open` and returns the reserved stock. [Retrieve the invoice as a payment](https://docs.whop.com/api-reference/payments/retrieve-payment.md) and read `failure_message` for why the latest attempt failed.

When the charge is declined or needs the customer to act, Whop emails the invoice's pay link to its [recipients](https://docs.whop.com/developer/invoices/email-and-schedule-an-invoice.md#who-gets-the-email). The email needs a `checkout_link` and at least one entry in `recipient_emails`. It doesn't count toward the [send limit](https://docs.whop.com/developer/invoices/email-and-schedule-an-invoice.md#send-limit).

> [!WARNING]
>
> An off-session charge can't show the customer a 3D Secure challenge. If the customer's bank asks for one, the invoice stays unpaid until the customer authenticates or pays another way.

## Deliver the invoice yourself

To deliver the invoice in your own email or on your own page, issue it without sending. [Issue Invoice](https://docs.whop.com/api-reference/invoices/issue-invoice.md) turns a draft into an open invoice. Whop checks the invoice again, calculates final tax, and sets `status` to `open` and `totals_status` to `final`. When the total is above zero, Whop then [charges a saved payment method](#charge-a-saved-payment-method).

```typescript TypeScript theme={null}
const issued = await client.invoices.issue({ id: invoice.id }, { idempotencyKey: crypto.randomUUID() });

console.log(issued.status, issued.totals_status); // open final
```

```python Python theme={null}
issued = client.invoices.issue(invoice.id, request_options={"additional_headers": {"Idempotency-Key": str(uuid.uuid4())}})

print(issued.status, issued.totals_status)  # open final
```

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/invoices/pay_xxxxxxxxxxxxx/issue \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09" \
  -H "Idempotency-Key: $(uuidgen)"
```

* **Tax becomes final.** On a draft, `tax_amount` is `null`, or an estimate once the draft has a complete billing address. `total` and `amount_due` include it.
* **Whop creates the customer's membership** when the invoice bills a product. The membership stays drafted, with no access, until the invoice is paid. An invoice whose items all have no product gets no membership.
* **`payment.created` fires once** for the invoice's `pay_` ID.
* **Issuing again is safe.** Issuing an `open` invoice runs the same checks and, if they pass, returns the invoice unchanged. Its totals stay, and nothing is charged again.
* **Issuing doesn't email the invoice,** apart from the [pay link after a declined charge](#if-the-automatic-charge-is-declined).

A refused issue changes nothing and charges nothing. Fix the cause and issue the invoice again. [Issue errors](https://docs.whop.com/developer/invoices/invoice-errors-and-permissions.md#issue-errors) lists the reasons.

### Get the checkout link

`checkout_link` is a signed value in the form `pay_xxxxxxxxxxxxx.<signature>`. The link opens the invoice on Whop's hosted checkout at its fixed price.

**1. Read the link from the issued invoice**

`checkout_link` is `null` unless the invoice is `open`, so drafts and paid, void, or uncollectible invoices have none. The link is also `null` when the invoice bills a business buyer, when its membership was canceled, and when your credential lacks `payment:charge`. A business buyer is a customer that's another Whop account, not a person.

**2. Build the hosted checkout URL**

Split the link at its first `.`. The invoice's `pay_` ID comes before the `.`, and the token comes after.

```typescript TypeScript theme={null}
const { id, checkout_link } = await client.invoices.retrieve({ id: invoice.id });

if (checkout_link) {
	const token = checkout_link.slice(checkout_link.indexOf(".") + 1);
	const url = `https://whop.com/checkout/${id}/?token=${encodeURIComponent(token)}`;
	console.log(url);
}
```

```python Python theme={null}
from urllib.parse import quote

current = client.invoices.retrieve(invoice.id)

if current.checkout_link:
    token = current.checkout_link.split(".", 1)[1]
    url = f"https://whop.com/checkout/{current.id}/?token={quote(token, safe='')}"
    print(url)
```

```bash cURL theme={null}
curl https://api.whop.com/api/v1/invoices/pay_xxxxxxxxxxxxx \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09"
```

**3. Send it to the customer**

Put the URL in your own email or invoice page. Only the invoice's customer can pay through the URL. Whop refuses anyone else and asks them to sign in as the invoice's customer. The link stops working once the invoice is paid, voided, or marked uncollectible.

Then [fulfill the order from the webhook](#send-your-first-invoice), the same as for a sent invoice.

## Next steps

> [card] [Email and schedule an invoice](https://docs.whop.com/developer/invoices/email-and-schedule-an-invoice.md)
>
> Email an invoice now or later, and send reminders.

> [card] [Invoice a subscription](https://docs.whop.com/developer/invoices/invoice-a-subscription.md)
>
> Start a subscription when the customer pays the invoice.

> [card] [Track and manage invoices](https://docs.whop.com/developer/invoices/track-and-manage-invoices.md)
>
> Statuses, webhooks, PDFs, and voiding or deleting an invoice.

> [card] [Invoice errors and permissions](https://docs.whop.com/developer/invoices/invoice-errors-and-permissions.md)
>
> The fix for each error, and the permission each call needs.


## Related topics

- [Send Invoice](https://docs.whop.com/api-reference/invoices/send-invoice.md)
- [Invoices API](https://docs.whop.com/api-reference/invoices/invoice.md)
- [Invoice a Subscription](https://docs.whop.com/developer/invoices/invoice-a-subscription.md)
