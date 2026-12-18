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

# 마켓플레이스 & 플랫폼

> Whop의 결제 및 지급 인프라 위에 구축하세요: 하위 계정, 제휴사, 신원 인증.

마켓플레이스와 플랫폼은 Whop의 결제 및 지급 인프라 위에서 구매자와 판매자 사이에 위치합니다: 결제를 받고, 여러 당사자에게 지급하며, 관련된 사람들의 신원을 인증합니다.

## 만들 수 있는 것

* Whop의 결제 및 지급 인프라에서 **마켓플레이스를 운영**하세요.
* **하위 계정을 등록**하고 그들을 대신하여 결제를 받으세요.
* 변형별 또는 수익 배분 수수료로 **제휴사에 지급**하세요.
* 플랫폼에서 거래하는 사람들의 **신원을 인증**하세요.

## 핵심 객체

하위 계정, 제휴사, 인증. 각 객체는 [핵심 개념](https://docs.whop.com/ko/developer/concepts.md)에 정의되어 있습니다.

## 다음 단계

> [card] [플랫폼 빠른 시작](https://docs.whop.com/ko/developer/platforms/quickstart.md)
>
> Whop 인프라 위에 마켓플레이스를 구축하세요.

> [card] [하위 계정 등록](https://docs.whop.com/ko/developer/platforms/enroll-subaccounts.md)
>
> 지급 대상 판매자를 온보딩하세요.

> [card] [인증](https://docs.whop.com/ko/developer/verification/overview.md)
>
> 자금이 이동하기 전에 신원을 인증하세요.

> [card] [제휴사](https://docs.whop.com/ko/developer/guides/affiliates.md)
>
> 수수료를 할당하고 지급하세요.


## Related topics

- [플랫폼 빠른 시작](https://docs.whop.com/ko/developer/platforms/quickstart.md)
- [하위 계정을 위한 결제 수금](https://docs.whop.com/ko/developer/platforms/collect-payments-for-subaccounts.md)
- [하위 계정 등록](https://docs.whop.com/ko/developer/platforms/enroll-subaccounts.md)
