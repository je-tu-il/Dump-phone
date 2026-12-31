# App Store Metadata — StackLaunch

- **Bundle ID:** `com.jetuil.stacklaunch`
- **Widget Bundle ID:** `com.jetuil.stacklaunch.widget`
- **App Group:** `group.com.jetuil.stacklaunch`
- **Version:** `1.1.0` (Build `2`) — aligned across both App and Widget targets
- **Primary Category:** Productivity (Secondary: Utilities)
- **Age Rating:** 4+
- **Price:** Free with optional In-App Purchases (**StackLaunch Pro**)

---

## StoreKit 2 Product IDs

| Product ID | Type | Price (EUR) | Reference Name |
|---|---|---|---|
| `com.jetuil.stacklaunch.pro.lifetime` | Non-Consumable | €4.99 | StackLaunch Pro — Lifetime |
| `com.jetuil.stacklaunch.pro.monthly` | Auto-Renewable Subscription (1 Month) | €1.99 / mo | StackLaunch Pro — Monthly |

---

## French Listing (FR)

**Nom (30 car. max):** `StackLaunch : Widget Minimal`  
**Sous-titre (30 car. max):** `Lanceur d'apps épuré iOS`  
**Texte promotionnel (170 car. max):**  
Transformez votre écran d'accueil iPhone en interface minimaliste sans distraction grâce à des widgets de raccourcis sur mesure (Petit, Rectangle ou Méga).

**Description (FR):**  
Reprenez le contrôle de votre écran d'accueil ! **StackLaunch** transforme votre iPhone en téléphone minimaliste (« dumb phone ») grâce à des widgets WidgetKit rapides, lisibles et personnalisables.

**Fonctionnalités clés :**
- **3 formats de widgets sur mesure** : Petit (jusqu'à 4 apps), Rectangle (jusqu'à 8 apps) et Méga (jusqu'à 20 apps).
- **Personnalisation complète** : couleurs de fond, couleur du texte par application, affichage ou masquage des icônes, styles Standard, Niveaux de gris ou Verre.
- **Catalogue prêt à l'emploi + raccourcis personnalisés** : ajoutez vos apps essentielles ou créez vos propres schémas d'URL publics iOS.
- **Aperçu en direct** : visualisez instantanément le rendu de votre widget avant de l'épingler sur votre écran d'accueil.
- **100 % privé** : aucune création de compte, aucune publicité, aucun suivi.

**StackLaunch Pro (optionnel) :**  
Débloquez les piles illimitées et tous les styles personnalisés (4,99 € à vie ou 1,99 €/mois).

**Mots-clés (100 car. max):**  
`minimaliste,dumb phone,widget,lanceur,ecran accueil,raccourcis,focus,detox digitale,productivite`

---

## English Listing (EN)

**Name (30 chars max):** `StackLaunch: Minimal Launcher`  
**Subtitle (30 chars max):** `Dumb Phone Home Screen Widgets`  
**Promotional Text (170 chars max):**  
Turn your iPhone Home Screen into a calm, distraction-free minimalist launcher with customizable Small, Medium, and Large app stack widgets.

**Description (EN):**  
Cut visual noise and reclaim your focus! **StackLaunch** turns your iPhone Home Screen into a clean, text-first minimalist launcher powered by native WidgetKit widgets.

**Key Features:**
- **Three Widget Sizes**: Small (up to 4 apps), Medium (up to 8 apps), and Large (up to 20 apps).
- **Custom Minimalist Styling**: Choose background colors, text colors, optional monochrome/grayscale or glass icons, and text-only layouts.
- **Curated Catalog & Custom URL Schemes**: Add essential apps in seconds or configure your own custom public iOS URL schemes.
- **Live Interactive Preview**: Design your stack and preview how it looks in Small, Medium, and Large before pinning it to your Home Screen.
- **Zero Tracking**: Works 100% locally via App Groups with no account, no ads, and no analytics.

**StackLaunch Pro (optional):**  
Unlock unlimited stacks and custom visual styles (€4.99 lifetime or €1.99/month).

**Keywords (100 chars max):**  
`minimalist,dumb phone,launcher,widget,home screen,focus,digital detox,app stack,clean,productivity`

---

## App Review Notes
- **How to Test:** Open StackLaunch, review or customize the default "Favoris" stack (or tap `+` to create a new stack), then return to the iPhone Home Screen, long-press → Edit → Add Widget → search **StackLaunch**, add a widget, and tap any configured app shortcut.
- **Public URL Schemes Only:** Private URL schemes (such as `App-prefs://`) have been completely removed and blocked in `NativeAppLauncher`.
- **Diagnostics:** Moved out of the main Home Screen into Settings → Advanced Diagnostics so users see a clean, focused interface with step-by-step widget onboarding.
- **In-App Purchases:** Uses StoreKit 2 with Lifetime and Monthly options, Restore Purchases, and clear auto-renewal terms in Settings & Pro.
