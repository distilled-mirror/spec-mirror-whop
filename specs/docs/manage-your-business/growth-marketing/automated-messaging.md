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

# Send Automated Messages to Members

> Message members automatically when they join your whop or set their membership to cancel, with the User joins and User leaves automations.

Whop can message members automatically when:

1. Someone joins your whop, with the **User joins** automation.
2. Someone sets their membership to cancel, with the **User leaves** automation. It's off until you turn it on.

## Find your automated messages

1. Open your **Dashboard**.
2. Select **Settings** at the bottom of the sidebar, then **Automations**.

**User joins** and **User leaves** are in the list with any automations you created.

## Turn a message on or off

Open **User joins** or **User leaves**. Select **Resume** to turn it on, or **Turn off** to stop it.

## Change a message

### 1. Open the automation

Select **User joins** or **User leaves**. Each step shows a preview of what members get.

### 2. Make your change

Select **Ask AI** and say what to change, such as the wording or a discount code to include. You can switch a send step between email and message. The trigger stays fixed. To change who the message comes from, choose another team member on the step. To add another step, turn on Economic Intelligence. To email members as well, select **Add a step**, then **Send an email**.

### 3. Publish your change

Select **Publish**. You can publish your business’s copy of a Whop default without Economic Intelligence.

To message members at other times, such as after a failed payment or before a trial ends, select **New automation** and choose what it **Starts when**. You can save a new automation as a draft. Publishing it requires Economic Intelligence.


## Related topics

- [Checkout Branding](https://docs.whop.com/manage-your-business/payment-processing/checkout-branding.md)
- [Team Management](https://docs.whop.com/manage-your-business/team-management/manage-team-roles.md)
- [Transfer a Membership](https://docs.whop.com/memberships-and-access/accessing-your-purchase/transfer-a-membership.md)
