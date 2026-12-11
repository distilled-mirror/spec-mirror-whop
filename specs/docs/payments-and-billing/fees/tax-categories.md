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

# Product Tax Categories

> Choose a tax category for each product so Whop charges the right tax on its sales.

A tax category tells Whop what a product sells. Tax rules treat a video course, a coaching call, and a shipped item differently. Whop uses the category to work out the right tax for each sale of the product. This guide doesn't provide tax or legal advice.

> [!NOTE]
>
> The product editor shows **Tax category** when Whop collects and remits tax. If you remit tax yourself, the editor shows **Product tax code**. You can set `tax_category` through the API.

## Choose a product's tax category

1. Open the product in the product editor.
2. Open **Product settings**.
3. Under **Tax category**, choose the one that best describes what buyers get.
4. Save the product.

When you create a checkout link with **Add new product**, you can choose the new product's tax category in the link's **Product** section.

Choose by what buyers get, not by how you market the product. Several categories come in a business and a personal version. Choose the business version when buyers use the product for their business or work.

If a product mixes several kinds of digital content, choose **Bundle of digital content**. If it ships an item together with digital content, choose **Physical goods with digital content**.

## Categories

| Category | Choose it for |
| - | - |
| **Community or group chat** | A Discord, Telegram or forum, including alerts |
| **Prerecorded videos** | A course or video library buyers watch anytime |
| **Digital downloads** | Ebooks, templates, presets or other files |
| **Newsletter** | Regular emails, written reports or text alerts |
| **Bundle of digital content** | Several kinds of digital content sold together |
| **Livestreams for business** | Live online classes or calls about business or work |
| **Livestreams for personal use** | Live online classes or calls for hobbies or personal goals |
| **Business program with a library** | Live business teaching plus recorded lessons or downloads |
| **Live business program** | Live business teaching and community, without a library |
| **Business coaching or consulting** | Private calls or feedback about business or work |
| **Personal coaching** | Private calls or feedback for personal goals |
| **Business software** | An app, bot or AI tool used for business or work |
| **Software for personal use** | An app, bot, indicator or AI tool for personal use |
| **Done-for-you service** | Work you do for the buyer, like ads or editing |
| **Business or education event** | Entry to a conference, workshop or class |
| **Social event** | Entry to a meetup, party or concert |
| **Physical goods** | Items shipped to or picked up by the buyer |
| **Physical goods with digital content** | Items shipped to the buyer, sold with digital content |

Whop may add categories over time.

## Frequently asked questions

> [accordion] What happens if you don't choose a category?
>
> Whop chooses the tax for the product from what it knows about your business and the product. Choosing a category makes the tax more accurate.

> [accordion] Does the category change the product's price?
>
> No. Your price stays the same. The category only changes how much tax applies to a sale.

> [accordion] Why is a product's tax category locked?
>
> The editor shows **Set by Whop support** when Whop support chose the category. Contact Whop support if you think the category is wrong.

> [accordion] What if a product also has a product tax code?
>
> It depends on your [tax option](https://docs.whop.com/payments-and-billing/fees/taxes.md#choose-an-option-for-direct-sales-through-whop). When Whop collects tax and you remit it, the editor shows **Product tax code** instead of **Tax category**. A **Product tax code** on the product or your account takes priority over the product's tax category. You can also choose the tax category through the API. When Whop collects and remits tax, Whop uses the tax category. The editor doesn't show a product tax code.

> [accordion] What if none of the categories fit a product?
>
> Choose the closest one. If you're unsure, contact Whop support and describe what buyers get.

Developers can assign the category through the API. See [Tax Categories](https://docs.whop.com/api-reference/products/tax-categories.md) in the API reference.


## Related topics

- [Sales Tax and VAT](https://docs.whop.com/payments-and-billing/fees/taxes.md)
- [Manage Products](https://docs.whop.com/manage-your-business/products/manage-products.md)
- [Apply for Financing](https://docs.whop.com/payments-and-billing/financing/apply.md)
