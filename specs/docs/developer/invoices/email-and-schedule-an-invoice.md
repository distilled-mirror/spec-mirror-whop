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

# Email and Schedule an Invoice

> Email an invoice now, schedule it, and send reminders.

One call issues an invoice and emails the customer. Send now or at a time you set. The examples use the client and API version from [Send an invoice](https://docs.whop.com/developer/guides/invoices.md#before-you-begin).

## Send, schedule, and remind

[Send Invoice](https://docs.whop.com/api-reference/invoices/send-invoice.md) emails an invoice with `POST /invoices/{id}/send`. Whop issues a draft first, the same as Issue Invoice, and emails an `open` invoice again.

```typescript TypeScript theme={null}
await client.invoices.send({ id: invoice.id }, { idempotencyKey: crypto.randomUUID() });
```

```python Python theme={null}
client.invoices.send(invoice.id, request_options={"additional_headers": {"Idempotency-Key": str(uuid.uuid4())}})
```

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/invoices/pay_xxxxxxxxxxxxx/send \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09" \
  -H "Idempotency-Key: $(uuidgen)"
```

The email has a button that opens the invoice's checkout. To be emailed, an `open` invoice needs a `checkout_link`, and a draft needs a customer who isn't a business buyer. A draft billed to a business buyer can still be sent when it has a saved payment method, because Whop charges it instead.

### Who gets the email

Each send emails these addresses once each, in separate emails, so recipients never see each other's addresses:

* The email on the customer's Whop account, which the invoice PDF prints under **Bill to**.
* Each entry in `recipient_emails`.

Whop saves `recipient_emails` in lowercase and de-duplicates the list, so an address in both gets one email.

When `recipient_emails` is empty, Whop emails nobody, the customer included:

* Send Invoice refuses the invoice, unless it charges a saved payment method instead.
* No [pay link](https://docs.whop.com/developer/guides/invoices.md#if-the-automatic-charge-is-declined) goes out after a declined charge.
* No reminders go out. Clearing `recipient_emails` on an `open` invoice stops its remaining reminders.

### When Whop charges instead of emailing

Whop charges a draft that has a `payment_method_id` and a total above zero instead of emailing it, the same as when you issue it. That send works with an empty `recipient_emails`. For a failed charge, see [If the automatic charge is declined](https://docs.whop.com/developer/guides/invoices.md#if-the-automatic-charge-is-declined).

### Send limit

Whop emails each invoice at most three times in 24 hours, including the send that issued it. A fourth send in that window returns a `429` with the `error.code` `invoice_send_limit_reached`. Reminders, the [pay link after a declined charge](https://docs.whop.com/developer/guides/invoices.md#if-the-automatic-charge-is-declined), and a send that charges instead of emailing don't count.

### Schedule a send

To send a draft later, pass `send_at`. The draft stays a draft and shows the time in `scheduled_send_at`. At that time, Whop sends it as if you had called Send Invoice.

```typescript TypeScript theme={null}
const scheduled = await client.invoices.send(
	{ id: invoice.id, send_at: "2027-01-15T15:00:00Z" },
	{ idempotencyKey: crypto.randomUUID() },
);

console.log(scheduled.status, scheduled.scheduled_send_at); // draft 2027-01-15T15:00:00.000Z
```

```python Python theme={null}
scheduled = client.invoices.send(
    invoice.id,
    send_at="2027-01-15T15:00:00Z",
    request_options={"additional_headers": {"Idempotency-Key": str(uuid.uuid4())}},
)

print(scheduled.status, scheduled.scheduled_send_at)  # draft 2027-01-15T15:00:00.000Z
```

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/invoices/pay_xxxxxxxxxxxxx/send \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{ "send_at": "2027-01-15T15:00:00Z" }'
```

* **Only a draft can be scheduled,** and `send_at` must be in the future. Whop checks the recipients and the pay link when you schedule, the same as for a send now.
* **Send again with a new `send_at`** to move the time.
* **Editing is locked** until the send happens or you cancel it. An update that changes only `recipient_emails` still works, but it can't remove the last recipient from a draft that won't be charged.
* **[Cancel Scheduled Send](https://docs.whop.com/api-reference/invoices/cancel-scheduled-send.md)** with `POST /invoices/{id}/unschedule`. `scheduled_send_at` returns to `null`, and the draft can be edited again. Canceling an invoice with no scheduled send returns it unchanged.
* **Voiding a scheduled draft** stops its scheduled send.

```typescript TypeScript theme={null}
await client.invoices.unschedule({ id: invoice.id }, { idempotencyKey: crypto.randomUUID() });
```

```python Python theme={null}
client.invoices.unschedule(invoice.id, request_options={"additional_headers": {"Idempotency-Key": str(uuid.uuid4())}})
```

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/invoices/pay_xxxxxxxxxxxxx/unschedule \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Api-Version-Date: 2026-12-09" \
  -H "Idempotency-Key: $(uuidgen)"
```

Whop checks for due sends every minute, so a scheduled send goes out within about a minute of `send_at`. Read the invoice after `send_at` to confirm it's `open`.

* **A refused send** leaves the invoice a draft and returns `scheduled_send_at` to `null`. A variant deleted after you scheduled is one cause. The API doesn't return the reason.
* **Any other failure** is retried about every 10 minutes, up to 12 attempts in all. While Whop retries, `scheduled_send_at` shows the time of the next attempt.

### Reminders

When Send Invoice emails an invoice that has a `due_at`, Whop schedules reminders 1, 3, 7, 14, 30, and 60 days after `due_at`. It skips any whose date has passed. Each reminder goes to the same addresses as the invoice and says how many days the invoice is past due.

Reminders stop once the invoice is paid, voided, or marked uncollectible. A reminder that comes due while a payment is in progress waits until the payment finishes. An invoice that you issue without sending, or that Whop charges instead of emailing, gets no reminders.

### Email history

[List Invoice Sends](https://docs.whop.com/api-reference/invoices/list-invoice-sends.md) returns recorded email batches with `GET /invoices/{id}/sends`, newest first. It includes initial and repeat emails, scheduled emails, reminders, and payment follow-ups after a failed charge to a saved payment method. Pass `page_info.end_cursor` as `after` to read older entries.

Each entry has `kind`, `sent_at`, `recipient_count`, `recipients`, and `actor`.

* **`kind`** of a manual email is `send` for the first one and `resend` after that.
* **`recipients`** is empty without `member:email:read`.
* **`actor`** is null without `company:authorized_user:read`, for automatic sends, and for account API keys.

Reading history needs `payment:basic:read`.

An entry doesn't confirm inbox delivery. Issuing an invoice without emailing it adds no entry.

## Next steps

> [card] [Send an invoice](https://docs.whop.com/developer/guides/invoices.md)
>
> Create a draft, issue it, and collect payment.

> [card] [Track and manage invoices](https://docs.whop.com/developer/invoices/track-and-manage-invoices.md)
>
> Statuses, webhooks, PDFs, and voiding or deleting an invoice.

> [card] [Invoice errors and permissions](https://docs.whop.com/developer/invoices/invoice-errors-and-permissions.md)
>
> The fix for each error, and the permission each call needs.

> [card] [Invoices API reference](https://docs.whop.com/api-reference/invoices/create-invoice.md)
>
> Every invoice endpoint, parameter, and response field.


## Related topics

- [Invoice a Subscription](https://docs.whop.com/developer/invoices/invoice-a-subscription.md)
- [Send an Invoice](https://docs.whop.com/developer/guides/invoices.md)
- [Track and Manage Invoices](https://docs.whop.com/developer/invoices/track-and-manage-invoices.md)
