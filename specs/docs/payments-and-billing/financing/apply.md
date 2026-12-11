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

# Apply for Financing

> See who is eligible and how to apply to offer buy now pay later payment options at checkout.

Give your customers the flexibility to split their purchases into monthly installments while you get paid upfront. After approval, Whop automatically adds financing options to your checkout pages.

## Available financing options

Whop partners with ten financing providers. Depending on your business, you may qualify for one or more of these options:

![Financing breakdown: overview of ten financing methods with supported countries, maximum amounts, term lengths, and credit score requirements](https://mintcdn.com/whop/S1oxqqJoMYwX-Rh_/images/payments-and-billing/financing-breakdown.png?fit=max\&auto=format\&n=S1oxqqJoMYwX-Rh_\&q=85\&s=0f8a664f1c39aad50d75eed77475123b)

## How to apply for financing

Apply for financing on your Whop dashboard. Use the **Financing and other payment methods** tab on the **Payouts** page. You can also apply while creating a checkout link on the [Checkout links page](https://whop.com/dashboard/links/checkout/).

1. Select **+ Create checkout link**
2. Select **One-time** as your pricing type
3. Under **Payment methods**, select **Apply for financing**
4. Complete the application form

Whop will send an email, direct message, and Payouts page notification if it can't accept your application or needs more information.

After Whop approves your financing access, it will notify you by email, direct message, and on your Payouts page.

Once accepted, all active financing options will automatically appear at customer checkout. On the [Checkout links page](https://whop.com/dashboard/links/checkout/), you can choose the financing options for each link.

## Eligibility requirements

To qualify for financing options, your business must meet these requirements:

### 1. Basic setup requirements

* Your **Whop Payments account** must be fully set up and verified
  * Go to **[Balance](https://whop.com/dashboard/balance/)** in your dashboard to complete setup
* **Complete your store page**
  * Whop needs to understand what you're selling and how you fulfill orders

### 2. Business requirements

* **Eligible categories**: Financing companies **can't** support gambling, sports betting, trading signals (pure education may be acceptable), credit offers, or adult content
* **Low dispute rate**: Keep your dispute rate below 2% over 90 days
  * New Whop businesses must submit 90 days of statements from their previous **payment processor**. Submit processing statements, not bank statements. They must show total transactions and disputes.
* **Processing volume**: At least \$30,000 processed from 10+ different customers in the last 90 days

> [!TIP]
>
> Note - if your business is in an ineligible category or has an excessive
> dispute rate, Whop shows a message that you are ineligible to apply for
> financing.

## How it works for customers

When you enable financing:

1. Financing options appear automatically on your checkout page
2. Customers choose their preferred provider (e.g. Klarna, Afterpay)
3. Whop sends customers to the financing provider for instant approval
4. They complete their purchase through the financing platform

You can control which financing options appear on each of your checkout links through your pricing settings.

> [!TIP]
>
> You still receive the full payment amount (minus standard fees) while the
> provider handles customer repayment. Sezzle is the exception: funds from
> Sezzle orders settle on a 15-day basis before they're available in your
> balance.

## Keep your financing access

Whop's priority is to make sure you keep your financing access for the long term. Whop has the following features to help you keep your dispute rates low and keep financing active on your account:

**Dispute rate monitoring**

* View dispute rates for each financing partner on your **Health report** (in the **Payouts** section)
* Alerts sent via email and Whop DM when dispute rates hit warning levels:
  * Klarna: warning at 0.5% dispute rate on Klarna transactions
  * All others: warning 1% dispute rate on any other BNPL option

> [!TIP]
>
> When you receive an alert, take extra precautions to prevent further disputes.
> Set clear return policies, refund angry customers, and make sure your
> customers know where to go to resolve issues so they don't dispute directly
> with the bank.

**Splitit minimum balance (Splitit only)**

* Whop holds 15% of every Splitit transaction in your balance for 180 days
* This shows Splitit that you can cover any potential disputes
* Track your Splitit balance and release dates on your [**Balance**](https://whop.com/dashboard/balance/) page

### **Dispute rate limits**

Stay under these thresholds to keep your financing access:

* **Klarna:** Under 1% dispute rate
* **All other providers:** Under 2% dispute rate

Whop automatically revokes financing access if your financed transactions hit these dispute rate thresholds. Whop will email you about the lost access.

## Troubleshooting

If financing isn't showing on your checkout links after approval, check these common issues:

### 1. Check the maximum product price for the BNPL option

Each financing provider has different maximums, which can depend on customer geographies and risk profiles. Read the [Financing options](https://docs.whop.com/payments-and-billing/financing/all-bnpl-options.md) article for a full overview of each BNPL maximum.

### 2. Check pricing structure

Financing only works with one-time payments, not subscriptions.

### 3. Location restrictions

Each financing provider supports certain geographies based on the customer's location. If you send a checkout link to a customer in an unsupported geography, the BNPL option won't appear at checkout.

### 4. Currency requirements

Make sure your checkout link uses a supported currency. For example, a link must use British pounds to show ClearPay to a UK-based customer.

### 5. Accepted product categories

Whop's financing providers (Splitit, Klarna, Sezzle, Afterpay, and Zip Pay) don't support certain product or service categories. A business in one of these categories can't use financing on Whop.

* **Adult, Gambling & Dating:** Adult entertainment or pornography, escort services, gambling, gaming, raffles, lotteries, dating, or matchmaking services.
* **Financial Services & High-Risk Lending:** This category includes banks, credit unions, mortgage lenders, non-bank finance companies, factoring, and purchase order financing. It also includes money services businesses, payroll companies, securities or commodities dealers or brokers, and investment opportunities or advice. Collection agencies, debt buyers, credit repair, debt relief, identity theft protection, and bail bonds also belong to this category.
* **Regulated & Prohibited Products:** Firearms, guns, ammunition sales or manufacturing, drug paraphernalia, dispensaries, medical marijuana, nutraceuticals, unverified health or weight loss products, precious metals, and counterfeit goods.
* **Marketing & Telemarketing:** Telemarketing companies (fax blasting, email spamming, and prize-with-purchase schemes), negative response marketing, search engine optimization services, call centers, and answering services.
* **Subscription & Service-Based Restrictions:** Discount travel clubs or subscriptions, magazine subscriptions, video rental services, timeshares, and fractional ownership. This category also includes real estate brokers, agencies, consultants, lessors, property managers, and contracted management services.
* **Miscellaneous High-Risk Businesses:** Government, nonprofit, charitable, or religious organizations. This category includes social networking sites, sports forecasting, flea markets, fortune telling, astrology, horoscopes, mining, farming, energy generation or distribution, and logistics and freight forwarding. It also includes liquidation companies, manufactured or mobile home dealers, massage services, future service liability beyond one year, and products or services with unreasonable guarantees or claims.

If you're unsure whether your product or service is eligible for financing, please contact Whop support before applying for financing.

### 6. Dispute rate too high

Make sure you haven't exceeded a 2% dispute rate across transactions for the BNPL option (1% for Klarna). If you exceed the acceptable rate, Whop automatically removes that option from checkout. Whop will notify you by email and direct message.


## Related topics

- [Financing](https://docs.whop.com/payments/financing.md)
- [Financing Options](https://docs.whop.com/payments-and-billing/financing/all-bnpl-options.md)
- [Coaches](https://docs.whop.com/supported-business-models/coaches.md)
