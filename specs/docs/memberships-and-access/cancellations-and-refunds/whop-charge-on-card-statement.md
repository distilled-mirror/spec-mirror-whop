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

# WHOP* Charge on Your Card Statement

> A WHOP* or WHOP.COM charge is a purchase from a business that sells on Whop. Find the order, contact the seller, cancel, or request a refund.

A charge that reads **WHOP\*** followed by a name (for example **WHOP\*ACME**) or **WHOP.COM** is a purchase from a business that sells through Whop. To see what it was for, log in at whop.com with the email you used at checkout and open your [Orders](https://whop.com/@me/settings/orders/).

## How the charge appears

* **WHOP\*** plus a name: most charges show the name of the business you bought from, shortened to fit your statement.
* **WHOP.COM**: shown when Whop can't put the business name on your statement.
* **The business name alone**, or **WHOP** and the name without the asterisk: some businesses and some American Express cards use this shorter form.
* **WHOP\*TEMPORARY**, or a name followed by **TEMP**: a temporary authorization to check your card, not a completed purchase.

## What to do about the charge

**1. Find the order**

Select your profile photo > [Orders](https://whop.com/@me/settings/orders/) and match the date and amount. If it's not there, search your inbox for an **Order Confirmation** email and follow [How to find your purchase](https://docs.whop.com/memberships-and-access/accessing-your-purchase/how-to-find-your-purchase.md).

**2. Contact the seller**

Message the business from the order. See [Contact a merchant](https://docs.whop.com/memberships-and-access/cancellations-and-refunds/contact-a-merchant.md).

**3. Stop future charges**

If it's a subscription, [cancel it](https://docs.whop.com/memberships-and-access/cancellations-and-refunds/cancel-a-subscription.md) so you aren't charged again.

**4. Request a refund**

Open a case in the Resolution Center: [Request a refund](https://docs.whop.com/memberships-and-access/cancellations-and-refunds/request-a-refund.md).

> [!NOTE]
>
> If you don't recognize the purchase and can't find it under any of your email addresses, contact [Whop support](https://docs.whop.com/get-help/whop-support.md) before disputing the charge with your bank.


## Related topics

- [Whop Cards](https://docs.whop.com/whop-finance/cards.md)
- [Checkout Branding](https://docs.whop.com/manage-your-business/payment-processing/checkout-branding.md)
- [How to Find Your Purchase](https://docs.whop.com/memberships-and-access/accessing-your-purchase/how-to-find-your-purchase.md)
