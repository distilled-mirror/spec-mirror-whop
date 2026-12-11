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

# Prohibited Businesses

> What you can and can't sell on Whop, including restricted categories that need approval first.

Whop can't support certain businesses because payment partners prohibit them, the law prohibits them, or they conflict with platform policies. These restrictions keep the platform safe, trusted, and compliant.

Whop follows a straightforward approach. When every payment processor prohibits a category, Whop also prohibits it. When at least one processor supports a category with conditions, Whop may support it after review. This approach protects the platform while giving creators flexibility.

## What's not allowed on Whop

### 1. Illegal products and services

You may not use Whop to sell or offer products or services that violate applicable laws. This includes laws about sanctions, money laundering, and terrorist financing. Sellers must comply with all local, state, national, and international laws.

If you're unsure which laws apply to you, consider seeking advice from a qualified professional.

### 2. Prohibited products and services

You can't sell or offer prohibited products and services on Whop, regardless of how you list them. Whop prohibits the following products and services:

* **Academic fraud** — Essay mills, contract cheating, or completing academic work for hire.
* **Adult content, products and services** — Pornographic or sexually explicit material depicting real sexual acts, or services intended primarily for adult sexual gratification.
* **Alcohol and Tobacco Products** — Alcoholic beverages, tobacco products, e-cigarettes, vaping devices, and nicotine products.
* **Cannabis and Marijuana Products** — Cannabis, marijuana, cannabis-derived products, Tetrahydrocannabinol (THC) products, and related paraphernalia.
* **Controlled Substances, Pharmaceuticals, and nutraceuticals** — Prescription medications, controlled substances, or unregulated health supplements. This includes supplements that lack Food and Drug Administration (FDA) approval or make unsubstantiated therapeutic or health claims. It also includes products promoted as cures, treatments, or disease-prevention remedies without substantiated evidence or regulatory authorization.
* **Debt and Lending Services** — Credit repair, loan modification, debt relief, debt collection, personal-loan brokering, or other forms of consumer lending that require state or federal licensing. Proprietary trading firms ("prop firms") are also prohibited on Whop.
* **Fireworks** — Pyrotechnic devices and explosive entertainment products.
* **Fraudulent government documents or services** — Impersonation of government agencies or the offering of forged, altered, or unauthorized government documents, credentials, or services.
* **Gambling** — Betting platforms, wagering operations, lotteries, bidding-fee ("penny") auctions, or other gambling activities that violate state or federal law. Excludes information, analysis, picks, or other advisory services related to gambling or sports betting.
* **Hacking, surveillance, and platform manipulation** — Malware, phishing kits, credential stealers, and other hacking tools; stalkerware and non-consensual tracking software; covert recording devices and signal-jamming equipment; data-scraping tools; and the sale of fake followers, likes, or other artificial engagement.
* **Hate content or violent content** — Material that promotes hatred or discrimination based on protected characteristics. It also includes material that glorifies or incites real-world violence.
* **Human parts** — Organs, tissue, blood, bodily fluids, or other biological materials.
* **Identity services** — Unauthorized creation, sale, or alteration of identification documents, credentials, or other forms of government-issued or personal identification. This includes fake employment references and the sale of accounts on social media, retail, gaming, or other third-party platforms.
* **Infringing or Counterfeit Goods** — Unauthorized copies, counterfeit goods, or any product that violates intellectual property rights, including trademark, patent, or copyright infringement. This includes game cheats, hacks, or exploits and unofficial in-game currency.
* **Pirated Content and Unauthorized Streaming** — Pirated digital content, illegal streaming platforms, or unauthorized access to Internet Protocol Television (IPTV) services or content streams. This prohibition covers promoting, selling, or facilitating piracy or distributing copyrighted material without authorization.
* **Legal services** — Professional legal advice, representation, or attorney services.
* **"Lifetime access" offers** — Whop prohibits businesses from advertising or promising "lifetime" access. You must disclose the access period for your offer.
* **Medical and health services** — Counseling, therapy, and other mental health services, and intravenous (IV) vitamin or hydration treatments.
* **Non-fiat currencies and digital assets** — Selling cryptocurrencies, NFTs, and other digital or alternative currencies, as well as staking or yield products and cloud mining services. Whop may permit educational or informational content that doesn't involve direct sales, exchanges, or investment solicitation.
* **Political, religious, and charitable organizations** — Political campaigns, political fundraising, political organizations, religious organizations, unregistered charities, and personal fundraising campaigns.
* **Private investigation and repossession services** — Private detective services and asset recovery or repossession services.
* **Pyramid Schemes and Multi-Level Marketing** — You may not use Whop for pyramid schemes, which violate Federal Trade Commission (FTC) rules. You also may not run Multi-Level Marketing (MLM) programs where most earnings come from recruiting instead of selling to customers outside your network.
* **Telemarketing and door-to-door sales** — Outbound telemarketing, inbound teleservices, and in-person sales at residences.
* **Ticket Reselling** — Tickets acquired through bots or automated systems, or resold in violation of applicable laws.
* **Timeshares, airlines, and cruises** — Vacation property ownership programs or resale services involving timeshares or fractional real estate interests, commercial airline tickets, and cruise line bookings.
* **Unregistered Financial Services** — Investment products, asset management, or financial instruments offered without proper federal, state, or equivalent regulatory registration and licensing. This includes escrow services, payment facilitation for other merchants, check cashing, crowdfunding platforms, and standalone tipping or donation platforms.
* **Weapons or explosives** — Firearms, ammunition, bombs, hazardous chemical substances, or materials intended for combat use. This category includes instructions to manufacture or modify weapons or explosives.
* **Wildlife and cultural artifacts** — Protected animals, endangered species, products derived from illegal wildlife trade, and illegally obtained antiquities or cultural artifacts.

Generally, Whop can't support businesses that its Financial Partners don't support. Whop or its Financial Partners may, in their sole discretion, prohibit any business category, merchant, or transaction for legal, regulatory, reputational, or business reasons.

### 3. Restricted products and services

Whop may permit certain products and services after prior approval. Sellers seeking to offer restricted categories must follow applicable laws, obtain required licenses or certifications, and meet Whop's operational and compliance standards.

To request approval for a restricted category, contact [Whop Support](https://whop.com/support) with documentation of your legal compliance and licensing.

Whop reviews all restricted categories. They must comply with applicable laws, Whop's Terms of Service, and Financial Partner requirements.

## Earnings claims

Any direct or implied earnings claims must be accurate, substantiated, and not misleading. Testimonials must reflect realistic outcomes and disclose atypical results. All earnings claims must comply with Federal Trade Commission guidelines. The [Community Guidelines](https://docs.whop.com/trust-and-safety/trust-safety-overview/community-guidelines.md) list every requirement, including accounting for expenses when a claim reflects gross income.

## Broader compliance obligations

All merchants on Whop must comply with broader legal and regulatory requirements. These include the General Data Protection Regulation (GDPR) and California Consumer Privacy Act (CCPA). Merchants must also follow Payment Card Industry (PCI) compliance standards.

## How Whop monitors the platform

Whop uses automated content moderation tools and a dedicated trust and safety team to monitor platform activity. This includes store pages, chats, DMs, forum posts, media, and livestreams. The community also plays an active role in flagging violations.

Whop classifies every business at signup based on what it actually sells, then re-checks that classification on a recurring schedule and whenever the business or its processing pattern changes. Each check is assessed automatically, and high-value or conflicting cases go to the Trust & Safety team for manual review. If Whop can't verify what a merchant sells, it pauses payouts and requests proof. A merchant who doesn't respond may be suspended.

## What happens if you violate Whop policies

### Correctable violations

If you make a correctable mistake, Whop will contact you. Whop will email the account owner and send a direct message that explains the violation and solution. Common examples include:

* Using a company's logo or intellectual property without authorization
* Marketing materials that make unrealistic income promises
* Selling a product that overlaps a restricted category, such as a fitness offer that also sells peptides

### Non-correctable violations

If Whop finds that you lied about what you sell, sold prohibited products or services, or committed serious violations, the consequences are immediate:

* Whop will terminate your business
* Whop will suspend all associated accounts
* Whop will add you to a platform blocklist
* Whop may withhold, reverse, and/or refund all funds

You can appeal any enforcement decision within 30 days of notification through Whop's suspension appeal flow. The flow delivers your case to the Trust & Safety team. Whop rarely overturns non-correctable violations. An appeal succeeds only when evidence shows that the original finding was wrong. See [Account Suspensions](https://docs.whop.com/trust-and-safety/suspensions/account-suspensions.md) for how appeals work.

## Reporting a violation

If you encounter content or behavior that violates these guidelines, follow [Report a bad actor](https://docs.whop.com/trust-and-safety/staying-safe/report-a-bad-actor.md) or email [support@whop.com](mailto:support@whop.com). The Whop team reviews all reports. Submitting false or bad-faith reports may result in action on your account.


## Related topics

- [Community Guidelines](https://docs.whop.com/trust-and-safety/trust-safety-overview/community-guidelines.md)
- [Sanctioned Countries](https://docs.whop.com/trust-and-safety/trust-safety-overview/sanctioned-countries.md)
- [Account Suspensions](https://docs.whop.com/trust-and-safety/suspensions/account-suspensions.md)
