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

# Request the Tap to Pay on iPhone Entitlement

> Get the Apple entitlement for Tap to Pay on iPhone.

An app cannot read cards with Tap to Pay on iPhone until Apple gives your team the Tap to Pay on iPhone entitlement. Apple gives it in two stages. First, a development entitlement lets you build and test on your devices. Then, a distribution entitlement lets you use TestFlight and the App Store. Request the development entitlement immediately when you start. Without it, you cannot do a test payment on an iPhone.

> [!NOTE]
>
> Only the Account Holder of an organization Apple Developer account can request the entitlement. Individual accounts cannot request it. The Admin and Developer roles on an organization account also cannot request it.

| | Development entitlement | Distribution entitlement |
| - | - | - |
| **Use** | Build and run on the registered devices of your team | Release through TestFlight and the App Store |
| **When to request** | Before you write code | After your app meets the Apple requirements for Tap to Pay |
| **How to request** | The Apple entitlement request form | A reply to the Apple email that gave the development entitlement |
| **Apple examines** | Your request form | Recordings of your app and a completed requirements checklist |
| **Usual time** | One to two business days | One to two weeks, frequently with one or two rounds of feedback |

## Request the development entitlement

**1. Sign in as the Account Holder**

Sign in to [developer.apple.com](https://developer.apple.com/account) with the Apple Account of the Account Holder.

**2. Open the request form**

Open the [Tap to Pay on iPhone Entitlement Request Form](https://developer.apple.com/contact/request/tap-to-pay-on-iphone/). The [Tap to Pay on iPhone developer page](https://developer.apple.com/tap-to-pay/) has a link to it.

**3. Complete and submit the form**

Refer to [What to enter in the form](#what-to-enter-in-the-form). Apple sends its decision to the Account Holder by email, with a case ID. Keep that email. Later, you reply to it for the distribution entitlement.

When Apple approves the request, Apple adds the entitlement to your team as a managed capability.

## What to enter in the form

Apple shows the form only to an Account Holder after sign-in. The fields in this table come from guides that payment providers published, not from Apple. Thus, the form that you see can be different.

| Field | What to enter |
| - | - |
| Payment service provider | Stripe (Whop works with multiple payment processors, including Stripe). |
| Organization, name, and email | The legal name of your organization, and the name and email of the Account Holder. |
| App | The explicit bundle ID of your app, for example `com.example.pos`. Do not use a wildcard ID. |
| Distribution | App Store, Apple Business Manager, or both. |
| Merchant onboarding | Describe how merchants are onboarded in your app. |
| Countries or regions | All countries where your sellers will accept payments, in the sequence of your launch plan. Select only countries in the [Whop list](https://docs.whop.com/tap-to-pay/supported-countries.md). |

## App ID and provisioning profile setup

After Apple gives the entitlement, enable it for your App ID.

**1. Enable the capability**

1. In [Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/identifiers/list), select the identifier of your app.
2. Open the **Additional Capabilities** tab.
3. Enable **Tap to Pay on iPhone**.
4. Save the change.

**2. Regenerate the provisioning profile**

Your old profiles do not include the new capability. With automatic signing, Xcode gets a new profile on the next build. With manual signing, create a new profile for the App ID. Then, in Xcode, open **Signing & Capabilities** and select **Download Profile**.

**3. Add the entitlements key**

Add this key to the `.entitlements` file of your app target:

```xml YourApp.entitlements theme={null}
<key>com.apple.developer.proximity-reader.payment.acceptance</key>
<true/>
```

After Apple gives the distribution entitlement, do these steps again. Your distribution provisioning profile must also include the entitlement.

## Request the distribution entitlement

TestFlight and the App Store require the distribution entitlement. Before Apple gives it, Apple examines the Tap to Pay screens and procedures of your app. That review is a separate step, before the App Store review.

**1. Read the Apple requirements**

The Apple email for the development entitlement has links to the Tap to Pay app requirements and to a requirements checklist. Make your app agree with these requirements from the start. Complete the checklist while you work.

**2. Record three flows**

Record your app with a second phone. iOS screen recording does not record the Apple Tap to Pay screen.

* **New seller:** sign-up, approval, and the introduction to Tap to Pay on iPhone. Then acceptance of the Apple terms, the merchant education, the configuration progress, and a first payment. Record this procedure only if sellers can sign up in your app.
* **Existing seller:** sign-in, the message that Tap to Pay on iPhone is available, acceptance of the terms, the education, and a payment.
* **Checkout:** an amount or items, the payment options, the Tap to Pay on iPhone button, and a completed payment.

**3. Reply to Apple's email**

The Account Holder replies to the email that gave the development entitlement. Keep the case ID in the reply. Ask for the distribution entitlement. Apple replies with the procedure to send the recordings and the checklist.

**4. Answer Apple's feedback**

When Apple asks for changes, reply on the same email thread. After Apple gives the entitlement, update your distribution provisioning profile. Then submit your app to App Review.

> [accordion] What Apple examines in the review
>
> These items come from the Apple [Human Interface Guidelines for Tap to Pay on iPhone](https://developer.apple.com/design/human-interface-guidelines/tap-to-pay-on-iphone):
>
> * Sellers accept the Apple terms for Tap to Pay on iPhone before they serve customers. Only an administrator accepts them. Call [`prepare()`](https://docs.whop.com/tap-to-pay/payment-screen#prepare-the-reader) from a setup or settings screen that an administrator uses. The first connection on a device shows the Apple terms.
> * Your app teaches sellers how to accept each payment type. It does this immediately after they accept the terms. Sellers can also find it later in a location such as Settings. Call [`TapToPay.presentContent()`](https://docs.whop.com/tap-to-pay/payment-screen#show-the-payment-guide) to show it.
> * Your app prepares Tap to Pay on iPhone when it starts and each time that it comes back to the foreground. Thus, sellers do not wait at checkout. Call `prepare()` at these two times.
> * The Tap to Pay on iPhone option is always visible at checkout, also during the configuration of the device. A progress indicator shows during the configuration. `phase` shows `.connecting` and `.updatingReader(progress:)` during `prepare()`.
> * The button text is "Tap to Pay on iPhone," or "Tap to Pay" when there is not much space. If Tap to Pay on iPhone is your only payment method, your Charge or Checkout button can open it. Do not put the Apple logo on the button.
> * The amount is final before the Tap to Pay screen opens. Show tips and other changes first.
> * Your app shows a progress indicator during the authorization of the payment. Then it shows the result.
> * The app offers Tap to Pay on iPhone only on an iPhone XS or later.

> [accordion] Marketing Tap to Pay on iPhone
>
> The Apple [marketing guidelines](https://developer.apple.com/tap-to-pay/marketing-guidelines/) apply after you announce the feature:
>
> * Use only the assets in the Apple Tap to Pay on iPhone Marketing Toolkit. After Apple gives the entitlement, Apple sends a link to the toolkit to the Account Holder.
> * Always use the full name, Tap to Pay on iPhone, in marketing. Do not make the name shorter. Do not add the word Apple.
> * Send each press release, blog post, or investor communication about Tap to Pay on iPhone to Apple for review. Do this before you publish it. A review can take some weeks.
> * Start marketing only after all sellers in your app can use the feature.

## Next steps

> [card] [Getting started](https://docs.whop.com/tap-to-pay/getting-started.md)
>
> Install the SDK and accept your first payment.

> [card] [Go-live checklist](https://docs.whop.com/tap-to-pay/go-live.md)
>
> All items to examine before you release your app.


## Related topics

- [Tap to Pay Go-Live Checklist](https://docs.whop.com/tap-to-pay/go-live.md)
- [Getting Started with Tap to Pay](https://docs.whop.com/tap-to-pay/getting-started.md)
- [Test Tap to Pay in Sandbox](https://docs.whop.com/tap-to-pay/testing.md)
