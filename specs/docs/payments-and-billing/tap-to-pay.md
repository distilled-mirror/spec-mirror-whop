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

# Tap to Pay on iPhone

> Accept in-person contactless payments on your iPhone with the Whop app. No card reader or other hardware is necessary.

Use Tap to Pay on iPhone to accept in-person payments on your iPhone with the Whop iOS app. The customer holds a contactless card or a phone near your iPhone. The payment is complete in a few seconds. A card reader, a dock, or other hardware is not necessary.

> [card] No other hardware
>
> Your iPhone is the card reader. Other hardware is not necessary.

> [card] One balance
>
> Whop adds in-person sales to the same Whop balance as your online sales.

> [card] Contactless
>
> Accept contactless cards, Apple Pay, Google Pay, and other mobile wallets.

> [!NOTE]
>
> You must have:
>
> * An **iPhone XS or a later model** with **iOS 18 or later**.
> * The latest [Whop iOS app](https://apps.apple.com/app/apple-store/id1600181492?pt=123864738\&ct=docs_tap_to_pay\&mt=8).
> * A business address in a [supported country](#where-its-available).
> * An internet connection. Tap to Pay does not operate offline.

## Supported countries

Whop uses the country of your **business address**. For most businesses, this is the country of the business verification. Whop does not use the location of your iPhone. To see or change your business address, open **Settings** → **Tax** on Whop. If Whop does not have a complete business address for you, the Whop app asks for it when you tap **Tap to Pay**.

| Country | In-person currency |
| - | - |
| Australia | Australian dollar (AUD) |
| Austria | Euro (EUR) |
| Belgium | Euro (EUR) |
| Bulgaria | Euro (EUR) |
| Canada | Canadian dollar (CAD) |
| Croatia | Euro (EUR) |
| Cyprus | Euro (EUR) |
| Czechia | Czech koruna (CZK) |
| Denmark | Danish krone (DKK) |
| Estonia | Euro (EUR) |
| Finland | Euro (EUR) |
| France | Euro (EUR) |
| Germany | Euro (EUR) |
| Hungary | Hungarian forint (HUF) |
| Ireland | Euro (EUR) |
| Italy | Euro (EUR) |
| Latvia | Euro (EUR) |
| Lithuania | Euro (EUR) |
| Luxembourg | Euro (EUR) |
| Malta | Euro (EUR) |
| Netherlands | Euro (EUR) |
| Norway | Norwegian krone (NOK) |
| Poland | Polish złoty (PLN) |
| Portugal | Euro (EUR) |
| Romania | Romanian leu (RON) |
| Slovakia | Euro (EUR) |
| Slovenia | Euro (EUR) |
| Spain | Euro (EUR) |
| Sweden | Swedish krona (SEK) |
| United Kingdom | British pound (GBP) |
| United States | United States dollar (USD) |

Each in-person sale must be in the currency of your country. Whop does not accept an in-person sale in a different currency.

> [!WARNING]
>
> Use the checkout link or the QR code if your business address is not in a
> supported country. Whop does not accept in-person payments for businesses in
> other countries. The customer can pay online with the link or the QR code.

## Before the first payment

Most accounts can accept payments immediately. Some accounts must do one more step first:

* **Setup screen:** If the setup of your account is not complete, the Whop app shows a setup screen when you tap **Tap to Pay**. Tap **Set up Tap to Pay**. You do the setup in the app. It is not necessary to go to a different website.
* **Card payments:** In some countries, for example Germany and France, the business verification must be in the same country as your business address. Whop must also make card payments available on your account. Until this is complete, the app shows the setup screen again when you tap **Tap to Pay**. Try again later.
* **Apple terms:** At your first payment, Apple can ask you to accept the Tap to Pay on iPhone terms. Sign in to an Apple Account on the iPhone before the first payment.

## If you cannot accept a payment

Tap **Tap to Pay** to see the reason:

* If identity verification or a different action on your account stops card payments, the app shows that action and a button for it.
* If there is no action to do, the app shows the message "Tap to Pay isn't available for this payment account yet."

Then make sure that:

* Your business address is in a [supported country](#where-its-available).
* Your payout setup and identity verification on Whop are complete.
* Your account can accept card payments and is not suspended.

## How it works

**1. Enter the amount**

In the Whop app, open your business home and tap **Request**. Enter
the amount. You can also select a product. Then continue to the next screen.

**2. Open Tap to Pay**

The app shows a QR code for the payment. Tap **Tap to Pay** below the QR code.

![The Whop iOS checkout screen with a product QR code and the Copy link, Share link, and Tap to pay buttons](https://mintcdn.com/whop/SLzd5Nz08GLJ309O/images/tap-to-pay-checkout.png?fit=max\&auto=format\&n=SLzd5Nz08GLJ309O\&q=85\&s=93a79786375614a21e45e88152380d15)

**3. Accept the payment**

Tell the customer to hold a contactless card, an iPhone, or an Apple Watch
near the top of your iPhone. The payment is complete in a few seconds.

**4. Send a receipt (optional)**

After the payment, type the email address of the customer. Then tap
**Send receipt**. If Whop finds a Whop customer with that card, Whop
adds the sale to the account of that customer. The Whop dashboard shows the
sale with your other payments.

> [!TIP]
>
> Customers can also pay on their own devices. Send the checkout link to the
> customer, or show the QR code to the customer. Whop adds the two payment types
> to the same balance.

## Point of Sale and tips

When the setup of Tap to Pay is complete, open **Settings** → **Tap to Pay** in the Whop app.

* Set **Point of Sale** to on. Then you can accept payments from your product list or for a custom amount. The app shows a **Point of Sale** button on your business home.
* Set **Ask for a tip** to on. Then the customer can add a tip before they hold their card near your iPhone.

## Accept a payment from a link

A Tap to Pay link opens the Whop app on the Tap to Pay screen for one checkout link. Send the link to your team. Each team member who accepts payments for your business can then use the link on their iPhone. To get the link, do these steps:

1. Open the checkout link in the Whop app.
2. Tap the menu in the top-right corner.
3. Select **Copy Tap to Pay link** or **Share Tap to Pay link**.

The link is the checkout link with `?ttp=1` at the end:

```text theme={null}
https://whop.com/checkout/plan_XXXXXXXXXXXXXX?ttp=1
```

* **On an iPhone with the Whop app**, the link opens Tap to Pay for that checkout link. Sign in to the app as a team member who can accept payments for the business.
* **On all other devices**, the link opens the checkout page. The customer can pay online on that page.

### Add metadata to a sale

An integration can add data to an in-person sale. Add `metadata[key]=value` parameters to the link:

```text theme={null}
https://whop.com/checkout/plan_XXXXXXXXXXXXXX?ttp=1&metadata[order_id]=1234&metadata[table]=7
```

A Tap to Pay payment from that link keeps these values in its `metadata`. You can see the values on the payment in the API and in payment webhooks.

* You can add a maximum of 50 keys. A key can have a maximum of 100 characters. A value can have a maximum of 500 characters.
* If Whop does not accept the metadata, the sale fails and the app shows the reason. Whop does not take money from the customer.
* Only Tap to Pay sales keep the metadata. If a customer uses the same link in a browser, the payment does not have the metadata.
* Do not put data that must be correct in the values. All persons who have the link can change the values.

## What you can accept

* **Debit cards and credit cards** that are contactless, from the large card networks, for example Visa and Mastercard
* **Apple Pay**, **Google Pay**, and other mobile wallets
* **Apple Watch** and other contactless devices

> [!WARNING]
>
> Use Tap to Pay only for one-time payments. Tap to Pay cannot start
> subscriptions or other plans that take money from the customer more than one time.
> Make sure that the price is more than zero and that card payments are on for
> the checkout link.

## Fees and payouts

Whop adds Tap to Pay sales to your Whop balance, the same as online payments.
Whop sends this money to you with your payout method and on your payout schedule. For
the fee of each payment, refer to the [Fees](https://docs.whop.com/payments-and-billing/fees/fees.md) page.

## Related resources

> [card] [Create a checkout link](https://docs.whop.com/manage-your-business/payment-processing/create-checkout-link.md)
>
> Make a checkout link for in-person payments.

> [card] [Brick and mortar](https://docs.whop.com/supported-business-models/brick-and-mortar.md)
>
> A full procedure for in-store sales on Whop.


## Related topics

- [Brick and Mortar](https://docs.whop.com/supported-business-models/brick-and-mortar.md)
- [Whop Partner Program Guide](https://docs.whop.com/partners.md)
- [Checkout Branding](https://docs.whop.com/manage-your-business/payment-processing/checkout-branding.md)
