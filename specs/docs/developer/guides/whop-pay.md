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

# Whop Pay and Buyer Recognition

> Use Whop Payment Elements to prefill buyer details and select a payment method before the buyer enters an email address.

If a buyer paid with Whop on another site, Whop can recognize them on their first visit to your store. Before the buyer enters an email address, Whop fills the checkout form and selects a payment method. The buyer only needs to review the order and select **Pay**.

## What happens when checkout loads

| Field | What Whop does |
| - | - |
| Contact information | Whop enters the email address, name, and phone number if available. |
| Address | Whop enters the street, city, and postal code from the last address the buyer used. Whop selects the correct country and state. |
| Payment method | Whop selects the most recently saved payment method that the buyer can use for this order. |

The buyer can change any of these details before payment and only needs to complete required fields that remain empty.

## How Whop recognizes buyers

After a buyer completes their first checkout, Whop uses their email address to find or create a user account. Whop sends receipts to that address. The account gives the buyer access to their digital purchases.

At future checkouts, Whop uses cookies to recognize the buyer. If the browser permits cross-site cookies, Whop can also recognize the buyer at other stores that use Whop Payments.

The buyer can select **Not you?** to stop recognition in that browser.

## Set up your checkout

If you use [Payment Elements](https://docs.whop.com/developer/guides/payment-elements.md) in React, put the checkout fields inside the same [`<Payments>` component](https://docs.whop.com/elements/latest/payments/overview). This lets the fields share one buyer session. Whop can then fill the form without a separate request from your server.

* Use [`EmailElement`](https://docs.whop.com/elements/latest/payments/email) for the email address.
* If the order requires a shipping address, use [`AddressElement`](https://docs.whop.com/elements/latest/payments/address).
* Use [`PaymentElement`](https://docs.whop.com/elements/latest/payments/payment) for the payment method.
* Include [`BrandingElement`](https://docs.whop.com/elements/latest/payments/branding) so that `PaymentElement` can load.

Replace `biz_xxxxxxxxxxxxx` and `plan_xxxxxxxxxxxxx` with your account ID and plan ID.

```tsx React theme={null}
import { loadWhop } from "@whop/elements";
import {
  AddressElement,
  BrandingElement,
  EmailElement,
  PaymentElement,
  Payments,
  WhopElements,
} from "@whop/elements-react";

export function CheckoutFields() {
  return (
    <WhopElements elements={loadWhop()}>
      <Payments
        accountId="biz_xxxxxxxxxxxxx"
        plan="plan_xxxxxxxxxxxxx"
      >
        <EmailElement />
        <AddressElement mode="shipping" />
        <PaymentElement />
        <BrandingElement />
      </Payments>
    </WhopElements>
  );
}
```

Keep the default value of `true` for `autoSelect`. This lets `PaymentElement` select the payment method automatically.

The [Checkout Element](https://docs.whop.com/developer/guides/embed-checkout.md) includes buyer recognition by default.

## Check buyer recognition

Buyer recognition works only in production. In the [sandbox](https://docs.whop.com/developer/guides/sandbox.md), Whop asks for buyer details at each checkout.

1. Open your production checkout in the same browser you used for a previous Whop purchase.
2. Before you enter any data, check the email address and the selected payment method.
3. If the order requires a shipping address, check the address and the selected state.
4. Make sure that you can change the details.
5. Close the checkout without payment.

> [accordion] Check your checkout with a coding agent
>
> ```text Prompt theme={null}
> Read https://docs.whop.com/developer/guides/whop-pay.md.
> Check how my checkout uses buyer recognition.
>
> If I use the Checkout Element, keep the built-in fields.
> If I use Payment Elements, check the setup.
> - Use EmailElement, PaymentElement, and BrandingElement.
> - If the order requires a shipping address, add AddressElement.
> - In React, put these elements inside the same <Payments> component.
> - Keep autoSelect set to true.
>
> Test the checkout for a new buyer in the sandbox.
> Buyer recognition works only in production.
> Tell me how to check the form in a browser I used for a purchase.
> Include a check that I can change the details.
> Do not make a payment in production.
> ```

> [card] [Add a Whop Pay button](https://docs.whop.com/developer/guides/whop-pay-button.md)
>
> Buyers can use the same details to pay directly from a product page.

## Common questions

> [accordion] What if Whop asks the buyer to verify their email address?
>
> The buyer can review the details before verification. Until the buyer signs in, `EmailElement` can return an empty `email` value with `complete` set to `true`.
>
> Use the `complete` flag to decide when to enable the pay button.
>
> If `payments.createConfirmationToken({})` returns a `SIGN_IN_REQUIRED` error, let the buyer verify their email address in the form. After verification, request a new confirmation token. Wait for the token before you call the Payments API.

> [accordion] Can Whop fill custom email and address fields?
>
> Yes. If you use your own fields with Payment Elements, set the HTML `autocomplete` attribute on each field. For contact details, use `email`, `name`, and `tel`.
>
> Use `address-level2` for the city. Use `address-level1` for the state. In this example, Whop selects California if the last shipping address was in California.
>
> ```html HTML theme={null}
> <label>
>   Street address
>   <input name="street" autocomplete="address-line1" />
> </label>
> <label>
>   City
>   <input name="city" autocomplete="address-level2" />
> </label>
> <label>
>   State
>   <select name="state" autocomplete="address-level1">
>     <option value="">Select a state</option>
>     <option value="CA">California</option>
>     <option value="NY">New York</option>
>   </select>
> </label>
> <label>
>   ZIP code
>   <input name="zip" autocomplete="postal-code" />
> </label>
> ```
>
> Keep all address fields in the same form. If the buyer enters a different address, Whop keeps that address. If a list excludes the country or state, Whop leaves all address fields unchanged.
>
> When Whop fills a field, Whop sends `input` and `change` events. Use your event handlers to calculate shipping costs and tax again.


## Related topics

- [Build Your Own Checkout](https://docs.whop.com/developer/guides/payment-elements.md)
- [Payments](https://docs.whop.com/developer/payments/overview.md)
- [Add a Whop Pay Button](https://docs.whop.com/developer/guides/whop-pay-button.md)
