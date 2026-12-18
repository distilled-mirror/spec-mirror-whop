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

# Markedspladser og platforme

> Byg på Whops betalings- og udbetalingsinfrastruktur: underkonti, affiliates og identitetsverifikation.

Markedspladser og platforme sidder mellem købere og sælgere på Whops betalings- og udbetalingsinfrastruktur: de modtager betalinger, udbetaler til flere parter og verificerer de involverede personer.

## Hvad du kan bygge

* **Driv en markedsplads** på Whops betalings- og udbetalingsinfrastruktur.
* **Tilmeld underkonti**, og opkræv betalinger på deres vegne.
* **Betal affiliates** med kommission pr. variant eller omsætningsdeling.
* **Verificer identiteten** på de personer, der handler på din platform.

## Kerneobjekter

Underkonto, affiliate, verifikation. Hver enkelt er defineret i [Kernebegreber](https://docs.whop.com/da/developer/concepts.md).

## Hvor du skal hen nu

> [card] [Platform-quickstart](https://docs.whop.com/da/developer/platforms/quickstart.md)
>
> Byg en markedsplads på Whops infrastruktur.

> [card] [Tilmeld underkonti](https://docs.whop.com/da/developer/platforms/enroll-subaccounts.md)
>
> Onboard de sælgere, du udbetaler til.

> [card] [Verifikation](https://docs.whop.com/da/developer/verification/overview.md)
>
> Verificer identitet, før penge flyttes.

> [card] [Affiliates](https://docs.whop.com/da/developer/guides/affiliates.md)
>
> Tildel og udbetal kommissioner.


## Related topics

- [Foretrukken afregningsvaluta](https://docs.whop.com/da/developer/payouts/preferred-settlement-currency.md)
- [Gebyrtillæg og tilskud](https://docs.whop.com/da/developer/platforms/fee-markups.md)
- [Tilmeld underkonti](https://docs.whop.com/da/developer/platforms/enroll-subaccounts.md)
