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

# Common Payout and Verification Errors

> Why a payout, transfer, or verification failed, and the fix.

When money doesn't arrive, the reason is on the payout, the transfer, or the recipient's verification. Read it there, then find what you see in the sections below.

Pick this if a payout failed or is stuck, a transfer didn't go through, or a recipient can't finish verification. For authentication, permissions, rate limits, and webhook delivery, see [Fix common integration errors](https://docs.whop.com/developer/troubleshooting.md).

## Find out why a payout failed

[Retrieve the payout](https://docs.whop.com/api-reference/payouts/retrieve-payout.md) and read these fields. The `payout.updated` webhook tells you when the status changes.

| Field | What it tells you |
| - | - |
| `status` | `requested`, `in_review`, `processing`, `completed`, `reversed`, `canceled`, `failed`, or `denied`. |
| `status_detail` | A finer phase under `status`. It's informational and can gain new values at any time, so branch your code on `status`. |
| `failure.code` | The classified reason the payout ended without paying, or reversed. |
| `failure.message` | The reason in plain words. |
| `failure.next_step` | What to do before a new payout can succeed. |
| `failure.funds_returned_at` | When the funds went back to the balance. `null` if they never left it or haven't returned yet. |
| `cancelable` | Whether you can cancel the payout right now. |
| `delayed` | Whether a payout in transit is past its settlement window. |
| `estimated_arrival` | When the funds are expected in the destination account. |

`failure` is present on failed, canceled, denied, and reversed payouts. It's `null` otherwise. The API returns these fields at `Api-Version-Date` `2026-08-21` and later. Only [Retrieve Payout](https://docs.whop.com/api-reference/payouts/retrieve-payout.md) returns `delayed`. A list of payouts leaves it out.

| `failure.next_step` | What to do |
| - | - |
| `update_payout_method` | Fix the details on the payout method. |
| `use_another_payout_method` | Save a different payout method. |
| `complete_verification` | Finish the verification Whop asked for. |
| `withdraw_again` | Send the payout again. The method needs no change. |
| `contact_bank` | Ask the recipient's bank. |
| `contact_support` | Ask Whop support. |

## The API rejected the payout request

Errors come back as `{ "error": { "type": "...", "message": "...", "code": "..." } }`. Match on `code` where one is listed. Some errors carry only a `type`.

| Status | `code` or cause | Why | Fix |
| - | - | - | - |
| `400` | `withdrawal_amount_over_available` | The balance doesn't cover the payout. | The message says how much is available. Add funds or send less. |
| `400` | `payout_quote_amount_conflict` | The quote had both `amount` and `recipient_amount`, or neither. | Send exactly one. |
| `400` | `payout_quote_recipient_amount_invalid` | `recipient_amount` isn't a number above zero. | Send a positive number. |
| `400` | Quote expired or already used | The `quote_token` is past `expires_at`, was used, or no longer matches the payout. | Create a new quote and submit that. |
| `400` | `payout_amount_below_method_minimum`, `payout_amount_above_method_maximum` | The amount is outside what this payout method accepts. | Change the amount or use another method. |
| `400` | Idempotency-Key must be 1-255 non-blank bytes | The quote request had no `Idempotency-Key` header, or an empty one. | Send one on every quote request. |
| `400` | `new_payout_method_hold` | Instant payouts are held for 48 hours after a payout method is added. | Send `standard` if the method supports it, or wait for the hold to end. |
| `400` | `payout_method_speed_unsupported` | The payout method can't be paid at that `speed`. For a US bank account, `instant` needs a bank that supports RTP. | Send the other speed or use another method. |
| `400` | `business_two_factor_required` | The request uses a user's OAuth token, and the account doesn't require two-factor authentication for its team. API key requests skip this check. | Turn on **Require 2FA** in the account's Team settings. |
| `403` | Missing permission | The key lacks `payout:withdraw_funds`. | Add the permission to the key. |
| `403` | `recipient_payout_requires_platform` | Only the parent platform can pay recipients from this account. | Send the request with the platform's key. |
| `404` | Payout method not found | The `potk_` ID doesn't exist on this account. | List the account's payout methods and use one of those. |

API version `2026-11-03` and later requires a `quote_token` on every payout. If your request has none, create a quote with `POST /payouts/quotes` first.

A payout with `speed: "instant"` is rejected when the account and payout method aren't eligible. Send `standard` instead.

If a payout request times out and you don't know whether it was created, retry with the same `quote_token` and the same `Idempotency-Key`. Whop returns the existing payout and doesn't pay twice.

## The balance doesn't cover it

| What you see | Why | Fix |
| - | - | - |
| `withdrawal_amount_over_available` on a payout | The available balance is lower than the amount. | [Add funds](https://docs.whop.com/developer/platforms/add-funds-to-your-balance.md) or send less. |
| The account has money but the payout is refused | Balances are held per currency, and a payout draws only from the balance in its `currency`. | Send the `currency` the funds arrived in. |
| A transfer fails for a low balance | The origin balance is too low. | Add funds, then send the transfer again. |
| A claim link can't be created | The origin balance must hold `amount` times `redeemable_count`. | Add funds, or lower the amount or the count. |
| A subsidized payout stays `requested`, then fails | Your platform balance didn't cover a payout fee subsidy in the withdrawal currency. | Fund the platform balance in that currency. Whop retries for about 10 minutes. |

Money from a sale isn't available to pay out until it settles. The `financial_activity.funds_available` webhook is sent when a settlement moves pending funds into the available balance.

## The payout is stuck

`requested`, `in_review`, and `processing` mean the payout is in progress. Nothing has failed.

| What you see | What it means | What to do |
| - | - | - |
| `requested` or `in_review` | The payout hasn't been sent yet. | Wait for `payout.updated`. |
| `processing` | The payout is on its way. `status_detail` gives the phase, such as `in_transit`. | Read `estimated_arrival`. |
| `delayed` is `true` | The payout is in transit and past its settlement window. | Read `estimated_arrival_end`, the end of the expected bank settlement window, and `trace_code`, the payment network reference, when one is set. |
| You want to stop it | The payout is `in_review`, or `processing` with nothing sent yet. | [Cancel the payout](https://docs.whop.com/api-reference/payouts/cancel-payout.md) while `cancelable` is `true`. The funds and fees return to the balance. A payout to a saved recipient's bank account is never cancelable. |
| Cancel returns `409` | The payout is still `requested`, its funds are being converted, or the provider can no longer stop it. The error `type` is `not_cancelable`. | For `requested`, try again once it reaches review. |
| Cancel returns `202` | The payout was already sent, and Whop asked the provider to stop it. | The payout reads `canceled` only if the provider confirms. |

## The payout failed or came back

| Status | What happened | What to do |
| - | - | - |
| `failed` | The balance couldn't be debited, so nothing was paid. | Read `failure.next_step`. |
| `denied` | Nothing was paid. | Read `failure.message` and `failure.next_step`. |
| `canceled` | You canceled it, or the payout provider failed it. Nothing was paid. | The funds, fees included, return to the balance. Read `failure` for a provider failure. |
| `reversed` | The payout settled, then the bank returned it. Whop sends `payout.reversed`. | Read `failure` for the reason. The funds return to the balance. |

After a failed payout, the payout method can read `broken`. [List the saved payout methods](https://docs.whop.com/api-reference/payouts/list-saved-payout-methods.md) with `status=broken` to find methods that need fixing.

When `failure.code` is `provider_daily_limit_reached`, `failure.limit` holds the limit the payout reached.

## A transfer failed

A transfer can be refused when you create it, or be created and fail later. A transfer that fails later has status `failed` with `failure_code` and `failure_reason`, and you get `transfer.failed`.

| Status | `code` or cause | Why | Fix |
| - | - | - | - |
| `400` | Amount below the minimum | The minimum is \$0.01 to your own subaccount and 1.00 in the transfer currency to anyone else. | Send a larger amount. |
| `400` | `transfer_unavailable` | Sending is temporarily restricted for a new business. | The message says how much you can send now and when to try again. |
| `400` | `transfer_balance_unverified` | Whop couldn't verify the funds available to transfer. | Retry with the same `idempotence_key`. |
| `400` | `transfer_destination_bank_deposit_only` | The recipient can only receive money by bank transfer. | [Send a payout](https://docs.whop.com/developer/platforms/manual-payouts.md) instead. |
| `400` | Missing field | `type`, `origin_id`, `destination_id`, or `amount` is missing or isn't valid. | Read the message. It names the field. |
| `403` | Missing permission | The key lacks `payout:transfer_funds`. | Add the permission to the key. |

The API also rejects a transfer with a `400` if the origin account isn't verified or the origin balance is too low. The account that sends funds must complete KYC. A recipient can receive a transfer before they verify, but must finish the [onboarding link](https://docs.whop.com/developer/platforms/enroll-subaccounts.md#finish-onboarding) before they withdraw.

Don't retry a failed transfer without reviewing the cause. A transfer with status `processing` isn't a failure. Most settle in a few seconds, and one held for review can take several hours.

## The recipient can't verify

[List the account's verifications](https://docs.whop.com/developer/verification/retrieve.md) and read `status`.

| What you see | Why | Fix |
| - | - | - |
| `status` stays `pending` | The recipient hasn't completed the hosted session. | Send them to `session_url` again. It expires 7 days after creation. |
| `status` is `not_started` | A profile exists but no session was started. | Call Create Verification to start one. |
| `status` is `rejected` | KYC was declined. | Call [Create Verification](https://docs.whop.com/api-reference/verifications/create-verification.md) again to start a new session. A `400` with `verification_denied_after_review` means Whop denied the account after review and it can't be restarted. |
| `400` with `address_country_sanctioned` | The address is in a [sanctioned country or region](https://docs.whop.com/trust-and-safety/trust-safety-overview/sanctioned-countries.md). | Whop can't support this recipient. |
| A document is rejected for the recipient's country | The `document_type` isn't accepted there, or Whop doesn't offer verification there. | Check the [country coverage](https://docs.whop.com/developer/verification/identity-documents.md#country-coverage). |
| A US recipient's payout account isn't created | `tax_identification_number` is missing. | Send it. It's required when `country` is `US`. |
| `400` with `approved_verification_update_unavailable` | This approved verification can't be changed by an update. | Start a new verification. |
| `403` on a verification request | The key lacks `identity:read` to read, or `identity:write` to write. | Add the permission to the key. |
| `404` `Account not found` | The `biz_` ID doesn't exist in this environment. An account you can't access returns `403`. | Check the ID and the environment. |

### A document was rejected

When you send documents through the API and the reviewer can't accept a photo, `status` returns to `action_required`. The rejected keys appear in `required_documents` as `pending_upload` with a `rejection_reason`. Send the same Create Verification request again with a better photo.

A missing, oversized, or unreadable file fails the whole request with an error that names the key. Files are `.jpeg`, `.png`, or `.pdf`, up to 5MB each. A selfie must be `.jpeg` or `.png`.

## Whop asked for more information

`status` is `action_required` and `requested_information` lists what Whop needs. This is a Request for Information (RFI).

| What you see | Why | Fix |
| - | - | - |
| Items in `requested_information` | Whop needs a document, a tax ID, or a business detail. | Collect each item and send it with `PATCH /api/v1/verifications/{id}`. |
| An item returns with `errors` | Whop rejected the answer. | Show `reason` to the recipient, fix the issue, and resubmit with the same item `id`. |
| An item returns with no `errors` | The rejection couldn't be attributed to one code. | Treat it as a generic rejection and ask for the item again. |
| `status` is `processing` | The answers are being checked. | Nothing to submit. |
| `status` is `manual_review` | Information already sent is under review. | Nothing to submit. It's usually done within 3 business days. |
| A payout fails with `next_step` `complete_verification` | The payout needs a verification step first. | Read the verification and answer what's open. |

The verification stays `action_required` until every item is answered. [Answer a verification request](https://docs.whop.com/developer/verification/rfis.md) shows how to answer each item. The [verification request reference](https://docs.whop.com/developer/verification/request-reference.md) lists every requirement and every document rejection code.

## The recipient can't add a payout method

| What you see | Why | Fix |
| - | - | - |
| `400` when saving a payout method | The request is invalid, or the account has no payout setup yet. | Have the recipient complete verification first. |
| `409` when saving a payout method | Payout setup is still being provisioned. | Try again shortly. |
| `403` when starting a PayPal login | The key lacks `payout:create_destination`. | Add the permission to the key. |
| `400` when starting a PayPal login | The supported payout method isn't PayPal, or PayPal payouts aren't available in the recipient's region. | Start a login only for a method whose `supports_paypal_login` is `true`. |
| `400` when saving a PayPal method | Whop refused the account, for example for a name mismatch. | Show the `message` to the holder as is. |
| The browser returns with `?error=paypal_login_canceled` | The holder backed out. | Offer to start again. |
| The browser returns with `?error=paypal_login_failed` | PayPal refused, the link was reused, or the exchange failed. | Start a new session. |
| The Withdraw element doesn't load | The access token is missing a permission or was minted for another account. | Grant `payout:withdraw_funds`, `payout:destination:read`, and `payout:create_destination`. See [Element errors](https://docs.whop.com/developer/troubleshooting.md#element-errors). |
| The embedded portal stops working after an hour | Access tokens expire after one hour by default. | Set a fresh token on the handle before it expires. |

## It works in the sandbox but not in production

Sandbox and production share nothing. API keys, webhooks, and subaccounts made in one don't exist in the other. Payouts aren't available in the sandbox, so the first payout you send is in production. [Go live with payouts](https://docs.whop.com/developer/payouts/go-live-with-payouts.md) lists what to recreate.

## Next steps

> [card] [Fix common integration errors](https://docs.whop.com/developer/troubleshooting.md)
>
> Authentication, permissions, rate limits, and webhook delivery.

> [card] [Answer a verification request](https://docs.whop.com/developer/verification/rfis.md)
>
> Read a request and answer each item.

> [card] [Add funds to your balance](https://docs.whop.com/developer/platforms/add-funds-to-your-balance.md)
>
> Deposit errors and how to reverse a deposit.

> [card] [Payouts API](https://docs.whop.com/api-reference/payouts/payout)
>
> Every field on the payout object.


## Related topics

- [Go Live with Payouts](https://docs.whop.com/developer/payouts/go-live-with-payouts.md)
- [Marketplace or Payouts Platform](https://docs.whop.com/developer/payouts/marketplace-or-payouts-platform.md)
- [Pay Contractors and Prize Winners](https://docs.whop.com/developer/payouts/pay-contractors-and-prize-winners.md)
