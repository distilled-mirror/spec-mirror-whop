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

# Pagos salientes y movimiento de dinero

> Realiza pagos salientes a usuarios, mueve dinero entre cuentas y consulta saldos y libros mayores.

Los pagos salientes son el otro lado del recorrido del dinero: enviar dinero hacia fuera y moverlo entre cuentas. Paga a creadores, gestiona un marketplace, emite tarjetas y consulta cada saldo y transacción desde un único libro mayor.

## Qué puedes crear

* **Realiza pagos salientes a usuarios** a su método de pago saliente conectado.
* **Mueve dinero** entre cuentas con transferencias, depósitos y swaps.
* **Emite tarjetas** y consulta las transacciones con tarjeta.
* **Consulta el libro mayor**: saldos e importes pendientes para conciliación e informes.

## Objetos principales

Pago saliente, transferencia, depósito, swap, tarjeta, libro mayor. Cada uno se define en [Conceptos principales](https://docs.whop.com/es/developer/concepts.md).

## Próximos pasos

> [card] [Enviar pagos salientes](https://docs.whop.com/es/developer/platforms/manual-payouts.md)
>
> Paga a usuarios desde tu saldo.

> [card] [Incrustar el portal de pagos salientes](https://docs.whop.com/es/developer/platforms/render-payout-portal.md)
>
> Permite que los usuarios gestionen sus propios métodos de pago saliente.

> [card] [Añadir fondos](https://docs.whop.com/es/developer/platforms/add-funds-to-your-balance.md)
>
> Recarga el saldo desde el que realizas pagos salientes.

> [card] [Liquidar en una sola moneda](https://docs.whop.com/es/developer/payouts/preferred-settlement-currency.md)
>
> Convierte cada nueva venta a la moneda en la que realizas pagos salientes.


## Related topics

- [Mapa de la plataforma](https://docs.whop.com/es/developer/platform-map.md)
- [Habilitar pagos salientes de subcuentas](https://docs.whop.com/es/developer/platforms/render-payout-portal.md)
- [Pagos salientes manuales a subcuentas](https://docs.whop.com/es/developer/platforms/manual-payouts.md)
