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

# Add a Whop Pay Button

> Add a Whop Pay button with React or JavaScript and test the payment sheet in the Whop sandbox.

Whop Pay lets buyers pay directly from a product page. If Whop recognizes the buyer and has all the order details, the buyer can pay in one press. Otherwise, Whop opens a payment sheet on the same page.

## Who can use Whop Pay

All Whop sellers can offer Whop Pay. Buyers can use the button on their first purchase.

The [Express Checkout element](https://docs.whop.com/elements/latest/checkout/expressCheckout.md) shows the button when both conditions apply.

* Your payment settings permit Whop Pay.
* At least one available payment method supports the buyer's country, the currency, and the order total.

## Add the button

On a product page, Whop Pay works best next to or below **Add to cart**. Buyers can add the product to their cart and pay for all their items together. With Whop Pay, they can buy just that product in one press.

1. If you use React, [install Whop Elements](https://docs.whop.com/elements/latest/getting-started.md#install).
2. Replace `plan_xxxxxxxxxxxxx` with the plan ID from your [sandbox](https://docs.whop.com/developer/guides/sandbox.md#elements-in-the-sandbox).
3. Set `returnUrl` to the URL of an HTTPS page on your site.

```tsx React theme={null}
import { loadWhop } from "@whop/elements";
import {
  Checkout,
  ExpressCheckoutElement,
  WhopElements,
} from "@whop/elements-react";

export function WhopPayButton() {
  return (
    <WhopElements elements={loadWhop()} environment="sandbox">
      <Checkout
        plan="plan_xxxxxxxxxxxxx"
        returnUrl="https://example.com/order-complete"
      >
        <ExpressCheckoutElement
          wallets={{
            applePay: "never",
            googlePay: "never",
            payPal: "never",
          }}
        />
      </Checkout>
    </WhopElements>
  );
}
```

```html JavaScript theme={null}
<div id="whop-pay"></div>
<script
  src="https://cdn.whop.com/elements/amber/elements.js"
  data-whop-elements
></script>
<script type="module">
  const whop = window.WhopElements({ environment: "sandbox" });
  const checkout = whop.checkout.create({
    plan: "plan_xxxxxxxxxxxxx",
    returnUrl: "https://example.com/order-complete",
  });

  checkout.create("expressCheckout", {
    wallets: { applePay: "never", googlePay: "never", payPal: "never" },
  }).mount("#whop-pay");
</script>
```

The example shows only Whop Pay. To include [Apple Pay and Google Pay](https://docs.whop.com/developer/guides/express-checkout.md) and PayPal, omit `wallets`.

> [accordion] If the buyer changes the plan or quantity
>
> [Whop Elements](https://docs.whop.com/elements/latest/checkout/overview#options) sets the plan and quantity when it creates the checkout.
>
> * In React, pass the new `plan` and `quantity` to `<Checkout>`. Use both values in the `key`, for example `key={planId + "-" + quantity}`.
> * In JavaScript, call `checkout.destroy()`. Then call `whop.checkout.create()` with the new plan and quantity. Mount the button again.

## Confirm the payment

Before you show a receipt at `returnUrl`, check the payment status. After your server verifies the [`payment.succeeded` webhook](https://docs.whop.com/developer/guides/webhooks), use the payment ID to identify duplicate events. Fulfill the order only once.

## Test it

The sandbox supports the Whop Pay button. Buyer recognition works only in production.

1. Set `environment` to `"sandbox"`.
2. Open the product page.
3. Select the Whop Pay button. The payment sheet opens.
4. Complete a payment with the [test card for a successful payment](https://docs.whop.com/developer/guides/sandbox.md#test-cards).
5. Check that your server receives the `payment.succeeded` event from the sandbox.
6. Check that your server fulfills the order only once.
7. Reload the product page in the same browser.
8. Select the Whop Pay button again. The payment sheet opens again, even after a successful test payment.

## How buyer recognition changes the button

In production, [buyer recognition](https://docs.whop.com/developer/guides/whop-pay.md) lets Whop use details from a previous purchase at your store or another store.

| What the buyer sees | What happens when the buyer selects the button |
| - | - |
| A total, for example **Pay \$20.00 with •••• 4242** | Whop charges the card that the button shows. The buyer can select the edit button to change the details before payment. |
| A button without a total | Whop opens the payment sheet. The buyer can enter other details, such as a phone number. |

For payment in one press, Whop needs an eligible saved card and a complete address. The button shows the total and the last four digits of the card.

To match the theme of your site, use `appearance.theme`. If you set custom `appearance.classes` or `appearance.variables`, the button always opens the payment sheet.

> [accordion] Add Whop Pay with a coding agent
>
> ```text Prompt theme={null}
> Read https://docs.whop.com/developer/guides/whop-pay-button.md.
> Put Whop Pay next to or below "Add to cart" on my product page.
> Keep the current cart and checkout.
> Use the Express Checkout element with the selected plan ID.
> Show only Whop Pay.
> If the plan or quantity changes, mount the button again
> with the new selection.
>
> Use my return page.
> Verify the payment.succeeded webhook on the server.
> Use the payment ID to fulfill each order only once.
> Test the payment sheet and the webhook in the sandbox.
> Buyer recognition works only in production.
> Do not make a payment in production.
> Tell me which tests passed.
> List the changes I must make before release.
> ```


## Related topics

- [Whop Pay and Buyer Recognition](https://docs.whop.com/developer/guides/whop-pay.md)
- [Add Apple Pay and Google Pay Buttons](https://docs.whop.com/developer/guides/express-checkout.md)
- [Build a Custom Wallet Button](https://docs.whop.com/developer/guides/payment-request.md)
