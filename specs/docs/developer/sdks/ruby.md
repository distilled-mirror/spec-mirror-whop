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

# Ruby SDK

> Install and use the Whop Ruby SDK (the whop_sdk gem).

The `whop_sdk` gem gives you typed access to the Whop API. The examples call the sandbox, where money never moves.

Pick this if your server runs Ruby or Rails. For other languages, see the [TypeScript SDK](https://docs.whop.com/developer/sdks/typescript.md) and the [Python SDK](https://docs.whop.com/developer/sdks/python.md).

> [!NOTE]
>
> You need Ruby 3.3 or later and a sandbox API key. Create the key at [sandbox.whop.com/dashboard/developer](https://sandbox.whop.com/dashboard/developer) and store it on your server as `WHOP_API_KEY`.

## Install the SDK

```ruby Gemfile theme={null}
gem "whop_sdk"
```

```bash Shell theme={null}
gem install whop_sdk
```

## Create a client

Pass your API key as `token:`. The argument is required, and the SDK reads no environment variables.

```ruby theme={null}
require "whop_sdk"

client = Whop_sdk::Client.new(
  token: ENV.fetch("WHOP_API_KEY"),
  environment: Whop_sdk::Environment::SANDBOX,
)
```

> [!NOTE]
>
> The gem uses two namespaces. The client, its errors, and its environments live under `Whop_sdk`. The webhook helper lives under `WhopSDK::Helpers`.

The client calls production by default. To go live, remove `environment:` or pass `Whop_sdk::Environment::PRODUCTION`. Sandbox and production keys aren't interchangeable. See [Sandbox and Production](https://docs.whop.com/developer/guides/sandbox.md).

The constructor also takes these options:

| Option | What it does |
| - | - |
| `max_retries:` | How many times the SDK retries a failed request. Defaults to `2`. |
| `idempotency_key:` | An `Idempotency-Key` header sent with every request the client makes. Set it only on a client that performs one operation. |
| `api_version_date:` | Overrides the `Api-Version-Date` header. See [Versioning](https://docs.whop.com/developer/api/versioning.md). |

## Make your first call

Retrieve the account behind your key. The call confirms the key works, and the example prints your account ID, which starts with `biz_`.

```ruby theme={null}
account = client.accounts.me

puts account.id
```

Methods take keyword arguments, such as `client.products.retrieve(id: "prod_xxxxxxxxxxxxx")`.

## Paginate, handle errors, and retry

Pagination, typed errors, retries, and per-request options work the same way in every SDK. See [SDK pagination, errors, and retries](https://docs.whop.com/developer/sdks/pagination-errors-and-retries.md).

## Verify a webhook

`WhopSDK::Helpers::VerifyWebhook.unwrap` checks the signature on a delivery and returns the parsed body as a `Hash` with symbol keys. It needs your webhook's `ws_` signing secret, not a client. [Webhooks](https://docs.whop.com/developer/guides/webhooks.md#verify-and-handle-events) has the full handler.

## Next steps

> [card] [SDK pagination, errors, and retries](https://docs.whop.com/developer/sdks/pagination-errors-and-retries.md)
>
> Page through lists, catch typed errors, and set options for one request.

> [card] [Whop API Quickstart](https://docs.whop.com/developer/quickstart.md)
>
> Create a checkout, pay it with a test card, and receive the webhook.

> [card] [Sandbox and Production](https://docs.whop.com/developer/guides/sandbox.md)
>
> Test cards, sandbox limits, and what changes when you go live.

> [card] [API reference](https://docs.whop.com/api-reference/overview.md)
>
> The request and response fields of every resource and method.


## Related topics

- [Python SDK](https://docs.whop.com/developer/sdks/python.md)
- [SDK Pagination, Errors, and Retries](https://docs.whop.com/developer/sdks/pagination-errors-and-retries.md)
- [TypeScript SDK](https://docs.whop.com/developer/sdks/typescript.md)
