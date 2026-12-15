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

# Accept Tap to Pay Payments

> Take Tap to Pay payments with the Whop checkout. Sell a variant, a custom amount, or a payment that your server created.

## Use the checkout

`TapToPayCheckout` is the checkout to use. It is a full-screen SwiftUI view. When it appears, it opens the Apple screen for Tap to Pay on iPhone. Then it shows the progress of the reader, the result, and a receipt option. Whop's footer with the buyer terms shows on each screen. Show the checkout when you know the final amount:

```swift theme={null}
.fullScreenCover(isPresented: $isCharging) {
    TapToPayCheckout(tapToPay, sale: .variant(id: "plan_xxxxxxxxxxxxx")) { outcome in
        isCharging = false
        if case let .paid(payment) = outcome { print(payment.id) }
    }
}
```

`onFinish` runs one time, with one of these outcomes:

| `Outcome` | When |
| - | - |
| `.paid(payment)` | The buyer paid, and the seller tapped **Done**. |
| `.cancelled` | The seller cancelled before the reader read the card. |
| `.failed(error)` | The payment failed, and the seller tapped **Close**. Offer a different way to pay. |

On the failure screen, **Try again** starts the sale again. `Outcome` is `@frozen`. Thus, a `switch` on it needs no `@unknown default`.

The checkout looks like the Apple Tap to Pay screen. The business name and the amount are on a card in the same location. Thus, nothing moves when the Apple screen opens and closes. Whop gives the business name, and the Apple screen shows the same name. The checkout runs one sale at a time.

![The checkout before the tap: Preparing Tap to Pay on iPhone, a card with the business icon, Pay Lumen Café and \$17.25, a round cancel button, and the Whop footer](https://mintcdn.com/whop/3rY9I3Zk_X996iFF/images/tap-to-pay/checkout-ready-to-tap.png?fit=max\&auto=format\&n=3rY9I3Zk_X996iFF\&q=85\&s=0f42a091ec4ad24b8ab68a42ef70afd5)

![The checkout after the payment: Payment received with Visa •••• 3161, the same card, Email receipt and Done buttons, and the Whop footer](https://mintcdn.com/whop/3rY9I3Zk_X996iFF/images/tap-to-pay/checkout-approved.png?fit=max\&auto=format\&n=3rY9I3Zk_X996iFF\&q=85\&s=6768d47b669e7f77a9772870a58b9a19)

`Appearance(accentColor:merchantLogo:)` sets the color of the main button and puts your logo on the card:

```swift theme={null}
TapToPayCheckout(
    tapToPay,
    sale: .variant(id: "plan_xxxxxxxxxxxxx"),
    appearance: .init(accentColor: .indigo, merchantLogo: Image("Logo"))
) { outcome in
    isCharging = false
}
```

## Select the sale

| `sale` | Use for | Source of the price |
| - | - | - |
| `.variant(id:price:)` | A variant on Whop. Examples are memberships and passes. | The variant on Whop |
| `.amount(_:currency:)` | A one-time payment without a product. Examples are tips and custom prices. | Your app |
| `.payment(id:total:)` | A payment that your server created and approved before the tap. | Your server |

`price` and `total` are optional. If you know the amount, give it as a `TapToPayAmount`. Then the checkout shows the amount before Whop replies.

### Sell a variant

Give the ID of the variant. Whop charges the price of the variant.

```swift theme={null}
TapToPayCheckout(tapToPay, sale: .variant(id: "plan_xxxxxxxxxxxxx")) { outcome in }
```

Find variant IDs in the dashboard or with [List Variants](https://docs.whop.com/api-reference/variants/list-variants.md). The variant must be part of the account that you gave to `TapToPay`. Its price must be in the currency of the country of the business address of the account. Whop refuses a variant with a different currency with `.requestFailed`.

### Sell a custom amount

Give the amount as a `Decimal` in major units. Also give a three-letter currency code:

```swift theme={null}
TapToPayCheckout(tapToPay, sale: .amount(Decimal(string: "49.99")!, currency: "usd")) { outcome in }
```

> [!WARNING]
>
> Make amounts with cents from a string, as in this example, or from integers. `Decimal(49.99)` uses a `Double`, and the result can be `49.990000000000002`. Literals are safe for whole numbers: `.amount(25, currency: "usd")`. The SDK sends the amount in the whole minor units of the currency. It removes a smaller fraction and does not round up.

The currency code can be in upper case or lower case. Use the currency of the country of the business address of the account, as shown in [Supported countries](https://docs.whop.com/tap-to-pay/supported-countries.md). Whop refuses other currencies with `.requestFailed`.

### Sell a payment from your server

Use this sale when your server must examine a sale before the buyer taps. For example, your server makes sure that the seller can sell that amount. Your server creates the payment. Then the app gives the payment ID to the checkout, and the SDK reads the card.

**1. Your server creates the payment**

Call [Create Payment](https://docs.whop.com/api-reference/payments/create-payment.md) with your API key. The key must have `payment:charge` on the account. Set `payment_method` to `card_present`. Sell a variant with `variant_id`, or an amount with an inline `variant`:

```js theme={null}
// Node 18+. WHOP_API_KEY never leaves your server.
export async function createTapToPayPayment(accountId, orderId) {
  const response = await fetch("https://api.whop.com/api/v1/payments", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.WHOP_API_KEY}`,
      "Content-Type": "application/json",
      "Idempotency-Key": orderId,
    },
    body: JSON.stringify({
      account_id: accountId,
      variant: { billing_type: "one_time", currency: "usd", initial_price: 49.99 },
      metadata: { order_id: orderId },
      payment_method: { type: "card_present", card_present: { platform: "ios" } },
    }),
  });
  if (!response.ok) throw new Error(`Whop returned ${response.status}: ${await response.text()}`);
  return (await response.json()).id;
}
```

Your server returns the payment ID, `pay_…`, to the app.

**2. The app shows the checkout for the payment**

```swift theme={null}
let paymentID = try await yourServer.createPayment(orderID: "ord_1042")
let outcome = await tapToPay.checkout(.payment(id: paymentID))
```

**3. Your server examines the result**

Read the payment with [Retrieve Payment](https://docs.whop.com/api-reference/payments/retrieve-payment.md), or use the `payment.succeeded` webhook.

The payment must be part of the account that you gave to `TapToPay`, and it must wait for a card. If not, the checkout fails with `.invalidPayment` before the reader starts. In this condition, the SDK does not change the payment.

Your server sets the email and the metadata when it creates the payment. Thus, the checkout ignores `email` and `metadata` for a `.payment` sale, and it does not offer a receipt. To attach a buyer after the payment, call [Attach a buyer to an in-person payment](https://docs.whop.com/api-reference/payments/attach-a-buyer-to-an-in-person-payment.md) from your server.

## Send a receipt

If you know the email of the buyer before the tap, give it to the checkout. Whop attaches the purchase to that buyer and sends a receipt by email:

```swift theme={null}
TapToPayCheckout(
    tapToPay,
    sale: .variant(id: "plan_xxxxxxxxxxxxx"),
    email: "buyer@example.com"
) { outcome in }
```

If you do not give an email, the paid screen shows **Email receipt**. The seller types the email of the buyer. Then Whop attaches the purchase to that buyer and sends the receipt. If the request fails, the checkout shows the error, and the seller can try again. If you give an email, or if the sale is a `.payment`, the checkout does not show this button. An empty string is the same as no email.

## Add metadata

`metadata` is a `[String: String]` dictionary that Whop saves on the payment:

```swift theme={null}
TapToPayCheckout(
    tapToPay,
    sale: .variant(id: "plan_xxxxxxxxxxxxx"),
    metadata: ["order_id": "ord_1042", "location": "east-austin-van"]
) { outcome in }
```

Whop returns it as `metadata` on the payment from [Retrieve Payment](https://docs.whop.com/api-reference/payments/retrieve-payment.md). Use it to find the sale in your records. For a `.payment` sale, your server gives `metadata` when it creates the payment.

## Read the result

`.paid` contains a `TapToPayPayment`. The checkout returns it only when Whop has the result of the payment. If the issuer declines the card or a different failure occurs, the checkout shows the failure screen. Refer to [Handle errors](https://docs.whop.com/tap-to-pay/errors.md).

| Property | Type | Meaning |
| - | - | - |
| `id` | `String` | The Whop payment ID, `pay_…`. Use it with the [Payments API](https://docs.whop.com/api-reference/payments/retrieve-payment.md). |
| `status` | `TapToPayPayment.Status` | `.succeeded`: Whop collected the payment. `.requiresCapture`: the card authorization holds the funds, and the payment must have a capture. Payments from the SDK usually return `.succeeded`. |
| `total` | `TapToPayAmount?` | The amount of the payment. `amount` is a `Decimal`, and `currency` is an upper-case code, for example `USD`. The value is `nil` if Whop did not return an amount. |
| `canAttachBuyer` | `Bool` | `true` if the payment has no buyer and the checkout can send a receipt. |
| `card` | `TapToPayCard?` | The card that the buyer tapped: `brandName`, for example `Visa`, and `last4`. The value is `nil` if the reader did not report it. |

```swift theme={null}
if case let .paid(payment) = outcome, let total = payment.total {
    print("Paid \(total.amount.formatted(.currency(code: total.currency)))")
}
```

## Present the checkout from code

A view controller, or other code, shows the same checkout with one call. `checkout` shows the checkout full screen over the view controller that you give. If you do not give one, it uses the top view controller of the key window. It returns the outcome after the checkout closes:

```swift theme={null}
switch await tapToPay.checkout(.variant(id: "plan_…"), from: self) {
case let .paid(payment): showReceipt(for: payment)
case .cancelled: break
case let .failed(error): showError(error)
}
```

* `checkout` takes the same `sale`, `email`, `metadata`, and `appearance` as `TapToPayCheckout`.
* Only one checkout shows at a time. A second call returns `.failed` with `.busy`.
* If no view controller is available, `checkout` returns `.failed` with `.unknown`.
* If you cancel the `Task` that called `checkout`, the sale stops, and `checkout` returns `.cancelled`. If the buyer already paid, `checkout` returns `.paid`.

## What happens during a sale

**1. Whop creates the payment**

Whop creates the payment for the variant or amount that you gave. The payment contains your email and metadata. For a `.payment` sale, your server did this step, and the SDK makes sure that the payment is part of the account.

**2. The reader connects**

This step occurs only on the first sale, or after the reader disconnects. On the first sale on a device, iOS tells the seller to accept the Apple terms for Tap to Pay on iPhone. The reader can also install an update at this time.

**3. The buyer taps**

iOS shows its Tap to Pay screen. iOS reads the card, phone, or watch.

**4. Whop confirms the result**

The SDK waits until Whop records the result. Then the checkout shows the result.

Sometimes a sale stops before the reader gets the card. For example, the seller cancels, the `Task` ends, or an error occurs. Then the SDK voids the payment. This is also true for a payment that your server created, after the SDK starts to read the card. Thus, the payment does not stay open, and it does not keep the stock of the variant.

## Build your own screens (deprecated)

> [!WARNING]
>
> Version 1.3 deprecates `charge` on your own screens, and version 2.0 removes it. Use `checkout(_:)` or `TapToPayCheckout`.

To move a `charge` call, replace it with `checkout`. The Whop checkout then shows the reader, the result, and the receipt:

| 1.2 call, deprecated in 1.3 | 1.3 call |
| - | - |
| `charge(variantID: "plan_…", email: email, metadata: metadata)` | `checkout(.variant(id: "plan_…"), email: email, metadata: metadata)` |
| `charge(5, currency: "usd", email: email, metadata: metadata)` | `checkout(.amount(5, currency: "usd"), email: email, metadata: metadata)` |
| `charge(paymentID: "pay_…")` | `checkout(.payment(id: "pay_…"))` |

Until version 2.0, you can call `charge` on `TapToPay` from your own screens. Two conditions apply:

* **Whop's footer must be on the screen when you call `charge`.** Put `WhopTapToPayFooter()` on that screen. It must be in a window, not hidden, not transparent, and not off the screen. If it is not, `charge` throws `.brandingNotShown`, and Whop does not create a payment. `TapToPayCheckout` shows the footer. Thus, the checkout never fails with this error.
* **Your screens must follow the Apple guidelines for Tap to Pay on iPhone.** Open the Apple screen immediately when the sale starts. Show progress while Whop authorizes the payment. Offer a receipt. After a failure, offer a different way to pay. Refer to [Build the payment screen](https://docs.whop.com/tap-to-pay/payment-screen.md).

| `checkout` sale | Deprecated call |
| - | - |
| `.variant(id:)` | `charge(variantID:email:metadata:)` |
| `.amount(_:currency:)` | `charge(_:currency:email:metadata:)` |
| `.payment(id:)` | `charge(paymentID:)` |

Each `charge` method returns a `TapToPayPayment` when Whop has the result. If the payment fails, it throws a `TapToPayError`. Only one charge can run on a device at a time. A second `charge` throws `.busy`.

### Send a receipt after the payment

On your own screens, call `attachBuyer(email:to:)` with the payment that `charge` returned:

```swift theme={null}
let payment = try await tapToPay.charge(variantID: "plan_xxxxxxxxxxxxx")

if payment.canAttachBuyer {
    try await tapToPay.attachBuyer(email: "buyer@example.com", to: payment)
}
```

Whop gives the purchase to the buyer with that email. Whop also sends the receipt to the buyer.

> [accordion] When you can attach a buyer
>
> You can attach a buyer one time for each payment. You can do this only when these conditions are true:
>
> * The payment has no email. Thus, `canAttachBuyer` is `true`.
> * The same `TapToPay` instance took the payment, in the same app session.
>
> In all other conditions, the SDK throws `.invalidPayment`. The instance keeps its attachable payments only in memory. Thus, the instance loses them when the app stops. If the request fails, for example with `.network`, the payment stays attachable. Then you can call `attachBuyer` again.

> [accordion] Attach a buyer from your server
>
> The SDK calls [Attach a buyer to an in-person payment](https://docs.whop.com/api-reference/payments/attach-a-buyer-to-an-in-person-payment.md). Your server can also call this endpoint with the payment ID. Do this if the email comes to a location that is not the app.

## Next steps

> [card] [Build the payment screen](https://docs.whop.com/tap-to-pay/payment-screen.md)
>
> Prepare the reader, examine the account, and show the Apple guide.

> [card] [Handle errors](https://docs.whop.com/tap-to-pay/errors.md)
>
> Declines, network failures, and payments with an unknown result.


## Related topics

- [Build the Tap to Pay Payment Screen](https://docs.whop.com/tap-to-pay/payment-screen.md)
- [Tap to Pay SDK Reference](https://docs.whop.com/tap-to-pay/reference.md)
- [Onboard Accounts to Tap to Pay](https://docs.whop.com/tap-to-pay/onboarding.md)
