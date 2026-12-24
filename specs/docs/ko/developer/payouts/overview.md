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

# 지급 & 자금 이동

> 사용자에게 지급하고, 계정 간에 자금을 이동하며, 잔액과 원장을 조회하세요.

지급은 자금 흐름의 다른 한쪽입니다: 자금을 내보내고 계정 간에 이동하는 것입니다. 크리에이터에게 지급하고, 마켓플레이스를 운영하고, 카드를 발급하고, 하나의 원장에서 모든 잔액과 거래를 조회하세요.

## 만들 수 있는 것

* 연결된 지급 수단으로 **사용자에게 지급**하세요.
* 이체, 입금, 스왑으로 계정 간에 **자금을 이동**하세요.
* **카드를 발급**하고 카드 거래를 조회하세요.
* **원장을 조회**하세요: 조정 및 보고를 위한 잔액과 대기 중인 금액.

## 핵심 객체

지급, 이체, 입금, 스왑, 카드, 원장. 각 객체는 [핵심 개념](https://docs.whop.com/ko/developer/concepts.md)에 정의되어 있습니다.

## 다음 단계

> [card] [지급 보내기](https://docs.whop.com/ko/developer/platforms/manual-payouts.md)
>
> 잔액에서 사용자에게 지급하세요.

> [card] [지급 포털 임베드](https://docs.whop.com/ko/developer/platforms/render-payout-portal.md)
>
> 사용자가 자신의 지급 수단을 직접 관리하도록 하세요.

> [card] [자금 추가](https://docs.whop.com/ko/developer/platforms/add-funds-to-your-balance.md)
>
> 지급에 사용하는 잔액을 충전하세요.

> [card] [단일 통화로 정산](https://docs.whop.com/ko/developer/payouts/preferred-settlement-currency.md)
>
> 모든 새 판매를 지급 통화로 변환하세요.


## Related topics

- [플랫폼 맵](https://docs.whop.com/ko/developer/platform-map.md)
- [Whop API 핵심 개념](https://docs.whop.com/ko/developer/concepts.md)
- [잔액에 자금 추가](https://docs.whop.com/ko/developer/platforms/add-funds-to-your-balance.md)
