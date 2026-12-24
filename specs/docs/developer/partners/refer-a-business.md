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

# Refer a Business to Whop

> Get credit for a business you bring to Whop.

A referral is how Whop knows a business is yours. You make one in two ways. A referral link credits you when a new business signs up through it. An attribution request asks the owner of a business already on Whop to name you as its partner.

Pick this if you're an enrolled partner and want to create links, send requests, or respond to requests from code. To enroll first, see [Become a Whop Partner](https://docs.whop.com/developer/partners/become-a-partner.md).

## Choose how to refer

Both ways use one resource, the partner referral request. Its `request_type` tells them apart.

| | Referral link | Attribution request |
| - | - | - |
| **Use it for** | A business that hasn't signed up yet | A business already on Whop |
| **`request_type`** | `link` | `manual` |
| **Who approves** | Nobody. The signup is credited to you. | An owner of the business |
| **`status`** | Always `null` | `pending`, then `accepted`, `denied`, or `cancelled` |

## Before you begin

* **An enrolled partner who isn't suspended.** Creating a link or a request returns a `403` for anyone else.
* **A credential.** These endpoints accept an account API key or an OAuth token. An account API key works only when the account's current owner created it.
* **Permissions.** Listing and retrieving need `partner:referral_request:read`. Each write has its own permission: `partner:referral_request:create`, `partner:referral_request:update`, `partner:referral_request:accept`, `partner:referral_request:decline`, and `partner:referral_request:cancel`.

## Share a referral link

Whop credits you for a signup only when it comes through a saved link. Create one for each campaign, each with its own `code`.

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/partner_referral_requests \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "request_type": "link",
    "code": "spring-launch",
    "max_redemptions": 100
  }'
```

```typescript TypeScript theme={null}
import { WhopClient } from "@whop/sdk";

const client = new WhopClient({ token: process.env.WHOP_API_KEY });

const link = await client.partnerReferralRequests.create({
  request_type: "link",
  code: "spring-launch",
  max_redemptions: 100,
});
```

```python Python theme={null}
import os
from whop_sdk import Whop
from whop_sdk.partner_referral_requests import (
    CreatePartnerReferralRequestsRequestBodyCode,
)

client = Whop(token=os.environ["WHOP_API_KEY"])

link = client.partner_referral_requests.create(
    request=CreatePartnerReferralRequestsRequestBodyCode(
        request_type="link",
        code="spring-launch",
        max_redemptions=100,
    ),
)
```

The response is a request whose `id` starts with `prfr_`. Share the link as `https://whop.com/start/?code=spring-launch`.

* **`code`** takes letters, numbers, and single hyphens, up to 64 characters. Whop stores it in lowercase. Leave it out and Whop generates six random letters. A code another link already uses returns a `409`.
* **`max_redemptions`** caps how many signups get the link's rewards. A business that signs up after the cap is still credited to you. Leave it out for no limit.
* **`rewards`** on the response lists any rewards the link offers. You can't set them through this endpoint.

Send only `request_type` and you get your oldest saved link back with a `200`. If you have none, Whop creates one.

To name a link, send `name` when you create it, or later to [`PATCH /partner_referral_requests/{id}`](https://docs.whop.com/api-reference/partner-referral-requests/update-a-partner-referral-request). This endpoint changes only the name, and only on links. The SDKs don't include this call yet, so send it over HTTP.

```bash theme={null}
curl -X PATCH https://api.whop.com/api/v1/partner_referral_requests/prfr_xxxxxxxxxxxxx \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "name": "Spring launch" }'
```

## Request credit for an existing business

**1. Send the request**

Pass the business's `account_id`. If you only have its Whop link, pass `account_url` instead. Send one or the other, not both.

```typescript TypeScript theme={null}
const request = await client.partnerReferralRequests.create({
  account_id: "biz_xxxxxxxxxxxxx",
});
```

```python Python theme={null}
from whop_sdk.partner_referral_requests import (
    CreatePartnerReferralRequestsRequestBodyAccountId,
)

request = client.partner_referral_requests.create(
    request=CreatePartnerReferralRequestsRequestBodyAccountId(
        account_id="biz_xxxxxxxxxxxxx",
    ),
)
```

The request comes back with `status` set to `pending`. Sending it again returns the same pending request with a `200`.

> [!NOTE]
>
> Requests work only for businesses created in the last 120 days. An older business returns a `400`. You also can't request a business you own, or one that already has a partner. Both return a `409`.

**2. The owner responds**

The owner sees the request in their business settings. They don't need to join the partner program. From code, an owner lists the pending requests and accepts one:

```typescript TypeScript theme={null}
const pending = await client.partnerReferralRequests.list({
  account_id: "biz_xxxxxxxxxxxxx",
  status: "pending",
});

for await (const request of pending) {
  console.log(request.id, request.partner.username);
}

await client.partnerReferralRequests.accept({ id: "prfr_xxxxxxxxxxxxx" });
```

```python Python theme={null}
pending = client.partner_referral_requests.list(
    account_id="biz_xxxxxxxxxxxxx",
    status="pending",
)

for request in pending:
    print(request.id, request.partner.username)

client.partner_referral_requests.accept(id="prfr_xxxxxxxxxxxxx")
```

Use `decline` in place of `accept` to refuse the request. Only a current owner of the business can do either. If the business requires two-factor authentication, the owner must have it set up.

**3. Withdraw a request you sent**

While a request is `pending`, the partner who sent it can cancel it.

```typescript TypeScript theme={null}
await client.partnerReferralRequests.cancel({ id: "prfr_xxxxxxxxxxxxx" });
```

```python Python theme={null}
client.partner_referral_requests.cancel(id="prfr_xxxxxxxxxxxxx")
```

## Request states

A request leaves `pending` once and doesn't change again. Trying to move a resolved request to a different state returns a `409`.

| `status` | Meaning |
| - | - |
| `pending` | Waiting for an owner of the business. |
| `accepted` | The owner accepted. You're now the business's partner. |
| `denied` | The owner declined. Nothing was attributed. |
| `cancelled` | You withdrew the request. `status_reason` is `withdrawn`. |

After an accept, the business appears in [`GET /partners/businesses`](https://docs.whop.com/api-reference/partners/list-referred-businesses) with a `coma_` ID. The business's own account then shows you in its `partner` field.

A list also returns the `request_type` values `ownership_transfer` and `lead`. Other flows create those. This endpoint creates only `link` and `manual` requests.

## Refer for a team

If you refer as part of a partner business, pass your `member_id` on that business when you create a link or a request. The referral then counts toward the team, and the response names it in `referring_account`. Leave `member_id` out for a personal referral.

## Invite a business that isn't on Whop

Creating a business for an owner and emailing them an invite is a dashboard flow. On the [Whop partners page](https://whop.com/partners), select **New referral**. See [Refer Businesses to Whop](https://docs.whop.com/refer-businesses-to-whop.md).

## Next steps

> [card] [Read partner earnings](https://docs.whop.com/developer/partners/read-partner-earnings.md)
>
> See what each referred business earns you.

> [card] [Become a Whop Partner](https://docs.whop.com/developer/partners/become-a-partner.md)
>
> Enroll a user and turn on Partner mode for a team.

> [card] [Referral requests reference](https://docs.whop.com/api-reference/partner-referral-requests/partner-referral-request)
>
> Every field on a partner referral request.

> [card] [Whop Partner Program guide](https://docs.whop.com/partners.md)
>
> How to introduce a business and guide its setup.


## Related topics

- [Refer Businesses as a Partner](https://docs.whop.com/developer/partners/overview.md)
- [Read Partner Earnings](https://docs.whop.com/developer/partners/read-partner-earnings.md)
- [Grow Sales with Whop](https://docs.whop.com/developer/growth/overview.md)
