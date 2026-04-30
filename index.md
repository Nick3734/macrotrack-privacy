---
layout: default
title: MacroTrack Privacy Policy
---

# MacroTrack Privacy Policy

**Effective date:** April 30, 2026

MacroTrack is a calorie and macronutrient tracking app for iOS. This policy
describes what data the app handles and how it's stored.

## Summary

- **All your personal data stays on your device.** MacroTrack does not have a
  backend server, user accounts, or analytics.
- **No data is collected, sold, or shared.**
- The app makes outbound network requests only to public food databases when
  you search for foods or scan barcodes.

## What's stored on your device

The app stores the following locally using Apple's SwiftData framework:

- Profile (age, biological sex, height, activity level)
- Goals (calorie target, macro targets, weight goal)
- Meal log entries
- Weight entries
- Foods you've logged or marked as favorites
- A local cache of search results and barcode lookups (so the app works
  offline and to reduce API usage)

This data is included in your iCloud device backup if you have iCloud Backup
enabled in iOS Settings, and is otherwise never transmitted by the app.

## Apple Health (optional)

If you enable Apple Health integration in **Goals & Settings**, MacroTrack
will:

- **Read** your weight and active-energy entries from Apple Health.
- **Write** your daily calorie and macro totals to Apple Health.

This sync is bidirectional with the Apple Health app on your device only. No
health data is sent to any other server. You can revoke any of these
permissions at any time in **Settings → Privacy & Security → Health → MacroTrack**.

## Outbound network requests

When you search for foods or scan a barcode, the app makes requests to:

- **USDA FoodData Central** (`api.nal.usda.gov`) — for typed food search.
- **Open Food Facts** (`world.openfoodfacts.org`) — for barcode lookup.

These services receive only your search query or scanned barcode. They do not
receive your name, location, device identifier, or any other personally
identifying information. See their respective privacy policies for details on
their handling of inbound requests.

## Camera

MacroTrack uses the camera only when you open the barcode scanner. Camera
frames are processed on-device by Apple's `AVFoundation` framework to detect
barcodes — no images or video are stored or transmitted.

## Children

MacroTrack is not directed at children under 13. The app does not knowingly
collect personal information from children.

## Changes to this policy

If this policy changes in a meaningful way, the updated version will be
published at this URL with a new effective date.

## Contact

Questions about this policy: **support@macrotrack.app**

---

*MacroTrack is an independent app and is not affiliated with the U.S.
Department of Agriculture, Open Food Facts, or Apple Inc.*
