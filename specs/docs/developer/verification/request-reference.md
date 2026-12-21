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

# Verification Request Reference

> Every requirement and document rejection code.

Look up a `requirement` or a rejection `code` from a verification's `requested_information`. To answer a request, see [Answer a verification request](https://docs.whop.com/developer/verification/rfis.md).

## Requirements

Each item's `requirement` is one of the values below.

### Personal details

| Requirement | Type | What to submit |
| - | - | - |
| `first_name` | `text` | Legal first name, capitalized (`Jane`) |
| `last_name` | `text` | Legal last name, capitalized (`Doe`) |
| `creator_legal_name` | `text` | Full legal name as it appears on official documents |
| `date_of_birth` | `date` | `YYYY-MM-DD` |
| `email` | `text` | Email address |
| `creator_email_address` | `text` | An email address where Whop can reach the user |
| `phone_number` | `phone` | E.164 format with country code (`+12125550123`) |
| `personal_address` | `address` | Current residential address — no PO boxes |
| `occupation` | `text` | Standard Occupational Classification code (`15-1132`), or `SELFEMP`, `STUDENT`, `RETIRED`, `UNEMPLO`, `OTHERXX` |
| `annual_salary` | `text` | Approximate yearly income in United States dollars, digits only |

### Tax and government identification numbers

Whop replaces these values with secure tokens in transit — see [sensitive values](https://docs.whop.com/developer/verification/rfis.md#sensitive-values).

| Requirement | Type | What to submit |
| - | - | - |
| `ssn` | `text` | United States Social Security Number, `XXX-XX-XXXX` |
| `ein` | `text` | United States Employer Identification Number, `XX-XXXXXXX` |
| `company_tax_id` | `text` | Account tax ID in the issuing country's format |
| `personal_id_number` | `text` | Government-issued personal ID number (passport, driver's license, national ID) |
| `personal_id_number_country` | `select` | Country that issued the ID number — pick from `options` |
| `country_of_issue` | `text` | Two-letter country code of the issuing country (`US`) |

### Identity documents

| Requirement | Type | What to submit |
| - | - | - |
| `identity_document` | `id_document` | Government-issued photo ID. Send `documents` with the slot keys for the ID the user uploads |
| `selfie` | `files` | Photo of the user holding their ID |

### Business details

| Requirement | Type | What to submit |
| - | - | - |
| `business_name` | `text` | The business's registered legal name |
| `trade_name` | `text` | Public-facing name if different from the legal name (doing business as) |
| `company_title` | `text` | The account's name |
| `business_structure` | `select` | Legal structure — one of `options`, e.g. `single_member_llc`, `sole_proprietorship`, `private_corporation` |
| `account_type` | `select` | `individual`, `company`, or `non_profit` |
| `business_representative_title` | `select` | Representative's title — one of `options`, e.g. `CEO`, `Owner`, `Manager` |
| `industry_type` | `text` | Industry the business operates in |
| `business_description` | `text` | 100–1000 characters: what's sold, what customers receive after payment, and where they access it |
| `product_description` | `text` | The product or service sold |
| `business_phone_number` | `phone` | E.164 format with country code |
| `business_address` | `address` | Registered business address — no PO boxes |
| `business_website` | `text` | Business website URL |
| `social_media_or_website` | `text` | Website, or a public social profile that represents what's sold |
| `store_page_url` | `text` | Link to the store or product page |
| `expected_monthly_volume` | `text` | Expected monthly processing volume in United States dollars, digits only |
| `account_purpose` | `text` | What the account is primarily used for |

### Business documents

| Requirement | Type | What to submit |
| - | - | - |
| `business_verification_document` | `files` | Document confirming the account's legal identity: Internal Revenue Service (IRS) Letter 147C, SS-4, or Employer Identification Number (EIN) Assistance Letter |
| `business_incorporation_papers` | `files` | Official incorporation documents |
| `ownership_structure` | `files` | Documents showing who owns the business |
| `processing_statements` | `files` | Statements from a previous payment processor showing processing history — not bank statements |
| `proof_of_fulfillment` | `files` | Screenshot, recording, or file showing what customers receive after purchase |
| `proof_of_funnel` | `text` or `files` | Where customers come from — a social account, website, or landing page |

### Payout account documents

A document requested to verify a payout destination names the document itself. Upload one file — the `label` tells your user which account it's for.

| Requirement | Type | What to submit |
| - | - | - |
| `bank_statement` | `files` | Recent bank statement for the payout account |
| `paper_check` | `files` | Voided paper check |
| `wallet_screenshot` | `files` | Screenshot of a wallet or account balance |
| `government_id` | `files` | Government-issued ID |
| `proof_of_address` | `files` | Proof of address issued within the last 3 months |
| `utility_bill` | `files` | Utility bill issued within the last 3 months |
| `insurance_card` | `files` | Insurance card issued within the last 3 months |
| `company_documents` | `files` | Account or entity documents |

### Review questions

| Requirement | Type | What to submit |
| - | - | - |
| `anything_else` | `text` or `files` | Anything else the review team should know |
| `accept_tos` | `text` | Confirmation that the user accepts the terms of service |
| `signature` | `files` | Signature image for an agreement |

## Document rejection codes

When Whop rejects an uploaded document, `code` names what was wrong with it. These are the codes you can receive:

| Code | Meaning |
| - | - |
| `bad_proof_of_identity` | Whop doesn't accept the proof of identity — provide a government-issued photo ID |
| `expiration_date` | The document has expired |
| `unsatisfactory_photos` | Too unclear to read |
| `problematic_applicant_data` | Submitted details don't match the document |
| `screenshots` | The user uploaded a screenshot instead of a photo of the document |
| `graphic_editor` | The document appears edited |
| `digital_document` | The user uploaded a digital copy. Provide a photo of the physical document |
| `document_damaged` | Damaged or partly unreadable |
| `document_page_missing` | A page is missing |
| `document_missing` | The document wasn't received |
| `not_document` | The file isn't a document |
| `id_invalid` | The identity document isn't valid |
| `incompatible_language` | Unsupported language. Provide a certified translation |
| `bad_selfie` | The selfie was unclear |
| `bad_face_matching` | The selfie didn't match the photo on the document |
| `bad_proof_of_address` | Not an accepted proof of address |
| `wrong_address` | The address doesn't match the document |
| `incorrect_social_number` | The tax identification number doesn't match the document |
| `company_incorrect_data` | Account details don't match the registration document |
| `company_data_mismatch` | Account details don't match Whop's records |
| `company_inactive_entity` | The account isn't listed as active in the registry |
| `additional_document_required` | Whop needs another document |
| `more_documents_required` | Whop needs more documents |
| `db_data_mismatch` | Submitted details don't match official records |
| `spam` | Whop couldn't process the submission |

Every code here describes a fixable problem with the upload. A rejection that Whop can't attribute to one of them returns no `errors` rather than an unusable code. Always handle an item with no `errors`, and prefer `reason` for user-facing text.


## Related topics

- [Answer a Verification Request](https://docs.whop.com/developer/verification/rfis.md)
- [Common Payout and Verification Errors](https://docs.whop.com/developer/payouts/common-payout-and-verification-errors.md)
- [Verifications API](https://docs.whop.com/api-reference/verifications/verification.md)
