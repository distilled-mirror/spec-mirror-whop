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

# Partner Referral Requests API

> A Partner Referral Request is a partner's referral link, or a request to be credited as the referrer of an existing business.

An attribution request takes effect only when an owner of the business accepts it.

Use the Partner Referral Requests API to create referral links and send attribution requests. You can also list the links and requests you've sent or received, and accept, decline, or cancel a pending request.

## Endpoints

| Endpoint | Request |
| - | - |
| [List partner referral requests](https://docs.whop.com/api-reference/partner-referral-requests/list-partner-referral-requests.md) | GET `/partner_referral_requests` |
| [Retrieve a partner referral request](https://docs.whop.com/api-reference/partner-referral-requests/retrieve-a-partner-referral-request.md) | GET `/partner_referral_requests/{id}` |
| [Create a partner referral request](https://docs.whop.com/api-reference/partner-referral-requests/create-a-partner-referral-request.md) | POST `/partner_referral_requests` |
| [Accept a partner referral request](https://docs.whop.com/api-reference/partner-referral-requests/accept-a-partner-referral-request.md) | POST `/partner_referral_requests/{id}/accept` |
| [Cancel a partner referral request](https://docs.whop.com/api-reference/partner-referral-requests/cancel-a-partner-referral-request.md) | POST `/partner_referral_requests/{id}/cancel` |
| [Decline a partner referral request](https://docs.whop.com/api-reference/partner-referral-requests/decline-a-partner-referral-request.md) | POST `/partner_referral_requests/{id}/decline` |
| [Update a partner referral request](https://docs.whop.com/api-reference/partner-referral-requests/update-a-partner-referral-request.md) | PATCH `/partner_referral_requests/{id}` |

## Attributes

**id** `string` *required*

Partner referral request ID, prefixed `prfr_`.

**account** `object | null` *required*

Business receiving the request, when one is assigned.

> [accordion] Properties
>
> **id** `string` *required*
>
> Account ID, prefixed `biz_`.
>
> **banner\_image\_url** `string | null` *required*
>
> Account banner image URL. `null` when the account has not set one.
>
> **logo\_url** `string | null` *required*
>
> Account logo image URL. `null` when the account has not set one.
>
> **route** `string` *required*
>
> Account public route identifier, used in the `whop.com/\{route}` storefront
> path.
>
> **title** `string` *required*
>
> Account display name.

**authorized\_user\_id** `string | null` *required*

The partner's team membership this referral was created for, prefixed `ausr_`.
`null` when the referral is personal.

**code** `string | null` *required*

Unique referral code, when assigned.

**created\_at** `string` *required*

When the request was created, as an ISO 8601 timestamp.

**expires\_at** `string | null` *required*

When a lead offer stops taking a response, as an ISO 8601 timestamp. `null`
for other request types.

**lead** `object | null` *required*

The business's signup answers and setup steps on a lead offer. Only the partner it was offered to sees them. `null` for anyone else and for other request types.

> [accordion] Properties
>
> **business\_type** `string | null` *required*
>
> The business type Whop classified the business into, the same value as the
> account's `business_type`, such as `education`. `null` until the business is
> classified.
>
> **country** `string | null` *required*
>
> The business's country as a two-letter ISO 3166-1 code, such as `us`.
>
> **industry\_type** `object | null` *required*
>
> The industry type Whop classified the business into, the same one the account's `industry_type` names. `null` until the business is classified, or when no industry type fits.
>
> > [accordion] Properties
> >
> > **id** `string` *required*
> >
> > Industry type slug, such as `equity_research`. With `business_type`, it
> > identifies one industry type.
> >
> > **business\_type** `object` *required*
> >
> > The business type the industry type belongs to.
> >
> > > [accordion] Properties
> > >
> > > **id** `string` *required*
> > >
> > > Business type slug, such as `education`.
> > >
> > > **name** `string` *required*
> > >
> > > Name of the business type in the viewer's language, such as `Education`.
> >
> > **name** `string` *required*
> >
> > Name of the industry type in the viewer's language, such as `Equity research`.
>
> **last\_message** `object | null`
>
> Newest message between the partner and the business owner since the partner received the lead. Present when `include_last_message` is `true`. `null` when neither has written since then, or when the caller cannot read the chat.
>
> > [accordion] Properties
> >
> > **id** `string` *required*
> >
> > Message ID, prefixed `post_`. Matches the `id` sent on create, when one was
> > sent.
> >
> > **attachments** `object[]` *required*
> >
> > > [accordion] Properties
> > >
> > > **id** `string` *required*
> > >
> > > The file's ID, prefixed `file_`.
> > >
> > > **blurhash** `string | null` *required*
> > >
> > > BlurHash placeholder for an image or video. Null when unavailable or removed
> > > by moderation.
> > >
> > > **content\_type** `string | null` *required*
> > >
> > > The original file's MIME type, for example `application/pdf`. It is kept when
> > > moderation removes the file.
> > >
> > > **created\_at** `string` *required*
> > >
> > > When the file was created, as an ISO 8601 timestamp.
> > >
> > > **duration\_seconds** `number | null` *required*
> > >
> > > Audio or video duration in seconds. Null when unavailable or removed by
> > > moderation.
> > >
> > > **filename** `string | null` *required*
> > >
> > > The original filename, including its extension.
> > >
> > > **height** `integer | null` *required*
> > >
> > > Image or video height in pixels. Null when unavailable or removed by
> > > moderation.
> > >
> > > **multipart\_chunk\_size** `integer | null`
> > >
> > > The byte size each part (except the last) must be. Present only on create, and
> > > only for multipart uploads.
> > >
> > > **multipart\_upload\_id** `string | null`
> > >
> > > The ID of the multipart upload, passed back to `complete`. Present only on
> > > create, and only for multipart uploads.
> > >
> > > **multipart\_upload\_urls** `object[] | null`
> > >
> > > The presigned URL for each part. Present only on create, and only for multipart uploads.
> > >
> > > > [accordion] Properties
> > > >
> > > > **part\_number** `integer` *required*
> > > >
> > > > The 1-based index of this part within the multipart upload.
> > > >
> > > > **url** `string` *required*
> > > >
> > > > The presigned URL to PUT this part's bytes to.
> > >
> > > **object** `string` *required*
> > >
> > > The type of this object, always `file`.
> > >
> > > **optimized\_url** `string | null` *required*
> > >
> > > URL to the optimized file. `null` when no optimized version is available.
> > >
> > > **removed\_by\_moderation** `boolean` *required*
> > >
> > > Whether moderation removed the file. When `true`, `url` serves a replacement
> > > image. `filename`, `size` and `content_type` still describe the original file.
> > >
> > > **size** `integer | null` *required*
> > >
> > > The file size in bytes. `null` until the upload has finished.
> > >
> > > **upload\_headers** `object`
> > >
> > > Headers to send with the upload PUT. Present only on create.
> > >
> > > **upload\_status** `string` *required*
> > >
> > > Where the file is in its upload lifecycle.
> > >
> > > Available options: `pending`, `processing`, `ready`, `failed`
> > >
> > > **upload\_url** `string | null`
> > >
> > > Presigned URL to PUT the file's bytes to. Present only on create, and only for
> > > single-part uploads.
> > >
> > > **url** `string | null` *required*
> > >
> > > A URL to download the file. Public files get a permanent CDN URL, and private
> > > files get a signed URL that expires. `null` until the upload has finished.
> > > When moderation removes the file, a replacement image URL.
> > >
> > > **visibility** `string` *required*
> > >
> > > `public` files are served from an unsigned CDN URL. `private` files are served from a signed URL that expires.
> > >
> > > Available options: `public`, `private`
> > >
> > > **waveform\_url** `string | null` *required*
> > >
> > > Audio waveform URL. Null when unavailable or removed by moderation.
> > >
> > > **width** `integer | null` *required*
> > >
> > > Image or video width in pixels. Null when unavailable or removed by moderation.
> >
> > **author** `object | null` *required*
> >
> > > [accordion] Properties
> > >
> > > **id** `string` *required*
> > >
> > > User ID, prefixed `user_`.
> > >
> > > **badges** `object[]` *required*
> > >
> > > Public badges for the user, in display order. Empty when the user has no badges or is suspended.
> > >
> > > > [accordion] Properties
> > > >
> > > > **type** `string` *required*
> > > >
> > > > Badge category. `whop_team` identifies a Whop team member. `verified_partner` identifies a verified member of the Whop Partners program.
> > > >
> > > > Available options: `whop_team`, `verified_partner`
> > >
> > > **name** `string | null` *required*
> > >
> > > Display name.
> > >
> > > **profile\_picture** `object` *required*
> > >
> > > Avatar wrapper. Its `url` is always present, and is a generated placeholder when the user set no picture.
> > >
> > > > [accordion] Properties
> > > >
> > > > **url** `string` *required*
> > > >
> > > > Avatar image URL. Always present. It is a generated placeholder when the user set no picture.
> > >
> > > **username** `string` *required*
> > >
> > > Public username.
> >
> > **author\_is\_team\_member** `boolean` *required*
> >
> > `true` if the author is a team member of the account that owns this community
> > channel. `false` for partners and deleted messages, and in private, support,
> > and livestream channels.
> >
> > **author\_user\_id** `string | null` *required*
> >
> > **automation** `object | null` *required*
> >
> > The automation that sent this message. `null` for a message no automation sent, a deleted message, or a caller without `automation:read` on the automation's account.
> >
> > > [accordion] Properties
> > >
> > > **id** `string` *required*
> > >
> > > Automation ID, prefixed `ato_`.
> > >
> > > **name** `string` *required*
> > >
> > > The automation's name.
> >
> > **channel\_id** `string` *required*
> >
> > **content** `string | null` *required*
> >
> > Markdown content. `null` for a deleted message.
> >
> > **created\_at** `string` *required*
> >
> > Creation time as an ISO 8601 timestamp.
> >
> > **custom\_author** `object | null` *required*
> >
> > > [accordion] Properties
> > >
> > > **display\_name** `string | null` *required*
> > >
> > > Webhook display name, or null to use the user's name.
> > >
> > > **profile\_picture** `object | null` *required*
> > >
> > > Webhook profile image, or null to use the user's image.
> > >
> > > > [accordion] Properties
> > > >
> > > > **id** `string` *required*
> > > >
> > > > The file's ID, prefixed `file_`.
> > > >
> > > > **blurhash** `string | null` *required*
> > > >
> > > > BlurHash placeholder for an image or video. Null when unavailable or removed
> > > > by moderation.
> > > >
> > > > **content\_type** `string | null` *required*
> > > >
> > > > The original file's MIME type, for example `application/pdf`. It is kept when
> > > > moderation removes the file.
> > > >
> > > > **created\_at** `string` *required*
> > > >
> > > > When the file was created, as an ISO 8601 timestamp.
> > > >
> > > > **duration\_seconds** `number | null` *required*
> > > >
> > > > Audio or video duration in seconds. Null when unavailable or removed by
> > > > moderation.
> > > >
> > > > **filename** `string | null` *required*
> > > >
> > > > The original filename, including its extension.
> > > >
> > > > **height** `integer | null` *required*
> > > >
> > > > Image or video height in pixels. Null when unavailable or removed by
> > > > moderation.
> > > >
> > > > **multipart\_chunk\_size** `integer | null`
> > > >
> > > > The byte size each part (except the last) must be. Present only on create, and
> > > > only for multipart uploads.
> > > >
> > > > **multipart\_upload\_id** `string | null`
> > > >
> > > > The ID of the multipart upload, passed back to `complete`. Present only on
> > > > create, and only for multipart uploads.
> > > >
> > > > **multipart\_upload\_urls** `object[] | null`
> > > >
> > > > The presigned URL for each part. Present only on create, and only for multipart uploads.
> > > >
> > > > > [accordion] Properties
> > > > >
> > > > > **part\_number** `integer` *required*
> > > > >
> > > > > The 1-based index of this part within the multipart upload.
> > > > >
> > > > > **url** `string` *required*
> > > > >
> > > > > The presigned URL to PUT this part's bytes to.
> > > >
> > > > **object** `string` *required*
> > > >
> > > > The type of this object, always `file`.
> > > >
> > > > **optimized\_url** `string | null` *required*
> > > >
> > > > URL to the optimized file. `null` when no optimized version is available.
> > > >
> > > > **removed\_by\_moderation** `boolean` *required*
> > > >
> > > > Whether moderation removed the file. When `true`, `url` serves a replacement
> > > > image. `filename`, `size` and `content_type` still describe the original file.
> > > >
> > > > **size** `integer | null` *required*
> > > >
> > > > The file size in bytes. `null` until the upload has finished.
> > > >
> > > > **upload\_headers** `object`
> > > >
> > > > Headers to send with the upload PUT. Present only on create.
> > > >
> > > > **upload\_status** `string` *required*
> > > >
> > > > Where the file is in its upload lifecycle.
> > > >
> > > > Available options: `pending`, `processing`, `ready`, `failed`
> > > >
> > > > **upload\_url** `string | null`
> > > >
> > > > Presigned URL to PUT the file's bytes to. Present only on create, and only for
> > > > single-part uploads.
> > > >
> > > > **url** `string | null` *required*
> > > >
> > > > A URL to download the file. Public files get a permanent CDN URL, and private
> > > > files get a signed URL that expires. `null` until the upload has finished.
> > > > When moderation removes the file, a replacement image URL.
> > > >
> > > > **visibility** `string` *required*
> > > >
> > > > `public` files are served from an unsigned CDN URL. `private` files are served from a signed URL that expires.
> > > >
> > > > Available options: `public`, `private`
> > > >
> > > > **waveform\_url** `string | null` *required*
> > > >
> > > > Audio waveform URL. Null when unavailable or removed by moderation.
> > > >
> > > > **width** `integer | null` *required*
> > > >
> > > > Image or video width in pixels. Null when unavailable or removed by moderation.
> >
> > **deleted\_at** `string | null` *required*
> >
> > Deletion time, or null for a live message.
> >
> > **edited** `boolean` *required*
> >
> > **embeds** `object[]` *required*
> >
> > > [accordion] Properties
> > >
> > > **color** `integer | null` *required*
> > >
> > > **description** `string | null` *required*
> > >
> > > **fields** `object[]` *required*
> > >
> > > > [accordion] Properties
> > > >
> > > > **inline** `boolean` *required*
> > > >
> > > > **name** `string` *required*
> > > >
> > > > **value** `string` *required*
> > >
> > > **footer** `object | null` *required*
> > >
> > > Footer shown at the bottom of the embed. Null when the embed has no footer.
> > >
> > > > [accordion] Properties
> > > >
> > > > **icon** `object | null` *required*
> > > >
> > > > Small image shown beside the footer text. Null when the footer has no icon.
> > > >
> > > > > [accordion] Properties
> > > > >
> > > > > **blurhash** `string | null` *required*
> > > > >
> > > > > **height** `integer | null` *required*
> > > > >
> > > > > **url** `string` *required*
> > > > >
> > > > > **width** `integer | null` *required*
> > > >
> > > > **text** `string` *required*
> > >
> > > **image** `object | null` *required*
> > >
> > > > [accordion] Properties
> > > >
> > > > **blurhash** `string | null` *required*
> > > >
> > > > **height** `integer | null` *required*
> > > >
> > > > **url** `string` *required*
> > > >
> > > > **width** `integer | null` *required*
> > >
> > > **thumbnail** `object | null` *required*
> > >
> > > > [accordion] Properties
> > > >
> > > > **blurhash** `string | null` *required*
> > > >
> > > > **height** `integer | null` *required*
> > > >
> > > > **url** `string` *required*
> > > >
> > > > **width** `integer | null` *required*
> > >
> > > **timestamp\_at** `string | null` *required*
> > >
> > > Time supplied by the embed author, as an ISO 8601 timestamp in UTC. Null when
> > > missing or invalid.
> > >
> > > **title** `string | null` *required*
> > >
> > > **url** `string | null` *required*
> >
> > **external\_message** `email_message | null` *required*
> >
> > The message outside chat that this message was sent or received as. `object` says which kind it is, such as `email_message`. For an email, the first file in `attachments` named `email.html` holds the email's HTML body. The email's own attachments are also in `attachments`. `null` for a message that exists only in chat, or a deleted message.
> >
> > > [accordion] Properties
> > >
> > > **id** `string` *required*
> > >
> > > The email's ID, prefixed `emsg_`.
> > >
> > > **clicked\_at** `string | null` *required*
> > >
> > > When the recipient first clicked a link in the email, as an ISO 8601
> > > timestamp. `null` when no click was reported.
> > >
> > > **from\_address** `string | null` *required*
> > >
> > > The address the email was sent from.
> > >
> > > **object** `string` *required*
> > >
> > > Always `email_message`.
> > >
> > > **opened\_at** `string | null` *required*
> > >
> > > When the recipient first opened the email, as an ISO 8601 timestamp. `null`
> > > when no open was reported.
> > >
> > > **status** `string` *required*
> > >
> > > The delivery status for this email.
> > >
> > > Available options: `received`, `spam`, `virus`, `queued`, `sent`, `delivered`, `bounced`, `complained`, `failed`, `refused_unsubscribed`, `refused_rate_limited`, `refused_spam`, `delayed`
> > >
> > > **subject** `string | null` *required*
> > >
> > > The email's subject.
> > >
> > > **to\_address** `string | null` *required*
> > >
> > > The address of the recipient this message is for.
> >
> > **gifs** `object[]` *required*
> >
> > GIFs attached to the message. Empty for a deleted message.
> >
> > > [accordion] Properties
> > >
> > > **height** `integer` *required*
> > >
> > > Height of `original_url`, in pixels.
> > >
> > > **original\_url** `string` *required*
> > >
> > > Full-size GIF. HTTPS on a Klipy media host.
> > >
> > > **preview\_url** `string` *required*
> > >
> > > Smaller version for previews and placeholders. HTTPS on a Klipy media host.
> > >
> > > **slug** `string` *required*
> > >
> > > Identifier for the GIF.
> > >
> > > **title** `string` *required*
> > >
> > > GIF title.
> > >
> > > **url** `string` *required*
> > >
> > > URL the message renders the GIF from. HTTPS on a Klipy media host.
> > >
> > > **width** `integer` *required*
> > >
> > > Width of `original_url`, in pixels.
> >
> > **link\_previews** `object[]` *required*
> >
> > > [accordion] Properties
> > >
> > > **description** `string | null` *required*
> > >
> > > Page description, or null while unavailable.
> > >
> > > **favicon\_url** `string | null` *required*
> > >
> > > Site icon URL, or null when unavailable.
> > >
> > > **footer** `object | null` *required*
> > >
> > > Additional preview information, or null when unavailable.
> > >
> > > > [accordion] Properties
> > > >
> > > > **description** `string | null` *required*
> > > >
> > > > **icon\_url** `string` *required*
> > > >
> > > > **title** `string` *required*
> > >
> > > **image\_url** `string | null` *required*
> > >
> > > Preview image URL, or null when unavailable.
> > >
> > > **processing** `boolean` *required*
> > >
> > > Whether the server is still generating this preview.
> > >
> > > **title** `string | null` *required*
> > >
> > > Page title, or null while unavailable.
> > >
> > > **url** `string` *required*
> > >
> > > URL being previewed.
> >
> > **mentioned\_user\_ids** `string[]` *required*
> >
> > **message\_type** `string` *required*
> >
> > Available options: `regular`, `system`, `automated`
> >
> > **pinned** `boolean` *required*
> >
> > **plain\_content** `string | null` *required*
> >
> > Unformatted message text. null when the text is absent or the message is
> > deleted
> >
> > **poll** `object | null` *required*
> >
> > > [accordion] Properties
> > >
> > > **options** `object[]` *required*
> > >
> > > > [accordion] Properties
> > > >
> > > > **id** `string` *required*
> > > >
> > > > Option identifier within the poll.
> > > >
> > > > **text** `string` *required*
> > > >
> > > > **vote\_count** `integer` *required*
> > > >
> > > > **voted** `boolean` *required*
> > > >
> > > > Whether you voted for this option.
> >
> > **reaction\_counts** `object[]` *required*
> >
> > > [accordion] Properties
> > >
> > > **kind** `string` *required*
> > >
> > > Available options: `like`, `view`, `emoji`
> > >
> > > **reacted** `boolean` *required*
> > >
> > > Whether you reacted with this value.
> > >
> > > **total\_score** `integer` *required*
> > >
> > > **user\_count** `integer` *required*
> > >
> > > **value** `string | null` *required*
> > >
> > > The Unicode emoji for an emoji reaction. For other reaction kinds, the reaction's value.
> >
> > **reply\_count** `integer` *required*
> >
> > Number of direct replies in the same channel, excluding deleted replies. Zero
> > for a deleted message.
> >
> > **replying\_to\_message** `object | null`
> >
> > The replied-to message. Omitted unless `include_replying_to_message=true`.
> > Includes all message fields except `replying_to_message`. `null` when this
> > message is deleted or no same-channel target exists.
> >
> > **replying\_to\_message\_id** `string | null` *required*
> >
> > **replying\_to\_user\_id** `string | null` *required*
> >
> > User ID of the replied-to message's author, prefixed `user_`. `null` without a
> > reply in this channel, or when either message is deleted.
> >
> > **updated\_at** `string` *required*
> >
> > Last message change as an ISO 8601 timestamp.
> >
> > **view\_count** `integer | null` *required*
> >
> > Experience view count. `null` for private, support, and livestream channels.
>
> **migrating\_from** `string | null` *required*
>
> The platform the owner said they are moving from, such as `stripe`, or `none`.
> `null` when the form did not ask.
>
> **owner** `object` *required*
>
> The business owner. A partner messages them with this user's ID.
>
> > [accordion] Properties
> >
> > **id** `string` *required*
> >
> > User ID, prefixed `user_`.
> >
> > **badges** `object[]` *required*
> >
> > Public badges for the user, in display order. Empty when the user has no badges or is suspended.
> >
> > > [accordion] Properties
> > >
> > > **type** `string` *required*
> > >
> > > Badge category. `whop_team` identifies a Whop team member. `verified_partner` identifies a verified member of the Whop Partners program.
> > >
> > > Available options: `whop_team`, `verified_partner`
> >
> > **name** `string | null` *required*
> >
> > Display name.
> >
> > **profile\_picture** `object` *required*
> >
> > Avatar wrapper. Its `url` is always present, and is a generated placeholder when the user set no picture.
> >
> > > [accordion] Properties
> > >
> > > **url** `string` *required*
> > >
> > > Avatar image URL. Always present. It is a generated placeholder when the user set no picture.
> >
> > **username** `string` *required*
> >
> > Public username.
>
> **owner\_email** `string | null` *required*
>
> The business owner's email address. `null` until the partner accepts the
> offer.
>
> **owner\_phone** `string | null` *required*
>
> The business owner's phone number in E.164 format, such as `+14155552671`.
> `null` until the partner accepts the offer, or when the owner gave none.
>
> **revenue\_band** `string | null` *required*
>
> The revenue range the owner picked at signup, such as `0-50k` or `50-250k`.
> `null` when they skipped it.
>
> **setup\_steps** `object[]` *required*
>
> The setup steps a partner can help the business with, each with its status. The list has every step.
>
> > [accordion] Properties
> >
> > **action** `string` *required*
> >
> > The setup step. `kyc` is identity or business verification. `checkout_limit` is a higher checkout price limit.
> >
> > Available options: `kyc`, `checkout_limit`, `financing`, `card`, `ads`
> >
> > **status** `string` *required*
> >
> > `incomplete` until Whop approves the step for the business. `completed` when Whop approved it and the partner is not credited for it. `activated` when Whop approved it and the partner helped with it.
> >
> > Available options: `incomplete`, `completed`, `activated`
>
> **signed\_up\_at** `string` *required*
>
> When the business was created, as an ISO 8601 timestamp.
>
> **website** `string | null` *required*
>
> The business's website. When the owner typed none but signed up with a company email address, that address's domain, such as `acme.com`. `null` when it has neither.

**max\_redemptions** `integer | null` *required*

Maximum permitted redemptions, when limited.

**member\_id** `string | null` *required*

The partner's member record this referral was created for, prefixed `mber_`,
when their role on that business is held on their member record. `null`
otherwise.

**message** `string | null` *required*

Message from the partner to the business owner, sent with an attribution
request. `null` when the partner sent no message.

**name** `string | null` *required*

Name of the referral link, up to 255 characters. `null` when the link has no
name or the request is not a link.

**partner** `object` *required*

Public profile of the partner associated with this referral request.

> [accordion] Properties
>
> **id** `string` *required*
>
> User ID, prefixed `user_`.
>
> **badges** `object[]` *required*
>
> Public badges for the user, in display order. Empty when the user has no badges or is suspended.
>
> > [accordion] Properties
> >
> > **type** `string` *required*
> >
> > Badge category. `whop_team` identifies a Whop team member. `verified_partner` identifies a verified member of the Whop Partners program.
> >
> > Available options: `whop_team`, `verified_partner`
>
> **name** `string | null` *required*
>
> Display name.
>
> **profile\_picture** `object` *required*
>
> Avatar wrapper. Its `url` is always present, and is a generated placeholder when the user set no picture.
>
> > [accordion] Properties
> >
> > **url** `string` *required*
> >
> > Avatar image URL. Always present. It is a generated placeholder when the user set no picture.
>
> **username** `string` *required*
>
> Public username.

**referring\_account** `object | null` *required*

The partner's team account that this referral counts toward. `null` for a personal referral. A lead offer counts toward the partner-mode team where the partner earned the most in the last 30 days, or the newest on a tie. It is set when the offer is made.

> [accordion] Properties
>
> **id** `string` *required*
>
> Account ID, prefixed `biz_`.
>
> **title** `string` *required*
>
> Account display name.

**request\_type** `string` *required*

How the referral request was initiated.

Available options: `manual`, `ownership_transfer`, `link`, `lead`

**rewards** `object[]` *required*

Rewards offered by this request.

> [accordion] Properties
>
> **id** `string` *required*
>
> Partner reward ID, prefixed `prwd_`.
>
> **bot\_qualification\_type** `string | null` *required*
>
> Activity that qualifies for this reward, when specified.
>
> Available options: `sales`, `ad_spend`
>
> **qualification\_amount** `object` *required*
>
> USD amount of qualifying activity required to earn the reward.
>
> > [accordion] Properties
> >
> > **amount** `string` *required*
> >
> > The amount in major units, as an exact decimal string. For example, `"10.00"`
> > is ten dollars. It is a string so that no float rounds it in transit.
> >
> > **currency** `string` *required*
> >
> > Three-letter ISO 4217 currency code, lowercase.
> >
> > **decimals** `integer` *required*
> >
> > How many decimal places the amount carries. This is the precision the charge
> > itself runs at.
> >
> > **display\_decimals** `integer` *required*
> >
> > How many decimal places to SHOW. Usually equal to `decimals`, and deliberately not always: COP is charged in centavos but written in whole pesos, so it is `2` and `0`. Format the number in your own locale using this.
>
> **recipient** `string | null` *required*
>
> Reward recipient's role, or null for a fixed user who is not the requesting partner.
>
> Available options: `business`, `partner`
>
> **recipient\_id** `string | null` *required*
>
> Concrete recipient's user or business ID, or null until a business redeems the
> offer.
>
> **reward\_amount** `object` *required*
>
> USD amount granted after qualification.
>
> > [accordion] Properties
> >
> > **amount** `string` *required*
> >
> > The amount in major units, as an exact decimal string. For example, `"10.00"`
> > is ten dollars. It is a string so that no float rounds it in transit.
> >
> > **currency** `string` *required*
> >
> > Three-letter ISO 4217 currency code, lowercase.
> >
> > **decimals** `integer` *required*
> >
> > How many decimal places the amount carries. This is the precision the charge
> > itself runs at.
> >
> > **display\_decimals** `integer` *required*
> >
> > How many decimal places to SHOW. Usually equal to `decimals`, and deliberately not always: COP is charged in centavos but written in whole pesos, so it is `2` and `0`. Format the number in your own locale using this.

**status** `string | null` *required*

The approval state, or `null` for requests without an approval process. A lead offer that gets no answer before `expires_at` becomes `cancelled`. A lead a partner holds is `not_started` until its business submits a setup step, then `pending`. It becomes `accepted` once a setup step is approved and the business has made sales.

Available options: `not_started`, `pending`, `accepted`, `denied`, `cancelled`

**status\_reason** `string | null` *required*

Why the request reached its status. `expired` means a lead offer got no answer before `expires_at`. `passed` means the partner turned down a lead offer. `withdrawn` means the partner cancelled their own request. `null` for any other status.

Available options: `expired`, `passed`, `withdrawn`

**updated\_at** `string` *required*

When the request last changed, as an ISO 8601 timestamp.

**user** `object | null` *required*

The user an attribution request was sent to. Deprecated: requests to a user have ended. Always `null`. DEPRECATED: No longer populated. Always null.

> [accordion] Properties
>
> **id** `string` *required*
>
> User ID, prefixed `user_`.
>
> **badges** `object[]` *required*
>
> Public badges for the user, in display order. Empty when the user has no badges or is suspended.
>
> > [accordion] Properties
> >
> > **type** `string` *required*
> >
> > Badge category. `whop_team` identifies a Whop team member. `verified_partner` identifies a verified member of the Whop Partners program.
> >
> > Available options: `whop_team`, `verified_partner`
>
> **name** `string | null` *required*
>
> Display name.
>
> **profile\_picture** `object` *required*
>
> Avatar wrapper. Its `url` is always present, and is a generated placeholder when the user set no picture.
>
> > [accordion] Properties
> >
> > **url** `string` *required*
> >
> > Avatar image URL. Always present. It is a generated placeholder when the user set no picture.
>
> **username** `string` *required*
>
> Public username.

```json PartnerReferralRequest theme={null}
{
	"id": "prfr_xxxxxxxxxxxxxx",
	"request_type": "manual",
	"status": "accepted",
	"status_reason": null,
	"code": null,
	"name": null,
	"max_redemptions": null,
	"message": "I set up your checkout and ran your launch ads.",
	"account": {
		"id": "biz_xxxxxxxxxxxxxx",
		"title": "Shine Time Auto Detailing",
		"route": "shine-time-auto-detailing",
		"logo_url": "https://cdn.whop.com/account.png",
		"banner_image_url": "https://cdn.whop.com/account-banner.png"
	},
	"referring_account": {
		"id": "biz_xxxxxxxxxxxxxx",
		"title": "Whitfield Growth Partners"
	},
	"partner": {
		"id": "user_xxxxxxxxxxxxxx",
		"name": "Dana Whitfield",
		"username": "danawhitfield",
		"profile_picture": {
			"url": "https://ui-avatars.com/api/?name=Dana+Whitfield"
		},
		"badges": [
			{
				"type": "verified_partner"
			}
		]
	},
	"user": null,
	"lead": null,
	"rewards": [
		{
			"id": "prwd_xxxxxxxxxxxxxx",
			"recipient": "partner",
			"recipient_id": "user_xxxxxxxxxxxxxx",
			"bot_qualification_type": "sales",
			"qualification_amount": {
				"amount": "1000.00",
				"currency": "usd",
				"decimals": 2,
				"display_decimals": 2
			},
			"reward_amount": {
				"amount": "100.00",
				"currency": "usd",
				"decimals": 2,
				"display_decimals": 2
			}
		}
	],
	"created_at": "2026-09-10T09:00:00.000Z",
	"updated_at": "2026-09-11T17:20:00.000Z",
	"authorized_user_id": null,
	"member_id": null,
	"expires_at": null
}
```


## Related topics

- [Retrieve a Partner Referral Request](https://docs.whop.com/api-reference/partner-referral-requests/retrieve-a-partner-referral-request.md)
- [List Partner Referral Requests](https://docs.whop.com/api-reference/partner-referral-requests/list-partner-referral-requests.md)
- [Create a Partner Referral Request](https://docs.whop.com/api-reference/partner-referral-requests/create-a-partner-referral-request.md)
