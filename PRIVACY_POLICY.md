# Privacy Policy — StackLaunch

**Effective Date:** December 31, 2026  
**Bundle Identifier:** `com.jetuil.stacklaunch`  
**Widget Extension Bundle Identifier:** `com.jetuil.stacklaunch.widget`  
**App Group:** `group.com.jetuil.stacklaunch`  
**Publisher:** JeTuIl (Independent iOS Developer)

## 1. Overview
StackLaunch is a minimalist iOS Home Screen widget launcher designed to help reduce screen clutter and digital distraction. **StackLaunch does not collect, track, sell, or transmit any personal data.**

## 2. Local & App Group Storage
Your configured widget stacks, shortcut lists, color styles, and cached app icons are stored exclusively on your device inside the local App Group container (`group.com.jetuil.stacklaunch`) via `UserDefaults` and local JSON files so the WidgetKit extension can display your stacks instantly.

## 3. Optional iTunes Search Lookup
Only when you explicitly use the "App Store / iTunes Search" or "Bulk Import" feature inside the Library screen, StackLaunch sends the App Store ID you enter to Apple's public iTunes Lookup endpoint (`https://itunes.apple.com/lookup`) to fetch the app's public display name and artwork. No personal or device identifiers are included.

## 4. In-App Purchases (StoreKit 2)
Optional **StackLaunch Pro** upgrades (`com.jetuil.stacklaunch.pro.lifetime` and `com.jetuil.stacklaunch.pro.monthly`) are processed exclusively by Apple through StoreKit 2. We never access your payment details or Apple Account information.

## 5. Privacy Manifest (`PrivacyInfo.xcprivacy`)
- `NSPrivacyTracking`: `false`
- `NSPrivacyTrackingDomains`: none
- `NSPrivacyCollectedDataTypes`: none
- `NSPrivacyAccessedAPITypes`:
  - `NSPrivacyAccessedAPICategoryUserDefaults` — Reasons `CA92.1` (app-local settings) and `1C8F.1` (App Group shared defaults between `StackLaunch` and `StackLaunchWidget`).

## 6. Contact
For privacy inquiries or support, contact support@jetuil.app.
