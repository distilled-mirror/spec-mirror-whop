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

# Become a Whop Partner

> Enroll in the Whop Partners program through the API.

A Whop Partner is a user who refers businesses to Whop and earns on the activity of those businesses. One call enrolls the user and returns their referral link. A second call reads their partner profile.

Pick this if you're building a tool that signs users up as partners, or you want to enroll yourself from code. To join without code, get started at [whop.com/network](https://whop.com/network).

## Before you begin

* **A Whop user.** The partner is always a person, never a business. A business joins later by turning on Partner mode.
* **An OAuth token for that user.** Enrolling and reading the partner profile accept OAuth tokens only. An account API key can't call them. See [Add Sign In with Whop](https://docs.whop.com/developer/guides/oauth.md).
* **Permissions.** The token needs the permission for each call it makes. See [Permissions](https://docs.whop.com/developer/guides/permissions.md).

| Call | Permission |
| - | - |
| `POST /partners` | `partner:create` |
| `GET /partners/me` | `partner:basic:read` or `referral:basic:read` |
| `PATCH /accounts/{id}` | `company:update` on the account |

## Enroll and read the profile

**1. Enroll the user**

[`POST /partners`](https://docs.whop.com/api-reference/partners/enroll-as-a-whop-partner) takes no body. It enrolls the user the token belongs to.

```bash cURL theme={null}
curl -X POST https://api.whop.com/api/v1/partners \
  -H "Authorization: Bearer $WHOP_OAUTH_TOKEN"
```

```typescript TypeScript theme={null}
import { WhopClient } from "@whop/sdk";

const client = new WhopClient({ token: process.env.WHOP_OAUTH_TOKEN });

const enrollment = await client.partners.create();
console.log(enrollment.referral_link);
```

```python Python theme={null}
import os
from whop_sdk import Whop

client = Whop(token=os.environ["WHOP_OAUTH_TOKEN"])

enrollment = client.partners.create()
print(enrollment.referral_link)
```

The response has two fields:

```json theme={null}
{
  "whop_partner_enabled_at": "2026-09-01T12:00:00Z",
  "referral_link": "https://whop.com/start/?code=DANAWHITFIELD"
}
```

`whop_partner_enabled_at` is when the user became a partner. `referral_link` is the user's personal saved link, the same one the dashboard shows. Whop creates it if the user has none. Whop credits a signup through it to the user. To tell campaigns apart, [create a link for each one](https://docs.whop.com/developer/partners/refer-a-business.md#share-a-referral-link).

The call is safe to repeat. Enrolling a user who is already a partner keeps the original enrollment time.

**2. Read the partner profile**

[`GET /partners/{id}`](https://docs.whop.com/api-reference/partners/retrieve-a-partner) returns the caller's own profile. Pass `me` as the ID. Another user's ID returns a `404`.

```typescript TypeScript theme={null}
const partner = await client.partners.retrieve({ id: "me" });
```

```python Python theme={null}
partner = client.partners.retrieve(id="me")
```

```json theme={null}
{
  "user": { "id": "user_xxxxxxxxxxxxx", "username": "danawhitfield" },
  "joined_at": "2026-09-01T12:00:00.000Z",
  "whop_partner_verified_at": null,
  "certification_complete": false,
  "referred_businesses_count": 12,
  "payout_rates": [
    {
      "tier": "first",
      "duration": { "unit": "month", "value": 600 },
      "rates": [
        { "income_source": "sales", "percentage": 30 },
        { "income_source": "ad_spend", "percentage": 1 }
      ]
    }
  ]
}
```

| Field | What it tells you |
| - | - |
| `joined_at` | When the user joined the program. `null` when they haven't. |
| `whop_partner_verified_at` | When the user became a verified Whop Partner. `null` until then. |
| `certification_complete` | Whether the user has access to the partner certification course. A Verified Partner application requires it. |
| `referred_businesses_count` | Active businesses the user referred directly. |
| `payout_rates` | The user's default rates for each income source. `30` means 30%. |

`duration` is how long a newly referred business can generate commissions, counted from the start of its attribution. It isn't a payout delay. A business you already referred can have its own terms.

**3. Turn on Partner mode for a team**

Skip this step if you refer on your own.

A partner business is a Whop account whose team refers together. The account is paid the commission on the team's referrals. To make an account a partner business, send `whop_partner_enabled: true` to [`PATCH /accounts/{id}`](https://docs.whop.com/api-reference/accounts/update-account).

```typescript TypeScript theme={null}
await client.accounts.update({
  id: "biz_xxxxxxxxxxxxx",
  whop_partner_enabled: true,
});
```

```python Python theme={null}
client.accounts.update(
    id="biz_xxxxxxxxxxxxx",
    whop_partner_enabled=True,
)
```

The account's `whop_partner_enabled_at` then holds the time Partner mode was turned on.

> [!WARNING]
>
> Partner mode is recorded once. The API rejects `false`, so you can't turn it off through the API. Only a verified Whop Partner can turn it on, and the account's owner must be verified too.

To read the partner business's own default rates, pass its ID as `account_id` when you retrieve the profile. The token needs `company:basic:read` on that business.

## Common errors

| What you see | Why | Fix |
| - | - | - |
| `401` on `POST /partners` | The request has no valid token. | Send the user's OAuth token as a bearer token. |
| `403` on `POST /partners` | The token lacks `partner:create`, or it's an account API key. | Request `partner:create` when the user authorizes your app. |
| `404` on `GET /partners/{id}` | The ID belongs to another user. | Use `me`. You can read only the caller's profile. |
| `403` when turning on Partner mode | The caller or the account's owner isn't a verified Whop Partner. | Check `whop_partner_verified_at` on the partner profile first. |

## Next steps

> [card] [Refer a business](https://docs.whop.com/developer/partners/refer-a-business.md)
>
> Create referral links and request credit for a business already on Whop.

> [card] [Read partner earnings](https://docs.whop.com/developer/partners/read-partner-earnings.md)
>
> List what you referred and what each business earns you.

> [card] [Refer businesses as a partner](https://docs.whop.com/developer/partners/overview.md)
>
> The objects and income sources behind the program.

> [card] [Partners API reference](https://docs.whop.com/api-reference/partners/partner)
>
> Every partner endpoint, with a playground.


## Related topics

- [Refer a Business to Whop](https://docs.whop.com/developer/partners/refer-a-business.md)
- [Refer Businesses as a Partner](https://docs.whop.com/developer/partners/overview.md)
- [Enroll as a Whop Partner](https://docs.whop.com/api-reference/partners/enroll-as-a-whop-partner.md)
