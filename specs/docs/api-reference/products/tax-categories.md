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

# Tax Categories

> Set a tax category on your products so Whop applies the right tax code to each sale.

A tax category describes what a product sells, such as a community, a recorded course, or 1:1 coaching. Whop maps the category to a product tax code, and the tax code decides how each sale of the product is taxed.

Set `tax_category` on [Create Product](https://docs.whop.com/api-reference/products/create-product.md) or [Update Product](https://docs.whop.com/api-reference/products/update-product.md). Read it back on the [Product object](https://docs.whop.com/api-reference/products/product). The dashboard shows the tax category only when Whop remits tax for the account. To choose a category in the dashboard, see [Product tax categories](https://docs.whop.com/payments-and-billing/fees/tax-categories.md).

## Who set the category

`tax_category_set_by` shows who set the category. To keep the current category, omit `tax_category`. You cannot remove a category after you set it. A `null` value returns a `400`.

| `tax_category_set_by` | Meaning |
| - | - |
| `self` | The account set the category. You can change it with [Update Product](https://docs.whop.com/api-reference/products/update-product.md). |
| `whop` | Whop set the category. An update that sends a different category returns a `409` with the code `tax_category_set_by_whop`. |

## Tax categories and product tax codes

`product_tax_code_id` sets one exact tax code on a product. It is optional. Whop uses it only on direct sales when the account remits its own tax. Those accounts have a `tax_remitted_by` of `self` on the [Account object](https://docs.whop.com/api-reference/accounts/account).

Whop chooses the tax code for a sale in this order:

1. The product's `product_tax_code_id`. Whop uses it only on direct sales when `tax_remitted_by` is `self`.
2. The account's default `product_tax_code`. Whop uses it only on direct sales when `tax_remitted_by` is `self`.
3. The product's `tax_category`.
4. A tax code that Whop chooses from what it knows about the account and the product.

On direct sales when `tax_remitted_by` is `self`, a tax code on the product or the account takes priority over `tax_category`. On marketplace sales, and when Whop remits tax for the account, Whop does not use steps 1 and 2. On those sales, `tax_category` controls the tax code.

## Values

Whop can add values to this list. Your integration must accept a value that is not in this list.

| Value | What the product sells |
| - | - |
| `community` | Access to a community or group chat, such as Discord, Telegram, Whop chat or a forum. |
| `prerecorded` | Pre-recorded videos or lessons that buyers watch online, such as a video course. |
| `downloads` | Files that buyers download and keep, such as ebooks, templates, presets or sample packs. |
| `newsletter` | A newsletter, report or alerts that the seller sends by email or text. |
| `bundle` | A mix of digital content, such as videos with a newsletter or community. |
| `livestream_business` | Live online classes, webinars or group calls about business or work. |
| `livestream_personal` | Live online classes, livestreams or group calls for personal interest or entertainment. |
| `learning_membership_with_library` | A business learning membership with live teaching, a community and a recorded library. |
| `learning_membership_live_only` | A business learning membership with live teaching and a community. It has no recorded library. |
| `coaching_business` | 1:1 coaching, calls or feedback about business or work. |
| `coaching_personal` | 1:1 coaching, calls or feedback for personal goals. |
| `software_business` | Software, bots or tools that buyers use for their business. |
| `software_personal` | Software, bots or tools that buyers use for personal tasks. |
| `done_for_you` | Work the seller completes and hands over, such as design, development or marketing. |
| `in_person_business` | Entry to an in-person conference, workshop, class or networking event. |
| `in_person_social` | Entry to an in-person social event, party, concert or show. |
| `physical` | A physical item that the seller ships to buyers, or that buyers pick up. |
| `physical_bundle` | A physical item sold together with digital access, such as a community or course. |


## Related topics

- [Product Tax Codes](https://docs.whop.com/api-reference/products/tax-codes.md)
- [Update Product](https://docs.whop.com/api-reference/products/update-product.md)
- [Create Product](https://docs.whop.com/api-reference/products/create-product.md)
