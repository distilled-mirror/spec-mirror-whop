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

# Para Çekmeler ve Para Hareketi

> Kullanıcılara ödeme yapın, hesaplar arasında para taşıyın ve bakiyeleri ile defterleri okuyun.

Para çekmeler, para yolunun diğer tarafıdır: parayı dışarı göndermek ve hesaplar arasında taşımak. İçerik üreticilerine ödeme yapın, bir pazar yeri yürütün, kart çıkarın ve her bakiyeyi ve işlemi tek bir defterden okuyun.

## Neler oluşturabilirsiniz

* Bağlı para çekme yöntemlerine **kullanıcılara ödeme yapın**.
* Transferler, yatırmalar ve takaslarla hesaplar arasında **para taşıyın**.
* **Kart çıkarın** ve kart işlemlerini okuyun.
* **Defteri okuyun**: mutabakat ve raporlama için bakiyeler ve bekleyen tutarlar.

## Temel nesneler

Para çekme, transfer, yatırma, takas, kart, defter. Her biri [Temel Kavramlar](https://docs.whop.com/tr/developer/concepts.md) sayfasında tanımlanmıştır.

## Sonraki adımlar

> [card] [Ödeme gönderin](https://docs.whop.com/tr/developer/platforms/manual-payouts.md)
>
> Bakiyenizden kullanıcılara ödeme yapın.

> [card] [Para çekme portalını gömün](https://docs.whop.com/tr/developer/platforms/render-payout-portal.md)
>
> Kullanıcıların kendi para çekme yöntemlerini yönetmesine izin verin.

> [card] [Bakiye ekleyin](https://docs.whop.com/tr/developer/platforms/add-funds-to-your-balance.md)
>
> Ödeme yaptığınız bakiyeye para yükleyin.

> [card] [Tek bir para biriminde mutabakat yapın](https://docs.whop.com/tr/developer/payouts/preferred-settlement-currency.md)
>
> Her yeni satışı ödeme yaptığınız para birimine dönüştürün.


## Related topics

- [Platform Haritası](https://docs.whop.com/tr/developer/platform-map.md)
- [Claude Code için Whop eklentisi](https://docs.whop.com/tr/developer/guides/plugins/claude-code.md)
- [Grok Build için Whop eklentisi](https://docs.whop.com/tr/developer/guides/plugins/grok.md)
