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

# Cards API

> Cards represent virtual payment cards that spend from an account or user balance.

Cards can be assigned to cardholders and configured with spending limits for controlled spending.

Use the Cards API to issue cards and list the cards of an account or user. You can also set spending limits, freeze or cancel a card, and list its transactions. To show a card's number and CVC, create a card session.

## Endpoints

| Endpoint | Request |
| - | - |
| [List Card Transactions](https://docs.whop.com/api-reference/cards/list-card-transactions.md) | GET `/card_transactions` |
| [Retrieve Card Transaction](https://docs.whop.com/api-reference/cards/retrieve-card-transaction.md) | GET `/card_transactions/{id}` |
| [List Cards](https://docs.whop.com/api-reference/cards/list-cards.md) | GET `/cards` |
| [Retrieve Card](https://docs.whop.com/api-reference/cards/retrieve-card.md) | GET `/cards/{id}` |
| [Create Card](https://docs.whop.com/api-reference/cards/create-card.md) | POST `/cards` |
| [Create Card Session](https://docs.whop.com/api-reference/cards/create-card-session.md) | POST `/cards/{id}/session` |
| [Update Card](https://docs.whop.com/api-reference/cards/update-card.md) | PATCH `/cards/{id}` |

## Read card secrets

A card's number, CVC, and PIN aren't fields on the card. To show them, create a [card session](https://docs.whop.com/api-reference/cards/create-card-session.md). Whop puts the values in a short-lived [Basis Theory](https://basistheory.com) token, and Basis Theory Elements shows them in secure fields. Your own code never sees them.

### Basis Theory public key

Set up Basis Theory Elements with Whop's public key:

```text theme={null}
key_prod_us_pub_3gzPRk4Fuomp1aXof2qYWw
```

You can ship this key in a web page or a mobile app. It can't read card details on its own.

### Show the number and CVC

1. In the browser or app, create a Basis Theory session and send its `nonce` to your server.
2. On your server, check that the person may see this card. Then call Create Card Session with the `nonce`, and return `session.token_id`.
3. In the browser or app, retrieve the token with the session key and put its values in the fields.

```javascript Browser theme={null}
import { basistheory } from "@basis-theory/web-elements";

const bt = await basistheory("key_prod_us_pub_3gzPRk4Fuomp1aXof2qYWw");

const number = bt.createElement("cardNumber", {
	targetId: "card-number",
	readOnly: true,
});
const cvc = bt.createElement("cardVerificationCode", {
	targetId: "card-cvc",
	readOnly: true,
});
await Promise.all([number.mount("#card-number"), cvc.mount("#card-cvc")]);

const { sessionKey, nonce } = await bt.sessions.create();

const response = await fetch("/card-session", {
	method: "POST",
	headers: { "Content-Type": "application/json" },
	body: JSON.stringify({ nonce }),
});
const { token_id } = await response.json();

const token = await bt.tokens.retrieve(token_id, { apiKey: sessionKey });
number.setValue(token.data.number);
cvc.setValue(token.data.cvc);
```

```swift Swift theme={null}
@preconcurrency import BasisTheoryElements
import UIKit

func showCardSecrets(number: CardNumberUITextField, cvc: CardVerificationCodeUITextField) {
    let publicKey = "key_prod_us_pub_3gzPRk4Fuomp1aXof2qYWw"

    BasisTheoryElements.createSession(apiKey: publicKey) { @Sendable session, _ in
        guard let nonce = session?.nonce, let sessionKey = session?.sessionKey else { return }

        // Send the nonce to your server and get the token ID back.
        fetchTokenId(nonce: nonce) { @Sendable tokenId in
            BasisTheoryElements.getTokenById(id: tokenId, apiKey: sessionKey) { @Sendable token, _ in
                let data = token?.data
                DispatchQueue.main.async {
                    number.isUserInteractionEnabled = false
                    cvc.isUserInteractionEnabled = false
                    number.setValue(elementValueReference: data?.number?.elementValueReference)
                    cvc.setValue(elementValueReference: data?.cvc?.elementValueReference)
                }
            }
        }
    }
}
```

```kotlin Kotlin theme={null}
import com.basistheory.elements.model.ElementValueReference
import com.basistheory.elements.service.BasisTheoryElements
import com.basistheory.elements.view.CardNumberElement
import com.basistheory.elements.view.CardVerificationCodeElement

val bt = BasisTheoryElements.builder()
    .apiKey("key_prod_us_pub_3gzPRk4Fuomp1aXof2qYWw")
    .build()

suspend fun showCardSecrets(number: CardNumberElement, cvc: CardVerificationCodeElement) {
    val session = bt.createSession()

    // Send the nonce to your server and get the token ID back.
    val tokenId = fetchTokenId(session.nonce)

    val token = bt.getToken(tokenId, session.sessionKey)
    val data = token.data as Map<*, *>
    number.isEditable = false
    cvc.isEditable = false
    number.setValueRef(data["number"] as ElementValueReference)
    cvc.setValueRef(data["cvc"] as ElementValueReference)
}
```

```bash Server theme={null}
curl https://api.whop.com/api/v1/cards/icrd_xxxxxxxxxxxxx/session \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "account_id": "biz_xxxxxxxxxxxxxx", "nonce": "NONCE_FROM_THE_BROWSER" }'
```

The Swift and Kotlin examples use Basis Theory's [iOS](https://developers.basistheory.com/docs/guides/collect/collect-data-with-ios) and [Android](https://developers.basistheory.com/docs/guides/collect/collect-data-with-android) SDKs.

### Limits

* The card must be `active`.
* The session and the token expire after 3 minutes. Create a new session each time you show the card.
* The token holds the PIN only when the cardholder makes the request, for example with their own OAuth token. An account API key doesn't get it. `session.pin_included` tells you whether the PIN is there.
* Card sessions don't work in the sandbox yet. Create Card Session returns a `503` there.

## Attributes

**id** `string` *required*

Card ID, prefixed `icrd_`.

**billing** `object | null` *required*

The billing address.

> [accordion] Properties
>
> **city** `string | null` *required*
>
> Billing city.
>
> **country\_code** `string | null` *required*
>
> Billing country code.
>
> **line1** `string | null` *required*
>
> Street address line 1.
>
> **line2** `string | null` *required*
>
> Street address line 2.
>
> **postal\_code** `string | null` *required*
>
> Billing postal code.
>
> **region** `string | null` *required*
>
> Billing region or state.

**canceled\_at** `string | null` *required*

When the card was canceled.

**created\_at** `string | null` *required*

When the card was created.

**digital\_wallets** `string[] | null` *required*

The digital wallets the card has been added to. List Cards, Update Card, and webhook payloads return `null`, as does Retrieve Card when the wallets cannot be retrieved.

Available options: `apple_pay`, `google_pay`

**expiration\_month** `string | null` *required*

Card expiration month.

**expiration\_year** `string | null` *required*

Card expiration year.

**issued** `boolean` *required*

`true` once the issuer has issued the card. `false` for an invited card still
waiting on its cardholder's onboarding or review, or one the issuer declined;
it has no card number until it is issued.

**last4** `string | null` *required*

Last four digits of the card number. `null` for pending invitation cards.

**limit** `object | null` *required*

The spending limit configuration.

> [accordion] Properties
>
> **amount** `number` *required*
>
> The limit amount in dollars.
>
> **frequency** `string` *required*
>
> The window the limit amount applies to. `per_transaction` caps each individual authorization and is what a limit set with `transaction_limit` reports.
>
> Available options: `daily`, `weekly`, `monthly`, `one_time`, `per_transaction`

**name** `string | null` *required*

Card display name.

**object** `string` *required*

**spent\_last\_month** `integer | null` *required*

Total spend in the last 30 days, in cents.

**status** `string | null` *required*

The card status. `frozen` cards decline every purchase until unfrozen. `invited`, `pending` and `manual_review` mean the card is waiting for the cardholder to finish onboarding or review. `denied` means the issuer declined the cardholder, so the card will never be issued.

Available options: `active`, `frozen`, `canceled`, `invited`, `pending`, `manual_review`, `denied`

**type** `string | null` *required*

The card type.

Available options: `virtual`, `physical`

**user\_id** `string | null` *required*

Cardholder user ID, prefixed `user_`, when assigned.

```json Card theme={null}
{
	"id": "icrd_xxxxxxxxxxxxx",
	"billing": {
		"city": "New York",
		"country_code": "US",
		"line1": "123 Spring Street",
		"line2": "Suite 4",
		"postal_code": "10012",
		"region": "NY"
	},
	"canceled_at": null,
	"created_at": "2026-06-01T12:00:00Z",
	"digital_wallets": ["apple_pay"],
	"expiration_month": "12",
	"expiration_year": "2029",
	"issued": true,
	"last4": "4242",
	"limit": {
		"amount": 500,
		"frequency": "daily"
	},
	"name": "Operations Card",
	"object": "card",
	"spent_last_month": 12500,
	"status": "active",
	"type": "virtual",
	"user_id": "user_xxxxxxxxxxxxx"
}
```


## Related topics

- [Card Transaction (Legacy API)](https://docs.whop.com/api-reference/legacy/card-transactions/card-transaction.md)
- [Card Transaction Completed (Legacy API)](https://docs.whop.com/api-reference/legacy/card-transactions/card-transaction-completed.md)
- [Card Transaction Updated (Legacy API)](https://docs.whop.com/api-reference/legacy/card-transactions/card-transaction-updated.md)
