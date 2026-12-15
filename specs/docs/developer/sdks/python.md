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

# Python SDK

> Install and use the Whop Python SDK (whop-sdk).

`whop-sdk` gives you typed access to the Whop API. It ships a sync client and an async client. The examples call the sandbox, where money never moves.

Pick this if your server runs Python. For other languages, see the [TypeScript SDK](https://docs.whop.com/developer/sdks/typescript.md) and the [Ruby SDK](https://docs.whop.com/developer/sdks/ruby.md).

> [!NOTE]
>
> You need Python 3.10 or later and a sandbox API key. Create the key at [sandbox.whop.com/dashboard/developer](https://sandbox.whop.com/dashboard/developer) and store it on your server as `WHOP_API_KEY`.

## Install the SDK

```bash theme={null}
pip install whop-sdk
```

The package installs as `whop-sdk` and imports as `whop_sdk`.

## Create a client

Pass your API key as `token`. Every argument is keyword-only, and there is no `api_key` parameter.

```python theme={null}
import os
from whop_sdk import Whop, WhopEnvironment

client = Whop(
    token=os.environ["WHOP_API_KEY"],
    environment=WhopEnvironment.SANDBOX,
)
```

> [!WARNING]
>
> The SDK reads no environment variables. `Whop()` without `token` raises no error. It sends unauthenticated requests, and the API answers `401`.

The client calls production by default. To go live, remove `environment` or pass `WhopEnvironment.PRODUCTION`. Sandbox and production keys aren't interchangeable. See [Sandbox and Production](https://docs.whop.com/developer/guides/sandbox.md).

The constructor also takes these options:

| Option | What it does |
| - | - |
| `timeout` | Seconds to wait for a response. Defaults to `60`. |
| `max_retries` | How many times to retry a failed request. Defaults to `2`. |
| `idempotency_key` | Sent as the `Idempotency-Key` header on every request from this client. Set it only on a client that performs one operation. See [Idempotency](https://docs.whop.com/developer/api/idempotency.md). |
| `api_version_date` | Overrides the `Api-Version-Date` header. See [Versioning](https://docs.whop.com/developer/api/versioning.md). |
| `headers` | Extra headers sent with every request. |
| `httpx_client` | Your own `httpx.Client`, for example to route requests through a proxy. |

## Make your first call

Retrieve the account behind your key. The call confirms the key works, and the example prints your account ID, which starts with `biz_`.

```python theme={null}
account = client.accounts.me()

print(account.id)
```

Responses are Pydantic models. Call `model_dump()` to get a `dict`, or `model_dump_json()` to get JSON.

## Paginate, handle errors, and retry

Pagination, typed errors, retries, and per-request options work the same way in every SDK. See [SDK pagination, errors, and retries](https://docs.whop.com/developer/sdks/pagination-errors-and-retries.md).

## Use the async client

`AsyncWhop` takes the same arguments and has the same methods. Await a list call to get its pager, then iterate with `async for`.

```python theme={null}
import asyncio
import os

from whop_sdk import AsyncWhop, WhopEnvironment

client = AsyncWhop(
    token=os.environ["WHOP_API_KEY"],
    environment=WhopEnvironment.SANDBOX,
)


async def main() -> None:
    account = await client.accounts.me()
    print(account.id)

    pager = await client.products.list(account_id=account.id)
    async for product in pager:
        print(product.id, product.title)


asyncio.run(main())
```

## Verify a webhook

`unwrap` checks the signature on a delivery and returns the parsed body as a `dict`. Import it from `whop_sdk.lib.verify_webhook`. It needs your webhook's `ws_` signing secret, not a client. [Webhooks](https://docs.whop.com/developer/guides/webhooks.md#verify-and-handle-events) has the full handler.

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

- [Ruby SDK](https://docs.whop.com/developer/sdks/ruby.md)
- [TypeScript SDK](https://docs.whop.com/developer/sdks/typescript.md)
- [Create Promo Codes](https://docs.whop.com/developer/payments/create-promo-codes.md)
