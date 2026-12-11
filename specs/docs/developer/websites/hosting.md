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

# How Website Hosting Works

> How Whop runs your website from your uploaded build, so there's no server to configure.

Whop serves your site straight from your uploaded build. There is no server to configure and no deploy target to point at.

## Builds and versions

Every deploy produces a build, and exactly one is production at a time.

```bash theme={null}
whop apps deploy                            # build, upload, promote
whop apps deploy --preview                  # upload only
whop apps builds promote abld_xxxxxxxx      # make a build live
```

Promoting an older build is the rollback — there's no separate revert command. In the dashboard, use the **Versions** tab.

### Promotion and review

A build is a `draft`, `pending`, `approved`, or `rejected`. Builds start as drafts and go through review, and the one approved build you promote is what visitors get.

`whop apps deploy` promotes the build it uploads, then waits for the result. It ends with one of two lines:

* `Promoted to production`: the build is live.
* `Promotion pending (status: pending)`: the build is uploaded and still in review.

Check where a build stands with `whop apps builds list`, or in the **Versions** tab.

## Build format

`whop apps deploy` uploads one archive, `dist/whop-build.zip`. The `whop()` plugin from `@whop/cli/vite` writes it at the end of `vite build`, from the standard Cloudflare Workers output: `dist/client` for static assets and `dist/server` for server code.

```text dist/whop-build.zip theme={null}
manifest.json   { "version": 1, "entry": "index.js", "server": [...], "client": [...] }
client/**       static assets, served directly
server/**       ES modules that run your server code
```

* **`manifest.json` is required.** It lists every file under `client/` and `server/`. Whop serves only the files it lists.
* **`entry` is `index.js`**, the module in `server/` that handles requests. It's `null` for a site with no server code. A server build with no `index.js` fails at build time.
* **Each file can be up to 25 MB**, and the archive up to 64 MB.
* **Dotfiles are never packed**, so `.env` and `.dev.vars` can't ship in a build.

If you build without Vite, produce the same archive at `dist/whop-build.zip` and deploy with `whop apps deploy --skip_build`. Without the archive, the deploy stops with `NO_BUILD_ARCHIVE`.

### When a site returns 502

| Page says | Cause | Fix |
| - | - | - |
| **This site's build can't be served** | A file in the build is over 25 MB. The page names the file. | Shrink or remove the file, then deploy again. |
| **This app hit an error** | The build couldn't be loaded or your server code threw. An archive with no `manifest.json` ends up here. | Check `whop apps logs`, confirm the archive matches the format above, then deploy again. |

## Page title, description, and icon

On your home page, Whop replaces the `<title>` and the `<meta name="description">` with your app's name and description, and keeps them in place if your client code changes them. Set them in your app's settings, not in your HTML. Every other page keeps the title and description you render.

If your app has an uploaded icon, Whop uses it as the favicon on every page.

## Secrets

App secrets are encrypted bindings that become environment variables at runtime.

```bash theme={null}
whop apps secrets list
whop apps secrets set --secret MAIL_API_KEY=mail-key-123
whop apps secrets unset --key MAIL_API_KEY
```

Run these inside a linked project, or pass `--app app_xxxxxxxx`. `whop apps dev` injects the same secrets locally, except names that control the local runtime. An environment variable you export yourself always wins.

The runtime also sets:

| Binding | Purpose |
| - | - |
| `APP_ID` | The app being served |
| `BUILD_ID` | The build currently promoted |
| `WHOP_API_ORIGIN` | The Whop API origin to build requests against |
| `WHOP_ACCOUNT_ID` | The `biz_` id of the account that owns the app, for scoping API reads to your own catalog |
| `ASSETS` | Serves your static assets |
| `REALTIME` | Backs realtime connections |

> [!NOTE]
>
> These names are reserved — a secret of the same name is ignored.

## Call the Whop API

Server-side `fetch` calls pass through an outbound proxy that attaches the app's API key to Whop API requests:

```typescript src/routes/api.account.ts theme={null}
const response = await fetch(`${process.env.WHOP_API_ORIGIN}/api/v1/accounts/me`);
const account = await response.json();
```

The key never reaches your code, so it can't be read, logged, or bundled. Requests elsewhere pass through untouched.

* **Only server-side calls are signed.** A browser `fetch` leaves the visitor's machine, not your server — route those through your own handler.
* **Send `x-whop-inject-key: none`** to leave a server-side request unauthenticated.

> [!WARNING]
>
> The injected key belongs to the app's own business and can't move money. Payout and transfer **reads** are granted. Withdrawing funds, sending transfers, and managing payout destinations aren't, so those return a scope error until you supply your own key. It also authenticates as your business, never as the visitor — for visitor identity, use [OAuth](https://docs.whop.com/developer/guides/oauth.md).

## Scheduled runs

A hosted app can also run on a cron, with no request involved: set `schedule` or `per_install_schedule` on the app and export `scheduled()` next to `fetch()`. See [Scheduled runs](https://docs.whop.com/developer/guides/scheduled-runs.md).

## Logs

The runtime captures every `console.log`, uncaught exception, and failed request for 7 days.

```bash theme={null}
whop apps logs app_xxxxxxxx
whop apps logs app_xxxxxxxx --level error
whop apps logs app_xxxxxxxx --query "checkout"
```

Use `--created_after` and `--created_before` with ISO 8601 timestamps to select a window. Client-side JavaScript errors aren't here — they're in the visitor's browser console.

## Next steps

> [card] [Track visitors](https://docs.whop.com/developer/websites/tracking.md)
>
> The pixel is already installed — add your own events.

> [card] [Blueprints](https://docs.whop.com/developer/websites/blueprints.md)
>
> Start from a working business instead of an empty project.

> [card] [Accept payments](https://docs.whop.com/developer/guides/accept-payments.md)
>
> Sell directly from the site you're hosting.

> [card] [CLI reference](https://docs.whop.com/developer/cli.md)
>
> Every `whop apps` command.


## Related topics

- [Host a Website on Whop](https://docs.whop.com/developer/websites/overview.md)
- [Build a Website with the CLI](https://docs.whop.com/developer/websites/quickstart.md)
- [Deploy a Blueprint Business](https://docs.whop.com/developer/websites/blueprints.md)
