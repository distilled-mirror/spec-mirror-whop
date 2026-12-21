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

# Instala los SDKs de Whop para iOS

> Instala los SDKs WhopCheckout y WhopElements con Swift Package Manager y crea la clave de API que necesita WhopCheckout.

Whop distribuye sus SDKs de iOS como paquetes de Swift independientes: **WhopCheckout** para pagos y **WhopElements** para chat integrado y pagos a beneficiarios. Instala solo lo que necesites.

## WhopCheckout (compras dentro de la app)

El paquete WhopCheckout gestiona las suscripciones y los pagos en tu app.

### Paso 1: Añade la dependencia del paquete

En Xcode, ve a **File** → **Add Package Dependencies...**.

Introduce la URL del paquete:

```
https://github.com/whopio/whopsdk-checkout-swift
```

### Paso 2: Selecciona la versión

Elige la última versión o un rango de versiones:

* **Up to Next Major**: recomendado para producción
* **Exact Version**: para mayor estabilidad

### Paso 3: Crea una clave de API

El SDK requiere una clave de API con solo el permiso `iap:read`. Whop diseñó este permiso para su uso del lado del cliente, así que puedes incluir la clave en el bundle de tu app.

**1. Abre la configuración de desarrollador**

Ve a la [configuración de desarrollador de Whop](https://whop.com/dashboard/developer) y selecciona tu app.

**2. Crea la clave de API**

Selecciona **Create API Key** y luego selecciona **solo** el permiso `iap:read`.

**3. Copia la clave**

Copia la clave generada: la pasarás a `Checkout.shared.configure()` en el siguiente paso.

> [!WARNING]
>
> Concede solo el permiso `iap:read`. Es el único permiso diseñado para uso del lado del cliente y limita la clave a las operaciones de compras dentro de la app. Nunca incluyas en tu app una clave con permisos más amplios.

### Paso 4: Importa y configura

```swift theme={null}
import SwiftUI
import WhopCheckout

@main
struct YourApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(Checkout.shared)
                .task {
                    try? await Checkout.shared.configure(
                        // companyId: find in Dashboard URL (starts with biz_)
                        companyId: "biz_xxxxxxxxxxxxxx",
                        // apiKey: create in Dashboard > Developer with iap:read permission
                        apiKey: "your_api_key_here",
                        planMappings: [
                            .init(whopId: "plan_xxxxx", appleId: "monthly_sub")
                        ]
                    )
                }
        }
    }
}
```

> [card] [Crea un paywall](https://docs.whop.com/es/developer/guides/ios/build-a-paywall.md)
>
> Continúa con la guía de configuración completa

***

## WhopElements (chat integrado y wallet)

Usa WhopElements para integrar canales de chat de Whop en tu app.

### Paso 1: Añade la dependencia del paquete

En Xcode, ve a **File** → **Add Package Dependencies...**.

Introduce la URL del paquete:

```
https://github.com/whopio/whopsdk-elements-swift
```

### Paso 2: Selecciona la versión

Elige la última versión o un rango de versiones.

### Paso 3: Importa y configura el elemento específico

```swift theme={null}
import SwiftUI
import WhopElements

@main
struct YourApp: App {
    var body: some Scene {
        WindowGroup {
            NavigationStack {
                WhopChatView(channelId: "chat_feed_XXXXXXXXXXXXXX")
            }
            .task {
                await WhopSDK.configureWithOAuth(appId: "app_XXXXXXXXXXXXXX")
            }
        }
    }
}
```

> [card] [Chat integrado](https://docs.whop.com/es/developer/guides/chat/quickstart.md)
>
> Continúa con la guía de integración del chat

> [card] [Wallet Elements](https://docs.whop.com/es/elements/latest/getting-started.md)
>
> Muestra los saldos y la actividad de una cuenta con los wallet elements de Swift

***

## Requisitos

* iOS 17.0+
* Xcode 15.0+
* Swift 5.10+

## Próximos pasos

> [card] [Crea un paywall](https://docs.whop.com/es/developer/guides/ios/build-a-paywall.md)
>
> Añade suscripciones y pagos

> [card] [Comprueba los entitlements](https://docs.whop.com/es/developer/guides/ios/check-entitlements.md)
>
> Restringe el contenido según el estado de la suscripción

> [card] [Chat integrado](https://docs.whop.com/es/developer/guides/chat/quickstart.md)
>
> Añade el chat de Whop a tu app

> [card] [Wallet Elements](https://docs.whop.com/es/elements/latest/getting-started.md)
>
> Muestra los saldos y la actividad de una cuenta con los wallet elements de Swift

> [card] [Referencia de la API](https://docs.whop.com/es/developer/guides/ios/checkout-reference.md)
>
> Documentación completa del SDK


## Related topics

- [SDK de Checkout para iOS](https://docs.whop.com/es/developer/guides/ios/overview.md)
- [Referencia del SDK de Checkout para iOS](https://docs.whop.com/es/developer/guides/ios/checkout-reference.md)
- [Crea un paywall para iOS](https://docs.whop.com/es/developer/guides/ios/build-a-paywall.md)
