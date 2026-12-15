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

# Sell Software with License Keys

> Issue and validate license keys for software you sell.

Whop creates a license key with each purchase. Your software sends the key to your server, and your server asks Whop whether the key is still valid.

Pick this if your product runs on the customer's machine: a desktop app, a command-line tool, a plugin, or a game. If customers sign in to a web app instead, see the email login path in [SaaS](https://docs.whop.com/supported-business-models/saas.md#email-login-integration).

## Before you begin

* **A product with a price.** Follow [Sell a product](https://docs.whop.com/developer/payments/sell-a-product.md) for a lifetime license, or [Sell a subscription](https://docs.whop.com/developer/payments/sell-a-subscription.md) for one that renews.
* **An API key** kept on your server.
* **A server of your own** that your software can call. The key check can't run inside the software you ship.

> [!WARNING]
>
> Never put your API key in software that customers download. The key can read and change every membership in your business. Your software talks to your server, and only your server talks to Whop.

## Set up license keys

**1. Add the Software app to your product**

[Install the Software app](https://whop.com/apps/app_jHH5YT7jHYQANi/install/) on your product, open the app, and add your software's name and download link. Buyers then see their license key and the download in their orders.

The API returns a membership's `license_key` only when its product includes this app.

**2. Send the key from your software to your server**

When your software starts, ask the customer for their license key once and store it. On each start, send the key and a machine identifier to your own server:

```json theme={null}
{
  "license_key": "WHOP-XXXX-XXXX-XXXX",
  "hwid": "a-stable-id-for-this-machine"
}
```

Use an identifier that stays the same across restarts, so the same machine always sends the same value.

**3. Validate the key with Whop**

[Retrieve Membership](https://docs.whop.com/api-reference/memberships/retrieve-membership.md) accepts a license key in place of a membership ID. Check the membership's `status`, then check which machine the key is bound to.

```typescript TypeScript theme={null}
// Add "past_due" if customers keep access while Whop retries a failed renewal.
const VALID_STATUSES = ["active", "trialing", "completed"];

export async function validateLicense(licenseKey: string, hwid: string) {
  // An unknown key throws a 404 error.
  const membership = await client.memberships.retrieve({ id: licenseKey });

  if (!VALID_STATUSES.includes(membership.status)) {
    return { valid: false, reason: "membership_inactive" };
  }

  const boundHwid = membership.metadata?.hwid;

  if (!boundHwid) {
    // Update merges these keys into the existing metadata.
    await client.memberships.update({ id: membership.id, metadata: { hwid } });
    return { valid: true };
  }

  if (boundHwid !== hwid) {
    return { valid: false, reason: "bound_to_another_machine" };
  }

  return { valid: true };
}
```

```python Python theme={null}
# Add "past_due" if customers keep access while Whop retries a failed renewal.
VALID_STATUSES = {"active", "trialing", "completed"}


def validate_license(license_key: str, hwid: str) -> dict:
    # An unknown key raises a 404 error.
    membership = client.memberships.retrieve(license_key)

    if membership.status not in VALID_STATUSES:
        return {"valid": False, "reason": "membership_inactive"}

    bound_hwid = (membership.metadata or {}).get("hwid")

    if not bound_hwid:
        # Update merges these keys into the existing metadata.
        client.memberships.update(membership.id, metadata={"hwid": hwid})
        return {"valid": True}

    if bound_hwid != hwid:
        return {"valid": False, "reason": "bound_to_another_machine"}

    return {"valid": True}
```

The three outcomes of the machine check:

| Stored `hwid` | Result |
| - | - |
| None yet | Save this machine's `hwid` and grant access. |
| Matches | Grant access. |
| Different | Deny access. The key is in use on another machine until it's reset. |

`completed` means a one-time purchase that keeps access. `active` and `trialing` mean a subscription that's paid or in a free trial.

**4. Reset a key**

Customers can reset their key from their orders. To reset it from your server, [update the membership](https://docs.whop.com/api-reference/memberships/update-membership.md) with an empty metadata object:

```typescript TypeScript theme={null}
await client.memberships.update({ id: "mem_xxxxxxxxxxxxx", metadata: {} });
```

```python Python theme={null}
client.memberships.update("mem_xxxxxxxxxxxxx", metadata={})
```

The next check from any machine binds the key again. Whop sends `membership.updated` when a membership's metadata changes, including when a customer resets their key.

## Test it in the sandbox

Buy your own product in the [sandbox](https://docs.whop.com/developer/guides/sandbox.md) with a [test card](https://docs.whop.com/developer/guides/sandbox.md#test-cards), then check each of these:

* A valid key from a new machine is accepted and bound.
* The same key from a second machine is refused.
* After a reset, the second machine is accepted.
* A key that doesn't exist is refused, without your server returning an error to the customer.
* A canceled subscription's key is refused once the membership is no longer `active`.

## Common errors

| What you see | Why | Fix |
| - | - | - |
| `license_key` is `null` on the membership | The product doesn't include the Software app. | Add the Software app to the product. |
| A `404` when validating | The key doesn't exist, or belongs to another business. | Treat it as an invalid key. |
| A customer is locked out after changing computers | The key is still bound to the old machine. | Have them reset the key, or clear the metadata from your server. |
| A paying customer is refused during a failed renewal | `past_due` isn't in your list of valid statuses. | Add `past_due` if you want a grace period. |
| Keys can be shared between machines | The `hwid` isn't saved on first use. | Save it to the membership's metadata on the first valid check. |
| Clearing the metadata removed your own keys | An empty object clears every key in the metadata. | Keep anything you need elsewhere, or write it back after a reset. |

## Next steps

> [card] [Pause, cancel, or change a subscription](https://docs.whop.com/developer/guides/memberships.md)
>
> Manage the membership behind a license.

> [card] [Webhooks](https://docs.whop.com/developer/guides/webhooks.md)
>
> React when a membership changes without waiting for the next key check.

> [card] [Memberships API](https://docs.whop.com/api-reference/memberships/membership)
>
> Every field on the membership object.

> [card] [Go live with payments](https://docs.whop.com/developer/payments/go-live-with-payments.md)
>
> Move from the sandbox to production.


## Related topics

- [Payments](https://docs.whop.com/developer/payments/overview.md)
- [Migrate from Previous Versions](https://docs.whop.com/developer/api/migrate-from-previous-versions.md)
- [Sell a Product](https://docs.whop.com/developer/payments/sell-a-product.md)
