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

# Create Identity Token

> Creates a short-lived OIDC identity token for the app, account, or user that owns your API key, or for the user of your OAuth token. Send it to a service outside Whop to prove who is calling, with no shared secret. The `runtime` claim says where your code runs. It is `whop` when your app's server on Whop hosting created the token, and `external` for any other credential. A `whop` token also has `env`, which is `production` for the live build and `preview` for any other build, and `app_build_id`, the build that runs. The `sub` claim joins these as `key:value` segments, from the runtime to the environment. An app on Whop hosting gets `runtime:whop:account:biz_xxxxxxxxxxxxx:app:app_xxxxxxxxxxxxx:env:production`. The same app's API key used anywhere else gets `runtime:external:account:biz_xxxxxxxxxxxxx:app:app_xxxxxxxxxxxxx`. An account API key gets `runtime:external:account:biz_xxxxxxxxxxxxx`, and a user API key gets `runtime:external:user:user_xxxxxxxxxxxxx`. A service that matches a subject by prefix must end the prefix on a full segment and its `:`. An OAuth token gets `runtime:external:client:app_xxxxxxxxxxxxx:client_type:public:user:user_xxxxxxxxxxxxx`, and the token needs the `identity_token:create` scope. Its `client_id` claim is the app that the user approved. Its `client_type` claim is `confidential` when that app has a client secret, and `public` when it has none. A `public` app cannot prove that it made the request, so its `client_id` shows only which app the user approved. A service must accept a token with a `client_id` only from an app that it trusts. The `account_id`, `app_id`, `user_id`, `client_id` and `client_type` claims carry the same values one by one. The `typ` claim is always `identity`, which no other Whop token carries. The `api_key_id` claim is the API key that created the token, and a token from an OAuth token has none. To prove what your credential can reach, send `resource_id` and `permissions`. Whop checks that your credential holds each permission on that resource, as `GET /permissions` reports. The token then has the `resource_id` and `permissions` claims. An OAuth token proves only the permissions that its own scopes cover. These two claims do not change the `sub` claim, and a token without them proves no access. The `iss` claim is `https://api.whop.com`, and the service finds the signing keys through `https://api.whop.com/.well-known/openid-configuration`. Your app's server on Whop hosting can call this endpoint with no key of its own. A session or a token created from an API key cannot create an identity token.



## OpenAPI

<!-- OpenAPI source: `post /access_tokens/identity`, docs.whop.com/openapi/api-v1-native.json (inlined by docs.whop.com; stripped on download; see specs/openapi.json) -->

## Related topics

- [Identity Tokens API](https://docs.whop.com/api-reference/identity-tokens/identity-token.md)
- [Create Access Token (Legacy API)](https://docs.whop.com/api-reference/legacy/access-tokens/create-access-token.md)
- [Create Company Token Transaction (Legacy API)](https://docs.whop.com/api-reference/legacy/company-token-transactions/create-company-token-transaction.md)
