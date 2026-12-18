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

# Uitbetalingen & geldbewegingen

> Betaal gebruikers uit, verplaats geld tussen accounts en lees saldi en grootboeken uit.

Uitbetalingen vormen de andere kant van de geldstroom: geld versturen en tussen accounts verplaatsen. Betaal creators, run een marketplace, geef kaarten uit en lees elk saldo en elke transactie uit vanuit één grootboek.

## Wat je kunt bouwen

* **Betaal gebruikers uit** naar hun gekoppelde uitbetalingsmethode.
* **Verplaats geld** tussen accounts met overboekingen, stortingen en swaps.
* **Geef kaarten uit** en lees kaarttransacties uit.
* **Lees het grootboek uit**: saldi en openstaande bedragen voor reconciliatie en rapportage.

## Kernobjecten

Uitbetaling, overboeking, storting, swap, kaart, grootboek. Elk object wordt gedefinieerd in [Kernconcepten](https://docs.whop.com/nl/developer/concepts.md).

## Volgende stappen

> [card] [Uitbetalingen versturen](https://docs.whop.com/nl/developer/platforms/manual-payouts.md)
>
> Betaal gebruikers uit vanuit je saldo.

> [card] [Het uitbetalingsportaal insluiten](https://docs.whop.com/nl/developer/platforms/render-payout-portal.md)
>
> Laat gebruikers hun eigen uitbetalingsmethoden beheren.

> [card] [Geld toevoegen](https://docs.whop.com/nl/developer/platforms/add-funds-to-your-balance.md)
>
> Vul het saldo aan waaruit je uitbetaalt.

> [card] [Afrekenen in één valuta](https://docs.whop.com/nl/developer/payouts/preferred-settlement-currency.md)
>
> Zet elke nieuwe verkoop om naar de valuta waarin je uitbetaalt.


## Related topics

- [Platformoverzicht](https://docs.whop.com/nl/developer/platform-map.md)
- [Handmatige uitbetalingen aan subaccounts](https://docs.whop.com/nl/developer/platforms/manual-payouts.md)
- [Uitbetalingen voor subaccounts inschakelen](https://docs.whop.com/nl/developer/platforms/render-payout-portal.md)
