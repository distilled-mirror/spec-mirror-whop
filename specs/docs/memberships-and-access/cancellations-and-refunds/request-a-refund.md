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

# Request a Refund

> Request a refund on a Whop purchase through the Resolution Center, explain what went wrong, and get a decision within a week, or find a missing purchase.

If you have a problem with a purchase, getting help and requesting a refund is easy through Whop's Resolution Center.

Whop's Resolution Center gives you the chance to explain why you deserve a refund, and you will receive a decision within a week maximum.

## How to request a refund

If you're logged in to Whop:

**1. Go to Orders**

Select your profile photo > [Orders](https://whop.com/@me/settings/orders/)

**2. Find the transaction**

Look under **Billing history** and find the transaction you want refunded

**3. Request a refund**

Select the three-dot menu, then select **Request Refund**

**4. Explain your situation**

Follow the prompts to explain why you deserve a refund

> [!TIP]
>
> The more evidence you provide, and the more detailed you are in your
> explanation, the more likely you are to receive a refund. A detailed
> explanation and relevant evidence will help the
> merchant — and the Whop team — understand why you deserve a refund.

## Find a missing purchase

If you're having trouble logging into Whop, or finding your purchase on Whop:

**1. Find your receipt**

Locate your receipt in your email inbox — search for the keywords "Whop" and
"order confirmation" under the email you used to make your purchase

**2. Access the product**

Select the **"Access \[product name]"** button in the email. This opens
the Whop product page

**3. Sign in**

Select **"Sign in"** if you aren't already signed into Whop. Use the exact
email address where you found your order confirmation email, then enter the
sign-in code sent to your email

**4. Request your refund**

Follow the preceding steps to request your refund via the Resolution Center


## Related topics

- [Splitit Guide](https://docs.whop.com/payments-and-billing/financing/splitit-guide.md)
- [WHOP* Charge on Your Card Statement](https://docs.whop.com/memberships-and-access/cancellations-and-refunds/whop-charge-on-card-statement.md)
- [In-app iOS Purchases](https://docs.whop.com/payments-and-billing/fees/in-app-ios-purchases.md)
