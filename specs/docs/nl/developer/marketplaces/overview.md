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

# Marketplaces & platforms

> Bouw op de betalings- en uitbetalingsinfrastructuur van Whop: subaccounts, affiliates en identiteitsverificatie.

Marketplaces en platforms zitten tussen kopers en verkopers op de betalings- en uitbetalingsinfrastructuur van Whop: ze nemen betalingen aan, betalen meerdere partijen uit en verifiëren de betrokken personen.

## Wat je kunt bouwen

* **Run een marketplace** op de betalings- en uitbetalingsinfrastructuur van Whop.
* **Schrijf subaccounts in** en int betalingen namens hen.
* **Betaal affiliates** met commissie per variant of op basis van omzetdeling.
* **Verifieer de identiteit** van de personen die op je platform transacties uitvoeren.

## Kernobjecten

Subaccount, affiliate, verificatie. Elk object wordt gedefinieerd in [Kernconcepten](https://docs.whop.com/nl/developer/concepts.md).

## Volgende stappen

> [card] [Platform-quickstart](https://docs.whop.com/nl/developer/platforms/quickstart.md)
>
> Bouw een marketplace op de infrastructuur van Whop.

> [card] [Subaccounts inschrijven](https://docs.whop.com/nl/developer/platforms/enroll-subaccounts.md)
>
> Onboard de verkopers die je uitbetaalt.

> [card] [Verificatie](https://docs.whop.com/nl/developer/verification/overview.md)
>
> Verifieer de identiteit voordat er geld wordt verplaatst.

> [card] [Affiliates](https://docs.whop.com/nl/developer/guides/affiliates.md)
>
> Wijs commissies toe en betaal ze uit.


## Related topics

- [Platform-quickstart](https://docs.whop.com/nl/developer/platforms/quickstart.md)
- [Bedrijfstypen en branches](https://docs.whop.com/nl/api-reference/accounts/business-types.md)
- [Platformoverzicht](https://docs.whop.com/nl/developer/platform-map.md)
