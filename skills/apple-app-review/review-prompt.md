# End-to-end App Review teardown

This is the procedure to "tear down" an app and predict App Review outcomes. Run
the steps in order. Keep the checklist visible and update it as you go.

```
Audit progress:
- [ ] 1. Recon: gather app facts
- [ ] 2. Map facts → applicable guideline sections
- [ ] 3. Section-by-section audit (1–5)
- [ ] 4. Privacy deep-dive
- [ ] 5. HIG / UX pass
- [ ] 6. Metadata & pre-submission pass
- [ ] 7. Report
```

## Step 1 — Recon (gather facts, don't judge yet)

Build a factual profile of the app. Use [references/recon.md](references/recon.md)
for stack-agnostic commands and searches.

**Do not skip code recon.** Read/grep the actual project files. Internal markdown
compliance docs (if present) are not evidence — only operational hints. Every fact
in the App profile must trace to a file path or ASC field the user provided.

Capture:

- **Identity & purpose**: what the app does, primary user task, target audience
  (esp. whether it targets children), category, monetization model.
- **Capabilities & entitlements**: from `*.entitlements`, `Info.plist`,
  `app.json`/`app.config.*` (Expo), `AndroidManifest`/platform configs, build
  config. Look for: Sign in with Apple, Push, Background Modes, HealthKit,
  HomeKit, Associated Domains, App Groups, CarPlay, NFC, camera/mic/location, etc.
- **Permissions requested**: every `NS*UsageDescription` purpose string, and where
  in the flow each permission is requested.
- **Third-party SDKs**: analytics, ads, attribution, crash, auth, payments,
  social logins, AI/LLM SDKs. Each SDK is your responsibility (intro to
  guidelines). Note tracking/ad SDKs especially.
- **Accounts & auth**: is there login? Account creation in-app? Third-party/social
  login? Account *deletion* in-app?
- **Money**: any IAP/subscriptions? Any external purchase links, paywalls, "buy"
  buttons, web checkout, crypto, donations, physical vs digital goods?
- **Content**: user-generated content, chat, social, media, AI-generated content,
  web content / WebViews, age-rated content.
- **Data**: what personal/sensitive data is collected, stored, transmitted, shared
  (health, location, contacts, photos, financial, precise identifiers).
- **Platform surfaces**: extensions, widgets, keyboards, App Clips, Siri/Shortcuts,
  Apple Pay, MusicKit, etc.
- **Metadata** (if available): name, subtitle, description, keywords, screenshots,
  preview, age rating answers, privacy policy URL, support URL, App Privacy answers.

Produce a short "App profile" summary before auditing.

## Step 2 — Map facts to guidelines

Only audit what applies. Map each fact to its guideline area:

| If the app has… | Audit |
|---|---|
| UGC / chat / social | 1.2, 4.7 (+ UGC safety controls) |
| Targets/appeals to kids | 1.3, 5.1.4, metadata "kids" terms (2.3.8) |
| Health / fitness / medical | 1.4.1, 5.1.3 |
| Login / accounts | 4.8 (login services), 5.1.1(v) account deletion |
| Third-party/social login as primary | 4.8 (equivalent private login required) |
| IAP / subscriptions | 3.1.1, 3.1.2, 3.1.3 (reader/multiplatform) |
| External purchase / web checkout | 3.1.1, 3.1.3, 3.1.1(a) entitlements |
| Ads | 1.3 (kids), 3.2.2(iii), ATT if tracking |
| Tracking / attribution | 5.1.2, App Tracking Transparency, privacy manifest |
| Camera/mic/location/contacts/photos | 5.1.1, 5.1.2, 5.1.5, purpose strings |
| WebView-wrapped site | 4.2 (minimum functionality) |
| Crypto / wallet / exchange / mining | 3.1.5 |
| Gambling / real-money / lotteries | 5.3 |
| VPN | 5.4 | 
| MDM / config profiles | 5.5 |
| Extensions/keyboards/widgets/App Clips | 2.5.16, 4.4 |
| Sign in / Apple services (Music, Pay, Wallet) | 4.5, 4.9, 4.10 |
| Any data collection | 5.1 (privacy) + nutrition labels + privacy manifest |

## Step 3 — Section-by-section audit

Walk the five sections, reading the relevant guideline file and applying its
checklist. Record findings with severity + guideline ID + evidence + fix.

1. Safety → [guidelines/01-safety.md](guidelines/01-safety.md)
2. Performance → [guidelines/02-performance.md](guidelines/02-performance.md)
3. Business → [guidelines/03-business.md](guidelines/03-business.md)
4. Design → [guidelines/04-design.md](guidelines/04-design.md)
5. Legal → [guidelines/05-legal.md](guidelines/05-legal.md)

## Step 4 — Privacy deep-dive

Read [references/privacy-and-att.md](references/privacy-and-att.md). Verify purpose
strings, App Tracking Transparency usage, App Privacy nutrition-label consistency,
the privacy manifest (`PrivacyInfo.xcprivacy`) + required-reason APIs, privacy
policy link, and in-app account deletion. This is one of the most common rejection
areas (5.1.x), so treat it thoroughly.

## Step 5 — HIG / UX pass

Read [references/hig-ux.md](references/hig-ux.md). Check the experience-level issues
that map to guideline 4 (design): broken/dead-end flows, platform conventions,
permission priming, layout/safe areas, accessibility basics, and "repackaged
website" smell.

## Step 6 — Metadata & pre-submission pass

Read [references/pre-submission.md](references/pre-submission.md). Check
completeness (2.1), metadata accuracy (2.3), demo account / review notes, and the
"Before You Submit" list. If metadata isn't available, list exactly what the user
must verify in App Store Connect.

## Step 7 — Report

Cross-reference findings against [references/common-rejections.md](references/common-rejections.md)
to make sure nothing high-frequency was missed. Then write the report using
[report-template.md](report-template.md): App profile, prioritized findings, and a
go/no-go verdict with the top blockers to fix first.
