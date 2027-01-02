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

# Local Payment Methods

> Check which local payment methods your customers can use and what your account needs to accept bank transfers, iDEAL, and crypto.

Whop shows eligible local payment methods at checkout based on the customer's region, your account setup, and what you sell.

> [card] Account eligibility
>
> Some methods, including bank wires, require a verified account.

> [card] Customer location
>
> Customers see the most popular payment methods in their region.

> [card] Configure per link
>
> Choose which local payment methods to show or hide when you set up each checkout link.

## Which local payment methods display at checkout?

Local payment methods will automatically appear at checkout if:

* Customer is in **eligible geography** (based on IP address)
* The checkout link is in an **eligible currency**
* The price is within the **minimum and maximum amount** the local payment method supports
* The local payment method supports the **pricing type** (i.e. one-time payment vs subscription)
* The merchant hasn't disabled the payment method when configuring the link
* **Your account can use the payment method**. Methods that list Whop approval or financing approval under **Additional requirements** appear only after Whop turns them on.

The customer's geography, not the merchant's, determines the available local payment methods.
For example, a customer in the Netherlands will see iDEAL – even if the
merchant operates from the US. A customer in the US may see ACH or Cash App.

> [!TIP]
>
> If a local payment method doesn't appear, make sure the link uses an eligible
> currency and the customer is in an eligible region. Ask the customer to turn
> off any VPN. iDEAL also appears only in the checkout opened from your store
> or product page. It doesn't appear on direct checkout links or in embedded checkouts.

## Local payment method overview

Fees apply to each successful payment. Whop sets fixed fees in USD and charges them in the payment's currency at the current exchange rate. Where a row lists an FX fee, it applies when the payment settles in a different currency from your payout currency.

### What your account needs

Every local payment method needs [Whop Payments](https://docs.whop.com/manage-your-business/manage-payouts/set-up-payouts.md) set up on your account. The **Additional requirements** column in each table lists anything more a method needs:

* **Payout account:** Set up a [payout account](https://docs.whop.com/manage-your-business/manage-payouts/set-up-payouts.md) before the method can appear. A locked payout account blocks the method, even after identity verification.
* **Whop approval:** Whop turns the method on for your account. Buy now, pay later methods need [financing approval](https://docs.whop.com/payments-and-billing/financing/all-bnpl-options.md).
* \*\*$1,000 in earnings:** SEPA Debit appears once your account has earned $1,000 on Whop.
* **None:** Whop Payments is enough.

### How to read the tables

* **Country and Currency:** The buyer's country and the currencies the method takes. With [adaptive pricing](https://docs.whop.com/payments-and-billing/fees/adaptive-pricing.md) on, Whop can convert a paid plan's price into the buyer's local currency at checkout. A USD plan can then use a method that only takes EUR or BRL. Without adaptive pricing, the plan's own currency must be one the method takes.
* **Supports:** **One-time** pays for a one-time purchase. **Saved** lets the customer save the method and pay with it again later. **Recurring** renews a subscription without the customer present.
* **Settlement time:** How long after a successful payment the funds reach your Whop balance. Your normal [payout timing](https://docs.whop.com/manage-your-business/manage-payouts/set-up-payouts.md) applies after that. Business days skip weekends and bank holidays. Calendar days include them. **Days** are calendar days. **Bus. days** are business days. A payout hold on your account can add calendar days.
* **Refunds:** **Yes** means you can refund all or part of a payment. **No** means you can't refund the method.
* **Disputes:** **Yes** means the customer can dispute the payment with their bank or the provider. **No** means the payment method has no dispute process.
* **Payment window:** How long the payment code or instructions stay valid. **Instant** means the customer approves in their app or bank during checkout.

### Bank transfers and debits

[Set up payouts](https://docs.whop.com/manage-your-business/manage-payouts/set-up-payouts.md) and verify your identity if prompted. Eligible accounts can accept US and international bank wires for one-time purchases in USD. Wires aren't available for items with limited stock, waitlists, or limited-use promo codes.

In the API, use `bank_wire` for US buyers and `international_bank_wire` for buyers outside the US. You can [enable both on one checkout link](https://docs.whop.com/api-reference/checkout-configurations/checkout-configuration#accept-us-and-international-bank-wires).

| Method | Country | Currency | Amounts | Fee | Supports | Settlement time | Payment window | Refunds | Disputes | Additional requirements |
| - | - | - | - | - | - | - | - | - | - | - |
| **US Bank Transfer (ACH)** | US | USD | USD 0.50–1M | 1.5% (capped at \$5) | One-time, saved, recurring | After the debit clears | Instant | Yes ¹ | Yes ² | None |
| **Bank wire** | US | USD | USD 1–1M | 0.8% (capped at \$5) | One-time | On arrival | 4 days | No | No | None |
| **International bank wire** | All except US | USD | USD 1–1M | 0.8% (capped at \$5) | One-time | On arrival | 9 days | No | No | None |
| **EU bank transfers** | All countries | EUR | EUR 5–1M | 1% (capped at €5) + \$0.30 | One-time | 2 bus. days | 2 days | Yes ³ | No | None |
| **UK bank transfer** | UK | GBP | GBP 5–1M | 1% (capped at £5) + \$0.30 | One-time | 2 bus. days | 2 days | Yes | No | None |
| **Australian bank transfer** | AU | AUD | AUD 5–1M | 1% (capped at A$5) + $0.30 | One-time | 2 bus. days | 2 days | Yes | No | None |
| **SEPA Debit** | EU | EUR | EUR 0.50–100k | 1% + \$0.30 | One-time, saved, recurring | 2 bus. days | Instant | Yes | Yes ⁴ | \$1,000 in earnings |
| **Canadian bank debit (EFT)** | CA | CAD | CAD 5–1M | 1% (capped at C$5) + $0.30 | One-time | 2 bus. days | Instant | Yes | Yes | None |
| **iDEAL** | EU | EUR | EUR 0–1M | 1.5% + \$0.80 | One-time | 2 bus. days | Instant | Yes | Yes | None |
| **Bancontact** | EU | EUR | EUR 0.50–1M | 2.7% + \$0.30 | One-time | 2 bus. days | Instant | Yes | Yes | None |
| **PayTo** | AU | AUD | AUD 5–10M | 2.9% + \$0.30 | One-time | Same bus. day | 5 days | Yes | No | Payout account |
| **Pix** | BR | BRL | BRL 1–1M | 2.7% + \$0.30 | One-time | 2 days | 5 days | Yes | Yes | Payout account |
| **Pix Automático** | BR | BRL | BRL 1–100M | 3.9% + \$0.30 | Saved, recurring | 2 days | Timed QR | Yes | Yes | Payout account ⁵ |
| **SPEI** | MX | MXN | MXN 1–100M | 2.9% + \$0.30 | One-time | 7 days | 5 days | Yes | Yes | Payout account |
| **PSE** | CO | COP | COP 1,600–100M | 2.9% + \$0.30 | One-time | 4 days | Instant | Yes | Yes | Payout account |
| **Bancolombia** | CO | COP | COP 100–100M | 2.9% + \$0.30 | One-time | 4 days | Instant | Yes | Yes | Payout account |
| **Bre-B** | CO | COP | COP 100–100M | 2.9% + \$0.30 | One-time | 4 days | 10 minutes | Yes | Yes | Payout account |
| **Webpay** | CL | CLP | CLP 1–100M | 4.9% + \$0.30 | One-time | 7 days | Instant | Yes | Yes | Payout account |
| **Nigerian bank transfer** | NG | NGN | NGN 51–100M | 3.9% + \$0.30 | One-time | 7 days | 5 days | Yes | Yes | Payout account |

* ¹ ACH refunds come from your balance and often take 5–10 business days to reach the customer.
* ² ACH disputes cover only unauthorized, early, or wrong-amount debits, and you can't appeal them.
* ³ EU bank transfer refunds need the customer's bank details.
* ⁴ SEPA Debit customers can get a refund within 8 weeks, or within 13 months for an unauthorized debit.
* ⁵ Pix Automático works only for weekly, monthly, quarterly, semiannual, or annual plans that share one billing period.

### Wallets and apps

| Method | Country | Currency | Amounts | Fee | Supports | Settlement time | Payment window | Refunds | Disputes | Additional requirements |
| - | - | - | - | - | - | - | - | - | - | - |
| **PayPal** | Global | 10 currencies ¹ | No limit | 2.9% + \$0.30 | One-time, saved, recurring | 2 days | Instant | Yes | Yes | Whop approval |
| **Cash App** | US | USD | USD 0.50–1M | 2.7% + \$0.30 | One-time, saved, recurring | 2 bus. days | Instant | Yes | Yes | Turn on in settings |
| **Klarna Pay Now** | AT, BE, CH, DE, FI, NL, SE | EUR, SEK, CHF | EUR 1–10k ² | 2.7% + \$0.30 | One-time | 2 bus. days | Instant | Yes | Yes | Whop approval |
| **MobilePay** | DK, FI, GL, FO | DKK, EUR | DKK 0.50–40k ³ | 2.7% + \$0.30 | One-time | 2 bus. days | Instant | Yes | Yes | None |
| **UPI** | IN | INR | INR 1–100k | 2.9% + \$0.30 | One-time | 17 days | Instant | Yes | Yes | Payout account |
| **AlipayHK** | HK | HKD, USD, EUR, AUD | HKD 0.10+ ⁴ | 3.9% + \$0.30 | One-time | 1 bus. day | Instant | Yes | Yes | None |
| **WeChat Pay** | CN, HK | CNY, GBP | CNY 0.01–300k ⁵ | 3.9% + \$0.30 | One-time | 1 bus. day | 2 hours | Yes | No | None |
| **GCash** | PH | PHP | PHP 1–100M | 3.9% + \$0.30 | One-time | 7 days | Instant | Yes | Yes | Payout account |
| **GrabPay** | SG, MY | SGD, MYR | SGD 0.01–5k ⁶ | 3.9% + \$0.30 | One-time | 3 bus. days (SG), 10 days (MY) | Instant | Yes | Yes ⁷ | Payout account (MY) |
| **ShopeePay** | MY | MYR | MYR 5+ | 3.9% + \$0.30 | One-time | 10 days | Instant | Yes | Yes | Payout account |
| **Touch 'n Go** | MY | MYR | MYR 0.01–1k | 2.9% + \$0.30 + 2.5% FX | One-time | 2 bus. days | Instant | Yes | Yes | None |
| **DuitNow QR** | MY | MYR | MYR 5+ | 3.9% + \$0.30 | One-time | 10 days | Instant | Yes | Yes | Payout account |
| **Nequi** | CO | COP | COP 100–999M | 2.9% + \$0.30 | One-time | 4 days | 5 days | Yes | Yes | Payout account |
| **Mercado Pago** | CL | CLP | CLP 1–100M | 4.9% + \$0.30 | One-time | 7 days | Instant | Yes | Yes | Payout account |
| **MODO** | AR | ARS | ARS 1–100M | 2.9% + \$0.30 + 2% FX | One-time | 7 days | Timed QR | Yes | Yes | Payout account |
| **Yape** | PE | PEN | PEN 1–100M | 3.9% + \$0.30 | One-time | 7 days | Instant | Yes | Yes | Payout account |
| **OPay** | NG | NGN | NGN 51+ | 3.9% + \$0.30 | One-time | 7 days | Instant | Yes | Yes | Payout account |
| **M-Pesa** | KE | KES | KES 51–100M | 3.9% + \$2.00 | One-time | 2 days | Instant | Yes | Yes | Payout account |

* ¹ PayPal takes USD, EUR, GBP, AUD, CAD, CHF, SEK, DKK, NOK, and NZD.
* ² Klarna Pay Now also takes SEK 10–150k and CHF 1–10k.
* ³ MobilePay also takes EUR 0.50–5k in Denmark and Finland.
* ⁴ AlipayHK also takes USD, EUR, and AUD from 0.10.
* ⁵ WeChat Pay also takes GBP 0.01+.
* ⁶ GrabPay takes MYR 5+ in Malaysia.
* ⁷ Customers in Singapore can't dispute GrabPay payments.

### Cash and vouchers

| Method | Country | Currency | Amounts | Fee | Supports | Settlement time | Payment window | Refunds | Disputes | Additional requirements |
| - | - | - | - | - | - | - | - | - | - | - |
| **OXXO** | MX | MXN | MXN 1–10k | 4.9% + \$0.30 | One-time | 7 days | 12 days | Yes | Yes | Payout account |
| **Boleto** | BR | BRL | BRL 1–100M | 3.9% + \$0.30 | One-time | 4 days | 5 days | Yes | Yes | Payout account |
| **Efecty** | CO | COP | COP 1,000–100M | 2.9% + \$0.30 | One-time | 4 days | 5 days | Yes | Yes | Payout account |
| **Rapipago** | AR | ARS | ARS 10–100M | 2.9% + \$0.30 + 2% FX | One-time | 7 days | 5 days | Yes | Yes | Payout account |
| **Sencillito** | CL | CLP | CLP 1–100M | 3.9% + \$0.30 | One-time | 7 days | 5 days | Yes | Yes | Payout account |
| **Servipag** | CL | CLP | CLP 1–100M | 3.9% + \$3.00 | One-time | 7 days | 6 days | Yes | Yes | Payout account |

### Crypto

| Method | Country | Currency | Amounts | Fee | Supports | Settlement time | Payment window | Refunds | Disputes | Additional requirements |
| - | - | - | - | - | - | - | - | - | - | - |
| **Crypto** | Global | Any currency | USD 0.50–1M | 1.5% | One-time | 2 days | Instant | Yes ¹ | No | None |

* ¹ You can only refund non-USD crypto payments in full, and customers can't dispute on-chain payments.

### Installments and buy now, pay later

Buy now, pay later methods have no fixed fee unless the table lists one. See [Financing](https://docs.whop.com/payments-and-billing/financing/all-bnpl-options.md) for how each provider works.

| Method | Country | Currency | Amounts | Fee | Supports | Settlement time | Payment window | Refunds | Disputes | Additional requirements |
| - | - | - | - | - | - | - | - | - | - | - |
| **Klarna Pay Over Time** | 17 countries ¹ | 8 currencies ² | Varies by country | 15% | One-time | 2 bus. days | Instant | Yes | Yes | Financing approval ³ |
| **Klarna Pay Later** | UK, AT, DE, FI, GR, NL, NO, SE | EUR, GBP, SEK, NOK | Varies by country | 15% | One-time | 2 bus. days | Instant | Yes | Yes | Financing approval |
| **Afterpay / Clearpay** | US, UK, AU | USD, GBP, AUD | USD 1–4k ⁴ | 15% | One-time | 2 bus. days | Instant | Yes | Yes | Financing approval |
| **Zip** | US | USD | USD 35–1.5k | 15% | One-time | 2 bus. days | Instant | Yes | Yes | Financing approval |
| **Sezzle** | Global | USD | USD 0–2.5k | 15% | One-time | 15 days | Instant | Yes | Yes | Financing approval |
| **ClarityPay** | US, PR | USD | USD 500–30k | 15–25% ⁵ | One-time | 2 bus. days | Instant | Yes | Yes | Financing approval |
| **Splitit** | US, UK | USD, GBP | Varies by country | 15% | One-time | 4 days | Instant | Yes | Yes | Financing approval |
| **SeQura** | ES | EUR | EUR 50–5k | 3% | One-time | 14 days | Instant | Yes | Yes | Financing approval |
| **Oney (Pay in 3, Pay in 4)** | FR | EUR | EUR 100–3k | 15% + \$0.30 | One-time | 2 bus. days | Instant | Yes | No | Financing approval |
| **Alma (Pay in 3, Pay in 4)** | FR, BE, NL, LU, IT, ES, PT ⁶ | EUR | EUR 50–2k | 15% | One-time | 2 bus. days | Instant | Yes | No | Financing approval |
| **Tabby** | AE | AED | AED 2–20k | 15% | One-time | 3 bus. days | Instant | Yes | Yes | Financing approval |
| **Tamara** | SA, AE | SAR, AED | SAR 1–5k ⁷ | 15% | One-time | 2 bus. days | Instant | Yes | Yes | Financing approval |
| **Addi** | CO | COP | COP 100–100M | 15% + \$0.30 | One-time | 7 days | Instant | Yes | No | Financing approval, payout account |
| **Kueski Pay** | MX | MXN | MXN 60–100M | 15% + \$0.30 | One-time | 7 days | Instant | Yes | Yes | Financing approval, payout account |
| **Card installments (3, 6, or 12 months)** | MX, PE, CO, CL | MXN, PEN, COP, CLP | Varies by term | 2.9% + $0.30 (4.9% + $0.30 in Peru) | One-time | 2–7 bus. days | Instant | Yes | Yes | Payout account |

* ¹ Klarna Pay Over Time covers the US, CA, AU, UK, AT, CZ, DE, ES, FI, FR, GR, IE, IT, NL, NO, PT, and SE.
* ² Klarna Pay Over Time takes USD, EUR, GBP, CAD, AUD, SEK, NOK, and CZK.
* ³ Klarna Pay Over Time in USD also needs Klarna enabled on your Whop Payments account.
* ⁴ Afterpay also takes GBP 1–1k and AUD 1–2k.
* ⁵ ClarityPay charges 15% on standard plans, 20% on no-interest plans, and 25% on ClarityPay Gold.
* ⁶ Alma Pay in 4 isn't available in Belgium.
* ⁷ Tamara also takes AED 1–5k.

## Related resources

> [card] [Fees](https://docs.whop.com/payments-and-billing/fees/fees.md)
>
> See full fee details for cards and local payment methods.

> [card] [Regional fees](https://docs.whop.com/payments-and-billing/fees/regional-fees.md)
>
> See card and local payment method rates by country.


## Related topics

- [Regional Fees](https://docs.whop.com/payments-and-billing/fees/regional-fees.md)
- [Adaptive Pricing](https://docs.whop.com/payments-and-billing/fees/adaptive-pricing.md)
- [Whop Pricing and Fees](https://docs.whop.com/payments-and-billing/fees/fees.md)
