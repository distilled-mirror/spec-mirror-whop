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

# Articles API

> An Article is a page of content in an experience, with a Markdown body, links, and attached files.

Each article lists the names of the categories it belongs to, and can belong to more than one.

Use the Articles API to [list articles](https://docs.whop.com/api-reference/articles/list-articles.md), [retrieve one](https://docs.whop.com/api-reference/articles/retrieve-article.md), and [create](https://docs.whop.com/api-reference/articles/create-article.md), [update](https://docs.whop.com/api-reference/articles/update-article.md) or [delete](https://docs.whop.com/api-reference/articles/delete-article.md) articles. Filter the list by `category` to get one category's articles.

## Endpoints

| Endpoint | Request |
| - | - |
| [List Articles](https://docs.whop.com/api-reference/articles/list-articles.md) | GET `/articles` |
| [Retrieve Article](https://docs.whop.com/api-reference/articles/retrieve-article.md) | GET `/articles/{id}` |
| [Create Article](https://docs.whop.com/api-reference/articles/create-article.md) | POST `/articles` |
| [Update Article](https://docs.whop.com/api-reference/articles/update-article.md) | PATCH `/articles/{id}` |
| [Delete Article](https://docs.whop.com/api-reference/articles/delete-article.md) | DELETE `/articles/{id}` |

## Attributes

**id** `string` *required*

Article ID, prefixed `art_`.

**attachments** `object[]` *required*

Files attached to the article, in display order.

> [accordion] Properties
>
> **id** `string` *required*
>
> The file's ID, prefixed `file_`.
>
> **blurhash** `string | null` *required*
>
> BlurHash placeholder for an image or video. Null when unavailable or removed
> by moderation.
>
> **content\_type** `string | null` *required*
>
> The original file's MIME type, for example `application/pdf`. It is kept when
> moderation removes the file.
>
> **created\_at** `string` *required*
>
> When the file was created, as an ISO 8601 timestamp.
>
> **duration\_seconds** `number | null` *required*
>
> Audio or video duration in seconds. Null when unavailable or removed by
> moderation.
>
> **filename** `string | null` *required*
>
> The original filename, including its extension.
>
> **height** `integer | null` *required*
>
> Image or video height in pixels. Null when unavailable or removed by
> moderation.
>
> **multipart\_chunk\_size** `integer | null`
>
> The byte size each part (except the last) must be. Present only on create, and
> only for multipart uploads.
>
> **multipart\_upload\_id** `string | null`
>
> The ID of the multipart upload, passed back to `complete`. Present only on
> create, and only for multipart uploads.
>
> **multipart\_upload\_urls** `object[] | null`
>
> The presigned URL for each part. Present only on create, and only for multipart uploads.
>
> > [accordion] Properties
> >
> > **part\_number** `integer` *required*
> >
> > The 1-based index of this part within the multipart upload.
> >
> > **url** `string` *required*
> >
> > The presigned URL to PUT this part's bytes to.
>
> **object** `string` *required*
>
> The type of this object, always `file`.
>
> **optimized\_url** `string | null` *required*
>
> URL to the optimized file. `null` when no optimized version is available.
>
> **removed\_by\_moderation** `boolean` *required*
>
> Whether moderation removed the file. When `true`, `url` serves a replacement
> image. `filename`, `size` and `content_type` still describe the original file.
>
> **size** `integer | null` *required*
>
> The file size in bytes. `null` until the upload has finished.
>
> **upload\_headers** `object`
>
> Headers to send with the upload PUT. Present only on create.
>
> **upload\_status** `string` *required*
>
> Where the file is in its upload lifecycle.
>
> Available options: `pending`, `processing`, `ready`, `failed`
>
> **upload\_url** `string | null`
>
> Presigned URL to PUT the file's bytes to. Present only on create, and only for
> single-part uploads.
>
> **url** `string | null` *required*
>
> A URL to download the file. Public files get a permanent CDN URL, and private
> files get a signed URL that expires. `null` until the upload has finished.
> When moderation removes the file, a replacement image URL.
>
> **visibility** `string` *required*
>
> `public` files are served from an unsigned CDN URL. `private` files are served from a signed URL that expires.
>
> Available options: `public`, `private`
>
> **waveform\_url** `string | null` *required*
>
> Audio waveform URL. Null when unavailable or removed by moderation.
>
> **width** `integer | null` *required*
>
> Image or video width in pixels. Null when unavailable or removed by moderation.

**body** `string | null` *required*

Content of the article, in Markdown. `null` when not set.

**categories** `string[]` *required*

Names of the categories the article belongs to, in display order.

**color** `string | null` *required*

Name of the color for the article, for example `blue`. `null` when not set.

**created\_at** `string` *required*

When the article was created, as an ISO 8601 timestamp.

**created\_by\_user\_id** `string | null` *required*

ID of the user who created the article, prefixed `user_`. `null` when an API
key created it.

**description** `string | null` *required*

Short summary of the article. `null` when not set.

**experience\_id** `string` *required*

ID of the experience that holds the article, prefixed `exp_`.

**external\_id** `string | null` *required*

Your own identifier for the article, such as its ID in another system. `null`
when not set.

**icon** `string | null` *required*

Name of the icon for the article, for example `book20`. `null` when not set.

**links** `string[]` *required*

HTTP or HTTPS URLs linked to the article, in display order.

**thumbnail** `object | null` *required*

Image shown for the article. `null` when not set.

> [accordion] Properties
>
> **id** `string` *required*
>
> The file's ID, prefixed `file_`.
>
> **blurhash** `string | null` *required*
>
> BlurHash placeholder for an image or video. Null when unavailable or removed
> by moderation.
>
> **content\_type** `string | null` *required*
>
> The original file's MIME type, for example `application/pdf`. It is kept when
> moderation removes the file.
>
> **created\_at** `string` *required*
>
> When the file was created, as an ISO 8601 timestamp.
>
> **duration\_seconds** `number | null` *required*
>
> Audio or video duration in seconds. Null when unavailable or removed by
> moderation.
>
> **filename** `string | null` *required*
>
> The original filename, including its extension.
>
> **height** `integer | null` *required*
>
> Image or video height in pixels. Null when unavailable or removed by
> moderation.
>
> **multipart\_chunk\_size** `integer | null`
>
> The byte size each part (except the last) must be. Present only on create, and
> only for multipart uploads.
>
> **multipart\_upload\_id** `string | null`
>
> The ID of the multipart upload, passed back to `complete`. Present only on
> create, and only for multipart uploads.
>
> **multipart\_upload\_urls** `object[] | null`
>
> The presigned URL for each part. Present only on create, and only for multipart uploads.
>
> > [accordion] Properties
> >
> > **part\_number** `integer` *required*
> >
> > The 1-based index of this part within the multipart upload.
> >
> > **url** `string` *required*
> >
> > The presigned URL to PUT this part's bytes to.
>
> **object** `string` *required*
>
> The type of this object, always `file`.
>
> **optimized\_url** `string | null` *required*
>
> URL to the optimized file. `null` when no optimized version is available.
>
> **removed\_by\_moderation** `boolean` *required*
>
> Whether moderation removed the file. When `true`, `url` serves a replacement
> image. `filename`, `size` and `content_type` still describe the original file.
>
> **size** `integer | null` *required*
>
> The file size in bytes. `null` until the upload has finished.
>
> **upload\_headers** `object`
>
> Headers to send with the upload PUT. Present only on create.
>
> **upload\_status** `string` *required*
>
> Where the file is in its upload lifecycle.
>
> Available options: `pending`, `processing`, `ready`, `failed`
>
> **upload\_url** `string | null`
>
> Presigned URL to PUT the file's bytes to. Present only on create, and only for
> single-part uploads.
>
> **url** `string | null` *required*
>
> A URL to download the file. Public files get a permanent CDN URL, and private
> files get a signed URL that expires. `null` until the upload has finished.
> When moderation removes the file, a replacement image URL.
>
> **visibility** `string` *required*
>
> `public` files are served from an unsigned CDN URL. `private` files are served from a signed URL that expires.
>
> Available options: `public`, `private`
>
> **waveform\_url** `string | null` *required*
>
> Audio waveform URL. Null when unavailable or removed by moderation.
>
> **width** `integer | null` *required*
>
> Image or video width in pixels. Null when unavailable or removed by moderation.

**title** `string` *required*

Title of the article.

**updated\_at** `string` *required*

When the article was last updated, as an ISO 8601 timestamp.

```json Article theme={null}
{
	"id": "art_xxxxxxxxxxxxxx",
	"experience_id": "exp_xxxxxxxxxxxxxx",
	"title": "Ceramic coating aftercare",
	"description": "What to tell customers after a coating.",
	"body": "# Aftercare\n\nNo washing for 7 days.",
	"icon": "book20",
	"color": "blue",
	"links": ["https://example.com/aftercare"],
	"categories": ["Guides"],
	"attachments": [
		{
			"id": "file_xxxxxxxxxxxxxx",
			"object": "file",
			"filename": "aftercare-sheet.pdf",
			"content_type": "application/pdf",
			"size": 284113,
			"url": "https://media.whop.com/files/aftercare-sheet.pdf",
			"optimized_url": null,
			"removed_by_moderation": false,
			"upload_status": "ready",
			"visibility": "public",
			"created_at": "2026-09-26T18:58:02.000Z",
			"width": null,
			"height": null,
			"blurhash": null,
			"duration_seconds": null,
			"waveform_url": null
		}
	],
	"thumbnail": null,
	"external_id": "wx_4821",
	"created_by_user_id": "user_xxxxxxxxxxxxxx",
	"created_at": "2026-09-26T18:59:41.000Z",
	"updated_at": "2026-09-27T09:00:00.000Z"
}
```


## Related topics

- [List Articles](https://docs.whop.com/api-reference/articles/list-articles.md)
- [Delete Article](https://docs.whop.com/api-reference/articles/delete-article.md)
- [Retrieve Article](https://docs.whop.com/api-reference/articles/retrieve-article.md)
