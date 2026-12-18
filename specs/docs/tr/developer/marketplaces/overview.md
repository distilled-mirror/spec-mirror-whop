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

# Pazar Yerleri ve Platformlar

> Whop'un ödeme ve para çekme altyapısı üzerine geliştirin: alt hesaplar, satış ortakları ve kimlik doğrulama.

Pazar yerleri ve platformlar, Whop'un ödeme ve para çekme altyapısı üzerinde alıcılar ile satıcılar arasında konumlanır: ödemeleri tahsil eder, birden fazla tarafa ödeme yapar ve işleme dahil olan kişileri doğrular.

## Neler oluşturabilirsiniz

* Whop'un ödeme ve para çekme altyapısı üzerinde **bir pazar yeri yürütün**.
* **Alt hesapları kaydedin** ve onlar adına ödeme tahsil edin.
* Varyant başına veya gelir paylaşımlı komisyonla **satış ortaklarına ödeme yapın**.
* Platformunuzda işlem yapan kişilerin **kimliğini doğrulayın**.

## Temel nesneler

Alt hesap, satış ortağı, doğrulama. Her biri [Temel Kavramlar](https://docs.whop.com/tr/developer/concepts.md) sayfasında tanımlanmıştır.

## Sonraki adımlar

> [card] [Platform hızlı başlangıcı](https://docs.whop.com/tr/developer/platforms/quickstart.md)
>
> Whop'un altyapısı üzerinde bir pazar yeri oluşturun.

> [card] [Alt hesapları kaydedin](https://docs.whop.com/tr/developer/platforms/enroll-subaccounts.md)
>
> Ödeme yaptığınız satıcıları sisteme dahil edin.

> [card] [Doğrulama](https://docs.whop.com/tr/developer/verification/overview.md)
>
> Para hareket etmeden önce kimliği doğrulayın.

> [card] [Satış ortakları](https://docs.whop.com/tr/developer/guides/affiliates.md)
>
> Komisyon atayın ve ödeyin.


## Related topics

- [Ücret Ek Marjları ve Sübvansiyonlar](https://docs.whop.com/tr/developer/platforms/fee-markups.md)
- [Platform Hızlı Başlangıcı](https://docs.whop.com/tr/developer/platforms/quickstart.md)
- [Alt Hesapları Kaydedin](https://docs.whop.com/tr/developer/platforms/enroll-subaccounts.md)
