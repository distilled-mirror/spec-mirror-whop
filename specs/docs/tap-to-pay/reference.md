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

# Tap to Pay SDK Reference

> All public types and members of the WhopTTP Swift package: TapToPay, its phases, payments, readiness, environments, and errors.

`import WhopTTP` adds all the types on this page.

## `TapToPayCheckout`

```swift theme={null}
public struct TapToPayCheckout: View
```

The full-screen checkout. It opens the Apple screen for Tap to Pay on iPhone when it appears, and it shows the progress, the result, a receipt by email, and Whop's footer. Refer to [Use the checkout](https://docs.whop.com/tap-to-pay/accept-payments.md#use-the-checkout).

```swift theme={null}
TapToPayCheckout(_ tapToPay: TapToPay, sale: Sale, email: String? = nil, metadata: [String: String] = [:], appearance: Appearance = Appearance(), onFinish: @escaping @MainActor (Outcome) -> Void)
```

| Type | Values |
| - | - |
| `Sale` | `.variant(id:price:)`, `.amount(_:currency:)`, `.payment(id:total:)` |
| `Outcome` | `.paid(TapToPayPayment)`, `.cancelled`, `.failed(TapToPayError)` |
| `Appearance` | `accentColor: Color?` for the main button, `merchantLogo: Image?` for the card |

## `WhopTapToPayFooter`

```swift theme={null}
public struct WhopTapToPayFooter: View
```

Whop's footer with the buyer terms. `TapToPayCheckout` shows it. On your own screens, it must be visible when you call `charge`, or `charge` throws `.brandingNotShown`.

## `TapToPay`

```swift theme={null}
@MainActor @Observable
public final class TapToPay
```

Accepts Tap to Pay payments for one Whop account. Its state updates on the main actor. Thus, SwiftUI observes it directly.

### Create an instance

```swift theme={null}
public convenience nonisolated init(
    accountID: String,
    environment: TapToPayEnvironment = .production,
    tokenProvider: @escaping TokenProvider
)
```

**accountID** `String` *required*

The account of the seller, `biz_…`. Tokens from `tokenProvider` must be for this account.

**environment** `TapToPayEnvironment` (default: .production)

Production or sandbox. Refer to [`TapToPayEnvironment`](#taptopayenvironment).

**tokenProvider** `TokenProvider` *required*

Returns an access token for `accountID`, with the `payment:charge` and `payment:basic:read` scopes. The SDK calls it before its first request. The SDK calls it again only when Whop rejects the current token. Refer to [Authentication](https://docs.whop.com/tap-to-pay/authentication.md).

```swift theme={null}
public typealias TokenProvider = @Sendable () async throws -> String
```

### `checkout(_:email:metadata:appearance:from:)`

```swift theme={null}
@discardableResult
public func checkout(
    _ sale: TapToPayCheckout.Sale,
    email: String? = nil,
    metadata: [String: String] = [:],
    appearance: TapToPayCheckout.Appearance = TapToPayCheckout.Appearance(),
    from presenter: UIViewController? = nil
) async -> TapToPayCheckout.Outcome
```

Presents `TapToPayCheckout` full screen over `presenter`, or over the top view controller of the key window, and returns its outcome after the checkout closes. It returns `.failed` with `.busy` if a different checkout already shows, and `.failed` with `.unknown` if no view controller is available. If you cancel the calling `Task`, the sale stops. Refer to [Present the checkout from code](https://docs.whop.com/tap-to-pay/accept-payments.md#present-the-checkout-from-code).

### Charge methods

> [!WARNING]
>
> Version 1.3 deprecates calling `charge` from your own screens, and version 2.0 removes it. Use `checkout(_:)` or `TapToPayCheckout`.

```swift theme={null}
public func charge(
    variantID: String,
    email: String? = nil,
    metadata: [String: String] = [:]
) async throws(TapToPayError) -> TapToPayPayment

public func charge(
    _ amount: Decimal,
    currency: String,
    email: String? = nil,
    metadata: [String: String] = [:]
) async throws(TapToPayError) -> TapToPayPayment
```

Creates a payment, connects the reader if necessary, and reads the card. Returns when Whop has the result. The SDK voids a payment if the reader did not get the card.

**variantID** `String` *required*

The variant to sell. Whop charges the price of the variant.

**amount** `Decimal` *required*

The amount in major units, for example `25` or `Decimal(string: "49.99")!`.

**currency** `String` *required*

A three-letter currency code, for example `"usd"`. You can use upper case or lower case.

**email** `String?` (default: nil)

The email of the buyer. Whop attaches the purchase to that buyer and sends a receipt by email. If the value is `nil` or an empty string, you can use [`attachBuyer`](https://docs.whop.com/tap-to-pay/accept-payments#send-a-receipt-after-the-payment) later.

**metadata** `[String: String]` (default: \[:])

Your key-value data. Whop saves it on the payment as `metadata`.

### `charge(paymentID:)`

> [!WARNING]
>
> Version 1.3 deprecates calling `charge` from your own screens, and version 2.0 removes it. Use `checkout(_:)` or `TapToPayCheckout`.

```swift theme={null}
public func charge(paymentID: String) async throws(TapToPayError) -> TapToPayPayment
```

Reads the card for a `card_present` payment that your server created with [Create Payment](https://docs.whop.com/api-reference/payments/create-payment.md). Then it returns when Whop has the result. The payment must be part of the account of this `TapToPay` and must wait for a card. If not, the method throws `.invalidPayment` before the reader starts. The SDK voids the payment if the reader started but did not get the card. The result has `canAttachBuyer` set to `false`. Refer to [Charge a payment from your server](https://docs.whop.com/tap-to-pay/accept-payments.md#charge-a-payment-from-your-server).

**paymentID** `String` *required*

The Whop payment ID, `pay_…`, that your server got from Create Payment.

### `attachBuyer(email:to:)`

```swift theme={null}
public func attachBuyer(email: String, to payment: TapToPayPayment) async throws(TapToPayError)
```

Gives the purchase to the buyer with this email and sends the receipt to the buyer. You can use it one time, on a payment that this instance charged without an email, while the app runs. In other conditions, it throws `.invalidPayment`.

### `readiness()`

```swift theme={null}
public func readiness() async throws(TapToPayError) -> TapToPayReadiness
```

Reads if the account can use Tap to Pay on iPhone. Refer to [Onboard accounts](https://docs.whop.com/tap-to-pay/onboarding.md).

### `prepare()`

```swift theme={null}
public func prepare() async throws(TapToPayError)
```

Connects the reader before a sale. Thus, the Tap to Pay screen shows sooner. On the first connection on a device, iOS shows the Apple terms for Tap to Pay on iPhone. `charge` connects automatically, thus this call is optional. Refer to [Prepare the reader](https://docs.whop.com/tap-to-pay/payment-screen.md#prepare-the-reader).

### `hasAcceptedTerms()`

```swift theme={null}
public func hasAcceptedTerms() async throws(TapToPayError) -> Bool
```

Tells if the merchant accepted the Apple terms for Tap to Pay on iPhone for this account on this iPhone. If the value is `false`, `prepare()` shows the terms. It does not change `phase`. While a charge or `prepare()` runs, it throws `.busy`. Refer to [Check the terms](https://docs.whop.com/tap-to-pay/payment-screen.md#check-the-terms).

### `presentContent(_:from:)`

```swift theme={null}
public static func presentContent(
    _ topic: ProximityReaderDiscovery.Topic = .payment(.howToTap),
    from presenter: UIViewController? = nil
) async throws(TapToPayError)
```

Shows the Apple merchant education for Tap to Pay on iPhone. By default, it shows how to take a payment. It runs on the main actor and does not use an account. Refer to [Show the payment guide](https://docs.whop.com/tap-to-pay/payment-screen.md#show-the-payment-guide).

**topic** `ProximityReaderDiscovery.Topic` (default: .payment(.howToTap))

The content to show. To give a value, add `import ProximityReader`.

**presenter** `UIViewController?` (default: nil)

The view controller to show the guide from. If the value is `nil`, the SDK uses the top view controller of the key window.

### `cancel()`

```swift theme={null}
public nonisolated func cancel()
```

Stops the charge or `prepare()` that this instance runs. That call then throws `.cancelled`. If no charge runs, `cancel()` does nothing. If you cancel the `Task` that called `charge`, the result is the same.

### State

**phase** `TapToPay.Phase`

The current step of the charge or `prepare()` that runs. The value is `.idle` when no operation runs.

**isBusy** `Bool`

`true` when `phase` is not `.idle`.

**isAuthorizing** `Bool`

`true` while Whop confirms a card that the reader read, after the Apple Tap to Pay screen closes. Show your own progress at this time.

**lastError** `TapToPayError?`

The error from the last charge that failed. The SDK clears it when the next charge starts.

**isSupported** `Bool`

`true` if this device can use Tap to Pay with this SDK. It is `nonisolated`. Thus, you can read it from all threads.

## `TapToPay.Phase`

```swift theme={null}
public enum Phase: Sendable, Equatable {
    case idle
    case connecting
    case updatingReader(progress: Double)
    case waitingForCard
    case processing
}
```

| Case | Meaning |
| - | - |
| `idle` | No charge runs. |
| `connecting` | A charge started, and the reader connects. |
| `updatingReader(progress:)` | The reader installs an update. `progress` increases from `0` to `1`. |
| `waitingForCard` | iOS shows its Tap to Pay screen. |
| `processing` | The reader has the card, and Whop confirms the payment. |

## `TapToPayPayment`

```swift theme={null}
public struct TapToPayPayment: Sendable, Equatable
```

**id** `String`

The Whop payment ID, `pay_…`.

**status** `TapToPayPayment.Status`

The result of the payment.

**Status cases**

**succeeded**

Whop collected the payment.

**requiresCapture**

The card authorization holds the funds, and the payment must have a capture.

**total** `TapToPayAmount?`

The amount of the charge, or `nil` if Whop did not return an amount.

**TapToPayAmount properties**

**amount** `Decimal`

The amount in major units.

**currency** `String`

The upper-case currency code, for example `USD`.

**canAttachBuyer** `Bool`

`true` when you charged without an email and did not attach a buyer after the charge.

**card** `TapToPayCard?`

The card that the buyer tapped, or `nil` if the reader did not report it.

**TapToPayCard properties**

**brand** `String`

The lowercase ID of the card network, for example `visa` or `eftpos_au`.

**brandName** `String`

The name of the network for a receipt, for example `Visa`.

**last4** `String`

The last four digits of the card.

For SwiftUI previews and tests, the types have a public `init`: `TapToPayPayment(id:status:total:canAttachBuyer:card:)`, `TapToPayCard(brand:last4:)` and `TapToPayAmount(amount:currency:)`.

## `TapToPayReadiness`

```swift theme={null}
public struct TapToPayReadiness: Sendable, Equatable
```

**status** `TapToPayReadiness.Status`

Tells if the account can use Tap to Pay.

**Status cases**

**active**

The account can accept payments.

**needsOnboarding**

The account is eligible, but Tap to Pay is not active.

**pending**

Whop enables card payments on the account.

**unsupported**

The account cannot use Tap to Pay on iPhone.

**supportedCountries** `[String]`

Two-letter codes of the countries where Tap to Pay on iPhone is available.

It also has a public `init`, `TapToPayReadiness(status:supportedCountries:)`.

## `TapToPayEnvironment`

```swift theme={null}
public enum TapToPayEnvironment: String, Sendable, CaseIterable {
    case production
    case sandbox
}
```

| Case | API host |
| - | - |
| `production` | `https://api.whop.com` |
| `sandbox` | `https://sandbox-api.whop.com` |

## `TapToPayError`

```swift theme={null}
public struct TapToPayError: Error, Sendable, Equatable, LocalizedError
```

**code** `TapToPayError.Code`

The type of failure.

**Code cases**

`unsupportedDevice`, `readerIncompatible`, `notPrepared`, `busy`, `invalidCredentials`, `credentialsUnavailable`, `invalidPayment`, `requestFailed`, `termsNotAccepted`, `passcodeRequired`, `cancelled`, `declined`, `outcomeUnknown`, `network`, `readerUnavailable`, `brandingNotShown`, `unknown`. Refer to [Handle errors](https://docs.whop.com/tap-to-pay/errors.md) for each code.

**message** `String`

An English description that you can show. `errorDescription` returns the same text.

**underlyingCode** `Int?`

The HTTP status for a refused request, or the numeric code of the reader for a reader failure.

**paymentID** `String?`

The Whop payment that the error is about, after Whop created a payment.

`TapToPayError.Code` is a `String`-backed enum. Thus, `error.code.rawValue` gives a name that does not change, for logs. A token provider can use the public `init`, `TapToPayError(code:message:underlyingCode:paymentID:)`, to throw an error. The SDK gives you that error without a change.


## Related topics

- [Authenticate the Tap to Pay SDK](https://docs.whop.com/tap-to-pay/authentication.md)
- [Handle Tap to Pay Errors](https://docs.whop.com/tap-to-pay/errors.md)
- [Tap to Pay SwiftUI Example](https://docs.whop.com/tap-to-pay/example-app.md)
