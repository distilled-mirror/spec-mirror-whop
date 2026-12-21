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

# SDK Pagination, Errors, and Retries

> Page through lists, catch API errors, and control retries in the Whop SDKs.

The TypeScript, Python, and Ruby SDKs handle lists, errors, and retries in the same way. Each example assumes the `client` from your language's setup page: [TypeScript](https://docs.whop.com/developer/sdks/typescript.md), [Python](https://docs.whop.com/developer/sdks/python.md), or [Ruby](https://docs.whop.com/developer/sdks/ruby.md).

## Paginate a list

List methods return a pager. Iterate it, and the SDK fetches the next page as you go.

```typescript TypeScript theme={null}
const products = await client.products.list({
  account_id: "biz_xxxxxxxxxxxxx",
});

for await (const product of products) {
  console.log(product.id, product.title);
}
```

```python Python theme={null}
for product in client.products.list(account_id="biz_xxxxxxxxxxxxx"):
    print(product.id, product.title)
```

```ruby Ruby theme={null}
client.products.list(account_id: "biz_xxxxxxxxxxxxx").each do |product|
  puts product.id
end
```

To work one page at a time, use the pager's page methods. Pass `first` to set the page size.

```typescript TypeScript theme={null}
let page = await client.products.list({
  account_id: "biz_xxxxxxxxxxxxx",
  first: 50,
});

console.log(page.data.length);

while (page.hasNextPage()) {
  page = await page.getNextPage();
  console.log(page.data.length);
}
```

```python Python theme={null}
pager = client.products.list(account_id="biz_xxxxxxxxxxxxx", first=50)

for page in pager.iter_pages():
    for product in page:
        print(product.id)
```

```ruby Ruby theme={null}
client.products.list(account_id: "biz_xxxxxxxxxxxxx", first: 50).pages.each do |page|
  puts page.data.size
end
```

In Ruby, each page is the list response, with `data` and `page_info`.

## Handle errors

When the API answers with an error status, the SDK raises a typed error. Catch the typed error first, then fall back to the base error.

```typescript TypeScript theme={null}
import { Whop, WhopError } from "@whop/sdk";

try {
  await client.payments.retrieve({ id: "pay_xxxxxxxxxxxxx" });
} catch (error) {
  if (error instanceof Whop.NotFoundError) {
    console.log("No such payment");
  } else if (error instanceof WhopError) {
    console.log(error.statusCode, error.message, error.requestId);
  } else {
    throw error;
  }
}
```

```python Python theme={null}
from whop_sdk.core.api_error import ApiError
from whop_sdk.errors import NotFoundError

try:
    client.payments.retrieve("pay_xxxxxxxxxxxxx")
except NotFoundError:
    print("No such payment")
except ApiError as e:
    print(e.status_code, e.body)
```

```ruby Ruby theme={null}
begin
  client.products.retrieve(id: "prod_xxxxxxxxxxxxx")
rescue Whop_sdk::Errors::NotFoundError
  puts "No such product"
rescue Whop_sdk::Errors::ResponseError => e
  puts "The API answered #{e.code}: #{e.message}"
end
```

> [tab] TypeScript
>
> The typed errors live on the `Whop` namespace and extend `WhopError`.
>
> | Status | Error |
> | - | - |
> | 400 | `Whop.BadRequestError` |
> | 401 | `Whop.UnauthorizedError` |
> | 402 | `Whop.PaymentRequiredError` |
> | 403 | `Whop.ForbiddenError` |
> | 404 | `Whop.NotFoundError` |
> | 409 | `Whop.ConflictError` |
> | 422 | `Whop.UnprocessableEntityError` |
> | 429 | `Whop.TooManyRequestsError` |
> | 500 | `Whop.InternalServerError` |
> | 503 | `Whop.ServiceUnavailableError` |
>
> A method throws a typed error only for the statuses its endpoint declares. Any other status throws a plain `WhopError`, so keep the `WhopError` branch and read `statusCode` and `body`. A request that runs out of time throws `WhopTimeoutError`, which also extends `WhopError`.

> [tab] Python
>
> Import every typed error from `whop_sdk.errors`. Each one extends `ApiError`.
>
> | Status | Error |
> | - | - |
> | 400 | `BadRequestError` |
> | 401 | `UnauthorizedError` |
> | 402 | `PaymentRequiredError` |
> | 403 | `ForbiddenError` |
> | 404 | `NotFoundError` |
> | 409 | `ConflictError` |
> | 422 | `UnprocessableEntityError` |
> | 429 | `TooManyRequestsError` |
> | 500 | `InternalServerError` |
> | 503 | `ServiceUnavailableError` |
>
> A method raises a typed error only for the statuses its endpoint declares. Any other status raises a plain `ApiError`, so keep the `ApiError` branch and read `status_code` and `body`.

> [tab] Ruby
>
> The typed errors extend `Whop_sdk::Errors::ResponseError`, which carries the status as `code`.
>
> | Status | Error |
> | - | - |
> | 401 | `Whop_sdk::Errors::UnauthorizedError` |
> | 403 | `Whop_sdk::Errors::ForbiddenError` |
> | 404 | `Whop_sdk::Errors::NotFoundError` |
> | Other 4xx | `Whop_sdk::Errors::ClientError` |
> | 503 | `Whop_sdk::Errors::ServiceUnavailableError` |
> | Other 5xx | `Whop_sdk::Errors::ServerError` |
> | 3xx | `Whop_sdk::Errors::RedirectError` |
>
> Every SDK error descends from `Whop_sdk::Errors::ApiError`.

## Retries and timeouts

Each SDK retries a failed request with exponential backoff. Set the retry count on the client or on one request.

| SDK | Default retries | Statuses it retries | Default timeout |
| - | - | - | - |
| TypeScript | `2` | 408, 429, and every 5xx | 60 seconds |
| Python | `2` | 408, 409, 429, and every 5xx | 60 seconds |
| Ruby | `2` | 408, 429, 500, 502, 503, 504, 521, 522, and 524 | 60 seconds |

The Ruby SDK also honors a `Retry-After` header.

## Set options for one request

Every method takes request options for that one call. Send an idempotency key on requests that create or charge, so a retry can't run twice. Use a new key for each operation, and send the same key again only when you retry that operation.

```typescript TypeScript theme={null}
const checkout = await client.checkoutConfigurations.create(
  {
    variant: {
      title: "Starter",
      billing_type: "one_time",
      initial_price: 10.0,
      currency: "usd",
    },
  },
  {
    idempotencyKey: crypto.randomUUID(),
    maxRetries: 0,
    timeoutInSeconds: 30,
  },
);

console.log(checkout.purchase_url);
```

```python Python theme={null}
import uuid

client.promo_codes.activate(
    "promo_xxxxxxxxxxxxx",
    request_options={"additional_headers": {"Idempotency-Key": str(uuid.uuid4())}},
)
```

```ruby Ruby theme={null}
require "securerandom"

checkout = client.checkout_configurations.create(
  variant: {
    title: "Starter",
    billing_type: "one_time",
    initial_price: 10.0,
    currency: "usd",
  },
  request_options: {
    additional_headers: {"Idempotency-Key" => SecureRandom.uuid},
  },
)

puts checkout.purchase_url
```

| SDK | Where the options go | What you can set |
| - | - | - |
| TypeScript | The method's second argument | `idempotencyKey`, `maxRetries`, `timeoutInSeconds` |
| Python | `request_options` | `max_retries`, `timeout`, `additional_headers` |
| Ruby | `request_options:` | `additional_headers:`, `additional_query_parameters:`, `base_url:` |

In Python and Ruby, send the key as an `Idempotency-Key` header through `additional_headers`. See [Idempotency](https://docs.whop.com/developer/api/idempotency.md) for how keys behave on a retry.

## Next steps

> [card] [Webhooks](https://docs.whop.com/developer/guides/webhooks.md#verify-and-handle-events)
>
> Verify a webhook signature with each SDK's helper.

> [card] [API reference](https://docs.whop.com/api-reference/overview.md)
>
> The request and response fields of every resource and method.


## Related topics

- [Python SDK](https://docs.whop.com/developer/sdks/python.md)
- [Ruby SDK](https://docs.whop.com/developer/sdks/ruby.md)
- [TypeScript SDK](https://docs.whop.com/developer/sdks/typescript.md)
