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

# Marketplace or Payouts Platform

> Compare a marketplace with a payouts platform.

In a marketplace, buyers pay at a Whop checkout and you pay your sellers their share. A payouts platform has no checkout. You fund your own balance and send money to the people you owe.

Pick this if you need to pay people and aren't sure which model fits. If you only take payments for yourself, start with [Payments](https://docs.whop.com/developer/payments/overview.md).

## Compare the two models

| | Marketplace | Payouts platform |
| - | - | - |
| **You are** | A platform between buyers and sellers | A business that owes people money |
| **Who you pay** | Sellers on your platform | Contractors, creators, and prize winners |
| **Where the money comes from** | Buyers pay at a Whop checkout | You add funds to your balance |
| **Checkout** | Yes | No |
| **Your cut** | An application fee on each charge, or what you keep before you transfer | None by default. You can add a [payout fee markup](https://docs.whop.com/developer/platforms/fee-markups.md). |
| **Refunds and disputes** | The seller's with direct charges, yours with transfers | None, because no buyer paid |
| **Start here** | [Run a marketplace that takes a cut](https://docs.whop.com/developer/platforms/quickstart.md) | [Send your first payment](https://docs.whop.com/developer/payouts/pay-people-you-owe.md) |

## What each model needs

Both models use the same accounts, verification, and payouts. They differ in how money comes in.

| Building block | Marketplace | Payouts platform | Guide |
| - | - | - | - |
| An account for each person you pay | A subaccount for each seller | A subaccount for each recipient | [Onboard sellers as subaccounts](https://docs.whop.com/developer/platforms/enroll-subaccounts.md) |
| Identity verification | Each seller, before they can withdraw | Each recipient, before they can withdraw | [Verify identities (KYC)](https://docs.whop.com/developer/verification/overview.md) |
| Money in | Direct charges or transfers from payments you collect | Deposits by saved card, bank transfer, or crypto | [Collect payments for sellers](https://docs.whop.com/developer/platforms/collect-payments-for-subaccounts.md), [Add funds to your balance](https://docs.whop.com/developer/platforms/add-funds-to-your-balance.md) |
| Money to the recipient's balance | The seller's share of a charge, or a transfer | A transfer from your balance | [Pay contractors and prize winners](https://docs.whop.com/developer/payouts/pay-contractors-and-prize-winners.md) |
| Money out to a bank | The seller withdraws, or you send the payout | The recipient withdraws, or you send the payout | [Let sellers manage their own payouts](https://docs.whop.com/developer/platforms/render-payout-portal.md), [Pay out sellers](https://docs.whop.com/developer/platforms/manual-payouts.md) |
| Fees you set | Application fees and fee markups | Payout fee coverage | [Take a platform fee](https://docs.whop.com/developer/platforms/fee-markups.md) |

A subaccount is a business account you create under your own account. Your API key controls it. See [How Whop is organized](https://docs.whop.com/developer/concepts.md).

## Pick how the money reaches each person

On a payouts platform, you also choose where the money lands.

| The recipient | Use | Money lands in |
| - | - | - |
| Has, or can create, a Whop account | A [balance transfer](https://docs.whop.com/developer/payouts/pay-contractors-and-prize-winners.md#pay-your-first-recipient) | Their Whop balance. They withdraw from there. |
| Is unknown to you, such as a giveaway winner | A [claim link](https://docs.whop.com/developer/payouts/pay-contractors-and-prize-winners.md#pay-prize-winners-with-a-claim-link) | The Whop balance of whoever claims it |
| Isn't on Whop and gave you bank details | A [saved recipient](https://docs.whop.com/developer/payouts/pay-contractors-and-prize-winners.md#pay-a-bank-account-directly) | Their bank account |
| Submits work for a posted task, such as a clip | A [bounty](https://docs.whop.com/developer/bounties/overview.md) | The worker, when you approve a submission |

## Follow your path

### Marketplace

> [card] [Run a marketplace that takes a cut](https://docs.whop.com/developer/platforms/quickstart.md)
>
> Charge a buyer on a seller's account and keep a fee, in the sandbox.

> [card] [Onboard sellers as subaccounts](https://docs.whop.com/developer/platforms/enroll-subaccounts.md)
>
> Create an account for each seller and send an onboarding link.

> [card] [Collect payments for sellers](https://docs.whop.com/developer/platforms/collect-payments-for-subaccounts.md)
>
> Choose between direct charges and transfers.

> [card] [Take a platform fee](https://docs.whop.com/developer/platforms/fee-markups.md)
>
> Set markups and payout subsidies for your sellers.

### Payouts platform

> [card] [Send your first payment](https://docs.whop.com/developer/payouts/pay-people-you-owe.md)
>
> Send one test payment in the sandbox, with no checkout.

> [card] [Pay contractors and prize winners](https://docs.whop.com/developer/payouts/pay-contractors-and-prize-winners.md)
>
> The full flow: onboard, verify, fund, pay, and withdraw.

> [card] [Common payout and verification errors](https://docs.whop.com/developer/payouts/common-payout-and-verification-errors.md)
>
> Why a payout failed or a recipient can't verify.

> [card] [Go live with payouts](https://docs.whop.com/developer/payouts/go-live-with-payouts.md)
>
> Move from the sandbox to production.

## More guides

* [Verify identities (KYC)](https://docs.whop.com/developer/verification/overview.md)
* [Pay affiliates a commission](https://docs.whop.com/developer/guides/affiliates.md)
* [Run a bounty program](https://docs.whop.com/developer/bounties/run-a-bounty-program.md)
* [Settle in one currency](https://docs.whop.com/developer/payouts/preferred-settlement-currency.md)
* [Sandbox and production](https://docs.whop.com/developer/guides/sandbox.md)


## Related topics

- [Take a Platform Fee](https://docs.whop.com/developer/platforms/fee-markups.md)
- [Build a Marketplace with Next.js](https://docs.whop.com/developer/guides/example-integration.md)
- [Platform Map](https://docs.whop.com/developer/platform-map.md)
