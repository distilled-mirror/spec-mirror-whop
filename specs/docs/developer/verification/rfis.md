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

# Answer a Verification Request

> Respond when Whop asks a user for more information.

Whop raises a **Request for Information (RFI)** when it needs something extra from a user — a document, tax ID, or business detail. Each open RFI appears in the verification's `requested_information` array. The verification's `status` remains `action_required` until the user answers every item.

Every item represents one thing to collect, which you answer with one write. A `requirement` names what's needed, an input `type` tells you how to collect it, and a `label` provides user-facing text. The response omits keys that don't apply to an item. See [every requirement](#every-requirement) for the full catalog.

## How RFIs work

**1. Information is requested**

Whop flags that something is needed. The verification status changes to `action_required` and an `identity_profile.updated` webhook fires. (`identity_profile.needs_action` fires for this transition too, but `identity_profile.updated` is the catch-all that covers every state change — subscribe to it and re-fetch the verification to see what's outstanding.)

**2. You read the items**

Call `GET /api/v1/verifications?account_id={biz_ tag}`. The `requested_information` array on each verification lists what's needed and what type of answer to collect.

**3. You collect and submit**

Get the info from your user and send it back via `PATCH /api/v1/verifications/{id}` with a `requested_information` array. Whop routes each answer to the right place.

**4. Review continues**

Answered items leave the array. Once it's empty the verification moves to `processing` while the answers are reviewed — there is nothing to submit in that state. It settles on `approved`, or on `manual_review` if a compliance review opens. If an answer is rejected the item returns to `action_required` with `errors` explaining why. Resubmit it.

## Reading RFIs

```bash cURL theme={null}
curl "https://api.whop.com/api/v1/verifications?account_id=biz_xxxxxxxxxxxxx" \
  -H "Authorization: Bearer $WHOP_API_KEY"
```

When RFIs are outstanding, the verification looks like:

```json theme={null}
{
  "id": "idpf_xxxxxxxxxxxxx",
  "kind": "individual",
  "status": "action_required",
  "requested_information": [
    {
      "id": "inrqi_xxxxxxxxxxxxx",
      "requirement": "date_of_birth",
      "type": "date",
      "label": "Date of Birth"
    },
    {
      "id": "inrqi_yyyyyyyyyyyyy",
      "requirement": "business_structure",
      "type": "select",
      "label": "Business Structure",
      "options": ["single_member_llc", "multi_member_llc", "sole_proprietorship", "private_corporation"]
    },
    {
      "id": "inrqi_zzzzzzzzzzzzz",
      "requirement": "bank_statement",
      "type": "files",
      "label": "Bank Statement for account ending in 4242"
    }
  ]
}
```

### Item fields

| Field | Description |
| - | - |
| `id` | The item identifier, prefixed `inrqi_` — include it when submitting an answer |
| `requirement` | What Whop needs, such as `ssn` or `bank_statement` — see [every requirement](https://docs.whop.com/developer/verification/request-reference.md#requirements) |
| `type` | What to send back: `files`, `id_document`, `text`, `date`, `phone`, `select`, or `address` |
| `label` | What to show your user. Carries the reviewer's own note when there is one |
| `options` | Allowed values for a `select` item, or the accepted ID types on an `id_document` item |
| `optional` | Appears as `true` when the user can skip the item |
| `errors` | Present after a rejected answer, each with a stable `code` and a human-readable `reason` |

The response returns only the keys that apply to an item, so an item never carries an empty array or a `null` you have to check for.

The response returns only open items — answered items leave the array, so the user still owes anything present. The verification stays `action_required` until the array is empty.

## Answering RFIs

Send a `PATCH` to the verification's `idpf_` tag with a `requested_information` array. Each entry needs the item `id` and exactly one answer payload matching the item's `type`:

| Item `type` | Answer payload |
| - | - |
| `files` | `files` — one document, as a list of its pages |
| `id_document` | `documents` — the slot keys for the ID you are uploading |
| `text`, `date`, `phone`, `select` | `value` |
| `address` | `address` object |

The response echoes nothing else from the item — no categories or document types. The item `id` tells Whop where the answer belongs.

You can answer several items in one request:

```bash cURL theme={null}
curl -X PATCH https://api.whop.com/api/v1/verifications/idpf_xxxxxxxxxxxxx \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "requested_information": [
      { "id": "inrqi_xxxxxxxxxxxxx", "value": "1990-01-15" },
      { "id": "inrqi_yyyyyyyyyyyyy", "value": "single_member_llc" }
    ]
  }'
```

### Text, date, phone, and select values

Pass the answer as `value`. Dates use `YYYY-MM-DD`, phone numbers use E.164 format (`+12125550123`), and select values must be one of the item's `options`.

### Addresses

Pass an `address` object:

```bash cURL theme={null}
curl -X PATCH https://api.whop.com/api/v1/verifications/idpf_xxxxxxxxxxxxx \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "requested_information": [
      {
        "id": "inrqi_xxxxxxxxxxxxx",
        "address": {
          "line1": "123 Spring Street",
          "city": "New York",
          "state": "NY",
          "postal_code": "10012",
          "country": "US"
        }
      }
    ]
  }'
```

PO boxes aren't accepted for personal or business addresses.

### Documents

[Upload the file first](https://docs.whop.com/developer/guides/upload-files.md), then pass its ID in `files`:

```bash cURL theme={null}
curl -X PATCH https://api.whop.com/api/v1/verifications/idpf_xxxxxxxxxxxxx \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "requested_information": [
      { "id": "inrqi_zzzzzzzzzzzzz", "files": ["file_xxxxxxxxxxxxx"] }
    ]
  }'
```

Each entry takes either a `file_` ID from the [upload flow](https://docs.whop.com/developer/guides/upload-files.md) or a `direct_upload_id` from a direct upload. Documents must be Joint Photographic Experts Group (JPEG), Portable Network Graphics (PNG), or PDF files up to 32 MB. A one-page document is a list of one — there is no separate single-file field.

The `requirement` names the document Whop needs, and Whop handles the rest — you never state what kind of document you uploaded.

#### Documents with several pages

A document with several pages goes in the same `files` list, in page order:

```json theme={null}
{ "id": "inrqi_aaa", "requirement": "business_verification_document", "type": "files",
  "label": "Company Verification Document" }
```

```json theme={null}
{ "id": "inrqi_aaa", "files": ["file_page1xxxxxx", "file_page2xxxxxx"] }
```

#### Identity documents

An `id_document` item asks which ID it is. It carries `options` listing the ID types the review accepts, and the answer names each slot with the same keys [Create Verification](https://docs.whop.com/api-reference/verifications/create-verification.md) takes:

```json theme={null}
{
  "id": "inrqi_bbb",
  "requirement": "identity_document",
  "type": "id_document",
  "label": "Identity Document",
  "options": ["ID_CARD", "DRIVERS", "RESIDENCE_PERMIT", "PASSPORT"]
}
```

```bash cURL theme={null}
curl -X PATCH https://api.whop.com/api/v1/verifications/idpf_xxxxxxxxxxxxx \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "requested_information": [
      {
        "id": "inrqi_bbb",
        "documents": {
          "drivers_front": "file_frontxxxxxxx",
          "drivers_back": "file_backxxxxxxxx"
        }
      }
    ]
  }'
```

The key names the document and the side at once, so there is no separate field for which ID the document represents — Whop derives it from the keys. Send every slot for the one you're uploading:

| ID type | Slots |
| - | - |
| `PASSPORT` | `passport_front` |
| `ID_CARD` | `id_card_front`, `id_card_back` |
| `DRIVERS` | `drivers_front`, `drivers_back` |
| `RESIDENCE_PERMIT` | `residence_permit_front`, `residence_permit_back` |

Whop rejects mixed slots from two documents or an incomplete document before storing anything. The `options` on the item say which ID types that review accepts.

If a file item has no `options`, it needs no `value`.

### Sensitive values

Submit tax and government ID numbers (`ssn`, `ein`, `company_tax_id`, `personal_id_number`) like any other value. Whop replaces them with secure tokens in transit and stores only the secure reference:

```bash cURL theme={null}
curl -X PATCH https://api.whop.com/api/v1/verifications/idpf_xxxxxxxxxxxxx \
  -H "Authorization: Bearer $WHOP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "requested_information": [
      { "id": "inrqi_xxxxxxxxxxxxx", "value": "123-45-6789" }
    ]
  }'
```

If you already tokenize values yourself (Basis Theory), pass the token ID with `value_type: "vault_token"` instead.

## Rejected answers

If Whop rejects a submitted answer, the item returns to `requested_information` with `errors` set:

```json theme={null}
{
  "id": "inrqi_xxxxxxxxxxxxx",
  "requirement": "business_website",
  "type": "text",
  "label": "Business website or social profile",
  "errors": [
    {
      "code": "invalid_url_website_inaccessible",
      "reason": "The website provided could not be reached."
    }
  ]
}
```

Show `reason` to your user and branch on `code` if you need to. Treat unrecognized codes as a generic rejection. The [document rejection codes](https://docs.whop.com/developer/verification/request-reference.md#document-rejection-codes) are listed in the reference.

Fix the underlying issue and resubmit with the same item `id`. The verification stays `action_required` until Whop accepts the corrected answer.

## Next steps

> [card] [Verification request reference](https://docs.whop.com/developer/verification/request-reference.md)
>
> Every requirement and document rejection code.

> [card] [Check verification status](https://docs.whop.com/developer/verification/retrieve.md)
>
> Read a verification and its open requests.


## Related topics

- [Verification Request Reference](https://docs.whop.com/developer/verification/request-reference.md)
- [Common Payout and Verification Errors](https://docs.whop.com/developer/payouts/common-payout-and-verification-errors.md)
- [Go Live with Payouts](https://docs.whop.com/developer/payouts/go-live-with-payouts.md)
