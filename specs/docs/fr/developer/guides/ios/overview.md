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

# SDK iOS Checkout

> Vendez des achats intégrés et des abonnements dans votre app iOS, avec les paiements Whop aux États-Unis et StoreKit partout ailleurs.

Le SDK iOS Checkout de Whop vous permet de vendre des achats intégrés et des abonnements dans votre app iOS native. Aux États-Unis, il utilise automatiquement le traitement des paiements de Whop (2,7 % + 0,30 \$ contre 15 à 30 % chez Apple). Ailleurs, il se rabat sur StoreKit d'Apple pour une couverture mondiale.

Pour encaisser des paiements en personne, utilisez plutôt le bouton Apple Pay du SDK pour [accepter des paiements ponctuels](https://docs.whop.com/fr/developer/guides/ios/accept-one-time-payments.md).

> [!TIP]
>
> Le SDK est configuré avec une clé API restreinte `iap:read` qui peut être intégrée sans risque dans le bundle de votre app. Consultez [Créer une clé API](https://docs.whop.com/fr/developer/guides/ios/installation.md#step-3-create-an-api-key) pour la configuration.

> [!NOTE]
>
> Les produits et les variantes sont les ressources commerciales actuelles. Le SDK iOS expose toujours des symboles de compatibilité tels que `plans`, `CheckoutPlan`, `planMappings` et `planId`. Ces symboles font tous référence aux variantes.

## Ce que vous pouvez créer

> [card] [Créer un paywall](https://docs.whop.com/fr/developer/guides/ios/build-a-paywall.md)
>
> Affichez des variantes d'abonnement et gérez les achats dans votre app

> [card] [Vérifier les droits d'accès](https://docs.whop.com/fr/developer/guides/ios/check-entitlements.md)
>
> Vérifiez le statut d'abonnement et protégez le contenu premium

## SDK iOS associés

Whop propose également des SDK distincts pour les expériences intégrées :

> [card] [Chat intégré](https://docs.whop.com/fr/developer/guides/chat/quickstart.md)
>
> Ajoutez des canaux de chat Whop directement dans votre app

> [card] [Wallet Elements](https://docs.whop.com/fr/elements/latest/getting-started.md)
>
> Affichez les soldes et l'activité d'un compte avec les éléments wallet en Swift

## Exemple rapide

Voici un exemple complet montrant le SDK en action :

```swift theme={null}
import SwiftUI
import WhopCheckout

@main
struct MyApp: App {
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

struct ContentView: View {
    @Environment(Checkout.self) var checkout

    var body: some View {
        if checkout.isSubscribed {
            Text("Welcome, premium user!")
        } else {
            Button("Upgrade to Premium") {
                Task {
                    try? await checkout.purchase("plan_xxxxx")
                }
            }
        }
    }
}
```

## Premiers pas

**1. Installer le SDK**

Ajoutez le package WhopCheckout à votre projet Xcode via Swift Package Manager.

[Guide d'installation →](https://docs.whop.com/fr/developer/guides/ios/installation.md)

**2. Obtenir votre clé API**

Créez une clé API avec la permission `iap:read` dans vos [Developer Settings](https://whop.com/dashboard/developer). [Pourquoi l'intégrer est sans risque →](https://docs.whop.com/fr/developer/guides/ios/installation.md#step-3-create-an-api-key)

**3. Configurer le SDK**

Initialisez le SDK avec l'ID de votre compte, votre clé API et les correspondances de variantes via la propriété de compatibilité `planMappings` de `Checkout.shared.configure()`.

**4. Créer votre paywall**

Affichez les variantes et gérez les achats. Le SDK utilise automatiquement le checkout Whop aux États-Unis et StoreKit ailleurs.

[Créer un paywall →](https://docs.whop.com/fr/developer/guides/ios/build-a-paywall.md)

## Référence

> [card] [Référence de l'API](https://docs.whop.com/fr/developer/guides/ios/checkout-reference.md)
>
> Documentation complète de l'API pour toutes les classes, méthodes et types de Checkout

## Prérequis

* iOS 17.0+
* Xcode 15.0+
* Swift 5.10+


## Related topics

- [Référence du SDK iOS Checkout](https://docs.whop.com/fr/developer/guides/ios/checkout-reference.md)
- [Installer les SDK iOS de Whop](https://docs.whop.com/fr/developer/guides/ios/installation.md)
- [OAuth pour le chat](https://docs.whop.com/fr/developer/guides/chat/oauth.md)
