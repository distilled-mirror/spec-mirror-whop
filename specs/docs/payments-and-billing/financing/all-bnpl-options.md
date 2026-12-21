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

# Financing Options

> Compare the 13 buy now, pay later options you can offer at Whop checkout, such as Klarna and Afterpay.

Whop offers thirteen financing options: Afterpay (known as ClearPay in the UK), Splitit, Klarna, Sezzle, ZipPay, ClarityPay, PayPal, Scalapay, Tamara, SeQura, Kueski, Addi, and native card installments. These buy now, pay later options let your customers pay off their purchase over time while you receive the full payment at purchase. Sezzle is the exception: Sezzle orders settle on a 15-day basis.

> [card] Get paid upfront
>
> You receive full payment upfront. Financing partners handle customer
> repayment.

> [card] Global options, flexible criteria
>
> Access providers across regions with flexible qualification requirements.

> [card] Automatic at checkout
>
> Financing options appear automatically at checkout when the customer is
> eligible.

After Whop approves your business for financing, all eligible options automatically appear at checkout. Customers manage their payment schedules directly through the financing partner's portal.

## Financing overview

| Method | Countries | Maximum amount | Maximum term | Credit score |
| - | - | - | - | - |
| Zip Pay | USA | \$1.5k | 4 months | Around 460 |
| Afterpay / ClearPay | USA, UK, Australia | \$4k | 12 months | Around 600 |
| Klarna | USA, EU, UK, Canada, Australia | \$10k | 24 months | Around 600 |
| Sezzle | USA, Canada | \$2.5k | 24 months | Around 550 |
| Splitit | USA, UK | \$20k | 6 months | No credit score required |
| Scalapay | Italy, France, Spain, Portugal | €5k | 4 months | No credit score required |
| Alma | France, Belgium, Netherlands, Luxembourg, Italy, Spain, Portugal | €2k | 4 months | — |
| ClarityPay | US, Puerto Rico | \$30k | 36 months | Around 550–600 |
| PayPal | US, UK (Pay in 4 also in EU, AU) | \$10k (PayPal Credit) / \$1.5k (Pay in 4) | 48 months | Around 670 for PayPal Credit; soft check for Pay in 4 |
| Tamara | UAE, Saudi Arabia | AED 5k | 4 months | No credit score required |
| SeQura | Spain | €5k | 12 months | No credit score required |
| Kueski | Mexico | \$1.5k (\~MX\$26k) | — | — |
| Addi | Colombia | \$1.5k | — | — |
| Native card installments | Mexico, Colombia, Chile, Peru | Customer's card limit | 12 months | No additional check |

## What BNPL options does Whop offer?

Learn more about Whop's financing options below:

### 1. Afterpay / ClearPay

**Overview:** Afterpay (known as ClearPay in the UK) is a leading financing option for mid-ticket offers, designed for fast, low-friction checkout. It has strong brand-name recognition, high consumer trust, and wide adoption among US and UK customers.

* **Supported countries:** USA, UK, Australia
* **Maximum amount:** \$4,000 for US; £1,000 for UK; A\$2,000 for AU
* **Checkout link currency:** Must match the customer's region — USD for US, GBP for UK, AUD for AU
* **Maximum term length:** 12 months
* **Payment options:** Pay in 4 (four equal biweekly installments over six weeks, interest-free) or Pay Monthly (6 or 12-month financing with APRs from 6.99% to 35.99%)
* **Requirements:** Works with credit and debit cards
* **Approvals**: starting around 600 credit score

### 2. Splitit

**Overview:** Splitit is a buy now, pay later option for higher-priced plans and international customers. It doesn't require a customer credit check. Unlike most BNPL options, Splitit uses a customer's existing credit card and available credit limit to divide purchases into monthly installments. Splitit doesn't require another application or external credit check. Buyers can use monthly, interest-free installments as long as they have available credit on their card.

* **Business location:** USA or UK only. Your default payout account must be in one of these countries to offer Splitit.
* **Supported countries:** Australia, Canada, every European Union member state, Hong Kong, Norway, Switzerland, UK, and USA. Checkout only offers Splitit when the billing address is in one of these countries.
* **Maximum amount:** \$20,000 (up to \$40,000 with approval)
* **Maximum term length:** 6 months (up to 12 months with approval)
* **Requirements:** Customers need an existing personal credit card (Visa, Mastercard, Amex, or Discover) with enough available credit. Debit cards and business credit cards aren't accepted.
* **Approvals:** No credit score requirement – based off existing lines of credit on cards
* **Funding terms:** 0% interest and no fees for buyers

> [!NOTE]
>
> Splitit places a temporary hold on the full purchase amount on the customer's
> card. The hold falls off within 3–5 business days.

### 3. Klarna

**Overview:** Klarna is a global buy now, pay later provider offering flexible payment options, including Pay in 4, Pay in 30 days, and long-term financing for larger purchases. It has strong brand recognition and can support both US- and EU-based customers.

* **Supported countries:** USA, EU, UK, CA, AU
* **Maximum amount:** \$10,000 for USA (see international limits in table below)
* **Maximum term length:** 24 months
* **Approvals**: starting around 600 credit score

Klarna appears at checkout as two options:

* **Klarna Pay Over Time**: available in every country in the table below.
* **Klarna Pay Later**: customers pay in 30 days. Available for one-time payments in Austria, Finland, Germany, Greece, the Netherlands, Norway, Sweden, and the UK, with the same limits as Klarna Pay Over Time. If you choose a checkout link's payment methods yourself, add Klarna Pay Later to offer it.

| Country | Minimum amount | Maximum amount |
| - | - | - |
| Austria | €25,00 | €10.000,00 |
| Czechia | 25,00 Kč | 25.000,00 Kč |
| Finland | €25,00 | €5.000,00 |
| France | €1,00 | €1.500,00 |
| Germany | €25,00 | €10.000,00 |
| Greece | €1,00 | €1.000,00 |
| Ireland | €1.00 | €1,500.00 |
| Italy | €1,00 | €4.500,00 |
| Netherlands | €35,00 | €4.000,00 |
| Norway | kr 0,00 | kr 150.000,00 |
| Portugal | €1,00 | €1.000,00 |
| Spain | €1,00 | €1.500,00 |
| Sweden | 250,00 kr | 150.000,00 kr |
| Canada | C\$1.00 | C\$1,500.00 |
| Australia | A\$1.00 | A\$1,500.00 |
| United Kingdom | £1.00 | £2,000.00 |
| United States | \$0.50 | \$10,000.00 |

### 4. Sezzle

**Overview:** Sezzle is a buy now, pay later platform that gives customers flexible ways to pay. Options include Pay in 2, Pay in 4 interest-free installments, and longer-term monthly financing for larger purchases.

* **Supported countries:** USA/CA
* **Maximum amount:** \$2,500
* **Maximum term length:** 24 months
* **Approvals**: starting around 550 credit score
* **Funding terms**: No recourse for defaulted plans, zero-interest options available
* **Settlement**: Funds from Sezzle orders settle on a 15-day basis before they're available in your balance

### 5. ZipPay

**Overview:** ZipPay is an ideal buy now pay later option for shorter plans and lower-priced offers. Zip's most popular product lets shoppers split purchases into 4 installments over 6 weeks, with payments charged every two weeks.

* **Supported countries:** USA
* **Maximum amount:** \$1,500
* **Checkout link currency:** USD
* **Maximum term length:** 4 months
* **Requirements:** Works with credit and debit cards
* **Approvals**: starting around 460 credit score

### 6. ClarityPay

**Overview:** ClarityPay is a financing provider designed for higher-ticket purchases, giving customers the ability to spread payments over longer monthly terms while merchants receive the full payment upfront. ClarityPay offers three financing products: Gold, Standard, and No Interest. New ClarityPay accounts start on Gold.

To enable ClarityPay on your checkout, [contact Whop Support](https://whop.com/support).

**ClarityPay Gold** — approves more customers than Standard and No Interest:

* **Supported countries:** USA and Puerto Rico
* **Minimum amount:** \$500
* **Maximum amount:** \$30,000
* **Fee:** 25% per successful transaction

**ClarityPay Standard** — term-based repayment financing:

* **Supported countries:** USA and Puerto Rico
* **Minimum amount:** \$500
* **Maximum amount:** \$30,000
* **Maximum term length:** 36 months
* **Approvals**: starting around 600 credit score
* **Funding terms:** Customer interest ranges from 10%–30% based on qualification. No recourse for merchants.

**ClarityPay No Interest** — 0% interest financing:

* **Supported countries:** USA and Puerto Rico
* **Minimum amount:** \$500
* **Maximum amount:** \$30,000
* **Maximum term length:** 18 months
* **Approvals**: starting around 550 credit score
* **Funding terms:** No interest charged to the buyer. No recourse for merchants.

> [!NOTE]
>
> ClarityPay payments can show as **pending** on your dashboard after the
> customer is approved. The payment shifts to **succeeded** the following day.

### 7. Scalapay

**Overview:** Scalapay is a popular European buy now, pay later option that lets customers split purchases into either 3 or 4 installments with 0% interest. Customers can pay with credit, debit, or prepaid cards.

To enable Scalapay on your checkout, [contact Whop Support](https://whop.com/support).

* **Supported countries:** Italy, France, Spain, Portugal
* **Maximum amount:** €5,000
* **Checkout link currency:** Euros only
* **Maximum term length:** 4 months
* **Funding terms:** Merchants receive the full payment upfront. Customers pay no additional fees.

### 8. Tamara

**Overview:** Tamara is a leading Sharia-compliant buy now, pay later (BNPL) service across the GCC region. It lets customers split purchases into interest-free installments (2, 3, or 4+ payments) with no hidden fees or late fees.

To enable Tamara on your checkout, [contact Whop Support](https://whop.com/support).

* **Supported countries:** UAE, Saudi Arabia
* **Maximum amount:** AED 5,000
* **Checkout link currency:** AED only
* **Maximum term length:** 4 months
* **Payment options:** Pay in 3 or Pay in 4 — equal monthly installments, interest-free
* **Requirements:** Works with credit and debit cards
* **Funding terms:** Merchants receive the full payment upfront. Customers pay no additional fees.

### 9. SeQura

**Overview:** SeQura is a European BNPL provider focused on installment payments for online education offers, such as courses, electronic books, and digital materials. It lets Spanish customers split purchases into 3, 6, 9, or 12 monthly installments at checkout.

To enable SeQura on your checkout, [contact Whop Support](https://whop.com/support).

* **Supported countries:** Spain (Italy, France, Portugal, Mexico & Colombia coming soon)
* **Maximum amount:** €5,000
* **Maximum term length:** 12 months
* **Funding terms:** 88% after 14 days, 12% after 12 months (varies depending on customer and merchant risk profile)

### 10. PayPal

**Overview:** PayPal offers two financing options at checkout: Pay in 4 for smaller purchases and PayPal Credit for larger purchases with longer monthly terms. Both work with credit and debit cards.

**Pay in 4** — short-term, interest-free installments:

* **Supported countries:** USA, UK, France, Germany, Italy, Spain, Australia
* **Amount range:** \$30 – \$1,500
* **Payment options:** 4 equal interest-free payments every two weeks (6 weeks total)
* **Approvals:** No traditional credit score check — a soft-pull, transaction-based underwriting decision

**PayPal Credit** — longer-term monthly financing:

* **Supported countries:** USA, UK
* **Amount range:** \$49 – \$10,000
* **Payment options:** Monthly plans from 3–48 months, subject to approval, with potential interest
* **Approvals:** A credit score of 670+ gives strong approval odds. The 620–669 range often still qualifies, usually for a smaller starting line. Approval odds drop off significantly below the mid-600s.

> [!NOTE]
>
> Checking prequalification for PayPal Credit is a soft inquiry and doesn't
> affect the customer's credit score. Submitting a final, full application is a
> hard inquiry and can lower their score by a few points.

### 11. Kueski

**Overview:** Kueski is a leading buy now, pay later provider in Mexico that lets customers split purchases into installments.

* **Supported countries:** Mexico
* **Maximum amount:** \$1,500 (about MX\$26,000)
* **Checkout link currency:** MXN only

### 12. Addi

**Overview:** Addi is a buy now, pay later provider in Colombia that lets customers finance purchases at checkout.

* **Supported countries:** Colombia
* **Maximum amount:** \$1,500
* **Checkout link currency:** COP only

### 13. Native card installments

**Overview:** Customers in select Latin American countries can split purchases into installments directly through their credit card at checkout, with no separate financing application.

* **Supported countries:** Mexico, Colombia, Chile, Peru
* **Terms:** 3, 6, or 12 months
* **Checkout link currency:** MXN, COP, CLP, or PEN

## Related resources

> [card] [Apply for financing](https://docs.whop.com/payments-and-billing/financing/apply.md)
>
> See eligibility requirements and how to apply to access financing options.


## Related topics

- [Financing](https://docs.whop.com/payments/financing.md)
- [Apply for Financing](https://docs.whop.com/payments-and-billing/financing/apply.md)
- [Adaptive Pricing](https://docs.whop.com/payments-and-billing/fees/adaptive-pricing.md)
