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

# Payment Methods API

> A Payment Method is a card, bank account, or wallet that a buyer saved to pay with again.

Each payment method is in a wallet. A member's wallet holds the methods that the member saved with one account. A user's own wallet holds every method that the user saved.

Use the Payment Methods API to list a wallet, retrieve one payment method, or delete one. To save a new payment method, [create a setup intent](https://docs.whop.com/api-reference/setup-intents/create-setup-intent.md).

## Endpoints

| Endpoint | Request |
| - | - |
| [List payment methods](https://docs.whop.com/api-reference/payment-methods/list-payment-methods.md) | GET `/payment_methods` |
| [Retrieve payment method](https://docs.whop.com/api-reference/payment-methods/retrieve-payment-method.md) | GET `/payment_methods/{id}` |
| [Delete payment method](https://docs.whop.com/api-reference/payment-methods/delete-payment-method.md) | DELETE `/payment_methods/{id}` |

## Attributes

**id** `string` *required*

The ID of the saved payment method, prefixed `payt_`.

**created\_at** `string` *required*

When the payment method was saved, as an ISO 8601 timestamp.

**icons** `object` *required*

Every rendition of the icon for this payment method. A saved card has the icon of its brand, such as Visa, and not the generic card icon.

> [accordion] Properties
>
> **card** `object` *required*
>
> The credit-card-proportioned tile (48x30).
>
> > [accordion] Properties
> >
> > **dark** `object` *required*
> >
> > The colorway for dark surfaces.
> >
> > > [accordion] Properties
> > >
> > > **png\_1x** `string` *required*
> > >
> > > Raster fallback at the shape's native size.
> > >
> > > **png\_2x** `string` *required*
> > >
> > > Raster fallback at double density.
> > >
> > > **png\_4x** `string` *required*
> > >
> > > Raster fallback at quadruple density.
> > >
> > > **svg** `string` *required*
> > >
> > > The vector file. Prefer this everywhere SVG renders.
> >
> > **light** `object` *required*
> >
> > The colorway for light surfaces.
> >
> > > [accordion] Properties
> > >
> > > **png\_1x** `string` *required*
> > >
> > > Raster fallback at the shape's native size.
> > >
> > > **png\_2x** `string` *required*
> > >
> > > Raster fallback at double density.
> > >
> > > **png\_4x** `string` *required*
> > >
> > > Raster fallback at quadruple density.
> > >
> > > **svg** `string` *required*
> > >
> > > The vector file. Prefer this everywhere SVG renders.
>
> **square** `object` *required*
>
> The square tile (32x32).
>
> > [accordion] Properties
> >
> > **dark** `object` *required*
> >
> > The colorway for dark surfaces.
> >
> > > [accordion] Properties
> > >
> > > **png\_1x** `string` *required*
> > >
> > > Raster fallback at the shape's native size.
> > >
> > > **png\_2x** `string` *required*
> > >
> > > Raster fallback at double density.
> > >
> > > **png\_4x** `string` *required*
> > >
> > > Raster fallback at quadruple density.
> > >
> > > **svg** `string` *required*
> > >
> > > The vector file. Prefer this everywhere SVG renders.
> >
> > **light** `object` *required*
> >
> > The colorway for light surfaces.
> >
> > > [accordion] Properties
> > >
> > > **png\_1x** `string` *required*
> > >
> > > Raster fallback at the shape's native size.
> > >
> > > **png\_2x** `string` *required*
> > >
> > > Raster fallback at double density.
> > >
> > > **png\_4x** `string` *required*
> > >
> > > Raster fallback at quadruple density.
> > >
> > > **svg** `string` *required*
> > >
> > > The vector file. Prefer this everywhere SVG renders.

**payment\_method\_type** `string` *required*

The type of payment method saved, such as `card` or `us_bank_account`.

Available options: `acss_debit`, `addi`, `affirm`, `afterpay_clearpay`, `alipay`, `alipayhk`, `alma`, `alma_3x`, `alma_4x`, `amazon_pay`, `apple`, `apple_pay`, `au_bank_transfer`, `au_becs_debit`, `bacs_debit`, `bancolombia`, `bancontact`, `bank_wire`, `billie`, `bizum`, `blik`, `boleto`, `bre_b`, `ca_bank_transfer`, `capchase_pay`, `card`, `card_present`, `card_installments_three`, `card_installments_six`, `card_installments_twelve`, `cashapp`, `claritypay`, `coinbase`, `crypto`, `crypto_subscription`, `custom`, `customer_balance`, `demo_pay`, `duitnow_qr`, `efecty`, `eps`, `eu_bank_transfer`, `fpx`, `flex_pay`, `gb_bank_transfer`, `gcash`, `giropay`, `google_pay`, `gopay`, `grabpay`, `id_bank_transfer`, `ideal`, `interac`, `international_bank_wire`, `kakao_pay`, `klarna`, `klarna_pay_later`, `klarna_pay_now`, `konbini`, `kr_card`, `kr_market`, `kriya`, `kueski`, `link`, `mb_way`, `m_pesa`, `mercado_pago`, `mercado_pago_ar`, `mercado_pago_mx`, `mobilepay`, `modo`, `mondu`, `multibanco`, `naver_pay`, `nequi`, `netbanking`, `ng_bank`, `ng_bank_transfer`, `ng_card`, `ng_market`, `ng_ussd`, `ng_wallet`, `nupay`, `nz_bank_account`, `oney`, `oney_3x`, `oney_4x`, `opay`, `oxxo`, `p24`, `pago_efectivo`, `pse`, `pay_by_bank`, `payco`, `paynow`, `paypal`, `paypal_express`, `paypay`, `payto`, `payto_email`, `payto_phone`, `payto_bank_account`, `pix`, `pix_automatico`, `platform_balance`, `promptpay`, `qris`, `rapipago`, `rechnung`, `revolut_pay`, `samsung_pay`, `satispay`, `scalapay`, `sencillito`, `sepa_debit`, `sequra`, `servipag`, `sezzle`, `shop_pay`, `shopeepay`, `sofort`, `south_korea_market`, `spei`, `splitit`, `sunbit`, `swish`, `tabby`, `tamara`, `touch_n_go`, `twint`, `upi`, `us_bank_account`, `us_bank_transfer`, `venmo`, `verve`, `vipps`, `webpay`, `wechat_pay`, `wero`, `whop_pay`, `yape`, `zip`, `coinflow`, `unknown`

**typename** `string` *required*

The name of this payment method's schema.

Available options: `CardPaymentMethod`, `UsBankAccountPaymentMethod`, `CashappPaymentMethod`, `IdealPaymentMethod`, `SepaDebitPaymentMethod`, `BasePaymentMethod`

**card** `object`

The brand, last four digits, and expiration of the card. Only when `typename` is `CardPaymentMethod`.

> [accordion] Properties
>
> **brand** `string | null` *required*
>
> The card network, such as `visa` or `mastercard`. Null when the network is not
> known.
>
> **exp\_month** `integer | null` *required*
>
> The expiration month of the card, from 1 to 12. Null when not available.
>
> **exp\_year** `integer | null` *required*
>
> The expiration year of the card. Null when not available.
>
> **expired** `boolean` *required*
>
> Whether the card is past its expiration month. An expired card cannot take a
> new charge.
>
> **fingerprint** `string | null` *required*
>
> A stable identifier for the card. Two payment methods with the same
> fingerprint are the same card. Null when not available.
>
> **funding\_type** `string | null` *required*
>
> How the issuer funds the card. Null when the funding type is not known.
>
> **last4** `string | null` *required*
>
> The last four digits of the card number. Null when not available.
>
> **three\_ds\_verified** `boolean` *required*
>
> Whether 3D Secure verified the card, when it was saved or on a payment that used it.

**has\_payer\_document** `boolean`

Whether the card has the payer identity document that its payment provider
requires. Only when `typename` is `CardPaymentMethod`.

**us\_bank\_account** `object`

The bank name, last four digits, and type of the bank account. Only when `typename` is `UsBankAccountPaymentMethod`.

> [accordion] Properties
>
> **account\_type** `string | null` *required*
>
> The type of bank account, such as `checking` or `savings`. Null when not
> available.
>
> **bank\_name** `string | null` *required*
>
> The name of the bank that holds the account. Null when not available.
>
> **last4** `string | null` *required*
>
> The last four digits of the bank account number. Null when not available.

**cashapp** `object`

The cashtag and Cash App ID of the buyer. Only when `typename` is `CashappPaymentMethod`.

> [accordion] Properties
>
> **buyer\_id** `string | null` *required*
>
> The ID that Cash App gives the buyer. It does not change. Null when not
> available.
>
> **cashtag** `string | null` *required*
>
> The public cashtag of the buyer on Cash App. Null when not available.

**ideal** `object`

The bank and BIC of the buyer's iDEAL account. Only when `typename` is `IdealPaymentMethod`.

> [accordion] Properties
>
> **bank** `string | null` *required*
>
> The name of the buyer's bank. Null when not available.
>
> **bic** `string | null` *required*
>
> The bank identifier code (BIC) of the buyer's bank. Null when not available.

**sepa\_debit** `object`

The bank codes, country, and last four IBAN digits of the account. Only when `typename` is `SepaDebitPaymentMethod`.

> [accordion] Properties
>
> **bank\_code** `string | null` *required*
>
> The code of the bank that holds the account. Null when not available.
>
> **branch\_code** `string | null` *required*
>
> The code of the bank branch that holds the account. Null when not available.
>
> **country** `string | null` *required*
>
> The country of the bank account, as an ISO 3166-1 alpha-2 code. Null when not
> available.
>
> **last4** `string | null` *required*
>
> The last four digits of the IBAN. Null when not available.

```json PaymentMethod theme={null}
{
	"id": "payt_xxxxxxxxxxxxxx",
	"typename": "CardPaymentMethod",
	"created_at": "2026-09-22T12:00:00.000Z",
	"payment_method_type": "card",
	"icons": {
		"square": {
			"light": {
				"svg": "https://content.whop.com/payment_methods/visa/icons/square_light.svg",
				"png_1x": "https://content.whop.com/payment_methods/visa/icons/square_light_32.png",
				"png_2x": "https://content.whop.com/payment_methods/visa/icons/square_light_64.png",
				"png_4x": "https://content.whop.com/payment_methods/visa/icons/square_light_128.png"
			},
			"dark": {
				"svg": "https://content.whop.com/payment_methods/visa/icons/square_dark.svg",
				"png_1x": "https://content.whop.com/payment_methods/visa/icons/square_dark_32.png",
				"png_2x": "https://content.whop.com/payment_methods/visa/icons/square_dark_64.png",
				"png_4x": "https://content.whop.com/payment_methods/visa/icons/square_dark_128.png"
			}
		},
		"card": {
			"light": {
				"svg": "https://content.whop.com/payment_methods/visa/icons/card_light.svg",
				"png_1x": "https://content.whop.com/payment_methods/visa/icons/card_light_30.png",
				"png_2x": "https://content.whop.com/payment_methods/visa/icons/card_light_60.png",
				"png_4x": "https://content.whop.com/payment_methods/visa/icons/card_light_120.png"
			},
			"dark": {
				"svg": "https://content.whop.com/payment_methods/visa/icons/card_dark.svg",
				"png_1x": "https://content.whop.com/payment_methods/visa/icons/card_dark_30.png",
				"png_2x": "https://content.whop.com/payment_methods/visa/icons/card_dark_60.png",
				"png_4x": "https://content.whop.com/payment_methods/visa/icons/card_dark_120.png"
			}
		}
	},
	"card": {
		"brand": "visa",
		"last4": "4242",
		"exp_month": 11,
		"exp_year": 2030,
		"expired": false,
		"fingerprint": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
		"funding_type": "credit",
		"three_ds_verified": true
	},
	"has_payer_document": false
}
```


## Related topics

- [Payment Method (Legacy API)](https://docs.whop.com/api-reference/legacy/payment-methods/payment-method.md)
- [Payments API](https://docs.whop.com/api-reference/payments/payment.md)
- [Delete Payment Method](https://docs.whop.com/api-reference/payment-methods/delete-payment-method.md)
